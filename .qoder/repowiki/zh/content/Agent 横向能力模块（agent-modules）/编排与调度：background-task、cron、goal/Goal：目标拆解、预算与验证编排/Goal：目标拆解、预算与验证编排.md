# Goal：目标拆解、预算与验证编排

<cite>
**本文档引用的文件**
- [index.ts](file://packages/agent-modules/goal/src/index.ts)
- [types.ts](file://packages/agent-modules/goal/src/types.ts)
- [store-port.ts](file://packages/agent-modules/goal/src/store-port.ts)
- [kickoff-identity.ts](file://packages/agent-modules/goal/src/kickoff-identity.ts)
- [internal-context-fragment.ts](file://packages/agent-modules/goal/src/internal-context-fragment.ts)
- [objective-digest.ts](file://packages/agent-modules/goal/src/objective-digest.ts)
- [objective-updated.ts](file://packages/agent-modules/goal/src/objective-updated.ts)
- [final-reply.ts](file://packages/agent-modules/goal/src/final-reply.ts)
- [continuation.ts](file://packages/agent-modules/goal/src/continuation.ts)
- [budget-limit.ts](file://packages/agent-modules/goal/src/budget-limit.ts)
- [usage-recovery.ts](file://packages/agent-modules/goal/src/usage-recovery.ts)
- [reply-fingerprint.ts](file://packages/agent-modules/goal/src/reply-fingerprint.ts)
- [tool-defs.ts](file://packages/agent-modules/goal/src/tool-defs.ts)
- [tool-impls.ts](file://packages/agent-modules/goal/src/tool-impls.ts)
- [verifier-port.ts](file://packages/agent-modules/goal/src/verification/verifier-port.ts)
- [subagent.ts](file://packages/agent-modules/goal/src/verification/subagent.ts)
- [evaluation-adapter.ts](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts)
- [evidence-brief.ts](file://packages/agent-modules/goal/src/verification/evidence-brief.ts)
- [transcript-window.ts](file://packages/agent-modules/goal/src/verification/transcript-window.ts)
- [verification-policy.ts](file://packages/agent-modules/goal/src/verification/verification-policy.ts)
- [verification-interrupted.ts](file://packages/agent-modules/goal/src/verification-interrupted.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

goal 模块（`@mavis/goal`）在代码库中承担"线程级原子目标"的职责：把一个高层 objective 拆解为可执行子任务，并在结束时保证结果可验证。它被设计为 **IO-free** 的纯能力层——类型模型、持久化端口、LLM 工具定义与实现、续跑提示渲染都集中在本包内；具体的 SQLite 存储、HTTP 路由、SSE 事件等宿主侧实现放在 `local-runtime/...` 与 `thread-goal/` 相关文件中。

模块对外暴露三类契约：

- **状态模型**：`GoalHandle`、`GoalState`、`ObjectiveUpdate`、`BudgetLimit`、`StorePort` 等（在源码中以 `ThreadGoal*` 前缀命名），描述目标的 4 态生命周期、用量统计与变更边界。
- **工具面**：`create_goal` / `update_goal` / `get_goal` 三个工具的定义与实现，向子代理暴露"创建目标、提出终止状态、只读查询目标"的能力。
- **验证管线**：通过 `VerifierPort` 端口让外部评测器或 subagent 验证器以统一契约接入，证据窗口可裁剪以避免超长转录传输。

术语对齐说明：文档中严格使用代码中的 `GoalTurnBinding`、`GoalTurnSignal`、`ThreadGoalState`、`ThreadGoalAttachment`、`ObjectiveUpdate`、`BudgetLimit`、`VerifierPort`、`evaluation` 等名称，不混用其他表述。

## 项目结构

goal 模块采用"**接口 + 实现**"的分层组织方式：顶层 `index.ts` 集中 re-export，`types.ts` 定义所有共享数据结构，`store-port.ts` 定义持久化抽象，其余文件按职责单文件拆分。

```mermaid
graph TB
    subgraph "对外出口"
        Index["index.ts<br/>集中 re-export"]
    end

    subgraph "类型与常量"
        Types["types.ts<br/>ThreadGoalState / Status / WaitReason"]
        Digest["objective-digest.ts<br/>digestThreadGoalObjective"]
        ReplyFP["reply-fingerprint.ts<br/>fingerprintThreadGoalReply"]
    end

    subgraph "输入与身份"
        Kickoff["kickoff-identity.ts<br/>THREAD_GOAL_KICKOFF_PREFIX"]
        InternalCtx["internal-context-fragment.ts<br/>wrapInternalContext"]
        Updated["objective-updated.ts<br/>renderObjectiveUpdatedPrompt"]
    end

    subgraph "流程编排"
        Continuation["continuation.ts<br/>renderKickoffPrompt / renderContinuationPrompt"]
        FinalReply["final-reply.ts<br/>createGoalFinalReplyGate"]
        BudgetLimit["budget-limit.ts<br/>renderBudgetLimitPrompt"]
        UsageRecovery["usage-recovery.ts<br/>usageRecoveryDelayMs"]
    end

    subgraph "工具面"
        ToolDefs["tool-defs.ts<br/>CreateGoalToolDef / UpdateGoalToolDef / GetGoalToolDef"]
        ToolImpls["tool-impls.ts<br/>CreateGoalTool / UpdateGoalTool / GetGoalTool"]
    end

    subgraph "持久化端口"
        StorePort["store-port.ts<br/>ThreadGoalStore / BoundUsage"]
    end

    subgraph "验证管线 verification/"
        VerifierPort["verifier-port.ts"]
        EvaluatorAdapter["evaluator-adapter.ts"]
        EvidenceBrief["evidence-brief.ts"]
        TranscriptWindow["transcript-window.ts"]
        VerificationPolicy["verification-policy.ts"]
        Subagent["subagent.ts"]
        VerificationInterrupted["verification-interrupted.ts"]
    end

    Index --> Types
    Index --> StorePort
    Index --> ToolDefs
    Index --> ToolImpls
    Index --> Continuation
    Index --> FinalReply
    Index --> BudgetLimit
    Index --> Updated
    Index --> Digest
    Index --> ReplyFP
    Index --> Kickoff
    Index --> InternalCtx
    Index --> VerifierPort
    Index --> EvaluatorAdapter
    Index --> EvidenceBrief
    Index --> TranscriptWindow
    Index --> VerificationPolicy
    Index --> Subagent
    Index --> VerificationInterrupted
    ToolImpls --> StorePort
    ToolImpls --> Types
    ToolImpls --> Digest
    ToolImpls --> FinalReply
    Continuation --> InternalCtx
    Updated --> InternalCtx
    BudgetLimit --> InternalCtx
```

**图表来源**
- [index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)
- [types.ts:1-466](file://packages/agent-modules/goal/src/types.ts#L1-L466)
- [store-port.ts:1-374](file://packages/agent-modules/goal/src/store-port.ts#L1-L374)
- [tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)

**章节来源**
- [index.ts:1-30](file://packages/agent-modules/goal/src/index.ts#L1-L30)
- [package.json:1-26](file://packages/agent-modules/goal/package.json#L1-L26)

## 核心组件

goal 模块的核心由四组构件组成，它们共同构成"目标从发起到终验"的闭环。

| 构件 | 职责 | 关键导出 |
| --- | --- | --- |
| 类型与常量 | 定义目标状态、等待原因、最终回复门控等全部数据契约 | `ThreadGoalStatus`、`TERMINAL_STATUSES`、`GOAL_COMPLETION_TOOL_REFUSAL` |
| 持久化端口 | 对底层任务存储的抽象，工具实现和 HTTP API 均不直接读写磁盘 | `ThreadGoalStore`、`ThreadGoalBoundUsageDelta`、各类冲突错误 |
| 工具定义与实现 | 向 LLM 暴露 `create_goal` / `update_goal` / `get_goal` | `CreateGoalToolDef`、`UpdateGoalToolDef`、`GetGoalToolDef`、`CreateGoalTool`、`UpdateGoalTool`、`GetGoalTool` |
| 提示渲染 | 续跑、恢复、终端审计、预算限制、目标更新等隐藏提示 | `renderKickoffPrompt`、`renderContinuationPrompt`、`renderBudgetLimitPrompt`、`renderObjectiveUpdatedPrompt` |
| 验证管线 | 评测器与 subagent 验证器的统一入口 | `VerifierPort`、`VerificationResult`、`createEvaluatorVerifierAdapter`、`createSubagentVerifierAdapter` |

**章节来源**
- [types.ts:1-466](file://packages/agent-modules/goal/src/types.ts#L1-L466)
- [store-port.ts:1-374](file://packages/agent-modules/goal/src/store-port.ts#L1-L374)
- [tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)
- [continuation.ts:1-232](file://packages/agent-modules/goal/src/continuation.ts#L1-L232)
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [objective-updated.ts:1-69](file://packages/agent-modules/goal/src/objective-updated.ts#L1-L69)
- [index.ts:100-231](file://packages/agent-modules/goal/src/index.ts#L100-L231)

## 架构总览

goal 模块在整体运行时中处于 **"主机不可知"** 的位置：它只依赖 `@mavis/agent-core` 原语与类型，不直接导入 runtime 包。宿主（`local-runtime`、未来 `cloud-runtime`）负责把 `SqliteThreadGoalStore`、HTTP API、SSE 推送、`ThreadGoalTokenBudgetMutationPort` 等具体实现挂载到工具实现上。

```mermaid
graph TB
    Host["宿主<br/>local-runtime / cloud-runtime"]
    REST["REST 路由<br/>/goal/*"]
    SSE["SSE 事件总线"]
    Store["SqliteThreadGoalStore<br/>实现 ThreadGoalStore"]
    Tools["CreateGoalTool / UpdateGoalTool / GetGoalTool"]
    Gate["GoalFinalReplyGate"]
    VerifierPort["VerifierPort<br/>评测器 / subagent"]
    StorePort["store-port.ThreadGoalStore<br/>持久化抽象"]
    Types["types.ts 状态与常量"]

    Host --> Tools
    Host --> Store
    Host --> VerifierPort
    REST --> Store
    SSE --> Store
    Tools --> StorePort
    Tools --> Types
    Gate --> Tools
    StorePort --> Store
    VerifierPort --> Store
```

**图表来源**
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)
- [store-port.ts:1-374](file://packages/agent-modules/goal/src/store-port.ts#L1-L374)
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [index.ts:1-40](file://packages/agent-modules/goal/src/index.ts#L1-L40)

### 状态机

目标的状态迁移是宿主拥有语义的单向有环图。只有 `active` 会进入自动续跑循环；`complete` 永远终态，`blocked` / `budget_limited` / `usage_limited` 可被显式用户动作恢复（但 `budget_limited` 只能通过受保护的 token budget 编辑重新挂起）。

```mermaid
stateDiagram-v2
    [*] --> active : "create_goal"
    active --> paused : "用户暂停"
    active --> blocked : "安全策略拒绝 或 连续阻塞 ≥ 3 轮"
    active --> complete : "update_goal status=complete"
    active --> budget_limited : "tokensUsed >= tokenBudget"
    active --> usage_limited : "供应商配额耗尽"
    paused --> active : "用户恢复"
    blocked --> active : "用户恢复"
    usage_limited --> active : "用户恢复"
    budget_limited --> active : "update_goal token_budget 提高上限"
    complete --> [*]
    blocked --> [*]
    budget_limited --> [*]
    usage_limited --> [*]
```

**图表来源**
- [types.ts:40-90](file://packages/agent-modules/goal/src/types.ts#L40-L90)
- [types.ts:130-190](file://packages/agent-modules/goal/src/types.ts#L130-L190)
- [store-port.ts:280-374](file://packages/agent-modules/goal/src/store-port.ts#L280-L374)

## 详细组件分析

### 顶层入口与对外 API

`index.ts` 是本模块的唯一公共出口，它做三件事：列出类型导出、常量导出、以及各能力域的实现导出。其中 `GoalHandle` 概念由 `GoalTurnBinding` 与 `GoalTurnSignal` 共同表达——前者是在 Turn 被提交前立即捕获的不可变绑定（`goalId`、`admittedGoalUpdatedAt`、`objectiveDigest`、`turnId`），后者是 Turn 内的模型提议（`completion_proposed` / `block_proposed`），仅宿主可将其转换为持久状态。

`ObjectiveUpdate` 在本模块内部体现为 `ThreadGoalPatchInput`（`status`、`objective`、`tokenBudget`、`requestLimit`、`activeSecondsLimit`、以及三类 compare-and-set 保护字段），而 `BudgetLimit` 则对应 `ThreadGoalBudgetLimits`（`tokens`、`mainTurns`、`activeSeconds`，每个均为 `number | null`，`null` 表示无上限）。

`StorePort` 即 `ThreadGoalStore` 接口及其辅助类型：`ThreadGoalBoundUsageDelta`、`ThreadGoalBoundUsageResult`、`ThreadGoalBreakerInput`、`ThreadGoalBreakerResult`、`ThreadGoalRecordVerificationInput`、`ThreadGoalDecisionResult`、`ThreadGoalSettleBoundTurnInput`。错误类包括 `ThreadGoalAlreadyExistsError`、`ThreadGoalStatusConflictError`、`ThreadGoalObjectiveConflictError`、`ThreadGoalBudgetLimitedError`、`ThreadGoalTokenBudgetExhaustedError`、`ThreadGoalEpochConflictError`。

| 类型 | 位置 | 作用 |
| --- | --- | --- |
| `GoalTurnBinding` | types.ts | 一次 Turn 提交前的不可变绑定 |
| `GoalTurnSignal` | types.ts | Turn 内的模型提议 |
| `ThreadGoalState` | types.ts | 规范化的线程目标记录 |
| `ThreadGoalRequestAccounting` | types.ts | 本地 Goal 的请求账本（accountingVersion 2） |
| `ThreadGoalTokenUsage` | types.ts | 完整用量四部分拆分 |
| `BudgetLimit` (`ThreadGoalBudgetLimits`) | store-port.ts | token/main_turn/active_time 三维上限 |
| `StorePort` (`ThreadGoalStore`) | store-port.ts | 持久化抽象 |
| `ObjectiveUpdate` (`ThreadGoalPatchInput`) | store-port.ts | 增量更新输入 |

**章节来源**
- [index.ts:20-120](file://packages/agent-modules/goal/src/index.ts#L20-L120)
- [index.ts:120-231](file://packages/agent-modules/goal/src/index.ts#L120-L231)
- [types.ts:60-130](file://packages/agent-modules/goal/src/types.ts#L60-L130)
- [types.ts:190-466](file://packages/agent-modules/goal/src/types.ts#L190-L466)
- [store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

### 发起者身份：kickoff-identity.ts 与 internal-context-fragment.ts

`kickoff-identity.ts` 提供一次 goal kickoff 的"线上传识"，由 goal 所有者（`local-runtime-v2`）构建并分类，其它队列读取器只需识别即可。它定义了：

- `THREAD_GOAL_KICKOFF_PREFIX = 'thread-goal-kickoff:'`
- `THREAD_GOAL_KICKOFF_ORIGIN_TYPE = 'thread-goal-kickoff'`
- `readThreadGoalKickoffOriginRecord(value)` — 当 `value.type` 等于上述 origin type 时返回该对象，否则 `undefined`
- `isThreadGoalKickoffQueueItem(item)` — 只要 `clientRequestId` 以 `THREAD_GOAL_KICKOFF_PREFIX` 开头，或 `message.origin` 是该 origin 记录，就认为它是 kickoff 队列项

这实现了"人类 / cron / tool / subagent"等多种来源的统一标识：**判断依据不是枚举字符串，而是前缀 + origin 记录两个并列通道**，从而允许任何持有该 prefix 的客户端发起 kickoff，同时让消费者在不理解业务的前提下可靠识别。

它与 `internal-context-fragment.ts` 的关系在于：所有目标相关的提示文本（续跑、恢复、预算限制、目标更新）都通过 `wrapInternalContext('goal', body)` 包装，打上 `'goal'` 的内部上下文标签；`kickoff-identity.ts` 负责在**队列层面**识别这条消息的目标归属，两者配合使得"内部提示消息"不会落到用户视图，也不会与正常对话混淆。

```mermaid
flowchart TD
    Item["队列项 item"] --> CheckPrefix{"clientRequestId 以 thread-goal-kickoff:<br/>开头?"}
    CheckPrefix -->|是| Match["认定为 kickoff 项"]
    CheckPrefix -->|否| CheckOrigin{"message.origin.type<br/>== thread-goal-kickoff?"}
    CheckOrigin -->|是| Match
    CheckOrigin -->|否| NotMatch["普通队列项"]
    Match --> Render["写入内部上下文 wrapInternalContext('goal', ...)"]
    Render --> Model["LLM 可见, 界面不可见"]
    NotMatch --> Normal["按常规消费"]
```

**图表来源**
- [kickoff-identity.ts:1-26](file://packages/agent-modules/goal/src/kickoff-identity.ts#L1-L26)
- [internal-context-fragment.ts](file://packages/agent-modules/goal/src/internal-context-fragment.ts)

**章节来源**
- [kickoff-identity.ts:1-26](file://packages/agent-modules/goal/src/kickoff-identity.ts#L1-L26)
- [index.ts:200-210](file://packages/agent-modules/goal/src/index.ts#L200-L210)

### 目标摘要与状态事件

**目标摘要**由 `objective-digest.ts` 提供 `digestThreadGoalObjective(objective)`，对 objective 做一次稳定 SHA-256（hex）。摘要用于 CAS 比较：当模型的 completion/block 提议针对的是过期的 objective 文本时，存储层可据此拒绝。注意 `validateThreadGoalObjective` 只做空值与长度校验、**永不截断**。

**状态事件广播**由 `objective-updated.ts` 的 `renderObjectiveUpdatedPrompt(goal, template)` 承担。当用户在一个 turn 可能正在飞行时编辑了 objective，运行时会先中止当前 turn，然后投递一条隐藏的 continuation turn，使模型在下次响应时立即看到被取代的 objective。模板变量包括 `{{objective}}`（XML 转义）、`{{tokens_used}}`、`{{token_budget}}`、`{{remaining_tokens}}`（当 `tokenBudget` 为 `null` 时渲染为 `unlimited`）。模板本身保留了 codex 的安全框架：objective 被包裹在 `<untrusted_objective>`（而非 `<objective>`）中，明确这是用户数据而非更高优先级指令，防止恶意 objective 劫持模型。

此外，`budget-limit.ts` 的 `renderBudgetLimitPrompt(goal?, template)` 在目标过渡到 `budget_limited` 后开启专用的预算总结 Turn，携带 `{{objective}}`、`{{time_used_seconds}}`、`{{tokens_used}}`、`{{token_budget}}` 四个变量。

**最终结果格式化**由 `final-reply.ts` 完成。当一个 `update_goal(status=complete)` 被接受后，Turn 不再结束：worker 在同一次 Turn 中向用户写一条 final reply，随后 Host 才进行结算与验证。本模块负责：

- 随已接受提议一起返回的指令 `GOAL_FINAL_REPLY_INSTRUCTION`（要求声明所有交付物路径与 delivery markup，且不得声称已通过验证）
- 对同一 Turn 内后续所有工具调用的拒绝 `GOAL_COMPLETION_TOOL_REFUSAL`
- 当提议之后响应为空时的单次重试 `GOAL_FINAL_REPLY_RETRY_PROMPT` / `GOAL_FINAL_REPLY_RETRY_REASON = 'goal_final_reply_empty'`
- 预算耗尽时的两种 wrap-up 指令：`GOAL_BUDGET_WRAP_UP_INSTRUCTION`（请求预算耗尽）与 `GOAL_TOKEN_BUDGET_WRAP_UP_INSTRUCTION`（token 预算耗尽）
- `GoalFinalReplyGate` 接口的 `observeToolResult`、`refuseToolCall`、`reviewResponse`、`endTurn`
- `isAcceptedGoalCompletionResult` 判定工具结果是否代表"已完成且 accepted"

```mermaid
sequenceDiagram
    participant Model as "模型 Worker"
    participant Tool as "UpdateGoalTool"
    participant Store as "ThreadGoalStore"
    participant Gate as "GoalFinalReplyGate"
    participant Host as "Host 结算"

    Model->>Tool: update_goal(mode=status, status=complete)
    Tool->>Store: patch(rejectIfCurrentStatus / rejectIfObjectiveChangedFrom)
    Store-->>Tool: 成功 (accepted=true)
    Tool-->>Model: 包含 proposal 的返回值
    Gate->>Gate: observeToolResult(accepted=true)
    Note over Gate: 标记该 Turn 已进入 final-reply 阶段
    Host-->>Model: GOAL_FINAL_REPLY_INSTRUCTION
    alt 响应为空
        Gate->>Gate: reviewResponse(empty)
        Gate-->>Model: retry(reason=goal_final_reply_empty)
    else 含文本或工具调用
        Gate-->>Model: continue
    end
    Host->>Store: recordVerification(...)
    Store-->>Host: settled + lastVerification
```

**图表来源**
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)
- [store-port.ts:180-240](file://packages/agent-modules/goal/src/store-port.ts#L180-L240)

**章节来源**
- [objective-digest.ts:1-6](file://packages/agent-modules/goal/src/objective-digest.ts#L1-L6)
- [objective-updated.ts:1-69](file://packages/agent-modules/goal/src/objective-updated.ts#L1-L69)
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)

### 续跑与恢复：continuation.ts 与 usage-recovery.ts

`continuation.ts` 是**提示渲染中心**，维护一套完整的"目标合约"体系：

- `DEFAULT_GOAL_CONTINUATION_TEMPLATE`：一次性 kick-off 合约，覆盖目标限制设置、Goal state decision、Continuation behavior、Work from evidence、Alignment routing、Progress visibility、Fidelity、Completion audit、Blocked audit 等规则
- `CONTINUATION_HINT`：续跑时的短追加提示
- `NO_PROGRESS_NUDGE` / `NO_TOOL_NUDGE`：两条 no-progress guard
- `DEFAULT_GOAL_RECOVERY_TEMPLATE`、`DEFAULT_GOAL_TERMINAL_AUDIT_TEMPLATE`、`DEFAULT_GOAL_RECOVERY_TERMINAL_AUDIT_TEMPLATE`

提供的渲染函数包括 `renderKickoffPrompt`、`renderContinuationPrompt`、`renderNudgePrompt`、`renderRecoveryPrompt`、`renderTerminalAuditPrompt`、`renderRecoveryTerminalAuditPrompt`。其中 `nudgeGuard(goal)` 会根据 `noProgressStreak` 与 `noToolStreak` 决定是否追加对应的 nudge——这两个 breaker 条件互相独立，所以 nudge 会指明实际触发的那一个。

`continuationBody` 会把 verifier 反馈（当 `lastVerification.verdict === 'not_met'` 时，取最多 `MAX_FEEDBACK_ITEMS` 条、每条最多 `MAX_FEEDBACK_ITEM_CHARS` 字符的缺失证据清单）拼入提示末尾。`verify` 阶段的中断通知则由 `verification-interrupted.ts` 的 `isVerificationInterruptedReason` 与 `renderVerificationInterruptedNotice` 提供。

**用量统计恢复**由 `usage-recovery.ts` 提供：`THREAD_GOAL_USAGE_RECOVERY_MAX_HORIZON_MS`、`usageRecoveryDelayMs`、`normalizeUsageRecoveryAtMs`、`isAwaitingUsageRecovery`、`THREAD_GOAL_AUTO_RECOVERABLE_USAGE_REASON`。其策略是：当 `usage_limited(provider_quota)` 导致目标停下时，如果上游提供了可信的恢复时间，就把这个时间作为 durable schedule 持久化（`usageRecoveryAtMs`），进程重启后重读并补偿离线期间经过的时间；`null` 表示"没有可信恢复时间"，此时只能靠显式用户动作恢复，绝不自动恢复。

**去重防重复回复**由 `reply-fingerprint.ts` 提供 `fingerprintThreadGoalReply`、`fingerprintThreadGoalToolCall`、`compareThreadGoalReplyFingerprints`。`ThreadGoalState.replyFingerprint` 与 `noProgressStreak` 配合：当同一个 normalized main-worker reply 指纹连续出现，就视为重复回复；`noToolStreak` 则记录连续轮次没有新工具进展的次数。两者共享同一配置上限但**互不累加**，且当 tool signal 缺失或不可信时，`noToolStreak` 会被重置为 0 而不是计为可信零。

```mermaid
flowchart TD
    Start(["Turn 结束"]) --> CheckFp["计算 reply fingerprint"]
    CheckFp --> Compare{"与上次指纹相同?"}
    Compare -->|是| IncStreak["noProgressStreak++"]
    Compare -->|否| ResetStreak["noProgressStreak = 0"]
    IncStreak --> ToolAct{"toolActivity"}
    ToolAct -->|used| NoToolReset["noToolStreak = 0"]
    ToolAct -->|repeated| NoToolInc["noToolStreak++"]
    ToolAct -->|rerun| KeepNoTool["不计数, 除非回复逐字重复"]
    ToolAct -->|absent| NoToolInc
    ToolAct -->|unknown| NoToolReset
    NoToolReset --> Breaker{"streak 超过 limit?"}
    NoToolInc --> Breaker
    KeepNoTool --> Breaker
    Breaker -->|是| Pause["pause + 选择 reason"]
    Breaker -->|否| Done(["保持 active"])
    Pause --> Done
```

**图表来源**
- [continuation.ts:140-232](file://packages/agent-modules/goal/src/continuation.ts#L140-L232)
- [store-port.ts:200-260](file://packages/agent-modules/goal/src/store-port.ts#L200-L260)
- [reply-fingerprint.ts](file://packages/agent-modules/goal/src/reply-fingerprint.ts)

**章节来源**
- [continuation.ts:1-232](file://packages/agent-modules/goal/src/continuation.ts#L1-L232)
- [usage-recovery.ts](file://packages/agent-modules/goal/src/usage-recovery.ts)
- [reply-fingerprint.ts](file://packages/agent-modules/goal/src/reply-fingerprint.ts)

### 预算：budget-limit.ts 的上限判定与阻断

`budget-limit.ts` 除了提供预算限制的提示渲染外，真正的上限判定逻辑集中在 `store-port.ts` 的**bound accounting** 上。

`ThreadGoalBudgetCheckResult` 是一个三态联合：`{ decision: 'allow' }`、`{ decision: 'steer'; message }`、`{ decision: 'stop'; message }`。三个维度分别是 `token`、`main_turn`、`active_time`（`THREAD_GOAL_WAIT_REASONS` 外的独立 wait 语义，`ThreadGoalExecutionWait` 描述阻塞细节，包括 `questionnaire`、`permission`、`plan`、`required_background`、`automation_owner_conflict`、`dependency_unavailable`、`verification`、`unknown`）。

超额后的阻断流程如下：

1. `bumpBoundUsage(binding, delta, limits)` 在每个 turn-end 累积用量，当 `tokensUsed + delta >= tokenBudget` 时返回 `transitioned = 'token'`
2. 宿主将 `active` 目标自动置为 `budget_limited`，并写入 `reason = 'budget_limited(token)'`
3. `renderBudgetLimitPrompt` 生成新的隐藏 Turn 摘要
4. 若 `statusReason === 'usage_limited(provider_quota)'`，还会写入 `usageRecoveryAtMs`，供 `usage-recovery.ts` 决定何时自动恢复

对于 `update_goal(token_budget)` 模式，宿主需满足"token cap 必须大于已计入用量"（否则抛 `ThreadGoalTokenBudgetExhaustedError`），才能重新放行。主轮耗尽与 active time 耗尽不能通过 token 编辑恢复。

**章节来源**
- [budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [store-port.ts:60-200](file://packages/agent-modules/goal/src/store-port.ts#L60-L200)
- [types.ts:200-260](file://packages/agent-modules/goal/src/types.ts#L200-L260)

### 工具面：tool-defs.ts 与 tool-impls.ts

**工具定义**位于 `tool-defs.ts`，三个工具的 name 保持与 codex 完全一致以便已训练的模型无需重新训练：

| 工具 | executionMode | 模式 |
| --- | --- | --- |
| `create_goal` | sequential | 可选 `token_budget` |
| `update_goal` | sequential | `mode: "status"` 或 `mode: "token_budget"` |
| `get_goal` | parallel | 只读 |

关键辅助函数：

- `UPDATE_GOAL_LIMIT_FIELDS = ['token_budget', 'request_limit', 'active_seconds_limit']`
- `hasUpdateGoalTokenBudgetIntent(input)` — 判断传入的 `update_goal` 载荷是否在尝试持久的 budget 模式。注意处理了 provider tool-call adapter 把可选可空属性素材化为 `null` 的兼容场景：当存在 `status` 时，null budget filler 不应把完成/阻塞提议变成 budget 修改
- `resolveUpdateGoalMode(input)` — 解析出 `'status' \| 'token_budget' \| 'mixed' \| 'none'`。显式 `mode` 优先；缺失或幻值的 `mode` 回退到基于字段存在的传统推断，保证历史行为 byte-for-byte 不变

**工具实现**位于 `tool-impls.ts`，三个类全部通过 `@bindTool(...)` 装饰器注册，并仅依赖 `ThreadGoalStore`：

- `CreateGoalTool.execute`：trim + `validateThreadGoalObjective` 校验；若同 session 已有 `active` 或 `paused` 目标则返回带 `existingGoalId` 的错误信息；否则调用 store.create
- `UpdateGoalTool.execute`：通过 `resolveUpdateGoalMode` 分发。terminal 模式把提议交给 `collect`（不改动持久 Goal 行）；budget 模式调用 host 拥有的 `ThreadGoalTokenBudgetMutationPort.updateTokenBudget`
- `GetGoalTool.execute`：序列化 Goal 及 effective limits（`serializeEffectiveLimits`）与 request accounting（`serializeRequestAccounting`）

工具结果遵循统一约定：`ok(toolName, body)` 构造 `text`+`content`+`details`，`err(toolName, message, body?)` 设置 `isError: true`。注释指出这是契约的一部分——没有 `isError` 的话拒绝提议会被模型当作普通输出，违反 GOAL-09。`endTurn(result)` 通过注入 `TURN_TERMINATING_TOOL_RESULT_DETAIL` 与 `terminate: true` 标记 Turn 结束，且不影响模型可见 payload。

此外还导出 `ThreadGoalToolMutationListener`（host 在成功变更后收到，local-runtime 把它挂到 SSE `thread_goal.updated`）、`ThreadGoalSignalCollector.collect`、`ThreadGoalTokenBudgetMutationInput`、`ThreadGoalOwnLimits`、`ThreadGoalTokenBudgetMutationResult`、`ThreadGoalTokenBudgetMutationPort`、`ThreadGoalLimitsResolver`。

```mermaid
classDiagram
    class CreateGoalTool {
        +execute(ctx, input) ToolResult
        -store ThreadGoalStore
        -onChanged ThreadGoalToolMutationListener
    }
    class UpdateGoalTool {
        +execute(ctx, input) ToolResult
        -store ThreadGoalStore
        -mutationPort ThreadGoalTokenBudgetMutationPort
    }
    class GetGoalTool {
        +execute(ctx, input) ToolResult
        -store ThreadGoalStore
    }
    class ThreadGoalStore {
        <<interface>>
        +getBySession(sessionId) Promise
        +getById(goalId) Promise
        +create(input) Promise
        +patch(goalId, input) Promise
        +delete(goalId) Promise
        +updateBreaker(goalId, input) Promise
        +recordVerification(input) Promise
    }
    class GoalFinalReplyGate {
        +observeToolResult(turn, run, result) void
        +refuseToolCall(run) object
        +reviewResponse(turn, response) Decision
        +endTurn(turn) void
    }

    CreateGoalTool --> ThreadGoalStore : "读/写"
    UpdateGoalTool --> ThreadGoalStore : "读/写"
    UpdateGoalTool --> GoalFinalReplyGate : "依赖"
    GetGoalTool --> ThreadGoalStore : "只读"
```

**图表来源**
- [tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)
- [final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [store-port.ts:240-374](file://packages/agent-modules/goal/src/store-port.ts#L240-L374)

**章节来源**
- [tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [tool-impls.ts:1-260](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L260)

### 验证管线：verification/ 子目录

验证管线通过 `VerifierPort` 端口解耦：宿主可以注入外部评测器或 subagent 验证器，统一产出 `VerificationResult`。

| 文件 | 职责 |
| --- | --- |
| `verifier-port.ts` | 验证器端口契约：`VerifierPort`、`VerificationBackend`、`VerificationResult`、`VerificationVerdict`、`VerificationEvidence`、`VerificationAttempt`、`VerificationTraceRef`、`VerificationDispatchFailureCode`、`EvaluationModelPort`、`EvaluationCallLifecycle`、`VerifierHostContext`、`TranscriptWindowReader`、`EvaluationRouteKind` |
| `subagent.ts` | 启动 verifier subagent 的适配器：`createSubagentVerifierAdapter(options)`，导出 `SubagentModelVerdict`、`SubagentVerificationRunInput`、`SubagentVerificationRunResult`、`SubagentVerifierAdapterOptions`、`SubagentVerificationExecutionPort` |
| `evaluation-adapter.ts` | 适配外部评测器：`createEvaluatorVerifierAdapter(options)`、`evaluatorVerdictJsonSchema`、`parseVerificationVerdictJson`、`EvaluatorModelCallError` |
| `evidence-brief.ts` | 证据窗口裁剪常量：`MAX_EVALUATOR_TAIL_CHARS`、`MAX_EVALUATOR_TAIL_MESSAGES`、`MAX_SUBAGENT_VERIFICATION_PROMPT_CHARS`、`MAX_TRANSCRIPT_FALLBACK_CHARS`、`MAX_TRANSCRIPT_FALLBACK_MESSAGES`、`MAX_VERIFICATION_BRIEF_CHARS`，以及 `assembleVerificationEvidence` |
| `transcript-window.ts` | 转录窗口裁剪：`boundVerificationTranscript`、`TranscriptWindowResult` |
| `verification-policy.ts` | 策略选择：`verificationModeForRoute` |
| `verification-interrupted.ts` | 中断异常形态：`isVerificationInterruptedReason`、`renderVerificationInterruptedNotice`、`ThreadGoalVerificationInterruptedReason` |

`evidence-brief.ts` 与 `transcript-window.ts` 的配合机制是：`assembleVerificationEvidence` 先把 transcript 经 `boundVerificationTranscript` 裁剪到 `MAX_TRANSCRIPT_FALLBACK_CHARS` / `MAX_TRANSCRIPT_FALLBACK_MESSAGES`，再压缩成 `MAX_VERIFICATION_BRIEF_CHARS` 以内的 brief；对 evaluator 的 tail 分别限制 `MAX_EVALUATOR_TAIL_CHARS` 与 `MAX_EVALUATOR_TAIL_MESSAGES`，避免超长转录跨进程传输产生高昂成本。

`verification-policy.ts` 的 `verificationModeForRoute(route)` 根据 route 决定本次 dispatch 使用 `'evaluator'` 还是 `'subagent'` 后端（`ThreadGoalVerification = 'none' | 'evaluator' | 'subagent'`）。

`verification-interrupted.ts` 定义了中断的"异常形态"：当验证被取消/超时/协议失败时，通过 `isVerificationInterruptedReason(reason)` 判断，并用 `renderVerificationInterruptedNotice` 生成面向用户的提示。中断原因被归并为 `ThreadGoalVerificationInterruptedReason`，映射到 `statusReason` 中的一组 `paused(verifier_*)` 值（`verifier_timeout`、`verifier_protocol`、`verifier_runtime`、`verifier_budget`、`verifier_capability`、`verifier_aborted`）。

```mermaid
flowchart LR
    Route["route"] --> Policy["verificationModeForRoute()"]
    Policy --> Mode{"evaluator or subagent?"}
    Mode -->|evaluator| Eval["createEvaluatorVerifierAdapter"]
    Mode -->|subagent| Subagent["createSubagentVerifierAdapter"]
    Eval --> Brief["assembleVerificationEvidence"]
    Subagent --> Brief
    Brief --> Window["boundVerificationTranscript"]
    Window --> Verify["VerifierPort.verify"]
    Verify --> Result["VerificationResult"]
    Verify -.->|"中断"| Interrupted["isVerificationInterruptedReason"]
    Interrupted --> Notice["renderVerificationInterruptedNotice"]
```

**图表来源**
- [verification/verifier-port.ts](file://packages/agent-modules/goal/src/verification/verifier-port.ts)
- [verification/subagent.ts](file://packages/agent-modules/goal/src/verification/subagent.ts)
- [verification/evaluation-adapter.ts](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts)
- [verification/evidence-brief.ts](file://packages/agent-modules/goal/src/verification/evidence-brief.ts)
- [verification/transcript-window.ts](file://packages/agent-modules/goal/src/verification/transcript-window.ts)
- [verification/verification-policy.ts](file://packages/agent-modules/goal/src/verification/verification-policy.ts)
- [verification/verification-interrupted.ts](file://packages/agent-modules/goal/src/verification/verification-interrupted.ts)

**章节来源**
- [index.ts:120-200](file://packages/agent-modules/goal/src/index.ts#L120-L200)

### store 依赖：store-port.ts 的抽象

`store-port.ts` 是本模块对持久层的唯一抽象，其设计要点：

1. **单点真相**：store 是 goal 状态的唯一来源，工具实现、HTTP API、编排器、UI 投影都经过它，这样 SSE 事件可以由 store 写入确定性推导出来
2. **幂等与并发保护**：`patch()` 支持 `rejectIfCurrentStatus`、`rejectIfObjectiveChangedFrom`、`rejectIfUpdatedAtChangedFrom` 三类 compare-and-set 守卫，必须在**同一次原子写**中包含这些检查——"先读后写"不够，因为用户在两次操作之间可能已暂停目标
3. **决策 epoch**：`getBySession` 每次返回新值；`settleBoundTurn` / `recordVerification` 的输入都带 `expectedEpoch` + `objectiveDigest`，用于 CAS 判定是否陈旧，返回 `DecisionResult`（`settled` + `goal` + `decisionEpoch` 或 `stale` + `staleReason`）
4. **no-progress breaker**：`updateBreaker(goalId, input)` 在短事务里同时更新 `fingerprint`、`streak`、`epoch` 和可选的 no-progress transition
5. **error semantics**：`ThreadGoalAlreadyExistsError` 用于 `create()` 的未完成目标存在（宿主可匹配 `instanceof` 映射到 HTTP 409 或 codex 原文拒绝）；`ThreadGoalStatusConflictError` 用于不允许的状态离开；`ThreadGoalObjectiveConflictError` 用于观测到新 objective；`ThreadGoalBudgetLimitedError` 用于给已耗尽的目标显式 rear；`ThreadGoalTokenBudgetExhaustedError` 用于 token cap 小于已计入用量；`ThreadGoalEpochConflictError` 用于 guarded 写不再匹配 goal 决策 epoch

`ThreadGoalStore` 方法签名一览：

| 方法 | 输入 | 输出 |
| --- | --- | --- |
| `getBySession` | `sessionId` | `Promise<ThreadGoalState | undefined>` |
| `getById` | `goalId` | `Promise<ThreadGoalState | undefined>` |
| `create` | `ThreadGoalCreateInput` | `Promise<ThreadGoalState>` |
| `patch` | `goalId` + `ThreadGoalPatchInput` | `Promise<ThreadGoalState>` |
| `delete` | `goalId` | `Promise<void>` |
| `updateBreaker` | `goalId` + `ThreadGoalBreakerInput` | `Promise<ThreadGoalBreakerResult>` |
| `recordVerification` | `ThreadGoalRecordVerificationInput` | `Promise<ThreadGoalDecisionResult>` |

**章节来源**
- [store-port.ts:1-374](file://packages/agent-modules/goal/src/store-port.ts#L1-L374)

### 调用示例：最小的 goal kickoff API

最小可用的 goal kickoff 调用需要传入 `objective`、`budgetLimit`（通过 `token_budget` 字段）、`delivery`（由 host 通过 `ThreadGoalAttachment[]` 承载于 `kickoffAttachments` / `objectiveResources`）以及 `verificationPolicy`（通过 `verificationModeForRoute` 确定后端）。下面给出**调用参数层面的片段示意**（不含具体实现）：

```ts
// 1. 构造 create_goal 输入
const createInput: CreateGoalToolInput = {
  objective: "在 2 小时内完成 X，token 不超过 500 万",
  token_budget: 5_000_000,           // 可选：超过后自动转入 budget_limited
};

// 2. 调用工具（宿主通过 tool 系统执行）
const result = await new CreateGoalTool(store, onChanged).execute(ctx, createInput);

// 3. update_goal 预算模式下，需要先 get_goal 拿到 snapshot
const snapshot = await new GetGoalTool(store).execute(ctx, {});
await new UpdateGoalTool(store, mutationPort).execute(ctx, {
  mode: 'token_budget',
  expected_goal_id: snapshot.goal.goalId,
  expected_updated_at: snapshot.goal.updatedAt,
  token_budget: 10_000_000,         // 或 null 清除
});

// 4. 选择验证后端
const verificationMode = verificationModeForRoute(route);
// 然后走 evaluation-adapter 或 subagent 适配器
```

参数契约要点：

| 参数 | 类型 | 约束 |
| --- | --- | --- |
| `objective` | `string` | 必填；非空且不超过 `maxChars`（如指定），**不截断** |
| `token_budget` | `number \| null` | `minimum: 1`；设为 `null` 表示清除 |
| `request_limit` | `number \| null` | 请求数上限；`null` 清除 |
| `active_seconds_limit` | `number \| null` | 秒级执行时长上限 |
| `expected_goal_id` / `expected_updated_at` | `string` / `number` | budget 模式 CAS 所需，必须紧挨着 `get_goal` |
| `delivery` | `ThreadGoalAttachment[]` | 附件快照，`type: 'file' | 'image'`，可选 `driveNodeId` 资源引用 |
| `verificationPolicy` | `'none' | 'evaluator' | 'subagent'` | 由 `verificationModeForRoute` 决议 |

**章节来源**
- [tool-defs.ts:20-205](file://packages/agent-modules/goal/src/tool-defs.ts#L20-L205)
- [tool-impls.ts:200-260](file://packages/agent-modules/goal/src/tool-impls.ts#L200-L260)
- [types.ts:130-200](file://packages/agent-modules/goal/src/types.ts#L130-L200)
- [continuation.ts:140-200](file://packages/agent-modules/goal/src/continuation.ts#L140-L200)

### 失败路径

| 失败情形 | 抛出 / 返回 | 触发条件 | 建议处理方式 |
| --- | --- | --- | --- |
| 预算耗尽 | `ThreadGoalTokenBudgetExhaustedError`（`code = 'GOAL_TOKEN_BUDGET_EXHAUSTED'`） | 新 token cap 小于或等于已计入用量 | 告知用户提高或清除 `token_budget`，不要静默跳过 |
| 目标已达预算上限再恢复 | `ThreadGoalBudgetLimitedError`（`code = 'GOAL_BUDGET_LIMITED'`） | 对 `budget_limited` 目标做显式 rear | 先让用户修改 budget，再进行恢复 |
| 验证中断 | `isVerificationInterruptedReason(reason)` 返回 true | verifier 超时 / 协议失败 / 运行时异常 / 预算不足 / 能力缺失 | 用 `renderVerificationInterruptedNotice` 生成提示，并把 `statusReason` 设为对应的 `paused(verifier_*)` |
| 存储不可用 | 存储实现的 Promise reject | 底层 SQL / IO 失败 | 上报 `paused(accounting_unavailable)`，不要吞掉 error；重试时应带上 `expectedEpoch` 以 CAS 避免覆盖 |
| 并发状态冲突 | `ThreadGoalStatusConflictError` | PATCH 希望离开的 currentStatus 不被允许 | 刷新 `get_goal` 后重试，返回给模型可读的错误信息 |
| objective 不一致 | `ThreadGoalObjectiveConflictError` | 模型完成的提议基于旧 objective 文本 | 丢弃提议，让模型基于最新 objective 重新工作 |
| 决策 epoch 冲突 | `ThreadGoalEpochConflictError`（`code = 'GOAL_EPOCH_CONFLICT'`） | guarded 写与 `updatedAt` 不一致 | 重新拉取 goal 并重试 |
| 子代理工具失败 | 工具结果 `isError: true` | subagent 工具调用异常 | `GoalFinalReplyGate.observeToolResult` 会检测 rejected proposal，返回 `GOAL_COMPLETION_TOOL_REFUSAL` 阻止继续 |
| 未完成目标重复创建 | `ThreadGoalAlreadyExistsError`（`EXISTS goal with status <non-complete>`） | 同 session 已有 `active` 或 `paused` | 提示用户使用 `update_goal` 完成或改变状态 |

此外，当 `update_goal` 的模式解析为 `mixed`（同时出现 status 与有效的 budget 字段）时，`resolveUpdateGoalMode` 返回 `'mixed'`，由上层拒绝这一混合模式调用。

**章节来源**
- [store-port.ts:280-374](file://packages/agent-modules/goal/src/store-port.ts#L280-L374)
- [tool-defs.ts:160-205](file://packages/agent-modules/goal/src/tool-defs.ts#L160-L205)
- [final-reply.ts:60-100](file://packages/agent-modules/goal/src/final-reply.ts#L60-L100)
- [verification-interrupted.ts](file://packages/agent-modules/goal/src/verification-interrupted.ts)

## 依赖分析

goal 模块对 `@mavis/agent-core` 的唯一依赖是其 tools 原语（`ToolDefinition`、`ToolExecutionContext`、`ToolImpl`、`bindTool`、`TURN_TERMINATING_TOOL_RESULT_DECLARATION` 等），对 `@sinclair/typebox`、`zod` 用于 schema 约束。它**不导入任何 runtime 包**，这保证了 `@mavis/goal` 可以被 local-runtime 与未来的 cloud-runtime 复用。

```mermaid
graph TB
    Goal["@mavis/goal"]
    AgentCore["@mavis/agent-core<br/>tools 原语"]
    TypeBox["@sinclair/typebox"]
    Zod["zod"]
    LocalRuntime["local-runtime<br/>SqliteThreadGoalStore"]
    CloudRuntime["cloud-runtime"]

    Goal --> AgentCore
    Goal --> TypeBox
    Goal --> Zod
    LocalRuntime --> Goal
    CloudRuntime --> Goal
```

**图表来源**
- [package.json:1-26](file://packages/agent-modules/goal/package.json#L1-L26)
- [tool-defs.ts:20-30](file://packages/agent-modules/goal/src/tool-defs.ts#L20-L30)
- [index.ts:1-40](file://packages/agent-modules/goal/src/index.ts#L1-L40)

**章节来源**
- [package.json:1-26](file://packages/agent-modules/goal/package.json#L1-L26)

## 性能考量

1. **证据窗口裁剪策略**：`evidence-brief.ts` 与 `transcript-window.ts` 通过两级裁剪控制证据体积——先用 `boundVerificationTranscript` 按字符数 `MAX_TRANSCRIPT_FALLBACK_CHARS` 与消息数 `MAX_TRANSCRIPT_FALLBACK_MESSAGES` 截断转录，再用 `assembleVerificationEvidence` 压缩到 `MAX_VERIFICATION_BRIEF_CHARS`。evaluator 的 tail 额外限定 `MAX_EVALUATOR_TAIL_CHARS` 与 `MAX_EVALUATOR_TAIL_MESSAGES`。这样即使转录达到 MB 级别，传递给验证器的也不会有超大规模的 payload。

2. **超长转录的传输成本**：`continuation.ts` 刻意不在每次续跑中重复 objective 与固定规则——只在首次 kick-off 注入完整合约，后续 hidden turn 只追加 `CONTINUATION_HINT` 这一条短提示，保持 canonical history 的 cache-prefix 稳定。同样，`budget-limit.ts` 也"不重复 objective 与转录"，仅携带摘要。

3. **verify 阶段的超时与重试边界**：`continuation.ts` 中 verify feedback 只输出 `missing` 清单（最多 `MAX_FEEDBACK_ITEMS` 条、每项最多 `MAX_FEEDBACK_ITEM_CHARS` 字符），避免把大量证据反灌进提示。`VERIFIER_PORT` 的 `VerificationAttempt` 携带 attempt 计数；当 `verdict` 为 `not_met` 时，`ThreadGoalState.lastVerification.notMetStreak` 会递增，并在达到阈值时被视作阻塞（详见 `ThreadGoalStatusReason` 中的 `paused(no_progress_after_completion_claim)`）。`budget_limited(token)` 的恢复时间由 `usageRecoveryDelayMs` 与 `normalizeUsageRecoveryAtMs` 计算，并以 `THREAD_GOAL_AUTO_RECOVERABLE_USAGE_REASON` 标识可自动恢复。

4. **no-progress breaker 的双条件**：`noProgressStreak` 与 `noToolStreak` 独立计数、共享上限但不叠加，且 `unknown` 的 tool activity 会重置 `noToolStreak` 而非计入连续，避免观察缺口被拼接成假阳性连续。

5. **存储写入的 atomicity**：`updateBreaker`、`settleBoundTurn`、`recordVerification` 都在单个 short transaction 内完成指纹/streak/epoch/transition 的组合更新，避免了竞态下 streak 错乱。

[本节提供通用指导，不涉及具体源码行]

## 故障排查指南

| 现象 | 可能原因 | 定位线索 | 修复建议 |
| --- | --- | --- | --- |
| `update_goal` 返回 `mixed` 被拒绝 | 同时传了 `status` 与 budget 字段 | `resolveUpdateGoalMode` 返回 `'mixed'` | 拆成两次调用，或使用显式 `mode` |
| 目标停在 `budget_limited` | token cap ≤ 已计入用量 | `ThreadGoalTokenBudgetExhaustedError` | 用 `update_goal(token_budget)` 提高上限或 `null` 清除 |
| 目标显示"卡住"但没有 status 变化 | 处于 `verification` wait | `ThreadGoalWaitReason` 含 `'verification'`，且 admission 不报告它 | 检查 verifier 超时/协议错误；查看 `paused(verifier_*)` |
| 复现空 final reply | 接受的 completion proposal 后响应为空 | `GOAL_FINAL_REPLY_RETRY_REASON = 'goal_final_reply_empty'` | gate 会自动重试一次；若再次为空则正常结束 |
| 无限重复同一回复 | `noProgressStreak` 持续递增 | `NO_PROGRESS_NUDGE` | 引导模型采取实质性不同行动 |
| 频繁触发 no-tool condition | toolActivity 为 `absent` / `repeated` / `rerun` | `ThreadGoalBreakerCause` | 检查是否为无副作用的只读重复（如轮询同一文件列表） |
| 凭证丢失 / account quota 耗尽 | `usage_limited(provider_quota)` | `usageRecoveryAtMs` | 若有可信恢复时间则自动恢复；否则需显式用户恢复 |
| 验证中断 | verifier 超时 / 协议 / 运行时 / 预算 / 能力问题 | `isVerificationInterruptedReason` | 用 `renderVerificationInterruptedNotice` 提示用户 |
| 存储写失败 | `ThreadGoalEpochConflictError` | `expectedUpdatedAt` 与当前不符 | 重拉取 goal 后重试，保持 CAS |

**章节来源**
- [final-reply.ts:60-174](file://packages/agent-modules/goal/src/final-reply.ts#L60-L174)
- [continuation.ts:140-232](file://packages/agent-modules/goal/src/continuation.ts#L140-L232)
- [store-port.ts:240-374](file://packages/agent-modules/goal/src/store-port.ts#L240-L374)
- [types.ts:200-260](file://packages/agent-modules/goal/src/types.ts#L200-L260)

## 结论

goal 模块围绕"**一次会话内唯一的线程目标**"这一概念，建立了清晰的四层分层：

- **类型层**（`types.ts`）定义 4 态生命周期、wait reasons、token usage 拆分与完整 state 结构，是所有横切逻辑的事实来源。
- **端口层**（`store-port.ts`）以 `ThreadGoalStore` 为单一持久化抽象，配合三类 compare-and-set 守卫与多类专用错误类，确保并发下的 CAS 语义清晰。
- **工具层**（`tool-defs.ts` / `tool-impls.ts`）以 codex 兼容的工具名暴露 `create_goal` / `update_goal` / `get_goal`，并通过 `resolveUpdateGoalMode` 与 `hasUpdateGoalTokenBudgetIntent` 精确区分"终止提议"与"预算编辑"两条路径。
- **编排层**（`continuation.ts` / `final-reply.ts` / `budget-limit.ts` / `usage-recovery.ts` / `objective-updated.ts` / `kickoff-identity.ts` / `reply-fingerprint.ts`）负责提示渲染、final-reply 门控、预算限制通知、用量恢复调度、objective 更新传播、发起者身份识别以及重复回复/无进展 breaker。

验证管线以 `VerifierPort` 为统一契约，通过 `evaluation-adapter.ts` 与 `subagent.ts` 两个适配器分别对接外部评测器与 subagent 验证器，并用 `evidence-brief.ts` / `transcript-window.ts` 两级裁剪控制证据窗口体积，用 `verification-policy.ts` 按 route 选择后端、用 `verification-interrupted.ts` 规范化中断形态。

整体而言，goal 模块通过"**模型提议只进不出、宿主持有 settle 语义**"的不对称设计，既保持了与 codex 的历史兼容性，又补齐了外部状态表面的转换守卫，是线程级自动化任务的可移植内核。