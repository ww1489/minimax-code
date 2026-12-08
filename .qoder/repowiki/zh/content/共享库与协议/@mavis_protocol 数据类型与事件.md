# @mavis/protocol 数据类型与事件

<cite>
**本文档引用的文件**   
- [index.ts](file://packages/protocol/src/index.ts)
- [local.ts](file://packages/protocol/src/local.ts)
- [runtime.ts](file://packages/protocol/src/runtime.ts)
- [package.json](file://packages/protocol/package.json)
- [activity-application.ts](file://packages/local-runtime-v2/src/application/session/activity-application.ts)
- [conversation-application.ts](file://packages/local-runtime-v2/src/application/conversation/conversation-application.ts)
- [turn-system/index.ts](file://packages/local-runtime-v2/src/service/turn-system/index.ts)
- [cli/contract.ts](file://packages/tui/src/cli/contract.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

`@mavis/protocol` 是 Mavis 代码平台中承担「进程间数据契约」职责的最小协议包。它不定义 RPC 路由、客户端、账户或消息信封，只暴露两类类型：

- `local.ts`：本地 CLI / TUI 之间共享的数据模型与枚举。注释明确指出该模块不做任何传输层抽象，时间戳统一使用 Unix 毫秒，而**数值型 enum 保留向后兼容性以读取已保存的历史会话**。
- `runtime.ts`：进程内 Agent 的配置与事件数据，注释说明其「为现有会话回放保留事件枚举值，但排除了云端控制、会话交换与认证传输」。

本包通过 `index.ts` 仅再导出 `runtime.ts`，而 `local.ts` 由独立的 subpath export `./local` 暴露。这一设计让「运行时协议类型」成为默认入口（供 tui、local-runtime-v2 等消费），「本地会话视图类型」则作为显式二级依赖引入，从而在编译期约束两组的消费边界。

## 项目结构

```mermaid
graph TB
    subgraph "协议包"
        IDX["src/index.ts"]
        LOC["src/local.ts"]
        RT["src/runtime.ts"]
        PKG["package.json"]
    end

    subgraph "消费者"
        TUI["tui (命令行 / TUI 层)"]
        RUNTIME_V2["local-runtime-v2 (Agent 运行时)"]
        LOCAL_RUNTIME["local-runtime (旧运行时)"]
    end

    IDX --> RT
    PKG --> IDX
    PKG --> LOC

    TUI --> IDX
    TUI --> LOC
    RUNTIME_V2 --> IDX
    RUNTIME_V2 --> LOC
    LOCAL_RUNTIME --> IDX
```

**图表来源** 
- [index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)
- [package.json:1-18](file://packages/protocol/package.json#L1-L18)

`package.json` 的 `exports` 字段声明了两个入口：根路径解析到 `./src/index.ts`，`./local` 子路径解析到 `./src/local.ts`。包的 `private: true` 表明它不被独立发布，而是作为工作区内部依赖被 `tui`、`local-runtime-v2`、`local-runtime` 等引用。

**节来源**
- [index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)
- [package.json:1-18](file://packages/protocol/package.json#L1-L18)

## 核心组件

协议包分为两组类型体系：

| 分组 | 文件 | 用途 | 典型消费者 |
| --- | --- | --- | --- |
| 本地会话模型 | `local.ts` | CLI/TUI 查询接口参数、SQLite schema 映射、本地 JSON 序列化视图 | tui CLI、local-runtime-v2 活动/对话应用 |
| 运行时协议 | `runtime.ts` | Agent 配置、事件消息体、错误码、权限策略、思考预算 | local-runtime-v2、agent-core 事件桥接 |

关键设计约定：

- 所有数值 enum 值一旦写入数据库或历史快照就**不能重用/重分配**，否则旧版本会误读新数据。
- 字符串常量（如 `LIGHTWEIGHT_SESSION_PURPOSE`、`MCODE_CONTEXT_MODES`）用于新的轻量级模式标记。
- 运行时事件的 `schema` 字段固定为 `"archon.runtime.event.v1"`，作为协议版本的唯一标志位。
- `RUNTIME_EVENT_SCHEMA` 与 `CRON_REQUEST_SOURCE_HEADER` 常量定义了事件协议标识和 cron 请求来源头部。

**节来源**
- [local.ts:1-50](file://packages/protocol/src/local.ts#L1-L50)
- [runtime.ts:1-30](file://packages/protocol/src/runtime.ts#L1-L30)

## 架构总览

```mermaid
graph TB
    subgraph "TUI 层"
        CLI["CLI 入口<br/>cli/contract.ts"]
        ADAPTER["运行时适配器<br/>runtime/adapter.ts"]
        CONTROLLER["控制器/可见投影<br/>controller/projection/*.ts"]
    end

    subgraph "协议包 @mavis/protocol"
        PROTO_IDX["index.ts 再导出 runtime.ts"]
        PROTO_RT["runtime.ts<br/>RuntimeEventType / ProtocolErrorCode / IRuntimeEvent"]
        PROTO_LOC["local.ts<br/>SessionActivityState / TurnContinuationState / 视图类型"]
    end

    subgraph "本地运行时 v2"
        TURN_SYS["turn-system/index.ts"]
        ACT_APP["activity-application.ts"]
        CONV_APP["conversation-application.ts"]
        LAUNCHER["application/session/lifecycle-application.ts"]
    end

    CLI --> PROTO_LOC
    ADAPTER --> PROTO_RT
    ADAPTER --> PROTO_LOC
    CONTROLLER --> PROTO_LOC

    TURN_SYS --> PROTO_LOC
    TURN_SYS --> PROTO_RT
    ACT_APP --> PROTO_LOC
    CONV_APP --> PROTO_LOC

    LAUNCHER --> PROTO_RT
```

**图表来源** 
- [index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)
- [turn-system/index.ts:1-30](file://packages/local-runtime-v2/src/service/turn-system/index.ts#L1-L30)
- [activity-application.ts:1-10](file://packages/local-runtime-v2/src/application/session/activity-application.ts#L1-L10)
- [cli/contract.ts:1-15](file://packages/tui/src/cli/contract.ts#L1-L15)

## 详细组件分析

### index.ts：再导出行为

`index.ts` 仅包含一行 `export * from "./runtime.js"`，即把 `runtime.ts` 的全部顶层声明原样重新导出。这意味着从根路径 `@mavis/protocol` 引入时，使用者拿到的是**运行时协议类型**；要使用本地会话模型必须显式 import `@mavis/protocol/local`。这是刻意建立的边界：运行时类型可被上层直接消费（如 adapter、launcher），而本地会话视图被限制在更靠近持久化层的组件中。

**节来源**
- [index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)

### local.ts：本地会话枚举与 as const 映射

本节逐类说明 `local.ts` 中的数值 enum 及其对应的 `as const` 对象映射，并标注每个值的语义与向后兼容含义。

#### SessionResultSyncState

状态机表示结果同步阶段：`Unknown(0)` → `Ready(1)` → `Approved(2)` → `Completed(3)` → `Failed(4)`。值 0 表示未知/未初始化，新增值必须追加到末尾，不可插入中间值。该类型随 `SessionResultSyncView.state` 一起进入 SQLite 的 `session_result_sync` 相关表，也出现在 TUI 的状态行展示中。

#### TurnContinuationState

转轮续跑状态：`Unavailable(0)`、`Available(1)`、`Running(2)`、`WaitingForUser(3)`。`InspectTurnContinuationResult.state` 直接使用它。注意该类型同时作为 `TurnContinuationState` 被 `local-runtime-v2` 的 turn-system 导出并重命名为 `TurnContinuationStateView` 提供给 TUI 侧（见 `conversation-application.ts` 第 20 行的 alias 导入）。

#### SessionActivityState

会话活动状态：`Idle(0)`、`Running(1)`、`WaitingForUser(2)`、`Scheduled(3)`。这是整个活跃度计算的核心，`local-runtime-v2` 的 `STATE_BY_KIND` 映射表中把不同 `SessionActivityKind` 归约到这三个终态（除 `Idle` 外），再由 `getActivityStateFromItem` 依据是否 `waitsOnUser` 合并得出最终状态。

#### SessionActivityKind

活动条目类别：`Turn(1)`、`QueuedMessages(2)`、`BackgroundTask(3)`、`TaskNotification(4)`、`ThreadGoal(5)`、`TeamPlan(6)`、`CronRun(7)`、`CronSchedule(8)`、`Questionnaire(9)`、`Permission(10)`、`PausedQueue(11)`。注意起始值为 1，而非 0；0 通常表示未设置。该 Kind 决定 activity-application 如何映射到 `SessionActivityState`。

#### SessionTypeView

会话类型视图：`Branch(0)`、`Root(1)`。用于区分分支会话与根会话。

#### SessionStatusView

会话状态视图：`Idle(0)`、`Started(1)`、`Error(2)`、`Abort(3)`。对应 `SessionStatusInfoView.statusType`。

#### SessionInteractionModeView

交互模式视图：`Default(0)`、`Plan(1)`、`Goal(2)`。

#### MCODE_CONTEXT_MODES 与 LIGHTWEIGHT_SESSION_PURPOSE

`MCODE_CONTEXT_MODES` 是一个 `as const` 字符串数组 `['standard', 'lightweight']`，导出类型为 `McodeContextMode`。TUI CLI 的 `--mode` 选项调用 `parseContextMode` 做参数校验，并在 `resolveInteractiveLaunchRequest` 中要求 `--mode lightweight` 只能配合新建会话（抛出「requires a new Session」错误）。

`LIGHTWEIGHT_SESSION_PURPOSE` 是一个不可变标记 `'context-mode:lightweight'`，注释明确说明：轻量级 root Session 的目的是已持久化的，且**不会流入子会话**——子会话拥有自己的 task/side-session purpose。

#### SessionKind

会话种类：`Unknown(0)`、`Conversation(1)`、`Task(2)`、`Peek(3)`、`Channel(4)`、`Cron(5)`。`Peek`、`Channel`、`Cron` 属于非典型会话形态。

#### DriveNodeType / DriveNodeSource

`DriveNodeType`：`Folder(1)`、`File(2)`。  
`DriveNodeSource`：`UserUpload(1)`、`AgentDeliverable(2)`、`SystemGenerated(3)`。这两个枚举共同描述驱动节点的类型与数据来源，配合 `DriveNode` 视图进入结果同步与归档路径。

#### PluginInstallationPolicy

插件安装策略：`USER_MANAGED(1)`、`DEFAULT_INSTALLED_UNREMOVABLE(2)`。后者表示默认安装且不可卸载。

#### InstalledPluginSource

插件来源：`OFFICIAL(1)`、`LOCAL(2)`。**注意**：同一名字在该文件下既作为 `as const` 对象导出（`local.ts`），又以 TypeScript `enum` 形式再次声明（`runtime.ts`）。两处必须保持值一致，否则跨文件比较会失败。此处是协议耦合点之一。

#### PluginCapabilityType

能力类型：`APP(1)`、`MCP(2)`、`SKILL(3)`。同上，同时在 `runtime.ts` 中以 enum 重复声明，需同步维护。

#### SkillScope / SkillSourceType / SkillSortType

- `SkillScope`：`AGENT(1)`、`GLOBAL(2)`。
- `SkillSourceType`：`MINIMAX_OFFICIAL(1)`、`USER_CONTRIBUTION(2)`。
- `SkillSortType`：`USE_COUNT(1)`、`CREATE_TIME_ASC(2)`、`CREATE_TIME_DESC(3)`。
三者共同支撑 skills 注册、市场列表与排序逻辑。

#### MarketplaceCategory

市场分类，从 `OTHER(0)` 到 `EDUCATION(10)`，共 11 个取值。值 0 用于缺省分类，新增分类必须追加到末尾。

#### AgentCreationSource

Agent 创建来源：`UnknownCreationSource(0)`、`Manual(1)`、`Auto(2)`、`Builtin(3)`。该字段的语义稳定性对历史统计与回溯至关重要。

#### 其他本地枚举

除上述枚举外，`local.ts` 还定义了若干配套枚举，例如 `ScheduleKind`（`Recurring(0)`、`Once(1)`）、`PermissionReply`（`AllowOnce(0)`、`AllowAlways(1)`、`Deny(2)`）、`QuestionnaireSelectionMode`（`Single(0)`、`Multiple(1)`）、`QuestionnairePurpose`（`General(0)`、`Goal(1)`）、`QuestionnaireStatus`（`Pending(0)`、`Answered(1)`、`Expired(2)`、`Superseded(3)`、`Dismissed(4)`）。

#### 数值 enum 的向后兼容约定

所有数值 enum 的零值均为“未知/未设置”占位。遵循的规则是：

1. 已有值永不变更、永不删除。
2. 新增值只能追加到末尾。
3. 反序列器遇到未知数值时应降级为默认值（通常是 0），而不是抛错。
4. 如果某个值代表“业务上的空”，优先用 `string | undefined` + optional 字段表达；只有确实需要磁盘存储的稳定编码时才用数值 enum。

这些规则决定了 `local.ts` 中所有 `as const` 对象与 `type` 别名组合的写法——`type X = (typeof X)[keyof typeof X]` 既能提供字符串 key 的类型推导，又能拿到底层 number 的实际取值。

#### 三类对应位置

- **TUI 查询**：`local.ts` 中的 `GetMessagesInput`、`ListSessionInputSummariesInput`、`ForkSessionInput`、`EditSessionMessageInput`、`SendMessageInput`、`ResumeSessionInput`、`AbortSessionInput`、`SteerSessionInput` 等输入类型以及对应的 `*Result` 返回类型，构成 TUI 调用的契约骨架。
- **本地 SQLite schema**：`SessionMessageView`、`SessionToolCallView`、`SessionMessageUsageView`、`SessionMessageContextUsageView`、`SessionMessageActionDeltaView`、`SessionResultChangeView`、`SessionResultSyncView`、`SessionTurnResultView`、`SessionStreamFrameView`、`QueryCollapseView`、`SessionSourceRecordView`、`SessionSourceTurnView` 等视图类型直接映射持久化表的列结构（含 `msgId`、`turnId`、`baseRevisionId`、`cloudRevisionId`、`resourceDataVersion`、`createdAt` 等字段）。
- **CLI JSON 序列化**：`GetMessagesResult` 携带 `messages`、`nextCursor`、`lastMsgId`、`hasMore`、`todosJson`、`queryCollapseViews`、`turnResults`；`ListSessionInputSummariesResult` 携带 `summaries`、`total`、`nextCursor`、`hasMore`。JSON 串段（如 `todosJson`、`originJson`、`communicationInfosJson`、`rawJson`、`body_json`、`attrs_json`、`details_json`）统一使用字符串存储结构化负载，避免在视图中引入循环引用。

#### 活动状态映射流程图

```mermaid
flowchart TD
    Start(["输入: SessionActivityItem[]"]) --> CheckEmpty{"条目为空?"}
    CheckEmpty -->|是| Idle(["返回 SessionActivityState.Idle"])
    CheckEmpty -->|否| BuildMap["构建 STATE_BY_KIND 映射"]
    BuildMap --> ForEach["遍历每个条目"]
    ForEach --> WaitUser{"是否 waitsOnUser(item)?"}
    WaitUser -->|是| Waiting["临时取 WaitingForUser"]
    WaitUser -->|否| UseKind["按 SessionActivityKind 查映射表"]
    UseKind --> RunningAll{"全部为 Running?"}
    RunningAll -->|是| Running(["返回 SessionActivityState.Running"])
    RunningAll -->|否| HasWaiting{"存在 WaitingForUser?"}
    HasWaiting -->|是| Waiting(["返回 SessionActivityState.WaitingForUser"])
    HasWaiting -->|否| HasScheduled{"存在 Scheduled?"}
    HasScheduled -->|是| Scheduled(["返回 SessionActivityState.Scheduled"])
    HasScheduled -->|否| Idle2(["返回 SessionActivityState.Idle"])
```

**图表来源** 
- [activity-application.ts:547-621](file://packages/local-runtime-v2/src/application/session/activity-application.ts#L547-L621)

**节来源**
- [local.ts:1-200](file://packages/protocol/src/local.ts#L1-L200)
- [local.ts:389-500](file://packages/protocol/src/local.ts#L389-L500)
- [activity-application.ts:1-40](file://packages/local-runtime-v2/src/application/session/activity-application.ts#L1-L40)
- [cli/contract.ts:1-95](file://packages/tui/src/cli/contract.ts#L1-L95)

### runtime.ts：运行时协议类型

#### RUNTIME_EVENT_SCHEMA 与 CRON_REQUEST_SOURCE_HEADER

- `RUNTIME_EVENT_SCHEMA` 是字符串常量 `"archon.runtime.event.v1"`，作为 `IRuntimeEvent.schema` 的校验值，用于在事件通道上识别事件版本。
- `CRON_REQUEST_SOURCE_HEADER` 是字符串常量 `"X-Mavis-Cron-Request-Source"`，表示 cron 触发请求的来源标识头部。

#### ProtocolErrorCode

数值错误码覆盖请求无效、未找到、权限拒绝、冲突、超时、中止、运行时不可用、内部错误、用量超限（`USAGE_LIMIT_EXCEEDED = 42212`）、内部错误（`INTERNAL_ERROR = 50001`）、LLM 额度耗尽（`50110`）、LLM 限流（`50111`）、LLM 鉴权错误（`50112`）、LLM 上游错误（`50113`）、LLM 迁移错误（`50114`）、安全服务不可用（`50200`）、安全敏感（`50201`）、思维内容损坏（`CORRUPTED_THINKING = 60001`）。错误码集中在 `IProtocolError` 中，字段为 `code`、`message`、可选的 `details`。

#### PermissionPolicyType

权限策略：`ALWAYS_ALLOW(1)`、`ALWAYS_ASK(2)`、`DENY(3)`，映射到 `IPermissionPolicy.type`。

#### ThinkingLevel / ThinkingMode

- `ThinkingLevel`：`OFF(1)`、`MINIMAL(2)`、`LOW(3)`、`MEDIUM(4)`、`HIGH(5)`、`XHIGH(6)`。
- `ThinkingMode`：`SWITCHABLE(1)`、`FORCED_ON(2)`。
两者分别出现在 `IModelRef.thinking_level` 与 `IModelCapabilities.thinking_mode` 中，并由 `IThinkingBudgets`（`minimal`/`low`/`medium`/`high`）补充预算上限。

#### HookEvent / HookType

- `HookEvent`：`SESSION_START(1)`、`SESSION_END(2)`、`USER_PROMPT_SUBMIT(3)`、`PRE_TOOL_USE(4)`、`POST_TOOL_USE(5)`、`MESSAGE_COMPLETE(6)`、`STREAM_CHUNK(7)`、`STREAM_CHUNK_THRESHOLD(8)`。
- `HookType`：`SCRIPT(1)`、`PROMPT(2)`。
二者构成 `IHookRef` 的 `event` 与 `hook_type` 字段。

#### MemoryScope

内存作用域：`USER(1)`、`AGENT(2)`、`SESSION_LEGACY(3)`。注意 `SESSION_LEGACY` 命名带有 legacy 后缀，暗示这是一个历史遗留作用域，未来应逐步替换为前两者。

#### HostToolCapability

宿主工具能力集合：`SHELL(1)`、`MAVIS_BASE(2)`、`FILE(3)`、`MEMORY(4)`、`WEB(5)`、`OTHER(6)`、`BASE(7)`、`CONNECTOR(8)`。`BASE(7)` 与 `OTHER(6)` 是兜底/基础能力，用于聚合与降级判断。

#### AttachmentKind

附件种类：`FILE(0)`、`IMAGE(1)`、`VIDEO(2)`、`AUDIO(3)`。零值用于文件，与 `IAttachment.kind` 配合使用。

#### RuntimeActionType / RuntimeStopReasonType

- `RuntimeActionType`：`PERMISSION(1)`、`USER_QUESTION(2)`，用于 `IRuntimeAction.action_type`。
- `RuntimeStopReasonType`：`END_TURN(1)`、`REQUIRES_ACTION(2)`、`ERROR(3)`、`ABORT(4)`，配合 `IRuntimeStopReason` 的 `action_ids` 与 `message`。

#### RuntimeEventStatus / RuntimeEventType

- `RuntimeEventStatus`：`RUNNING(1)`、`WAITING_ACTION(2)`、`IDLE(3)`、`FAILED(4)`、`ABORTED(5)`、`COMPLETED(6)`。
- `RuntimeEventType`：`STREAM_RESP(1)`、`ACTION_REQUIRED(2)`、`SESSION_STATUS(3)`、`TURN_TERMINAL(4)`、`DEBUG_TRACE(5)`、`MESSAGE_PERSISTED(6)`。
这两个枚举是事件通道的主题轴：`type` 决定 payload 形状，`status` 指示当前生命周期状态。

#### SystemReminderFrequencyType

系统提醒频率：`FIRST_TURN_ONLY(1)`、`EVERY_TURN(2)`、`TURN_BACKOFF(3)`、`COOLDOWN(4)`、`ONE_SHOT(5)`，对应 `ISystemReminderFrequency.type` 与 `ISystemReminderEntry.frequency`。

#### 接口族

| 接口 | 关键字段 | 主要用途 |
| --- | --- | --- |
| `IPluginRef` | `name`、`version`、`data_oss_key`、`archive_sha256`、`content_digest`、`icon_url?`、`dark_icon_url?` | 描述一个待下载的插件包元信息 |
| `IPluginCapabilityProvenance` | `plugin_name`、`plugin_version?`、`source`、`capability_type`、`capability_name`、`icon_url?`、`dark_icon_url?` | 记录某项能力的来源，归因到具体插件 |
| `IProtocolError` | `code`、`message`、`details?` | 协议级错误载荷 |
| `IPermissionPolicy` | `type` | 全局/工具的权限策略 |
| `IModelCapabilities` | `support_image?`、`support_video?`、`max_*_bytes_inline?`、`max_attachments_count?`、`max_images_per_request?`、`support_files_api?`、`files_api_upload_endpoint?`、`files_api_ref_scheme?`、`files_api_file_id_ttl_sec?`、`thinking_mode?` | 模型能力与文件 API 端点 |
| `IThinkingBudgets` | `minimal?`、`low?`、`medium?`、`high?` | 各思考等级的 token 预算上限 |
| `IModelRef` | `provider`、`model_id`、`thinking_level?`、`base_url?`、`api_key?`、`capabilities?`、`context_window?`、`max_tokens?`、`api?`、`npm?`、`thinking_off_behavior?`、`thinking_effort?`、`thinking_budgets?` | 模型引用 |
| `IToolConfig` | `capability`、`enabled?`、`permission_policy?`、`connector_tools?` | 工具开关与权限 |
| `IConnectorToolConfig` | `provider`、`provider_tool_name`、`runtime_tool_name`、`description`、`input_schema_json`、`output_schema_json?`、`agent_tool_mode?` | Connector 工具映射与 schema |
| `ISkillRef` | `name`、`description?`、`agent_id?`、`data_oss_key?`、`mutable?`、`global?` | Skill 引用 |
| `ISkillUsage` | `use_count`、`last_used_at_ms` | Skill 使用计数 |
| `IHookRef` | `name`、`event`、`hook_type`、`description?`、`priority?`、`matcher?`、`timeout_ms?`、`body`、`enabled?`、`hook_id?` | Hook 绑定 |
| `IMemoryPolicy` / `IMemoryTopicFile` | `enabled`、`inject_brief?`、`inject_relevant?`、`enable_topics?`、`scope`、`content?`、`summary?`、`daily_digest?`、`topic_files?` | 记忆策略与主题文件 |
| `ITeamConfig` | `enable` | 团队功能开关 |
| `ISubagentTypeConfig` | `type`、`description?`、`system_prompt?`、`model?`、`tools?`、`hidden?` | 子代理类型 |
| `ISystemReminderFrequency` / `ISystemReminderThresholds` / `ISystemReminderEntry` | `type`、`intervals?`、`reset_on_compaction?`、`milliseconds?`、`rotate_threshold_factor?`、`rotate_threshold_cap?`、`todo_reminder_interval_turns?`、`cooldown_ms?`、`name`、`critical` | 系统提醒 |
| `IEvalCaptureConfig` | `enabled`、`sample_rate?` | 评估采样 |
| `IAgentConfig` | `system_prompt`、`model`、`tools`、`skills`、`hooks?`、`permission_policy?`、`team?`、`title?`、`description?`、`memories?`、`persona?`、`display_name?`、`timezone?`、`locale?`、`agent_id?`、`system_reminders?`、`subagent_types?`、`creation_source?`、`eval_capture?`、`background_task_enabled?`、`plugins?`、`tool_list_authoritative?`、`agent_role?`、`project_name?`、`ptc_enabled?`、`skill_usage?`、`ask_user_policy?` | Agent 完整配置 |
| `IRuntimeUsage` | `input_tokens?`、`output_tokens?`、`total_tokens?`、`context_window?`、`cache_read?`、`cache_write?`、`thinking_duration_ms?`、`cost?` | Token 消耗统计 |
| `IRuntimeAction` | `action_id`、`action_type`、`tool_call_id?`、`presentation_json?` | 需要用户介入的动作 |
| `IRuntimeStopReason` | `type`、`action_ids?`、`message?` | 停止原因 |
| `IRuntimeDebugTrace` | `phase`、`level`、`message`、`span_id?`、`parent_span_id?`、`duration_ms?`、`attrs_json?`、`details_json?` | 调试追踪 |
| `IRuntimeEventPayload` | `stream_resp?`、`action_ids?`、`actions?`、`status?`、`stop_reason?`、`usage?`、`error?`、`trace?`、`message_id?`、`body_json?`、`runtime_kind?` | 事件载荷联合体 |
| `IAttachment` | `file_oss_key?`、`file_url?`、`kind?`、`mime_type?`、`file_name?` | 运行时附件 |
| `IRuntimeEvent` | `schema`、`event_id`、`session_id`、`turn_id?`、`runtime_seq?`、`type`、`payload` | 运行时事件根对象 |

#### 只在协议侧使用 vs 需下发给 agent 进程的字段

- **仅在协议侧使用（不随消息下发）**：枚举定义本身（`ProtocolErrorCode`、`PermissionPolicyType`、`ThinkingLevel`、`ThinkingMode`、`HookEvent`、`HookType`、`MemoryScope`、`HostToolCapability`、`AttachmentKind`、`RuntimeActionType`、`RuntimeStopReasonType`、`RuntimeEventStatus`、`RuntimeEventType`、`AgentToolMode`、`SystemReminderFrequencyType`）以及 `IPluginCapabilityProvenance` 这类溯源信息。它们的存在是为了让发送方与接收方对同一数值有共同语义，属于**类型层**而非**传输层**。
- **需随消息下发（JSON 序列化后入网络或进程间 IO）**：`IRuntimeEvent` 及其 `IRuntimeEventPayload` 的所有字段（`schema`、`event_id`、`session_id`、`turn_id`、`runtime_seq`、`type`、`payload`）；`IModelRef` 下的 `provider`、`model_id`、`thinking_level`、`base_url`、`api_key`、`capabilities`、`context_window`、`max_tokens`、`api`、`npm`、`thinking_off_behavior`、`thinking_effort`、`thinking_budgets`；`IToolConfig` 及嵌套的 `IConnectorToolConfig`；`ISkillRef`、`IHookRef`、`IMemoryPolicy`、`ISystemReminderEntry`、`IAgentConfig` 的全量字段；`IRuntimeUsage`；`IRuntimeAction`；`IRuntimeStopReason`；`IRuntimeDebugTrace`；`IProtocolError`；`IPermissionPolicy`；`IAttachment`。
- **半下发（仅下发必要子集）**：`IModelCapabilities` 的布尔与阈值字段在能力协商时被下发，但 `files_api_upload_endpoint`、`files_api_ref_scheme`、`files_api_file_id_ttl_sec` 属于服务端配置，应在能力探测后缓存，不必每次事件都携带。

#### 运行时事件结构图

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
        +string[] action_ids
        +IRuntimeAction[] actions
        +RuntimeEventStatus status
        +IRuntimeStopReason stop_reason
        +IRuntimeUsage usage
        +IProtocolError error
        +IRuntimeDebugTrace trace
        +string message_id
        +string body_json
        +string runtime_kind
    }
    class IRuntimeAction {
        +string action_id
        +RuntimeActionType action_type
        +string tool_call_id
        +string presentation_json
    }
    class IRuntimeStopReason {
        +RuntimeStopReasonType type
        +string[] action_ids
        +string message
    }
    class IRuntimeUsage {
        +number input_tokens
        +number output_tokens
        +number total_tokens
        +number context_window
        +number cache_read
        +number cache_write
        +number thinking_duration_ms
        +number cost
    }
    class IProtocolError {
        +ProtocolErrorCode code
        +string message
        +string details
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
    IRuntimeEventPayload --> IRuntimeAction : "可能包含"
    IRuntimeEventPayload --> IRuntimeStopReason : "可能包含"
    IRuntimeEventPayload --> IRuntimeUsage : "可能包含"
    IRuntimeEventPayload --> IProtocolError : "可能包含"
    IRuntimeEventPayload --> IRuntimeDebugTrace : "可能包含"
```

**图表来源** 
- [runtime.ts:180-417](file://packages/protocol/src/runtime.ts#L180-L417)

**节来源**
- [runtime.ts:1-200](file://packages/protocol/src/runtime.ts#L1-L200)
- [runtime.ts:200-417](file://packages/protocol/src/runtime.ts#L200-L417)

### 跨进程通信：payload 校验与版本号演进

#### 校验位置

协议包本身不引入 Zod 或 TypeBox，因此 payload 校验发生在调用方：

1. **运行时事件根校验**：`IRuntimeEvent.schema` 应与 `RUNTIME_EVENT_SCHEMA` 严格相等，否则丢弃该条事件。这是最外层的版本守卫。
2. **`type` / `payload` 形状校验**：根据 `IRuntimeEventType` 分派到不同的字段簇（`stream_resp`、`actions`、`status`、`stop_reason`、`usage`、`error`、`trace`、`message_id`、`body_json`、`runtime_kind`），在投递给观察器前完成必检字段判别。
3. **错误与停止原因校验**：`IProtocolError.code` 必须在 `ProtocolErrorCode` 的已知集合内，否则记录诊断而不中断事件流。
4. **本地视图校验**：`SessionMessageView`、`SessionToolCallView`、`SessionResultSyncView` 等在落盘前做必填字段检查，失败走 `SessionStreamErrorBody`（`sseErrorCode`、`code`、`key`、`message`、`detail`）上报。

#### 版本号演进规则

- **字符串版本次之**：`RUNTIME_EVENT_SCHEMA` 是唯一的版本号载体，每次破坏性改动才升级。
- **数值枚举不可重分配**：所有 `ProtocolErrorCode`、`RuntimeEventType`、`RuntimeEventStatus`、`RuntimeActionType`、`RuntimeStopReasonType`、`PermissionPolicyType`、`ThinkingLevel`、`HookEvent`、`MemoryScope`、`HostToolCapability`、`AttachmentKind`、`HookType`、`AgentToolMode`、`SystemReminderFrequencyType` 的值都必须保持稳定。新增只能追加，废弃只能改为带 `legacy` 后缀的替代枚举。
- **字段新增用 optional**：所有新增字段一律带 `?`，旧实现收到未知字段直接忽略。
- **旧值语义稳定**：新增枚举值不能改变既有值的含义，也不能复用已被废弃的值。例如 `MemoryScope.SESSION_LEGACY` 明确保留了历史语义，便于新老实现共存。

#### protocol 包与 tui / local-runtime-v2 的版本耦合注意事项

- `package.json` 的 `types` 字段指向源码 `./src/index.ts`，`imports` 指向 `./dist/index.js`；`./local` 子路径同理。这意味着开发期直接引用 `.ts`，生产构建产物分离，双方必须保持 `exports` 的两条路径对齐。
- `local.ts` 中的 `SessionActivityState`、`InstalledPluginSource` 被 `local-runtime-v2` 的 `service/turn-system/index.ts` 直接 re-export 给外部契约层，形成「协议 → 运行时服务层 → 应用层」的传递链。任何枚举值修改都会连锁影响该 re-export 点与 consumer 的 `Record<SessionActivityKind, SessionActivityState>` 映射。
- `ConversationApplication` 把 `TurnContinuationState` 作为 alias (`TurnContinuationStateView`) 引入，说明同一枚举在不同分层可能有不同的命名视角，但底层数值必须一致。
- `tui/src/cli/contract.ts` 通过 `McodeContextMode` 做 CLI 参数校验，新增上下文模式需要在 `MCODE_CONTEXT_MODES`、CLI `argParser`、以及启动路径中三处同步。

**节来源**
- [runtime.ts:1-10](file://packages/protocol/src/runtime.ts#L1-L10)
- [runtime.ts:12-30](file://packages/protocol/src/runtime.ts#L12-L30)
- [turn-system/index.ts:1-30](file://packages/local-runtime-v2/src/service/turn-system/index.ts#L1-L30)
- [cli/contract.ts:1-95](file://packages/tui/src/cli/contract.ts#L1-L95)

## 依赖关系分析

```mermaid
graph LR
    PROTO["协议包<br/>@mavis/protocol"]
    PROTO_RT["runtime.ts"]
    PROTO_LOC["local.ts"]

    TUI_CLI["tui/cli/contract.ts"]
    TUI_ADAPTER["tui/runtime/adapter.ts"]
    TUI_PROJ["tui/controller/projection/*.ts"]

    RTV2_INDEX["local-runtime-v2/turn-system/index.ts"]
    RTV2_ACT["activity-application.ts"]
    RTV2_CONV["conversation-application.ts"]

    LOCAL_RT["local-runtime/* 单元测试"]

    TUI_CLI --> PROTO_LOC
    TUI_ADAPTER --> PROTO_RT
    TUI_ADAPTER --> PROTO_LOC
    TUI_PROJ --> PROTO_LOC

    RTV2_INDEX --> PROTO_LOC
    RTV2_INDEX --> PROTO_RT
    RTV2_ACT --> PROTO_LOC
    RTV2_CONV --> PROTO_LOC

    LOCAL_RT --> PROTO_RT
```

**图表来源** 
- [cli/contract.ts:1-15](file://packages/tui/src/cli/contract.ts#L1-L15)
- [turn-system/index.ts:1-30](file://packages/local-runtime-v2/src/service/turn-system/index.ts#L1-L30)
- [activity-application.ts:1-10](file://packages/local-runtime-v2/src/application/session/activity-application.ts#L1-L10)

依赖特征总结：

- **单向依赖**：消费者依赖 `@mavis/protocol`，协议包自身无任何反向依赖，保证了契约的纯净性与可测试性。
- **低耦合**：`index.ts` 只 re-export 运行时类型，本地会话类型需显式引入，减少了无意间的循环引用风险。
- **耦合点集中在枚举值**：`InstalledPluginSource` 与 `PluginCapabilityType` 在 `local.ts`（`as const` 对象）与 `runtime.ts`（TS enum）两处重复定义，是容易出错的耦合点，应保持数值完全一致。

**节来源**
- [index.ts:1-1](file://packages/protocol/src/index.ts#L1-L1)
- [local.ts:100-190](file://packages/protocol/src/local.ts#L100-L190)
- [runtime.ts:8-20](file://packages/protocol/src/runtime.ts#L8-L20)

## 性能考虑

- **会话活动树裁剪**：`activity-application.ts` 中定义了 `SESSION_ACTIVITY_MAX_SESSIONS = 64` 的上界，注释说明每轮查询会对树执行多次读取与一次队列写事务，自动化客户端每秒轮询一次，该上界直接限制了单次状态查询对运行时的压力。
- **分页游标**：`GetMessagesResult`、`ListSessionInputSummariesResult`、`ListSessionSourceHistoryResult` 均提供 `nextCursor` 与 `hasMore`，避免一次性拉取整棵历史树。
- **字节数限制**：`GetMessagesInput.toolResultInlineBytes` 与 `includeAttachmentReadUrls` 用于控制内联结果大小与附件 URL，防止大体积附件阻塞 SSE 流。
- **Token 统计**：`IRuntimeUsage` 与 `SessionMessageUsageView`、`SessionTokenUsageSummaryView`、`SessionTokenUsageRowView` 提供了多粒度的用量度量，可用于计费与限流决策。
- **JSON 字符串化负载**：大量字段以 `*_json` 结尾（如 `todosJson`、`originJson`、`body_json`、`attrs_json`、`details_json`），避免在视图层引入深层对象图，降低序列化开销与循环引用风险。

[本节为通用性能指导，不涉及具体文件分析]

## 故障排查指南

常见故障点与定位方法：

1. **事件无法识别**
   - 现象：SSE 事件中收到的 `type` 不在已知集合，或 `schema !== RUNTIME_EVENT_SCHEMA`。
   - 定位：检查 `IRuntimeEvent.payload` 是否为空对象，确认 `RuntimeEventType` 与 `IProtocolError.code` 是否在最新枚举范围内。若为未知值，应降级处理而非抛错，以保证回放链路不断裂。
   
2. **历史会话状态异常**
   - 现象：旧版本读出的 `SessionActivityState`、`TurnContinuationState`、`SessionKind` 出现意料之外的分支。
   - 定位：核对 `local.ts` 中各枚举的数值是否与旧快照中存储的值一致。若曾调整过序号，说明违反了「数值 enum 不可重分配」约定，需修复反序列器的降级逻辑。

3. **插件来源不一致**
   - 现象：`InstalledPluginSource` 与 `PluginCapabilityType` 在 `local.ts` 与 `runtime.ts` 两处取值不一致，导致比较失败或归属判定错误。
   - 定位：对照两处文件的 `as const` 对象与 enum 声明，确保 `OFFICIAL=1`、`LOCAL=2`、`APP=1`、`MCP=2`、`SKILL=3` 完全一致。

4. **CLI 模式参数报错**
   - 现象：传入 `--mode lightweight` 时报「requires a new Session」。
   - 定位：检查 `resolveInteractiveLaunchRequest` 中的条件判断，确认是否同时指定了 `--session`、`--resume`、`--continue` 或选择了会话选择器。

5. **活动状态显示 Idle 而非 Running**
   - 现象：`getActivityStateFromItem` 返回 `Idle`。
   - 定位：确认 `STATE_BY_KIND` 映射表是否覆盖了新的 `SessionActivityKind`；检查 `waitsOnUser(item)` 的返回值是否符合预期；确认是否有 `Unknown` 类型的条目落入默认分支。

6. **Cron 请求来源不可信**
   - 现象：cron 触发的任务来源被拒绝。
   - 定位：确认请求头 `X-Mavis-Cron-Request-Source` 是否被转发到运行时侧，值是否符合白名单。

**节来源**
- [runtime.ts:12-30](file://packages/protocol/src/runtime.ts#L12-L30)
- [runtime.ts:100-180](file://packages/protocol/src/runtime.ts#L100-L180)
- [local.ts:100-190](file://packages/protocol/src/local.ts#L100-L190)
- [activity-application.ts:547-621](file://packages/local-runtime-v2/src/application/session/activity-application.ts#L547-L621)
- [cli/contract.ts:80-139](file://packages/tui/src/cli/contract.ts#L80-L139)

## 结论

`@mavis/protocol` 以极小的代码体量承载了 Mavis 多条进程间通路的类型契约。其设计要点可归纳为：

1. **两层类型清晰解耦**：`index.ts` 只暴露运行时协议类型，本地会话视图通过 `./local` 显式引入，形成明确的消费边界。
2. **数值枚举承载持久化语义**：所有数值型 enum 都以 0 作为未知占位，新增值必须追加到末尾，保证离线历史可读。这是该包最重要的约定，也是所有向后兼容问题的根源所在。
3. **运行时事件以 schema 为版本门控**：`RUNTIME_EVENT_SCHEMA` 唯一标识协议版本，字段扩展一律 optional，未知字段忽略。
4. **枚举重复定义需谨慎**：`InstalledPluginSource` 与 `PluginCapabilityType` 在 `local.ts` 与 `runtime.ts` 两处重复定义，必须同步维护，这是协议包中最易引入漂移的位置。
5. **下游耦合面可控**：`tui` 与 `local-runtime-v2` 仅通过 `@mavis/protocol` 的有限几个类型入口建立联系，枚举变动的影响范围可以被 `service/turn-system/index.ts` 与 `conversation-application.ts` 两个 re-export/alias 点精确定位。

新增字段与枚举时应遵循「schema 升级 → 数值追加 → optional 字段 → 反序列器降级」的四步流程，以避免破坏已保存会话的回放与 TUI 查询。

[本节为总结性内容，不涉及具体文件分析]