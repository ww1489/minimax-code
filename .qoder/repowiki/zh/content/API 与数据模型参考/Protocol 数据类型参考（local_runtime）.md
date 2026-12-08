# Protocol 数据类型参考（local/runtime）

<cite>
**本文引用的文件**
- [packages/protocol/package.json](file://packages/protocol/package.json)
- [packages/protocol/src/index.ts](file://packages/protocol/src/index.ts)
- [packages/protocol/src/local.ts](file://packages/protocol/src/local.ts)
- [packages/protocol/src/runtime.ts](file://packages/protocol/src/runtime.ts)
</cite>

## 目录

1. [文档定位与引用约定](#文档定位与引用约定)
2. [包结构与引入约定](#包结构与引入约定)
3. [本地共享数据契约概览](#本地共享数据契约概览)
4. [会话相关类型](#会话相关类型)
5. [消息、流式与回溯相关类型](#消息流式与回溯相关类型)
6. [会话与队列 CRUD 接口输入输出](#会话与队列-crud-接口输入输出)
7. [使用量、诊断与工作区能力](#使用量诊断与工作区能力)
8. [插件、工作区与技能能力](#插件工作区与技能能力)
9. [运行时进程内配置与事件](#运行时进程内配置与事件)
10. [错误码契约](#错误码契约)
11. [调用语义与最小示例](#调用语义与最小示例)
12. [反序列化陷阱](#反序列化陷阱)
13. [消费者模型与兼容性约束](#消费者模型与兼容性约束)

## 文档定位与引用约定

`@mavis/protocol` 不定义路由、账户或 RPC 信封，而是描述 CLI/TUI 同本地 Agent 运行时之间的“数据形状”。它承担两条职责：

| 入口 | 职责 | 典型消费方 |
|---|---|---|
| `local.ts` | CLI/TUI 侧的会话、消息、队列、插件、问答、权限、Cron 等持久化契约 | TUI、CLI、headless executor、SDK |
| `runtime.ts` | 进程内 Agent 配置、运行时事件、工具与技能结构 | 本地运行时、事件桥、测试 fixture、调试客户端 |
| `index.ts` | 只重新导出 `runtime.js`，作为包的默认导出 | 通过 `@mavis/protocol` 直接使用协议层常量 |

所有对象字段均按 TypeScript 可选语义理解；在 JSON 层面，缺少字段等价于未发送对应键。模块顶部注释明确说明：**时间戳为 Unix 毫秒；数值型枚举保留向后兼容语义**。

**章节来源**
- [packages/protocol/src/local.ts:1-6](file://packages/protocol/src/local.ts#L1-L6)
- [packages/protocol/src/runtime.ts:1-1](file://packages/protocol/src/runtime.ts#L1-L1)

## 包结构与引入约定

`package.json` 中的 `exports` 同时声明了默认入口和 `./local` 子路径：

| 引入路径 | 解析目标 | 含义 |
|---|---|---|
| `@mavis/protocol` | `dist/index.js` / `src/index.ts` | 实际重新导出 `./runtime.js` |
| `@mavis/protocol/runtime` | `runtime.ts` | 显式引入运行时数据契约 |
| `@mavis/protocol/local` | `local.ts` | 引入 CLI/TUI 共享数据结构 |
| `@mavis/protocol` | `type-only` 时仍指向 `index.ts` | IDE 与类型检查可读取同一 `types` 入口 |

因此，运行时类型应统一通过以下两种方式引入：

- `import type { IRuntimeEvent } from '@mavis/protocol'`
- `import type { InstalledPluginSource } from '@mavis/protocol/runtime'`
- `import { SessionKind, CreateSessionInput } from '@mavis/protocol/local'`

`index.ts` 只做命名空间重新导出，不对其他模块做聚合；这意味着本地会话视图、队列视图、插件视图并不随默认入口暴露，避免 SDK 无意中耦合到本地实现细节。

```mermaid
graph TB
    Consumer["TUI / CLI / SDK / headless executor"]
    Default["@mavis/protocol<br/>仅重新导出 runtime"]
    RuntimeModule["@mavis/protocol/runtime<br/>Agent 配置与事件"]
    LocalModule["@mavis/protocol/local<br/>CLI/TUI 会话契约"]

    Consumer --> Default
    Consumer --> RuntimeModule
    Consumer --> LocalModule
    Default --> RuntimeModule
```

[本图为概念性引用关系，不对应具体函数调用]

**章节来源**
- [packages/protocol/package.json:1-18](file://packages/protocol/package.json#L1-L18)
- [packages/protocol/src/index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)

## 本地共享数据契约概览

`local.ts` 顶部注释将其声明为“本地 CLI/TUI 共享数据模型”，并强调三点设计约束：

1. 不包含路由、客户端或账户信息。
2. 由调用方自行校验输入。
3. 时间戳使用 Unix 毫秒，数值型枚举需要保持向后兼容。

模块采用“枚举对象 + 同名类型”的双重写法。例如 `SessionKind`、`DriveNodeType`、`PluginInstallationPolicy`、`SkillScope`、`SkillSourceType`、`SkillSortType`、`MarketplaceCategory`、`AgentCreationSource`、`ScheduleKind`、`PermissionReply` 以及问卷相关枚举都遵循该模式。这种写法便于在业务逻辑中使用字面量比较，同时在类型系统里限制取值集合。

对于数组字面量，如 `MCODE_CONTEXT_MODES`，其类型由 `(typeof MCODE_CONTEXT_MODES)[number]` 生成，因此新增枚举值时必须同步更新该数组，否则不会出现在类型中。

**章节来源**
- [packages/protocol/src/local.ts:1-6](file://packages/protocol/src/local.ts#L1-L6)
- [packages/protocol/src/local.ts:82-83](file://packages/protocol/src/local.ts#L82-L83)

## 会话相关类型

### 生命周期状态枚举

| 枚举名 | 字段 | 数值 | 可选性 | 含义 |
|---|---|---:|---|---|
| `SessionResultSyncState` | `Unknown` | `0` | 否 | 尚未了解同步状态 |
| `SessionResultSyncState` | `Ready` | `1` | 否 | 结果已就绪 |
| `SessionResultSyncState` | `Approved` | `2` | 否 | 已批准同步 |
| `SessionResultSyncState` | `Completed` | `3` | 否 | 同步完成 |
| `SessionResultSyncState` | `Failed` | `4` | 否 | 同步失败 |
| `TurnContinuationState` | `Unavailable` | `0` | 否 | 不可继续当前轮次 |
| `TurnContinuationState` | `Available` | `1` | 否 | 可以继续 |
| `TurnContinuationState` | `Running` | `2` | 否 | 轮次运行中 |
| `TurnContinuationState` | `WaitingForUser` | `3` | 否 | 等待用户交互 |
| `SessionActivityState` | `Idle` | `0` | 否 | 闲置 |
| `SessionActivityState` | `Running` | `1` | 否 | 执行中 |
| `SessionActivityState` | `WaitingForUser` | `2` | 否 | 等待用户 |
| `SessionActivityState` | `Scheduled` | `3` | 否 | 已计划 |
| `SessionStatusView` | `Idle` | `0` | 否 | 空闲 |
| `SessionStatusView` | `Started` | `1` | 否 | 已启动 |
| `SessionStatusView` | `Error` | `2` | 否 | 发生错误 |
| `SessionStatusView` | `Abort` | `3` | 否 | 已中止 |
| `SessionInteractionModeView` | `Default` | `0` | 否 | 默认对话模式 |
| `SessionInteractionModeView` | `Plan` | `1` | 否 | 规划模式 |
| `SessionInteractionModeView` | `Goal` | `2` | 否 | 目标模式 |
| `SessionTypeView` | `Branch` | `0` | 否 | 分支会话 |
| `SessionTypeView` | `Root` | `1` | 否 | 根会话 |
| `SessionKind` | `Unknown` | `0` | 否 | 未知会话类型 |
| `SessionKind` | `Conversation` | `1` | 否 | 普通对话 |
| `SessionKind` | `Task` | `2` | 否 | 任务会话 |
| `SessionKind` | `Peek` | `3` | 否 | 预览会话 |
| `SessionKind` | `Channel` | `4` | 否 | 频道会话 |
| `SessionKind` | `Cron` | `5` | 否 | 定时任务会话 |

### 活动种类枚举

| 枚举名 | 字段 | 数值 | 可选性 | 含义 |
|---|---|---:|---|---|
| `SessionActivityKind` | `Turn` | `1` | 否 | 单轮对话 |
| `SessionActivityKind` | `QueuedMessages` | `2` | 否 | 排队消息 |
| `SessionActivityKind` | `BackgroundTask` | `3` | 否 | 后台任务 |
| `SessionActivityKind` | `TaskNotification` | `4` | 否 | 任务通知 |
| `SessionActivityKind` | `ThreadGoal` | `5` | 否 | 线程目标 |
| `SessionActivityKind` | `TeamPlan` | `6` | 否 | 团队计划 |
| `SessionActivityKind` | `CronRun` | `7` | 否 | Cron 执行 |
| `SessionActivityKind` | `CronSchedule` | `8` | 否 | Cron 计划 |
| `SessionActivityKind` | `Questionnaire` | `9` | 否 | 问卷调查 |
| `SessionActivityKind` | `Permission` | `10` | 否 | 权限请求 |
| `SessionActivityKind` | `PausedQueue` | `11` | 否 | 暂停队列 |

### 轻量会话标识

| 名称 | 类型 | 是否必填 | 取值范围 | 含义 |
|---|---|---|---|---|
| `LIGHTWEIGHT_SESSION_PURPOSE` | `string` | 否 | `context-mode:lightweight` | 显式创建轻量根会话时的不可变标记，本身不向子会话传播 |
| `McodeContextMode` | `'standard' \| 'lightweight'` | 是 | `MCODE_CONTEXT_MODES` | 上下文模式 |

### 会话基础视图

`SessionInfoView` 是会话查询的主视图，包含会话标识、Agent 名称、会话类型、标题、父会话、归档状态、状态、创建与更新时间、模型、团队模式、工作区、框架类型、可见性、用途、生效模型、最近活跃时间、运行位置、会话种类、交互模式、对话能力、记忆策略、协作信息、项目 ID、顾问配置与特性开关。多数字段可选，因此空响应仍可被正确解码。

| 主字段 | 类型 | 是否可选 | 典型用途 |
|---|---|---|---|
| `sessionId` | `string` | 是 | 外部可读会话标识 |
| `agentName` | `string` | 是 | Agent 名称 |
| `sessionType` | `SessionTypeView` | 是 | 根或分支 |
| `title` | `string` | 是 | 显示标题 |
| `parentSessionId` | `string` | 是 | 父会话 |
| `status` | `SessionStatusInfoView` | 是 | 会话状态及错误明细 |
| `model` | `ModelInfoView` | 是 | 会话视角的模型信息 |
| `runLocation` | `RunLocationView` | 是 | 执行目录/分支 |
| `interactionMode` | `SessionInteractionModeView` | 是 | 默认、规划或目标 |
| `features` | `SessionFeatures` | 是 | 功能能力标志 |

### DriveNode 与同步视图

`DriveNode` 表示会话产物节点，支持文件夹、文件、类别、MIME 类型、大小、CDN URL、来源、会话归属、子节点数和创建时间。`SessionResultSyncView` 把 `SessionResultSyncState`、同步请求 ID、选择路径、失败路径、失败消息与更新时间组合成一次同步结果。`SessionTurnResultView` 把本轮结果关联到底层 revision、云 revision、文件变更、制品与同步状态。

```mermaid
stateDiagram-v2
    [*] : "未知"
    未知 : "开始同步"
    未知 : "就绪"
    就绪 : "批准同步"
    就绪 : "失败"
    已批准 : "同步完成"
    已批准 : "失败"
    已完成 : "重新初始化"
    失败 : "重试或放弃"

    state 同步流程 {
        [*] : "SessionResultSyncState.Unknown"
        Unknown : "SessionResultSyncState.Ready"
        Ready : "SessionResultSyncState.Approved"
        Approved : "SessionResultSyncState.Completed"
        Approved : "SessionResultSyncState.Failed"
    }
```

[本图展示 `SessionResultSyncState` 语义流转，不绑定单一函数]

**章节来源**
- [packages/protocol/src/local.ts:7-200](file://packages/protocol/src/local.ts#L7-L200)
- [packages/protocol/src/local.ts:202-399](file://packages/protocol/src/local.ts#L202-L399)
- [packages/protocol/src/local.ts:840-1010](file://packages/protocol/src/local.ts#L840-L1010)

## 消息、流式与回溯相关类型

### 流式帧与错误体

`SessionStreamFrameView` 是流式响应的最小骨架：游标、原始 event JSON、结构化 data JSON、消息动作增量。生产代码通常优先使用 `dataJson`，`eventJson` 用于回退或调试。

`SessionStreamErrorBody` 把服务端 SSE 级错误拆成 `sseErrorCode`、RPC `code`、字符串键、用户消息与可选详情。消费端若只拿到 `message` 而忽略 `key`，可能丢失错误分类能力。

| 字段 | 类型 | 是否可选 | 含义 |
|---|---|---:|---|
| `cursor` | `string` | 是 | 下次拉取游标 |
| `eventJson` | `string` | 是 | 完整事件原文 |
| `dataJson` | `string` | 是 | 结构化载荷 |
| `messageActionDeltas` | `SessionMessageActionDeltaView[]` | 是 | 消息动作增量 |
| `sseErrorCode` | `number` | 否 | SSE 层错误码 |
| `code` | `number` | 否 | 业务错误码 |
| `key` | `string` | 否 | 错误分类键 |
| `message` | `string` | 否 | 用户可读消息 |
| `detail` | `string` | 是 | 技术详情 |

### 分页与折叠视图

`GetMessagesInput` 支持按 `id`、可选 `limit`、时间游标 `before`、`source` 过滤、仅系统事件、工具结果字节截断以及是否附带附件读链接。`GetMessagesResult` 返回消息列表、下一页游标、最近消息 ID、是否有更多、待办摘要 JSON、折叠视图与会话轮次结果。

`QueryCollapseView` 提供 `queryKey`、当前轮次 ID、强制展开标志与处理起止时间，用于 UI 将多轮搜索结果收拢成单个可展开单元。

### 消息与用量视图

`SessionMessageView` 承载消息 ID、内容、时间戳、角色、思考内容、思考耗时、结束原因、工具调用、附件、使用量、来源、类别、原始 JSON、通信元信息、源消息 ID、轮次 ID、查询键、消息操作能力、分叉来源、记忆引用与上下文用量。它是一个高度可选的快照视图，适合缓存与渲染。

`SessionToolCallView` 以字符串形式保存参数与结果；调用身份则由 `PluginCapabilityProvenance` 补充。

`SessionMessageUsageView` 记录总 token、上下文窗口、输入 token、输出 token、缓存读与写。

| 视图 | 关键字段 | 是否可选 | 备注 |
|---|---|---:|---|
| `SessionMessageView` | `msgId`、`content`、`timestamp` | `msgId`/`timestamp` 必填 | 其余字段多为可选 |
| `SessionToolCallView` | `toolName`、`toolCallId` | `toolCallArgs`、`toolCallResultData` 等为可选 | 参数与结果为 JSON 字符串 |
| `SessionMessageUsageView` | 各 token 字段 | 全可选 | 可能只有总数 |
| `SessionMessageContextUsageView` | `contextWindowTokens`、`usedTokens` | 组件数组可选 | 解释 token 构成 |

### 回溯与差集

| 输入/结果 | 关键输入 | 关键输出 | 行为要点 |
|---|---|---|---|
| `EditSessionMessageInput` | `id`、`userMessageId`、`clientRequestId`、`content` | — | 可选带附件和 `rewindTurnDiff` |
| `EditSessionMessageResult` | — | `rewound`、`turnId`、`displayRevision`、`historyRevision`、`deletedMessageIds` | 编辑可能触发回溯 |
| `RewindSessionInput` | `id`、`userMessageId`、`clientRequestId` | — | `rewindTurnDiff` 决定是否回滚本轮变更 |
| `RewindSessionResult` | — | `rewound`、版本号、删除消息 ID、轮次差结果 | 成功与否需同时检查布尔与差结果 |
| `GetSessionRewindPreviewInput` | `id`、`userMessageId` | — | 预览即将回滚的变更 |
| `GetSessionRewindPreviewResult` | — | `turns` | 每个轮次含文件列表与跳过标志 |
| `GetTurnDiffInput` | `id`、可选 `assistantMessageId` | — | 按轮次或消息查看差异 |
| `GetTurnDiffResult` | — | 文件差异、状态、撤销/重做能力 | 同 `RewindSessionResult` 的差异维度 |

```mermaid
flowchart TD
    Start["发起编辑或回溯"] --> CheckInput["校验 id 与 userMessageId"]
    CheckInput --> HasAttachments{"是否携带附件？"}
    HasAttachments -->|是| Attach["附加 AttachmentInput"]
    HasAttachments -->|否| SendRequest["提交本地协议请求"]
    Attach --> SendRequest
    SendRequest --> RewindDecision{"是否需要回滚轮次差异？"}
    RewindDecision -->|是| RunRewind["执行 RewindSession 或 EditSessionMessage"]
    RewindDecision -->|否| DirectUpdate["直接更新消息"]
    RunRewind --> UpdateVersions["写入 displayRevision 与 historyRevision"]
    DirectUpdate --> UpdateVersions
    UpdateVersions --> ReturnResult["返回 rewound、turnId 与删除消息 ID"]
```

[本图为基于 local.ts 接口的通用处理思路，不绑定单一实现]

**章节来源**
- [packages/protocol/src/local.ts:400-472](file://packages/protocol/src/local.ts#L400-L472)
- [packages/protocol/src/local.ts:512-760](file://packages/protocol/src/local.ts#L512-L760)
- [packages/protocol/src/local.ts:940-1010](file://packages/protocol/src/local.ts#L940-L1010)

## 会话与队列 CRUD 接口输入输出

### 会话创建、更新与删除

| 接口 | 输入关键字段 | 输入是否可选 | 输出关键字段 | 调用语义 |
|---|---|---|---|---|
| `CreateSession` | `name`、`workspaceDir`、`parentSessionId`、`title`、`visibility`、`purpose`、`teamModeOff`、`model`、`runLocation`、`appMode`、`projectId`、`sessionKind`、`expectedAgentInstanceId` | `name` 必填 | `agentName`、`sessionId`、`session` | 创建一个新会话，可同时指定运行位置、模型与可见性 |
| `UpdateSession` | `id`、`title`、`memoryPolicy`、`projectId` | `id` 必填 | `session` | 修改会话元数据、记忆策略或所属项目 |
| `DeleteSession` | `id` | `id` 必填 | `success` | 删除会话 |
| `ArchiveSession` | `id`、`archived` | `id` 必填 | `success` | 切换会话归档状态 |
| `CompressSession` | `id`、`archived` | `id` 必填 | `success` | 压缩会话，通常同时影响存储与归档 |

`CreateSessionResult` 允许只返回 `agentName` 或 `sessionId`，这是典型的宽松响应设计；上层应优先检查更具体的结果字段，再回退到 `session` 视图。

### 会话复用、分叉与回溯

| 接口 | 输入关键字段 | 输出关键字段 | 调用语义 |
|---|---|---|---|
| `ResumeSession` | `id`、`afterMsgId`、`afterCursor`、`drainQueued`、`continuePausedQueue`、`includeAttachmentReadUrls` | — | 从某消息之后继续消费历史或排队消息 |
| `InspectTurnContinuation` | `id` | `state` | 查询当前轮次是否可继续 |
| `ContinueTurn` | `id` | — | 继续当前轮次 |
| `ForkSession` | `id`、`assistantMessageId`、`clientRequestId`、`title`、`useSuggestedTitle`、`createIsolatedWorktree` | `session`、`forkOriginMessageId`、`displayRevision`、`historyRevision` | 根据助手消息分出新会话，可选择隔离工作树 |
| `RewindSession` | `id`、`userMessageId`、`clientRequestId`、`rewindTurnDiff` | `rewound`、版本信息与 `turnDiffRewind` | 基于用户消息回溯并可选择回滚轮次内的文件变更 |
| `SteerSession` | `id`、`queueItemId` | `success`、`queueItemId`、`turnId` | 把控制切到某个队列条目 |

`InspectTurnContinuationResult.state` 使用 `TurnContinuationState`；`SteerSessionResult` 同时返回队列条目 ID 与新 `turnId`，可用于停止旧轮次并进入新的执行轨道。

### 队列消息

| 接口 | 输入关键字段 | 输出关键字段 | 调用语义 |
|---|---|---|---|
| `ListQueueMessages` | `id` | `items`、`paused`、`pendingCount` | 列出队列中的排队消息 |
| `GetQueueItem` | `id`、`itemId` | `item` | 获取单个排队条目 |
| `EnqueueMessage` | `id`、`content`、`model`、`attachments`、`clientRequestId`、`expiresAt`、`reviewRequest`、`clientIntent` | `itemId`、`status`、`position` | 追加排队消息 |
| `UpdateQueueItem` | `id`、`itemId`、`content`、`model`、`attachments`、`expiresAt` | `item` | 修改排队内容或过期时间 |
| `ReorderQueue` | `id`、`itemIds` | `items` | 调整队列顺序 |
| `DeleteQueueItem` | `id`、`itemId` | `item` | 删除队列条目 |

`QueuedMessageItemView` 把队列条目的状态、来源、内容、附件、模型信息、时间线及可选评审请求组织在一起。

### 会话活动、用量与快照

`GetSessionActivityInput.id` 取得 `SessionActivityState`、活动项列表、会话数、是否截断与查询时间。每条 `SessionActivityItem` 提供 `kind`、`sessionId`、可选 `refId`、`status`、`detail`、`atMs`。

`GetSessionUsageInput` 支持时间范围 `fromMs`/`toMs`；`GetSessionUsageResult` 汇总为 `SessionTokenUsageSummaryView`，并提供逐行 `SessionTokenUsageRowView`。

| 汇总字段 | 类型 | 是否可选 | 含义 |
|---|---|---:|---|
| `inputTokens` | `number` | 是 | 输入 token |
| `outputTokens` | `number` | 是 | 输出 token |
| `reasoningTokens` | `number` | 是 | 推理 token |
| `cacheReadTokens` | `number` | 是 | 缓存读 token |
| `cacheWriteTokens` | `number` | 是 | 缓存写 token |
| `totalTokens` | `number` | 是 | 总 token |
| `costUsd` | `number` | 是 | 美元成本 |
| `turns` | `number` | 是 | 轮次数量 |

行视图增加 `id`、`sessionId`、`agentName`、`frameworkType`、`turnId`、`model`、`ts` 以及原始 JSON。

**章节来源**
- [packages/protocol/src/local.ts:473-760](file://packages/protocol/src/local.ts#L473-L760)
- [packages/protocol/src/local.ts:840-1010](file://packages/protocol/src/local.ts#L840-L1010)
- [packages/protocol/src/local.ts:1010-1146](file://packages/protocol/src/local.ts#L1010-L1146)
- [packages/protocol/src/local.ts:1146-1400](file://packages/protocol/src/local.ts#L1146-L1400)

## 使用量、诊断与工作区能力

### 会话诊断与模型信息

| 视图 | 字段 | 类型 | 是否可选 | 用途 |
|---|---|---|---:|---|
| `SessionStatusInfoView` | `statusType` | `SessionStatusView` | 是 | 空闲、启动、错误或中止 |
| `SessionStatusInfoView` | `message` | `string` | 是 | 用户可见消息 |
| `SessionStatusInfoView` | `errorCode` | `number` | 是 | 数字错误码 |
| `SessionStatusInfoView` | `errorSource` | `string` | 是 | 错误来源 |
| `SessionStatusInfoView` | `errorDetail` | `string` | 是 | 详细错误 |
| `SessionStatusInfoView` | `errorProviderId` | `string` | 是 | 提供商 ID |
| `ModelInfoView` | `providerId`、`modelId`、`variant`、`displayName` | `string` | 是 | 模型标识 |
| `ModelInfoView` | `contextLimit` | `number` | 是 | 上下文上限 |
| `ModelInfoView` | `thinking` | `ModelThinkingInput` | 是 | 模型级思考能力 |
| `ModelThinkingConfigView` | `mode`、`defaultValue` | `string` | 是 | 思考模式默认值 |
| `SessionAdvisorView` | `enabled`、`providerId`、`modelId`、`thinking`、`contextLimit` | 见上 | `enabled` 必填 | 会话顾问能力 |

### 运行位置

`RunLocationInput` 接收 `mode`、`worktreeDir`、`branch`、`newWorktreeBranch`、`newWorktreeBase`，供创建或恢复会话时决定工作副本。`RunLocationView` 则返回已解析的模式、目录、分支、父仓库目录与创建时间。

### 记忆策略

`SessionMemoryPolicyInput` 的 `recallEnabled` 与 `writeEnabled` 可关闭或开启记忆读写。`SessionMemoryPolicyView` 在此基础上增加 `recallLocked`、`recallLockedAtMs`，提示 UI 记忆召回是否已被锁定。

### 会话特性

`SessionFeatures` 用布尔开关暴露 `backgroundTasks`、`manualCompaction`、`sessionUsage`、`questionnaireContextImages`。消费方不应假设这些能力始终存在，也不应直接调用未启用的能力。

**章节来源**
- [packages/protocol/src/local.ts:790-839](file://packages/protocol/src/local.ts#L790-L839)
- [packages/protocol/src/local.ts:840-939](file://packages/protocol/src/local.ts#L840-L939)

## 插件、工作区与技能能力

### 安装与能力枚举

| 枚举名 | 字段 | 数值 | 可选性 | 含义 |
|---|---|---:|---|---|
| `InstalledPluginSource` | `OFFICIAL` | `1` | 否 | 官方来源 |
| `InstalledPluginSource` | `LOCAL` | `2` | 否 | 本地来源 |
| `PluginCapabilityType` | `APP` | `1` | 否 | 应用 |
| `PluginCapabilityType` | `MCP` | `2` | 否 | MCP 服务 |
| `PluginCapabilityType` | `SKILL` | `3` | 否 | 技能 |
| `PluginInstallationPolicy` | `USER_MANAGED` | `1` | 否 | 用户管理 |
| `PluginInstallationPolicy` | `DEFAULT_INSTALLED_UNREMOVABLE` | `2` | 否 | 默认安装且不可移除 |

`InstalledPluginSummary` 与 `PluginMarketplaceSummary` 共同描述已安装插件与市场插件；两者均包含 `capabilities`、`source`、`enabled`、`category`、`installationPolicy`、`marketplace`、`nameOwner`、`unavailableReason` 等元数据。能力摘要支持 `appCount`、`mcpServerCount`、`skillCount`、`hookCount`、`agentCount`。

### 技能与市场能力

| 枚举名 | 字段 | 数值 | 可选性 | 含义 |
|---|---|---:|---|---|
| `SkillScope` | `AGENT` | `1` | 否 | 仅 Agent 可用 |
| `SkillScope` | `GLOBAL` | `2` | 否 | 全局可用 |
| `SkillSourceType` | `MINIMAX_OFFICIAL` | `1` | 否 | Minimax 官方 |
| `SkillSourceType` | `USER_CONTRIBUTION` | `2` | 否 | 用户贡献 |
| `SkillSortType` | `USE_COUNT` | `1` | 否 | 按使用量排序 |
| `SkillSortType` | `CREATE_TIME_ASC` | `2` | 否 | 按创建时间升序 |
| `SkillSortType` | `CREATE_TIME_DESC` | `3` | 否 | 按创建时间降序 |

`MarketplaceCategory` 覆盖 `OTHER`、办公、工作室、设计与站点、代码、商业、销售、生产力、工具、科学与医疗、教育等分类。`SkillHubItem` 与 `SkillFileInfo` 把技能的公开摘要、内容、来源、作者、使用次数、时间与分类组合起来，便于市场浏览与本地技能管理。

### 插件导入与 GitHub 预览

`GithubPluginSource` 以仓库 URL、commit SHA 与可选子路径唯一确定一个 GitHub 插件位置。`PreviewGithubPluginResult` 除源码与预览插件外，还提供 `diagnostics`、`packageSizeBytes` 与 `canImport`，使导入前校验成为前置决策的一部分。`PluginImportDiagnostic` 把诊断降级为 `code`、可选 `capability`、`name`，从而允许部分能力缺失而不阻断整个导入流程。

### 已安装与启用插件清单

| 接口 | 输入关键字段 | 输出关键字段 | 行为 |
|---|---|---|---|
| `ListMarketplacePlugins` | `cursor`、`limit`、`keyword`、`category`、`skillCursor`、`skillLimit`、`source`、`skillSourceType`、`skillSortType` | `plugins`、`nextCursor`、`hasMore`、技能分页、`pluginTotal`、`cursorResetRequired` | 混合搜索市场插件与技能 |
| `GetMarketplacePlugin` | `pluginName`、`source` | `plugin` | 获取市场插件详情、应用、MCP、技能与示例查询 |
| `ListInstalledPlugins` | `cursor`、`limit`、`keyword` | `plugins`、`nextCursor`、`hasMore` | 列出本地已安装插件 |
| `ListEnabledPlugins` | 无 | `plugins` | 只返回启用的插件摘要 |
| `MutatePlugin` | `pluginName`、`source` | `source`、`installExists`、`enabled`、`package`、`installationPolicy` | 安装、卸载或启用/禁用插件 |

**章节来源**
- [packages/protocol/src/local.ts:111-189](file://packages/protocol/src/local.ts#L111-L189)
- [packages/protocol/src/local.ts:1147-1400](file://packages/protocol/src/local.ts#L1147-L1400)

## 运行时进程内配置与事件

### 核心事件常量

| 名称 | 值 | 用途 |
|---|---|---|
| `RUNTIME_EVENT_SCHEMA` | `archon.runtime.event.v1` | 事件协议版本标识 |
| `CRON_REQUEST_SOURCE_HEADER` | `X-Mavis-Cron-Request-Source` | Cron 请求来源头常量 |

### 进程内配置模型

`IPluginRef` 以 `name`、`version`、`data_oss_key`、`archive_sha256`、`content_digest` 表达插件分发身份；可选图标分别支持浅色与深色主题。

`IModelRef` 描述模型引用，包含提供商、模型 ID、可选的思考等级、基础地址、API Key、能力、上下文窗口、最大 token、API 入口、npm 包、思考关闭行为、思考开销与预算。其中 `context_window`、`max_tokens`、`api`、`npm` 等均可能以数字或字符串传输。

`IToolConfig` 把 `HostToolCapability` 与可选启用开关、权限策略、连接器工具配置关联。`HostToolCapability` 列举 shell、Mavis base、文件、内存、Web、其他、Base、Connector 等工具类别。

`ISkillRef`、`ISkillUsage`、`IHookRef`、`IMemoryPolicy`、`IMemoryTopicFile`、`ITeamConfig`、`ISubagentTypeConfig`、`ISystemReminderFrequency`、`ISystemReminderThresholds`、`ISystemReminderEntry`、`IEvalCaptureConfig` 一起组成 `IAgentConfig`。`IAgentConfig` 又包含 `system_prompt`、`model`、`tools`、`skills`、`hooks`、`permission_policy`、`team`、`title`、`description`、`memories`、`persona`、`display_name`、`timezone`、`locale`、`agent_id`、`system_reminders`、`subagent_types`、`creation_source`、`eval_capture`、`background_task_enabled`、`plugins`、`tool_list_authoritative`、`agent_role`、`project_name`、`ptc_enabled`、`skill_usage`、`ask_user_policy`。

| 字段分组 | 代表性字段 | 是否必填 | 说明 |
|---|---|---|---|
| 基本身份信息 | `name`、`description`、`model`、`system_prompt` | 是 | 必填字段构成 Agent 基本轮廓 |
| 工具与技能 | `tools`、`skills`、`hooks` | `tools`、`skills` 必填 | 决定 Agent 能做什么、使用哪些技能 |
| 权限与团队 | `permission_policy`、`team` | 否 | 控制能力访问策略 |
| 显示与区域 | `title`、`display_name`、`timezone`、`locale` | 否 | 面向人类界面 |
| 系统与提醒 | `system_reminders`、`eval_capture` | 否 | 控制系统提示、采集与后台任务 |
| 插件 | `plugins` | 否 | 进程内 Agent 配置的插件挂载点 |

### 运行时事件模型

| 接口 | 关键属性 | 是否可选 | 含义 |
|---|---|---|---|
| `IRuntimeEvent` | `schema`、`event_id`、`session_id`、`type`、`payload` | `turn_id`、`runtime_seq` 可选 | 事件顶层包裹 |
| `IRuntimeEventPayload` | `stream_resp`、`actions`、`status`、`stop_reason`、`usage`、`error`、`trace`、`body_json` 等 | 多数可选 | 单一事件的可扩展负载 |
| `IRuntimeAction` | `action_id`、`action_type`、`tool_call_id`、`presentation_json` | 后两个可选 | 需要宿主采取行动的事件 |
| `IRuntimeStopReason` | `type`、`action_ids`、`message` | 后两个可选 | 轮次停下来的原因分类 |
| `IRuntimeUsage` | `input_tokens`、`output_tokens`、`total_tokens`、`context_window`、`cache_read`、`cache_write`、`thinking_duration_ms`、`cost` | 全部可选 | Token 与时长统计 |
| `IProtocolError` | `code`、`message`、`details` | `details` 可选 | 标准错误结构 |
| `IAttachment` | `file_oss_key`、`file_url`、`kind`、`mime_type`、`file_name` | 全部可选 | 运行时附件 |

### 事件状态与类型

| 枚举名 | 字段 | 数值 | 含义 |
|---|---|---:|---|
| `RuntimeEventType` | `STREAM_RESP` | `1` | 流式响应 |
| `RuntimeEventType` | `ACTION_REQUIRED` | `2` | 需要行动 |
| `RuntimeEventType` | `SESSION_STATUS` | `3` | 会话状态变化 |
| `RuntimeEventType` | `TURN_TERMINAL` | `4` | 轮次终态 |
| `RuntimeEventType` | `DEBUG_TRACE` | `5` | 调试追踪 |
| `RuntimeEventType` | `MESSAGE_PERSISTED` | `6` | 消息已持久化 |
| `RuntimeEventStatus` | `RUNNING` | `1` | 运行中 |
| `RuntimeEventStatus` | `WAITING_ACTION` | `2` | 等待行动 |
| `RuntimeEventStatus` | `IDLE` | `3` | 闲置 |
| `RuntimeEventStatus` | `FAILED` | `4` | 失败 |
| `RuntimeEventStatus` | `ABORTED` | `5` | 已中止 |
| `RuntimeEventStatus` | `COMPLETED` | `6` | 已完成 |
| `RuntimeStopReasonType` | `END_TURN` | `1` | 正常结束本轮 |
| `RuntimeStopReasonType` | `REQUIRES_ACTION` | `2` | 需要外部行动 |
| `RuntimeStopReasonType` | `ERROR` | `3` | 出错结束 |
| `RuntimeStopReasonType` | `ABORT` | `4` | 中断结束 |
| `RuntimeDebugTraceLevel` | `DEBUG` | `1` | 调试日志 |
| `RuntimeDebugTraceLevel` | `INFO` | `2` | 信息日志 |
| `RuntimeDebugTraceLevel` | `WARN` | `3` | 警告 |
| `RuntimeDebugTraceLevel` | `ERROR` | `4` | 错误 |

### 能力与控制枚举

| 枚举名 | 字段 | 数值 | 含义 |
|---|---|---:|---|
| `PermissionPolicyType` | `ALWAYS_ALLOW` | `1` | 始终允许 |
| `PermissionPolicyType` | `ALWAYS_ASK` | `2` | 始终询问 |
| `PermissionPolicyType` | `DENY` | `3` | 拒绝 |
| `ThinkingLevel` | `OFF` | `1` | 关闭 |
| `ThinkingLevel` | `MINIMAL` | `2` | 极低 |
| `ThinkingLevel` | `LOW` | `3` | 低 |
| `ThinkingLevel` | `MEDIUM` | `4` | 中 |
| `ThinkingLevel` | `HIGH` | `5` | 高 |
| `ThinkingLevel` | `XHIGH` | `6` | 极高 |
| `ThinkingMode` | `SWITCHABLE` | `1` | 可切换 |
| `ThinkingMode` | `FORCED_ON` | `2` | 强制开启 |
| `HookEvent` | `SESSION_START`、`SESSION_END`、`USER_PROMPT_SUBMIT`、`PRE_TOOL_USE`、`POST_TOOL_USE`、`MESSAGE_COMPLETE`、`STREAM_CHUNK`、`STREAM_CHUNK_THRESHOLD` | `1`~`8` | Hook 钩子事件 |
| `HookType` | `SCRIPT`、`PROMPT` | `1`、`2` | Hook 实现形态 |
| `MemoryScope` | `USER`、`AGENT`、`SESSION_LEGACY` | `1`~`3` | 记忆作用域 |
| `AttachmentKind` | `FILE`、`IMAGE`、`VIDEO`、`AUDIO` | `0`~`3` | 附件类型 |
| `RuntimeActionType` | `PERMISSION`、`USER_QUESTION` | `1`、`2` | 运行时动作类型 |
| `AgentToolMode` | `OMIT`、`INLINE`、`TOOL_SEARCH` | `1`~`3` | Agent 侧工具暴露方式 |
| `SystemReminderFrequencyType` | `FIRST_TURN_ONLY`、`EVERY_TURN`、`TURN_BACKOFF`、`COOLDOWN`、`ONE_SHOT` | `1`~`5` | 系统提醒频率 |

```mermaid
sequenceDiagram
    participant Runtime as "本地 Agent 运行时"
    participant Bridge as "事件桥或消费端"
    participant Viewer as "会话视图层"

    Runtime->>Bridge: "发送 IRuntimeEvent"
    Bridge->>Bridge: "解析 schema、session_id、type、payload"
    alt "流式响应"
        Bridge->>Viewer: "传递 stream_resp 或 usage"
        Viewer-->>Bridge: "继续消费后续事件"
    else "需要行动"
        Bridge->>Runtime: "根据 action_type 构造 PermissionReply 或 QuestionnaireReply"
    else "轮次结束"
        Bridge->>Viewer: "上报 stop_reason 与 final usage"
    end
```

[本图反映 runtime.ts 事件结构的消费流程，不是网络协议时序]

**章节来源**
- [packages/protocol/src/runtime.ts:1-200](file://packages/protocol/src/runtime.ts#L1-L200)
- [packages/protocol/src/runtime.ts:201-417](file://packages/protocol/src/runtime.ts#L201-L417)

## 错误码契约

`ProtocolErrorCode` 不仅用于网络错误，也被事件层的 `IProtocolError.code` 使用。它是本项目中最敏感的一批数字常量之一，因为旧的 session replay、监控指标和客户端容错分支都可能依赖其数值。

| 常量 | 数值 | 是否保留 | 含义 |
|---|---:|---|---|
| `INVALID_REQUEST` | `1` | 是 | 请求格式或参数无效 |
| `NOT_FOUND` | `2` | 是 | 资源不存在 |
| `PERMISSION_DENIED` | `3` | 是 | 没有权限 |
| `CONFLICT` | `4` | 是 | 资源冲突 |
| `TIMEOUT` | `5` | 是 | 超时 |
| `ABORTED` | `6` | 是 | 请求被中止 |
| `RUNTIME_UNAVAILABLE` | `7` | 是 | 运行时不可用 |
| `INTERNAL` | `8` | 是 | 内部错误 |
| `USAGE_LIMIT_EXCEEDED` | `42212` | 是 | 用量配额超限 |
| `INTERNAL_ERROR` | `50001` | 是 | 内部错误 |
| `LLM_CREDITS_EXHAUSTED` | `50110` | 是 | LLM 额度耗尽 |
| `LLM_RATE_LIMITED` | `50111` | 是 | LLM 限流 |
| `LLM_AUTH_ERROR` | `50112` | 是 | LLM 认证错误 |
| `LLM_UPSTREAM_ERROR` | `50113` | 是 | LLM 上游错误 |
| `LLM_MIGRATION_ERROR` | `50114` | 是 | LLM 迁移错误 |
| `SAFETY_UNAVAILABLE` | `50200` | 是 | 安全服务不可用 |
| `SAFETY_SENSITIVE` | `50201` | 是 | 内容涉及安全策略 |
| `CORRUPTED_THINKING` | `60001` | 是 | 思考内容损坏 |

新增错误码应使用尚未使用的编号区间，并在变更清单中声明用途。禁止为了对齐其它模块而重排现有枚举值。对数字错误的判断应使用严格相等，而不是把错误码转成宽类型进行比较，以避免不同模块的错误码碰撞产生误判。

**章节来源**
- [packages/protocol/src/runtime.ts:19-39](file://packages/protocol/src/runtime.ts#L19-L39)

## 调用语义与最小示例

### CreateSession 的端到端语义

创建会话的典型顺序如下：

1. 构造 `CreateSessionInput.name`，它是必填字段。
2. 按需填写 `workspaceDir`、`title`、`visibility`、`purpose`、`teamModeOff`、`sessionKind`、`projectId`、`expectedAgentInstanceId`。
3. 如需指定模型，填写 `ModelSelectionInput.providerId`、`modelId`、`variant`、`reasoning`、`thinking`、`contextLimit`、`contextWindow`、`maxOutputTokens`。
4. 如需在工作副本中运行，填写 `RunLocationInput.mode`、`worktreeDir`、`branch`、`newWorktreeBranch`、`newWorktreeBase`。
5. 收到 `CreateSessionResult` 后优先检查 `session.sessionId`；若为空，再回退到 `sessionId` 与 `agentName`。

```mermaid
sequenceDiagram
    participant Client as "调用方"
    participant Protocol as "@mavis/protocol/local"
    participant Runtime as "本地运行时"

    Client->>Protocol: "构造 CreateSessionInput"
    Client->>Runtime: "传入 name、runLocation、model 等字段"
    Runtime-->>Client: "返回 CreateSessionResult"
    Client->>Client: "校验 sessionId、agentName、session"
    Client->>Client: "建立后续 ResumeSession 或 GetMessages 请求"
```

[本图为 CreateSession 的调用流程示意，不表示底层网络细节]

#### CreateSession 输入输出表

| 阶段 | 字段 | 类型 | 是否必填 | 示例含义 |
|---|---|---|---|---|
| 输入 | `name` | `string` | 是 | 会话名称，例如 `coding-workspace-session` |
| 输入 | `title` | `string` | 是 | 显示标题，例如 `重构 API 路由` |
| 输入 | `workspaceDir` | `string` | 是 | 本地工作目录 |
| 输入 | `runLocation` | `RunLocationInput` | 是 | `worktreeDir` 指向临时分支 |
| 输入 | `model` | `ModelSelectionInput` | 是 | 指定 provider、modelId、contextWindow |
| 输入 | `sessionKind` | `SessionKind` | 是 | 例如 `Conversation` 或 `Task` |
| 输出 | `agentName` | `string` | 是 | 分配的 Agent 名称 |
| 输出 | `sessionId` | `string` | 是 | 可直接用于后续操作的会话 ID |
| 输出 | `session` | `SessionInfoView` | 是 | 完整会话视图，建议在此检查 status、model、features |

### InspectTurnContinuation → ContinueTurn

当会话处于 `Running` 或 `WaitingForUser` 时，先调用 `InspectTurnContinuation`，判断其返回的 `TurnContinuationState`：

- `Unavailable` 不能继续。
- `Available` 可以安全调用 `ContinueTurn`。
- `Running` 应等待事件通知后再调用。
- `WaitingForUser` 应先处理权限、问卷或 `RuntimeAction`，再决定继续。

### ResumeSession 与分页

`ResumeSession` 的 `afterMsgId` 与 `afterCursor` 二选一即可配合 `GetMessagesInput.before` 实现稳定游标翻页。`drainQueued` 会尝试消费积压队列；`continuePausedQueue` 可继续此前暂停的队列。`includeAttachmentReadUrls` 控制是否附加附件读取地址。

### EnqueueMessage

`EnqueueMessageInput.id` 指明目标会话，`content`、`model`、`attachments`、`clientRequestId`、`expiresAt`、`reviewRequest`、`clientIntent` 均为可选。`EnqueueMessageResult.position` 可用于进度展示，而 `status` 必须被视为运行时状态，而不是最终状态。

**章节来源**
- [packages/protocol/src/local.ts:1010-1075](file://packages/protocol/src/local.ts#L1010-L1075)
- [packages/protocol/src/local.ts:1146-1230](file://packages/protocol/src/local.ts#L1146-L1230)
- [packages/protocol/src/local.ts:1230-1280](file://packages/protocol/src/local.ts#L1230-L1280)

## 反序列化陷阱

### Unix 毫秒时间戳

模块注释明确说明时间戳使用 Unix 毫秒。消费方不应把 `timestamp`、`createdAt`、`updatedAt`、`lastActiveAtMs`、`processingStartedAtMs`、`expiredAt` 当作秒、ISO 字符串或 `Date` 对象。前端显示时应进行单位换算，后端比较时应保留毫秒精度。

### 字符串化的数字

以下字段在多个位置声明为 `number | string`：

| 位置 | 字段 | 为什么是 number \| string | 消费建议 |
|---|---|---|---|
| `runtime.ts` | `IModelCapabilities.max_image_bytes_inline`、`max_video_bytes_inline`、`max_request_body_bytes`、`max_images_per_request`、`max_video_bytes_files_api` | 历史模型配置可能来自外部 JSON | 解码时使用宽容转换，再归一化为数字 |
| `runtime.ts` | `IModelRef.context_window`、`max_tokens` | 模型目录可能以字符串下发 | 不要使用 `typeof === 'number'` 直接丢弃 |
| `runtime.ts` | `ISkillUsage.use_count`、`last_used_at_ms` | 历史技能计数可能由远端写入 | 比较时使用数值比较，不允许 NaN |
| `runtime.ts` | `IRuntimeUsage.input_tokens`、`output_tokens`、`total_tokens`、`context_window`、`cache_read`、`cache_write` | 不同 Provider 返回粒度不一致 | 累计前做类型转换 |
| `runtime.ts` | `IRuntimeEvent.runtime_seq` | 流事件序号可能串化 | 作为排序键时需确保稳定 |
| `local.ts` | `SessionMessageUsageView`、`SessionTokenUsageSummaryView`、`SessionTokenUsageRowView` 中各类 token 与 cost | 不同版本返回字段可能为空 | 对空值使用零值兜底 |
| `local.ts` | `GetMessagesInput.toolResultInlineBytes`、`ListSessionFilesInput.limit` | 分页与裁剪参数 | 超过运行时上限时应自动收敛 |
| `local.ts` | `SessionResultSyncView.updatedAt`、`Timestamp` 类字段 | UI 显示与冷却计算 | 防止未来服务器切换到秒级时间戳 |
| `local.ts` | `SessionMemoryPolicyView.recallLockedAtMs` | 锁时间戳 | 用于判断锁定是否为陈旧状态 |

### 宽容解析策略

1. **JSON 外层失败**：捕获解析异常，记录原始 `eventJson`、`dataJson` 或 `rawJson`，不要把崩溃扩散到渲染路径。
2. **字段缺失**：对所有可选字段使用空值合并；不要因 `message.content` 不存在而阻止整条消息显示。
3. **数字字符串**：使用安全的数值转换；转换失败时降级为 null，不要在界面上显示 `NaN`。
4. **未知枚举值**：`SessionStatusView`、`RuntimeEventType`、`ProtocolErrorCode` 可能因版本漂移出现新数值。比较语句应包含未知分支，不能假设为封闭集合。
5. **大体积 JSON**：`originJson`、`rawJson`、`communicationInfosJson`、`todosJson`、`body_json` 可能很大。UI 应在必要时懒加载，日志应有长度上限。
6. **附件预览 URL**：`AttachmentView.previewUrl`、`cloud.url`、`LocalAttachmentRef.dataUrl` 可能为空或失效，不应把它们视为有效下载通道。
7. **幂等请求**：`CreateSession`、`ForkSession`、`RewindSession`、`EditSessionMessage`、`EnqueueMessage` 都应携带 `clientRequestId`，以便网络重试不会产生副作用。

### JSON 解析与错误归类

`SessionStreamErrorBody` 与 `IProtocolError` 分别承担流级错误与协议级错误。流错误有 `key` 与 `message`，协议错误有 `code` 与可选 `details`。如果只展示 `message`，用户无法区分鉴权失败、限流、额度耗尽或上游故障；消费方应按 `IProtocolError.code` 走统一的错误路由。

```mermaid
flowchart TD
    Raw["原始事件文本"] --> Parse{"JSON 能否解析？"}
    Parse -->|否| LogFallback["记录 rawJson/eventJson<br/>展示兜底文本"]
    Parse -->|是| Normalize["归一化数字与时间字段"]
    Normalize --> FieldCheck{"关键字段是否存在？"}
    FieldCheck -->|否| Partial["按可选字段填充空值"]
    FieldCheck -->|是| EnumMap["映射事件状态与错误码"]
    EnumMap --> Route["按 code 与 key 分流"]
    Route --> Display["渲染流、行动、用量或错误"]
    LogFallback --> Display
    Partial --> Display
```

[本图为数据解析与容错流程图，不绑定具体源码实现]

**章节来源**
- [packages/protocol/src/local.ts:1-6](file://packages/protocol/src/local.ts#L1-L6)
- [packages/protocol/src/runtime.ts:181-204](file://packages/protocol/src/runtime.ts#L181-L204)
- [packages/protocol/src/runtime.ts:352-362](file://packages/protocol/src/runtime.ts#L352-L362)
- [packages/protocol/src/local.ts:400-472](file://packages/protocol/src/local.ts#L400-L472)

## 消费者模型与兼容性约束

### 如何消费这套契约

| 消费者 | 主要依赖 | 使用方式 |
|---|---|---|
| TUI | `@mavis/protocol/local`、`@mavis/protocol/runtime` | 渲染会话列表、消息、队列、插件、问卷、权限与状态 |
| CLI | `@mavis/protocol/local` | 构建命令输入，并以 JSON 或结构化对象消费结果 |
| Headless executor | `@mavis/protocol/local` | 自动化创建会话、排队消息、继续轮次与读取消息 |
| SDK | `@mavis/protocol` 或 `@mavis/protocol/runtime` | 持有 `IRuntimeEvent`、`IProtocolError`、`IRuntimeUsage` 等运行时契约 |
| Python SDK | 对应 `_protocol.py` 与 `types.py` | 应保持字段命名与数值与 TS 契约一致 |

### 向后兼容规则

1. **数值枚举不可重排**。即使 `local.ts` 中多数枚举是对象加类型，其字段值仍具有“持久化枚举值”的含义，尤其是 `SessionStatusView`、`SessionInteractionModeView`、`SessionKind`、`SessionTypeView`、`DriveNodeType`、`DriveNodeSource`、`PluginInstallationPolicy`、`InstalledPluginSource`、`PluginCapabilityType`、`SkillScope`、`SkillSourceType`、`SkillSortType`、`MarketplaceCategory`、`AgentCreationSource`、`ScheduleKind`、`PermissionReply`、`QuestionnaireSelectionMode`、`QuestionnairePurpose`、`QuestionnaireStatus` 以及 `runtime.ts` 中的全部 `enum`。
2. 新增值时应放末尾，不得插入已有值之前。
3. 已有值只能改名，不能改值。
4. 删除字段应标注为可选并保留解析分支，直到客户端普遍升级。
5. 新增字段一律可选，不应导致旧客户端解析失败。
6. 字符串字面量枚举，如 `McodeContextMode`，必须同时维护枚举数组与类型推导，否则会形成编译期类型与实际值不一致。
7. `MCODE_CONTEXT_MODES` 与 `LIGHTWEIGHT_SESSION_PURPOSE` 属于协议字符串常量，新增会话模式也应保持现有值不变。
8. `PluginCapabilityProvenance` 在 `local.ts` 与 `runtime.ts` 中都存在。它们的用途相似但属于不同上下文：本地插件身份 vs 运行时插件能力来源。引用时应按所在模块使用相应类型，而不是随意混用。
9. 数字型错误码不得按范围匹配；每个已发布编号都是稳定的对外契约。

### 常见兼容问题清单

| 现象 | 可能原因 | 修复方向 |
|---|---|---|
| 时间显示为 1970 年 | 下游把秒级时间戳当成毫秒使用 | 按模块统一识别时间单位 |
| `NaN` 出现在用量列 | 把非数字字符串转换为 `Number` 失败 | 使用安全转换与空值替换 |
| 旧版会话打开报错 | 未知 `SessionStatusView` 或 `RuntimeEventType` | 增加未知分支日志 |
| 批量重试重复创建会话 | 缺少 `clientRequestId` | 在所有可幂等操作上补充请求 ID |
| 插件能力展示异常 | `InstalledPluginSource` 或 `PluginCapabilityType` 数值不匹配 | 核对 `local.ts` 与 `runtime.ts` 的两处定义 |
| 附件预览不可用 | 只读 `meta` 而未读取 `previewUrl` 或 `cloud.url` | 按附件类型选择可用 URI |

**章节来源**
- [packages/protocol/src/local.ts:1-6](file://packages/protocol/src/local.ts#L1-L6)
- [packages/protocol/src/local.ts:111-242](file://packages/protocol/src/local.ts#L111-L242)
- [packages/protocol/src/runtime.ts:19-150](file://packages/protocol/src/runtime.ts#L19-L150)
- [packages/protocol/src/index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)
- [packages/protocol/package.json:1-18](file://packages/protocol/package.json#L1-L18)