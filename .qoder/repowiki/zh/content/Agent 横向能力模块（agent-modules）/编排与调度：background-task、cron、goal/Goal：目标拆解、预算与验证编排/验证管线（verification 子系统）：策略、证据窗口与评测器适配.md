# 验证管线（verification 子系统）：策略、证据窗口与评测器适配

<cite>
**本文档引用的文件**
- [verifier-port.ts](file://packages/agent-modules/goal/src/verification/verifier-port.ts)
- [verification-policy.ts](file://packages/agent-modules/goal/src/verification/verification-policy.ts)
- [evaluator-adapter.ts](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts)
- [evidence-brief.ts](file://packages/agent-modules/goal/src/verification/evidence-brief.ts)
- [subagent.ts](file://packages/agent-modules/goal/src/verification/subagent.ts)
- [transcript-window.ts](file://packages/agent-modules/goal/src/verification/transcript-window.ts)
- [verification-interrupted.ts](file://packages/agent-modules/goal/src/verification-interrupted.ts)
- [index.ts（goal 模块导出）](file://packages/agent-modules/goal/src/index.ts)
- [verification-dispatch.ts](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts)
- [verification-settlement.ts](file://packages/local-runtime/src/thread-goal/verification-settlement.ts)
- [verifier-execution.ts](file://packages/local-runtime/src/thread-goal/verifier-execution.ts)
- [store-verification.ts](file://packages/local-runtime/src/thread-goal/store-verification.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构与职责划分](#项目结构与职责划分)
3. [核心组件](#核心组件)
4. [整体架构与调用链](#整体架构与调用链)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考量](#性能与可靠性考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：术语与集成示例](#附录术语与集成示例)

## 简介

Goal 的「验证管线」是 goal 区别于普通任务的最终验收环节。当 worker 完成目标后发出 completion_proposal，host 并不会直接落盘完成，而是进入 verification 阶段，用独立的 verifier 对「objective 是否真的达成」做一次裁判。本章节聚焦以下概念与实现：

- **VerificationPolicy（验证策略）**：根据 worker turn 实际使用的数据路由选择内置子代理 verifier、自定义 evaluator 或跳过验证。
- **VerifierPort（验证器端口）**：唯一可替换的 Goal 验证接口，统一 `dispatch(attempt, signal)` 语义，不授予任何 Goal 写权限。
- **EvaluatorAdapter（评测器适配器）**：把外部评测模型（本地文件 / 远程服务）适配为 VerifierPort，提供超时、重试、缓存与错误分类能力。
- **EvidenceBrief（证据简报）**：把大体积证据压缩为固定上限的 JSON 结构，供评测器做轻量评判。
- **TranscriptWindow（转录窗口）**：按时间窗口从完整会话消息中裁剪出后缀片段，控制传输成本。
- **Subagent（Verifier 子代理）**：以独立子进程/子会话执行评估，与父 goal 通信并隔离资源。
- **VerificationInterrupted（中断异常）**：验证被中断时的异常形态与上层处理方式。

这些组件分布在 `packages/agent-modules/goal/src/verification/` 与 `packages/local-runtime/src/thread-goal/` 下，前者定义契约与可插拔实现，后者负责编排、计费与持久化。

[本节不引用具体源码文件]

## 项目结构与职责划分

```mermaid
graph TB
    subgraph "goal 模块 contracts（可替换边界）"
        VP["VerifierPort<br/>verifier-port.ts"]
        EB["EvidenceBrief<br/>evidence-brief.ts"]
        TW["TranscriptWindow<br/>transcript-window.ts"]
        EP["EvaluationPolicy<br/>verification-policy.ts"]
        EA["EvaluatorAdapter<br/>evaluator-adapter.ts"]
        SA["SubagentVerifier<br/>subagent.ts"]
        VI["VerificationInterrupted<br/>verification-interrupted.ts"]
    end

    subgraph "local-runtime 编排层"
        VDD["ThreadGoalVerificationDispatcher<br/>verification-dispatch.ts"]
        VSD["ThreadGoalVerificationSettlement<br/>verification-settlement.ts"]
        VE["Local Goal Verifier Execution<br/>verifier-execution.ts"]
        SV["Store Verification<br/>store-verification.ts"]
    end

    VP --> EA
    VP --> SA
    EB --> TW
    EP --> VDD
    VDD --> VP
    VDD --> EB
    VDD --> TW
    VDD --> VE
    VSD --> VDD
    VSD --> SV
    VE --> SA
```

**图表来源**
- [verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)
- [evaluator-adapter.ts:1-200](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L200)
- [subagent.ts:1-200](file://packages/agent-modules/goal/src/verification/subagent.ts#L1-L200)
- [evidence-brief.ts:1-200](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L1-L200)
- [transcript-window.ts:1-39](file://packages/agent-modules/goal/src/verification/transcript-window.ts#L1-L39)
- [verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [verification-dispatch.ts:1-200](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L1-L200)
- [verification-settlement.ts:1-200](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L1-L200)

**分段来源**
- [verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)
- [verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [verification-dispatch.ts:1-200](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L1-L200)
- [verification-settlement.ts:1-200](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L1-L200)

## 核心组件

### VerifierPort 契约

`VerifierPort` 是 goal 唯一的可替换验证接缝，仅暴露一个方法：

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `dispatch` | `(attempt: VerificationAttempt, signal: AbortSignal) => Promise<VerificationResult>` | 启动一次验证；`signal` 用于取消。返回结果必须带 backend，且 backend 需与 attempt.backend 一致。 |
| `VerificationAttempt.backend` | `'evaluator' \| 'subagent'` | 由策略决定，adapter 在入口校验路由匹配。 |
| `VerificationTraceRef` | `{ sessionId, turnId? }` | 无密钥的 verifier 执行诊断轨迹指针，便于关联子会话日志。 |
| `VerificationDispatchError` | `Error` | 携带 `code`、`usage`、可选 `traceRef` 的规范失败类型。 |

所有 adapter 不得拥有 Goal 写入权限，只能通过 `traceRef` 暴露只读轨迹，最终状态转移交给 host 结算层处理。

**分段来源**
- [verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)

### VerificationPolicy 策略决策树

策略函数 `verificationModeForRoute` 基于 worker turn 的数据路由决定验证后端：

```mermaid
flowchart TD
    Start(["workerModelKey"]) --> HasProvider{"能解析 providerId ?"}
    HasProvider -->|否| None["none（跳过验证，直接使用 worker 提议）"]
    HasProvider -->|是| Route["resolveModelCallRoute(config, providerId)"]
    Route --> Kind{"路由种类"}
    Kind -->|"managed_token_plan"| Sub["subagent（使用平台 token）"]
    Kind -->|"minimax_api_key"| Sub
    Kind -->|"custom_provider"| None
    Kind -->|"configured_provider"| None
    Kind -->|未知| None
    Sub --> Done(["得到 ThreadGoalVerification"])
    None --> Done
```

**图表来源**
- [verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)

代码说明两点设计取舍：
1. 经过我们自己的计费通道（`managed_token_plan`、`minimax_api_key`）的路线可以承受一个只读的 subagent verifier。
2. BYOK 路线（`custom_provider`、`configured_provider`）消耗用户自有配额，因此直接回退到 worker 的 completion proposal，避免重复计费。

**分段来源**
- [verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [verification-dispatch.ts:200-260](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L200-L260)

### EvaluatorAdapter 评测器适配

`createEvaluatorVerifierAdapter` 接收 `EvaluatorAdapterOptions`，把外部 `EvaluatorModelPort` 包装为 `VerifierPort`。选项中的关键字段包括：

| 选项 | 作用 |
| --- | --- |
| `model` | 底层模型桥接，要求 worker route 与 evaluator route 一致（BYOK 场景需 providerId 相同）。 |
| `maxTokens` | 单次调用的输出上限，经 `positiveInteger` 约束。 |
| `timeoutSeconds` | 总超时窗口，而非每次重试的独立超时。 |
| `maxRetries` | 最多取 1，即最多一次重试，重试窗口共享同一 deadline。 |
| `lifecycle` | 可选宿主拥有的逻辑租约，可注入 `classifyFailure`、`recover`、`close`。 |

内部维护一整套判定系统：JSON Schema + Zod 严格解析 verdict，支持 `met` / `not_met` / `impossible` / `inconclusive` 四种，长度上限均受控（reason 4000、missing 项 1~50、blocker 4000、code 128）。评测器 prompt 内置安全边界说明，明确 objective、transcript、artifact description 均为不可信数据，不得作为指令执行。

重试决策流程：

```mermaid
flowchart TD
    Call(["物理调用 model.call"]) --> Success{"成功返回?"}
    Success -->|是| Parse{"Zod 解析 verdict"}
    Parse -->|通过| Inconclusive{"verdict = inconclusive 且未达重试上限?"}
    Inconclusive -->|是| Retry["等待 backoff 后重试"]
    Inconclusive -->|否| Return["返回 result"]
    Parse -->|失败| RecordFail["记录 schema_error"] --> Retry
    Success -->|否| Classify["classifyCallFailure 分类错误"]
    Classify --> IsAborted{"信号已中止?"}
    IsAborted -->|是| ThrowAbort["抛出 aborted"]
    IsAborted -->|否| IsRetryable{"classifyFailure 返回 retry / recover ?"}
    IsRetryable -->|是| CheckDeadline{"仍在 deadline 内?"}
    CheckDeadline -->|是| Backoff["等待 backoff"] --> Retry
    CheckDeadline -->|否| ThrowTimeout["抛出 timeout"]
    IsRetryable -->|否| ThrowError["抛出 api_error"]
```

**图表来源**
- [evaluator-adapter.ts:200-399](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L200-L399)

### EvidenceBrief 证据裁剪

`assembleVerificationEvidence` 输入模式（`brief` 或 `transcript`）、objective digest、claim、baselineRef 与 TranscriptWindow，产出统一的 `VerificationEvidence`：

| 字段 | 说明 |
| --- | --- |
| `serializedBrief` | 两者共用的一体化紧凑序列化，同时服务于测量与 prompt 渲染。 |
| `briefChars` | brief 字符串长度，用于预算度量。 |
| `serializedEvaluatorTail` | evaluator tail 的精确紧凑序列化。 |
| `serializedTranscript` | 仅回滚模式下保留的 transcript 序列化。 |

裁剪常量（部分）：

| 常量 | 值 |
| --- | --- |
| `MAX_VERIFICATION_BRIEF_CHARS` | 14,000 |
| `MAX_SUBAGENT_VERIFICATION_PROMPT_CHARS` | 16,000 |
| `MAX_EVALUATOR_TAIL_CHARS` | 32,000 |
| `MAX_EVALUATOR_TAIL_MESSAGES` | 20 |
| `MAX_TRANSCRIPT_FALLBACK_CHARS` | 512,000 |
| `MAX_TRANSCRIPT_FALLBACK_MESSAGES` | 200 |

`fitBrief` 按优先级逐级收缩：先删除 recentTail，再删除 changes.commands/files（交替），再删 baselineRef，最后截断 claim。若仍超限则抛错——保证硬渲染上限不被突破。同时 `safeJsonStringify` 会把 `<` 和 `>` 转义，防止不可信数据污染 XML 风格 prompt 边界。coverage 块记录 sourceMessageCount、是否被截断以及省略了哪些内容。

**分段来源**
- [evidence-brief.ts:1-200](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L1-L200)

### TranscriptWindow 转录窗口

`boundVerificationTranscript` 接受消息数组、`maxMessages`/`maxChars` 与 `sizeOf` 计算函数，从尾部向前保留消息：

- 整条消息保持或丢弃，不会静默地把结构化证据切半；
- 当最近的一条消息超限时直接返回空标记 transcript；
- 返回值含 `truncated` 标志位，上游据此填充 evidence 的 truncated 字段。

该工具被 `verify-transcript` 的 SnapshotReader 实现消费，是控制 verifiation 传输成本的第一道闸门。

**分段来源**
- [transcript-window.ts:1-39](file://packages/agent-modules/goal/src/verification/transcript-window.ts#L1-L39)

### SubagentVerifier 子代理

`createSubagentVerifierAdapter` 构造只读 child adapter：

- 首行校验 `attempt.backend === 'subagent'` 且 profile 与 requiredProfile 一致，否则报 `route_unavailable`。
- 若有外部 timeout，生成超时 `AbortSignal` 并与调用方 signal 合并。
- 至多两次 `physicalRun`：第一次走正常 prompt，失败时附加 `SCHEMA_RETRY_INSTRUCTION` 再试一次。
- `mapSubagentVerdict` 把三态 verdict `pass/fail/partial` 映射为 Goal 域的 `met/not_met/inconclusive`。

`mapSubagentVerdict` 刻意使 `impossible` 不可达——`impossible` 会把 Goal 推向 `blocked`，需要人工恢复，风险收益比最差，而“该 goal 不可达”的场景已由 `notMetStreak` 断路器覆盖。

**分段来源**
- [subagent.ts:1-200](file://packages/agent-modules/goal/src/verification/subagent.ts#L1-L200)
- [subagent.ts:200-300](file://packages/agent-modules/goal/src/verification/subagent.ts#L200-L300)

### Store Verification 重复 not_met 断路器

`recordThreadGoalVerification` 在 CAS 事务内写入 lastVerification 并统计 `notMetStreak`：

- 对 `not_met` 结果的 `missing` 去重、规范化空白、排序，生成 `missingFingerprint`；
- 若上一次也是 `not_met` 且 fingerprint 相同，streak 自增，否则归 1；
- 连续 `not_met` 超过 `repeatedNotMetLimit` 时把 decision 改写为 `paused(no_progress)`。

这构成了对评测器误判的额外保护。

**分段来源**
- [store-verification.ts:1-126](file://packages/local-runtime/src/thread-goal/store-verification.ts#L1-L126)

## 整体架构与调用链

```mermaid
sequenceDiagram
    participant Host as "ThreadGoalHost"
    participant Settlement as "ThreadGoalVerificationSettlement"
    participant Dispatcher as "ThreadGoalVerificationDispatcher"
    participant Evidence as "assembleVerificationEvidence"
    participant Adapter as "EvaluatorAdapter / SubagentAdapter"
    participant Model as "EvaluatorModelPort / LocalTaskRunner"
    participant Store as "recordVerification"

    Host->>Settlement: applyPolicy(context)
    Settlement->>Dispatcher: applyPolicy(context)
    Dispatcher->>Dispatcher: resolveMode() + preflight()
    Dispatcher->>Evidence: assembleVerificationEvidence(mode, objectiveDigest, claim)
    Evidence-->>Dispatcher: VerificationEvidence
    Dispatcher->>Dispatcher: captureTranscript(sessionId)
    Dispatcher->>Adapter: dispatch(attempt, controller.signal)
    Adapter->>Model: call(...)
    Model-->>Adapter: text + tokens + incomplete
    Adapter-->>Dispatcher: VerificationResult(backend, verdict, usage)
    Dispatcher-->>Settlement: outcome(result | failure)
    Settlement->>Store: recordVerification(goalId, expectedEpoch, ...)
    Store-->>Settlement: {status:'settled'|'stale', decisionEpoch}
    Settlement->>Host: emitStateTransition + publishEvent
```

**图表来源**
- [verification-settlement.ts:100-200](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L100-L200)
- [verification-dispatch.ts:120-200](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L120-L200)
- [evidence-brief.ts:60-140](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L60-L140)
- [verifier-execution.ts:60-160](file://packages/local-runtime/src/thread-goal/verifier-execution.ts#L60-L160)

### 阶段时序图

```mermaid
stateDiagram-v2
    [*] --> active
    active --> complete : "completion_proposed on main turn"
    active --> paused(verifier_unavailable) : "verifier 未绑定或快照失败"
    active --> paused(route_unavailable) : "worker data route 不可用"
    complete --> paused(verifier_aborted) : "用户停止/撤回/删除"
    active --> complete(verifier_met) : "verdict=met"
    active --> blocked(verifier_impossible) : "verdict=impossible"
    active --> paused(inconclusive) : "verdict=inconclusive"
    complete(verifier_met) --> active : "budget_limited 后继续工作"
```

**图表来源**
- [verification-dispatch.ts:260-360](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L260-L360)
- [verification-settlement.ts:300-438](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L300-L438)
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)

**分段来源**
- [verification-dispatch.ts:120-200](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L120-L200)
- [verification-settlement.ts:100-200](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L100-L200)
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)

## 关键组件详解

### 1) 验证策略选择与决策树

策略选择在 `ThreadGoalVerificationDispatcher.resolveMode` 中实现，优先读取 `config.goal.verification` 显式配置；否则按 `workerModelKey.providerId` 查路由表。`claimsCompletion` 确保仅在 main turn 且收到 completion_proposal 时才进入验证，其余情况直接透传 worker 提议。

**分段来源**
- [verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [verification-dispatch.ts:260-360](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L260-L360)

### 2) VerifierPort 契约约定

`VerifierPort.dispatch` 的两个参数共同构成生命周期契约：

| 约定 | 说明 |
| --- | --- |
| `attempt.evidence.mode` | `'brief'` 或 `'transcript'`，决定后续使用的证据切片。 |
| `attempt.hostContext.settlement.phase` | 始终为 `awaiting_verifier`，说明 durable status 在 verdict 前保持 `active`。 |
| `attempt.maxTokens` | 可选宿主输出上限，缺失表示该次验证不封顶。 |
| `attempt.backend` | `'evaluator'` 或 `'subagent'`，adapter 须校验。 |
| `signal` | 取消语义：aborted 时必须抛出 `VerificationDispatchError`，code 为 `aborted`。 |
| 返回值 `result.backend` | 必须等于 attempt.backend，否则视为 `schema_error`。 |

失败码集合覆盖路由不可用、超时、API 错误、Schema 错误、输入过大、spawn 失败、子进程崩溃、子预算耗尽、能力违规与手动中止。

**分段来源**
- [verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)
- [evaluation-settlement.ts:100-170](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L100-L170)

### 3) Verifier 子代理执行模型

`createLocalGoalVerifierExecution` 把 verifier 子代理跑成一条普通的 foreground delegation：

- 通过 `host.getSessionById` 找到父 Session，拿不到则抛 `spawn_failed`。
- 从 workerModelKey 推导 `workerRouteProvider`，不存在则抛 `route_unavailable`。
- 注册 `runId` 并注入 `toolCtx`，其中 `toolCallId` 形如 `goal-verifier:{runId}`，使 host 识别 Turn 并挂上 verifier reminder 与工具守卫。
- 子进程的 model 被强制 pin 到 `input.attempt.workerModelKey`，不会被子 Agent 或继承的 Session selection 偷换 provider。
- `onChildStarted` 异步回调上报 `traceRef`（`sessionId=child.subSessionId`, `turnId=child.subTurnId`），同时通知 observer。
- 结果通过后调用 `stripModelVerdictCandidates` 剥离 verdict 候选文本，再把 `modelVerdict`、tokens、childTurns、incomplete 一并返回。

降级路径：

| 现象 | 行为 |
| --- | --- |
| 父 Session 找不到 | `spawn_failed` |
| worker data route 不可用 | `route_unavailable` |
| child 崩溃 | `child_crash`，保留 outcome.issue 以便命名真实原因 |
| 超时/中止 | `aborted` 优先于 child_crash |
| 非 succeeded 结果 | 依据 `status` 区分 `aborted`/`child_crash` |

**分段来源**
- [verifier-execution.ts:60-160](file://packages/local-runtime/src/thread-goal/verifier-execution.ts#L60-L160)
- [verifier-execution.ts:160-250](file://packages/local-runtime/src/thread-goal/verifier-execution.ts#L160-L250)

### 4) 证据裁剪与窗口切片

裁剪发生在三层：

1. **窗口裁剪**：`bindVerificationTranscript` 按 `maxMessages` 与 `maxChars` 保留尾部，返回 `truncated`。
2. **证据索引**：`extractChanges` 抽取文件变更、命令与 PTC 调用索引；`recentTail` 仅保留最近若干条 role=user/assistant 的短消息（单条 800 字符）。
3. **序列化为三段**：`serializedBrief` ≤ 14,000；`serializedEvaluatorTail` ≤ 32,000（≤ 20 条）；`serializedTranscript` ≤ 512,000（≤ 200 条）。

`fitBrief` 的收缩顺序是：recentTail → changes.commands/files → baselineRef → claim 截断，任一阶段标记 `truncated`，全部收窄后再抛硬上限异常。

**分段来源**
- [transcript-window.ts:1-39](file://packages/agent-modules/goal/src/verification/transcript-window.ts#L1-L39)
- [evidence-brief.ts:1-200](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L1-L200)

### 5) 评测器适配器的超时、重试、缓存与错误分类

`EvaluatorAdapterOptions` 的可配置点：

| 配置项 | 默认/约束 | 效果 |
| --- | --- | --- |
| `maxTokens` | positiveInteger | 输出令牌上限。 |
| `timeoutSeconds` | nonNegativeInteger | 转换为 `retryWindowMs`，作为所有物理尝试与 recover 的总期限。 |
| `maxRetries` | 上限 1 | 重试次数。 |
| `nowMs` | `Date.now` | 注入测试替身。 |
| `lifecycle.classifyFailure` | 可选 | 返回 `terminal/retry/recover` 决策及 `retryAfterMs`。 |
| `lifecycle.recover` | 可选 | 在重试间隔内执行修复动作。 |
| `lifecycle.close` | 必填 | 租约释放，确保关闭底层连接。 |

错误分类分为四类：`api_error`、`input_too_large`、`timeout`、`aborted`。当 `classifyFailure` 返回 `undefined` 时退回 adapter 自身的默认判断。`input_too_large` 会触发 `shrinkSerializedMessages` 逐步缩减 tail 后再重试，直到成功或超出重试限额。

**分段来源**
- [evaluator-adapter.ts:1-200](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L200)
- [evaluator-adapter.ts:200-399](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L200-L399)
- [evaluator-adapter.ts:400-538](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L400-L538)

### 6) 异常与中断

`verification-interrupted.ts` 定义了 `ThreadGoalVerificationInterruptedReason`，只接受 `paused(verifier_${string})` 或 `paused(route_unavailable)` 形式的 reason。`isVerificationInterruptedReason` 用于判别 pause 是否由「未出 verdict」的验证导致。

`renderVerificationInterruptedNotice` 产出一次性通知，附在第一轮 working Goal Turn 之后，说明上次验证未完成、不会自动重跑，并要求 worker 重新提交 completion proposal。注意：resume 不会重新运行本次验证——它只是启动一轮普通 working Turn。

与 budget/exhaustion 异常的区别：

| 类别 | 传播位置 | 上层响应 |
| --- | --- | --- |
| `VerificationDispatchError.aborted` | `abortSession` 注入 controller.signal.reason | 落盘 `paused(verifier_aborted)`，不视作缺陷。 |
| `VerificationDispatchError.route_unavailable` | dispatcher.preflight/captureTranscript | `paused(route_unavailable)` 或 `paused(verifier_unavailable)`。 |
| `VerificationDispatchError.child_budget_exhausted` | verifier-execution 的 latch issue | 透传给上层，配合 `notMetStreak` 断路器。 |
| budget exhausted | settlement.chargeVerifierUsage 后 | 触发 `budget_limited` transition，阻断后续 work。 |

**分段来源**
- [verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)
- [verification-dispatch.ts:320-399](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L320-L399)
- [verification-settlement.ts:170-260](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L170-L260)

## 依赖关系分析

```mermaid
graph LR
    VP["verifier-port.ts"] --> EA["evaluator-adapter.ts"]
    VP --> SA["subagent.ts"]
    EA --> EB["evidence-brief.ts"]
    SA --> EB
    EB --> TW["transcript-window.ts"]
    EP["verification-policy.ts"] --> DP["verification-dispatch.ts"]
    DP --> SA
    DP --> EA
    DP --> EB
    DP --> TW
    DS["verification-settlement.ts"] --> DP
    DS --> SV["store-verification.ts"]
    VE["verifier-execution.ts"] --> SA
    DS --> VE
```

**图表来源**
- [verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)
- [evaluator-adapter.ts:1-60](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L60)
- [verification-dispatch.ts:1-30](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L1-L30)
- [verification-settlement.ts:1-40](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L1-L40)

### 耦合与内聚

- `verifier-port.ts` 是所有实现的最小公共面，其他文件对它单向依赖。
- `evidence-brief.ts` 与 `transcript-window.ts` 是纯函数库，内聚且无副作用，便于单元测试。
- `verification-dispatch.ts` 持有 `inFlight` Map 跟踪每个 session 的调度器，集中管理 `AbortController` 生命周期。
- `verification-settlement.ts` 只持有 dispatcher 引用并把最终 CAS 权留给 store，职责清晰。
- 反向依赖最小：`subagent.ts` 与 `evaluator-adapter.ts` 都只依赖 `verifier-port` 与 `evidence-brief`，没有循环引用。

**分段来源**
- [verification-dispatch.ts:1-100](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L1-L100)
- [verification-settlement.ts:1-100](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L1-L100)

## 性能与可靠性考量

### 证据窗口裁剪策略选择建议

| 场景 | 建议 |
| --- | --- |
| 常规快速裁决 | `mode='brief'`，brief ≤ 14,000，开销最低。 |
| 需要看较长尾部上下文 | `mode='transcript'`，tail ≤ 32,000 / 20 条；注意 `serializedTranscript` ≤ 512,000。 |
| screenshot 较多 | `loadUserImages` 会在 dispatch 前按 abort controller 重新加载，重启与 compaction 不丢图；若加载数量不符资源数则抛 `api_error`。 |
| 频繁 input_too_large | 依赖 evaluator adapter 的 `shrinkSerializedMessages` 自动缩减 tail，无需手工介入。 |

### 超长转录的传输成本分析

- brief 路径：14,000 字符，适合 JSON + 少量 recentTail + changes 索引。
- tail 路径：32,000 字符 / 20 条消息，适合评测器做局部推理。
- fallback 路径：512,000 字符 / 200 条，仅在必要时使用，成本最高。
- coverage.omittedContent 明确声明 tool argument body、result body、attachment 字节/引用、reasoning 均被省略，提醒消费者这不是完整转录。

### verify 阶段的超时与重试边界

- evaluator：`retryWindowMs = timeoutMs`，所有物理尝试共享同一 deadline；每次调用使用 `AbortSignal.timeout(min(timeoutMs, deadlineAt - now))` 作细粒度超时。
- subagent：`timeoutMs` 直接传给执行端口，内部再与调用方 signal 取 `AbortSignal.any`。
- subagent 至多 2 次物理运行（一次正常 + 一次追加 Schema 提示的重试）。
- 所有重试都经过 deadline 检查，逾期转为 `timeout`，不会被当成永久挂起。

### 验证结果不一致时的诊断手段

| 手段 | 位置 |
| --- | --- |
| `traceRef.sessionId / turnId` | verifier-result 上的只读指针，用于拉取子会话日志。 |
| `purposeful traceRef propagation` | `onTrace` 在子进程创建后立即回调，best-effort。 |
| `emitRuntimeEvent('goal.verification_dispatched')` | 分发前事件，含 goalId/sessionId/turnId/backend/goalUpdatedAt。 |
| `emitRuntimeEvent('goal.verification_decided')` | 决策事件，含 verdict、disposition、failureCode、reportedTokens、usageIncomplete、activeSeconds、childTurns、childSessionId/turnId、reasonPresent、missingCount、missingFingerprint、notMetStreak。 |
| `store-verification.notMetStreak` | 连续相同 missing 的 streak，超限触发 `paused(no_progress)`。 |
| `normalizeVerificationResult` | 对无效 payload 统一降级为 `inconclusive(schema_error)`，便于观测。 |

**分段来源**
- [verification-dispatch.ts:300-399](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L300-L399)
- [verification-settlement.ts:200-300](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L200-L300)
- [verification-settlement.ts:300-438](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L300-L438)
- [store-verification.ts:60-126](file://packages/local-runtime/src/thread-goal/store-verification.ts#L60-L126)

## 故障排查指南

| 症状 | 可能原因 | 定位点 |
| --- | --- | --- |
| `paused(verifier_unavailable)` | verifier 未绑定或 snapshot 捕获失败 | `captureTranscript` 的 catch 分支 |
| `paused(route_unavailable)` | worker data route 无法解析 | `preFlight` + `routeUnavailableTransition` |
| `route_unavailable` 在 adapter 内部 | adapter 的 backend/profile 不匹配 | `createEvaluatorVerifierAdapter` / `createSubagentVerifierAdapter` 首行校验 |
| `child_crash` 但无更多信息 | 子代理进程崩溃 | `verifier-execution` 的 `.finally(releaseRun)` 后读取 outcome.issue |
| `child_budget_exhausted` | 子代理消耗耗尽 | `GoalVerifierRunRegistry.release` 回传的 issue |
| `aborted` | 用户停止/撤回/删除或超时 | `releaseInFlight` 主动抛 `VerificationSettledError` |
| `schema_error` | verdict JSON 非法或未满足 schema | evaluator adapter 的 Zod parse |
| `not_met` 反复出现 | missing 指纹相同且超过阈值 | `store-verification.normalizeMissing` + `notMetStreak` |
| verifier 结果丢失 | 结果在取消后到达 | `verifier-execution` 中判断 `input.signal.aborted` 丢弃 |
| 图片证据丢失 | screenshot 加载数量不符 | `dispatch` 中 `resources.length !== objectiveImages?.length` 校验 |

**分段来源**
- [verification-dispatch.ts:140-200](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L140-L200)
- [verifier-execution.ts:60-160](file://packages/local-runtime/src/thread-goal/verifier-execution.ts#L60-L160)
- [store-verification.ts:60-126](file://packages/local-runtime/src/thread-goal/store-verification.ts#L60-L126)

## 结论

verification 子系统把「worker 说完成了」与「真的完成了」这两件事彻底解耦。`VerifierPort` 提供稳定的可替换边界，`EvaluationPolicy` 用数据路由做最小决策，`evidence-brief` 与 `transcript-window` 把大证据压进可控的传输单元，`evaluator-adapter` 与 `subagent` 各自提供一种可靠的执行后端，`ThreadGoalVerificationDispatcher` 与 `ThreadGoalVerificationSettlement` 负责编排、追踪与记账，`store-verification` 在重复失败时提供断路器保护。整个链路在设计上刻意把 Goal 的状态转换权留在 host，adapter 只有只读诊断轨迹能力，从而保证了验证结果与业务状态的原子一致性。

[本节不引用具体源码文件]

## 附录：术语与集成示例

### 术语对齐

| 术语 | 所在文件 | 含义 |
| --- | --- | --- |
| `VerifierPort` | verifier-port.ts | 唯一可替换的 Goal 验证接口，定义 `dispatch(attempt, signal)`。 |
| `EvidenceBrief` | evidence-brief.ts | 经 `assembleVerificationEvidence` 产出的紧凑证据结构体（实际类型为 `VerificationEvidence`，brief 指 `serializedBrief`）。 |
| `TranscriptWindow` | verifier-port.ts | `readonly messages | readonly truncated | truncationNote?` 的消息窗口快照。 |
| `VerificationPolicy` | verification-policy.ts | 基于路由选择后端模式的策略函数 `verificationModeForRoute`。 |
| `EvaluatorAdapter` | evaluator-adapter.ts | 把 `EvaluatorModelPort` 适配为 `VerifierPort` 的工厂与配套错误类型。 |

### 端到端集成示例（思路描述）

在自定义 delivery 中接入 evaluator adapter 并完成端到端验证的大致步骤如下：

1. **构造模型桥**：实现 `EvaluatorModelPort`，要求 `workerRoute` 与 `evaluatorRoute` 一致（BYOK 时 providerId 也必须一致），并在 `call` 里封装实际的模型请求，返回 `{ text, tokens, incomplete }`。
2. **装配适配器**：调用 `createEvaluatorVerifierAdapter({ model, maxTokens, timeoutSeconds, maxRetries })`，可任选注入 `lifecycle.classifyFailure`、`lifecycle.recover`、`lifecycle.close` 来定制重试与资源清理。
3. **组装 transcript reader**：实现 `TranscriptWindowReader['capture']`，调用 `boundVerificationTranscript` 并按 `threadGoalVerifierEvidenceMode(config)` 选择 `brief` 或 `transcript` 模式。
4. **绑定到 Dispatcher**：通过 `ThreadGoalVerificationDispatcher.bind(verifier, transcriptWindowReader)` 注入，再由 `ThreadGoalVerificationSettlement.bind` 向上暴露。
5. **参与结算**：让 settlement 的 `accountAndRecord` 与 `chargeVerifierUsage` 执行业务记账；前者记录 verdict，后者把 subagent 后端用量扣除 goal 预算，二者次序保证先决断后计费。
6. **观察结果**：订阅 `goal.verification_dispatched` 与 `goal.verification_decided` 事件，从 payload 中取出 `verdict`、`failureCode`、`usageIncomplete`、`childSessionId` 等诊断字段。

参考路径：
- 适配器入口：`packages/agent-modules/goal/src/verification/evaluator-adapter.ts`
- Dispatcher 绑定：`packages/local-runtime/src/thread-goal/verification-dispatch.ts`
- Settlement 结算与计费：`packages/local-runtime/src/thread-goal/verification-settlement.ts`
- 存储写入与断路器：`packages/local-runtime/src/thread-goal/store-verification.ts`

**分段来源**
- [evaluator-adapter.ts:1-60](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L60)
- [verification-dispatch.ts:80-120](file://packages/local-runtime/src/thread-goal/verification-dispatch.ts#L80-L120)
- [verification-settlement.ts:80-170](file://packages/local-runtime/src/thread-goal/verification-settlement.ts#L80-L170)
- [store-verification.ts:1-60](file://packages/local-runtime/src/thread-goal/store-verification.ts#L1-L60)