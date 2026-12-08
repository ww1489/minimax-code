# Session、Queue 与 BackgroundTask

<cite>
**本文引用的文件 **
- [packages/local-runtime-v2/src/application/session/root-application.ts](file://packages/local-runtime-v2/src/application/session/root-application.ts)
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts)
- [packages/local-runtime-v2/src/application/session/content-application.ts](file://packages/local-runtime-v2/src/application/session/content-application.ts)
- [packages/local-runtime-v2/src/application/session/query-application.ts](file://packages/local-runtime-v2/src/application/session/query-application.ts)
- [packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts](file://packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts)
- [packages/local-runtime-v2/src/application/queue/contract.ts](file://packages/local-runtime-v2/src/application/queue/contract.ts)
- [packages/local-runtime-v2/src/application/queue/wire.ts](file://packages/local-runtime-v2/src/application/queue/wire.ts)
- [packages/local-runtime-v2/src/application/queue/queue-application.ts](file://packages/local-runtime-v2/src/application/queue/queue-application.ts)
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts)
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts)
- [packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts](file://packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts)
- [packages/local-runtime-v2/src/services.ts](file://packages/local-runtime-v2/src/services.ts)
- [packages/local-runtime-v2/src/application/session/runtime-session-composition.ts](file://packages/local-runtime-v2/src/application/session/runtime-session-composition.ts)
- [packages/agent-modules/background-task/src/index.ts](file://packages/agent-modules/background-task/src/index.ts)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查](#故障排查)
9. [结论](#结论)

## 介绍

本文聚焦 V2 Local Runtime 中与会话生命周期、消息队列和后台任务交付密切相关的代码。`SessionRootApplication` 负责根会话的读取与替换；`SessionLifecycleApplication` 承担创建、归档、压缩、更新和删除等主生命周期；`SessionContentApplication` 提供只读消息、来源、文件和用量视图；`SessionQueryApplication` 负责会话列表、搜索和树查询；`SessionConversationMutationApplication` 则通过可选工作流暴露 Rewind、Fork、Edit 等变更能力，并在未就绪时以不可用错误收敛。

`QueueApplication` 与 `QueueCommittedEventProjector`、`wire.ts` 中三个命名导出一起，把 `service/session-system` 中的持久队列项转换为协议视图。队列投递不是简单写库：入队后由 TurnSystem 的 admission 和 steer 机制选择并激活行，`QueueSteerWorkflow` 负责领取头项、建立 Stream 绑定、调用 Turn steer 并在 Turn 启动前消费 claim，从而保证队列项不会“消失”或重复执行。

`BackgroundTask` 域由 `agent-modules/background-task` 定义，但进程内具体实现不在该模块；V2 session 应用侧的关键集成点是用户停止级联、`createApprovedTitleHandler`、`createConsumedSteeringHandler` 以及 `createTurnSystemMessageDelivery`。它们把后台任务输出、已消费的转向消息、被批准的用户输入标题回落到 session 活动事件、全局事件和会话标题服务上。

## 项目结构

与本文主题直接相关的路径可分为三层：

- 应用层：`packages/local-runtime-v2/src/application/session/*`、`application/queue/*`、`application/conversation/*`。
- 服务边界：`service/session-system`、`service/turn-system`、`service/model-system`、`service/background-task`。
- 组合入口：`services.ts` 和 `runtime-session-composition.ts` 负责组装 turn system、session system、message delivery 和应用实例。

```mermaid
graph TB
    SubA["本地运行时组合入口<br/>services.ts"]
    SubB["生产会话组合<br/>runtime-session-composition.ts"]
    SubC["会话应用集合<br/>initializeApplications"]
    SubD["Session 应用边界"]
    SubE["队列应用与契约"]
    SubF["会话服务"]
    SubG["轮次系统"]
    SubH["后台任务域"]

    SubA --> SubB
    SubA --> SubC
    SubB --> F["service/session-system"]
    B --> G["service/turn-system"]
    C --> D
    E --> F
    D --> F
    D --> G
    A --> H
    F --> G
```

**图表来源 **
- [services.ts:455-535](file://packages/local-runtime-v2/src/services.ts#L455-L535)
- [services.ts:964-1021](file://packages/local-runtime-v2/src/services.ts#L964-L1021)
- [services.ts:1134-1140](file://packages/local-runtime-v2/src/services.ts#L1134-L1140)
- [services.ts:1217-1257](file://packages/local-runtime-v2/src/services.ts#L1217-L1257)
- [runtime-session-composition.ts:110-200](file://packages/local-runtime-v2/src/application/session/runtime-session-composition.ts#L110-L200)

### 文件职责一览

| 路径 | 职责 |
|---|---|
| `root-application.ts` | 读取当前代理根会话、准备/提交替换计划、终止旧根并投影根标题事件。 |
| `lifecycle-application.ts` | 创建、归档、压缩、更新、删除会话，并把 `created`、`title-updated`、`model-updated` 等已提交事实投射为公开事件。 |
| `content-application.ts` | 读取消息、消息来源历史、会话文件、输入摘要、Token 用量，并对上游 `Session*ServiceError` 做应用层错误转换。 |
| `query-application.ts` | 列表、搜索、树与单条会话查询，仅做参数转发、视图转换和 `SESSION_NOT_FOUND` 映射。 |
| `conversation-mutation-application.ts` | 以端口加可选工作流形式暴露 Fork、Rewind、Edit，缺少工作流时返回 HTTP 501。 |
| `queue/contract.ts` | 定义队列请求、结果和快照契约，复用 service 类型与 `toQueuedMessageItemView`。 |
| `queue/wire.ts` | 把协议附件、模型选择和 queue item 转换成 service 输入与服务输出视图。 |
| `queue/queue-application.ts` | 队列查询、单条获取、更新、重排、取消，并把入队与移除事实转成 `session.queue.updated`。 |
| `conversation/queue-steer-workflow.ts` | 从队列头部领取行、调用 `TurnService.steer`、绑定 Stream、在 Turn 启动前消费 claim。 |
| `turn-message-delivery.ts` | 包装 TurnSystem 的消息投递、消费转向、批准标题生成及失败报告。 |
| `background-task-user-stop-cascade.ts` | 根据配置决定是否中断子任务，并维护停止窗口和边界。 |
| `services.ts` | 构建 TurnSystem、会话活动、应用、`createTurnSystemMessageDelivery` 和 `createConsumedSteeringHandler`。 |
| `agent-modules/background-task/src/index.ts` | 不依赖 IO 的后台任务领域导出版本。 |

**章节来源**
- [packages/local-runtime-v2/src/application/session/root-application.ts:1-200](file://packages/local-runtime-v2/src/application/session/root-application.ts#L1-L200)
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts:1-200](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts#L1-L200)
- [packages/local-runtime-v2/src/application/session/content-application.ts:1-200](file://packages/local-runtime-v2/src/application/session/content-application.ts#L1-L200)
- [packages/local-runtime-v2/src/application/session/query-application.ts:1-131](file://packages/local-runtime-v2/src/application/session/query-application.ts#L1-L131)
- [packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts:1-131](file://packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts#L1-L131)
- [packages/local-runtime-v2/src/application/queue/contract.ts:1-34](file://packages/local-runtime-v2/src/application/queue/contract.ts#L1-L34)
- [packages/local-runtime-v2/src/application/queue/wire.ts:1-181](file://packages/local-runtime-v2/src/application/queue/wire.ts#L1-L181)
- [packages/agent-modules/background-task/src/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)

## 核心组件

### Session 应用边界

五个核心会话应用都围绕同一个模式：**接口封装 → 服务调用 → 视图转换 → 异常归一化**。它们本身不持有数据库连接，也不直接构造 domain entity；实际业务由 `service/session-system` 中的 service 完成。

```mermaid
classDiagram
    class SessionRootApplication {
        +getRootSession(context, request)
        +replaceRootSession(context, request)
        +getRootSessionByAgent(agentName)
        +replaceRootSessionByAgent(agentName, nextRootSessionId, options)
        -resolvePublicAgentName(requestRef)
        -runReplacement(agentName, nextRootSessionId, options)
    }

    class SessionLifecycleApplication {
        +newSessionId() string
        +listSessions(...)
        +getSession(...)
        +createSession(...)
        +updateSession(...)
        +archiveSession(...)
        +compressSession(...)
        +deleteSession(...)
    }

    class SessionContentApplication {
        +getMessages(...)
        +listSessionSourceHistory(...)
        +getSessionSourceDetail(...)
        +listSessionFiles(...)
        +getSessionUsage(...)
    }

    class SessionQueryApplication {
        +listSessions(...)
        +searchSessions(...)
        +getSessionTree(...)
        +getSession(...)
    }

    class SessionConversationMutationApplication {
        +getSessionForkOptions(...)
        +forkSession(...)
        +getSessionRewindPreview(...)
        +rewindSession(...)
        +editSessionMessage(...)
        +recoverPendingForks()
    }

    SessionRootApplication --> SessionRecord : "读取和写入"
    SessionLifecycleApplication --> SessionRecord : "创建、归档、删除"
    SessionContentApplication --> MessageQueryService : "读取内容"
    SessionQueryApplication --> SessionQueryService : "列举和搜索"
    SessionConversationMutationApplication --> ConversationMutationPort : "可选工作流"
```

**图表来源 **
- [packages/local-runtime-v2/src/application/session/root-application.ts:115-200](file://packages/local-runtime-v2/src/application/session/root-application.ts#L115-L200)
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts:120-200](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts#L120-L200)
- [packages/local-runtime-v2/src/application/session/content-application.ts:115-200](file://packages/local-runtime-v2/src/application/session/content-application.ts#L115-L200)
- [packages/local-runtime-v2/src/application/session/query-application.ts:18-131](file://packages/local-runtime-v2/src/application/session/query-application.ts#L18-L131)
- [packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts:18-131](file://packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts#L18-L131)

#### SessionRootApplication

`SessionRootApplication` 管理当前代理的“根会话”。它有两个入口：

- 按请求名解析根会话，并把 `SessionRecord` 转为 `toSessionInfoView` 返回给控制器。
- 按请求名选择下一个根会话 ID，然后调用内部替换流程。

`replaceRootSessionWithResult` 是核心顺序：

1. 通过 `RootSessionInvariantService.prepareReplacement` 获得包含 `previousRoots` 和 `fallbackName` 的计划。
2. 对每个旧根并行执行 turn abort，理由为 `root-session-replaced`。
3. 通过 `commitReplacement` 提交新根。
4. 对每个旧根执行 post-commit 参与者：关闭挂起 turn、归档旧标题、观察事实、投影最佳努力事件。
5. 最后调用 `observeFact(committed)`。

`SessionRootEventProjector` 会把旧的 root archive title 和新 root 的 “Main” 标题发布为 `session.title_updated`，并额外发布一条 `agent.updated`。`RootArchiveTitleEventProjector` 只处理后续归档标题细化，不处理状态事件。两者都以 best effort 方式发布事件，因此上层还允许注入 `onBestEffortFailure` 以便诊断。

**章节来源**
- [packages/local-runtime-v2/src/application/session/root-application.ts:1-115](file://packages/local-runtime-v2/src/application/session/root-application.ts#L1-L115)
- [packages/local-runtime-v2/src/application/session/root-application.ts:115-200](file://packages/local-runtime-v2/src/application/session/root-application.ts#L115-L200)

#### SessionLifecycleApplication

`SessionLifecycleApplication` 是“主会话生命周期门面”，负责：

- 生成会话 ID；
- 创建、更新、归档、压缩、删除会话；
- 接收可选的 side-fork 工厂；
- 对某些拥有者拒绝普通删除；
- 将已提交的 `SessionCommittedFact` 转换为 `session.created`、`session.visibility_updated`、`session.title_updated`、`session.model_updated`、`session.interaction_mode.changed`、`session.deleted` 等事件。

它的选项从 `SessionLifecycleService` 取出创建、mutate、归档等基础操作；`SessionDeletionApplicationPorts.deletion.deleteSession` 则由更具体的宿主负责真正的数据删除。

```mermaid
stateDiagram-v2
    [*] --> 已创建 : "createSession"
    已创建 --> 活跃 : "turn 开始"
    活跃 --> 归档中 : "archiveSession"
    归档中 --> 已归档 : "归档事实提交"
    活跃 --> 可恢复 : "压缩或更新"
    活跃 --> 已删除 : "deleteSession"
    归档中 --> 已删除 : "强制删除"
    可恢复 --> 活跃 : "重新归档或恢复"
    已归档 --> 已删除 : "清理"
```

[此图为概念性生命周期图，用于说明事件投影所覆盖的状态，不直接映射到单个源文件。]

**章节来源**
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts:60-120](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts#L60-L120)
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts:120-200](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts#L120-L200)

#### SessionContentApplication

`SessionContentApplication` 是内容读取门面，主要职责包括：

- `getMessages`：分页读取消息、查询折叠状态、转换消息视图，并携带 `lastMsgId`。
- `listSessionSourceHistory`：按 turn 分组列出工具来源记录。
- `getSessionSourceDetail`：定位具体 tool call 详情。
- `listSessionFiles`：把文件资产转为 Drive Node 视图。
- 其他用法：usage、peek context、input summaries、stale compaction repair 等读取入口。

错误处理比较重要：当底层抛出 `MessageQueryServiceError` 或 `SessionSourceQueryServiceError` 时，它会替换为应用层错误，而不是让原始服务 error 泄漏到外部。这种分层保证了 UI 和桌面 HTTP 控制器可以统一依赖应用层契约。

**章节来源**
- [packages/local-runtime-v2/src/application/session/content-application.ts:1-200](file://packages/local-runtime-v2/src/application/session/content-application.ts#L1-L200)

#### SessionQueryApplication

`SessionQueryApplication` 只做三件事：把协议请求翻译成 `SessionQueryService` 查询、遍历页面结果并用 `toSessionInfoView` / `toSessionTreeChildView` 转换、把底层查询失败映射为明确的 `SESSION_NOT_FOUND`。

它没有业务规则：不存在“为什么找不到会话”的业务推理，只存在“确实没找到”这一已知原因。这也是它保持简洁的原因。

**章节来源**
- [packages/local-runtime-v2/src/application/session/query-application.ts:1-131](file://packages/local-runtime-v2/src/application/session/query-application.ts#L1-L131)

#### SessionConversationMutationApplication

这个类是 mutation 能力的最小边界。它依赖：

- `ConversationMutationPort.isActive` 判断 sessionId 是否仍然有 active mutation plan；
- 可选的 `ConversationMutationWorkflow`，提供 `getSessionForkOptions`、`forkSession`、`getSessionRewindPreview`、`rewindSession`、`editSessionMessage` 和 `recoverPendingForks`。

如果 `workflow` 不存在，任何可变方法都会抛出一个 HTTP 501、键为 `CONVERSATION_MUTATION_NOT_SUPPORTED` 的错误。这解释了文档目标中提到的“mutation 不可用”错误的主要来源。

**章节来源**
- [packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts:1-131](file://packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts#L1-L131)

### QueueApplication 及其 wire

`QueueApplication` 的职责是把队列 API 和 `CommittedQueueCapability` 对接起来。它提供的能力包括：

| API | 前置检查 | 核心行为 |
|---|---|---|
| `listQueueMessages` | `requireMutableSession` | 并行获取 items 和 snapshot，过滤出仍在 `queued` 且非系统管理的行，并按 pause state 覆盖视图 status。 |
| `getQueueItem` | `requireMutableSession` | 取单项，缺失或系统管理则报找不到项。 |
| `updateQueueItem` | `requireMutableSession` | 合并内容、attachments、过期时间，并通过 `toQueueModelOverride` 转换模型覆盖。 |
| `reorderQueueItem` | `requireMutableSession` | 按新的 itemIds 顺序更新队列。 |
| `cancelQueueItem` | `requireMutableSession` | 把队列项置为不可继续执行。 |

其中 `updateQueueItem` 体现了队列模型的局部更新语义：只有客户端传入 `content` 或 `attachments` 时才生成 message update；`model` 字段会经 `toQueueModelOverride` 转成 `QueueModelOverride`，最终成为 `QueueUpdateInput.model`。

#### toQueuedMessageItemView

`toQueuedMessageItemView(item, overrides)` 是服务输出到协议视图的主转换器，负责：

- 保留 `itemId`、`sessionId`、`source`、`createdAt`、`expiresAt`；
- 用 `overrides.status` 覆盖运行期状态，例如队列暂停时把项设为 `paused`；
- 用 `displayContent` 作为显示内容，`thread-goal` 类型无内容时返回空字符串；
- 转换 attachments；
- 可选填充 `modelInfo`、`finishedAt` 和 code review 附加信息。

#### toQueueMessageInput 与 toQueueMessageUpdate

`toQueueMessageInput` 把入队请求的内容和附件数组扁平化为 `QueueMessageInput`，忽略无法确定的附件；`toQueueMessageUpdate` 在没有任何 content 或 attachment 更新时返回 `undefined`，使服务可以区分“用户显式清空”和“未提供更新”。

#### toQueueModelOverride

`toQueueModelOverride` 借助 conversation 层的 `toUserModelSelection` 把协议模型选择转换成 `UserModelSelection`，再映射为 `QueueModelOverride` 的 provider_id、model_id、variant、reasoning、context_limit 和 thinking。若全部为空字段，函数返回 `undefined`，避免向 service 发送空的 model override。

```mermaid
flowchart TD
    StartNode["QueueApplication.updateQueueItem"] --> CheckMutability["requireMutableSession"]
    CheckMutability --> ReadExisting["读取现有队列项"]
    ReadExisting --> HasContent{"是否提供<br/>content 或 attachments？"}
    HasContent -->|否| SkipMessage["不生成 message 更新"]
    HasContent -->|是| RegisterAttachments["materializeLocalAttachmentInputs"]
    RegisterAttachments --> MergeMessage["mergeQueueMessageUpdate"]
    SkipMessage --> ModelOverride
    MergeMessage --> ModelOverride["toQueueModelOverride"]
    ModelOverride --> UpdateQueue["queue.update"]
    UpdateQueue --> InvalidCheck{"结果为 invalid？"}
    InvalidCheck -->|是| BadRequest["抛出 QUEUE_MESSAGE_REQUIRED"]
    InvalidCheck -->|否| PublishUpdated["发布 session.queue.updated"]
```

**图表来源 **
- [packages/local-runtime-v2/src/application/queue/queue-application.ts:140-200](file://packages/local-runtime-v2/src/application/queue/queue-application.ts#L140-L200)
- [packages/local-runtime-v2/src/application/queue/wire.ts:20-90](file://packages/local-runtime-v2/src/application/queue/wire.ts#L20-L90)

**章节来源**
- [packages/local-runtime-v2/src/application/queue/contract.ts:1-34](file://packages/local-runtime-v2/src/application/queue/contract.ts#L1-L34)
- [packages/local-runtime-v2/src/application/queue/queue-application.ts:40-200](file://packages/local-runtime-v2/src/application/queue/queue-application.ts#L40-L200)
- [packages/local-runtime-v2/src/application/queue/wire.ts:1-181](file://packages/local-runtime-v2/src/application/queue/wire.ts#L1-L181)

## 架构总览

整体架构可以分为应用层、服务层和基础设施层：

- 应用层是生成的 Desktop HTTP controller 和 TUI 的消费面。
- `service/session-system` 管理 Session 记录、message、usage、files、queue、title 等服务。
- `service/turn-system` 负责 turn 的执行、steer、admission、resume 和 release。
- `services.ts` 把这两个服务与 `createTurnSystemMessageDelivery`、`createConsumedSteeringHandler`、`createApprovedTitleHandler` 连接在一起。

```mermaid
sequenceDiagram
    participant Controller as "本地运行时控制器"
    participant App as "QueueApplication 或会话应用"
    participant Session as "service/session-system"
    participant Turn as "service/turn-system"
    participant Delivery as "UserMessageTurnDelivery"
    participant Projector as "QueueCommittedEventProjector"

    Controller->>App: 入队或更新队列消息
    App->>Session: requireMutableSession
    App->>Session: queue.update / queue.snapshot
    Session-->>App: 更新结果或快照
    App->>Projector: 发布 session.queue.updated
    Turn->>Session: 读取排队行
    Turn->>Delivery: 投递或 steer
    Delivery-->>Turn: execution.execute
    Turn->>Session: 提交 turn 事实
    Session-->>Projector: committed Queue fact
    Projector-->>Controller: session.queue.updated
```

**图表来源 **
- [packages/local-runtime-v2/src/application/queue/queue-application.ts:140-200](file://packages/local-runtime-v2/src/application/queue/queue-application.ts#L140-L200)
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts:45-140](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts#L45-L140)
- [packages/local-runtime-v2/src/services.ts:1134-1140](file://packages/local-runtime-v2/src/services.ts#L1134-L1140)

## 详细组件分析

### Queue 项从入队到交付的流转

队列的流程分三个阶段：

1. **入队阶段**：请求经过 `QueueApplication`，附件先注册并物化为本地附件输入，content 与 attachments 再经 `mergeQueueMessageUpdate` 合并进 `QueueMessageInput`。若同时更新 model，会转换为 `QueueModelOverride`。
2. **编排阶段**：TurnSystem 依据 admission 策略选取待执行的行；`QueueSteerWorkflow.execute` 对选中项执行 `control.claim`，取得 `QueueDispatchClaim`。
3. **交付阶段**：workflow 打开 `SessionStreamService.reserve`，构造 steer 请求，在 `beforeSubmit` 中绑定 turnId 并在 `beforeStart` 中调用 `consumeClaim`。`beforeStart` 失败或未命中 accepted 状态会阻止消费 claim；如果 steer 结果未被 deliver，claim 会被 release。

```mermaid
flowchart TD
    Enter["队列项进入 Turn 编排"] --> Claim["control.claim<br/>领取唯一 claim"]
    Claim --> Claimed{"是否已有 claim？"}
    Claimed -->|是| AlreadyClaimed["抛出 queue item claimed"]
    Claimed -->|否| Reserve["打开 Stream reservation"]
    Reserve --> Steer["TurnService.steer"]
    Steer --> Delivered{"是否 delivered？"}
    Delivered -->|否| Release["control.release"]
    Release --> Reject["抛出 local_queue_dispatch_rejected"]
    Delivered --> BeforeStart["beforeStart"]
    BeforeStart --> Consume["consumeClaim"]
    Consume --> Bind["绑定 turn 并结束暂停"]
```

**图表来源 **
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts:45-140](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts#L45-L140)

#### createTurnSystemMessageDelivery

`createTurnSystemMessageDelivery(delivery)` 返回 TurnSystem 初始化选项中的 `createMessageDelivery`。它创建两个通道：

- `activation`：把 activation submission 转为 `delivery.deliver`；随后再由 `execution.execute` 真正提交 turn 执行。
- `queue`：把 queued delivery 再次交给 `delivery.deliver`，但附带更多 ingestion 字段，例如 `candidateCreatedAtMs`、`queueSelection`、`yieldedQueueItemIds`。

关键点是 `queue.execute` 保留了 `beforeSubmit` 和 `beforeStart` 的回调，并且把 delivery 层拿到的 `deliveryTurnId` 传给 `beforeStart`。这样 `QueueSteerWorkflow` 才能知道已经成功建立的 turn，并在 Turn 启动前把 claim 消费掉。

另外，`clientRequestFields`、`activationDeliveryFields`、`executionOptionsFields` 分别负责把 clientRequestId、receiptAliases、userMessageId、hideUserMessage、outputContract、deadline 等可选字段传递到底层。

#### createConsumedSteeringHandler

`createConsumedSteeringHandler` 是对 `delivery.consumeSteering(input)` 的包装。它先执行消费逻辑，再通过 `publishConsumedSteeringStart` 发布 `session.start` 事件。

对于来源为 `background-task-delivery` 的消息，还会把 `taskId` 注入事件负载中。这使得前台可以知道这条会话启动事件是由后台任务投送引起的。

#### createApprovedTitleHandler

`createApprovedTitleHandler` 返回一个 handler，把“用户输入审查已批准”的回调转为异步标题生成。它只在 `rejected === false` 时读取用户消息内容，并通过 `sessions.titles.generate(sessionId, titleSource)` 生成标题。标题生成走的是 detached Promise，加入 `detachedTitleResolutions`，失败时落到 `reportFailure`，而不会影响当前 turn。

```mermaid
sequenceDiagram
    participant Turn as "TurnSystem"
    participant Delivery as "turn-message-delivery"
    participant Sessions as "SessionSystemOwner"
    participant Titles as "会话标题服务"

    Turn->>Delivery: onInputReviewResolved(approved)
    Delivery->>Delivery: generateTitleAfterApprovedInputReview
    Delivery->>Titles: titles.generate(sessionId, userMessageContent)
    Titles-->>Delivery: 标题已生成
    Delivery-->>Turn: 标题生成完成
```

**图表来源 **
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts:200-283](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts#L200-L283)
- [packages/local-runtime-v2/src/services.ts:1012-1021](file://packages/local-runtime-v2/src/services.ts#L1012-L1021)

**章节来源**
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts:1-200](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts#L1-L200)
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts:200-283](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts#L200-L283)
- [packages/local-runtime-v2/src/services.ts:1012-1021](file://packages/local-runtime-v2/src/services.ts#L1012-L1021)

### BackgroundTask 与 Session 活动应用协作

`@mavis/background-task` 是一个纯领域模块，不包含进程内 task runner。它导出任务状态、生命周期事件、manager 和内存实现；云运行器和桌面运行器各自提供 TaskStore、TaskOutputStore 与 TaskRunner。

V2 与之协作的方式集中在以下位置：

1. **运行时所有者绑定**：`services.ts` 通过 `compatibility.backgroundTasks.bindRuntimeOwner` 把 background-task owner id 和存活检查注入到后台任务基础设施。
2. **TurnSystem 初始化**：`initializeTurnSystem` 接收 `userStop`，后者来自 background-task 组合。
3. **用户停止级联**：`background-task-user-stop-cascade.ts` 根据 `conversation.stopSubAgent`、`conversation.stopAsyncBash` 配置决定是否需要停止下游后台任务。
4. **投递回调**：`createConsumedSteeringHandler` 把后台任务投递产生的 steering 消费转换成 `session.start`。
5. **标题回调**：`createApprovedTitleHandler` 在用户输入审查通过后尝试生成会话标题。

```mermaid
sequenceDiagram
    participant User as "用户停止请求"
    participant Cascade as "UserStopCascade"
    participant Turn as "Turn 中止"
    participant Tasks as "后台任务宿主"
    participant Goal as "Thread Goal"
    participant Delivery as "投递回调"

    User->>Cascade: begin(sessionId)
    Cascade->>Cascade: 读取 stop 策略
    Cascade->>Tasks: openUserStopWindow
    Cascade-->>Turn: accept
    Turn-->>Cascade: complete(aborted 或 released)
    Cascade->>Goal: pauseActiveGoal
    Cascade->>Tasks: stopSessionBackgroundWork
    Delivery-->>Delivery: publishConsumedSteeringStart
```

**图表来源 **
- [packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts:1-120](file://packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts#L1-L120)
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts:150-200](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts#L150-L200)
- [packages/local-runtime-v2/src/services.ts:964-993](file://packages/local-runtime-v2/src/services.ts#L964-L993)

#### 用户停止级联的规则

`UserStopCascade.begin` 同步运行于 turn 中止之前。它的职责是：

- 从配置中读取本次会话的用户停止策略；
- 如果策略没有完全禁用级联，则打开 `UserStopWindowHandle`；
- 确定 `scope`，根作用域下日志级别和普通会话不同；
- 返回 handle，并提供 `accept`、`markBoundary`、`complete`、`cancel` 四种语义。

`accept` 在 stop 被接受后才暂停活跃 Thread Goal。代码注释特别指出：任务达到终端会唤醒队列，如果 Goal 尚未暂停，则可能立即开启新一轮 turn。

`markBoundary` 是同步的，且在 first-wins 语义下固定目标边界，用于对齐 stopped turn 释放后的释放点。

`complete` 在 abort 完成后脱离执行，绝不阻塞 stop 请求；即使 abort 超时或 turn mismatch，也会关闭窗口，保证不会永久占用 delivery busy 状态。

**章节来源**
- [packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts:1-200](file://packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts#L1-L200)
- [packages/agent-modules/background-task/src/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)

## 依赖分析

### 应用层到服务层的依赖

```mermaid
graph LR
    Root["SessionRootApplication"] --> Invariant["RootSessionInvariantService"]
    Root --> Archive["RootArchiveTitleService"]
    Lifecycle["SessionLifecycleApplication"] --> LifecycleService["SessionLifecycleService"]
    Content["SessionContentApplication"] --> Query["MessageQueryService"]
    Content --> Source["SessionSourceQueryService"]
    Content --> Files["SessionFilesService"]
    Content --> Usage["SessionUsageService"]
    QueryApp["SessionQueryApplication"] --> SessionQueryService
    Mutation["SessionConversationMutationApplication"] --> Port["ConversationMutationPort"]
    QueueApp["QueueApplication"] --> QueueCap["CommittedQueueCapability"]
    QueueApp --> Attach["attachmentRegistration"]
    Steering["QueueSteerWorkflow"] --> Turn["TurnService"]
    Steering --> Stream["SessionStreamService"]
```

**图表来源 **
- [packages/local-runtime-v2/src/application/session/root-application.ts:1-115](file://packages/local-runtime-v2/src/application/session/root-application.ts#L1-L115)
- [packages/local-runtime-v2/src/application/session/lifecycle-application.ts:60-120](file://packages/local-runtime-v2/src/application/session/lifecycle-application.ts#L60-L120)
- [packages/local-runtime-v2/src/application/session/content-application.ts:1-115](file://packages/local-runtime-v2/src/application/session/content-application.ts#L1-L115)
- [packages/local-runtime-v2/src/application/session/query-application.ts:1-35](file://packages/local-runtime-v2/src/application/session/query-application.ts#L1-L35)
- [packages/local-runtime-v2/src/application/queue/queue-application.ts:1-45](file://packages/local-runtime-v2/src/application/queue/queue-application.ts#L1-L45)
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts:1-45](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts#L1-L45)

### TurnSystem 与 SessionSystem 的连接点

`services.ts` 中有多处关键连接：

1. `createProductionSessionComposition` 初始化 model system、fact ports、archive title model 和 session system。
2. `initializeTurnSystem` 接收 sessions、userStop、processStartedAtMs、lease owner、runtime recovery 和 commitSteeringTeardownProjection。
3. `commitSteeringTeardownProjection` 使用底层 `consumeSteering`，注释强调 teardown 不应发布 `session.start`，因此绕过包装后的 handler。
4. `createRuntimeUserApplications` 构建 conversation 与 skill 应用。
5. `initializeApplications` 传入 session system、agent write target、plugin lifecycle、turn system、conversation mutation port 和 mutation workflow。

```mermaid
graph TB
    Services["services.ts"] --> Composition["createProductionSessionComposition"]
    Composition --> TurnInitialize["initializeTurnSystem"]
    TurnInitialize --> Messages["createTurnSystemMessageDelivery"]
    TurnInitialize --> Steering["createConsumedSteeringHandler"]
    TurnInitialize --> Title["createApprovedTitleHandler"]
    Services --> Apps["initializeApplications"]
    Apps --> Sessions["session.system"]
    Apps --> Mutation["conversationMutationWorkflow"]
    Apps --> Turn["turnSystem.turns"]
```

**图表来源 **
- [packages/local-runtime-v2/src/services.ts:964-1021](file://packages/local-runtime-v2/src/services.ts#L964-L1021)
- [packages/local-runtime-v2/src/services.ts:1134-1140](file://packages/local-runtime-v2/src/services.ts#L1134-L1140)
- [packages/local-runtime-v2/src/services.ts:1217-1257](file://packages/local-runtime-v2/src/services.ts#L1217-L1257)
- [packages/local-runtime-v2/src/application/session/runtime-session-composition.ts:110-200](file://packages/local-runtime-v2/src/application/session/runtime-session-composition.ts#L110-L200)

**章节来源**
- [packages/local-runtime-v2/src/services.ts:964-1021](file://packages/local-runtime-v2/src/services.ts#L964-L1021)
- [packages/local-runtime-v2/src/services.ts:1134-1140](file://packages/local-runtime-v2/src/services.ts#L1134-L1140)
- [packages/local-runtime-v2/src/services.ts:1217-1257](file://packages/local-runtime-v2/src/services.ts#L1217-L1257)

## 性能考虑

这些组件的设计普遍倾向于“薄应用层 + 厚 service 层”。典型优化体现在以下几个方面：

- **并行化**：`SessionRootApplication.runReplacement` 对所有旧根并行执行 turn abort 和 post-commit 处理；`QueueApplication.listQueueMessages` 并行读取 `snapshot` 和 `items`。
- **只读分支隔离**：`SessionQueryApplication` 和 `SessionContentApplication` 只做服务调用与视图映射，避免在应用层重复构建复杂数据结构。
- **失败降级**：`SessionRootEventProjector`、`RootArchiveTitleEventProjector`、`QueueCommittedEventProjector`、`createApprovedTitleHandler`、`createConsumedSteeringHandler` 都采用 best-effort 发布，保证核心 turn 或 session 操作不会因为辅助事件失败而回滚。
- **幂等与防重放**：`QueueSteerWorkflow` 使用 `claim.claimId` 而非 item 全生命周期作为 idempotencyKey；`QueueSteerWorkflow.consumedClaim` 在控制层抛出异常时会对比 survivor 行和 `immediateSendBatch`，避免把真实重复当作预期现象。
- **预算约束**：`UserStopCascade` 使用 `CASCADE_TIMEOUT_MS` 上限控制级联时间，并在 finally 中关闭 delivery window，防止停止请求悬挂。

[本节为通用性能指导，不针对单一源码段落，故不提供章节来源。]

## 故障排查

### 队列 steer 工作流失败

常见症状是在控制台出现 `local_queue_dispatch_rejected`。排查要点：

1. 确认队列项仍处在可领取状态。`QueueSteerWorkflow.claimSelected` 如果 claim 返回空，会先重试 `queue.get(sessionId, itemId)`，找不到则抛 `queueItemNotFound`，找到了则抛 `queueItemClaimed`。
2. 查看 steer 返回的 `result.delivered`。若为 false，workflow 会调用 `control.release(claim)` 并抛出带 reason 的 ApplicationError。
3. 检查 `beforeSubmit` 是否成功绑定 turnId。如果没有 accepted turn，`beforeStart` 会主动报错。
4. 关注 consumeClaim 的例外分支：如果 survivor 存在、创建时间与 claim 一致，而且不在 `immediateSendBatch.members` 中，则会重新抛出。这是“claimed row 已转移但控制层未成功消费”的真实错误场景。

此外，`QueueSteerWorkflow` 在执行成功后会根据 `item.immediateSendBatch?.members` 决定是否结束队列暂停，并以 `mode === 'activated'` 触发等待 Turn 可见性。如果 Turn 迟迟不进入 visible 状态，需要检查 `preDelivery.accept` 中是否成功执行了 `reservation.bindTurn(turnId)`。

**章节来源**
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts:45-140](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts#L45-L140)
- [packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts:140-200](file://packages/local-runtime-v2/src/application/conversation/queue-steer-workflow.ts#L140-L200)

### Mutation 不可用

当 `SessionConversationMutationApplication` 没有收到 `conversationMutationWorkflow` 时，所有方法都会走 `unsupported(method)`。错误特征是：

- HTTP 状态码为 `501`；
- 错误键为 `CONVERSATION_MUTATION_NOT_SUPPORTED`；
- 错误消息形如 `<method> is not supported by local-runtime-v2 yet`。

要解决这类问题，应优先检查 `initializeApplications` 是否在 composition 中传入了 `conversationMutationWorkflow`。在 V2 的默认组合中，它会基于 `input.sessionSystem.conversationMutationState` 加上 `createProductionConversationMutationWorkflow`。若该 workflow 被测试覆盖省略、或被上层覆盖移除，就会看到 501。

另一个相关问题是 `isActive`。如果 `ConversationMutationPort.isActive` 返回 false，上层业务逻辑可能拒绝提交 Rewind 或 Edit；这类失败不是 application 抛出的 501，而是工作流内部的准入失败。

**章节来源**
- [packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts:18-131](file://packages/local-runtime-v2/src/application/session/conversation-mutation-application.ts#L18-L131)
- [packages/local-runtime-v2/src/services.ts:1234-1257](file://packages/local-runtime-v2/src/services.ts#L1234-L1257)

### 入队消息无效

`QueueApplication.updateQueueItem` 会把 `content`、`attachments` 与已有 message 合并，然后把结果传给 `queue.update`。如果服务返回 `"invalid"`，应用层会抛出 HTTP 400，键为 `QUEUE_MESSAGE_REQUIRED`。

常见原因是：

- 附件无法物化，`toQueueAttachment` 返回 undefined；
- message 的 displayContent 和 content 都为空；
- 模型选择中的 provider_id、model_id 等字段全部为空，导致 `toQueueModelOverride` 返回 undefined。

此时应该检查请求中是否确实提供了有效附件或文本内容。

**章节来源**
- [packages/local-runtime-v2/src/application/queue/queue-application.ts:140-200](file://packages/local-runtime-v2/src/application/queue/queue-application.ts#L140-L200)
- [packages/local-runtime-v2/src/application/queue/wire.ts:20-120](file://packages/local-runtime-v2/src/application/queue/wire.ts#L20-L120)

### 标题生成失败

标题生成是独立的 detached Promise，失败不会影响当前 turn。诊断时应关注：

- `createApprovedTitleHandler` 是否在 `onInputReviewResolved` 中启用；
- 用户消息是否存在且内容为非空字符串；
- `sessions.messages.repository.listTurn` 是否成功；
- `sessions.titles.generate` 是否抛出错误；
- 最终错误是否落入 `reportFailure`。

**章节来源**
- [packages/local-runtime-v2/src/application/session/turn-message-delivery.ts:200-283](file://packages/local-runtime-v2/src/application/session/turn-message-delivery.ts#L200-L283)
- [packages/local-runtime-v2/src/services.ts:1012-1021](file://packages/local-runtime-v2/src/services.ts#L1012-L1021)

### 用户停止未能级联

如果用户点击停止后子任务仍然继续，应按以下顺序排查：

1. 确认 `begin` 是否成功返回 handle。若失败会关闭已打开的 window 并返回 undefined。
2. 检查 `readStopPolicy` 和 `isCascadeDisabledByPolicy`，看 `conversation.stopSubAgent` 或 `conversation.stopAsyncBash` 是否被关闭。
3. 确认 `accept` 是否在 turn 中止前被执行；stop 被 reject（如 `turn-mismatch`）时不能暂停 Goal。
4. 检查 `markBoundary` 是否到达，否则 `complete` 会以 `boundarySource === 'complete'` 固定边界。
5. 确认后台任务宿主能够响应 `stopSessionBackgroundWork`，并且没有超出 `CASCADE_TIMEOUT_MS`。

**章节来源**
- [packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts:1-200](file://packages/local-runtime-v2/src/application/session/background-task-user-stop-cascade.ts#L1-L200)

## 结论

`SessionRootApplication`、`SessionLifecycleApplication`、`SessionContentApplication`、`SessionQueryApplication` 和 `SessionConversationMutationApplication` 共同构成 session 应用边界。它们对外暴露稳定的协议视图和明确错误，对内只依赖 `service/session-system` 中的 service 接口，并把事务性、并发性和持久细节留在服务层。

`QueueApplication` 的价值不仅在于 CRUD，还在于把入队输入、附件注册、模型覆盖、pause state 和 committed fact 事件串联起来。真正的“编排”发生在 TurnSystem 的 admission 和 steer 管线中，`QueueSteerWorkflow` 则承担了 claim、stream 绑定、accepted 校验和消费语义。

`BackgroundTask` 与 session 应用的耦合点非常清晰：运行时所有者绑定和 userStop 组合在 `services.ts` 完成，后台任务停止范围由 `background-task-user-stop-cascade.ts` 决定，而 `createTurnSystemMessageDelivery`、`createConsumedSteeringHandler`、`createApprovedTitleHandler` 负责把投递结果、消费行为和用户审批落为全局事件和会话标题。这套设计把“可能失败但不应影响主流程”的逻辑都做成 best-effort 或 detached，从而让会话核心路径更加稳定。

[本节总结全文发现，不直接分析新的源码片段。]