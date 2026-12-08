# API 与数据模型参考

<cite>
**本文档引用的文件**
- [packages/protocol/src/local.ts](file://packages/protocol/src/local.ts)
- [packages/protocol/src/runtime.ts](file://packages/protocol/src/runtime.ts)
- [packages/protocol/src/index.ts](file://packages/protocol/src/index.ts)
- [packages/shared/src/global-events.ts](file://packages/shared/src/global-events.ts)
- [packages/shared/src/platform-error-codes.ts](file://packages/shared/src/platform-error-codes.ts)
- [packages/shared/src/turn-identity.ts](file://packages/shared/src/turn-identity.ts)
- [packages/shared/src/turn-message-kind.ts](file://packages/shared/src/turn-message-kind.ts)
- [packages/shared/src/next-step.ts](file://packages/shared/src/next-step.ts)
- [packages/shared/src/questionnaire.ts](file://packages/shared/src/questionnaire.ts)
- [packages/shared/src/session-handoff-sensitive-path.ts](file://packages/shared/src/session-handoff-sensitive-path.ts)
- [packages/tui/src/runtime/stream-events.ts](file://packages/tui/src/runtime/stream-events.ts)
- [packages/tui/src/acp/stdio.ts](file://packages/tui/src/acp/stdio.ts)
- [packages/tui/src/acp/session-settle.ts](file://packages/tui/src/acp/session-settle.ts)
- [packages/tui/src/acp/prompt-continuation.ts](file://packages/tui/src/acp/prompt-continuation.ts)
- [packages/tui/src/acp/history-updates.ts](file://packages/tui/src/acp/history-updates.ts)
- [packages/code-sdk/src/thread.ts](file://packages/code-sdk/src/thread.ts)
- [packages/code-sdk/src/types.ts](file://packages/code-sdk/src/types.ts)
- [packages/code-sdk/src/protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [packages/local-runtime-v2/src/application/events.ts](file://packages/local-runtime-v2/src/application/events.ts)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心协议包：local.ts、runtime.ts](#核心协议包localsrclocalts-and-runtimesrclrunetimes)
4. [跨进程共享类型](#跨进程共享类型)
5. [会话契约：全局事件](#会话契约全局事件)
6. [CLI 请求与响应模式](#cli-请求与响应模式)
7. [Agent 实时事件与 SSE 流式推送](#agent-实时事件与-sse-流式推送)
8. [错误码与平台业务错误](#错误码与平台业务错误)
9. [ACP 协议与宿主绑定](#acp-协议与宿主绑定)
10. [RPC/WS 接口约定](#rpcws-接口约定)
11. [向前兼容与版本注意事项](#向前兼容与版本注意事项)
12. [客户端与服务端最小实现片段](#客户端与服务端最小实现片段)
13. [性能考量](#性能考量)
14. [故障排查指南](#故障排查指南)
15. [结论](#结论)

## 介绍

本项目是一个本地 Agent 运行时与 CLI/TUI/Audio Client Protocol（ACP）、code SDK 之间协作的仓库。对外暴露的数据契约集中在三个位置：

- `@mavis/protocol`：对 local CLI/TUI 开放的轻量数据结构（`local.ts`）和 agent 侧配置及运行时事件（`runtime.ts`）。
- `@mavis/shared`：跨进程共享的枚举与辅助类型，包括全局事件、平台错误码、轮次身份、消息类别、下一步卡片与问卷等。
- 消费方：TUI ACP 适配层、code SDK 的 stdout JSON 事件、以及 Local Runtime v2 应用层。

本文不重复描述具体 HTTP 路由定义；它聚焦于“数据结构长什么样”“字段是否可选”“取值是什么”，以及这些类型的消费语义。

## 项目结构

协议层是单向依赖的中心：消费方导入 `protocol` 和 `shared` 中导出的类型，而不会反过来依赖 TUI 或运行时服务。

```mermaid
graph TB
    subgraph "协议与共享层"
        PROTOCOL["@mavis/protocol<br/>local.ts / runtime.ts"]
        SHARED["@mavis/shared<br/>global-events.ts<br/>platform-error-codes.ts<br/>turn-identity.ts<br/>turn-message-kind.ts<br/>next-step.ts"]
    end

    subgraph "消费方"
        TUI["TUI ACP 适配层"]
        CODE_SDK["code SDK"]
        RUNTIME_V2["Local Runtime v2 应用层"]
    end

    SHARED --> PROTOCOL
    PROTOCOL --> TUI
    PROTOCOL --> RUNTIME_V2
    SHARED --> TUI
    SHARED --> RUNTIME_V2
    SHARED --> CODE_SDK
    CODE_SDK --> PROTOCOL
```

**图表来源**
- [packages/protocol/src/local.ts:1-120](file://packages/protocol/src/local.ts#L1-L120)
- [packages/protocol/src/runtime.ts:1-100](file://packages/protocol/src/runtime.ts#L1-L100)
- [packages/shared/src/global-events.ts:1-60](file://packages/shared/src/global-events.ts#L1-L60)

## 核心协议包：local.ts 与 runtime.ts

### 设计目标

`local.ts` 被注释明确声明：它是本地 CLI/TUI 共享的数据模型，**不包含路由、客户端、账户或 RPC 信封**。输入由应用自行校验，时间戳使用 Unix 毫秒。数值枚举用于保留历史会话可读性。

### 主要分类

| 类别 | 所在导出 | 用途 |
| --- | --- | --- |
| 会话状态 | `SessionResultSyncState`、`TurnContinuationState`、`SessionActivityState`、`SessionKind` | 同步结果、轮次延续、活动快照、会话种类 |
| 插件与技能 | `PluginInstallationPolicy`、`InstalledPluginSource`、`PluginCapabilityType`、`SkillScope`、`SkillSourceType`、`SkillSortType`、`MarketplaceCategory` | 插件安装策略、能力类型、技能范围和排序 |
| 驱动器节点 | `DriveNodeType`、`DriveNodeSource` | 云盘/产物文件的树形表示 |
| Agent 元信息 | `AgentCreationSource` | Agent 创建来源 |
| 会话视图 | `SessionInfoView`、`SessionMessageView`、`SessionStreamFrameView`、`SessionInputSummaryView` | 会话元数据、消息、SSE 帧、摘要 |
| 输入输出配对 | 以 `*Input` / `*Result` 命名的接口 | CLI 调用与返回的数据契约 |
| 附件与工具调用 | `AttachmentInput`、`AttachmentMeta`、`SessionToolCallView` | 附件引用与工具调用记录 |
| 会话回溯 | `RewindSessionInput`、`RewindSessionResult`、`TurnDiffView` | 重放与回滚 |
| 队列 | `EnqueueMessageInput`、`ListQueueMessagesResult`、`ReorderQueueInput` | 排队任务 |
| 压缩 | `RequestCompactionInput`、`RequestCompactionResult` | 会话压缩 |
| 权限与问卷 | `PermissionReply`、`QuestionnaireSelectionMode`、`QuestionnairePurpose`、`QuestionnaireStatus` | 人机交互控制 |

### 重要字段的可选性与示例值

下面列出部分关键接口的字段语义。未列出的字段可视为由 TypeScript 推导；文档只强调容易误用的项。

| 接口 | 字段 | 类型 | 可选 | 取值或说明 | 示例值 |
| --- | --- | --- | --- | --- | --- |
| `SessionMessageView` | `msgId` | string | 否 | 消息唯一标识 | `"msg_1"` |
| `SessionMessageView` | `editContent` | string | 是 | 编辑时使用的原始用户文本 | `"重写这段脚本"` |
| `SessionMessageView` | `kind` | string | 是 | 生命周期消息类别，见 `TURN_LIFECYCLE_MESSAGE_KINDS` | `"compaction_start"` |
| `SessionMessageView` | `role` | string | 是 | 消息角色 | `"user"` |
| `SessionMessageView` | `toolCalls` | SessionToolCallView[] | 是 | 该消息产生的工具调用 | 见下节 |
| `GetMessagesInput` | `id` | string | 否 | 会话 id | `"session_1"` |
| `GetMessagesInput` | `limit` | number | 是 | 每页数量 | `50` |
| `GetMessagesInput` | `before` | string | 是 | 游标前缀 | `"cursor_xxx"` |
| `GetMessagesResult` | `messages` | SessionMessageView[] | 是 | 当前页消息 | 见上 |
| `GetMessagesResult` | `nextCursor` | string | 是 | 下一页游标 | `"cursor_yyy"` |
| `SessionStreamFrameView` | `dataJson` | string | 是 | 后端 SSE body 的 JSON 字符串 | `"{\"type\":\"heartbeat\",\"turn_id\":\"t1\"}"` |
| `SendMessageInput` | `content` | string | 是 | 用户文本 | `"分析这个函数"` |
| `SendMessageInput` | `clientIntent` | string | 是 | 客户端意图标记 | `"prompt_suggestion"` |
| `ResumeSessionInput` | `drainQueued` | boolean | 是 | 拉取队列 | `true` |
| `ForkSessionInput` | `clientRequestId` | string | 否 | 幂等键 | `"fork_a1b2"` |
| `AbortSessionInput` | `reason` | string | 是 | 取消原因 | `"user_stop"` |

### SessionMessageView 的结构

```mermaid
classDiagram
    class AttachmentMeta {
        +string attachmentType
        +string fileName
        +string mimeType
        +number sizeBytes
    }
    class LocalAttachmentRef {
        +string assetId
        +string filePath
        +string dataUrl
        +string desktopPath
    }
    class RemoteAttachmentRef {
        +string url
        +string dataUrl
    }
    class AttachmentInput {
        +AttachmentMeta meta
        +LocalAttachmentRef local
        +RemoteAttachmentRef cloud
    }
    class SessionToolCallView {
        +string toolName
        +string toolCallId
        +number toolCallStatus
        +string toolCallArgs
        +string toolCallResultData
        +array pluginProvenances
        +number toolCallResultOriginalBytes
    }
    class SessionMessageView {
        +string msgId
        +string editContent
        +string parentMsgId
        +number timestamp
        +string msgContent
        +number msgType
        +string role
        +string thinkingContent
        +number thinkingDurationMs
        +string finishReason
        +array toolCalls
        +array attachments
        +SessionMessageUsageView usage
        +string kind
    }
    AttachmentMeta <.. AttachmentInput : "meta"
    LocalAttachmentRef <.. AttachmentInput : "local"
    RemoteAttachmentRef <.. AttachmentInput : "cloud"
    SessionToolCallView --> AttachmentInput : "由上层构造并携带于消息"
    SessionMessageView --> AttachmentInput : "attachments"
    SessionMessageView --> SessionToolCallView : "toolCalls"
```

**图表来源**
- [packages/protocol/src/local.ts:250-470](file://packages/protocol/src/local.ts#L250-L470)

**本节来源**
- [packages/protocol/src/local.ts:1-120](file://packages/protocol/src/local.ts#L1-L120)
- [packages/protocol/src/local.ts:201-470](file://packages/protocol/src/local.ts#L201-L470)

### runtime.ts：Agent 配置与事件

`runtime.ts` 的顶层注释表明它承载进程内 Agent 配置与事件，保留已有枚举值以支持会话回放，但不包含云端控制、会话交换和认证传输细节。

#### 事件与枚举

| 枚举名 | 关键取值 | 语义 |
| --- | --- | --- |
| `ProtocolErrorCode` | `INVALID_REQUEST`、`NOT_FOUND`、`PERMISSION_DENIED`、`CONFLICT`、`TIMEOUT`、`ABORTED`、`RUNTIME_UNAVAILABLE`、`INTERNAL` | 通用 RPC/协议错误 |
| `ProtocolErrorCode` | `USAGE_LIMIT_EXCEEDED`、`LLM_AUTH_ERROR`、`LLM_RATE_LIMITED`、`LLM_UPSTREAM_ERROR` | LLM 与额度错误 |
| `ProtocolErrorCode` | `SAFETY_UNAVAILABLE`、`SAFETY_SENSITIVE`、`CORRUPTED_THINKING` | 安全与推理内容异常 |
| `RuntimeEventType` | `STREAM_RESP`、`ACTION_REQUIRED`、`SESSION_STATUS`、`TURN_TERMINAL`、`DEBUG_TRACE`、`MESSAGE_PERSISTED` | 运行时事件分类 |
| `RuntimeEventStatus` | `RUNNING`、`WAITING_ACTION`、`IDLE`、`FAILED`、`ABORTED`、`COMPLETED` | 轮次或动作状态 |
| `RuntimeStopReasonType` | `END_TURN`、`REQUIRES_ACTION`、`ERROR`、`ABORT` | 停止原因 |
| `ThinkingMode` | `SWITCHABLE`、`FORCED_ON` | 思考模式开关行为 |
| `HookEvent` | `SESSION_START`、`USER_PROMPT_SUBMIT`、`PRE_TOOL_USE`、`POST_TOOL_USE`、`STREAM_CHUNK` | Hook 钩子事件 |
| `HookType` | `SCRIPT`、`PROMPT` | Hook 载体类型 |
| `MemoryScope` | `USER`、`AGENT`、`SESSION_LEGACY` | 记忆作用域 |
| `HostToolCapability` | `SHELL`、`MAVIS_BASE`、`FILE`、`MEMORY`、`WEB`、`CONNECTOR`、`BASE` | 主机工具能力 |
| `AttachmentKind` | `FILE`、`IMAGE`、`VIDEO`、`AUDIO` | 附件物理形态 |

#### IRuntimeEvent 与 IRuntimeEventPayload

| 字段 | 类型 | 可选 | 语义 |
| --- | --- | --- | --- |
| `schema` | string | 否 | 事件格式标识 |
| `event_id` | string | 否 | 事件唯一标识 |
| `session_id` | string | 否 | 所属会话 |
| `turn_id` | string | 是 | 所属轮次 |
| `runtime_seq` | number \| string | 是 | 服务端序列号 |
| `type` | RuntimeEventType | 否 | 事件类别 |
| `payload` | IRuntimeEventPayload | 否 | 事件负载 |

`IRuntimeEventPayload` 是按需变体对象：`stream_resp`、`actions`、`status`、`stop_reason`、`usage`、`error`、`trace`、`message_id`、`body_json`、`runtime_kind` 均为可选。例如 `STREAM_RESP` 通常携带 `stream_resp`，`ACTION_REQUIRED` 携带 `actions`，`SESSION_STATUS` 携带 `status`，`TURN_TERMINAL` 携带 `stop_reason`。

**本节来源**
- [packages/protocol/src/runtime.ts:1-190](file://packages/protocol/src/runtime.ts#L1-L190)
- [packages/protocol/src/runtime.ts:201-417](file://packages/protocol/src/runtime.ts#L201-L417)

## 跨进程共享类型

### global-events.ts：产品事件目录

全局事件是一份闭包目录，`GLOBAL_EVENT_TYPES` 数组与 `GlobalEventPayloadMap` 联合类型互为约束，新增事件必须同时出现在两处。

#### 事件清单

| 事件类型 | payload 关键字段 | 说明 |
| --- | --- | --- |
| `agent.created` | `agentName` | Agent 被创建 |
| `agent.updated` | `agentName`、`agentId`、`change` | Agent 元信息更新 |
| `session.created` | `sessionId`、`agentName`、`sessionType`、`visibility` | 新建会话 |
| `session.visibility_updated` | `sessionId`、`visibility` | 可见性变化 |
| `session.deleted` | `sessionId` | 删除会话 |
| `session.pinned_updated` | `sessionId`、`pinned` | 置顶变化 |
| `session.title_updated` | `sessionId`、`title` | 标题变更 |
| `session.model_updated` | `providerId`、`modelId`、`variant` | 模型选择 |
| `session.interaction_mode.changed` | `interactionMode` | 默认、计划、目标 |
| `session.start` | `sessionId`、`turnId`、`taskId` | 轮次开始 |
| `session.finish` | `sessionId`、`agentName`、`turnId`、`status` | 正常结束 |
| `session.error` | `sessionId`、`errorCode`、`errorSource`、`errorDetail` | 轮次失败 |
| `session.abort` | `sessionId`、`source` | 中止或被中断 |
| `session.queue.updated` | `itemId`、`status`、`queuedCount` | 队列变动 |
| `session.compaction.started` | `compactionId` | 压缩开始 |
| `session.compaction.completed` | `messagesBefore`、`messagesAfter`、`tokenUsage` | 压缩完成 |
| `session.compaction.failed` | `compactionId` | 压缩失败 |
| `session.llm_retry` | `SessionLLMRetryEventPayload` | LLM 重试 |
| `permission.ask` | `requestId`、`toolName`、`ruleContents` | 权限申请 |
| `permission.resolved` | `requestId`、`decision` | 权限决策 |
| `config.permission_mode.changed` | `permissionMode` | 权限策略切换 |
| `questionnaire.state` | `state` | 问卷状态快照 |
| `questionnaire.ask` | `requestId`、`request` | 弹出问卷 |
| `questionnaire.dismiss` | `requestId`、`status` | 关闭问卷 |
| `questionnaire.superseded` | `keepRequestId`、`supersededAt` | 被新请求覆盖 |
| `message.rewind` | `sessionId`、`contextReset` | 重放导致上下文重置 |
| `turn.prompt_suggestion.status` | `sessionId`、`turnId`、`status` | 建议生成状态 |
| `turn.prompt_suggestion.generated` | `suggestion` | 生成一条提示建议 |
| `notification.read` | `notification_id`、`read_at_ms` | 通知已读 |
| `notification.refresh` | `scope`、`reason` | 通知刷新 |
| `content.retry.exceeded` | `sessionId`、`variant` | 重试上限 |
| `rotation.completed` | `oldSessionId`、`newSessionId` | 会话轮换 |
| `thread_goal.updated` | `goal` | 目标状态变更 |
| `thread_goal.cleared` | `goalId` | 目标清空 |
| `thread_goal.objective_updated_steering` | `goalId` | 推进时目标更新 |
| `workspace.git.changed` | `workspace`、`snapshotId`、`kind`、`reason` | 工作区变更 |
| `subagent.execution` | `parent_session_id`、`child_session_id`、`status` | 子 Agent 执行 |
| `mcp.auth_updated` | `target`、`authState` | MCP 认证状态 |
| `mcp.auth_required` | `target`、`reason` | MCP 需要鉴权 |
| `content.review.slow` | `sessionId`、`turnId` | 评审延迟 |

#### GlobalEvent 帧结构

```mermaid
flowchart TD
    Start(["收到原始帧"]) --> HasRecord{"帧是对象且含非负整数 timestamp？"}
    HasRecord -->|否| Undefined["解码失败，返回 undefined"]
    HasRecord -->|是| IsHeartbeat{"kind === heartbeat？"}
    IsHeartbeat -->|是| Heartbeat["返回心跳帧"]
    IsHeartbeat -->|否| IsEvent{"kind === event？"}
    IsEvent -->|否| Undefined
    IsEvent -->|是| SourceCheck{"source === local-runtime？"}
    SourceCheck -->|否| Undefined
    SourceCheck -->|是| TypeCheck{"type 在目录白名单中？"}
    TypeCheck -->|否| Undefined
    TypeCheck -->|是| PayloadParse["解析 payloadJson 为对象"]
    PayloadParse --> ParseOk{"解析成功？"}
    ParseOk -->|否| Undefined
    ParseOk -->|是| Success["返回 event 帧"]
```

**图表来源**
- [packages/shared/src/global-events.ts:470-579](file://packages/shared/src/global-events.ts#L470-L579)

**本节来源**
- [packages/shared/src/global-events.ts:1-110](file://packages/shared/src/global-events.ts#L1-L110)
- [packages/shared/src/global-events.ts:201-579](file://packages/shared/src/global-events.ts#L201-L579)

### platform-error-codes.ts

| 名称 | 值 | 是否属于模型错误 | 处理建议 |
| --- | --- | --- | --- |
| `USER_SEND_RESTRICTED_ERROR_CODE` | `40320` | 否 | 后台限制该账号发送消息；不可自动重试，应提示用户等待或联系管理员 |

该模块还明确表达原则：后端会直接把这些业务拒绝码写入响应的 `errorCode`，界面按码处理，不应放入 `LLM_ERROR_CODES`。

**本节来源**
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)

### turn-identity.ts

| 导出 | 签名 | 语义 |
| --- | --- | --- |
| `INTERNAL_TURN_ID_PREFIX` | `'mavis-internal:'` | 内部轮次 ID 前缀 |
| `createInternalTurnId` | `(scope, id) => string` | 生成受控 ID |
| `isServerOwnedTurnId` | `(value) => boolean` | 判断由 runtime 工作流拥有的 ID |

受控前缀还包括旧版服务器拥有的 `plan-enter:`、`plan-review:`、`plan-review-feedback:`。公共调用方不得创建运行时工作流持有的身份。

实际用法中，问答、计划评审等环节通过 `createInternalTurnId` 生成扩展续转 ID；写会话路径会拒绝传入 `turnId` 或服务端拥有 `clientRequestId` 的请求，以避免外部改写工作流内部调度。

**本节来源**
- [packages/shared/src/turn-identity.ts:1-19](file://packages/shared/src/turn-identity.ts#L1-L19)
- [packages/local-runtime-v2/src/application/conversation/conversation-application.ts:220-235](file://packages/local-runtime-v2/src/application/conversation/conversation-application.ts#L220-L235)

### turn-message-kind.ts

`TURN_LIFECYCLE_MESSAGE_KINDS` 表示轮次生命周期帧：

| 取值 | 含义 |
| --- | --- |
| `compaction_start` | 压缩开始标记 |
| `compaction` | 压缩中间进度 |
| `compaction_failed` | 压缩失败 |
| `review_start` | 评审开始 |
| `review_failed` | 评审失败 |
| `review_aborted` | 评审中止 |
| `review_interrupted` | 评审被打断 |

注意文档明确说明：这类消息虽然使用 `assistant` 角色持久化，但它们是运行时代账，不是模型回复，不消耗轮次步骤，也不承载轮次答案。`review_result` 不在本集合中，因为它代表模型最终回应本身。

`isTurnLifecycleMessageKind` 可用于对未知值做类型收窄。

**本节来源**
- [packages/shared/src/turn-message-kind.ts:1-30](file://packages/shared/src/turn-message-kind.ts#L1-L30)

### next-step.ts：Wrap Up 卡片

| 常量 | 值 | 作用 |
| --- | --- | --- |
| `NEXT_STEP_APP_ACTIONS` | `commit`、`review_changes`、`new_session`、`archive_session` | 应用内置动作 |
| `NEXT_STEP_ASK_TARGET` | `50` | 面向模型的提问长度目标 |
| `NEXT_STEP_ASK_MAX` | `200` | 卡片最长提问 |
| `NEXT_STEP_RECAP_MAX` | `96` | 展示的最大回顾长度 |
| `NEXT_STEP_MAX_ACTIONS` | `4` | 最多按钮数 |
| `NEXT_STEP_LABEL_MIN` | `2` | 最短标签 |
| `NEXT_STEP_LABEL_MAX` | `40` | 最长标签 |

`NextStepCardData` 要求 `schema_version` 为 `1`、`blocked` 和 `waiting_for_user` 一致、带 `turn_id`；如果回顾过长则改用 `ask` 字段；应用动作与自由回答互斥，且带应用动作的卡片最多两个按钮且不允许多选或开放选项。

`readNextStepCard` 会尝试把历史字符串反序列化、忽略 `isError`、`details` 缺失、旧版 `items`/`questions` 卡片，并把无法识别的动作丢弃。

**本节来源**
- [packages/shared/src/next-step.ts:1-191](file://packages/shared/src/next-step.ts#L1-L191)

### questionnaire.ts：V2 问卷

`AskQuestionnaireRequester` 将问卷关联到 `sessionId`，并可携带 `runId`、`toolCallId`、`agentName`，使 UI 定位活跃会话并让服务端验证提交者。

`AskQuestionStep` 目前由运行时强制归一化：`allowOther` 恒为 `true`，`otherPlaceholder` 恒为 `'Others...'`，`required` 默认为 `true`，`selectionMode` 默认 `'single'`。

`AskQuestionImage.src` 仅允许 `https://` URL 或以 `/mavis/api/` 开头的 app 资源路径，避免从 UI 暴露本地文件系统。

**本节来源**
- [packages/shared/src/questionnaire.ts:1-120](file://packages/shared/src/questionnaire.ts#L1-L120)

## 会话契约：全局事件

全局事件由后端产品事件生产者产出，运行时写入，前端消费。其契约要点如下：

1. **发布形式**：事件以 `{ kind, timestamp, type, source, payload }` 形式到达，其中 `source` 为 `'local-runtime'`，`timestamp` 是毫秒时间戳。
2. **心跳**：`kind === 'heartbeat'` 的帧不含 `type`，只携带 `timestamp`。
3. **事件帧**：`kind === 'event'`，需要完整验证 `source`、`type` 与 `payloadJson`。
4. **幂等观测**：消费方可以缓存最新快照，但事件仍可能乱序到达。
5. **容错发布**：`publishBestEffort` 捕获发布异常并调用 `onFailure`，业务主结果优先于事件投递失败。

### 发布流程

```mermaid
sequenceDiagram
    participant Workflow as "工作流"
    participant Writer as "运行时全局事件写入器"
    participant Observer as "观察钩子"
    participant Bus as "事件总线"
    participant Consumer as "消费方"

    Workflow->>Writer: publishBestEffort(event)
    alt isClosed() 为真
        Writer-->>Workflow: 静默丢弃
    else message.rewind.contextReset
        Writer->>Observer: notifyContextReset(sessionId)
    else session.deleted
        Writer->>Observer: notifySessionDeleted(sessionId)
    else session.finish/error/abort
        Writer->>Observer: notifyGreetingTurnTerminal(turnId,status)
    end
    Writer->>Bus: write({ ...event, timestamp, source })
    Bus-->>Consumer: 心跳或事件帧
    Consumer->>Consumer: decodeGlobalEventFrame(frame)
```

**图表来源**
- [packages/local-runtime-v2/src/application/events.ts:20-100](file://packages/local-runtime-v2/src/application/events.ts#L20-L100)
- [packages/shared/src/global-events.ts:500-579](file://packages/shared/src/global-events.ts#L500-L579)

**本节来源**
- [packages/local-runtime-v2/src/application/events.ts:1-154](file://packages/local-runtime-v2/src/application/events.ts#L1-L154)
- [packages/shared/src/global-events.ts:1-100](file://packages/shared/src/global-events.ts#L1-L100)
- [packages/shared/src/global-events.ts:470-579](file://packages/shared/src/global-events.ts#L470-L579)

## CLI 请求与响应模式

CLI 以 `*Input` / `*Result` 成对接口作为数据契约。常见分组如下：

| 功能 | 输入 | 输出 | 关键规则 |
| --- | --- | --- | --- |
| 创建会话 | `CreateSessionInput` | `CreateSessionResult` | `name` 必填；`sessionId`、`session` 可选 |
| 查询根会话 | `GetRootSessionInput` | `GetRootSessionResult` | `name` 作为键 |
| 替换根会话 | `ReplaceRootSessionInput` | `ReplaceRootSessionResult` | 用于迁移或恢复根别名 |
| 获取会话信息 | — | `SessionInfoView` | 描述元数据、模型、能力、内存策略 |
| 分页消息 | `GetMessagesInput` | `GetMessagesResult` | `before` + `nextCursor` + `hasMore` |
| 发送消息 | `SendMessageInput` | 无直接结果 | 异步进入轮次或队列 |
| 恢复会话流 | `ResumeSessionInput` | 无直接结果 | 继续挂起的 SSE 游标 |
| 轮次检查 | `InspectTurnContinuationInput` | `InspectTurnContinuationResult` | `Unavailable`、`Available`、`Running`、`WaitingForUser` |
| 继续轮次 | `ContinueTurnInput` | 无直接结果 | 用户应答后驱动下一环节 |
| 取消会话 | `AbortSessionInput` | `AbortSessionResult` | `reason` 可选 |
| 分叉会话 | `ForkSessionInput` | `ForkSessionResult` | 使用 `clientRequestId` 防抖 |
| 重放预览 | `GetSessionRewindPreviewInput` | `GetSessionRewindPreviewResult` | 按轮次列出差异文件 |
| 重放会话 | `RewindSessionInput` | `RewindSessionResult` | 可选择 `rewindTurnDiff` |
| 编辑消息 | `EditSessionMessageInput` | `EditSessionMessageResult` | 可能触发回滚 |
| 查询输入摘要 | `ListSessionInputSummariesInput` | `ListSessionInputSummariesResult` | 游标翻页 |
| 查看源 | `GetSessionSourceHistoryInput` | `GetSessionSourceHistoryResult` | `sourcedTurnCount`、`recentSources` |
| 查询用量 | `GetSessionUsageInput` | `GetSessionUsageResult` | 汇总与明细行 |
| 队列入队 | `EnqueueMessageInput` | `EnqueueMessageResult` | 返回 `itemId`、`position` |
| 队列更新 | `UpdateQueueItemInput` | `UpdateQueueItemResult` | 修改内容、过期时间 |
| 队列重排 | `ReorderQueueInput` | `ReorderQueueResult` | 保持 `itemIds` 顺序 |
| 压缩会话 | `RequestCompactionInput` | `RequestCompactionResult` | `success` 必填，`error`、`code` 可选 |
| 文件列表 | `ListSessionFilesInput` | `ListSessionFilesResult` | `nodes`、`nextCursor`、`hasMore` |

### 典型消息查询流程

```mermaid
flowchart TD
    Request["调用 GetMessages(id, limit, before)"] --> Validate["客户端校验参数"]
    Validate --> Call["向 CLI 请求消息"]
    Call --> Response{"返回是否有更多？"}
    Response -->|messages 为空| Empty["返回空集合"]
    Response -->|有 messages| Render["渲染并保存 lastMsgId"]
    Render --> More{"hasMore 为真且存在 nextCursor？"}
    More -->|是| Next["下次使用 nextCursor 或 before=lastMsgId 翻页"]
    More -->|否| Done["完成加载"]
```

**图表来源**
- [packages/protocol/src/local.ts:450-520](file://packages/protocol/src/local.ts#L450-L520)

**本节来源**
- [packages/protocol/src/local.ts:450-1200](file://packages/protocol/src/local.ts#L450-L1200)

## Agent 实时事件与 SSE 流式推送

### SessionStreamFrameView 与投影

SSE 帧的 `dataJson` 字段由运行时产生；TUI 的 `projectTuiSessionStreamFrame` 将其投射为统一的 `TuiStreamEvent`。它会把内部事件编号与新版命名同时兼容，例如心跳和 `agent_message` 既接受数字与下划线风格键。

`TuiStreamEvent` 的主要类型包括：

| 类型 | 关键字段 | 语义 |
| --- | --- | --- |
| `heartbeat` | `turnId` | 保活 |
| `done` | `turnId` | 轮次流结束 |
| `error` | `message`、`turnId` | 流级错误 |
| `message` | `message` | 完整消息块 |
| `delta` | `messageId`、`content`、`thinking`、`toolCalls`、`finish` | 增量推流 |
| `session-status` | `status`、`turnId` | `idle`、`started`、`finished`、`error`、`aborted`、`interrupted` |
| `generic` | `eventType`、`data` | 透传其他事件 |
| `messages-replaced` | `messages` | 历史整体替换 |
| `messages-rewound` | `messageIds` | 重放后删除的消息 |
| `resync-required` | `turnId` | 游标失效，需重新读取 |

### 事件推送时序

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Runner as "CLI/运行时"
    participant Stream as "SSE 流"
    participant Projector as "TUI 投影器"

    Caller->>Runner: ResumeSessionInput / SendMessageInput
    Runner-->>Stream: SessionStreamFrameView{dataJson}
    Stream-->>Projector: dataJson
    Projector->>Projector: projectTuiSessionStreamFrame(frame)
    alt heartbeat
        Projector-->>Caller: {type:"heartbeat", turnId}
    else message
        Projector-->>Caller: {type:"message", message}
    else delta
        Projector-->>Caller: {type:"delta", content,...,finish}
    else done
        Projector-->>Caller: {type:"done", turnId}
    else error
        Projector-->>Caller: {type:"error", message}
    end
```

**图表来源**
- [packages/protocol/src/local.ts:560-600](file://packages/protocol/src/local.ts#L560-L600)
- [packages/tui/src/runtime/stream-events.ts:160-220](file://packages/tui/src/runtime/stream-events.ts#L160-L220)

**本节来源**
- [packages/protocol/src/local.ts:550-620](file://packages/protocol/src/local.ts#L550-L620)
- [packages/tui/src/runtime/stream-events.ts:1-200](file://packages/tui/src/runtime/stream-events.ts#L1-L200)

## 错误码与平台业务错误

### ProtocolErrorCode

| 值 | 名称 | 适用场景 |
| --- | --- | --- |
| `1` | `INVALID_REQUEST` | 请求缺少字段或格式非法 |
| `2` | `NOT_FOUND` | 会话、任务等不存在 |
| `3` | `PERMISSION_DENIED` | 权限不足 |
| `4` | `CONFLICT` | 并发或状态冲突 |
| `5` | `TIMEOUT` | 超时 |
| `6` | `ABORTED` | 被主动终止 |
| `7` | `RUNTIME_UNAVAILABLE` | 运行时不可用 |
| `8` | `INTERNAL` | 内部错误 |
| `42212` | `USAGE_LIMIT_EXCEEDED` | 用量或额度耗尽 |
| `50001` | `INTERNAL_ERROR` | 服务端内部错误 |
| `50110`~`50114` | `LLM_*` | 令牌、限流、认证、上游、迁移错误 |
| `50200`、`50201` | `SAFETY_*` | 安全内容或服务异常 |
| `60001` | `CORRUPTED_THINKING` | 推理内容损坏 |

`IProtocolError` 至少提供 `code` 和 `message`，`details` 可选。

### 平台业务错误

`USER_SEND_RESTRICTED_ERROR_CODE` 为 `40320`，表示用户被后台限制发消息；它不等同于账号封禁，也**不能重试**。

### ACP 命令的错误传递

ACP 命令处理器会把失败的压缩请求映射为 `RequestError.internalError`，并优先使用 `result.error`，其次 `result.code`。模型选择失败时使用 `invalidParams`，因为该参数不属于当前可用模型列表。

**本节来源**
- [packages/protocol/src/runtime.ts:25-100](file://packages/protocol/src/runtime.ts#L25-L100)
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)
- [packages/tui/src/acp/commands.ts:120-220](file://packages/tui/src/acp/commands.ts#L120-L220)

## ACP 协议与宿主绑定

ACP 使用 stdio 上的 ndJSON 与宿主通信。`serveTuiAcpStdio` 通过 `@agentclientprotocol/sdk` 的 `ndJsonStream` 把 Node stream 转为 Web stream，再调用 `acp.AgentApp.connect(stream)`。

### 连接建立

| 阶段 | 组件 | 行为 |
| --- | --- | --- |
| 封装 | `serveTuiAcpStdio` | 初始化 stdout/stderr 双向流 |
| 创建 Agent | `createTuiAcpAgent` | 注入 runtime、版本、区域切换和 API Key |
| 连接 | `connection = agent.connect(stream)` | 启动握手与协议协商 |
| 关闭 | `connection.close(signal.reason)` | 随信号释放连接 |
| 空闲期管理 | `maxDetachedLifeCyclesPerSession`、`maxAdmittedLifeCyclesTotal` | 限制分离周期总数 |

### 认证方法

ACP 明确区分大陆与国际区域，每种方法都显式指定 region，避免继承进程环境变量中的陈旧地区：

| 方法 ID | 类型 | 地区 | 说明 |
| --- | --- | --- | --- |
| `minimax-code-login` | `terminal` | `cn` | CLI 登录中国大陆 |
| `minimax-code-login-global` | `terminal` | `en` | CLI 登录全球 |
| `minimax-code-api-key` | `env_var` | `cn` | 读取 `MCODE_PROVIDER_API_KEY` |
| `minimax-code-api-key-global` | `env_var` | `en` | 同上，对应全球账号 |

若未提供 API Key，抛出 `RequestError.invalidParams`，提示设置环境变量。

### 租户与会话关联

`projectTuiAcpHistoryMessage` 将历史消息投影为 `session/update` 载荷；用户消息按文本块和图片分别发出，其他角色保持原结构。会话归属通过 `sessionId` 和 `turnId` 共同关联，`observeTurn` 和 `lastPromptTurnIds` 保证下一个 Prompt 在活跃的 Runtime 轮次完成后才入场。

### ACP 会话结算

```mermaid
flowchart TD
    Admit[" admit Turn 成功"] --> Observe["收集待处理活动"]
    Observe --> Poll{"仍有未完成根轮次？"}
    Poll -->|是| Wait["pollMs 间隔重读活动或等待事件"]
    Wait --> Deadline{"超过最大等待时间？"}
    Deadline -->|是| EndTurn["返回 end_turn"]
    Deadline -->|否| Activity["查找未跟随的 Turn"]
    Activity --> Found{"找到新 Turn？"}
    Found -->|是| Follow["watchSessionTurn 推送到同一 Prompt"]
    Follow --> CheckTerm{"终端事件？"}
    CheckTerm -->|否| Wait
    CheckTerm -->|是| Poll
    Found -->|否| Questionnaire{"仍有关闭问卷？"}
    Questionnaire -->|是| Wait
    Questionnaire -->|否| EndTurn
```

**图表来源**
- [packages/tui/src/acp/session-settle.ts:30-154](file://packages/tui/src/acp/session-settle.ts#L30-L154)

`isSessionTurnTerminal` 接受 `done`、`error`，以及状态为 `finished`、`error`、`aborted`、`interrupted` 的 `session-status`。未完成判定考虑截断的活动树、进行中的轮次/任务/目标/Cron、未完成的问卷与权限、以及截止时间内即将触发的自提醒。

**本节来源**
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)
- [packages/tui/src/acp/agent.ts:1-120](file://packages/tui/src/acp/agent.ts#L1-L120)
- [packages/tui/src/acp/session-settle.ts:1-154](file://packages/tui/src/acp/session-settle.ts#L1-L154)
- [packages/tui/src/acp/history-updates.ts:1-29](file://packages/tui/src/acp/history-updates.ts#L1-L29)

## RPC/WS 接口约定

### Local CLI/TUI 流

本协议包没有自带 RPC 编解码；`SessionStreamFrameView` 是数据契约，真正序列化发生在运行时和服务端。客户端应遵循以下约定：

1. **逐帧解析**：先判定 `dataJson` 是否为 `[DONE]`，再 JSON.parse。
2. **兼容双命名风格**：同时接受下划线风格和大驼峰风格键。
3. **游标管理**：每次 `TuiStreamEvent` 都可附带 `cursor`；收到 `resync-required` 时必须放弃旧游标并重新调 `GetMessages`。
4. **心跳处理**：`heartbeat` 不代表业务进度，主要用于检测半关闭通道。
5. **错误终止**：`error` 后立即停止消费后续事件。
6. **增量合并**：`delta` 与 `message` 可能来自同一 `turnId`，应按 `chunkIndex`、`finish`、`started` 字段组装完整消息。

### code SDK 的标准输出契约

code SDK 通过每个 `Thread.run` 启动一次 `mcode exec` 进程，把提示词写到标准输入，并从标准输出逐行解析 JSON。

`parseEventLine` 会：

1. 跳过空行；
2. 尝试 JSON.parse，失败抛 `MCodeProtocolError`；
3. 校验值为对象；
4. 校验 `schemaVersion === SUPPORTED_SCHEMA_VERSION`；
5. 校验 `type` 和 `sessionId` 为字符串；
6. 对 `item.*` 事件校验 `item.id` 与 `item.type`；
7. 对 `exec.completed` 事件校验 `result.schemaVersion`、`status`、`sessionId`、`turnId`。

### 事件与线程模型

| 事件类型 | 关键字段 | 说明 |
| --- | --- | --- |
| `exec.started` | `runId`、`sessionId`、`turnId` | 进程开始 |
| `session.started`、`session.resumed` | `sessionId` | 会话新建或复用 |
| `turn.started` | `turnId` | 轮次开始 |
| `item.started`、`item.updated`、`item.completed` | `item` | 流式项 |
| `turn.completed` | `durationMs`、`usage`、`model` | 轮次结束 |
| `turn.failed` | `status`、`error` | 失败结果 |
| `exec.completed` | `result` | 最终结果 |

`ExecResult` 的 `output` 可能是字符串或 JSON 对象；失败时使用 `error.category`、`code`、`retryable` 描述错误。

```mermaid
sequenceDiagram
    participant Client as "SDK Thread"
    participant Process as "mcode exec 进程"
    participant Parser as "parseEventLine"

    Client->>Process: stdin 写出提示词
    loop 每一行
        Process-->>Client: JSON 行
        Client->>Parser: parseEventLine(line)
        alt 空行
            Parser-->>Client: undefined
        else schemaVersion 不匹配
            Parser-->>Client: 抛出 MCodeVersionError
        else 缺少 type 或 sessionId
            Parser-->>Client: 抛出 MCodeProtocolError
        else item 无效
            Parser-->>Client: 抛出 MCodeProtocolError
        else exec.completed result 无效
            Parser-->>Client: 抛出 MCodeProtocolError
        else 合法
            Parser-->>Client: ThreadEvent
        end
    end
    Client->>Process: 回收临时目录与句柄
```

**图表来源**
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk/src/types.ts:60-160](file://packages/code-sdk/src/types.ts#L60-L160)
- [packages/code-sdk/src/thread.ts:40-189](file://packages/code-sdk/src/thread.ts#L40-L189)

**本节来源**
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk/src/types.ts:1-180](file://packages/code-sdk/src/types.ts#L1-L180)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)

## 向前兼容与版本注意事项

| 类型或文件 | 版本机制 | 兼容策略 |
| --- | --- | --- |
| `protocol/local.ts` | 数值枚举配合 JS 常量对象 | 读取旧数据时对未知枚举值不做强转换，保留原始值 |
| `protocol/runtime.ts` | 保留历史 enum 值 | 回放时不被新构建删改，新增字段保持可选 |
| `shared/global-events.ts` | `GLOBAL_EVENT_TYPES` 与 `GlobalEventPayloadMap` 联合 | 新增类型必须成对添加；消费者仍需用 `isGlobalEventType` 过滤未知值 |
| `shared/global-events.ts` | `decodeGlobalEventFrame` | 对所有未知字段返回 `undefined`，不抛错 |
| `shared/next-step.ts` | `readNextStepCard` 返回规范化对象 | 旧版 `items`/`questions` 卡片降级为只读回顾，不触发 waiting 状态 |
| `shared/next-step.ts` | `normalizeNextStepAction` | 旧 reply action 的 `message` 被丢弃，只保留 label |
| `shared/global-events.ts` | `publishBestEffort` | 发布失败不影响主事务结果 |
| `tui/runtime/stream-events.ts` | 双命名键兼容 | 同时接受数字事件号和字母事件名 |
| `code-sdk/protocol.ts` | `SUPPORTED_SCHEMA_VERSION` | 不支持的版本报 `MCodeVersionError` |
| `code-sdk/types.ts` | `ThreadEvent` 联合 | 代码注释要求 `default` branch 应对未来事件 |
| `shared/questionnaire.ts` | 注释说明 V3 到来后 `schemaVersion` 会被升级 | 当前固定为 V2；`schemaVersion` 留到将来分支 |

最佳实践：

1. 对新字段始终使用可选属性。
2. 对枚举值始终先判空或使用类型守卫。
3. 对 `decodeGlobalEventFrame`、`readNextStepCard`、`isTurnLifecycleMessageKind` 返回的可选结果统一走 `undefined` 分支。
4. 对全局事件、事件流和 JSON 行解析保持“未知即忽略”的原则。
5. 版本号只在 SDK 层硬编码，运行时尽量消费 payload 中的版本字段。

## 客户端与服务端最小实现片段

### code SDK：一次性线程

```typescript
import { MCode } from '@minimax-code/client-sdk';

const client = new MCode();
const thread = await client.newThread();
const result = await thread.run('分析函数');
console.log(result.sessionId);
console.log(result.result.usage);
```

`Thread` 只在持有一个活跃 Turn 时抛出 `ThreadBusyError`；流式版本通过 `runStreamed` 拿到 `events` 迭代器，中断即取消进程并清理临时目录。

### code SDK：解析事件行

```typescript
import { parseEventLine } from '@minimax-code/client-sdk';

for await (const line of process.stdout) {
  const event = parseEventLine(line);
  if (event == null) continue;
  switch (event.type) {
    case 'exec.completed':
      break;
    case 'item.updated':
      break;
    default:
      break;
  }
}
```

### ACP：开启 stdio 服务

```typescript
import { serveTuiAcpStdio } from './acp/stdio.js';

await serveTuiAcpStdio({
  runtime: tuiAcpRuntime,
  version: packageJson.version,
  input: process.stdin,
  output: process.stdout,
  signal: controller.signal,
});
```

连接会在 `signal` 被 abort 或 `connection.closed` 结束时关闭。

### 全局事件：消费者

```typescript
import {
  decodeGlobalEventFrame,
  isGlobalEventType,
} from '@mavis/shared/global-events';

async function consumeEvents(readFrame) {
  let frame;
  while ((frame = await readFrame()) != null) {
    const decoded = decodeGlobalEventFrame(frame);
    if (decoded == null) continue;

    if (decoded.kind === 'heartbeat') {
      console.log('心跳', decoded.timestamp);
      continue;
    }

    const event = decoded.event;
    if (!isGlobalEventType(event.type)) continue;

    console.log(event.sessionId, event.turnId, event.payload);
  }
}
```

### 全局事件：生产侧包装

```typescript
import { composeRuntimeGlobalEventWriter } from '@mavis/local-runtime-v2/application/events';

const publish = composeRuntimeGlobalEventWriter({
  isClosed: () => runtime.isClosed(),
  nowMs: Date.now,
  notifyContextReset,
  notifySessionDeleted,
  observeTurn,
  write(frame) {
    bus.send(frame);
  },
});
```

### 会话流：游标与安全分支

```typescript
const frames = await resumeSession({ id: sessionId });
let cursor = null;

for await (const frame of frames) {
  const event = projectTuiSessionStreamFrame(frame, fallbackTurnId);
  if (event == null) continue;

  switch (event.type) {
    case 'resync-required':
      cursor = null;
      break;
    case 'session-status':
      handleStatus(event);
      break;
    case 'delta':
      patchMessage(event);
      break;
    case 'done':
      return;
    case 'error':
      throw new Error(event.message);
  }

  if (event.cursor != null) {
    cursor = event.cursor;
  }
}
```

**本节来源**
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)
- [packages/shared/src/global-events.ts:470-579](file://packages/shared/src/global-events.ts#L470-L579)
- [packages/local-runtime-v2/src/application/events.ts:20-100](file://packages/local-runtime-v2/src/application/events.ts#L20-L100)
- [packages/code-sdk/src/thread.ts:1-120](file://packages/code-sdk/src/thread.ts#L1-L120)
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

## 性能考量

1. **SSE 游标优于全量拉取**：`GetMessagesInput.before` 配合 `nextCursor` 可以减少历史回放成本；`resync-required` 出现时才重头拉取。
2. **心跳不参与业务队列**：心跳帧体积小，但消费端不应将其计入消息或 token 用量。
3. **事件去重**：由于事件可能在重播和实时更新中都出现，消费端应按 `event_id`、`messageId` 或 `turnId` 维护最小去重窗口。
4. **`decodeGlobalEventFrame` 的成本主要来自 JSON 解析**：应在网络缓冲处尽早 reject 结构不符的帧。
5. **`readNextStepCard` 对 `recap`、`ask`、`label`、`payload` 使用代码点长度**：中文、emoji 等字符按 `String.prototype.length` 近似计算，不适合做严格字节预算。
6. **ACP 结算轮询间隔**：默认 1 秒轮询，指数退避至最多 1 秒，因此长时间挂起也不会持续高频扫描活动快照。
7. **code SDK 每次 `run` 启动独立进程**：适合批量短任务；超高频单会话调用应考虑复用 `Thread` 之外的多路协议。

## 故障排查指南

| 现象 | 可能原因 | 排查位置 |
| --- | --- | --- |
| `decodeGlobalEventFrame` 返回 `undefined` | 缺少 `timestamp`、`kind`、`source`、`type` 或 `payloadJson` 不是字符串 | `packages/shared/src/global-events.ts` |
| 全局事件丢失 | 发布回调抛出异常 | `packages/local-runtime-v2/src/application/events.ts` |
| ACP 提示找不到 API Key | 未设置 `MCODE_PROVIDER_API_KEY` 或未使用 `--region` 登录 | `packages/tui/src/acp/agent.ts` |
| 历史回放报错 | `schemaVersion` 不匹配或缺少 `sessionId` | `packages/code-sdk/src/protocol.ts` |
| `exec.completed` 后仍收不到结果 | 循环未消费 `turn.failed` 或提前 `break` | `packages/code-sdk/src/thread.ts` |
| 页面显示重复消息 | 未使用 `cursor` 或忽略了 `resync-required` | `packages/tui/src/runtime/stream-events.ts` |
| Wrap Up 卡片不显示 | `schema_version` 不是 `1`，或 `recap`、`ask` 为空 | `packages/shared/src/next-step.ts` |
| 权限或问卷一直阻塞 | 未调用 `ContinueTurn`，或未回复 `questionnaire.ask` | `packages/protocol/src/local.ts`、`packages/tui/src/acp/prompt-continuation.ts` |
| 用户发不出消息 | 遇到 `40320` | `packages/shared/src/platform-error-codes.ts` |
| 对话状态不一致 | 下游消费了被重放的旧事件 | 事件去重逻辑 |
| 会话无法分叉 | `getForkOptions` 返回 `canFork=false` | `packages/protocol/src/local.ts` |
| 工作区快照不刷新 | `workspace.git.changed` 未被监听 | `packages/shared/src/global-events.ts` |

### 安全与敏感路径

会话交接时会检查相对路径，拦截 `.env`、`.key`、`.pem`、证书密钥库、`.aws`、`.ssh`、`.docker`、`.kube` 等路径，避免凭据泄漏到产物或聊天历史。

**本节来源**
- [packages/shared/src/global-events.ts:470-579](file://packages/shared/src/global-events.ts#L470-L579)
- [packages/shared/src/next-step.ts:60-140](file://packages/shared/src/next-step.ts#L60-L140)
- [packages/shared/src/session-handoff-sensitive-path.ts:1-45](file://packages/shared/src/session-handoff-sensitive-path.ts#L1-L45)
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk/src/thread.ts:120-189](file://packages/code-sdk/src/thread.ts#L120-L189)

## 结论

这套 API 与数据模型的核心特征是：**协议层只做结构化定义，不引入网络细节；消费方自行负责校验、去重、游标、心跳、超时与重连。** 理解它的正确方式是把三类边界分开：

1. **协议层**：`local.ts` 提供 `*Input`/`*Result` 与视图，`runtime.ts` 提供 Agent 配置、事件枚举与 `IRuntimeEvent`。
2. **共享层**：`global-events.ts`、`platform-error-codes.ts`、`turn-identity.ts`、`turn-message-kind.ts`、`next-step.ts` 与 `questionnaire.ts` 规定进程边界的契约。
3. **消费层**：code SDK 承担 stdout JSON 线程模型，TUI ACP 承担 stdio ndJSON、认证区域、会话结算与历史记录投影。

扩展时的优先原则是：新增字段必须可选；新增事件类型必须成对登记；所有未知值按 `undefined` 或默认值处理；版本相关逻辑放在 SDK 与显式 `schemaVersion` 字段中，而不是依赖枚举隐式版本。