# Session/Turn 生命周期与 PiTurnRunner

<cite>
**本文档引用的文件**   
- [pi-turn-runner.ts](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts)
- [types.ts](file://packages/agent-core/src/pi-turn-runner/types.ts)
- [turn.ts](file://packages/agent-core/src/pi-turn-runner/turn.ts)
- [defaults.ts](file://packages/agent-core/src/pi-turn-runner/defaults.ts)
- [events.ts](file://packages/agent-core/src/pi-turn-runner/events.ts)
- [llm.ts](file://packages/agent-core/src/pi-turn-runner/llm.ts)
- [content-review.ts](file://packages/agent-core/src/pi-turn-runner/content-review.ts)
- [turn-timing.ts](file://packages/agent-core/src/pi-turn-runner/turn-timing.ts)
- [request-image-limit.ts](file://packages/agent-core/src/pi-turn-runner/request-image-limit.ts)
- [metrics.ts](file://packages/agent-core/src/pi-turn-runner/metrics.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖分析](#依赖分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

`PiTurnRunner` 是 agent-core 中负责「一次 LLM 回合（Turn）」的装配层。它接收宿主的输入，构建 Agent、工具列表、事件桥接器与历史游标，驱动 Agent 循环，并把 pi AgentEvent 转换为宿主可消费的 `RuntimeEvent`；最终以 `session.status` 终帧结束。

关键设计目标有两个：

- **进程级默认值与每轮状态分离。** `PiTurnRunner` 实例可以跨 session 复用，只持有 `messageIdAllocator`、`nowMs`、`logger`、`metricsClient`、`toolContextSizeEstimator`、`onLLMRequestFailure`、`observeLLMRequest`、`registryMetrics`、`llmCaptureFactory` 等进程级配置。每次调用 `runTurn(input)` 都会通过 `newTurn()` 构造全新的 per-turn 状态（tool 列表、组合后的 `streamFn`、EventBridge、event-id / seq 计数器、重试/抢占/内容审核状态等），从而保证多轮并发安全与无共享可变状态。
- **严格的顺序约定。** 一轮完整执行必须按 `emitRunning` → `newAgent` → `subscribeEvents` → LLM call loop → terminal frame 的顺序推进，且所有退出路径（正常完成、失败、中止、yield）都经过 `finally` 中的 `recorder.settle()` 与 `recorder.finish(...)`，使总耗时与 busy time 始终平衡。

本轮文档将围绕这些装配契约展开，逐项说明 `RunTurnInput` / `RunTurnResult` / `RunTurnCaller` / `RunTurnStartMode` / `RunTurnWake` / `RunTurnAgentKind` 的字段语义，并给出最小调用示例。

## 项目结构

本次涉及的核心代码集中在 `packages/agent-core/src/pi-turn-runner/`，其职责划分如下：

```mermaid
graph TB
    subgraph "装配与生命周期"
        PT["pi-turn-runner.ts<br/>PiTurnRunner.runTurn()"]
        TYPES["types.ts<br/>输入/输出类型"]
        DEFAULTS["defaults.ts<br/>进程级默认值"]
    end

    subgraph "Per-Turn 状态"
        TURN["turn.ts<br/>newTurn() 组装 streamFn 管线"]
        HISTORY["history.ts<br/>历史写入与尾部刷盘"]
        BRIDGE["../event-bridge/index.js<br/>EventBridge 翻译 RuntimeEvent"]
    end

    subgraph "事件流"
        EVENTS["events.ts<br/>emitRunning / emitTerminal / subscribeEvents"]
        TERMINAL["terminal.ts<br/>终止原因计算"]
    end

    subgraph "LLM 流包装"
        LLM["llm.ts<br/>composeStreamFn / setLLMHook"]
        TIMEOUT["llm-stream-timeout.ts<br/>首事件/空闲超时"]
        RETRY["llm-retry.ts<br/>withLLMRetry 重试"]
        PREEMPT["llm-preemption.ts<br/>withLLMCallPreemption"]
        FAILURE["llm-stream-failure.ts<br/>流失败诊断"]
        REJECTED["rejected-media-retry.ts<br/>媒体拒绝重试"]
    end

    subgraph "治理与度量"
        METRICS["metrics.ts<br/>pi_* 指标与 busy time"]
        CONTENT["content-review.ts<br/>网关 content_error 处理"]
        TT["turn-timing.ts<br/>阶段标记与可见文本"]
        IMG["request-image-limit.ts<br/>请求图片数量上限"]
    end

    PT --> TURN
    PT --> EVENTS
    PT --> METRICS
    PT --> DEFAULTS
    PT --> TYPES
    TURN --> LLM
    TURN --> RETRY
    TURN --> PREEMPT
    TURN --> REJECTED
    EVENTS --> BRIDGE
    EVENTS --> TERMINAL
    LLM --> TIMEOUT
    METRICS --> TT
```

**图表来源**
- [pi-turn-runner.ts:1-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L1-L323)
- [turn.ts:1-531](file://packages/agent-core/src/pi-turn-runner/turn.ts#L1-L531)
- [events.ts:1-200](file://packages/agent-core/src/pi-turn-runner/events.ts#L1-L200)

**本节来源**
- [pi-turn-runner.ts:1-30](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L1-L30)

## 核心组件

### PiTurnRunner 类

`PiTurnRunner` 是一个进程级单例容器。构造函数把用户传入的可选项归一化为实例字段：

| 属性 | 来源 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `messageIdAllocator` | `options.messageIdAllocator` | `defaultMessageIdAllocator`（使用 `crypto.randomUUID()` 回退到时间戳+随机串） | 为助手消息分配全局唯一 `message_id`，适合后端接入 archon_server 的 `BeginAssistantMessage` RPC |
| `now` | `options.nowMs` | `defaultNowMs`（`Date.now()`） | 每轮计时源 |
| `metricsClient` | `options.metricsClient` | 缺省不注入 | 底层 MetricsClient 透传 |
| `logger` | `options.logger` | `{...noopLogger, ...options.logger}` | debug/info/warn/error，全量缺省时为空实现 |
| `toolContextSizeEstimator` | `options.toolContextSizeEstimator` | 缺省 | 工具上下文大小估算，仅以有值时传给 `beginTurn` |
| `llmCaptureFactory` | `options.llmCaptureFactory` | 缺省 | 按需 per-turn 创建 LLM 上下文捕获记录器；缺省时 capture 代码不出现在请求路径上 |

注意：`onLLMRequestFailure`、`observeLLMRequest`、`registryMetrics` **不**直接作为实例字段，而是在构造 `newPiTurnMetrics(...)` 时被消费，用于注册物理请求生命周期的 hook 与指标报告策略。

**本节来源**
- [pi-turn-runner.ts:70-140](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L70-L140)
- [defaults.ts:1-66](file://packages/agent-core/src/pi-turn-runner/defaults.ts#L1-L66)

### RunTurn 输入与返回值

`runTurn<TCtx>(input): Promise<RunTurnResult>` 是唯一的对外入口。

**RunTurnInput 关键字段**

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `sessionId` / `turnId` | `string` | 会话与回合标识，用于事件、历史、指标与错误上报 |
| `workspaceDir` | `string` | 工作目录，供工具解析相对路径 |
| `systemPrompt` | `string` | 系统提示词，经 `before_llm` hook 与 prepared observer 传入模型 |
| `userMessage` | `UserMessageInput` | 用户正文、附件与 `hostMetadata`；后者在 provider 投影中被移除 |
| `startMode` | `RunTurnStartMode` | 新回合启动方式：见下 |
| `llm` | `LLMModelConfig` | 模型路由、apiKey、streamFn、thinkingLevel、缓存保留、maxTokens、输出预算等 |
| `eventWriter` | `PiEventWriter` | 宿主侧事件落盘与扇出，支持 `pushRuntime` 与批量 `appendEvents` |
| `history` | `AgentMessage[]` | 可选历史；省略则由 runner 追加 userMessage |
| `beforeUserMessages` | `(PiBeforeLlmCallAppendMessage \| UserMessage)[]` | 紧贴在真实用户之前插入的隐藏消息 |
| `signal` | `AbortSignal` | 宿主取消信号；已中止则直接跳过 agent 启动 |
| `toolConfig` | `ToolConfig<TCtx>` | 工具列表、PTC 子目录、缺失工具解析、禁用内置回退 |
| `hooks` | `PiTurnHooks` | 钩子集合：before/after LLM、tool、history changed、stepEnd |
| `llmRetry` | `Omit<LLMRetryOptions, 'sessionId'|'turnId'|'scope'>` | 框架层 transport 重试开关 |
| `contentReview` | `ContentReviewTurnOptions` | 网关内容审核 action=4 的重发策略 |
| `llmPreemption` | `LLMCallPreemption` | 宿主可选的运行时抢占能力 |
| `captureToolTiming` | `boolean` | 非生产环境打开，转发到 `EventBridgeContext.captureToolTiming` |
| `toolCallContent` | `TurnToolCallContent` | 工具调用内容注册表 |
| `caller` | `RunTurnCaller` | 发起方分类，作为低基数字段 |
| `agentKind` | `RunTurnAgentKind` | 代理类型标签 |
| `wake` | `RunTurnWake` | 谁唤醒本轮，决定 turn-level first-output 指标标签 |
| `turnTiming` | `PiTurnTiming` | 接受→首次请求阶段的节拍，仅第一轮 attempt 传入 |
| `turnVisibleText` | `TurnVisibleTextMark` | 首轮可见文本节拍；同一 mark 传给每次 attempt |
| `eventIdGenerator` / `runtimeSeqGenerator` | 函数 | 逻辑 Turn 级重试共享的事件 id 与序列号来源 |
| `getSteeringMessages` | `(SteeringPollContext?) => Message[]` | 本轮运行中接受的附加消息，注入下一次 LLM 跳转前 |
| `shouldStopAfterSteering` / `shouldStopAfterTurn` | 回调 | 主机侧 steering admission 失败或当前 step 结束后优雅结束 |
| `isWorkClosed` / `tryBeginClose` | 回调/原子密封 | 关闭后不再接受普通工作，steering poll 变成 exit boundary |
| `isYieldStopped` | 回调 | yield 态探测，true 时本轮不写终帧 |
| `resumeAssistantMessageId` | `string` | `resume-tool-calls` 模式下的显示 msg_id |

**RunTurnStartMode**

- `'prompt'` — 携带 `userMessage` 新建一条助理消息（默认）。
- `'continue'` — 从已有 history 继续，不追加 `userMessage`。
- `'resume-tool-calls'` — 重新执行上次助理消息中尚未产生 result 的工具调用，保留原始 id。
- `'settle-interrupted-tool-calls'` — 给这些调用打上中断错误结果后继续，让模型自行决策。

**RunTurnCaller**

低基数标签：`'chat'`、`'cron'`、`'channel_feishu'`、`'team'`、`'compact'`、`'permission_llm'`。

**RunTurnWake / RunTurnAgentKind**

分别由宿主分类后通过 `wakeField(wake)` 与 `agentKindField(agentKind)` 条件展开进输入，未分类时不留相应键。

**RunTurnResult**

仅当本轮因网关 `content_error` 结束时包含结构化 `contentReview`（`ContentReviewOutcome`），其余情况返回空对象 `{}`。

**本节来源**
- [types.ts:1-200](file://packages/agent-core/src/pi-turn-runner/types.ts#L1-L200)
- [types.ts:201-467](file://packages/agent-core/src/pi-turn-runner/types.ts#L201-L467)

### newTurn 与 Per-Turn 状态

`newTurn(input, { allocator, nowMs, logger, metrics, llmCapture })` 构造的是**不可被其他 turn 复用的对象**。它解析 model config，生成 tool 列表、组合后的 `streamFn`、辅助 `auxiliaryStreamFn`、EventBridge 与 per-turn 的 event-id / seq 计数器，并维护以下状态：

| 字段 | 用途 |
| --- | --- |
| `bridge` | EventBridge，把 AgentEvent 翻译为 RuntimeEvent，提供 `getActiveAssistantMessageId` |
| `tools` | 经 `newTools` 封装的 `AgentTool[]`，内嵌 `readAssistantMessageId` 引用 |
| `assistantMessageIds` | `WeakMap<AgentMessage, string>`，记录每条助理消息最终 display msg_id |
| `blockedToolCalls` | step 本地准入事实，不会持久化 |
| `syntheticResponse.pending` | 宿主在 `before_llm` 中以 `respond` 形式返回的待填充响应 |
| `rejectedAssistantMessages` | message_end 之后仍被 pi 循环引用的被拒消息 |
| `preemption` | 可抢占请求与 resend 相位 |
| `recovery` | 单次 LLM 调用内的转错恢复（`used`/`pending`/`active`/`lastRequest`/`lastRequestPrepared`/`turnFailureRecoveries`/`replacedFailure`/`restoredFailure`） |
| `contentReview` | 网关内容审核单轮状态 |

**本节来源**
- [turn.ts:1-200](file://packages/agent-core/src/pi-turn-runner/turn.ts#L1-L200)
- [turn.ts:201-531](file://packages/agent-core/src/pi-turn-runner/turn.ts#L201-L531)

## 架构总览

`runTurn` 的控制流是「七步法」，并在 finally 做收尾：

```mermaid
flowchart TD
    Start(["runTurn 入口"]) --> B["步骤 1：llmCaptureFactory 创建 per-turn capture<br/>newTurn 构造 all-per-turn 状态"]
    B --> E1["步骤 2：await emitRunning(turn)<br/>写出 session.status running 帧"]
    E1 --> MarkRun["recorder.markRunning()"]
    MarkRun --> A1["步骤 3：newAgent(turn) 构造 Agent"]
    A1 --> CapRelay{"存在 llmCapture?"}
    CapRelay -->|是| Relay["订阅 agent.subscribe 并 relayToCapture"]
    CapRelay -->|否| H1["步骤 4：setToolHooks / setLLMHook"]
    Relay --> H1
    H1 --> H2["newHistory 建立历史游标"]
    H2 --> S1["步骤 5：subscribeEvents 创建串行队列"]
    S1 --> PTC["createPtcToolExecutor 注入 context.ptcExecutor"]
    PTC --> C1{"signal.aborted?"}
    C1 -->|是| Abort["unsubscribe + drain + emitTerminal(aborted)"]
    C1 -->|否| Signal["挂载 abort listener"]
    Signal --> D1["步骤 6：bindPreemption / runAgent(...)"]
    D1 --> D2["步骤 7：events.drain + history.flushTail"]
    D2 --> Yield{"isYieldStopped?"}
    Yield -->|是| YieldOut["termination=aborted 且不写终帧"]
    Yield -->|否| Term["emitTerminal(reason ?? completed)"]
    Term --> Ret["返回 contentReview 或 {}"]
    Abort --> End(["结束"])
    YieldOut --> End
    Ret --> End
```

**图表来源**
- [pi-turn-runner.ts:140-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L140-L323)

### 完整顺序

1. **步骤 1 — 构造 per-turn 状态。** `llmCaptureFactory?.({ sessionId, turnId })` 在 `newTurn` 之前执行；`newTurn` 内部 `composeStreamFn` 组装最内层的 `streamSimple` + `withContentReviewErrorShield` + `withHostMaxOutputTokens` + `cacheRetention` + `maxTokens` + `headers` + `fetch` + `wrapStreamFnWithTimeout(LLM_REQUEST_TIMEOUT_MS)` + `withLLMStreamTimeouts`，逐层向外再由 `turn.ts` 包上 retry → rejected-media-check → preemption → requestPhase → synthetic response → content review。
2. **步骤 2 — `emitRunning`。** 写出第一帧 `session.status`，让订阅方在任意 LLM/tool 输出到达前都能看到回合启动。写出失败会走 `tryRecordTerminalFailure({ errorSource: 'event_writer', errorKind: 'delivery' })`。
3. **步骤 3 — `newAgent`。** 注入 system prompt、model、tools 与 history。
4. **步骤 4 — `setToolHooks` / `setLLMHook`。** 工具 hook 包裹前后执行；`setLLMHook` 设置 `transformContext`，把 `beforeLLM` 的 durable replacement 与 tail marker 提交进 history。
5. **步骤 5 — `subscribeEvents`。** 每个 `AgentEvent` 汇入同一串行队列：bridge 翻译、flush、message/tool 边界驱动 `history.flushTail()`、执行 `onStepEnd` 钩子；保证 `RuntimeEvent` 顺序与旧单体 runner 一致。
6. **步骤 6 — 取消逻辑与 `runAgent`。** 若 `signal.aborted` 则为 true，直接 `unsubscribe`、`drain`、发出 aborted 终帧。否则挂一次性 abort listener 转发到 `agent.abort()`；`runAgent` 等待 idle。
7. **步骤 7 — 收尾。** `events.drain()`、`history.flushTail()`；yield 态不写终帧；`termination = reason ?? events.forcedTermination() ?? { kind: 'completed' }`；最后 `emitTerminal` 并返回 `contentReview`。

### try/finally 资源清理

所有退出路径都进入 `finally`：解绑 abort、从 `context` 删除 `ptcExecutor`、解绑 capture relay、调用 `llmCapture.drain?()`（异常被吞掉并 warn）、`recorder.settle()`、`recorder.finish(termination, signal.reason, thrown)`。这意味着无论是否抛错，turn 总耗时与 busy time 都保持平衡；`termination` 未定义表示 `runTurn` 抛错了，没有写出终帧。

**本节来源**
- [pi-turn-runner.ts:140-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L140-L323)

## 组件详解

### Plan → Execute → Tool → Observe → Next Step 回合执行流程

本轮执行并非线性单向，而是由 pi Agent 驱动的迭代循环，runner 在循环两端提供编排点。

```mermaid
sequenceDiagram
    participant Host as "宿主"
    participant Runner as "PiTurnRunner"
    participant Turn as "newTurn() turnState"
    participant Agent as "pi Agent"
    participant Provider as "Provider StreamFn"
    participant Tools as "工具"
    participant Hist as "history / bridge"

    Host->>Runner: runTurn(input)
    Runner->>Turn: composeStreamFn + withLLMRetry + media check + preemption
    Runner->>Runner: emitRunning(turn)
    Runner->>Agent: newAgent(turn)
    Runner->>Runner: subscribeEvents 建立串行队列
    Runner->>Agent: runAgent(agent, turn, convergeAtIdle, dispatch)

    Agent->>Agent: plan / execute
    Agent->>Provider: 首轮 initial 流
    Provider-->>Agent: text_delta / thinking_delta / toolcall_delta
    Agent->>Hist: bridge.pushRuntime 翻译为 RuntimeEvent
    Agent->>Tools: 执行工具
    Tools-->>Agent: tool result
    Agent->>Provider: iteration 轮
    Provider-->>Agent: 文本/思考流
    Agent->>Hist: flushTail() 刷入历史
    Agent->>Agent: next step (obtain idle)
    Agent-->>Runner: 返回 termination 或 undefined
    Runner->>Runner: drain + flushTail + emitTerminal
    Runner-->>Host: RunTurnResult
```

**图表来源**
- [turn.ts:201-531](file://packages/agent-core/src/pi-turn-runner/turn.ts#L201-L531)
- [pi-turn-runner.ts:140-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L140-L323)

#### turnConversation 的历史投影

`turnConversation(input.history)` 只在 metric 层面使用，向指标系统暴露一个稳定的对话视角（`conversations` 标签维度），不会改变请求内容本身。它把每轮的历史消息投影为指标可读的结构，便于看板按对话维度聚合延迟与失败率。

#### withTurnRequestPhase（TURN_REQUEST_PHASE）

`TurnRequestPhase` 有三种取值：`initial`（回合第一次调用及其 transport 重试）、`iteration`（同回合后续调用）、`compaction`（自动压缩调用的辅助调用）。`withTurnRequestPhase(inner, phaseOf, header)` 以 Symbol 键 `TURN_REQUEST_PHASE` 把 phase 打在 options 上，并在 host 指定了 `turnPhaseHeader` 时把它放入 request headers。由于 Symbol key 不参与 JSON 序列化，也不会落到 provider payload 中；而 object spread 保证外层 wrapper 也能看到它。

phase 判定由 `mainPhase()` 驱动：预抢占 resend 先读取 `preemption.resendPhase` 并删除它，否则用逻辑调用计数判断——第 0 次为 `initial`，后续为 `iteration`。这样一次被抢占的请求重发后仍能保持原相位（例如第一次请求被抢占，重发仍然是 `initial`）。

#### 可见文本标记（createTurnVisibleTextMark）

`TurnVisibleTextMark` 由宿主为每轮创建一个 `mark()` + `bind(onMark)` 对，再随每次 attempt 传入：

- `bind(onMark)` 只绑定一次，最早的一次生效。
- `mark()` 只做一次实际通知，重复调用幂等。
- 指标记录器在持有 `turnTiming` 的 attempt 里通过 `bind` 绑定，因此只有真正承载输出的 attempt 会触发 `pi_turn_first_visible_text_ms`。

配套的 `turnPrepareStages(timing, marks)` 按接受→running→首次请求的时间线切分出 `accepted`、`assembling`、`preparing`、`persisting`、`dispatching` 五个准备阶段时长，其中 `dispatching` 会在自动压缩早于首次请求时主动丢弃。

#### 会话身份注入（withSessionIdentity）

会话身份通过 `withTurnRequestPhase` 的 `turnPhaseHeader` 机制以及请求 headers 传递：宿主通过 `LLMModelConfig.headers` 或 per-call 覆盖传入业务身份，同时 `withHeaders(wrapper, callerHeaders)` 位于 `composeStreamFn` 外层链路中，保证每笔物理请求都带上归属头。请求级 headers 优先级高于模型配置的 `headers`，从而确保重放尝试也携带相位头。

**本节来源**
- [turn-timing.ts:1-189](file://packages/agent-core/src/pi-turn-runner/turn-timing.ts#L1-L189)
- [llm.ts:1-200](file://packages/agent-core/src/pi-turn-runner/llm.ts#L1-L200)
- [pi-turn-runner.ts:140-200](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L140-L200)

### LLM 相关行为

#### 超时与守卫

| 常量/环境变量 | 值 | 作用域 |
| --- | --- | --- |
| `LLM_REQUEST_TIMEOUT_MS` | `20 * 60 * 1000` | 每次 provider 流式调用（`wrapStreamFnWithTimeout`）的 HTTP 超时 |
| `LLM_FIRST_EVENT_TIMEOUT_MS` | `300 * 1000` | 首事件等待，对应环境 `MCODE_LLM_FIRST_EVENT_TIMEOUT_MS` |
| `LLM_STREAM_IDLE_TIMEOUT_MS` | `60 * 60 * 1000` | 首个事件之后的最大间隔 |

`composeStreamFn(resolved, resume)` 的链式顺序非常重要（越靠外层越先被执行）：

1. `withContentReviewErrorShield` —— 网关 content_error 屏蔽层
2. `withHostMaxOutputTokens` —— 宿主输出预算裁剪
3. `withCacheRetention(cacheRetention)` —— 缓存保留策略
4. `withMaxTokens(maxTokens)` —— 模型 maxTokens 上限
5. `withHeaders(callerHeaders)` —— 业务请求头
6. `withFetch(fetch)` —— 自定义 fetch
7. `wrapStreamFnWithTimeout(fetchWrapped, LLM_REQUEST_TIMEOUT_MS)` —— HTTP 超时
8. `withLLMStreamTimeouts(requestBounded, resolveLLMStreamTimeouts({ firstEventTimeoutMs, streamIdleTimeoutMs }), resume)` —— 首事件与空闲守卫，且放在最外层保证每个物理重试都拿到自己的 watchdog。

per-attempt 的第一事件等待可被 `LLMModelConfig.firstEventTimeoutMs` 覆盖；空闲间隔可被 `LLMModelConfig.streamIdleTimeoutMs` 覆盖；二者设为 `0` 均禁用该上界。

#### 重试（llm-retry）

`retryStream(scope)` 生成的函数依次包装：

1. `deps.metrics.wrapStreamFn(composedStreamFn, { recordTerminalFailure: false })`
2. `withLLMRetry(metricsStreamFn, { policy, lifecycle, sessionId, turnId, scope, observer, onCallSettled })`
   - `observer` 转发 `observeRetry` 与宿主 `observer`。
   - `onCallSettled` 依次调用 `observeLLMCall`、`llmCapture.observeCallSettled` 与宿主 `onCallSettled`。
3. `deps.llmCapture.wrapLogicalStreamFn(retryingStreamFn, { scope })`
4. `deps.metrics.wrapLogicalStreamFn(capturedStreamFn, { recordTerminalFailure: scope === 'agent' })`

主请求由 `retryStream('agent')` 构建，辅助请求（自动压缩）由 `retryStream('compaction')` 通过 `withTurnRequestPhase` 打 `compaction` 相位。两者共用一份 `logicalCalls` 计数器，但辅助请求不参与主请求的 terminal 失败归因。

重试外的关键包装还有：

- `withRejectedMediaRetry(mainStreamFn, { beforeResend: forgetLLMFailureObservation })` —— 识别被拒绝的图片并发起不带媒体块的重发；在被拒绝的 attempt 被成功重发后清除其 failure 观测，使得成功的重发留在前面时不留失败痕迹。
- `withLLMCallPreemption(mediaCheckedStreamFn, preemption, nowMs, wakeReasons)` —— 在重试之外，避免被抢占的请求再次重试；抢占导致的 abort 会透传并通过检查，不代表媒体已被接受。

`llm-retry` 还定义了 `LLM_RESUME_STALL_MS`，用于网络恢复场景下的重连 stall。当宿主未启用 `llmRetry` 但提供了 `resolved.callLifecycle` 时，强制以 `policy.maxRetries: 0` 传入，保证 `callLifecycle` 在「不开重试」的情况下仍会执行。

#### 预抢占（llm-preemption）

`llmPreemption` 是宿主 opt-in 能力。`runTurn` 通过 `input.llmPreemption?.bind({ preempt: () => turn.preemption.active?.preempt() ? 'preempted' : 'not-streaming' })` 把抢占动作挂接到 steering poll。

`withLLMCallPreemption` 把 preemption 状态注入流包装：检测到抢占时把 `preemption.resendPhase` 置为上一相位（使重发保持 initial/iteration 语义），并返回一个 `abort` 事件。随后 `mediaCheckedStreamFn` 和 `preemptibleStreamFn` 的组合保证抢占后的请求不会进入重试分支。

#### 流失败诊断（llm-stream-failure）

`readLLMStreamFailureKind(streamFailure)` 在 metrics 记录失败时被调用，用于把流中断原因归一成低基数标签。`events.ts` 中 `applyAfterLlmControl` 与 `recoverTurnFailure` 配合：

- 若 message 不是 assistant 且没有 afterLLM/turnFailure hook，直接 `emit`。
- 对非 error 回复把 `turn.recovery.used = false`。
- `recoverTurnFailure(message, failure, termination, errorMessage)` 在 `MAX_TURN_FAILURE_RECOVERIES = 4` 上限内询问 `turn.hooks.turnFailure`：
  - `restore` —— 还原被替换的失败；若原 message 带 `stopReason: 'error'`，回填 `errorMessage`。
  - `regenerate` —— 清理 message 中的 toolCall 块，登记 `turn.recovery.pending`，保存 `replacedFailure`。
  - 其它情况直接继续。
- 恢复成功后，`applyAfterLlmControl` 会把本次响应丢弃，令循环回到 runner 并重复请求。

#### 拒绝冷却（refusalCooldownMs）

被拒绝的回复会被记录进 `turn.recovery.turnFailureRecoveries` 计数，并与 `MAX_TURN_FAILURE_RECOVERIES` 比较。此外，`events.ts` 中有一个 `MAX_TURN_FAILURE_RECOVERIES = 4` 常量专门约束不断要求恢复的 turn-failure hook，防止无限循环。

#### 预抢占（llm-preemption）与 overranSystemSleep

抢占由 `llm-preemption.ts` 管理，`wakeReasons` 来自 `LLMModelConfig`；超时与空闲检测在 `llm-stream-timeout.ts` 中基于 `LLM_STREAM_TIMEOUT_ENV`（即 `LLM_REQUEST_TIMEOUT_MS`）及两档每 attempt 超时（`LLM_FIRST_EVENT_TIMEOUT_MS`、`LLM_STREAM_IDLE_TIMEOUT_MS`）综合判定。当上层系统睡眠导致长时间无流事件时，空闲守卫会把长期无有效模型事件的流视为挂起并中断。

#### 图片数量限制（request-image-limit）

默认图片上限 `DEFAULT_MAX_IMAGES_PER_REQUEST = 20`，低于实践中遇到的最小通用限制（#425 中网关拒绝 `Too many images in request: 31 > 30`），同时远高于 Mistral Vision API 的 8。宿主可通过 `ModelRequestImageLimit.maxImagesPerRequest` 覆盖；`knownMaxImagesPerRequestForBaseUrl` 对已知主机名匹配更严的配额。

核心函数 `limitRequestImages(messages, maxImages)` 对整条请求（user message 与 tool result 中的 image block）只保留最新的 `maxImages` 张，并用 `[Earlier image omitted: this request keeps only the N most recent images.]` 形式的占位文本替换被截除的图片。它操作临时请求副本而非 canonical history，因此提升配额或换到高配模型后图片会自动回归。`listRequestImages` 收集 `key`（`${messageIndex}:${blockIndex}`）、base64 长度、mime 与来源 path；`replaceRequestImages` 以 Map 按 key 做精确替换，未变更的消息保持引用不变。

**本节来源**
- [llm.ts:1-200](file://packages/agent-core/src/pi-turn-runner/llm.ts#L1-L200)
- [turn.ts:201-531](file://packages/agent-core/src/pi-turn-runner/turn.ts#L201-L531)
- [request-image-limit.ts:1-200](file://packages/agent-core/src/pi-turn-runner/request-image-limit.ts#L1-L200)
- [events.ts:1-200](file://packages/agent-core/src/pi-turn-runner/events.ts#L1-L200)

### 内容审核（content-review）

网关在 SSE 中发 `event: error`（`code: 50201`），也可能在上游返回前打回（HTTP 200 但首帧即为 error）。本模块的职责是：

- 从 provider 失败里解析 `content_error`（普通 Error/SSE data、SDK `APIError.error.body`、`400 {json}`、assistant 的 `errorMessage`）。
- 在最内层把带引导词的文本换成网关给的中性文案，结构化信息登记到 WeakMap。
- 暴露 `decideContentReview` 与重发改写接口。

`decideContentReview(error, { regenerations, maxRegenerations, aborted })` 的决策规则：

| `error.action` | 决策 |
| --- | --- |
| `ACTION_REGENERATE`（4） | 未中止且 `regenerations < maxRegenerations` → `regenerate`，否则 `exhausted` |
| `ACTION_REPLACE`（3） | `replace` |
| 其它 | `recall`（整轮撤回） |

`ContentReviewKind` 为 `regenerate | recall | replace | exhausted`；`ContentReviewOutcome` 排除 `regenerate`，`RunTurnResult.contentReview` 只包含最终落地的结果。`ContentReviewTurnOptions.maxRegenerations` 缺省 3，必须是非负整数，0 表示不重发；`defaultGuidePrompt` 必填且非空，校验失败会立即抛出，不做兜底。

### 时序与指标（PI_TURIN_TIMING 与 metrics）

`turnTiming` 描述本轮第一次模型请求前的运行时节拍：`acceptedAtMs`、`hostStartedAtMs`、`assembledAtMs`、`preparedAtMs`。runner 补充 `persisting`（running status 写出）与 `dispatching`（首次请求），形成 `pi_turn_prepare_ms{stage=...}`。

`metrics.ts` 中的 `TurnMetricsRecorder` 承担 turn 级别计量：

- `beginTurn(caller, model, { sessionId, turnId, logger, estimator? }, { route, timing, agentKind, wake, conversation, visibleText, isYielded })` 开启 span。
- `markRunning()` 标记 persisting 阶段起点。
- `observeAgent(agent, tools)` 采集工具调用、工具参数/结果尺寸（`measureToolArguments`/`measureToolContext`/`measureToolResult`）、工具调用计数。
- `wrapStreamFn` / `wrapLogicalStreamFn` 在每个物理请求上采样首事件时间、空闲时间、缓存命中（`cacheOutcome`）、Server-Timing（`parseGatewayServerTiming`）与传输耗时（`managedTransportMs`）。
- `observeRetry` / `observeLLMCall` 汇总重试次数、失败来源。
- `forgetLLMFailureObservation()` 在媒体拒绝重发前清除观测，避免失败归属污染。
- `settle()` 等待异步计量完成，`finish(termination, abortReason, thrown)` 写出 turn 总耗时、busy time、首次输出时间与失败分类。

`LLMFailureObservation` 统一 `normalized`、`metricKind` 与 `failureKind`（`metricKind` 或耗尽的本地资源）。`normalizeAbortSource` 把未知来源归一为 `unknown`；`isRunYieldAbort` 用 `instanceof Error && name === 'TurnYieldStop'` 判定 yield 型中止。

**本节来源**
- [turn-timing.ts:1-189](file://packages/agent-core/src/pi-turn-runner/turn-timing.ts#L1-L189)
- [metrics.ts:1-200](file://packages/agent-core/src/pi-turn-runner/metrics.ts#L1-L200)
- [types.ts:201-467](file://packages/agent-core/src/pi-turn-runner/types.ts#L201-L467)

### 错误分类

错误分为两大类：

- **LLM 上下文溢出**：由 `shared/llm-error-classifier.ts` 的 `toLLMErrorsClassified` 映射，典型表现为上游 `maximum context length` / `too many tokens` 类错误。它在 metrics 端表现为 `LLMMetricErrorKind`，最终可能落入 `isLLMContextOverflowMessage` 判断。
- **媒体数量超限**：由 `request-image-limit.ts` 的 `limitRequestImages` 触发；当请求中图片数超过 `resolveMaxImagesPerRequest(model)` 时，超出的图片被文字占位替代而非请求失败——这是一种“静默降级”，避免长会话持续失败无法恢复（#425 所述问题）。

此外，`TurnErrorSource` 的取值覆盖了 `llm`、`before_llm_hook`、`tool`、`history`、`event_bridge`、`message_identity`、`event_writer`、`turn_end_hook`、`runner`、`unknown`；非 LLM 端的 `TurnErrorKind` 包括 `hook_error`、`persistence`、`revision_conflict`、`duplicate_append`、`late_write`、`translation`、`identity`、`delivery`、`runtime_error`、`unknown`。

**本节来源**
- [metrics.ts:1-200](file://packages/agent-core/src/pi-turn-runner/metrics.ts#L1-L200)
- [request-image-limit.ts:1-200](file://packages/agent-core/src/pi-turn-runner/request-image-limit.ts#L1-L200)

## 依赖分析

`PiTurnRunner` 直接依赖的文件关系如下：

```mermaid
graph LR
    PT["pi-turn-runner.ts"] --> DEFS["defaults.ts"]
    PT --> EVENTS["events.ts"]
    PT --> AGENT["agent.ts"]
    PT --> TURNS["turn.ts"]
    PT --> TOOLS["tools.ts"]
    PT --> PTCEXEC["ptc-tool-executor.ts"]
    PT --> HIST["history.ts"]
    PT --> METR["metrics.ts"]
    PT --> TERM["terminal.ts"]
    PT --> CONV["turn-conversation.ts"]

    TURN["turn.ts"] --> LLM["llm.ts"]
    TURN --> RETRY["llm-retry.ts"]
    TURN --> PRE["llm-preemption.ts"]
    TURN --> REJ["rejected-media-retry.ts"]
    TURN --> TIMING["turn-timing.ts"]
    TURN --> CTREV["content-review.ts"]
    TURN --> TLIMIT["request-image-limit.ts"]

    LL["llm.ts"] --> TIMEOUT["llm-stream-timeout.ts"]
    LL --> CTRV["content-review.ts"]
```

**图表来源**
- [pi-turn-runner.ts:1-60](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L1-L60)
- [turn.ts:1-40](file://packages/agent-core/src/pi-turn-runner/turn.ts#L1-L40)
- [llm.ts:1-30](file://packages/agent-core/src/pi-turn-runner/llm.ts#L1-L30)

### 耦合与内聚

- **高内聚**：`turn.ts` 把所有 per-turn 的流包装组合在一起，形成自洽的 `streamFn` 管线；外部只能通过 `newTurn` 注入 `allocator/nowMs/logger/metrics` 四个横切点。
- **松耦合**：`llm.ts` 只声明 `LLMModelConfig` 接口，不感知 `pi-ai` 具体实现；`metrics.ts` 通过 `MetricsClient` 抽象上报，未注入时为 no-op，不影响执行语义。
- **潜在循环风险**：`turn.ts` 导入 `turn-timing`、`llm-retry`、`llm-preemption` 等纯函数式模块，均为无状态副作用模块，不构成运行时循环。`events.ts` 与 `terminal.ts` 相互解耦（仅通过 `TurnTerminationReason` 与 `failureReason` 函数通信）。
- **外部依赖**：`@earendil-works/pi-agent-core`（Agent/AgentEvent）、`@earendil-works/pi-ai`（streamSimple、AssistantMessage）、`@mavis/shared/*`（metrics-proxy、llm-error-classifier、local-resource-errors）。

### 事件通道与消费者

`events.ts` 导出 `eventSub` 接口，提供 `unsubscribe()`、`drain()`、`dispatch(event)`、`convergeAtIdle()`、`forcedTermination()`。`subscribeEvents` 通过 `let queue: Promise<void> = Promise.resolve()` 串行累积所有事件分发，从而保证顺序确定性；`drain()` 返回 `queue` 上的最后一个 promise，供 `runTurn` 在 stop 分支提前 await。

**本节来源**
- [events.ts:1-200](file://packages/agent-core/src/pi-turn-runner/events.ts#L1-L200)

## 性能注意事项

### 指标计时与 busy time

- `recorder.beginTurn(...)` 在整个 `runTurn` 顶部开始，`finish` 在 `finally` 内执行，确保任何退出路径都有匹配的结束点。
- `markRunning()` 紧随 `emitRunning`，把 persisting 阶段起点交给指标记录器。
- `isYielded` 由 `input.isYieldStopped?.() || isRunYieldAbort(signal.reason)` 计算，yield 型中止的 turn 不写入终帧，由后续 resumed run 接管终帧，避免竞态。

### 工具上下文大小估算

`toolContextSizeEstimator` 仅在非空时传入 `beginTurn`；`createToolContextHistogramBucketsByName` 根据工具名动态创建直方桶，`LARGE_TOOL_IO_TOKEN_THRESHOLD = 8_000` 用于区分大 IO 工具。直方桶最大值 `MAX_TOOL_OPERATION_VALUES = 128`、字符串最大长度 `MAX_TOOL_OPERATION_VALUE_LENGTH = 64`，超出部分被归一为 `unknown`，以防基维爆炸。

### 流式开销控制

- `wrapStreamFnWithTimeout(LLM_REQUEST_TIMEOUT_MS)` 默认 20 分钟，足够长以容忍深度思考回合，同时避免挂死的 provider 拖累 agent 循环。
- `LLM_FIRST_EVENT_TIMEOUT_MS = 300s` 与 undici 默认的 300s 响应头超时对齐，保证既有请求的行为不被破坏。
- `LLM_STREAM_IDLE_TIMEOUT_MS = 60min` 高于大型输出预算模型的常见产出时长；默认连接体超时（自上次字节 300s）仍可切断完全静默连接，这个上界主要用于捕获那些保持连接但无模型事件的自定义 fetch 场景。

### 图片上限与内存占用

`limitRequestImages` 只拷贝受影响的图片块位置，未变更的消息保留原引用；`replaceRequestImages` 使用 `Map` 按 key 定位替换项，避免对每个消息都做全量遍历。

**本节来源**
- [pi-turn-runner.ts:140-200](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L140-L200)
- [metrics.ts:1-200](file://packages/agent-core/src/pi-turn-runner/metrics.ts#L1-L200)
- [defaults.ts:1-66](file://packages/agent-core/src/pi-turn-runner/defaults.ts#L1-L66)
- [request-image-limit.ts:1-200](file://packages/agent-core/src/pi-turn-runner/request-image-limit.ts#L1-L200)

## 故障排查指南

### 常见问题定位

| 症状 | 可能原因 | 排查要点 |
| --- | --- | --- |
| 终端帧未出现 | `runTurn` 在写入终帧前抛错 | 检查 `thrown` 是否非空；终帧由 `throw` 分支阻止 |
| 总是 `aborted` | `signal.aborted` 为真，或 `isYieldStopped()` 为真 | 确认宿主是否过早中止，或是否为 yield 后再 resume |
| 首事件迟迟不来 | `firstEventTimeoutMs` / `LLM_FIRST_EVENT_TIMEOUT_MS` 触发 | 核对 env `MCODE_LLM_FIRST_EVENT_TIMEOUT_MS` |
| 长时间无数据 | `streamIdleTimeoutMs` / `LLM_STREAM_IDLE_TIMEOUT_MS` 触发 | 核对 `MCODE_LLM_STREAM_IDLE_TIMEOUT_MS` |
| 请求一直被图片打回 | 图片数量超过 `max_images_per_request` | 查看 `resolveMaxImagesPerRequest` 与 `knownMaxImagesPerRequestForBaseUrl` |
| 内容审核反复触发 | `maxRegenerations` 过大或 `defaultGuidePrompt` 无效 | 校验 `newContentReviewTurnState` 抛出的错误信息 |
| hook 抛错影响调用 | `onLlmCallPrepared` 的 catch 只记日志 | 确认 hook 中不会 throw 出外层 try |

### 事件写入失败

`emitRunning` 与 `emitTerminal` 在 writer 抛错时会调用 `turn.metrics.tryRecordTerminalFailure({ errorSource: 'event_writer', errorKind: 'delivery' })` 并写入 error log；`emitTerminal` 还会额外设置 `secondaryErrorSource: 'event_writer'` 以便区分是 `event_bridge` 翻译失败还是 `event_writer` 投递失败。

### turn-failure 恢复保护

`recoverTurnFailure` 中 `recoverable()` 的条件是 `!history.deliveryFailed() && turn.recovery.turnFailureRecoveries < MAX_TURN_FAILURE_RECOVERIES`。一旦历史投递失败或达到 4 次恢复上限，就不再尝试 recover，直接返回 false 让原有失败沿原路上报。若 `decision.type === 'restore'`，则会把 `replacedFailure` 回填到 `restoredFailure`。

**本节来源**
- [events.ts:1-200](file://packages/agent-core/src/pi-turn-runner/events.ts#L1-L200)
- [content-review.ts:1-200](file://packages/agent-core/src/pi-turn-runner/content-review.ts#L1-L200)

## 结论

`PiTurnRunner` 的核心价值在于把「进程级配置」与「每轮可变状态」严格分离：

- 进程级默认值（`messageIdAllocator`、`nowMs`、`logger`、`metricsClient`、`toolContextSizeEstimator`、`onLLMRequestFailure`、`observeLLMRequest`、`registryMetrics`、`llmCaptureFactory`）在构造时固化；
- 每次 `runTurn` 通过 `newTurn` 重建 tool 列表、`streamFn` 包装管线、EventBridge、事件 id/seq 计数器、重试与抢占状态；
- 执行顺序 `emitRunning` → `newAgent` → `subscribeEvents` → LLM call loop → terminal frame 被硬编码为唯一约定，任何新增入口都必须遵循；
- `TurnRequestPhase`、`TurnVisibleTextMark`、`withSessionIdentity` 与 `composeStreamFn` 共同构成了请求级的身份、相位与可见性管道；
- 超时、重试、预抢占、流失败诊断、图片数量限制与内容审核各自占据独立的 `*-wrapper` 层次，互不干扰，便于单独调参与观测。

理解上述分层与顺序，即可在不触碰 runner 主体逻辑的前提下，安全地扩展新的钩子、新的指标标签、新的请求包装器，以及新的故障恢复策略。