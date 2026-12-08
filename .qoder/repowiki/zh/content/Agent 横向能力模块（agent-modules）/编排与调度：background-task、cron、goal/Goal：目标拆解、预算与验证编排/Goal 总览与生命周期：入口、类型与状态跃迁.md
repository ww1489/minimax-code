# Goal 总览与生命周期：入口、类型与状态跃迁

<cite>
**本文档引用的文件**
- [index.ts](file://packages/agent-modules/goal/src/index.ts)
- [types.ts](file://packages/agent-modules/goal/src/types.ts)
- [store-port.ts](file://packages/agent-modules/goal/src/store-port.ts)
- [tool-defs.ts](file://packages/agent-modules/goal/src/tool-defs.ts)
- [kickoff-identity.ts](file://packages/agent-modules/goal/src/kickoff-identity.ts)
- [internal-context-fragment.ts](file://packages/agent-modules/goal/src/internal-context-fragment.ts)
- [objective-digest.ts](file://packages/agent-modules/goal/src/objective-digest.ts)
- [objective-updated.ts](file://packages/agent-modules/goal/src/objective-updated.ts)
- [budget-limit.ts](file://packages/agent-modules/goal/src/budget-limit.ts)
- [final-reply.ts](file://packages/agent-modules/goal/src/final-reply.ts)
- [reply-fingerprint.ts](file://packages/agent-modules/goal/src/reply-fingerprint.ts)
- [lifecycle.ts](file://packages/local-runtime/src/thread-goal/lifecycle.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

goal 包是 MiniMax Code 中「一次用户目标」的编排门面。它本身不做业务实现，也不直接读写数据库：真正的持久化由 host 实现的 `ThreadGoalStore` 完成，真正的会话执行由 agent-core / agent-extension / local-runtime-v2 中的 turn runner 和 thread-goal 调度器完成。goal 包的职责可以概括为：

- 把用户的 objective 定义成带稳定 id、预算、验证策略和工作断线的数据模型；
- 通过 LLM tool 暴露 `create_goal`、`update_goal`、`get_goal` 的契约；
- 用 ObjectiveDigest 给 objective 做稳定指纹，作为版本比对基准；
- 用 kickoff identity 标记本次 goal 是由人、定时任务、工具还是子 agent 发起；
- 在 ObjectiveUpdate、BudgetLimit、FinalReply 等节点生成宿主可审计的内部上下文消息；
- 对外提供 `start()` / `stop()` / `subscribe()` / `status()` 风格的状态控制面，让订阅者只关心目标从发送、运行、验证到完成或失败的全流程。

对初学者而言，最直观的掌握方式是先理解「一次 goal 从发送到结束经历了什么」：

```mermaid
flowchart TD
    Kickoff["提交 objective"] --> Accepted["进入 active 并加入 continuation 队列"]
    Accepted --> Running["turn 反复执行"]
    Running --> BudgetCheck{"是否耗尽 token"}
    BudgetCheck -->|"是"| BudgetLimited["进入 budget_limited<br/>广播 ObjectiveUpdate"]
    BudgetCheck -->|"否"| ReplyCheck{"本轮工作有进展吗"}
    ReplyCheck -->|"无进展且达到阈值"| UsageLimited["进入 usage_limited"]
    ReplyCheck -->|"有进展"| Running
    Running --> Proposal{"模型提出 complete 或 blocked"}
    Proposal -->|"blocked"| Blocked["停止后续延续"]
    Proposal -->|"complete"| FinalReply["写入 final reply 包装消息"]
    FinalReply --> Verification["交给独立 verifier"]
    Verification --> Met["标记 completed"]
    Verification --> NotMet["回退为 blocked"]
```

[此图用于说明概念生命周期，不映射具体源文件]

高级用户可以关注两个关键约束：

1. **订阅者必须幂等。** 同一 `ObjectiveUpdate` 可能在启动恢复、replay、重试后再次出现。订阅者应使用 `goalId + statusReason + updatedAt + objectiveDigest` 这类稳定键判断是否已处理过。
2. **reply 去重不是 UI 的权限问题，而是避免重复回复的消费语义。** `fingerprintThreadGoalReply` 对纯数字变化的内容识别为相同回复，`compareThreadGoalReplyFingerprints` 返回 `exact` / `numbers_only` / `different`。若订阅者仅以「文本变了就重新消费」的方式实现，需要显式区分这三种比较结果。

## 项目结构

goal 包按职责分层组织，而不是按调用方分组。对外契约集中在 index 与 types，持久化契约放在 store-port，LLM-facing tool 契约与实现分开，内部可复用的 prompt、身份和摘要片段各自独立，verification 相关逻辑收敛到一个子目录。

| 文件 | 责任 |
|---|---|
| [index.ts](file://packages/agent-modules/goal/src/index.ts) | 对外 re-export 的类型、错误、常量与 helper，不引入任何 I/O |
| [types.ts](file://packages/agent-modules/goal/src/types.ts) | 状态枚举、状态原因、等待原因、`ThreadGoalState`、断线指纹字段 |
| [store-port.ts](file://packages/agent-modules/goal/src/store-port.ts) | 可插拔存储端口、预算边界检查与结算输入、breaker 输入 |
| [tool-defs.ts](file://packages/agent-modules/goal/src/tool-defs.ts) | `CreateGoalToolDef`、`UpdateGoalToolDef`、`GetGoalToolDef` 及 mode 解析 |
| [kickoff-identity.ts](file://packages/agent-modules/goal/src/kickoff-identity.ts) | kickoff Queue 项的 `origin` 类型、前缀与来源记录读取 |
| [internal-context-fragment.ts](file://packages/agent-modules/goal/src/internal-context-fragment.ts) | `<archon_internal_context>` 包裹生成与识别 |
| [objective-digest.ts](file://packages/agent-modules/goal/src/objective-digest.ts) | objective 的 SHA-256 稳定指纹 |
| [objective-updated.ts](file://packages/agent-modules/goal/src/objective-updated.ts) | objective 被编辑后的隐藏提示渲染 |
| [budget-limit.ts](file://packages/agent-modules/goal/src/budget-limit.ts) | token 预算耗尽后的 hidden budget summary 提示 |
| [final-reply.ts](file://packages/agent-modules/goal/src/final-reply.ts) | accepted completion proposal 之后的最终回复门控与拒绝逻辑 |
| [reply-fingerprint.ts](file://packages/agent-modules/goal/src/reply-fingerprint.ts) | 回复与工具调用的进度去重指纹 |
| [lifecycle.ts](file://packages/local-runtime/src/thread-goal/lifecycle.ts) | local-runtime 中对 goal 创建、暂停、预算更新、事件发布的具体落地 |

**本节未直接分析代码，因此不提供章节来源。**

## 核心组件

goal 模块的定位可以用一张四层关系描述：**consumer → GoalHandle 外观 → LLM tool 契约 → ThreadGoalStore**。

```mermaid
graph TB
    subgraph "调用层"
        Consumer["本地运行时 / TUI / SDK"]
    end

    subgraph "Goal Handle 门面"
        Start["start / resume"]
        Stop["stop / pause"]
        Subscribe["subscribe"]
        Status["status"]
    end

    subgraph "goal 包契约"
        ToolDefs["create_goal / update_goal / get_goal"]
        Types["ThreadGoalState<br/>GoalTurnBinding<br/>ObjectiveUpdate"]
        Digest["ObjectiveDigest"]
        Identity["KickoffIdentity"]
    end

    subgraph "宿主实现"
        Store["ThreadGoalStore"]
        Orchestrator["thread-goal 调度器"]
    end

    Consumer --> Start
    Consumer --> Stop
    Consumer --> Subscribe
    Consumer --> Status

    Start --> ToolDefs
    Stop --> ToolDefs
    Subscribe --> Types
    Status --> Types

    ToolDefs --> Digest
    ToolDefs --> Identity
    ToolDefs --> Store
    Orchestrator --> Store
    Store --> Types
```

**图表来源**
- [index.ts:1-120](file://packages/agent-modules/goal/src/index.ts#L1-L120)
- [types.ts:30-120](file://packages/agent-modules/goal/src/types.ts#L30-L120)
- [store-port.ts:1-110](file://packages/agent-modules/goal/src/store-port.ts#L1-L110)

### GoalHandle 外观语义

根据文档目标，外部消费者通常通过 `GoalHandle` 风格的控制面操作目标。虽然 goal 包本身保持 IO-free，但其 re-export 的组合方式决定了典型调用者的交互形状：

| 方法 | 参数 | 返回值 Promise 语义 | 常见异常条件 |
|---|---|---|---|
| `start` | `objective`、可选的 `token_budget`、`delivery`、`verificationPolicy` | 创建或唤醒一个 goal 并返回当前 `ThreadGoalState` | objective 为空、超过最大长度、存在未完成 goal、session 自动化所有权冲突、continuation 初始化失败后被回滚 |
| `stop` | `sessionId` 或 `goalId` | 将 active goal 原子置为 `paused` 并发布状态变更 | session 不存在、goal 已结束，则返回已存在的终态而不改写 |
| `subscribe` | `listener` | 返回可在结束时取消的订阅对象 | 订阅回调抛出时不应中断事件发布者主循环，调用方需自行 catch |
| `status` | `sessionId` 或 `goalId` | 返回投影后的 `ThreadGoalState`，包含最新 running time 与 accounting | session 不存在时返回 `undefined` |

**关于交付回调 `delivery`**：goal 的 delivery 不是由 goal 包自身完成的网络调用，而是由上层（TUI、SDK、message sink）监听 `objective-updated`、`budget-limited`、`completed`、`failed` 事件后再推送。goal 包保证：

- `DeliveryCallback` 的负载不包含用户原始 objective 全文以外的敏感内容；
- budget 与 objective 变更会同时广播 ObjectiveUpdate；
- 最终 result 由 `final-reply.ts` 在 settled 之前生成一条面向用户的 wrap-up 消息。

**关于 `verificationPolicy`**：goal 包通过 `verification/verification-policy.ts` 暴露 `verificationModeForRoute`，把路由、配置与 verifier 后端选择解耦。`none`、`evaluator`、`subagent` 三种模式都在 `types.ts` 的 `THREAD_GOAL_VERIFICATIONS` 枚举中登记，并在 verification policy 中按运行时策略决定。

**关于 `StorePort`**：goal 包只消费 `ThreadGoalStore` 接口，不构造实例。host 侧会把 `SqliteThreadGoalStore` 或未来 `cloud-runtime` 实现注入 tool impl 和 HTTP/API 路径。store 端口负责：

- `bumpBoundUsage`
- `settleBoundTurn`
- `recordVerification`

每个 `Promise` 返回的结果都明确写出 `staleReason` 或 `decisionEpoch`，使 caller 能够区分「行还在但快照过期」与「真的没有 goal」。

**本节来源**
- [index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)
- [types.ts:1-200](file://packages/agent-modules/goal/src/types.ts#L1-L200)
- [store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

## 架构总览

一次 goal 从外部提交到结果可见，跨越四层。下图把调用链上的关键文件和阶段对应起来。

```mermaid
sequenceDiagram
    participant Client as "客户端/TUI/SDK"
    participant Lifecycle as "local-runtime GoalLifecycle"
    participant Store as "ThreadGoalStore"
    participant Tools as "create_goal/update_goal/get_goal"
    participant Runner as "turn runner"
    participant Verifier as "verifier"

    Client->>Lifecycle: "createGoal(objective, token_budget)"
    Lifecycle->>Store: "create(sessionId, objective, ..."
    Store-->>Lifecycle: "ThreadGoalState"
    Lifecycle->>Runner: "reconcileInitial + enqueue continuation"
    Runner->>Tools: "模型调用 create_goal / update_goal / get_goal"
    Tools->>Store: "patchByUser / bumpBoundUsage / settle"
    Store-->>Tools: "goal / decisionEpoch / staleReason"
    Runner-->>Client: "objective-updated / budget-limited / status change"
    Runner->>Verifier: "verify after completion proposal"
    Verifier-->>Runner: "met / not_met / impossible / inconclusive"
    Runner->>Store: "recordVerification"
    Store-->>Client: "completed or continued blocked"
```

**图表来源**
- [lifecycle.ts:60-120](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L60-L120)
- [tool-defs.ts:26-100](file://packages/agent-modules/goal/src/tool-defs.ts#L26-L100)
- [store-port.ts:110-200](file://packages/agent-modules/goal/src/store-port.ts#L110-L200)

## 详细组件分析

### 外部 API 全貌：index.ts 与 types.ts

#### 状态与常量

| 名称 | 类型 | 含义 | 是否必填 | 默认行为 |
|---|---|---|---|---|
| `THREAD_GOAL_STATUSES` | `['active','paused','blocked','complete','budget_limited','usage_limited']` | 生命周期状态 | — | — |
| `TERMINAL_STATUSES` | `['complete','blocked','budget_limited','usage_limited']` | 终止状态集合 | — | 阻止自动继续 |
| `CONTINUATION_STATUSES` | `['active']` | 允许自动续跑的状态 | — | 只有 active 继续 |
| `THREAD_GOAL_WAIT_REASONS` | 8 项 | active 内部的阻塞原因 | — | admission 按直接可操作性排序报告 |
| `THREAD_GOAL_STATUS_REASONS` | 完整关闭原因列表 | 每次状态转换的闭包原因 | — | 由 host 写入 |
| `validateThreadGoalObjective(value, maxChars)` | `(string, number?) → string \| null` | objective 非空校验 | `value` 必填 | 超长或空返回错误字符串，否则 `null` |

`validateThreadGoalObjective` 的设计很重要：**它拒绝而非截断**。如果上层把校验函数当作“自动修剪 + 上报”来用，就会绕过安全边界。

#### ThreadGoalState

这是所有查询、订阅、TUI 投影、SDK 响应的唯一权威形态。关键字段语义如下：

| 字段 | 类型 | 必填性 | 语义 |
|---|---|---|---|
| `goalId` | `string` | 由 store 分配 | 跨 restart 稳定，不是 sessionId |
| `sessionId` | `string` | 由 caller 提供 | 每 session 最多一个活跃 goal |
| `objective` | `string` | 创建时必填 | 用户原文，不清洗 |
| `status` | `ThreadGoalStatus` | store 赋值 | 生命周期状态 |
| `tokensUsed` | `number` | 单调递增 | 含 input、cache write/read、output |
| `timeUsedSeconds` | `number` | 首 turn 完成后增长 | 排除 idle |
| `tokenBudget` | `number \| null` | 可选 | `null` 表示无上限 |
| `requestLimit` | `number \| null` | 可选 | goal 自己的请求次数上限 |
| `activeSecondsLimit` | `number \| null` | 可选 | goal 自身的执行秒数上限 |
| `replyFingerprint` | `string \| null` | store 更新 | 上一轮回复的 no-progress 指纹 |
| `noProgressStreak` | `number` | 递增 | 相同回复连续观测次数 |
| `noToolStreak` | `number` | 重置或递增 | 连续无新工具进度的 turn |
| `lastVerification` | `LastVerificationV1 \| undefined` | 可选 | verifier 最新结果 |
| `kickoffState` | `pending\|enqueued\|consumed` | store 管理 | 防止 kickoff snapshot 重复投递 |
| `executionWait` | `ThreadGoalExecutionWait \| null` | 仅在 active 有意义 | active 之外的 read 强制为 `null` |
| `usageRecoveryAtMs` | `number \| null \| undefined` | 仅在 provider_quota 可用 | durable 恢复计划，离线后仍补偿 |

注意 `usageRecoveryAtMs` 的三个取值差异：`undefined` 表示「这个字段尚未写入」，`null` 表示「写入了但没有可信恢复时间」，正整数表示恢复时刻。订阅者若把它当作普通可选字段会混淆这两者。

#### GoalTurnBinding

binding 是一个**进程本地快照**：它记录 turn 准入时的 `goalId`、`admittedGoalUpdatedAt`、`objectiveDigest` 和 `turnId`。此后若 goal 的 objective 或 decision epoch 变化，bound accounting 仍可正常归属，但 settlement CAS 会在持久化前再次校验 `expectedGoalId` / `expected_updated_at`。这一点让「turn 内计费」和「turn 外决策」得以分离。

#### Verification 类型

`LastVerificationV1` 保存 `v:1`、后端、裁决、原因、缺失证据、最近失败连击数、关联 turn 和 objective digest。它的 presence 由消费端判定 JSON 版本，无法解析旧版本时视为未知，从而避免错误地推断成功。

**本节来源**
- [types.ts:30-466](file://packages/agent-modules/goal/src/types.ts#L30-L466)
- [store-port.ts:200-374](file://packages/agent-modules/goal/src/store-port.ts#L200-L374)

### 发起者身份：kickoff-identity.ts

kickoff identity 解决的是「这次 goal 是谁提交的」，而不是「goal 里说了什么」。它只做三件事：

1. 声明全局前缀 `thread-goal-kickoff:`；
2. 声明 origin 记录类型 `thread-goal-kickoff`；
3. 提供一个弱类型 safe 读取器，把任意 `unknown.origin` 解析为 `{ type, ... }`；
4. 用 clientRequestId 前缀或 `origin.type === 'thread-goal-kickoff'` 双重判定位标志。

由于前端可能通过 `clientRequestId` 携带该信息，而后台队列可能通过 `message.origin` 携带，两者任一命中都视为 kickoff 项。这样 design 允许 future 扩展另一个标识通道，而不会要求每个 reader 维护一份来源注册表。

| 输入 | 输出 | 语义 |
|---|---|---|
| `item.clientRequestId` | 是否以 kickoff 前缀开头 | fast path，适用于大多数 queue item |
| `item.message.origin` | 是否为 `thread-goal-kickoff` 记录 | tolerant fallback |
| 其他任意值 | `undefined` 或 `false` | 不抛错，静默降级为非 kickoff |

权限与上下文继承的逻辑位于 host 侧：kickoff origin 决定这条 goal 是否来自 human、cron、tool 或 subagent。不同来源对工具、脚本、网络、mcp、permission gate 的影响不同，goal 包只负责把这份 metadata 保留下来供上游分类器使用，不把来源硬编码进 objective 指令。

**本节来源**
- [kickoff-identity.ts:1-26](file://packages/agent-modules/goal/src/kickoff-identity.ts#L1-L26)

### 启动上下文注入：internal-context-fragment.ts

goal 包的 steering prompt 需要出现在 pi history 中，才能支持审计、回放和 UI 展示，但又不能混入用户自然语言。为此它使用一个固定的 XML 信封：

- 打开标签：`<archon_internal_context source="...">`
- 关闭标签：`</archon_internal_context>`
- `source` 必须是 `[a-z][a-z0-9_]*`
- body 使用 `\n` 填充，与 codex `InternalModelContextFragment::body` 形状对齐

`wrapInternalContext` 对非法 `source` **直接抛错**，而不是输出损坏的 XML。这是一个刻意选择：broken wrapper 会导致下游解析不可重现，而抛错能让集成测试立刻捕获格式回归。

`isInternalContextMessage` 支持两种 pi `AgentMessage` 表达：

- `content` 是字符串；
- `content` 是长度为 1 的数组，且首块是 `type:'text'`。

多块 user message 不会被误判为 wrapper，因为 wrapper 本身就是整条 message。

| 调用方 | `source` | 用途 |
|---|---|---|
| `renderObjectiveUpdatedPrompt` | `goal` | objective 被编辑时通知 model |
| `renderBudgetLimitPrompt` | `goal` | token 预算耗尽时的 budget summary |
| `GOAL_FINAL_REPLY_RETRY_PROMPT` | `goal` | 空 final reply 的一次提醒 |

这些 wrapper 会被 permission、audit、UI 过滤，model 只在下一轮看到受控的新 objective 或限制。

**本节来源**
- [internal-context-fragment.ts:1-85](file://packages/agent-modules/goal/src/internal-context-fragment.ts#L1-L85)

### 目标摘要：objective-digest.ts

`digestThreadGoalObjective` 返回输入的 SHA-256 hex。它看起来简单，却承担多个关键职责：

- 把任意长度的 objective 变成固定长度 stable fingerprint；
- 作为 `objectiveDigest` 参与 Turn binding；
- 作为 `rejectIfObjectiveChangedFrom` 的对比基准；
- 作为 verifier 的 `objectiveDigest` 锚点，防止 model 用旧 objective 完成新版目标；
- 作为 objective 版本的等价键，供 diff、history、telemetry 使用。

设计意图不是“压缩成人类可读短句”，而是“精确哈希 + 主机按需生成 short digest”。短期人类可读摘要可由上层用同一个 objective 再算一次，或交由 LLM 摘要；goal 包保持确定性，避免哈希与可读摘要之间产生双向歧义。

当 digest 计算失败时，这属于底层 `node:crypto` 或内存不可用错误，**不会降级为空字符串**。空 digest 会让 objective 冲突检测全部相等，造成更危险的竞态覆盖；因此失败应向上抛出，让创建或补丁调用直接失败。

摘要的后续消费方包括：

- `ThreadGoalPatchInput.rejectIfObjectiveChangedFrom`
- `GoalTurnBinding.objectiveDigest`
- `LastVerificationV1.objectiveDigest`
- objective steering、recovery、terminal audit 日志键
- verifier brief 中标识所验证的目标版本

**本节来源**
- [objective-digest.ts:1-6](file://packages/agent-modules/goal/src/objective-digest.ts#L1-L6)
- [types.ts:90-140](file://packages/agent-modules/goal/src/types.ts#L90-L140)

### 发起 goal 的最小调用范式

下面是传入四个关键字段的实际含义说明，不展开具体实现源码：

| 字段 | 位置 | 必填性 | 实际含义 |
|---|---|---|---|
| `objective` | `ThreadGoalCreateInput` | 必填 | 要完成的任务原文，由 `validateThreadGoalObjective` 校验 |
| `token_budget` | `CreateGoalToolDef` schema 或 `ThreadGoalCreateInput.tokenBudget` | 可选 | 正整数 token 上限；`null` 或 `undefined` 表示不限。到达后自动变为 `budget_limited` 并停掉 auto-continuation |
| `delivery` | 订阅层 / 上层 callback | 可选 | 每当 status、objective、budget、completion 变化时被调用；调用者是幂等的 |
| `verificationPolicy` | verification 路由策略 | 可选 | 决定 `none` / `evaluator` / `subagent`，reload 后在下一次 dispatch 生效 |

`token_budget` 的常见误解：它不是「请求次数」，而是 model token 总量；也不是「单次 turn 上限」。它会累积 input、cache write、cache read 和 output，所以实际增长远快于文本增量。

`delivery` 的错误语义同样重要：它不是 RPC 回执协议，不能假设调用失败会自动重试；幂等键应基于 `goalId + status + statusReason + updatedAt`，而非随机 id。

```mermaid
flowchart TD
    Input["传入 objective、token_budget、delivery、verificationPolicy"] --> Validate["validateThreadGoalObjective"]
    Validate --> Valid{"valid?"}
    Valid -->|"否"| Fail["返回错误或 400 级状态码"]
    Valid -->|"是"| Create["ThreadGoalStore.create"]
    Create --> Enqueue["reconcileInitial + enqueued"]
    Enqueue --> Delivery["delivery(goal.created)"]
    Delivery --> Run["turn 循环直到主动停止或终态"]
    Run --> Verify{"verificationPolicy 启用?"}
    Verify -->|"否"| Status["按 reason 写入 final status"]
    Verify -->|"是"| Verifier["verifier 裁决"]
    Verifier --> Met{"met?"}
    Met -->|"是"| Completed["complete"]
    Met -->|"否"| Blocked["blocked 或 continue pending"]
```

**图表来源**
- [types.ts:130-200](file://packages/agent-modules/goal/src/types.ts#L130-L200)
- [tool-defs.ts:26-65](file://packages/agent-modules/goal/src/tool-defs.ts#L26-L65)
- [lifecycle.ts:60-115](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L60-L115)

**本节来源**
- [tool-defs.ts:26-205](file://packages/agent-modules/goal/src/tool-defs.ts#L26-L205)
- [lifecycle.ts:60-120](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L60-L120)

### 状态事件流与 ObjectiveUpdate

goal 的官方状态值是 `active → paused → ...` 以及 `active → complete` / `blocked` / `budget_limited` / `usage_limited`。下面这张状态图标注了主要跃迁点：

```mermaid
stateDiagram-v2
    [*] --> Pending : "createGoal"
    Pending --> Active : "continuation materialized"
    Active --> Active : "turn 执行"
    Active --> BudgetLimited : "tokensUsed >= tokenBudget"
    Active --> UsageLimited : "no progress breaker"
    Active --> Paused : "user stop / abort / retry unavailable"
    Paused --> Active : "resume"
    BudgetLimited --> Active : "token_budget > tokensUsed"
    Active --> Complete : "accepted complete"
    Complete --> [*]
    Active --> Blocked : "three-turn safety block or blocked proposal"
    Blocked --> [*]
    UsageLimited --> Active : "provider quota recovers"
    UsageLimited --> Paused : "user stop"
```

**图表来源**
- [types.ts:30-120](file://packages/agent-modules/goal/src/types.ts#L30-L120)
- [types.ts:230-260](file://packages/agent-modules/goal/src/types.ts#L230-L260)

#### 跃迁点与 ObjectiveUpdate

| 跃迁 | 触发时机 | ObjectiveUpdate 负载特征 |
|---|---|---|
| `pending → active` | 首 turn 被 admitted | `goalId`、`sessionId`、`objective`、`status: active` |
| `active → budget_limited` | bound accounting 发现累计 token 达到 cap | `budgetDimension: token`，含 `tokensUsed`、`tokenBudget` |
| `active → usage_limited` | no-tool / no-progress breaker 触达阈值 | `reason: usage_limited(...)`，可能含 `usageRecoveryAtMs` |
| `active → paused` | 用户点击 stop、abort、retract、permission/plan/questionnaire 阻塞 | `status: paused`、`statusReason` |
| `active → blocked` | safety 策略拒绝、三次以上阻断或 worker blocked proposal | `status: blocked` |
| `active → complete` | `update_goal(mode=status, complete)` 通过 host CAS | 进入 final-reply 包装，再交给 verifier |
| verified met | verifier 返回 `met` | `completed`，附 lastVerification |
| verified not_met | verifier 返回 `not_met` 或 `impossible` | `blocked`，原因来自 failure-reason 映射 |

`renderObjectiveUpdatedPrompt` 在用户修改 objective 时渲染，变量包含新的 `{{objective}}`、`{{tokens_used}}`、`{{token_budget}}`、`{{remaining_tokens}}`，并把 budget 设为 `unlimited` 当 `tokenBudget` 为 `null` 或 ≤ 0。模板把 objective 放进 `<untrusted_objective>` 而不是高优先级标签，防止恶意 objective 劫持模型；`escapeXmlText` 只转义 `&`、`<`、`>`，不替代业务占位符。

`DEFAULT_OBJECTIVE_UPDATED_TEMPLATE` 的核心规则还包括：

- 只有在 updated objective 中**明确写出**数值型 cap 时才调用 `update_goal`；
- 不要把“尽快”“别太贵”等模糊用语解释成 cap；
- 单步级别的耗时/计数不算 goal 级别上限；
- 用户随 edit 设置的 runtime limit 不被 model 清除；
- 更新成功后用一句自然语言告知设置了哪些 caps；
- 除设置 limit 外，不得为了其它原因调用 `update_goal`。

**本节来源**
- [objective-updated.ts:1-69](file://packages/agent-modules/goal/src/objective-updated.ts#L1-L69)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [types.ts:230-260](file://packages/agent-modules/goal/src/types.ts#L230-L260)

### FinalReply：完成提案之后的最终包装

`final-reply.ts` 的职责不是替用户说话，而是把「模型已经声称完成」这件事收敛成一条不可替换、可审计的最终消息。

```mermaid
flowchart TD
    Proposal["update_goal(status=complete) 通过 CAS"] --> Instruction["返回 GOAL_FINAL_REPLY_INSTRUCTION"]
    Instruction --> WorkerTurn["worker 在本 turn 写 final reply"]
    WorkerTurn --> Empty{"响应中是否有 text 或 toolCall"}
    Empty -->|"是"| Continue["继续进入 verifier"]
    Empty -->|"否" AND Retried{"已重试过?"}
    Retried -->|"否"| Retry["发送 GOAL_FINAL_REPLY_RETRY_PROMPT"]
    Retry --> Empty
    Retried -->|"是"| Settle["settled 但仍走 settlement"]
    Continue --> Refuse["refuseToolCall(run)"]
    Refuse --> Result["返回 GOAL_COMPLETION_TOOL_REFUSAL"]
```

**图表来源**
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)

关键语义：

- `GOAL_FINAL_REPLY_INSTRUCTION` 要求模型声明 deliverable 文件和 delivery markup，并**不得声称已通过 verifier**。
- `GOAL_BUDGET_WRAP_UP_INSTRUCTION` 和 `GOAL_TOKEN_BUDGET_WRAP_UP_INSTRUCTION` 分别针对 work request 预算与 token 预算耗尽；前者鼓励用户新建 goal，后者允许用户提高或清空 token budget。
- `GOAL_COMPLETION_TOOL_REFUSAL` 是唯一放行前的拒绝理由，用于 `update_goal` 在内的后续工具调用。
- `isAcceptedGoalCompletionResult` 只能识别 `toolName === 'update_goal'`、details 带 `proposal.status === 'complete'` 且 `accepted === true` 的结果。
- 门控使用 `(sessionId + '\u0000' + turnId)` 作 key，并以 WeakMap 挂接 `run`，turn 结束后立即清理，不再泄漏宿主运行对象引用。
- `worksForGoal` 允许 host 把已删除 goal 的 turn 降格为普通 chat，使其不再被拒绝也不再重试。
- 响应解析容忍 `stopReason: 'error'` 和 `'aborted'` 跳过重试，避免在明显异常场景下盲目 retry。

`GOAL_FINAL_REPLY_RETRY_PROMPT` 使用 internal context wrapper 包裹，原因是它在历史中属于 runtime steering，不是用户对话的一部分。

**本节来源**
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)

### ReplyFingerprint：为何同一轮 reply 要去重

`reply-fingerprint.ts` 提供两类指纹：

| 函数 | 输入 | 输出 | 语义 |
|---|---|---|---|
| `fingerprintThreadGoalReply` | 可选回复文本 | `string \| undefined` | `<数字忽略hash>:<原文hash>` |
| `compareThreadGoalReplyFingerprints` | previous、next | `exact \| numbers_only \| different` | 两版指纹的比较结果 |
| `fingerprintThreadGoalToolCall` | `{name, arguments, result}` | `string` | 工具名 + 有序 argument 序列化 + result |

`fingerprintThreadGoalReply` 有两个设计约束：

1. **数字变化必须能被视为同一回复。** “已运行 80 分钟”和“已运行 81 分钟”在 no-progress breaker 中应该是“仍在重复”，否则会无限延长 `noProgressStreak`。因此先用正则把所有十进制数字序列替换成单字符 placeholder，再做前半部分哈希；后半部分保留 exact 文本哈希，以便 `numbers_only` 能区分“纯数字变化”和“语义变化”。
2. **`\r\n`、`\n` 和外层空白被归一化。** 不同平台换行和前后 trim 差异不应影响 no-progress 判断。

`previous === null` 时比较函数返回 `different`，表示还没有可比较的历史。此时即使 next 的内容只是数字变化，也不能说它是 repeat——因为首轮本来就没有 baseline。

`fingerprintThreadGoalToolCall` 对 object key 做稳定排序，但**不对 result 的数字做忽略**。原因是文件名、批号、ID、偏移量属于语义区分内容：`batch-1.json` 和 `batch-2.json` 是不同的文件，即使输出都是空。

为什么需要对同一轮 reply 去重：

- 断网重试或 queue replay 可能让已完成 turn 的 response 再次进入 breaker 判断；
- 只读轮询如 unchanged file listing 会产生“相同结果”；
- no-progress breaker 若把每次编号增量视为 new progress，会使 `noProgressStreak` 永不增长；
- no-tool breaker 需要区分 `used` / `repeated` / `rerun` / `absent` / `unknown`，而其中 repeated 与 rerun 都可能导致虚假 progress。

订阅者的幂等要求在这里非常具体：**不要只比较 `previous !== next`**。正确做法是：

1. 收到 `fingerprint` 与 streak；
2. 用 `compareThreadGoalReplyFingerprints(previous, fingerprint)` 得到三类结果；
3. 只有 `different` 才视为新成果；
4. `numbers_only` 应用于 no-progress 统计，但不代表应该再向用户播报一次同样的结果；
5. `exact` 表示完全相同的 observation，应在订阅层直接丢弃。

**本节来源**
- [reply-fingerprint.ts:1-75](file://packages/agent-modules/goal/src/reply-fingerprint.ts#L1-L75)
- [types.ts:330-400](file://packages/agent-modules/goal/src/types.ts#L330-L400)

## 依赖关系分析

goal 包遵循单向依赖：外层 host 依赖 goal 契约，goal 不反向依赖具体 host。

```mermaid
graph LR
    Types["types.ts"] --> StorePort["store-port.ts"]
    StorePort --> Types
    StorePort --> Types
    Index["index.ts"] --> Types
    Index --> StorePort
    Index --> Continuation["continuation.ts"]
    Index --> ObjectiveDigest["objective-digest.ts"]
    Index --> InternalCtx["internal-context-fragment.ts"]
    Index --> ReplyFP["reply-fingerprint.ts"]
    ObjectiveUpdated["objective-updated.ts"] --> InternalCtx
    ObjectiveUpdated --> Types
    BudgetLimit["budget-limit.ts"] --> InternalCtx
    BudgetLimit --> Types
    FinalReply["final-reply.ts"] --> InternalCtx
    ToolDefs["tool-defs.ts"] --> Index
    ToolImpls["tool-impls.ts"] --> ToolDefs
    LocalLifecycle["local-runtime lifecycle.ts"] --> Index
    LocalLifecycle --> GoalTypes["@mavis/goal"]
```

**图表来源**
- [index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)
- [types.ts:1-120](file://packages/agent-modules/goal/src/types.ts#L1-L120)
- [store-port.ts:1-40](file://packages/agent-modules/goal/src/store-port.ts#L1-L40)

### 直接与间接依赖

| 组件 | 直接依赖 | 间接风险 |
|---|---|---|
| `objective-updated` / `budget-limit` / `final-reply` | `internal-context-fragment` | 若更换 internal context tag 会同时影响三类 steer 消息 |
| `final-reply` | `internal-context-fragment` 及 `GoalFinalReplyGateOptions` | Gate 内部使用 WeakMap + Map，泄漏 risk 在 host 忘记 `endTurn` 时增加 |
| `reply-fingerprint` | `node:crypto` | crypto 失败应向上冒泡，不能在 no-progress loop 中吞错 |
| `lifecycle.ts` | `@mavis/goal`、events、time accounting、continuation、store | 是 goal 契约与实际 persistence 的第一处强耦合点 |

### 锁与并发边界

goal 状态写的关键 CAS 有三组：

1. `ThreadGoalPatchInput.rejectIfCurrentStatus`：防 model 用旧 turn 的 proposal 覆盖当前状态；
2. `rejectIfObjectiveChangedFrom`：防 model 用旧 objective 完成已被用户替换的新目标；
3. `rejectIfUpdatedAtChangedFrom`：防旧的 token budget mutation 覆盖 `get_goal` 之后发生的并行更新。

第 3 组还和 token 限制恢复在同一原子写入中，所以「恢复 budget_limited(token)」不会丢失 epoch 信息。`getGoalForResponse` 在 turn 绑定有效且包含 accounting 时会回读 authoritative store row，避免 projection 返回过期的 `tokensUsed`。

**本节来源**
- [store-port.ts:40-110](file://packages/agent-modules/goal/src/store-port.ts#L40-L110)
- [lifecycle.ts:120-210](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L120-L210)
- [final-reply.ts:110-174](file://packages/agent-modules/goal/src/final-reply.ts#L110-L174)

## 性能考虑

goal 包在设计上刻意回避 heavy I/O，把重量级逻辑留给 host：

- `index.ts` 的注释明确声明本 subpath IO-free；
- objective digest 只做固定 length SHA-256，复杂度 `O(n)`；
- reply fingerprint 做一次 `normalizePresentation`，两次 sha256，字符串拼接开销可控；
- `stableStringify` 对 object 做一次浅遍历 + key 排序，适合中等大小 tool arguments；
- `final-reply` 的门控 map 在 `endTurn` 后释放，不缓存 turn 生命结束后的数据；
- goal 状态中 `tokensUsed`、`timeUsedSeconds` 是运行累加值，projection 避免重新扫描历史，只需一次 store 读取。

真正需要关注的性能点是：

| 关注点 | 建议 |
|---|---|
| `tokenBudget` 过小而频繁进入 `budget_limited` | 预算应覆盖 input + cache read + output + 各次 retry |
| objective 过长 | 不在 goal 层截断，但可在上游校验后截断或分段传递，避免无谓滚动复制 |
| fingerprint 比较 | 不要在高频 SSE loop 里反序列化大 payload；key 应是 stable id |
| internal context 大量渲染 | 仅在发生状态切换或 objective 变更时渲染，不在每轮 turn 都生成 |
| verifier transcript | `evidence-brief.ts` 已限制 evaluator tail、transcript fallback 和 brief 字符数 |

**本节未直接分析代码，因此不提供章节来源。**

## 故障排查指南

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| 创建 goal 后立即抛出 `GOAL_CHANGED` 类 409 | `expectedGoalId` 与 current 不一致 | 检查是否先 `get_goal` 再 `update_goal` |
| `token_budget must be greater than accounted tokens` | 设置的 budget 小于或等于已有 `tokensUsed` | 先确认 full-usage accounting 是否已计入 cache read |
| `cannot resume this budget-limited goal by changing the token budget` | 原因为 `budget_limited(main_turn)` 或 `budget_limited(active_time)` | 这两种情况只能通过用户显式 action 恢复 |
| `cannot update the token budget of a complete goal` | goal 已达终态 | `complete` 不可逆 |
| verifier 一直返回 `inconclusive` | evaluator 调用失败或输出不是期望 JSON | 查看 `EvaluatorModelCallFailureCode` 与 `parseVerificationVerdictJson` 诊断 |
| final reply 被重复发送 | `delivery` 未使用 `goalId + updatedAt + statusReason` 幂等键 | 在订阅层补 key 去重 |
| no-progress never increases | 回复含单调递增序号，或被错误拆分成多条 message | 确认使用的是 `fingerprintThreadGoalReply` 而非原始文本 |
| budget summary 重复出现 | kickoff 恢复后 replay 了相同的 clientRequestId | clientRequestId 应由 goal id + decision epoch 派生 |

### 常见错误的传播路径

```mermaid
flowchart TD
    Caller["调用方"] --> Create["createGoal / patch"]
    Create --> Conflict{"CAS 失败?"}
    Conflict -->|"是"| Convert["转换为 409 或 specific error"]
    Convert --> Respond["currentGoal 返回给上层"]
    Conflict -->|"否"| Persist["写入 store"]
    Persist --> Event["emitStateTransition + handleChanged"]
    Event --> Deliver["delivery / SSE / TUI"]
    Deliver --> Idempotent{"订阅幂等?"}
    Idempotent -->|"否"| Duplicate["界面重复 / webhook 重复调用"]
    Idempotent -->|"是"| Stable["稳定视图"]
```

**图表来源**
- [lifecycle.ts:120-210](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L120-L210)
- [lifecycle.ts:300-360](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L300-L360)

**本节来源**
- [lifecycle.ts:120-210](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L120-L210)
- [lifecycle.ts:300-360](file://packages/local-runtime/src/thread-goal/lifecycle.ts#L300-L360)

## 结论

goal 模块并不是一次 agent 的执行引擎，而是一条精心设计的编排契约：

- `index.ts` 与 `types.ts` 定义了 state、binding、wait、token usage 和 verification 的稳定形态；
- `store-port.ts` 把 CRUD、预算边界检查和 verifier 结算收口为一个确定性的 host 契约；
- `tool-defs.ts` 保留 codex 工具名，同时用明确的 `mode` 与 field 白名单防止 completion/block 与 budget 模式混淆；
- `kickoff-identity.ts` 只负责来源标记与识别，把权限判定留在 host；
- `internal-context-fragment.ts` 保证所有 steering 消息都能进入 pi history 且不污染用户输入；
- `objective-digest.ts` 用确定性哈希替代易变摘要，成为 CAS 和 verifier 的共同锚；
- `objective-updated.ts` 与 `budget-limit.ts` 以安全 framing 告诉模型 objective 已是受限用户数据；
- `final-reply.ts` 保障 acceptance 之后不再有工具可以被调用，并在空响应场景下只做一次受控重试；
- `reply-fingerprint.ts` 用数字无关 half hash + exact half hash 把“数字增长”和“语义变化”分开，是 no-progress breaker 的基础。

对于初学者，记住一句话即可：**goal 的作用是先把 objective 变成一个有状态、可查询、可预算、可验证的对象，再把它的生命周期交给 host 决定是否继续。**

对于高级使用者，请遵守两条长期约束：

1. **订阅消息去重是功能需求，不是优化。** 使用 `goalId + status + statusReason + updatedAt + objectiveDigest` 作为幂等键；对 fingerprint 比较使用三分区语义，不要用原始字符串不等判断。
2. **goal 提供的 budget、limit 和 final reply 是宿主协作点。** model 只能提出或申请，host 才拥有最终持久化与 transition 裁决权。