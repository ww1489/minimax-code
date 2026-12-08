# 事件桥接与 RuntimeEvent 模型

<cite>
**本文档引用的文件**
- [packages/agent-core/src/event-bridge/index.ts](file://packages/agent-core/src/event-bridge/index.ts)
- [packages/agent-core/src/event-bridge/bridge.ts](file://packages/agent-core/src/event-bridge/bridge.ts)
- [packages/agent-core/src/event-bridge/types.ts](file://packages/agent-core/src/event-bridge/types.ts)
- [packages/agent-core/src/event-bridge/converters.ts](file://packages/agent-core/src/event-bridge/converters.ts)
- [packages/agent-core/src/event-bridge/display-sanitize.ts](file://packages/agent-core/src/event-bridge/display-sanitize.ts)
- [packages/agent-core/src/event-bridge/tool-call-content.ts](file://packages/agent-core/src/event-bridge/tool-call-content.ts)
- [packages/agent-core/src/event-bridge/plugin-capability-attribution.ts](file://packages/agent-core/src/event-bridge/plugin-capability-attribution.ts)
- [packages/agent-core/src/event-bridge/runtime-warning.ts](file://packages/agent-core/src/event-bridge/runtime-warning.ts)
- [packages/agent-core/src/event-bridge/resp-data.ts](file://packages/agent-core/src/event-bridge/resp-data.ts)
- [packages/protocol/src/runtime.ts](file://packages/protocol/src/runtime.ts)
- [packages/protocol/src/local.ts](file://packages/protocol/src/local.ts)
- [packages/protocol/src/index.ts](file://packages/protocol/src/index.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

本模块是 Agent 内核与运行时消费者之间的单向转换层。它接收 pi `AgentEvent` 流，在不持久化、不在 turn 之间共享状态的前提下，产出本地和云端可消费的 `RuntimeEvent` 帧。这些帧最终由 `EventSink.pushRuntime` 消费：

- `stream.resp` 帧承载序列化后的 `RespData`，用于增量消息片段和历史回放。
- `session.status` 帧表示运行期会话、终止原因、用量汇总等控制面信息。
- `debug.trace` 帧提供不进入模型历史的可观测诊断记录。
- 工具调用内容经过显式脱敏后，才进入协议侧的 `tool_call_args` / `tool_call_result_data` 字段。

理解该模块的关键点有三条：

1. **单次调用生命周期**：一次 `runAgentLoop` 创建一条 `EventBridge`；每次收到一个 pi event 调用 `processEvent`；loop 结束时调用 `emitCompleted`、`emitAborted` 或 `emitFailed`。
2. **无状态纯转换约定**：真正的数据映射在 `converters.ts` 中完成，每个函数只接受参数并返回新对象；`EventBridge` 只持有当前 turn 的内存状态。
3. **显示与模型视角分离**：脱敏只发生在“显示/传输”副本上，pi 原对象仍保留二进制 base64，以便后续请求继续使用。

## 项目结构

事件桥接位于 `packages/agent-core/src/event-bridge`，围绕“类型 + 纯转换器 + 有状态桥实例 + 横切辅助”组织：

```mermaid
graph TB
    A["agent-core/event-bridge/index.ts<br/>公共导出入口"] --> B["bridge.ts<br/>EventBridge 实例"]
    A --> C["types.ts<br/>BridgedEvents / EventBridgeContext"]
    A --> D["converters.ts<br/>纯转换器"]
    A --> E["display-sanitize.ts<br/>脱敏与二进制阈值"]
    A --> F["tool-call-content.ts<br/>TurnToolCallContent"]
    A --> G["plugin-capability-attribution.ts<br/>插件能力归属"]
    A --> H["runtime-warning.ts<br/>运行时警告帧"]
    A --> I["resp-data.ts<br/>RespDataTransform"]
    D --> E
    D --> H
    B --> D
    B --> C
    F --> B
    G --> B
```

**图表来源**
- [packages/agent-core/src/event-bridge/index.ts:1-77](file://packages/agent-core/src/event-bridge/index.ts#L1-L77)
- [packages/agent-core/src/event-bridge/bridge.ts:10-100](file://packages/agent-core/src/event-bridge/bridge.ts#L1-L100)
- [packages/agent-core/src/event-bridge/types.ts:1-101](file://packages/agent-core/src/event-bridge/types.ts#L1-L101)
- [packages/agent-core/src/event-bridge/converters.ts:1-80](file://packages/agent-core/src/event-bridge/converters.ts#L1-L80)

对外公共 API 集中在 `index.ts`：它再导出 `EventBridge`、`EventBridgeContext`、插件能力归属解析器、`ToolCallContentAccessor` 与 `TurnToolCallContent`、运行时警告构造器，以及所有从 `converters.ts` 暴露的转换器。这种“薄入口 + 厚实现”的设计让测试可以直接复用 `buildTextDeltaChunk`、`buildCompletedAssistantMessage` 等函数，而不必构造完整桥实例。

**本节来源**
- [packages/agent-core/src/event-bridge/index.ts:1-77](file://packages/agent-core/src/event-bridge/index.ts#L1-L77)

## 核心组件

| 组件 | 职责 | 关键约束 |
|---|---|---|
| `EventBridge` | 把 pi `AgentEvent` 序列化为 `RuntimeEvent[]`，维护当前 turn 的消息 id、分片计数、思考耗时与待完成消息缓存 | 每次 `runAgentLoop` 新建；非线程安全；turn 结束后必须调用某个 emit 方法 |
| `EventBridgeContext` | 注入 sessionId、turnId、事件 id 与序列号生成器、上下文窗口、可选 transform 与日志器 | `eventIdGenerator` 必须在 session 内全局唯一；`runtimeSeqGenerator` 单调递增 |
| 纯转换器 | 从 pi agent state 提取文本、thinking、工具调用、错误，并组装 `stream.resp` | 不得读取外部可变状态；输出为 protocol/local 可序列化对象 |
| 脱敏器 | 剥离图片、视频、音频等大体积 inline binary，避免 SQLite、JSONL 与 SSE 膨胀 | 不修改 pi 原对象；结果需 deep clone |
| 工具调用内容 | 记录每个工具的原始参数与最终结果，延迟供宿主读取 | 只引用不复制；不进入 `RuntimeEvent` |
| 插件能力归属 | 按工具名、技能名或 bash 命令前缀推导拥有者，并在属性缺失时返回 undefined | 索引来自插件清单；远程发现不属于本 turn |
| 运行时警告 | 把 host 内部告警包装成 SystemEvent，不进入 Pi 历史 | UI 决定展示面，history 忽略 |
| `RespDataTransform` | 在 `completed AgentMessage` 序列化前替换 `agent_message.msg_content` | 失败时降级到原 `RespData` 并记录 warn |

**本节来源**
- [packages/agent-core/src/event-bridge/bridge.ts:1-100](file://packages/agent-core/src/event-bridge/bridge.ts#L1-L100)
- [packages/agent-core/src/event-bridge/types.ts:1-101](file://packages/agent-core/src/event-bridge/types.ts#L1-L101)
- [packages/agent-core/src/event-bridge/resp-data.ts:1-31](file://packages/agent-core/src/event-bridge/resp-data.ts#L1-L31)

## 架构总览

下图描述从 pi event 到 JSON frames 的最小处理路径，包括需要外部分配 `message_id` 的特殊流程。

```mermaid
sequenceDiagram
    participant Runner as "runAgentLoop"
    participant Bridge as "EventBridge"
    participant Converters as "converters.ts"
    participant Host as "宿主与消息存储"
    participant Sink as "EventSink.pushRuntime"

    Runner->>Bridge: 创建 bridge(context)
    loop 每次 pi AgentEvent
        Runner->>Bridge: processEvent(event)
        alt assistant message_start 且尚未分配 id
            Bridge-->>Runner: { events:[], requestAssistantMessageId:true }
            Runner->>Host: 申请 assistant message_id
            Runner->>Bridge: setActiveAssistantMessageId(id)
        end
        Bridge->>Converters: extractDeltaUpdate / buildTextDeltaChunk
        Converters-->>Bridge: StreamRespEvent
        Bridge-->>Sink: pushRuntime(frame)
    end
    Runner->>Bridge: emitCompleted / emitAborted / emitFailed
    Bridge->>Converters: completed status + debug trace
    Converters-->>Bridge: SessionStatusEvent
    Bridge-->>Sink: pushRuntime(frame)
```

**图表来源**
- [packages/agent-core/src/event-bridge/bridge.ts:180-330](file://packages/agent-core/src/event-bridge/bridge.ts#L180-L330)
- [packages/agent-core/src/event-bridge/bridge.ts:1361-1452](file://packages/agent-core/src/event-bridge/bridge.ts#L1361-L1452)
- [packages/agent-core/src/event-bridge/converters.ts:655-780](file://packages/agent-core/src/event-bridge/converters.ts#L655-L780)

### turn 间状态边界

| 状态项 | 所属作用域 | 是否跨 turn | 清理位置 |
|---|---|---:|---:|
| `messageId` | 当前 assistant message | 否 | 下一轮 `EventBridge` 构造函数 |
| `chunkIndex` | 当前 assistant message | 否 | 每段 `finish` 后递增，turn 结束随对象销毁 |
| `thinkingStartMs` | 当前 assistant message | 否 | 收到 thinking 或非 thinking delta 时重置 |
| `pendingCompleted` | 当前 turn | 否 | `emitCompleted` / `emitAborted` / `emitFailed` |
| `lastAssistantErrorMessage` | 当前 turn | 否 | 当前 `EventBridge` 实例释放 |
| `toolCallContent` | 当前 turn | 由宿主传入 | 宿主在 turn 结束时关闭 |
| `contextWindow` | 构造函数解析 | 否 | 实例释放 |
| `logger` | 构造函数注入 | 仅读 | 实例释放 |

设计上的一个重要细节是：`tool-call content` 是一个可选择的宿主注入对象，而非桥内部默认持有的可变图。若宿主未注册 `toolCallProvenanceResolver`，插件属性解析直接返回 undefined；若未注册 `toolCallContent`，工具内容只通过 `ToolCallContentAccessor` 按需观察，不主动复制整个结果对象。

**本节来源**
- [packages/agent-core/src/event-bridge/bridge.ts:186-280](file://packages/agent-core/src/event-bridge/bridge.ts#L186-L280)
- [packages/agent-core/src/event-bridge/types.ts:20-60](file://packages/agent-core/src/event-bridge/types.ts#L20-L60)
- [packages/agent-core/src/event-bridge/tool-call-content.ts:25-91](file://packages/agent-core/src/event-bridge/tool-call-content.ts#L25-L91)

## 详细组件分析

### EventBridge：单次 runAgentLoop 的生命周期

`EventBridge` 是带状态的单 turn 协调器，但不是事件总线；它不广播、不订阅，也不持有任何外部引用。其生命周期如下：

```mermaid
flowchart TD
    Start(["runAgentLoop 开始"]) --> Create["new EventBridge(context)"]
    Create --> Loop{"继续接收 pi AgentEvent"}
    Loop -->|true| Process["processEvent(event)"]
    Process --> NeedId{"需要 assistant message_id?"}
    NeedId -->|是| Allocate["宿主分配 message_id"]
    Allocate --> SetId["setActiveAssistantMessageId(messageId)"]
    SetId --> ProduceFrame["产出 StreamRespEvent 或空事件集"]
    NeedId -->|否| ProduceFrame
    Process --> Loop
    Loop -->|false| Terminal{"选择终止分支"}
    Terminal -->|成功| Completed["emitCompleted()"]
    Terminal -->|被中断| Aborted["emitAborted()"]
    Terminal -->|异常| Failed["emitFailed(message, error?)"]
    Completed --> End(["pushRuntime 完成 turn"])
    Aborted --> End
    Failed --> End
```

**图表来源**
- [packages/agent-core/src/event-bridge/bridge.ts:186-280](file://packages/agent-core/src/event-bridge/bridge.ts#L186-L280)
- [packages/agent-core/src/event-bridge/bridge.ts:321-420](file://packages/agent-core/src/event-bridge/bridge.ts#L321-L420)
- [packages/agent-core/src/event-bridge/bridge.ts:1361-1452](file://packages/agent-core/src/event-bridge/bridge.ts#L1361-L1452)

#### processEvent 的处理决策

`processEvent` 的核心任务是把不同形式的 pi event 映射为一组 `RuntimeEvent[]`，并决定是否要求外部先完成 assistant message id 的分配。对于助理消息更新：

1. 如果是 `message_start` 且角色为助理，且不处于已分配状态，则返回 `{ events: [], requestAssistantMessageId: true }`。
2. 如果已有消息 id，则对 delta 调用 `extractDeltaUpdate`。
3. text delta 走 `buildTextDeltaChunk`。
4. thinking delta 走 `buildThinkingDeltaChunk`。
5. tool-call stream frame 走 `buildToolCallChunk`，同时记录起止时间与工具名身份。
6. 如果本轮首次出现 assistant message，会在合适时机补齐使用量；使用量来源于 `extractAssistantUsage`，其中含 `context_window`，缺失字段保留“未知”语义而非写入 0。

当 `contextWindow` 未由主机提供时，桥使用 `DEFAULT_CONTEXT_WINDOW`，即 200,000 token，并通过 logger 报告一次警告，方便运维观察到配置遗漏。

**本节来源**
- [packages/agent-core/src/event-bridge/bridge.ts:245-280](file://packages/agent-core/src/event-bridge/bridge.ts#L245-L280)
- [packages/agent-core/src/event-bridge/bridge.ts:321-420](file://packages/agent-core/src/event-bridge/bridge.ts#L321-L420)
- [packages/agent-core/src/event-bridge/converters.ts:332-430](file://packages/agent-core/src/event-bridge/converters.ts#L332-L430)

### 纯转换器的输入、输出与副作用边界

`converters.ts` 承担大部分结构化映射。其契约可以概括为：

| 函数 | 输入来源 | 主要输出 | 副作用 |
|---|---|---|---|
| `extractAssistantText` | pi assistant message content | 可见正文拼接字符串 | 无 |
| `extractAssistantThinking` | pi assistant message content | thinking 拼接字符串 | 无 |
| `extractAssistantToolCalls` | pi assistant message content blocks | `RuntimeToolCall[]` | 无 |
| `isAssistantError` | pi assistant message | 布尔值 | 无 |
| `extractAssistantErrorMessage` | pi assistant message | 可选错误消息 | 无 |
| `extractAssistantStopReason` | pi assistant message | 可选停止原因 | 无 |
| `extractAssistantUsage` | pi assistant message + contextWindow | `TokenUsage` 或 undefined | 无 |
| `extractFinalAssistantText` | 已缓冲 `RuntimeEvent[]` | 最后一条 `AgentMessage` 的 `msg_content` | 无 |
| `extractFinalAssistantUsageFromBuffer` | 已缓冲 `RuntimeEvent[]` | `TokenUsage` 或 undefined | 无 |
| `buildStreamRespEvent` | RespData + 元信息 | `StreamRespEvent` | 执行 `JSON.stringify(respData)` |
| `buildTextDeltaChunk` | 文本 delta + 分片序号 | `StreamRespEvent` | 无 |
| `buildThinkingDeltaChunk` | thinking delta + 分片序号 | `StreamRespEvent` | 无 |
| `buildToolCallChunk` | `RuntimeToolCall` | `StreamRespEvent` | 通过 `toolCallFromRuntime` 深拷贝 |
| `buildFinishChunk` | finish 标记、finish reason、思考时长 | `StreamRespEvent` | 无 |
| `buildCompletedAssistantMessage` | 完整内容、toolCalls、usage、transform | 异步 `StreamRespEvent` | 可能调用 `respDataTransform` |
| `toolCallFromRuntime` | `RuntimeToolCall` | wire-level `ToolCall` | 深拷贝 + display 脱敏 + 参数与结果序列化 |
| `buildDebugTraceEvent` | 阶段、级别、消息、可选 attrs | `RuntimeEvent` | 将 `attrs` 序列化为 `attrs_json` |

需要注意 `buildCompletedAssistantMessage` 是唯一可能产生异步副作用的位置：它会等待 `applyRespDataTransform`。转换失败不会向外抛出，而是打印警告并返回原始 `RespData`，从而保证 `event_bridge` 不会因上游改造逻辑失败而阻断正常终态事件。

#### toolCallFromRuntime 的数据路径

`toolCallFromRuntime` 是二进制安全的关键节点：

1. 先用 `sanitizeToolCallForDisplay` 得到深拷贝副本。
2. 根据 `result` 或 `error` 构建要序列化的结果体。
3. 将 `args` 转换为 `tool_call_args`。
4. 将结果体序列化为 `tool_call_result_data`。
5. 透传可选的 `duration_ms`、父调用 id、插件证明链。

其中最重要的不变量是：**不修改传入的 `tc.result`**。pi 在同一 turn 的 messages 数组中持有该引用，下一轮 LLM 请求还需要它携带图片/video/audio payload。

**本节来源**
- [packages/agent-core/src/event-bridge/converters.ts:150-205](file://packages/agent-core/src/event-bridge/converters.ts#L150-L205)
- [packages/agent-core/src/event-bridge/converters.ts:430-530](file://packages/agent-core/src/event-bridge/converters.ts#L430-L530)
- [packages/agent-core/src/event-bridge/converters.ts:626-780](file://packages/agent-core/src/event-bridge/converters.ts#L626-L780)

### 枚举集合与历史回放语义

`packages/protocol/src/runtime.ts` 中的数值枚举保留整数 ID，用于历史回放与老版本解码。下表给出语义说明及回放影响。

| 枚举 | 取值与语义 | 对历史回放的影响 |
|---|---|---|
| `InstalledPluginSource` | OFFICIAL = 1；LOCAL = 2 | 回放时可区分官方插件与本地插件，但不会触发新的远程安装行为 |
| `PluginCapabilityType` | APP = 1；MCP = 2；SKILL = 3 | 回放界面可按能力类别筛选；新增类别需保持旧消费者容错 |
| `ProtocolErrorCode` | INVALID_REQUEST、NOT_FOUND、PERMISSION_DENIED、CONFLICT、TIMEOUT、ABORTED、RUNTIME_UNAVAILABLE、INTERNAL、USAGE_LIMIT_EXCEEDED 等 | 下游计费、重试与用户文案都依赖稳定 code，不能改回退语义 |
| `PermissionPolicyType` | ALWAYS_ALLOW = 1；ALWAYS_ASK = 2；DENY = 3 | 决定历史权限提示的初始解释，不应改变原有交互预期 |
| `ThinkingLevel` | OFF / MINIMAL / LOW / MEDIUM / HIGH / XHIGH | 回放时应与请求侧 thinking budget 一致，避免错误渲染“深度思考开关” |
| `AgentToolMode` | OMIT / INLINE / TOOL_SEARCH | 回放 UI 决定列出哪些工具；新增模式需向前兼容 |
| `SystemReminderFrequencyType` | FIRST_TURN_ONLY / EVERY_TURN / TURN_BACKOFF / COOLDOWN / ONE_SHOT | 控制历史提醒回放频率，禁止混用其它频度 |
| `HostToolCapability` | SHELL / MAVIS_BASE / FILE / MEMORY / WEB / OTHER / BASE / CONNECTOR | 回放能力矩阵；未来扩展应只在末尾追加，避免移位 |
| `AttachmentKind` | FILE = 0 / IMAGE = 1 / VIDEO = 2 / AUDIO = 3 | 回放列表图标与下载策略；数字 0 与 1 已存在，新增应从更高位开始 |
| `HookEvent` | SESSION_START / SESSION_END / USER_PROMPT_SUBMIT / PRE_TOOL_USE / POST_TOOL_USE / MESSAGE_COMPLETE / STREAM_CHUNK / STREAM_CHUNK_THRESHOLD | 钩子回放只能重放时间顺序；不要在回溯中再次触发脚本 |
| `HookType` | SCRIPT = 1 / PROMPT = 2 | 回放系统应明确“重放脚本”与“渲染 prompt”的区别 |
| `MemoryScope` | USER = 1 / AGENT = 2 / SESSION_LEGACY = 3 | SESSION_LEGACY 命名暗示向后兼容，新增范围不应覆盖该含义 |

此外，`RuntimeEventType`、`RuntimeEventStatus`、`RuntimeStopReasonType` 和 `RuntimeDebugTraceLevel` 共同构成事件回放最小闭环：

- `STREAM_RESP` 携带可还原的 assistant 文本、thinking、tool_calls 与 usage。
- `ACTION_REQUIRED` 表达等待权限或用户问题。
- `SESSION_STATUS` 携带 `RUNNING`、`WAITING_ACTION`、`IDLE`、`FAILED`、`ABORTED`、`COMPLETED`。
- `TURN_TERMINAL` 代表单个 turn 的最终状态。
- `DEBUG_TRACE` 仅作为审计与调试附件，不参与业务状态机。
- `MESSAGE_PERSISTED` 用于下游确认持久化结果，但不属于 `EventBridge` 的职责范围。

**本节来源**
- [packages/protocol/src/runtime.ts:1-200](file://packages/protocol/src/runtime.ts#L1-L200)
- [packages/protocol/src/local.ts:90-140](file://packages/protocol/src/local.ts#L90-L140)

### 脱敏策略与大结果截断

显示层脱敏分为三个层次。

第一层是**内容块级内联二进制过滤**。`isInlineBinaryContentBlock` 匹配 `image`、`video`、`audio`、`file`，并对没有已知 `type` 的 block 执行“大字符串 + base64 字符集”启发式判断。阈值常量 `INLINE_BINARY_INLINE_THRESHOLD` 为 1024 字节。第二层是 `stripInlineBinaryFromContent`，它在数组级别删除匹配块；若无变化则返回原数组，减少克隆成本。第三层是 `sanitizeToolResultForDisplay` 与 `sanitizeToolCallForDisplay`，它们返回 deep clone，确保原 pi 对象不受影响。

`sanitizeWireToolCallResultData` 服务于已经 stringified 的历史数据迁移路径：

1. 非字符串原样返回。
2. 空串原样返回。
3. 非 JSON 开头时，超过阈值返回长度摘要占位符。
4. 非法 JSON 时同样回退到长度摘要占位符。
5. 合法 JSON 时再用 `sanitizeToolResultForDisplay` 清洗并重序列化。

这解释了为什么文档目标提到“大结果截断、二进制内联阈值、序列化成本”：一次 `read` 返回的图片如果带有数 MB base64，传统做法会让每条 `local_runtime_message_rows.data_json`、`display.jsonl`、SSE 与云同步通道各携带一份副本。当前方案不再内联 base64，UI 可通过 `details` 中的 size metadata 显示文件大小，而不实际传输图像数据。

需要注意的是，阈值适用于“显示与 wire 负载”。Pi 内部仍持有完整 content，以便后续 LLM 对话继续生效。这是一个明确设计的**双视图模型**：模型视图完整，显示视图裁剪。

**本节来源**
- [packages/agent-core/src/event-bridge/display-sanitize.ts:1-224](file://packages/agent-core/src/event-bridge/display-sanitize.ts#L1-L224)
- [packages/agent-core/src/event-bridge/converters.ts:150-205](file://packages/agent-core/src/event-bridge/converters.ts#L150-L205)

### 工具调用内容与插件能力归属

`TurnToolCallContent` 是一个 turn-local 注册表，提供 `ToolCallContentAccessor`：

- `recordStart` 在工具开始执行时记录原始 args。
- `recordEnd` 在工具获得最终结果时标记结束并保存结果。
- `get` 返回 `input()` 与 `output()`，output 只有结束时才填充。
- `release` 和 `close` 防止跨 turn 泄漏。

该对象不包含任何 `RuntimeEvent`，因此不会被快照、持久化或遥测误采集。它的价值在于：宿主可以在发出命名调用的帧之后，再惰性拉取完整的原始调用参数与模型侧可见结果。

插件能力归属采用“索引 + 只读解析器”的模式：

| 步骤 | 内容 |
|---|---|
| 索引构建 | `directTools`、`deferredTools`、`skills`、`appProviders` |
| 工厂 | `createPluginCapabilityAttributionResolver` |
| 附加 | `attachPluginCapabilityAttribution` 只给相关 tool 挂载 resolver |
| 规范化 | `normalizedPluginSkillAttributionKey` 使用 NFKC 标准化与小写比较 |
| 所有者优选 | `selectPreferredAppPluginOwners` 优先匹配 App brand owner，否则回退到全部有效 owner |
| 解析 | `resolvePluginCapabilityAttribution` 按工具分发 |

bash 工具有额外保护：命令需通过 `parseAppCliToolName` 解析出 `connector__<provider>__<name>` 形式，并且名称后缀要符合正则约束；若多个本地 provider 同时匹配，只有唯一的官方 provider 胜出，避免本地 provider 遮蔽官方能力的归属。

`mcp_invoke` 走 deferred 表，`skill` 只有在 `end` phase、非 error、且 result 成功时才会解析。`tool_search` 显式跳过，因为它是检索器而不是真正能力消费者。

```mermaid
flowchart LR
    A["RuntimeToolCall.tool_name"] --> B{"哪种工具?"}
    B -->|tool_search| C["返回 undefined"]
    B -->|bash| D["parseAppCliToolName"]
    D --> E{"是否 connector 前缀且合法?"}
    E -->|是| F["appProviders 精确匹配"]
    E -->|否| C
    B -->|mcp_invoke| G["deferredTools[tool_name]"]
    B -->|skill| H{"phase 是 end?<br/>不是 error 且成功?"}
    H -->|否| C
    H -->|是| I["skills[normalizedSkillName]"]
    B -->|普通工具| J["directTools[tool_name]"]
    F --> K["IPluginCapabilityProvenance[]"]
    G --> K
    I --> K
    J --> K
    C --> K
```

**图表来源**
- [packages/agent-core/src/event-bridge/plugin-capability-attribution.ts:1-136](file://packages/agent-core/src/event-bridge/plugin-capability-attribution.ts#L1-L136)

**本节来源**
- [packages/agent-core/src/event-bridge/tool-call-content.ts:1-91](file://packages/agent-core/src/event-bridge/tool-call-content.ts#L1-L91)
- [packages/agent-core/src/event-bridge/plugin-capability-attribution.ts:1-136](file://packages/agent-core/src/event-bridge/plugin-capability-attribution.ts#L1-L136)

### 运行时警告与终止事件

`buildRuntimeWarningEvent` 并不属于 pi assistant 的常规回复管线。它创建一个 `MsgType.SystemEvent`，把 warning 信息放入 `JSON.stringify` 后的 msg content。字段包含事件类型、message、source、category、code、pluginName、hookEvent 与 terminalSequence。这样做的目的是让 UI 独立渲染告警表面，而 Pi 模型历史不做副作用扩展。

三类终止事件由 `converters.ts` 集中构造：

| 构造函数 | 状态 | stop_reason | error |
|---|---|---|---|
| `buildRunningSessionStatusEvent` | RUNNING | 无 | 无 |
| `buildCompletedTerminalStatusEvent` | COMPLETED | END_TURN | 无 |
| `buildAbortedTerminalStatusEvent` | ABORTED | ABORT，message 为 aborted | 无 |
| `buildFailedTerminalStatusEvent` | FAILED | ERROR，message 为主机消息 | 主机 error 或缺省 INTERNAL_ERROR |

`emitFailed` 在缺少 pi 错误消息时会回退到固定文案；当宿主已经分类了底层故障时，应传入 `RuntimeProtocolError`，使 `session.status.payload.error.code` 携带稳定代码。这是下游 UI 和业务报表能够区分限额耗尽、认证失败、限流与内部错误的前提。

```mermaid
stateDiagram-v2
    [*] --> Running : "turn 开始"
    Running --> WaitingAction : "ACTION_REQUIRED"
    Running --> Completed : "emitCompleted"
    Running --> Aborted : "emitAborted"
    Running --> Failed : "emitFailed"
    WaitingAction --> Completed : "权限通过后完成"
    WaitingAction --> Aborted : "用户拒绝或中断"
    WaitingAction --> Failed : "等待期间出错"
    Completed --> [*]
    Aborted --> [*]
    Failed --> [*]
```

**图表来源**
- [packages/agent-core/src/event-bridge/converters.ts:655-745](file://packages/agent-core/src/event-bridge/converters.ts#L655-L745)
- [packages/agent-core/src/event-bridge/bridge.ts:1361-1452](file://packages/agent-core/src/event-bridge/bridge.ts#L1361-L1452)

**本节来源**
- [packages/agent-core/src/event-bridge/runtime-warning.ts:1-62](file://packages/agent-core/src/event-bridge/runtime-warning.ts#L1-L62)
- [packages/agent-core/src/event-bridge/converters.ts:655-780](file://packages/agent-core/src/event-bridge/converters.ts#L655-L780)
- [packages/agent-core/src/event-bridge/bridge.ts:1415-1452](file://packages/agent-core/src/event-bridge/bridge.ts#L1415-L1452)

### 最小处理片段：从原始 event 到 JSON frames

下面给出一个面向理解的端到端片段，不展示源码，只定位到实现行号与职责。

| 步骤 | 调用方 | 使用的 API | 关键注意事项 |
|---|---|---|---|
| 初始化 | `runAgentLoop` | `new EventBridge(context)` | 注入 `sessionId`、`turnId`、事件 id 与 `runtimeSeqGenerator` |
| 消费 event | 事件循环 | `await bridge.processEvent(piEvent)` | 如返回 `requestAssistantMessageId`，必须先分配 message_id |
| 文本 delta | 转换器 | `buildTextDeltaChunk({ ... })` | `payload.stream_resp` 为字符串化 `RespData` |
| thinking delta | 转换器 | `buildThinkingDeltaChunk({ ... })` | 单独累积 thinking，不污染 `msg_content` |
| tool call | 转换器 | `buildToolCallChunk({ toolCall })` | 经 `toolCallFromRuntime` 脱敏并序列化 |
| 分片结束 | 转换器 | `buildFinishChunk({ finishReason })` | 先于 materialised message 发送 |
| 完成消息 | 转换器 | `buildCompletedAssistantMessage(input, respDataTransform?)` | 异步，失败回退原始 `RespData` |
| 运行状态 | 转换器 | `buildRunningSessionStatusEvent({ eventId })` | turn 开始时刷新 UI 状态 |
| 成功终止 | 转换器 | `buildCompletedTerminalStatusEvent({ statusEventId })` | stop_reason 为 END_TURN |
| 中止终止 | 转换器 | `buildAbortedTerminalStatusEvent({ statusEventId })` | stop_reason 为 ABORT |
| 失败终止 | 转换器 | `buildFailedTerminalStatusEvent({ message, error? })` | 缺省 error code 为 INTERNAL_ERROR |
| 调试记录 | 转换器 | `buildDebugTraceEvent({...})` | `attrs` 转为 `attrs_json` 字符串 |
| 告警记录 | 警告模块 | `buildRuntimeWarningEvent({ ... })` | 不入 Pi 历史，由 UI 负责呈现 |

### 序列格式对照

| 输出位置 | 格式 | 是否需要转义 | 典型大小风险 |
|---|---|---:|---|
| `stream.resp` | 字符串化 `RespData` | 必须 JSON 序列化 | 文本+thinking 通常较小；tool result data 若未经脱敏会显著放大 |
| `tool_call_args` | JSON 字符串 | 是 | 参数过大应放在 host 侧持久层，不把原始大图或大文本直接放进事件 |
| `tool_call_result_data` | 脱敏后的 JSON 字符串 | 是 | 二进制已剥离，只剩元数据与文本块 |
| `payload.trace.attrs_json` | JSON 字符串 | 是 | attrs 应只放 key/value 原语，不要塞入大对象 |
| `debug.trace.payload.trace.level` | 数值枚举 | 不需要 | 单条 debug trace 应保持轻量 |
| `session_status.payload` | 数值 enum | 不需要 | 体积小，适合高频刷新 |

## 依赖关系分析

```mermaid
graph LR
    Proto["protocol/runtime.ts"] --> RT["RuntimeEventType<br/>RuntimeEventStatus<br/>ProtocolErrorCode<br/>InstalledPluginSource<br/>..."]
    Index["event-bridge/index.ts"] --> Conv["converters.ts"]
    Index --> Types["types.ts"]
    Index --> Bridge["bridge.ts"]
    Index --> San["display-sanitize.ts"]
    Index --> TCC["tool-call-content.ts"]
    Index --> PCA["plugin-capability-attribution.ts"]
    Index --> Warn["runtime-warning.ts"]
    Index --> RD["resp-data.ts"]
    Bridge --> Conv
    Bridge --> Types
    Conv --> RT
    Conv --> San
    Conv --> Warn
    Conv --> RD
    PCA --> Proto
    San --> RT
    TCC --> RT
    Warn --> RT
```

**图表来源**
- [packages/protocol/src/runtime.ts:1-200](file://packages/protocol/src/runtime.ts#L1-L200)
- [packages/agent-core/src/event-bridge/index.ts:1-77](file://packages/agent-core/src/event-bridge/index.ts#L1-L77)
- [packages/agent-core/src/event-bridge/converters.ts:20-35](file://packages/agent-core/src/event-bridge/converters.ts#L20-L35)

关键依赖方向如下：

1. `converters.ts` 依赖协议枚举与 `protocol/agent-message.js` 的 `RespData`、`AgentMessage`、`ToolCall`。
2. `bridge.ts` 依赖 `converters.ts`、`types.ts`、插件与工具能力类型，以及 `@mavis/shared/llm-error-classifier`。
3. `display-sanitize.ts` 不直接依赖 pi 包；它使用 duck-type 描述 content block，降低 agent-core 与上游版本的耦合。
4. `plugin-capability-attribution.ts` 依赖 `@mavis/protocol` 中定义的 `InstalledPluginSource` 与 `IPluginCapabilityProvenance`，并使用 app-cli 解析工具做 bash 前缀归一。
5. `runtime-warning.ts` 依赖 `converters.ts` 的 `buildStreamRespEvent`，形成“warning → stream.resp → 可播放帧”的最小闭环。
6. `resp-data.ts` 把 transform 失败收敛为日志加回退，是 `buildCompletedAssistantMessage` 稳定的重要保障。

**本节来源**
- [packages/agent-core/src/event-bridge/converters.ts:20-35](file://packages/agent-core/src/event-bridge/converters.ts#L20-L35)
- [packages/agent-core/src/event-bridge/bridge.ts:50-110](file://packages/agent-core/src/event-bridge/bridge.ts#L50-L110)
- [packages/agent-core/src/event-bridge/display-sanitize.ts:1-40](file://packages/agent-core/src/event-bridge/display-sanitize.ts#L1-L40)
- [packages/agent-core/src/event-bridge/resp-data.ts:1-31](file://packages/agent-core/src/event-bridge/resp-data.ts#L1-L31)

## 性能考量

事件桥的性能特征主要由以下因素决定：

| 因素 | 当前位置 | 影响 | 建议 |
|---|---|---|---|
| assistant message 序列化 | `buildStreamRespEvent` 与 `buildCompletedAssistantMessage` | 每次 `stream.resp` 都要 JSON 序列化 | 避免把大 result 放进助手正文；工具结果统一走 `tool_call_result_data` 并脱敏 |
| 二进制内联阈值 | `INLINE_BINARY_INLINE_THRESHOLD = 1024` | 大于该长度的疑似 base64 会被识别 | 若 UI 确实需要短 base64，当前启发式仍可匹配；增大阈值会降低脱敏强度 |
| base64 检测采样 | `isLikelyBase64` 最大采样 256 字符 | 多兆字符串不会被全量扫描 | 不建议在高频事件中传入超大候选字符串 |
| 深层克隆 | `sanitizeToolCallForDisplay` | 每个工具调用至少做一次 deep clone | 宿主若只需摘要，应在更早阶段降维，而不是把完整 result 一路传给转换层 |
| 工具调用内容 | `TurnToolCallContent` | 只存引用 | 保持 this 约定；不要在记录阶段复制大对象 |
| 插件归属 | `attachPluginCapabilityAttribution` | 按工具名过滤相关 tool | 无关工具不会收到额外解析开销 |
| buffer 回溯 | `extractFinalAssistantText`、`extractFinalAssistantUsageFromBuffer` | 逆序线性扫描 | 适用于 sub-agent 缓冲，不适合作为实时增量主路径 |
| debug trace attrs | `buildDebugTraceEvent` | 每次调用 JSON 序列化 `attrs` | attrs 应只放原语或小字典型字符串 |
| 上下文窗口降级 | `EventBridge` 构造函数 | 缺失 `contextWindow` 时使用 200,000 并 log | 宿主应在 resolved model 阶段提供真实窗口，避免统计失真 |
| 响应数据变换 | `applyRespDataTransform` | 只在完成 AssistantMessage 时触发 | 转换失败不抛异常，避免阻塞终态 |

总体原则是：**增量帧尽量小、终端帧尽量完整、敏感数据只脱敏不丢弃模型所需数据、昂贵操作仅在确定性时刻执行。**

[本节不提供具体代码片段；相关实现可在 converters.ts、display-sanitize.ts、bridge.ts 与 resp-data.ts 中核对。]

## 故障排查指南

| 现象 | 可能原因 | 排查位置 |
|---|---|---|
| `stream.resp` 中携带大量 base64，导致页面卡顿 | 使用了未脱敏的工具结果或绕过转换路径 | `toolCallFromRuntime`、`sanitizeWireToolCallResultData` |
| 图片在后续模型请求中丢失 | 错误修改了 pi 原 result 引用 | 检查是否跳过 `sanitizeToolCallForDisplay` 的深拷贝 |
| assistant 首条 delta 丢失 | 未先调用 `setActiveAssistantMessageId` | `EventBridge` 的 message-start 契约 |
| `runtime_seq` 重复或缺失 | 宿主未按 monotonically increasing 方式推进序列号 | `EventBridgeContext.runtimeSeqGenerator` |
| usage 的 `total_tokens` 为 0 | pi 在 aborted/error turn 中省略 usage，或 provider 未上报 | `extractAssistantUsage` 与 `extractFinalAssistantUsageFromBuffer` |
| `context_window` 与实际模型不一致 | 未注入 `contextWindow` | `EventBridge` 构造函数降级逻辑 |
| 失败事件缺少稳定 code | 未向 `emitFailed` 传入 `error` | `buildFailedTerminalStatusEvent` |
| 插件归属为空 | 索引未建立、工具无关、bash 不匹配、skill 未完成或未成功 | `attachPluginCapabilityAttribution`、`resolvePluginCapabilityAttribution` |
| debug trace 无法读 attrs | attrs 被序列化成字符串 | `buildDebugTraceEvent.payload.trace.attrs_json` |
| `respDataTransform` 报错但未输出 | 变换抛异常后被捕获 | `applyRespDataTransform` |
| warning 出现在历史而非告警面板 | 消费端误把它当成普通 assistant 消息 | `MsgType.SystemEvent` 由 UI 侧分类 |

**本节来源**
- [packages/agent-core/src/event-bridge/bridge.ts:245-280](file://packages/agent-core/src/event-bridge/bridge.ts#L245-L280)
- [packages/agent-core/src/event-bridge/converters.ts:430-530](file://packages/agent-core/src/event-bridge/converters.ts#L430-L530)
- [packages/agent-core/src/event-bridge/converters.ts:816-863](file://packages/agent-core/src/event-bridge/converters.ts#L816-L863)
- [packages/agent-core/src/event-bridge/resp-data.ts:15-31](file://packages/agent-core/src/event-bridge/resp-data.ts#L15-L31)
- [packages/agent-core/src/event-bridge/display-sanitize.ts:1-120](file://packages/agent-core/src/event-bridge/display-sanitize.ts#L1-L120)
- [packages/agent-core/src/event-bridge/plugin-capability-attribution.ts:24-136](file://packages/agent-core/src/event-bridge/plugin-capability-attribution.ts#L24-L136)

## 结论

事件桥接模块把 pi 内部流式 agent 产物收敛为统一的 `RuntimeEvent` 协议。它的主要价值不是聚合业务逻辑，而是建立清晰边界：

- `EventBridge` 管理单次 `runAgentLoop` 的事件编排与 turn 生命周期。
- `converters.ts` 提供无状态的、可测试的纯转换函数。
- `display-sanitize.ts` 强制在显示与传输侧隔离二进制数据。
- `tool-call-content.ts` 为宿主提供懒加载、不落盘的调用轨迹。
- `plugin-capability-attribution.ts` 以 immutable index 的形式表达插件所有权，避免运行时远端探测。
- `runtime-warning.ts` 把 host 告警嵌入 `SystemEvent`，保持模型历史干净。
- `runtime.ts` 中的数值枚举为历史回放、RPC 与客户端对齐提供稳定锚点。

对于需要回放、审计、监控或前端渲染的系统而言，这条链路提供了足够的元数据粒度，同时也通过 JSON 序列化和内联二进制阈值控制了传输和持久化成本。未来的扩展应尽量遵循既有约定：新增字段补充到相应枚举末尾，新增大负载走协议层或宿主存储，新增脱敏规则进入 display-sanitize 层，而不是直接在 `AgentEvent` 上就地修改。