# WebSocket/SSE 事件与运行时代契约

<cite>
**本文引用的文件**
- [packages/protocol/src/runtime.ts](file://packages/protocol/src/runtime.ts)
- [packages/protocol/src/index.ts](file://packages/protocol/src/index.ts)
- [packages/protocol/src/local.ts](file://packages/protocol/src/local.ts)
- [packages/agent-core/src/event-bridge/converters.ts](file://packages/agent-core/src/event-bridge/converters.ts)
- [packages/agent-core/src/event-bridge/types.ts](file://packages/agent-core/src/event-bridge/types.ts)
- [packages/tui/src/runtime/stream-events.ts](file://packages/tui/src/runtime/stream-events.ts)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts)
- [packages/local-runtime-v2/src/service/session-system/stream/session-frame.ts](file://packages/local-runtime-v2/src/service/session-system/stream/session-frame.ts)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

本文件系统说明 MiniMax Code 代码代理运行时中的 **WebSocket/SSE 流式输出协议** 与 **运行时代事件契约**。文档聚焦 `packages/protocol/src/runtime.ts`、`packages/protocol/src/local.ts` 以及本地运行时代到上层 TUI、CLI、Event Bridge、工具层之间的实际数据流转。目标读者包括：

- 接入 CLI/TUI 的客户端工程师；
- 需要订阅会话流的 Host、插件和外部系统集成者；
- 希望正确实现断线重试、游标续传、心跳与事件解耦的消费者；
- 需要区分调试事件并避免敏感信息外泄的运维和开发者。

协议的核心设计原则是：**流帧作为不可变时序，由游标排序；控制事件（状态、终止、错误）与业务响应通过统一 JSON 事件形状分发；消费者不应阻塞事件循环**。

## 项目结构

本次契约涉及四个层次的组件：

| 层次 | 职责 | 关键实现 |
|---|---|---|
| 协议层 | 定义运行时代枚举、事件结构、会话流视图、错误体 | `packages/protocol/src/runtime.ts`、`packages/protocol/src/local.ts`、`packages/protocol/src/index.ts` |
| Event Bridge | 将内部 Agent 事件转换为运行时事件框架 | `packages/agent-core/src/event-bridge/converters.ts`、`packages/agent-core/src/event-bridge/types.ts` |
| 本地流服务 | 管理帧环形缓存、游标、订阅、回放与恢复 | `packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts`、`packages/local-runtime-v2/src/service/session-system/stream/session-frame.ts` |
| 显示映射层 | 把底层流帧转为 TUI 可消费的事件，并处理心跳与 `session_status` | `packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts`、`packages/tui/src/runtime/stream-events.ts` |

```mermaid
graph TB
    protocol["协议类型<br/>packages/protocol/src"]
    bridge["事件桥转换器<br/>agent-core/event-bridge"]
    stream["会话流服务<br/>local-runtime-v2/session-system/stream"]
    delivery["SSE 流投影<br/>local-runtime-v2/conversation"]
    tui["TUI 事件投影<br/>tui/runtime"]

    protocol --> bridge
    protocol --> stream
    bridge --> stream
    stream --> delivery
    delivery --> tui
```

**图表来源**
- [packages/protocol/src/runtime.ts:1-417](file://packages/protocol/src/runtime.ts#L1-L417)
- [packages/protocol/src/local.ts:1-520](file://packages/protocol/src/local.ts#L1-L520)
- [packages/agent-core/src/event-bridge/converters.ts:60-90](file://packages/agent-core/src/event-bridge/converters.ts#L60-L90)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:90-130](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L90-L130)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:15-55](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L15-L55)
- [packages/tui/src/runtime/stream-events.ts:160-220](file://packages/tui/src/runtime/stream-events.ts#L160-L220)

**本节来源**
- [packages/protocol/src/runtime.ts:1-417](file://packages/protocol/src/runtime.ts#L1-L417)
- [packages/protocol/src/local.ts:435-450](file://packages/protocol/src/local.ts#L435-L450)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:1-90](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L1-L90)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-55](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L55)
- [packages/tui/src/runtime/stream-events.ts:120-180](file://packages/tui/src/runtime/stream-events.ts#L120-L180)

## 核心组件

### SessionStreamFrameView：WebSocket/SSE 帧的最小可见形态

`SessionStreamFrameView` 是外部客户端收到的最小流帧结构。它并不包含完整的原始对象，而是提供字段选择结果与可选游标。字段语义如下：

| 字段 | 是否必填 | 语义 |
|---|---:|---|
| `cursor` | 否 | 服务端为该帧维护的稳定标识。若后续重连时保留该值，可用于请求已丢失段落的回放或续传。 |
| `eventJson` | 否 | 历史兼容字段，用于携带完整序列化事件。新实现应优先使用 `dataJson`。 |
| `dataJson` | 否 | 当前推荐的事件正文 JSON 字符串。它可以是 `runtime-event`、`session_status`、心跳或其他由服务端序列化的对象。 |
| `messageActionDeltas` | 否 | 消息级动作增量。当回滚、分支等动作作用于某条已展示消息时，服务端会在此数组中声明哪些 `messageId` 需要前端更新。 |

SSE 层通常对 `dataJson` 直接进行 JSON 序列化，因此下游需要先解析 `dataJson` 再根据事件的 `type` 字段做分支处理。流结束时可能出现 `[DONE]`，它不是普通 JSON 对象，而是一个标记符。

**本节来源**
- [packages/protocol/src/local.ts:435-450](file://packages/protocol/src/local.ts#L435-L450)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:240-290](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L240-L290)
- [packages/tui/src/runtime/stream-events.ts:170-220](file://packages/tui/src/runtime/stream-events.ts#L170-L220)

### SessionStreamErrorBody：错误分发契约

`SessionStreamErrorBody` 面向 SSE/HTTP 层的错误响应，而不是单条业务事件的错误字段。它把网络层、协议层和业务层的错误信息组合成客户端可分类处理的统一结构：

| 字段 | 语义 |
|---|---|
| `sseErrorCode` | SSE 或 HTTP 传输层错误码。适合判断是否需要网络级重试。 |
| `code` | 稳定业务错误码，应与 `ProtocolErrorCode` 保持一致或映射关系明确。 |
| `key` | 错误键名，便于日志索引与策略路由。 |
| `message` | 人类可读的错误摘要。 |
| `detail` | 扩展详情，可能包含上游 LLM 或平台返回细节。 |

与 `IRuntimeEvent.payload.error` 相比，该错误体用于“连接或查询级别”的失败，而 `IRuntimeEvent.payload.error` 属于会话内某个具体运行的错误。

**本节来源**
- [packages/protocol/src/local.ts:442-450](file://packages/protocol/src/local.ts#L442-L450)
- [packages/protocol/src/runtime.ts:40-65](file://packages/protocol/src/runtime.ts#L40-L65)
- [packages/protocol/src/runtime.ts:385-417](file://packages/protocol/src/runtime.ts#L385-L417)

### session_status 订阅模式与控制帧

运行时对会话生命周期采用 “初始状态 + 中间事件 + 最终状态” 的顺序模型。正常调用顺序为：

1. 首次出现 `RUNNING` 或等效启动帧；
2. 流式文本、思考过程、工具调用 delta；
3. 最终 `COMPLETED`、`ABORTED`、`FAILED` 之一；
4. 必要时先出现 `WAITING_ACTION` 等中间状态。

`tui` 的投影函数会把旧格式 `session_status.type` 与新格式 `RuntimeEventStatus` 数字状态一起规范化为 UI 层统一的状态值：

- `1、2` → `started`；
- `3` → `idle`；
- `4` → `error`；
- `5` → `aborted`；
- `6` → `finished`。

这意味客户端应同时兼容字符串历史状态和数值运行时状态。

**本节来源**
- [packages/tui/src/runtime/stream-events.ts:290-360](file://packages/tui/src/runtime/stream-events.ts#L290-L360)
- [packages/agent-core/src/event-bridge/converters.ts:660-720](file://packages/agent-core/src/event-bridge/converters.ts#L660-L720)

### 客户端游标续传、断线重试与心跳处理

#### 游标续传

流式服务在写入每帧时计算环缓冲区光标。回放路径支持两种输入：

| 输入条件 | 行为 |
|---|---|
| 仅 `sessionId` | 直接观察实时流；无历史片段时不会强求持久锚点。 |
| `afterCursor` | 从最近一次已知游标开始回放环缓冲，并在没有足够上下文时发出 `resync-required`。 |
| `afterMsgId` | 按消息级持久锚点回放；找不到锚点时同样进入恢复路径。 |

当游标失效、环形缓冲区被逐出，或缺少消息锚点时，后端生成 `kind: 'resync-required'` 帧。该帧经 `mapStandardV2Frame` 映射为 `{ type: 'resume_overflow' }`，提示客户端放弃增量续传并改为重新获取完整上下文。

```mermaid
flowchart TD
    start["客户端发起会话流"] --> hasCursor{"是否带 afterCursor？"}
    hasCursor -->|否| directLive["直接订阅实时流"]
    hasCursor -->|是| ringReplay["尝试环形缓冲区回放"]
    ringReplay --> replayOk{"回放状态有效？"}
    replayOk -->|否| resync["发送 resume_overflow"]
    replayOk -->|是| durableCheck{"是否存在消息持久锚点？"}
    durableCheck -->|是| stitchReplay["拼接历史消息与追赶帧"]
    durableCheck -->|否| missingAnchor["报告 missing-message-anchor"]
    stitchReplay --> liveMerge["过滤已播放游标后合并实时帧"]
    resync --> end(["等待客户端重新建立"])
    missingAnchor --> end
    liveMerge --> end
    directLive --> end
```

**图表来源**
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:130-230](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L130-L230)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:355-390](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L355-L390)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:20-90](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L20-L90)

#### 断线重试建议

客户端应遵循以下策略：

- 收到 `resume_overflow`、`invalid-cursor`、`evicted` 或 `missing-message-anchor` 时，不应继续提交旧游标。
- 重新建立连接时使用服务端提供的最新 `cursor`，或改用 `afterMsgId` 重拉持久消息。
- 对 HTTP/5xx 类 `sseErrorCode` 实施有限次、退避重试；对认证、配额或权限失败立即停止重试。
- 每次重连都保持幂等逻辑：避免重复渲染同一 `msg_id` 或重复提交已完成 turn。
- 长轮询或分页场景也要复用相同游标策略，但不得把分页游标与流式游标混用。

#### 心跳

TUI 端同时识别 `heartbeat` 与 `RESPONSE_HEARTBEAT` 类型事件，并把它投影为内部 `heartbeat` 事件。心跳主要用于：

- 证明远端仍然可达；
- 在长无内容流期间维持连接；
- 辅助客户端检测挂起会话；
- 作为用户界面保活信号，而非业务增量。

心跳不携带文本、工具调用或 token 用量；这些内容必须来自 `STREAM_RESP` 或 `SESSION_STATUS`。

**本节来源**
- [packages/tui/src/runtime/stream-events.ts:170-220](file://packages/tui/src/runtime/stream-events.ts#L170-L220)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:355-390](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L355-L390)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:200-235](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L200-L235)

## 架构总览

运行时代事件从执行阶段流向消费者，经历 “内部事件 → RuntimeEvent → 流帧 → SSE/JSON → 显示事件” 的转换链。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Cli as "CLI 或服务调用方"
    participant Runtime as "Agent 运行时代"
    participant Bridge as "Event Bridge"
    participant Tool as "工具"
    participant Stream as "SessionStreamService"
    participant Delivery as "SessionStreamDelivery"
    participant Client as "CLI/TUI 客户端"

    User->>Cli: "提交任务"
    Cli->>Runtime: "开启会话流"
    Runtime->>Bridge: "构建初始会话状态"
    Bridge-->>Stream: "pushRuntimeEvent"
    Stream->>Delivery: "发布帧"
    Delivery-->>Client: "dataJson、cursor"
    Runtime->>Tool: "执行工具"
    Tool-->>Bridge: "流式结果"
    Bridge-->>Stream: "STREAM_RESP 帧"
    Stream-->>Client: "delta、tool_call、finish"
    Runtime->>Bridge: "完成或失败"
    Bridge-->>Stream: "COMPLETED/FAILED 状态帧"
    Stream-->>Client: "终态 stop_reason 与 error"
```

**图表来源**
- [packages/agent-core/src/event-bridge/converters.ts:60-90](file://packages/agent-core/src/event-bridge/converters.ts#L60-L90)
- [packages/agent-core/src/event-bridge/converters.ts:640-720](file://packages/agent-core/src/event-bridge/converters.ts#L640-L720)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:85-115](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L85-L115)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:15-55](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L15-L55)

**本节来源**
- [packages/agent-core/src/event-bridge/converters.ts:1-90](file://packages/agent-core/src/event-bridge/converters.ts#L1-L90)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:1-130](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L1-L130)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-55](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L55)

## 详细组件分析

### 第一部分：WebSocket/SSE 流式输出协议

#### 流帧到 JSON 的映射规则

`mapStandardV2Frame` 承担会话帧到标准 SSE JSON 的映射：

| 内部帧 `kind` | 输出特征 |
|---|---|
| `resync-required` | `{ type: 'resume_overflow' }` |
| `message-committed`、`durable-message` | 输出 `type: 2` 的 agent message；消息内容在 `agent_message` 字段 |
| `session-status` | 输出 `session_status` 帧，状态由 `recordString(frame.data, "status") ?? "started"` 决定 |
| `turn-terminal` | 输出 `session_status` 终端帧，含 `stop_reason` 等业务信息 |
| `runtime-event`、`action-required` | 透传 `frame.data` |
| 其他 | 以 `{ type: kind, data: frame.data }` 透传 |

所有帧最终经过 `jsonFrame`，将非字符串数据序列化为 `dataJson`，并把可选的 `cursor` 附加到外层帧上。

**本节来源**
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:115-235](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L115-L235)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:235-290](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L235-L290)

#### 终端帧与消息动作增量

`mapV2Frame` 在遇到 `turn-terminal` 且存在 `messageActionDeltas` 时，把动作增量放在首个位置。这保证客户端先应用分叉或回滚动作，再渲染终端状态，避免界面与底层消息不一致。

`SessionMessageActionDelta` 的结构要求：

- `messageId`：受影响的已提交消息；
- `actions.fork`：是否允许对该消息分叉；
- `actions.rewind`：是否允许回滚到此消息。

**本节来源**
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:290-320](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L290-L320)
- [packages/local-runtime-v2/src/service/session-system/stream/session-frame.ts:15-25](file://packages/local-runtime-v2/src/service/session-system/stream/session-frame.ts#L15-L25)

#### 消费者最佳实践清单

| 需求 | 实现要点 |
|---|---|
| 解码 | 始终对 `dataJson` 做 JSON 解析并容错；遇到 `[DONE]` 或空字符串时立即结束当前 turn。 |
| 排序 | 以 `cursor` 或消息 `msg_id` 保证增量顺序，不要用到达时间排序。 |
| 去重 | 同一个 `msg_id` 只渲染一次；terminal 完成后不再追加 delta。 |
| 心跳 | 心跳只刷新保活计时器，不改变用户消息或 token 计数。 |
| 错误 | `resume_overflow` 应触发游标回退与重新拉取；`SessionStreamErrorBody.sseErrorCode >= 500` 才可重试。 |
| 资源释放 | 订阅关闭时必须关闭 `return` 路径，防止环缓冲占用无限增长。 |

**本节来源**
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:60-110](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L60-L110)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:105-125](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L105-L125)
- [packages/tui/src/runtime/stream-events.ts:170-220](file://packages/tui/src/runtime/stream-events.ts#L170-L220)

### 第二部分：运行时代事件契约

#### 事件类型枚举

| 枚举 | 值 | 语义 |
|---|---|---|
| `RuntimeEventType.STREAM_RESP` | 1 | 流式响应，承载 `stream_resp` JSON。文本 delta、工具调用、完成帧都属于此类。 |
| `RuntimeEventType.ACTION_REQUIRED` | 2 | 需要外部交互或人工介入。 |
| `RuntimeEventType.SESSION_STATUS` | 3 | 会话状态事件，承载 `status`、`stop_reason`、`usage`、`error` 等控制信息。 |
| `RuntimeEventType.TURN_TERMINAL` | 4 | turn 级别的终态通知，通常在状态之外补充 turn 边界信息。 |
| `RuntimeEventType.DEBUG_TRACE` | 5 | 调试跟踪事件，携带阶段、级别、持续时间和属性。 |
| `RuntimeEventType.MESSAGE_PERSISTED` | 6 | 消息已持久化通知，用于落库确认场景。 |

`RuntimeEvent` 还包含稳定的 schema、`event_id`、`session_id`、可选 `turn_id`、`runtime_seq` 和通用 `IRuntimeEventPayload`。下游消费者应优先使用 `event_id` 和 `runtime_seq` 做去重与排序校验。

#### 状态、停止原因与调试级别

`RuntimeEventStatus` 表示运行时段的状态机：

- `1 RUNNING`：turn 已开始；
- `2 WAITING_ACTION`：等待用户或外部动作；
- `3 IDLE`：空闲；
- `4 FAILED`：失败；
- `5 ABORTED`：中止；
- `6 COMPLETED`：成功完成。

`RuntimeStopReasonType` 用于描述终态原因：

- `1 END_TURN`：自然结束；
- `2 REQUIRES_ACTION`：需要行动；
- `3 ERROR`：运行时错误；
- `4 ABORT`：外部中止。

`RuntimeDebugTraceLevel` 分为：

- `1 DEBUG`；
- `2 INFO`；
- `3 WARN`；
- `4 ERROR`。

注意：调试事件使用的是整数编码，而 `buildDebugTraceEvent` 内部接受更宽松的 `'debug' | 'info' | 'warn' | 'error'` 字符串，并将非 `info/warn/error` 默认映射为 `DEBUG`。生产调用者应尽量显式传入期望级别。

**本节来源**
- [packages/protocol/src/runtime.ts:120-135](file://packages/protocol/src/runtime.ts#L120-L135)
- [packages/protocol/src/runtime.ts:100-119](file://packages/protocol/src/runtime.ts#L100-L119)
- [packages/protocol/src/runtime.ts:40-65](file://packages/protocol/src/runtime.ts#L40-L65)
- [packages/agent-core/src/event-bridge/converters.ts:730-780](file://packages/agent-core/src/event-bridge/converters.ts#L730-L780)

#### HookEvent 与 HookType

| 枚举 | 语义 |
|---|---|
| `HookEvent.SESSION_START` | 会话开始 |
| `HookEvent.SESSION_END` | 会话结束 |
| `HookEvent.USER_PROMPT_SUBMIT` | 用户提交 prompt |
| `HookEvent.PRE_TOOL_USE` | 工具调用前 |
| `HookEvent.POST_TOOL_USE` | 工具调用后 |
| `HookEvent.MESSAGE_COMPLETE` | 消息完成 |
| `HookEvent.STREAM_CHUNK` | 流分片 |
| `HookEvent.STREAM_CHUNK_THRESHOLD` | 达到阈值分片策略点 |

`HookType` 区分脚本型钩子与 prompt 型钩子。钩子配置支持名称、优先级、匹配器、超时、启用标志、主体脚本与可选 `hook_id`。

**本节来源**
- [packages/protocol/src/runtime.ts:66-99](file://packages/protocol/src/runtime.ts#L66-L99)
- [packages/protocol/src/runtime.ts:285-315](file://packages/protocol/src/runtime.ts#L285-L315)

#### MemoryScope

| 值 | 语义 |
|---|---|
| `USER` | 用户级别记忆 |
| `AGENT` | Agent 级别记忆 |
| `SESSION_LEGACY` | 与旧版会话记忆兼容的历史范围 |

`IMemoryPolicy` 还控制记忆开关、主题注入、总结、每日摘要、内容、主题文件与话题数量。

**本节来源**
- [packages/protocol/src/runtime.ts:78-88](file://packages/protocol/src/runtime.ts#L78-L88)
- [packages/protocol/src/runtime.ts:318-336](file://packages/protocol/src/runtime.ts#L318-L336)

#### HostToolCapability

`HostToolCapability` 表示宿主能力维度，如 shell、浏览器基础能力、文件、记忆、Web、连接器等。`IToolConfig` 则封装单个工具的启用标志、权限策略与 connector 工具表。

**本节来源**
- [packages/protocol/src/runtime.ts:90-99](file://packages/protocol/src/runtime.ts#L90-L99)
- [packages/protocol/src/runtime.ts:235-246](file://packages/protocol/src/runtime.ts#L235-L246)

#### AttachmentKind

附件种类：

- `0 FILE`
- `1 IMAGE`
- `2 VIDEO`
- `3 AUDIO`

**本节来源**
- [packages/protocol/src/runtime.ts:96-100](file://packages/protocol/src/runtime.ts#L96-L100)

#### IProtocolError

`IProtocolError` 由 `IRuntimeEventPayload.error` 承载，结构为：

| 字段 | 语义 |
|---|---|
| `code` | 对应 `ProtocolErrorCode` 的稳定错误码 |
| `message` | 人类可读消息 |
| `details` | 可选详情 |

常见码包括 `INVALID_REQUEST`、`PERMISSION_DENIED`、`TIMEOUT`、`USAGE_LIMIT_EXCEEDED`、`LLM_*` 系列以及安全相关错误。客户端应按码分类决策：重试、降级、询问用户或终止。

**本节来源**
- [packages/protocol/src/runtime.ts:40-65](file://packages/protocol/src/runtime.ts#L40-L65)
- [packages/protocol/src/runtime.ts:398-417](file://packages/protocol/src/runtime.ts#L398-L417)

#### IModelRef、ISkillRef、ISubagentTypeConfig

`IModelRef` 描述模型提供者、模型 ID、能力、上下文窗口、最大 token、API 地址、npm 工具、思维模式和预算。`ISkillRef` 描述技能名称、描述、归属、OSS key、可变性与全局范围。`ISubagentTypeConfig` 描述子代理类型、提示词、模型、可用工具和隐藏标志。

**本节来源**
- [packages/protocol/src/runtime.ts:213-232](file://packages/protocol/src/runtime.ts#L213-L232)
- [packages/protocol/src/runtime.ts:248-257](file://packages/protocol/src/runtime.ts#L248-L257)
- [packages/protocol/src/runtime.ts:344-354](file://packages/protocol/src/runtime.ts#L344-L354)

#### 异步实时语义与消费者不可阻塞原则

Event Bridge 把每个代理事件转换为 `RuntimeEvent[]` 后交给 Host 的 `EventSink` 推送。转换函数大多同步，但完成消息可能因 `respDataTransform` 而变为异步。这意味着：

- 消费者接收到的事件可能具有异步副作用；
- 事件处理器应避免长时间 CPU 阻塞、同步磁盘写入或跨进程 RPC；
- 日志、审计、指标采集应放入独立队列或 worker；
- 对 `stream.resp` 的重放逻辑必须在游标约束下有序执行；
- 终端失败消息通过 `debug.trace` 透出时，仍要保证不影响主事件流推进。

**本节来源**
- [packages/agent-core/src/event-bridge/types.ts:1-90](file://packages/agent-core/src/event-bridge/types.ts#L1-L90)
- [packages/agent-core/src/event-bridge/converters.ts:1-20](file://packages/agent-core/src/event-bridge/converters.ts#L1-L20)
- [packages/agent-core/src/event-bridge/converters.ts:700-790](file://packages/agent-core/src/event-bridge/converters.ts#L700-L790)

#### DEBUG_TRACE 与敏感信息脱敏

调试事件不是用户可读正文的载体。建议：

- 不要将完整 prompt、token、凭证、URL query、文件名或文件路径直接写入 `trace.message`；
- 将结构化元数据放进 `attrs_json`，并按字段白名单清理后再序列化为字符串；
- `WARN` 和 `ERROR` 仅记录必要摘要；`DEBUG` 更适合开发期诊断；
- 日志聚合端应根据 `level` 和 `phase` 过滤高噪音 trace；
- 对于敏感 phase，应在桥接侧统一脱敏，而不是依赖下游消费者自行清洗。

**本节来源**
- [packages/protocol/src/runtime.ts:370-392](file://packages/protocol/src/runtime.ts#L370-L392)
- [packages/agent-core/src/event-bridge/converters.ts:730-780](file://packages/agent-core/src/event-bridge/converters.ts#L730-L780)

### 第三部分：端到端事件流转示例

#### 常用链路

一个典型 turn 的流程如下：

1. CLI 或服务层打开本地会话流；
2. Event Bridge 构造 `SESSION_STATUS` 初始 `RUNNING`；
3. LLM 或工具产生流文本、思考内容和工具调用；
4. Bridge 把每一块增量包装为 `STREAM_RESP`；
5. 工具产出结果后被转换为 `tool_calls` 和完成帧；
6. Bridge 发出完成或失败状态的 `SESSION_STATUS`；
7. Optional：调试 trace 散布在各阶段。

```mermaid
flowchart LR
    cli["CLI 或服务"] --> runtime["本地运行时"]
    runtime --> bridge["Event Bridge"]
    bridge --> model["语言模型"]
    bridge --> tool["宿主工具"]
    tool --> bridge
    bridge --> stream["流服务与环缓冲"]
    stream --> sse["SSE/WebSocket"]
    sse --> client["TUI 或 CLI 消费者"]
```

[此图为概念性流程示意，不对应单一源文件，故不提供图表来源]

#### 事件落地示例

| 步骤 | 发送者 | 事件类型 | 关键字段 |
|---|---|---|---|
| Turn 开始 | Bridge | `SESSION_STATUS` | `status: RUNNING` |
| 文本增量 | Bridge | `STREAM_RESP` | `payload.stream_resp` 为 `AgentMessageChunk` |
| 思考增量 | Bridge | `STREAM_RESP` | 同上是 chunk，但携带 thinking |
| 工具开始 | Bridge | `STREAM_RESP` | `tool_call_status` 为起始态 |
| 工具结果 | Bridge | `STREAM_RESP` | `tool_call_result_data`、`tool_call_status` 完成态 |
| 完成 | Bridge | `SESSION_STATUS` | `COMPLETED`、`END_TURN`、`usage` |
| 失败 | Bridge | `SESSION_STATUS` | `FAILED`、`ERROR`、`IProtocolError` |
| 中断 | Bridge | `SESSION_STATUS` | `ABORTED`、`ABORT` |
| 诊断 | 任意阶段 | `DEBUG_TRACE` | `phase`、`level`、`duration_ms` |
| 消息落库 | 持久化模块 | `MESSAGE_PERSISTED` | 用于落库回调 |

**本节来源**
- [packages/agent-core/src/event-bridge/converters.ts:55-90](file://packages/agent-core/src/event-bridge/converters.ts#L55-L90)
- [packages/agent-core/src/event-bridge/converters.ts:530-580](file://packages/agent-core/src/event-bridge/converters.ts#L530-L580)
- [packages/agent-core/src/event-bridge/converters.ts:640-720](file://packages/agent-core/src/event-bridge/converters.ts#L640-L720)
- [packages/protocol/src/runtime.ts:120-145](file://packages/protocol/src/runtime.ts#L120-L145)

#### 调试命令与日志定位方式

实际定位问题时，可按以下路径检查：

| 问题 | 定位重点 |
|---|---|
| 流提前结束 | 检查 `dataJson` 是否为 `[DONE]`、`session_status` 是否为 `COMPLETED/FAILED/ABORTED`，以及 `stop_reason` 类型。 |
| 增量乱序 | 检查是否保存了最后一条帧的 `cursor`，并重试时提交给回放接口。 |
| 卡住无输出 | 检查 `session_status` 是否停留在 `WAITING_ACTION`；确认是否收到 `ACTION_REQUIRED` 或 `PERMISSION` 等控制事件。 |
| 心跳断开 | 确认心跳事件是否被消费；若连接存活但无业务事件，应先假设服务端未完成 turn。 |
| 回放失败 | 查看 `resume_overflow` 及 `resync-required.reason`，改用无游标全量重拉或 `afterMsgId`。 |
| 调试事件缺失 | 查看 `DEBUG_TRACE` 的 `phase`、`level`、`duration_ms`；检查 logger 是否把 debug 级别过滤掉。 |
| Token 统计异常 | 确认 `buildAssistantUsage` 未把 aborted 或 error 视为零 token，避免下游账单被误判。 |

**本节来源**
- [packages/tui/src/runtime/stream-events.ts:160-360](file://packages/tui/src/runtime/stream-events.ts#L160-L360)
- [packages/agent-core/src/event-bridge/converters.ts:420-530](file://packages/agent-core/src/event-bridge/converters.ts#L420-L530)
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:355-390](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L355-L390)

## 依赖分析

协议层是稳定边界。`packages/protocol/src/index.ts` 通过导出 `./runtime.js`，使其他包无需直接引用相对路径即可获得运行时事件类型。下游包的实际依赖方向如下：

- `packages/agent-core` 依赖协议枚举来构建 `RuntimeEvent`；
- `packages/local-runtime-v2` 消费 `SessionStreamFrameView` 和 `SessionStreamErrorBody`；
- `tui` 消费 `SessionStreamFrameView` 并完成 UI 层投影；
- `converters.ts` 负责把内部 Agent 事件转换为协议事件。

```mermaid
graph LR
    protocol["@mavis/protocol/runtime"]
    local_view["@mavis/protocol/local"]
    converter["agent-core/event-bridge/converters"]
    service["local-runtime-v2/session-stream-service"]
    delivery["local-runtime-v2/session-stream-delivery"]
    tui["tui/stream-events"]

    protocol --> converter
    protocol --> service
    local_view --> delivery
    local_view --> tui
    converter --> service
    service --> delivery
    delivery --> tui
```

**图表来源**
- [packages/protocol/src/index.ts:1](file://packages/protocol/src/index.ts#L1)
- [packages/agent-core/src/event-bridge/converters.ts:1-20](file://packages/agent-core/src/event-bridge/converters.ts#L1-L20)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-10](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L10)
- [packages/tui/src/runtime/stream-events.ts:1-5](file://packages/tui/src/runtime/stream-events.ts#L1-L5)

**本节来源**
- [packages/protocol/src/index.ts:1](file://packages/protocol/src/index.ts#L1)
- [packages/agent-core/src/event-bridge/converters.ts:1-30](file://packages/agent-core/src/event-bridge/converters.ts#L1-L30)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-20](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L20)
- [packages/tui/src/runtime/stream-events.ts:1-10](file://packages/tui/src/runtime/stream-events.ts#L1-L10)

## 性能考虑

- 流式消费者应使用异步迭代器，不要一次性收集整个会话结果。
- `dataJson` 应在最小消费单元内解析，避免重复深拷贝。
- 环缓冲有上限，但消费者未关闭订阅时会延长保留周期，因此必须释放连接。
- 大量 `debug.trace` 会增加序列化、日志和传输开销；生产环境应按级别过滤。
- 工具调用结果中的二进制内容需经显示层清洗；Bridge 已在显示路径剥离 base64 大块，但自定义钩子和外部消费者仍需遵守同样的限制。
- token 汇总应仅在 turn 结束时参与统计，不在每个 delta 上重复聚合。
- 游标回放不应阻塞实时订阅；已经回放的帧必须在后续实时帧中过滤。

[本节为通用性能建议，不直接分析具体源码行]

## 故障排查指南

| 现象 | 可能原因 | 排查步骤 |
|---|---|---|
| 客户端一直不退出 | 缺少 `[DONE]` 或 terminal status | 打印 `dataJson`；检查 `session_status` 的 `status` 与 `stop_reason`。 |
| 重连后丢内容 | 使用了过期 `afterCursor` | 检查 `resume_overflow`；改用最新 cursor 或完整重拉。 |
| 同一消息渲染两次 | 未基于 `msg_id` 去重 | 维护消息集合，terminal 之后禁止再写入。 |
| 心跳频繁断开 | 远端无业务事件且客户端没有保活 | 区分心跳与业务事件；心跳只刷新保活，不调用业务 state。 |
| 调试信息泄漏 | 把 prompt、token、URL 写入 message | 调整 `attrs_json`，增加敏感字段白名单和脱敏逻辑。 |
| 工具输出为空 | `tool_call_result_data` 被清洗 | 检查显示路径是否正确读取原结果，以及是否在 display-sanitize 中被裁剪。 |
| 失败无错误码 | 失败桥建图缺少 `RuntimeProtocolError` | 让 Bridge 把 LLM、权限、配额错误传入 `buildFailedTerminalStatusEvent`。 |

**本节来源**
- [packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts:355-390](file://packages/local-runtime-v2/src/service/session-system/stream/session-stream-service.ts#L355-L390)
- [packages/agent-core/src/event-bridge/converters.ts:700-760](file://packages/agent-core/src/event-bridge/converters.ts#L700-L760)
- [packages/agent-core/src/event-bridge/converters.ts:760-800](file://packages/agent-core/src/event-bridge/converters.ts#L760-L800)
- [packages/tui/src/runtime/stream-events.ts:160-220](file://packages/tui/src/runtime/stream-events.ts#L160-L220)

## 结论

运行时通道契约的关键在于三点：

1. **统一的 JSON 流视图**：`SessionStreamFrameView` 只提供 `cursor`、`eventJson`、`dataJson` 和 `messageActionDeltas`，对外屏蔽内部 `SessionFrame` 的复杂数据结构。
2. **清晰的异步语义**：`RuntimeEventType` 明确区分流响应、控制状态、调试和持久化事件；事件可以异步推进，但消费者绝不能阻塞事件循环。
3. **可靠的重放机制**：游标、`resume_overflow`、`resync-required` 和 `afterMsgId` 共同构成断线恢复路径，而 `SessionStreamErrorBody` 与 `IProtocolError` 分别覆盖连接级和会话级错误。

对外集成时应坚持：只消费必需字段、对未知字段做防御解析、以游标保证顺序、对调试事件严格脱敏，并以有限重试与幂等操作实现断线恢复。这样既能适配新旧版本差异，也能在高吞吐流式中保持低延迟和强一致性。