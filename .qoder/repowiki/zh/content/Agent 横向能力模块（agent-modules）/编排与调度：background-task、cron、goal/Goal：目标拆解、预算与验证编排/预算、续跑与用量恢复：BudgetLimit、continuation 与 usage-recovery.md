# 预算、续跑与用量恢复：BudgetLimit、continuation 与 usage-recovery

<cite>
**本文引用的文件**   
- [budget-limit.ts](file://packages/agent-modules/goal/src/budget-limit.ts)
- [continuation.ts](file://packages/agent-modules/goal/src/continuation.ts)
- [objective-updated.ts](file://packages/agent-modules/goal/src/objective-updated.ts)
- [usage-recovery.ts](file://packages/agent-modules/goal/src/usage-recovery.ts)
- [verification-interrupted.ts](file://packages/agent-modules/goal/src/verification-interrupted.ts)
- [types.ts](file://packages/agent-modules/goal/src/types.ts)
- [prompt.ts](file://packages/local-runtime/src/thread-goal/prompt.ts)
- [continuation.ts](file://packages/local-runtime/src/thread-goal/continuation.ts)
- [settlement-transitions.ts](file://packages/local-runtime/src/thread-goal/settlement-transitions.ts)
- [settlement.ts](file://packages/local-runtime/src/thread-goal/settlement.ts)
- [store-bound-settlement.ts](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts)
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

goal 模块的 `BudgetLimit`、`Continuation` 与 `UsageRecovery` 共同承担三类职责：

- 用 token、turn、时长等指标把 goal 的资源消耗限制在可预期范围内；
- 在进程重启或外部干预后，根据持久化快照把目标继续执行下去；
- 用量统计不会因为崩溃而清零，避免超额行为被“重置”掩盖。

这些机制都围绕 `ThreadGoalState` 这个持久化状态展开。token、turn、时长、预算、使用量和恢复时间点都落盘，因此它们既是内存中的运行条件，也是恢复时的权威数据源。

## 项目结构

与预算、续跑和用量恢复直接相关的文件分为两层：

- `packages/agent-modules/goal/src` 是 goal 的核心实现，包含预算提示、续跑提示模板、用量恢复策略以及 verification 中断语义；
- `packages/local-runtime/src/thread-goal` 是本地运行时对 goal 的生命周期编排，负责真正把预算变更写入数据库、触发后续 turn、处理结算阶段和恢复调度。

```mermaid
graph TB
    A["goal 模块<br/>packages/agent-modules/goal/src"] --> B["本地运行时 goal 编排<br/>packages/local-runtime/src/thread-goal"]
    C["类型与状态<br/>types.ts"] --> D["预算提示<br/>budget-limit.ts"]
    C --> E["用量恢复<br/>usage-recovery.ts"]
    C --> F["verification 中断<br/>verification-interrupted.ts"]
    A --> G["续跑提示模板<br/>continuation.ts"]
    H["提示渲染<br/>local prompt.ts"] --> A
    I["续跑编排<br/>local continuation.ts"] --> B
    J["预算结算<br/>store-bound-settlement.ts"] --> B
    K["结算状态迁移<br/>settlement-transitions.ts"] --> B
    L["结算流水线<br/>settlement.ts"] --> B
```

**图表来源**
- [types.ts:1-200](file://packages/agent-modules/goal/src/types.ts#L1-L200)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [continuation.ts:1-153](file://packages/agent-modules/goal/src/continuation.ts#L1-L153)
- [prompt.ts:1-136](file://packages/local-runtime/src/thread-goal/prompt.ts#L1-L136)
- [continuation.ts:1-160](file://packages/local-runtime/src/thread-goal/continuation.ts#L1-L160)
- [store-bound-settlement.ts:1-200](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L1-L200)

**章节来源**
- [types.ts:1-200](file://packages/agent-modules/goal/src/types.ts#L1-L200)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [continuation.ts:1-153](file://packages/agent-modules/goal/src/continuation.ts#L1-L153)

## 核心组件

### BudgetLimit

预算限制由三部分协作完成：

1. **维度判断**：`firstExceededBudget` 按顺序比较 token、mainTurn、activeSeconds 是否达到上限，命中后返回对应的 dimension；
2. **原子写库**：`bumpThreadGoalBoundUsage` 在同一短事务中更新 `tokensUsed`、`turnsUsed`、`timeUsedSeconds`，并在进入 `budget_limited` 时切换 `status` 与 `statusReason`；
3. **用户可见结果**：如果预算来自 token，结算阶段会安排一个 budget-summary turn，通过 `renderBudgetLimitPrompt` 渲染说明性提示。

需要特别注意：**budget-limited(token)** 是唯一可通过显式 `update_goal` 提升 token_budget 后重新激活的状态；其他 budget exhaustion（main turn、active time）不会通过 token_budget 编辑恢复。

**章节来源**
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [store-bound-settlement.ts:186-218](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L186-L218)
- [settlement.ts:340-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L340-L360)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)

### Continuation

`GoalContinuation` 负责 goal 从开始到结束的自动继续流程。它维护以下关键状态和能力：

- 初始 kickoff 协调器，确保一条一次性 kickoff turn 只被消费一次；
- 基于 epoch 的 rearm 机制，处理 user patch、objective 修改或 request queue dispatch 造成的断点续跑；
- `maybeKick`、`submitActiveContinuation`、`shouldRecoverActive` 组合出“当前应否继续下一 turn”的判断；
- `handleChanged` 将 store event、prompt 覆盖、rearm 信号与 continuation pipeline 连接起来。

对于续跑，关键设计是**只追加简短 hint**：kickoff 契约在首次 turn 中完整注入，后续 continuation turn 只附加 `CONTINUATION_HINT` 或 `NO_PROGRESS_NUDGE`。这使对话历史更稳定，也降低每个 turn 的系统消息体积。

**章节来源**
- [continuation.ts:1-160](file://packages/local-runtime/src/thread-goal/continuation.ts#L1-L160)
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)
- [continuation.ts:1-232](file://packages/agent-modules/goal/src/continuation.ts#L1-L232)

### UsageRecovery

用量恢复不是通用重试逻辑，而是专为“账户配额耗尽后凭时间自然恢复”设计的单一决策：

- `THREAD_GOAL_AUTO_RECOVERABLE_USAGE_REASON` 限定只有 `usage_limited(provider_quota)` 符合自动恢复形态；
- `normalizeUsageRecoveryAtMs` 拒绝 null、undefined、非安全整数、已过时或超出最长恢复窗口的恢复时间戳；
- `isAwaitingUsageRecovery` 做形状检查；
- `usageRecoveryDelayMs` 计算还需等待多少毫秒，已过期时返回 `0`，不可自动恢复时返回 `undefined`。

最长恢复窗口为 8 天，远大于实际 provider 的五小时/周滚动窗口，目的是容忍时钟偏移和 provider 取整，同时避免恶意时间戳永久 park goal。

**章节来源**
- [usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)

### VerificationInterrupted

`VerificationInterrupted` 不是普通 completion 失败，而是**验证未完成就被打断**。相关语义包括：

- `ThreadGoalVerificationInterruptedReason` 匹配 `paused(verifier_*)` 与 `paused(route_unavailable)`；
- `isVerificationInterruptedReason` 用于区分正常完成与被中断；
- `renderVerificationInterruptedNotice` 生成一次性 notice，告诉 worker：上次验证没有 verdict，不能静默重跑，需要重新检查并再次提交 completion。

上层通过 `status === 'complete'` 与普通 `paused*` 区分正常完成与验证中断。被中断后 resume 走正常 working turn，而不是立刻重新 dispatch 同一个验证。

**章节来源**
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)
- [types.ts:80-160](file://packages/agent-modules/goal/src/types.ts#L80-L160)

## 架构总览

下图展示预算判定如何从 token 计费流进入数据库，再影响 continuation loop 的行为：

```mermaid
sequenceDiagram
    participant Worker as "Goal main-worker Turn"
    participant Settlement as "GoalSettlement"
    participant DB as "store-bound-settlement"
    participant Store as "线程 goal store"
    participant Prompt as "prompt.ts"
    participant Cont as "GoalContinuation"

    Worker->>Settlement: "recordTurnAccounting(tokens)"
    Settlement->>DB: "bumpThreadGoalBoundUsage(delta, limits)"
    DB->>Store: "UPDATE tokens_used / turns_used / time_used_seconds / status"
    Store-->>DB: "新行状态"
    DB-->>Settlement: "decisionEpoch + transitioned"
    Settlement->>Prompt: "prepareGoalPrompt('budget-limit')"
    Prompt-->>Cont: "budget-limit 提示文本"
    Cont->>Store: "enqueueBudgetLimitSummary()"
    Cont->>Store: "后续 continuation enqueue"
```

**图表来源**
- [settlement.ts:80-160](file://packages/local-runtime/src/thread-goal/settlement.ts#L80-L160)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [prompt.ts:40-136](file://packages/local-runtime/src/thread-goal/prompt.ts#L40-L136)
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)

## 详细组件分析

### 预算模型

#### 支持的指标

goal 支持三类预算维度：

| 指标 | 字段 | 含义 | 超限后的状态 |
|---|---|---|---|
| token | `tokensUsed >= tokenBudget` | 以 turn 为单位累加的 token 消耗 | `budget_limited(token)` |
| turn | `turnsUsed >= mainTurns` | 主执行 turn 数量 | `budget_limited(main_turn)` |
| active time | `timeUsedSeconds >= activeTime` | 每个 turn 的执行秒数累计 | `budget_limited(active_time)` |

token 来自工具调用和 LLM 请求的归一化统计；main turn 只在 admitted turn 中计数；active time 来自 turn timing，不包含 idle。

#### 判定时机

预算判定发生在 `bumpThreadGoalBoundUsage` 的同一个短事务里。它的输入是本轮 delta，包括：

- `delta.tokens`：本次 turn 消耗的 token；
- `delta.activeSeconds`：本轮 turn 的 active time；
- `delta.mainTurns`：仅主执行 turn 才计入。

判定位置是 `firstExceededBudget`。一旦某个维度命中，`status` 变为 `budget_limited`，`statusReason` 为对应的 `budget_limited(dimension)`。

#### 预算耗尽后的中止方式

这里没有统一的 JS `BudgetExceeded` 抛出点。系统采用**状态+事务**方式：

1. `tokensUsed >= tokenBudget` 时立即转态；
2. 调用方读到新的 `status === 'budget_limited'`；
3. settlement 阶段判断已是 `budget_limited` 时，若尚未写入 budget-summary，则排队预算总结 turn；
4. 随后 continuation loop 只看 `CONTINUATION_STATUSES = ['active']`，所以不再自动继续工作。

因此，“中止”在 code level 表现为**状态跃迁**，而不是 exception。对上层而言，`status === 'budget_limited'` 就是“budget 已耗尽且不应继续”。

#### 配置覆盖方式

默认预算值来自 objective 本身或 host 配置的 limit tri-state。`DEFAULT_GOAL_CONTINUATION_TEMPLATE` 要求 model：

- 当 objective 中出现明确数值上限时，才设置 goal 自身的 cap；
- 不应对模糊表述如“尽快”推断预算；
- 已通过 update_goal 设置的 goal 级别预算由运行时保留；
- 若未设置 goal 级 cap，则由全局 default 生效。

运行时侧通过 `effectiveGoalBudgetLimits(goal, configGetter)` 把 goal 级别的 token/request/activeSeconds 与 host 配置合并，作为 `bumpThreadGoalBoundUsage` 的 limits 传入。

#### budget-limited 的恢复边界

| 情况 | 能否恢复到 active | 恢复入口 |
|---|---:|---|
| `budget_limited(token)` | 可以，但只能由显式 `update_goal` 调高 token_budget 后放行 | REST 显式预算编辑 |
| `budget_limited(main_turn)` | 不可以 | — |
| `budget_limited(active_time)` | 不可以 | — |
| `blocked` | 用户可以 resume | `/goal resume` |
| `usage_limited(provider_quota)` | 可由 scheduler 按 recoveryAtMs 自动 resume | usage-recovery |

**章节来源**
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [store-bound-settlement.ts:186-218](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L186-L218)
- [settlement.ts:340-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L340-L360)
- [continuation.ts:1-232](file://packages/agent-modules/goal/src/continuation.ts#L1-L232)
- [types.ts:201-260](file://packages/agent-modules/goal/src/types.ts#L201-L260)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)

### 续跑机制

#### snapshot 与 checkpoint 的载体

延续所需的最小信息不是整个 conversation，而是 `ThreadGoalState` 中的持久字段，包括：

- `goalId`、`sessionId`、`objective`、`updatedAt`；
- `status`、`statusReason`；
- `tokensUsed`、`turnsUsed`、`timeUsedSeconds`；
- `tokenBudget`、`requestLimit`、`activeSecondsLimit`；
- `noProgressStreak`、`noToolStreak`；
- `lastVerification`、`lastWorkerProposal`；
- `executionWait`、`usageRecoveryAtMs`。

这些字段构成 goal 在当前进程的“最近 snapshot”。`updated_at_ms` 同时是 admission decision epoch：写入它会退休正在执行的 turn，保证同一时刻只有一个 writer 决定下一步。

#### checkpoint 写入时机

checkpoint 在预算写回时最集中地发生。`bumpThreadGoalBoundUsage` 每次 turn 结束都会写：

- `tokens_used`；
- `turns_used`；
- `time_used_seconds`；
- `status`；
- `status_reason`；
- `updated_at_ms`。

此外，`settleThreadGoalBoundTurn` 在 status 决策成功时也会写入 `status`、`status_reason`、`updated_at_ms` 以及可选的 `last_worker_proposal`。

#### 读取失败的降级策略

续跑的降级策略是**幂等重建而非猜测**：

- `submitActiveContinuation` 首先 read-by-session，如果不存在或 `status !== 'active'`，直接返回 `not-continuable`；
- prompt 构建失败会被上报为 failure，但不会让上游误认为 continuation 已成功提交；
- initial kickoff 有 `pending → enqueued → consumed` 三态，已 consumed 的 snapshot 不会重复投递；
- rearm 用 sessionId 观察最新 generation，防止跨 epoch 写出重复 follow-up turn；
- `drainContinuationRearm` 是专门针对“epoch advance 后缺少 follow-up”的重建路径，它在 claim marker 之前进入，避免删除更新 generation 装上的 arm。

#### 断点续跑与 request-stop 的冲突

request-stop 的体现不在单独的中断文件中，而是在 stop 语义上：

- settlement 的 `stage3ClassifyTerminal` 会把 `aborted` 转为 stopped，reason 为 `turn_aborted`；
- 此时不推进 budget-crossing 生命周期，也不会安排后续 active continuation；
- `GoalContinuation.handleChanged` 对 deleted 或 complete 的情况会清理 rearm、prompt coordinator、initial kickoff 和 time accounting；
- 若 goal 被 delete，还会通知 abort verification，并把 `goal_deleted` 作为 verifier 中止 reason；
- rearm 的 observe/drain 组合保证：旧 generation 的 continuation item 不会覆盖新 epoch 的请求，从而避免“上一个请求已经 reset，但又提交了旧的后续 turn”。

```mermaid
flowchart TD
    Start(["turn 结束"]) --> Read["读 goal 快照"]
    Read --> Exists{"goal 存在?"}
    Exists -->|否| NoGoal["返回 missing_goal"]
    Exists -->|是| WriteUsage["写 tokens / turns / active time"]
    WriteUsage --> CheckBudget{"任一预算维度到达上限?"}
    CheckBudget -->|是| ToBudget["status = budget_limited<br/>reason = budget_limited(dimension)"]
    CheckBudget -->|否| KeepStatus["保持原 status"]
    ToBudget --> Summary["可能排队 budget-summary turn"]
    Summary --> ContinueLoop{"status == active?"}
    KeepStatus --> ContinueLoop
    ContinueLoop -->|是| NextTurn["安排下一 turn"]
    ContinueLoop -->|否| Stop(["不再自动续跑"])
```

**图表来源**
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [store-bound-settlement.ts:186-218](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L186-L218)
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)

**章节来源**
- [continuation.ts:1-160](file://packages/local-runtime/src/thread-goal/continuation.ts#L1-L160)
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [settlement.ts:310-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L310-L360)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)

### 用量恢复

#### 为什么需要用量恢复

account quota 恢复是一种“时间驱动”的能力恢复。如果 process restart 后不保存恢复时间，系统无法判断当前仍处于 provider 的 account window 内还是窗口已结束。最简单的错误做法是把 `tokensUsed` 置零重新开始：这会破坏预算语义，让原本已经超额的 goal 在重启后获得全新的预算。

因此 `usageRecoveryAtMs` 的设计目标是：**把“还能不能自动继续”这个问题做成纯函数决策**，使 settle path、scheduler 和重启后能做出一致判断。

#### 恢复数据来源

恢复数据最终来源于 `ThreadGoalState.usageRecoveryAtMs`：

- 该字段只应在 `status === 'usage_limited'` 且 `statusReason === 'usage_limited(provider_quota)'` 时有效；
- 读路径会对其他状态强制为 `null`，避免陈旧行让 completed/paused/replaced 的 goal 被错误 schedule；
- 提供者报告的具体 reset 时间由宿主写入，本模块只负责校验；
- 若没有可信 recovery time，则视为 `null`，只能通过显式用户操作 resume。

#### 恢复失败的回退行为

恢复模块没有尝试猜回退值：

- null、undefined、非安全整数、过去时间、非有限 nowMs、超过 8 天的未来时间全部返回 undefined；
- 调用方必须把 undefined 理解为“无自动恢复”，不能替换成默认值；
- `usageRecoveryDelayMs` 返回 `undefined` 表示 goal 不具备自动恢复资格；
- 返回值 `0` 表示已经过了恢复时间，调用方应立即 resume 而不是重新挂计时器；
- `usage_limited(rate_limit)` 不被视为 recoverable，因为它通常是短周期节流，没有可靠 account window 重置。

注意文档任务中提到的 store / event-log 属于宿主的持久层契约，`usage-recovery.ts` 自身只暴露纯函数 API。任何具体存储后端应以本模块返回值为唯一决策依据，不应自行估算恢复时间。

```mermaid
flowchart TD
    Start(["恢复查询"]) --> Candidate["取出 candidate 恢复时间"]
    Candidate --> IsNull{"null 或 undefined?"}
    IsNull -->|是| NoAuto["返回 undefined<br/>不可自动恢复"]
    IsNull -->|否| SafeInteger{"安全整数?"}
    SafeInteger -->|否| NoAuto
    SafeInteger -->|是| FiniteNow{"nowMs 有限?"}
    FiniteNow -->|否| NoAuto
    FiniteNow -->|是| Passed{"候选时间 ≤ nowMs?"}
    Passed -->|是| NoAuto
    Passed -->|否| Horizon{"超过 8 天?"}
    Horizon -->|是| NoAuto
    Horizon -->|否| Delay["返回 max(0, candidate - nowMs)"]
```

**图表来源**
- [usage-recovery.ts:30-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L30-L93)

**章节来源**
- [usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)
- [settlement-transitions.ts:45-60](file://packages/local-runtime/src/thread-goal/settlement-transitions.ts#L45-L60)

### 中断形态

#### VerificationInterrupted 的结构

`verification-interrupted.ts` 提供：

- `ThreadGoalVerificationInterruptedReason`：受约束于现有 `ThreadGoalStatusReason` 中以 `paused(verifier_*)` 开头或由 `paused(route_unavailable)` 组成的原因；
- `isVerificationInterruptedReason(reason)`：用于把“验证被打断”从普通 paused/complete 中筛出；
- `renderVerificationInterruptedNotice(reason)`：作为一次性 internal context notice 写在第一次 working turn 里，说明：
  - 上一次验证没有 verdict；
  - 不会自行重跑；
  - 之前的 completion proposal 不再成立；
  - 需要重新检查 objective，满足后再提交，host 会再次验证。

#### 何时抛出

验证中断的可能触发点包括：

- verifier timeout；
- protocol 或 runtime 异常；
- verifier 自身预算耗尽；
- route unavailable；
- verifier aborted；
- capability unusable。

这些原因集中在 `ThreadGoalStatusReason` 的 `paused*` 集合中，而不是普通 completion 完成。

#### 上层如何区分正常完成与被中断

| 判断 | 条件 | 行为 |
|---|---|---|
| 正常完成 | `status === 'complete'` | goal 终止，不再续跑 |
| 验证中断 | `statusReason` 匹配 `paused(verifier_*)` 或 `paused(route_unavailable)` | resume 为普通 working turn，附带 interrupted notice |
| 预算耗尽 | `status === 'budget_limited'` | 不再自动续跑，仅 `budget_limited(token)` 可由显式预算编辑恢复 |
| 配额暂停 | `status === 'usage_limited'` | provider_quota 可由 scheduler 按 `usageRecoveryAtMs` 自动 resume |
| 手动暂停 | `paused(user_requested)` | 用户控制 resume |

被中断后 resume 的关键语义是：**resume 不等于 retry verification**。新版本 proposal 会被正常验证一次，但已经中断的旧 verdict 不能继续使用。

**章节来源**
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)
- [types.ts:80-160](file://packages/agent-modules/goal/src/types.ts#L80-L160)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)

### 组合流程示例

下面描述一个端到端时序：设置预算 → 长时间运行中途崩溃 → 重启续跑 → 预算耗尽或正常结束。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Host as "Host 调度器"
    participant Store as "thread_goal store"
    participant Goal as "goal run"
    participant Budget as "预算结算"
    participant Recover as "usage-recovery"

    Client->>Store: "创建 goal 并设置 token_budget"
    Store->>Host: "thread_goal.created"
    Host->>Goal: "启动 initial kickoff"
    Goal->>Budget: "每轮 turn 记录 tokens / activeSeconds / mainTurns"
    Budget->>Store: "bumpThreadGoalBoundUsage"

    Note over Goal,Store: "长时间运行中进程崩溃<br/>snapshot 已由最后一次 write 持久化"

    Host->>Store: "进程启动后读取 goal 快照"
    Store-->>Host: "tokensUsed / updatedAt / usageRecoveryAtMs"
    Host->>Goal: "shouldRecoverActive"
    Goal->>Goal: "selectPrompt(recovery 或 continuation)"
    Goal->>Store: "enqueue next turn"

    alt "provider_quota 已恢复"
        Host->>Recover: "normalizeUsageRecoveryAtMs + usageRecoveryDelayMs"
        Recover-->>Host: "delay <= 0 或 undefined"
        Host->>Store: "resume usage_limited goal"
    else "尚未恢复"
        Host->>Recover: "usageRecoveryDelayMs"
        Recover-->>Host: "duration > 0"
        Host->>Host: "等待 provider 恢复时间"
    end

    Goal->>Budget: "继续累积 usage"
    Budget->>Store: "到达 token_budget → budget_limited"
    Store-->>Client: "goal 不再自动续跑"

    opt "正常完成"
        Goal->>Store: "status = complete"
        Store-->>Client: "terminal status"
    end
```

**图表来源**
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)
- [settlement.ts:310-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L310-L360)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [usage-recovery.ts:30-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L30-L93)

这个序列体现了三点约束：

1. 崩溃后恢复的依据是持久化的 `tokensUsed`、`turnsUsed`、`timeUsedSeconds`、`usageRecoveryAtMs` 与 `status`，而不是重新计数；
2. 预算继续按 `>=` 判定，而不是从零点重新开始；
3. budget_summary、budget-limited(token) 恢复、usage_limited(provider_quota) 自动 resume 三者各自有独立恢复通道，不能互相替代。

**章节来源**
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)
- [settlement.ts:310-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L310-L360)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [usage-recovery.ts:30-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L30-L93)

## 依赖关系分析

budget、continuation 和 usage-recovery 之间的主要依赖如下：

```mermaid
graph LR
    Types["goal/types.ts<br/>ThreadGoalState"] --> BudgetModule["goal/budget-limit.ts"]
    Types --> Recovery["goal/usage-recovery.ts"]
    Types --> Interrupt["goal/verification-interrupted.ts"]
    Types --> ContinuationModule["goal/continuation.ts"]
    PromptRender["runtime/prompt.ts"] --> ContinuationModule
    PromptRender --> BudgetModule
    StoreBound["runtime/store-bound-settlement.ts"] --> PromptRender
    Settlement["runtime/settlement.ts"] --> StoreBound
    Settlement --> ContinuationModule
    Transition["runtime/settlement-transitions.ts"] --> Settlement
```

**图表来源**
- [types.ts:1-200](file://packages/agent-modules/goal/src/types.ts#L1-L200)
- [prompt.ts:1-136](file://packages/local-runtime/src/thread-goal/prompt.ts#L1-L136)
- [settlement.ts:1-160](file://packages/local-runtime/src/thread-goal/settlement.ts#L1-L160)
- [settlement-transitions.ts:1-60](file://packages/local-runtime/src/thread-goal/settlement-transitions.ts#L1-L60)
- [store-bound-settlement.ts:1-200](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L1-L200)

耦合特征如下：

| 组件 | 主要耦合 | 松耦合点 |
|---|---|---|
| BudgetLimit | 依赖 `ThreadGoalState` 的 usage 字段及 `ThreadGoalBudgetLimits` | `renderBudgetLimitPrompt` 只关心 objective/time/tokens/tokenBudget 的 subset |
| Continuation | 依赖 store、gates、rearm、promptCoordinator 与 external enqueue API | `selectPrompt` 和 `maybeKick` 通过函数接口解耦下游 turn 队列 |
| UsageRecovery | 不直接读写 db，只做 pure function 决策 | 输入输出完全由 state field 与 number ms 描述 |
| VerificationInterrupted | 与 `ThreadGoalStatusReason` 类型强绑定 | 判断函数和渲染函数分离，便于单元测试 |

潜在风险点在于 continuation 对外部 `enqueuePostTurnContinuation`、`startContinuationTurn` 和 `steerContinuationTurn` 的依赖。若外部 queue 不可用，会回到 `unavailable`，并由 `reportFailure` 上报；但内部仍需保证 rearm 与 checkpoint 的一致性，否则会丢失后续 turn。

**章节来源**
- [continuation.ts:1-160](file://packages/local-runtime/src/thread-goal/continuation.ts#L1-L160)
- [usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [prompt.ts:1-136](file://packages/local-runtime/src/thread-goal/prompt.ts#L1-L136)

## 性能考虑

预算和续跑机制的设计明显偏向“低开销高频决策”：

- 预算维度检查是 O(1) 的顺序比较；
- 事务只涉及少量整数字段更新，避免读取 large JSON；
- continuation 不复制完整 conversation，只追加短 hint；
- `submittedBudgetLimitSummaries`、rearm Set、promptCoordinator 等内存状态用于避免重复 summary、重复 prompt 重建和重复 follow-up；
- 恢复时间窗口为固定常数，不做远程计算；
- token、turn、active time 都是单调非负整数，比较稳定，不需要复杂排序。

代价是：budget summary turn 仍会额外产生一轮模型调用；rearm、epoch 和 continuation queue 之间需要 careful handling，否则可能出现重复 follow-up 或断点遗漏。

[本节为通用性能讨论，不直接分析具体文件]

## 故障排查指南

### 问题一：预算阈值配得过小导致频繁中断

**现象**

goal 在每个 short step 后就变成 `budget_limited`，或者预算 summary turn 很快出现。

**排查步骤**

1. 查看 goal 的 `tokensUsed`、`turnsUsed`、`timeUsedSeconds` 是否与 objective 的工作量匹配；
2. 确认预算来自 objective 自身 cap、host 默认值，还是测试用例覆盖；
3. 检查 `statusReason` 是 `budget_limited(token)`、`main_turn` 还是 `active_time`，不同 dimension 的恢复能力不同；
4. 如果是 token 预算，确认是否通过显式 `update_goal` 调整了 `token_budget`；
5. 不要在 objective 中使用“尽快”“别太贵”之类模糊表述来期望系统推断 exact cap。

**章节来源**
- [continuation.ts:1-232](file://packages/agent-modules/goal/src/continuation.ts#L1-L232)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [store-bound-settlement.ts:186-218](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L186-L218)

### 问题二：续跑数据缺失导致从头重来

**现象**

重启后 goal 似乎忘记已完成的工作，又从零开始。

**排查要点**

1. 确认崩溃前至少有一次 successful `bumpThreadGoalBoundUsage` 或 `settleThreadGoalBoundTurn`，因为这是 checkpoint 的主要来源；
2. 检查 `updated_at_ms` 是否是有效的 epoch，避免因 stale 决策直接停止 new runner；
3. 确认 `objective`、`tokensUsed`、`turnsUsed`、`timeUsedSeconds` 未被外部 SQL 或兼容层重写为 0；
4. 如果 goal 已经是 `budget_limited`、`complete` 或 `blocked`，`shouldRecoverActive` 应返回 false，不应强行续跑；
5. 若 initial kickoff snapshot 没有成为 consumed，要检查 `pending/enqueued/consumed` 三态以及 initialKickoff reconcile 是否上报 failure；
6. 如果 objective 刚被修改过，优先看 `recovery` 或 `objective-updated` 提示是否被正确构造。

**章节来源**
- [continuation.ts:280-467](file://packages/local-runtime/src/thread-goal/continuation.ts#L280-L467)
- [prompt.ts:40-136](file://packages/local-runtime/src/thread-goal/prompt.ts#L40-L136)
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)

### 问题三：用量恢复后仍然超限

**现象**

provider 账户配额已恢复，但 goal 仍报 `usage_limited` 或不自动继续。

**排查要点**

1. `statusReason` 必须是 `usage_limited(provider_quota)`；`usage_limited(rate_limit)` 不会被自动恢复；
2. `usageRecoveryAtMs` 是否为有效未来时间；null、过期或非整数会被判为不可自动恢复；
3. 恢复时间是否超过 8 天阈值；
4. 启动时的 `nowMs()` 是否有限；
5. 如果宿主在 provider 恢复前就写入 `usage_limited`，应依靠 `usageRecoveryDelayMs` 返回正值等待，而不是跳过恢复检查；
6. 注意 `usageRecoveryAtMs` 只在 `usage_limited(provider_quota)` 场景下有效，其他状态读路径会强制为 `null`。

**章节来源**
- [usage-recovery.ts:30-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L30-L93)
- [types.ts:260-466](file://packages/agent-modules/goal/src/types.ts#L260-L466)
- [settlement-transitions.ts:45-60](file://packages/local-runtime/src/thread-goal/settlement-transitions.ts#L45-L60)

### 问题四：verification 中断后被当作正常完成

**现象**

日志中出现验证异常，但最终却显示完成，或反复出现中断。

**排查要点**

1. 检查 `status` 是否真的是 `complete`；
2. 如果 `statusReason` 是 `paused(verifier_timeout)`、`paused(verifier_protocol)`、`paused(verifier_runtime)`、`paused(verifier_budget)`、`paused(verifier_capability)`、`paused(verifier_aborted)` 或 `paused(route_unavailable)`，应按 verification interrupted 处理；
3. 不要直接在 resume 时重新运行上一份验证；应重新进入 working turn，待新 proposal 满足 objective 后再提交；
4. 如需向 worker 说明上次中断原因，使用 `renderVerificationInterruptedNotice(reason)`。

**章节来源**
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)
- [types.ts:80-160](file://packages/agent-modules/goal/src/types.ts#L80-L160)

### 问题五：budget-summary turn 重复或缺失

**现象**

goal 进入 `budget_limited` 后，要么看不到解释性 summary，要么出现重复 budget summary turn。

**排查要点**

1. settlement 只会在 `context.goal.status === 'budget_limited'` 且 `boundTurn.kind !== 'budget-summary'` 时入队；
2. 已存在的 `submittedBudgetLimitSummaries` Set 会阻止重复 summary；
3. 如果是 stale charge，只写 usage 并保留 decision epoch，不得改变 running turn；
4. 若是 budget-crossing stale charge，则允许 advance decision epoch，因为这时确实发生了生命周期过渡。

**章节来源**
- [store-bound-settlement.ts:40-180](file://packages/local-runtime/src/thread-goal/store-bound-settlement.ts#L40-L180)
- [settlement.ts:340-360](file://packages/local-runtime/src/thread-goal/settlement.ts#L340-L360)

## 结论

goal 的预算、续跑和用量恢复不是三个独立补丁，而是一套统一契约：

- 预算通过 `tokensUsed >= tokenBudget`、turn 数和 active time 在单条数据库事务中被判定；
- 超时或被中断的 goal 由 `status` 和 `statusReason` 表达，而不是靠全局 exception；
- continuation 通过 `updated_at_ms` 快照和 brief continuation hint 实现幂等续跑；
- `usageRecoveryAtMs` 把“什么时候可以再继续”交给纯函数决定，避免进程重启后用量计数器清零带来的预算漏洞；
- `VerificationInterrupted` 明确区分正常完成与“验证未完成”，避免自动化误把未决验证当成可用结论。

调试时最实用的三条主线是：先看 `status` 与 `statusReason`，再看 `tokensUsed` / `turnsUsed` / `timeUsedSeconds` 与 `usageRecoveryAtMs` 是否真实持久化，最后检查 continuation 的 epoch、rearm 和 queue dispatch 是否有重复或丢弃。

[本节为总结，不直接分析具体文件]