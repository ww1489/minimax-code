# RPC/WS/ACP 接口契约

<cite>
**本文引用的文件**   
- [local.ts](file://packages/protocol/src/local.ts)
- [runtime.ts](file://packages/protocol/src/runtime.ts)
- [acp.js](file://packages/code-acp/acp.js)
- [types.ts](file://packages/code-sdk/src/types.ts)
- [mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [thread.ts](file://packages/code-sdk/src/thread.ts)
- [items.ts](file://packages/code-sdk/src/items.ts)
- [errors.ts](file://packages/code-sdk/src/errors.ts)
- [client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [__init__.py](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
</cite>

## 目录

1. [引言](#引言)
2. [协议范围与版本边界](#协议范围与版本边界)
3. [RPC 方法契约](#rpc-方法契约)
4. [会话流式输出契约](#会话流式输出契约)
5. [运行时事件契约](#运行时事件契约)
6. [ACP 集成契约](#acp-集成契约)
7. [TypeScript SDK 与 Python SDK 差异](#typescript-sdk-与-python-sdk-差异)
8. [依赖关系概览](#依赖关系概览)
9. [性能注意事项](#性能注意事项)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 引言

本文件把本地 CLI、WebSocket/SSE 事件通道和 ACP 宿主桥接的契约整理为一份统一参考。仓库中的相关实现分为三类：

- 本地 RPC 数据模型定义在 `packages/protocol`，负责输入输出结构、状态枚举和错误码；它不实现 HTTP/RPC 路由，也不携带账户或传输信封。
- 运行时事件集中在 `packages/protocol/src/runtime.ts`，声明 `RUNTIME_EVENT_SCHEMA`、事件类型、能力枚举以及 `IRuntimeEvent` / `IRuntimeEventPayload` 的结构。
- TypeScript SDK、Python SDK 与 ACP 启动器分别暴露消费端接口，并以 `mcode exec --output-format stream-json` 的逐行 JSON 输出作为最终传输语义。

因此，文档中所有“路径”都应理解为 RPC 调用方约定的方法名和请求/响应结构组合，而不是一个直接发布的 REST 地址集合。

## 协议范围与版本边界

| 项目 | 当前契约值 | 约束 |
|---|---|---|
| 运行时事件 schema | `"archon.runtime.event.v1"` | 新消费者必须检查该字段；未知 schema 可视为无法解析。 |
| 执行结果 schemaVersion | `1` | `ExecResult.schemaVersion`、`ThreadEvent.schemaVersion` 均固定为 `1`；数值枚举不得重排。 |
| NEXT_STEP_CARD schemaVersion | `1` | 面向客户端展示卡片的向后兼容标志。 |
| ProtocolErrorCode | 从 `INVALID_REQUEST = 1` 起递增，业务上限包括 `LLM_RATE_LIMITED = 50111`、`SAFETY_SENSITIVE = 50201` 等 | 已发布数值不可删除或重新分配。新增项只能追加到现有枚举末尾。 |
| RuntimeEventType | `STREAM_RESP` 到 `MESSAGE_PERSISTED` | 消费者应保留 default 分支以向前兼容新事件。 |
| SessionStatusView、SessionKind、PluginCapabilityType 等数值枚举 | 0、1、2、… | 这些值会写入持久会话记录，禁止修改已有编号。 |

关键原则是：**字符串字段允许扩展，但数值枚举、schemaVersion、event schema 和协议常量属于稳定边界**。若需要在未来升级，应采用“旧值继续可读、新值可选字段 + 版本协商”的方式，而不是原地重写枚举。

```mermaid
flowchart TD
    Client["调用方<br/>CLI / TUI / ACP / 外部 SDK"] --> Transport["HTTP 或 WebSocket/SSE"]
    Transport --> RpcLayer["本地 RPC 层"]
    RpcLayer --> SessionStore["会话状态与队列"]
    RpcLayer --> Runtime["Agent 运行时"]
    Runtime --> Events["RuntimeEvent<br/>archon.runtime.event.v1"]
    Events --> Consumer["事件消费者"]
    Client ---|"mcode exec"<br/>stream-json" --> Exec["子进程命令"]
    Exec --> Events
```

本节不引用具体代码段，因为它汇总的是跨模块的版本规则。

## RPC 方法契约

### Input/Result 成对方法总表

下列 Input/Result 接口全部定义在 `packages/protocol/src/local.ts`。每个 RPC 方法都由“名称 + 输入对象 + 结果对象”共同描述；真实服务器根据内部路由完成校验和执行。

| RPC 名称 | 输入对象 | 主要必填字段 | 重要可选字段 | 结果对象 | 是否改变工作区 |
|---|---|---|---|---|---|
| CreateSession | `CreateSessionInput` | `name` | `workspaceDir`、`parentSessionId`、`title`、`visibility`、`purpose`、`model`、`runLocation`、`appMode`、`projectId`、`sessionKind`、`expectedAgentInstanceId` | `CreateSessionResult` | 创建会话元数据；若指定 workspace 可能初始化工作区上下文 |
| UpdateSession | `UpdateSessionInput` | `id` | `title`、`memoryPolicy`、`projectId` | `UpdateSessionResult` | 一般只改会话元信息；写入 memory policy 时可能影响后续记忆行为 |
| DeleteSession | `DeleteSessionInput` | `id` | 无 | `DeleteSessionResult` | 删除会话及其关联历史 |
| ArchiveSession | `ArchiveSessionInput` | `id` | `archived` | `ArchiveSessionResult` | 更新归档标记 |
| CompressSession | `CompressSessionInput` | `id` | `archived` | `CompressSessionResult` | 触发压缩，可能写入新的历史快照 |
| GetRootSession | `GetRootSessionInput` | `name` | 无 | `GetRootSessionResult` | 否 |
| ReplaceRootSession | `ReplaceRootSessionInput` | `name`、`sessionId` | 无 | `ReplaceRootSessionResult` | 切换根会话引用 |
| ForkSession | `ForkSessionInput` | `id`、`clientRequestId`、`useSuggestedTitle`、`createIsolatedWorktree` | `assistantMessageId`、`title` | `ForkSessionResult` | 生成分支与会话，可能隔离 worktree |
| GetSessionForkOptions | `GetSessionForkOptionsInput` | `id` | `assistantMessageId` | `GetSessionForkOptionsResult` | 否 |
| GetSessionDiff | `GetSessionDiffInput` | `id` | `messageId` | `GetSessionDiffResult` | 否 |
| GetPeekContext | `GetPeekContextInput` | `id` | 无 | `GetPeekContextResult` | 否 |
| ResumeSession | `ResumeSessionInput` | `id` | `afterMsgId`、`afterCursor`、`drainQueued` | 由服务端控制返回 | 是，推进会话游标 |
| InspectTurnContinuation | `InspectTurnContinuationInput` | `id` | `turnId` | `InspectTurnContinuationResult` | 否 |
| ContinueTurn | `ContinueTurnInput` | `id`、`turnId` | — | — | 是，提交 continue 决策 |
| AbortSession | `AbortSessionInput` | `id` | — | `AbortSessionResult` | 终止运行或中断挂起的 turn |
| SteerSession | `SteerSessionInput` | `id` | steering 参数 | `SteerSessionResult` | 是，向运行中的 turn 下发转向 |
| ListQueueMessages | `ListQueueMessagesInput` | `id` | 无 | `ListQueueMessagesResult` | 否 |
| GetQueueItem | `GetQueueItemInput` | `id`、`itemId` | 无 | `GetQueueItemResult` | 否 |
| EnqueueMessage | `EnqueueMessageInput` | `id` | `content`、`model`、`attachments`、`clientRequestId`、`expiresAt`、`reviewRequest`、`clientIntent` | `EnqueueMessageResult` | 加入消息队列 |
| UpdateQueueItem | `UpdateQueueItemInput` | `id`、`itemId` | `content`、`model`、`attachments`、`expiresAt` | `UpdateQueueItemResult` | 修改排队消息 |
| GetMessages | `GetMessagesInput` | `id` | `limit`、`before`、`source`、`systemEventsOnly`、`toolResultInlineBytes`、`includeAttachmentReadUrls` | `GetMessagesResult` | 否 |
| ListSessionInputSummaries | `ListSessionInputSummariesInput` | `id` | `limit`、`before` | `ListSessionInputSummariesResult` | 否 |
| GetSessionUsage | `GetSessionUsageInput` | `id` | `fromMs`、`toMs` | `GetSessionUsageResult` | 否 |
| GetSessionSourceHistory | `ListSessionSourceHistoryInput` | `id` | `limit`、`before` | `ListSessionSourceHistoryResult` | 否 |
| GetSessionSourceDetail | `GetSessionSourceDetailInput` | `id`、`msgId`、`toolCallId` | 无 | `GetSessionSourceDetailResult` | 否 |
| ListAgents | `ListAgentsInput` | 无 | `limit`、`offset`、`search`、`include`、`excludePrimary` | `ListAgentsResult` | 否 |

部分方法的幂等性需要注意：

- **幂等方法**适合客户端重复发送或在断线恢复后补发：`GetRootSession`、`ReplaceRootSession`、`GetSessionForkOptions`、`GetSessionDiff`、`GetPeekContext`、`ListQueueMessages`、`GetQueueItem`、`GetMessages`、`ListSessionInputSummaries`、`GetSessionUsage`、`GetSessionSourceHistory`、`GetSessionSourceDetail`、`ListAgents`。
- **非幂等方法**应避免无条件重试：`CreateSession`、`UpdateSession`、`DeleteSession`、`ArchiveSession`、`CompressSession`、`ForkSession`、`ResumeSession`、`ContinueTurn`、`AbortSession`、`SteerSession`、`EnqueueMessage`、`UpdateQueueItem`。
- `ForkSession` 虽然每次都会创建新分支，但若调用方未提供唯一 `clientRequestId`，网络重试可能造成同名分支，因此请求层应保证 id 不可预测且一次性。

### 会话查询与消息分页

`GetMessagesInput` 使用 `id` 定位会话，用 `limit` 控制批次，用 `before` 做光标翻页。可选的 `source`、`systemEventsOnly`、`toolResultInlineBytes` 控制内容粒度；当 `toolResultInlineBytes` 较大时，工具返回可能被内联截断。结果中通常包含：

| 字段 | 用途 |
|---|---|
| `messages` | 按时间顺序排列的消息视图 |
| `nextCursor` | 下一页光标 |
| `lastMsgId` | 最近可见用户/助手消息标识 |
| `hasMore` | 是否有后续页 |
| `todosJson` | 待办或任务序列化串 |
| `queryCollapseViews` | 折叠查询组的展开状态 |
| `turnResults` | 本轮的文件变更与结果附件 |

如果客户端需要可靠增量拉取，应先记住 `cursor`、`lastMsgId`、`nextCursor` 和 `hasMore`，然后按 `before` 方向翻页，不要在收到空 `messages` 时立即丢弃整批进度。

### 来源历史与工具溯源

来源历史按 turn 聚合，再列出 recent sources。`SessionSourceRecordView` 提供 `sourceId`、`resourceType`、`resourceDataJson`、`msgId`、`toolCallId`、`resourceOrdinal` 和 `createdAt`。若需查看某条消息的具体 tool call，则调用 `GetSessionSourceDetailInput`，其结果只有 `detail?.toolCall` 这一结构化入口。

由于 `resourceDataJson` 是文本片段，上游应用应在自身 UI 层对其做大小限制和安全脱敏；SDK 契约不应假定 JSON 体很小。

### Agent 列表

`ListAgentsInput` 支持分页搜索；`ListAgentsResult` 返回可选的 `agents` 数组。新增筛选条件时应保持 offset/limit 语义不变，不能通过删除已有字段破坏老客户端。

```mermaid
flowchart TD
    GetMessages["GetMessages<br/>id, limit, before"] --> Cursor["记录 nextCursor 与 lastMsgId"]
    Cursor --> More{"hasMore"}
    More -->|是| NextPage["使用新的 before cursor 再次请求"]
    More -->|否| BuildItems["组装消息、usage、toolCalls 与 diff"]
    NextPage --> BuildItems
    BuildItems --> DiffCheck{"存在 turnResults?"}
    DiffCheck -->|是| ReadDiff["读取文件或 changeSetId"]
    DiffCheck -->|否| Done(["渲染消息列表"])
    ReadDiff --> Done
```

**图表来源**

- [local.ts:450-468](file://packages/protocol/src/local.ts#L450-L468)
- [local.ts:555-640](file://packages/protocol/src/local.ts#L555-L640)

**小节来源**

- [local.ts:450-468](file://packages/protocol/src/local.ts#L450-L468)
- [local.ts:555-640](file://packages/protocol/src/local.ts#L555-L640)
- [local.ts:646-682](file://packages/protocol/src/local.ts#L646-L682)
- [local.ts:870-1045](file://packages/protocol/src/local.ts#L870-L1045)
- [local.ts:1453-1464](file://packages/protocol/src/local.ts#L1453-L1464)

## 会话流式输出契约

### SessionStreamFrameView

`SessionStreamFrameView` 表示一次流式推送帧。它同时承载二进制数据和 JSON 片段，因此客户端解码顺序非常关键：

| 字段 | 类型 | 语义 |
|---|---|---|
| `cursor` | 可选字符串 | 用于增量回放的游标；可用于断线后请求缺失区间 |
| `eventJson` | 可选字符串 | 本次帧携带的事件描述 |
| `dataJson` | 可选字符串 | 本次帧的业务数据 |
| `messageActionDeltas` | 可选数组 | 某些消息的动作能力变化增量 |

客户端不应假设同一帧里 `cursor`、`eventJson`、`dataJson` 总是同时出现。建议策略是：

1. 先处理 `messageActionDeltas`，把它应用到对应消息的操作能力缓存上。
2. 若帧含有 `cursor`，用它覆盖本地游标并进入续传模式。
3. 将 `eventJson` 解析为运行时事件。
4. 将 `dataJson` 解析为下游组件需要的业务帧。
5. 若解析失败，按错误帧分支处理，而不是丢弃整个连接。

### session_status 订阅

`session_status` 是会话级生命周期通知通道。它不应该被当作完整消息历史使用。可靠消费模型应是：

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 已开始 : "收到 Started"
    已开始 --> 等待交互 : "收到 WAITING_ACTION"
    等待交互 --> 运行中 : "收到 RUNNABLE 或持续推送"
    运行中 --> 已完成 : "收到 COMPLETED"
    运行中 --> 失败 : "收到 FAILED"
    运行中 --> 已中止 : "收到 ABORTED"
    已开始 --> 失败 : "解析错误"
    已开始 --> 已中止 : "收到停止信号"
    已完成 --> [*]
    失败 --> [*]
    已中止 --> [*]
```

状态枚举来自 `RuntimeEventStatus`：`RUNNING`、`WAITING_ACTION`、`IDLE`、`FAILED`、`ABORTED`、`COMPLETED`。任何未在本地定义的 status 都应降级为“未知状态”，而不是直接终止渲染管线。

### 错误体分发

`SessionStreamErrorBody` 有五个关键字段：

| 字段 | 含义 |
|---|---|
| `sseErrorCode` | WebSocket/SSE 层面的错误分类 |
| `code` | 协议错误码，应与 `ProtocolErrorCode` 对齐 |
| `key` | 可诊断的位置键 |
| `message` | 人类可读提示 |
| `detail` | 可选细节 |

错误分发的正确流程是：优先用 `code` 做快速判断，例如权限拒绝、超时、额度耗尽、上游 LLM 错误或安全拦截；其次用 `message` 提示上层；最后把 `detail` 纳入埋点而非直接显示给用户。若 `detail` 中包含敏感字段，上传前必须先过滤。

```mermaid
flowchart TD
    Frame["收到流式帧"] --> HasError{"body.error 是否存在"}
    HasError -->|是| Classify["按 code 分类"]
    Classify --> Retryable{"是否可重试"}
    Retryable -->|是| Reconnect["断开并重连"]
    Retryable -->|否| Show["只显示 message"]
    HasError -->|否| ParseJson["解析 eventJson/dataJson"]
    ParseJson --> Success["更新 UI 或转发给下游"]
```

**图表来源**

- [local.ts:525-545](file://packages/protocol/src/local.ts#L525-L545)
- [runtime.ts:15-41](file://packages/protocol/src/runtime.ts#L15-L41)

### 游标续传、断线重试与心跳

推荐策略如下：

| 场景 | 客户端行为 |
|---|---|
| 收到含 `cursor` 的帧 | 保存最新游标，下次连接用 `afterCursor` 或协议规定的 resume 参数补齐 |
| 连接中断 | 先退回到最后一个已知成功的 `cursor`，不要从头拉全量历史 |
| 服务端报错 | 区分瞬时网络错误和不可恢复的业务错误 |
| 心跳超时 | 心跳只证明连接存活，不代表 turn 还在正常运行；应叠加 `session_status` 确认 |
| 长时间无事件 | 若 `session_status` 仍为运行态，应主动轮询 `InspectTurnContinuation` 或 `GetMessages` 确认 |
| 超大 dataJson/eventJson | 设置单次最大字节数，超出时只记录摘要并上报 |
| 连续 N 次重连失败 | 停止自动重试并交给用户选择是否重建会话 |

### 错误体分发

`SessionStreamErrorBody` 有五个关键字段：

| 字段 | 含义 |
|---|---|
| `sseErrorCode` | WebSocket/SSE 层面的错误分类 |
| `code` | 协议错误码，应与 `ProtocolErrorCode` 对齐 |
| `key` | 可诊断的位置键 |
| `message` | 人类可读提示 |
| `detail` | 可选细节 |

错误分发的正确流程是：优先用 `code` 做快速判断，例如权限拒绝、超时、额度耗尽、上游 LLM 错误或安全拦截；其次用 `message` 提示上层；最后把 `detail` 纳入埋点而非直接显示给用户。若 `detail` 中包含敏感字段，上传前必须先过滤。

```mermaid
flowchart TD
    Frame["收到流式帧"] --> HasError{"body.error 是否存在"}
    HasError -->|是| Classify["按 code 分类"]
    Classify --> Retryable{"是否可重试"}
    Retryable -->|是| Reconnect["断开并重连"]
    Retryable -->|否| Show["只显示 message"]
    HasError -->|否| ParseJson["解析 eventJson/dataJson"]
    ParseJson --> Success["更新 UI 或转发给下游"]
```

**图表来源**

- [local.ts:525-545](file://packages/protocol/src/local.ts#L525-L545)
- [runtime.ts:15-41](file://packages/protocol/src/runtime.ts#L15-L41)

### 游标续传、断线重试与心跳

推荐策略如下：

| 场景 | 客户端行为 |
|---|---|
| 收到含 `cursor` 的帧 | 保存最新游标，下次连接用 `afterCursor` 或协议规定的 resume 参数补齐 |
| 连接中断 | 先退回到最后一个已知成功的 `cursor`，不要从头拉全量历史 |
| 服务端报错 | 区分瞬时网络错误和不可恢复的业务错误 |
| 心跳超时 | 心跳只证明连接存活，不代表 turn 还在正常运行；应叠加 `session_status` 确认 |
| 长时间无事件 | 若 `session_status` 仍为运行态，应主动轮询 `InspectTurnContinuation` 或 `GetMessages` 确认 |
| 超大 dataJson/eventJson | 设置单次最大字节数，超出时只记录摘要并上报 |
| 连续 N 次重连失败 | 停止自动重试并交给用户选择是否重建会话 |

**小节来源**

- [local.ts:520-545](file://packages/protocol/src/local.ts#L520-L545)
- [local.ts:546-553](file://packages/protocol/src/local.ts#L546-L553)
- [local.ts:646-660](file://packages/protocol/src/local.ts#L646-L660)
- [runtime.ts:110-132](file://packages/protocol/src/runtime.ts#L110-L132)

## 运行时事件契约

### 事件顶层字段

`IRuntimeEvent` 至少包含 `schema`、`event_id`、`session_id`、`type` 和 `payload`；`turn_id`、`runtime_seq` 可选。`IRuntimeEventPayload` 中的字段由 `type` 决定：`stream_resp`、`action_ids`、`actions`、`status`、`stop_reason`、`usage`、`error`、`trace`、`message_id`、`body_json`、`runtime_kind` 都是可选扩展字段。

### 事件类型

`RuntimeEventType` 定义六种基础事件：

| 枚举 | 值 | 用途 |
|---|---|---|
| `STREAM_RESP` | `1` | 流式响应片段 |
| `ACTION_REQUIRED` | `2` | 需要人类操作或权限确认 |
| `SESSION_STATUS` | `3` | 会话生命周期变化 |
| `TURN_TERMINAL` | `4` | Turn 级别的终端行为 |
| `DEBUG_TRACE` | `5` | 调试追踪日志 |
| `MESSAGE_PERSISTED` | `6` | 消息已持久化 |

所有事件推送均为异步实时语义。消费者不得在事件处理器里做阻塞 I/O、长计算或等待 Promise；否则会影响 CLI 进程的 stdout 管道，进而造成 `exec.completed` 延迟甚至 `timeout`、`cancelled`。

### 停止原因与状态

`RuntimeStopReasonType` 给出 turn 结束语义：`END_TURN`、`REQUIRES_ACTION`、`ERROR`、`ABORT`。`RuntimeEventStatus` 描述 run 整体生命周期。二者配合使用时，应优先依据 `exec.completed.result.status` 判定最终结果，因为事件可能在最终结果之前结束。

### 配置类契约

| 类型 | 作用 |
|---|---|
| `IModelRef` | 模型提供者的 provider、model_id、thinking_level、capabilities、context_window 等 |
| `IToolConfig` | host tool capability、enabled、permission_policy 与 connector tools |
| `ISkillRef` | 技能名、描述、agent_id、data_oss_key、mutable、global |
| `IMemoryPolicy` | 记忆开关、注入策略、主题文件与 scope |
| `ISubagentTypeConfig` | subagent 类型、描述、system_prompt、model、tools、hidden |

这些配置主要用于 agent 注册和运行时装配；它们不是 RPC 调用的轻量级返回值，因此不适合放在高频事件 payload 里。

```mermaid
classDiagram
    class IRuntimeEvent {
        +string schema
        +string event_id
        +string session_id
        +string turn_id
        +number runtime_seq
        +RuntimeEventType type
        +IRuntimeEventPayload payload
    }

    class IRuntimeEventPayload {
        +string stream_resp
        +Array~string~ action_ids
        +Array~IRuntimeAction~ actions
        +RuntimeEventStatus status
        +IRuntimeStopReason stop_reason
        +IRuntimeUsage usage
        +IProtocolError error
        +IRuntimeDebugTrace trace
        +string message_id
        +string body_json
        +string runtime_kind
    }

    class IRuntimeDebugTrace {
        +string phase
        +RuntimeDebugTraceLevel level
        +string message
        +string span_id
        +string parent_span_id
        +number duration_ms
        +string attrs_json
        +string details_json
    }

    IRuntimeEvent --> IRuntimeEventPayload : "包含"
    IRuntimeEventPayload --> IRuntimeDebugTrace : "可选"
```

**图表来源**

- [runtime.ts:365-417](file://packages/protocol/src/runtime.ts#L365-L417)

**小节来源**

- [runtime.ts:1-417](file://packages/protocol/src/runtime.ts#L1-L417)

### DEBUG_TRACE 级别与敏感信息建议

`RuntimeDebugTraceLevel` 的四个值依次为 `DEBUG`、`INFO`、`WARN`、`ERROR`。建议的分发策略是：

| 级别 | 是否输出 | 是否采集 |
|---|---|---|
| `DEBUG` | 仅本地开发 | 关闭默认采样，避免泄漏凭证、文件路径或 prompt |
| `INFO` | 用户侧调试开关 | 可按租户开启，但仍需过滤敏感键 |
| `WARN` | 始终输出，但不含隐私正文 | 允许采集 |
| `ERROR` | 始终输出 | 可采集 `phase`、`level`、`span_id`，正文需脱敏 |

敏感字段包括但不限于：

- `IModelRef.api_key`
- OAuth token 或 refresh token
- 认证 header、cookie、request body
- 文件系统中的绝对路径
- 用户上传的 prompt 中的密码或令牌
- `attrs_json`、`details_json` 内的嵌套敏感键

建议在运行时添加白名单过滤器，只允许 `phase`、`message`、`span_id`、`parent_span_id`、`duration_ms` 等低敏感字段进入远程链路。

## ACP 集成契约

### acp.js 的角色

`packages/code-acp/acp.js` 是一个零依赖 ACP 启动器。它的职责是：

1. 查找相邻安装、PATH 或 npm 缓存中的 `mcode` 可执行文件。
2. 对 ABI 和语义版本进行兼容性检查。
3. 冷启动时用内置方法回复 ACP `initialize`，避免编辑器因下载 mcode 而超时。
4. 转发 ACP 方法与通知，并把结果写回编辑器的 protocol stream。
5. 维护独立缓存目录，防止不同 Node ABI 互相污染。

ACP 方法由以下两组常量构成：

| 常量 | 示例方法 | 作用 |
|---|---|---|
| `BASE_EXTENSION_METHODS` | `session/activate`、`mcode/session/steer`、`mcode/session/queue/*`、`mcode/session/delegation/*` | 基础会话、队列与委托控制 |
| `GOAL_EXTENSION_METHODS` | `mcode/session/goal/get|create|patch/clear` | 目标管理扩展 |
| `BASE_EXTENSION_NOTIFICATIONS` | `mcode/session/current_session_update`、`mcode/session/queue_update`、`mcode/session/delegation_update` | 双向状态推送 |

### 与 @agentclientprotocol/sdk 及编辑器进程通信

ACP 宿主并不自己实现 ACP 协议握手，而是通过 `@agentclientprotocol/sdk` 与编辑器进程建立 stdio 信道。`BOOTSTRAP_AUTH_METHODS` 声明了四种可用认证方式：中国大陆终端登录、全球终端登录、中国大陆 API key 环境变量、全球 API key 环境变量。这代表 ACP 的接入认证不需要硬编码 secret，应该交给调用方环境或登录流程注入。

### 租户与会话关联

ACP 事件和消息应当携带会话标识，以便多租户和多编辑器实例互不干扰。最小关联字段是 `session_id`；如需支持会话复用、回环与断线续传，还应传递 turn 标识和 sequence 号。多租户场景下，租户身份不能只写在普通 header 里，必须经过 ACP 初始化信令、运行时环境变量或受保护的凭据通道传递。

### 消息帧格式与能力协商

ACP 消息帧应以 JSON 为主体，并保持字段最小集。新增字段时遵循“前端只读、后端可扩展”的原则。能力协商建议至少包含：

| 协商维度 | 最低要求 |
|---|---|
| 协议版本 | 使用显式版本号，不要只推断 |
| 流式能力 | 是否支持 SSE 或连续 stream-event |
| 会话能力 | fork、rewind、resume、queue、delegation |
| 认证方式 | bootstrap auth methods 中与安装匹配的项 |
| 错误策略 | 是否允许幂等重试、最大重试次数、退避上限 |

### 错误恢复

ACP 层的典型错误恢复顺序应为：

1. 检测 initialize 失败或方法不支持。
2. 尝试重新解析 mcode，跳过已被删掉的缓存包。
3. 若只是网络或下载超时，按指数退避重试一次。
4. 若是 ABI 或 schemaVersion 不匹配，提示用户安装匹配的 CLI。
5. 会话激活失败时，放弃旧 session id 并重新创建，不要把无效 id 一直回退给编辑器。

```mermaid
sequenceDiagram
    participant Editor as "编辑器"
    participant Acp as "acp.js"
    participant Cli as "mcode 子进程"
    participant Runtime as "Agent 运行时"

    Editor->>Acp: ACP initialize
    Acp->>Acp: 解析包版本与 Node ABI
    alt CLI 可用
        Acp-->>Editor: initialize result
        Acp->>Cli: mcode exec 会话方法
        Cli->>Runtime: 调用 RPC 或执行 turn
        Runtime-->>Cli: 事件或结果
        Cli-->>Acp: stream-json 输出
        Acp-->>Editor: 转发 ACP frame
    else CLI 不存在或版本不符
        Acp-->>Editor: 提供 bootstrap authentication 与安装包
        Editor->>Acp: 安装完成后重试
    end
```

**图表来源**

- [acp.js:1-100](file://packages/code-acp/acp.js#L1-L100)
- [acp.js:59-74](file://packages/code-acp/acp.js#L59-L74)

**小节来源**

- [acp.js:1-100](file://packages/code-acp/acp.js#L1-L100)
- [acp.js:59-74](file://packages/code-acp/acp.js#L59-L74)

## TypeScript SDK 与 Python SDK 差异

### TypeScript SDK

`packages/code-sdk` 暴露以下核心对象与方法：

| 对象 | 主要方法 | 说明 |
|---|---|---|
| `MCode` | `startThread(options)`、`resumeThread(id, options)` | 每个实例解析一次 CLI，只做版本号校验 |
| `Thread` | `run(input, options)`、`runStreamed(input, options)` | 每个 turn 启动一次 `mcode exec` 子进程 |
| `ItemAccumulator` | `apply(event)`、`items()` | 按 `id` 合并 item 事件 |
| 错误类型 | `MCodeRunError`、`MCodeAbortError`、`MCodeProtocolError`、`MCodeNotFoundError`、`MCodeVersionError`、`ThreadBusyError` | 根据退出码和 `exec.completed.result` 分类 |

#### 最小可用思路

1. 创建 `MCode` 实例。
2. 用 `startThread()` 创建会话，或用 `resumeThread(sessionId)` 续传。
3. 调用 `thread.run()` 拿到完整结果，或使用 `runStreamed()` 逐条消费 `ThreadEvent`。
4. 捕获 `MCodeRunError` 获取 `status`、`result` 和 `items`。
5. 捕获 `MCodeProtocolError` 处理 JSONL 解析失败、管道断裂或缺少 `exec.completed`。
6. 调用栈外部的 `AbortSignal` 应通过 `options.signal` 传递，使子进程能收到取消信号。

#### 事件收敛

`ItemAccumulator` 按 `id` 合并事件；完全相同的快照更新会被去重，增量 `contentDelta` 不会去重。如果 `item.completed` 没有到达，产物标记为 `incomplete`。

### Python SDK

`packages/code-sdk-python` 同步暴露 `MCode`，并提供 `SyncMCode`、`SyncThread` 与 `StreamedTurn`。它与 TypeScript SDK 的主要差异在于：

| 方面 | TypeScript SDK | Python SDK |
|---|---|---|
| 入口类 | `MCode` | `minimax_code.MCode` |
| 线程对象 | `Thread` | `minimax_code.Thread` 与 `SyncThread` |
| 流式迭代 | 基于 JS generator | `async for` 和 `_TurnIterator` |
| 阻塞适配 | 无 | `sync.py` 中的 `SyncMCode` |
| 结果属性 | camelCase，如 `finalResponse`、`sessionId` | snake_case，如 `final_response`、`session_id` |
| 版本字符串 | 未在此模块直接导出 | `__version__ = "0.1.1"` |
| 事件类型 | TS union `ThreadEvent` | TypedDict `ThreadEvent` |
| 底层转译 | 直接使用 JS 类型 | 透传为 plain dict，由 typing 标注 |

Python SDK 的 `MCodeOptions.__repr__` 会把 `env` 的值替换为 `***`，这是有意为之，避免命令行日志泄露密钥。

#### 最小可用思路

1. 导入 `MCode` 或 `SyncMCode`。
2. `start_thread()` 创建新 thread，`resume_thread(session_id)` 恢复会话。
3. 异步场景用 `await MCode.start_thread().run(...)` 或 `async for event in StreamedTurn.events`。
4. 同步脚本用 `SyncMCode`，但不要把它放进正在运行的 asyncio loop。
5. 异常捕获应区分 `MCodeInvocationError`、`MCodeRunError`、`MCodeProtocolError` 与 `ThreadBusyError`。

### 两端差异对照

| 项目 | TypeScript | Python |
|---|---|---|
| 成功结果结构 | `Turn.finalResponse`、`Turn.items` | `Turn.final_response`、`Turn.items` |
| 会话 id | `result.sessionId` | `result.sessionId` |
| 耗时 | `result.durationMs` | `Turn.duration_ms` |
| 模型 | `result.model` | `Turn.model` |
| Token 统计 | `result.usage` | `Turn.usage` |
| 事件透传 | 原生 JSON object | plain dict，增加新字段不抛错 |
| 事件循环 | 由宿主负责 | 同步包装强制新建 loop |

**小节来源**

- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)

## 依赖关系概览

```mermaid
graph TB
    Local["packages/protocol/local.ts"]
    Runtime["packages/protocol/runtime.ts"]
    Acp["packages/code-acp/acp.js"]
    TsSdk["packages/code-sdk"]
    PySdk["packages/code-sdk-python"]
    Exec["mcode exec 子进程"]

    Local --> Exec
    Runtime --> Exec
    Acp --> TsSdk
    Acp --> Exec
    PySdk --> Exec
    TsSdk --> Runtime
    PySdk --> Runtime
```

**图表来源**

- [local.ts:1-200](file://packages/protocol/src/local.ts#L1-L200)
- [runtime.ts:1-40](file://packages/protocol/src/runtime.ts#L1-L40)
- [acp.js:1-40](file://packages/code-acp/acp.js#L1-L40)
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)

**小节来源**

- [local.ts:1-200](file://packages/protocol/src/local.ts#L1-L200)
- [runtime.ts:1-40](file://packages/protocol/src/runtime.ts#L1-L40)
- [acp.js:1-40](file://packages/code-acp/acp.js#L1-L40)

## 性能注意事项

1. **事件处理器必须快**。`DEBUG_TRACE`、`STREAM_RESP` 和 `ITEM_UPDATED` 可能很频繁，任何同步 I/O 都会阻塞 stdout 消费者。
2. **限制 JSON 体积**。`messageActionDeltas`、`body_json`、`attrs_json`、`details_json` 都应做长度阈值，超过阈值时截取摘要。
3. **避免全量回溯**。流式窗口优先使用 `cursor`、`afterCursor`、`before` 和 `limit`，不重复拉取已完成消息。
4. **合理使用轮询**。暂停队列可以用 `ListQueueMessages` 加退避间隔；不要把短间隔轮询绑定在高频 UI 刷新上。
5. **限制 stdout 单行长度**。Python SDK 中对 stdout 行设置了内存上限，避免单行过大导致堆增长。
6. **释放 Thread 资源**。无论是 `break`、异常还是解释器析构，Python 的 `_TurnIterator` 都应在后台关闭 Turn；TypeScript 的 `Thread` 则在 `finally` 中释放临时文件和 busy 锁。
7. **避免阻塞 close**。`SyncMCode.close()` 会让 loop 短暂 sleep 并执行 `shutdown_asyncgens()`，避免子进程 transport 提前销毁。

**小节来源**

- [thread.ts:100-189](file://packages/code-sdk/src/thread.ts#L100-L189)
- [thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)
- [sync.py:70-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L70-L101)
- [items.ts:10-74](file://packages/code-sdk/src/items.ts#L10-L74)

## 故障排查指南

### 连接失败

可能的原因包括：

- `mcode` 未安装或不在 PATH；TS SDK 会抛出 `MCodeNotFoundError`。
- Node ABI 或包版本不匹配；ACP 应返回 bootstrap auth 方法，而不是无限等待。
- `MCODE_ACP_CACHE_DIR`、`MCODE_ACP_TARGET_VERSION` 等环境变量指向损坏或半写完成的缓存。
- 编辑器初始化阶段下载包超时，此时 ACP 应先回复 `initialize` 占位结果。

排查顺序：检查 npm 安装、Node ABI、缓存目录完整性、CLI 版本号，最后再看 ACP 输出与 `mcode` stderr。

### 事件乱序

CLI 的 `item.*` 可以交错到达，`ItemAccumulator` 按 `id` 合并，因此不会出现同一个 item 的开头和结尾错位问题。但不同类型 item 的顺序是稳定的首次出现顺序，不能作为全局排序键。正确做法是：

- 每条 item 保留自己的 `id`、`contentDelta` 和 `completed` 状态。
- 不在接收层直接按事件序列号拼接不同 item 的文本。
- 遇到未知 `type` 仍保留到 `items()` 之外，避免丢失新事件。

### tool result 截断

`GetMessagesInput.toolResultInlineBytes` 控制工具结果是否可以内联。当返回结果大于阈值时，客户端只能看到摘要，无法还原原始 binary。修复方式：

- 在 UI 层提示“结果被截断”。
- 通过 `GetSessionSourceDetail` 或服务端工具结果存储重新获取。
- 不把截断摘要当作最终 truth。

### 超时与退出码

`MCodeError` 的分类依赖于退出码映射：

| 退出码类别 | 最终结果 | 处理建议 |
|---|---|---|
| `invocation` | `failed/config` | 修正参数、config 或权限 |
| `runtime` | `failed/runtime` | 检查 model、workspace、会话可用性 |
| `timeout` | `timeout` | 扩大 `timeout_ms` 或优化 prompt |
| `limit` | `limit_exceeded` | 检查配额与账号状态 |
| `internal` | `failed/internal` | 查看 stderr 尾部与调试日志 |
| `cancelled` | `cancelled` | 视为正常取消，不告警 |
| `brokenPipe` | `failed/internal` | 通常是 stdout 被关闭，优先查消费者是否过早释放 |

如果 CLI 在没有 `exec.completed` 的情况下退出，应归约为 `MCodeProtocolError`；如果出现 `exec.completed` 但 status 不是成功，则升级为 `MCodeRunError`。

```mermaid
flowchart TD
    Exit["CLI 退出"] --> Completed{"是否收到 exec.completed"}
    Completed -->|否| Protocol["MCodeProtocolError"]
    Completed -->|是| Status{"status 是否为 succeeded"}
    Status -->|是| Success(["返回 Turn"])
    Status -->|否| RunError["MCodeRunError"]
    RunError --> ExitMap["按退出码映射 category"]
    ExitMap --> Action(["调用方重试或回滚"])
```

**图表来源**

- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)

**小节来源**

- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)
- [items.ts:10-74](file://packages/code-sdk/src/items.ts#L10-L74)
- [runtime.ts:15-41](file://packages/protocol/src/runtime.ts#L15-L41)

## 结论

这三层协议的关系可以概括为：

- `packages/protocol/local.ts` 描述 RPC 方法的 Input/Result 边界、会话状态、错误体与分页结构。
- `packages/protocol/runtime.ts` 描述事件 schema、事件类型、能力与配置契约，是所有实时通道的公共类型底座。
- `packages/code-acp/acp.js` 把编辑器的 ACP 方法映射到 `mcode`，承担版本发现、认证入口和错误恢复。
- TypeScript SDK 与 Python SDK 共享概念，但方法名、属性命名和异步模型不同；两者都只负责启动 CLI、收集事件、收敛 item，并把协议细节尽量留在 `mcode exec` 侧。

对外部集成者来说，最安全的契约边界是：使用显式的 `schemaVersion`、只扩展可选字段、为事件 switch 增加 default 分支、不在数值枚举中插入空洞，并在一切远程调试输出中对 `API_KEY`、token、文件绝对路径和 prompt 正文做脱敏。当需要升级时，优先新增字段、新枚举值和更严格的 schema 版本，而不是直接改写已有语义。