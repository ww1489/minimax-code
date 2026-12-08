# Application/Service/Layered 三层架构

<cite>
**本文引用的文件**   
- [runtime.ts](file://packages/local-runtime-v2/src/runtime.ts)
- [services.ts](file://packages/local-runtime-v2/src/services.ts)
- [application/index.ts](file://packages/local-runtime-v2/src/application/index.ts)
- [application/initialize.ts](file://packages/local-runtime-v2/src/application/initialize.ts)
- [application/session/runtime-services-lifecycle.ts](file://packages/local-runtime-v2/src/application/session/runtime-services-lifecycle.ts)
- [application/session/runtime-session-composition.ts](file://packages/local-runtime-v2/src/application/session/runtime-session-composition.ts)
- [service/session-system/index.ts](file://packages/local-runtime-v2/src/service/session-system/index.ts)
- [service/session-system/owner.ts](file://packages/local-runtime-v2/src/service/session-system/owner.ts)
- [service/turn-system/index.ts](file://packages/local-runtime-v2/src/service/turn-system/index.ts)
- [infra/db/client.ts](file://packages/local-runtime-v2/src/infra/db/client.ts)
- [infra/db/initialize.ts](file://packages/local-runtime-v2/src/infra/db/initialize.ts)
- [infra/event-bus/index.ts](file://packages/local-runtime-v2/src/infra/event-bus/index.ts)
- [infra/runtime-owner/identity.ts](file://packages/local-runtime-v2/src/infra/runtime-owner/identity.ts)
- [package.json](file://packages/local-runtime-v2/package.json)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心入口与启动顺序](#核心入口与启动顺序)
4. [三层职责边界](#三层职责边界)
5. [应用门面层分析](#应用门面层分析)
6. [可插拔服务层分析](#可插拔服务层分析)
7. [基础设施层分析](#基础设施层分析)
8. [依赖关系分析](#依赖关系分析)
9. [性能与并发考虑](#性能与并发考虑)
10. [最小可用组合示例](#最小可用组合示例)
11. [新增自定义服务的扩展方法](#新增自定义服务的扩展方法)
12. [失败回收与启停语义](#失败回收与启停语义)
13. [故障排查指南](#故障排查指南)
14. [结论](#结论)

## 引言

本地运行时代 v2 采用明确的三层架构：最外层为 `application/` 面向业务场景的应用门面，中间层为 `service/` 中按能力切分的可插拔服务，最内层为 `infra/` 中的数据库、事件总线、调度器、文件持久化等共享基础设施。

整个运行时由 `createLocalRuntimeHostV2Internal` 负责串联布局迁移、数据库初始化、Agent owner 创建、运行时服务装配和 V1 兼容性桥接；服务装配集中在 `createRuntimeServices` 和 `prepareRuntimeServices`，最终通过 `initializeApplications` 暴露会话查询、内容、生命周期、队列等稳定用例。这种分层使上层 API 消费者无需感知数据库 schema、迁移历史、进程租约或后台资源释放细节。

## 项目结构

`@mavis/local-runtime-v2` 包以源码目录组织为四层：

| 目录 | 主要职责 | 典型出口 |
|---|---|---|
| `src/runtime.ts` | 产品宿主创建、阶段耗时记录、V1/V2 双路径控制流 | `createLocalRuntimeHostV2` |
| `src/services.ts` | 运行时服务图构建、就绪与关闭顺序编排、兼容层参数准备 | `prepareRuntimeServices`、`createRuntimeServices` |
| `src/application/` | 会话、对话、队列、Agent、事件总线等业务操作门面 | `initializeApplications`、`ApplicationMetricsClient` |
| `src/service/` | 会话系统、回合系统、模型系统、插件、MCP、计划、沙箱等能力 | `SessionSystemOwner`、`TurnSystemOwner`、`ModelSystemOwner` |
| `src/infra/` | SQLite client、迁移、schema、事件总线、调度器、SSE、存储清理、键控队列 | `EventBus`、`DatabaseClient`、`SchedulerClient` |
| `src/compat/v1/` | 与本地运行时代 v1 的协议及会话兼容层 | `V1RuntimeCompatibility` |
| `src/background-runtime.ts` | 后台任务与环境隔离 | `createBackgroundRuntime` |
| `src/local/` | CLI/宿主契约 | `createCliService`、`host-contract.ts` |

```mermaid
graph TB
    Host["本地运行时代 v2 产品宿主<br/>runtime.ts"]
    Services["运行时服务装配<br/>services.ts"]
    Application["应用门面<br/>application/*.ts"]
    Service["可插拔服务<br/>service/*"]
    Infra["基础设施<br/>infra/*"]
    PackageExports["包导出契约<br/>package.json"]

    Host --> Services
    Services --> Application
    Services --> Service
    Application --> Service
    Service --> Infra
    Application --> Infra
    Services --> PackageExports
    Application --> PackageExports
```

**图表来源**  
- [runtime.ts:95-230](file://packages/local-runtime-v2/src/runtime.ts#L95-L230)
- [services.ts:390-720](file://packages/local-runtime-v2/src/services.ts#L390-L720)
- [package.json:5-35](file://packages/local-runtime-v2/package.json#L5-L35)

**本节源文件**
- [runtime.ts:1-230](file://packages/local-runtime-v2/src/runtime.ts#L1-L230)
- [services.ts:1-120](file://packages/local-runtime-v2/src/services.ts#L1-L120)
- [package.json:1-35](file://packages/local-runtime-v2/package.json#L1-L35)

## 核心入口与启动顺序

### 从 `createLocalRuntimeHostV2Internal` 开始

`createLocalRuntimeHostV2` 是公开入口，内部委托给 `createLocalRuntimeHostV2Internal`。该函数承担以下顺序职责：

1. 创建 V1 兼容性对象，并判断当前调用者是否拥有 v2 运行时。
2. 检测根目录硬链接发布能力。
3. 执行 layout migration，把旧数据布局迁移到目标 v2 位置。
4. 打开 `DatabaseClient`。
5. 调用 `initializeDatabase`，完成备份、迁移、回退恢复和 schema 一致性检查。
6. 使用数据库实例创建 Agent runtime owner。
7. 根据是否属于 v2 owner，选择 `prepareRuntimeServices` 或跳过预处理。
8. 使用 prepared services 构造 V1 宿主。
9. 若处于 v2 owner 模式，则进入 `initializeOwnerRuntime`，最终调用 `createRuntimeServices`。
10. 将 CLI service、通知回调、`close` 和 ready 状态封装成对外 `CreatedLocalRuntimeHost`。

```mermaid
flowchart TD
    Start["进入 createLocalRuntimeHostV2Internal"] --> AssertHardLink["校验根目录硬链接支持"]
    AssertHardLink --> LayoutMigration["执行布局迁移"]
    LayoutMigration --> DatabaseOpen["打开 DatabaseClient"]
    DatabaseOpen --> InitializeDatabase["运行数据库备份和迁移"]
    InitializeDatabase --> PrepareOwner["创建 Agent Runtime Owner"]
    PrepareOwner --> Prepared{"是否为 v2 owner？"}
    Prepared -->|否| CreateV1["构造 V1 宿主"]
    Prepared -->|是| RunServices["调用 prepareRuntimeServices 与 createRuntimeServices"]
    RunServices --> BindPorts["绑定 Agent 管理端口和探测探针"]
    BindPorts --> ChannelStart["启动频道子系统"]
    CreateV1 --> PublishReady["报告启动时序并发布 ready"]
    ChannelStart --> PublishReady
    PublishReady --> ReturnHost["返回 CreatedLocalRuntimeHost"]
```

**图表来源**  
- [runtime.ts:145-330](file://packages/local-runtime-v2/src/runtime.ts#L145-L330)

### 启动时序关键约束

| 阶段 | 前置条件 | 后续影响 |
|---|---|---|
| 布局迁移 | 必须早于正式 v2 目标被写入 | 所有依赖旧布局的行为都要经过该门控 |
| 数据库打开 | 仅需要数据目录和可选 sqlite3 模块路径 | 所有服务都持有同一个 `DatabaseClient` 引用 |
| 数据库初始化 | 已完成数据备份与 pending migration 计算 | 提供已恢复 legacy session、禁用 cron、project preference 修复结果 |
| Agent owner | 需要数据库句柄和数据目录 | 后续 service graph 读取 Agent 定义和项目路由 |
| 运行服务 | 需要 db、dataDir、runtimeOwnerKind、event bus、agent service | 决定 turnSystem、cron、plugin、mcp 能否成功创建 |
| 应用组装 | 需要 sessionSystem、turn、queue、attachmentRegistration | 暴露 `session` 和 `queue` 两套应用接口 |
| 频道启动 | v2 owner 时等待内置 Agent 定义就绪 | 非 v2 owner 仍遵循 fail-closed 契约 |

**本节源文件**
- [runtime.ts:95-170](file://packages/local-runtime-v2/src/runtime.ts#L95-L170)
- [runtime.ts:170-330](file://packages/local-runtime-v2/src/runtime.ts#L170-L330)
- [infra/db/initialize.ts:72-160](file://packages/local-runtime-v2/src/infra/db/initialize.ts#L72-L160)

## 三层职责边界

### 应用门面层

`application/` 不直接持有底层连接、锁或数据库事务。它负责把服务能力和外部协议组合成稳定的用例：

- **会话应用**：会话生命周期、删除保护、消息列表、内容查询、差异对比、会话级查询、对话变更。
- **队列应用**：消息入队、附件注册、队列更新投影。
- **Agent 应用**：Agent 主会话端口、子代理、目标验证、权限、浏览器使用组合。
- **事件总线应用**：全局事件发布者、订阅者和最佳努力投递。
- **会话上下文**：透传 `ApplicationContext`，保持传输无关。

**本节源文件**
- [application/initialize.ts:1-185](file://packages/local-runtime-v2/src/application/initialize.ts#L1-L185)
- [application/context.ts:1-4](file://packages/local-runtime-v2/src/application/context.ts#L1-L4)
- [application/index.ts:1-125](file://packages/local-runtime-v2/src/application/index.ts#L1-L125)

### 可插拔服务层

`service/` 以“每个能力一个目录”的方式组织，大多数服务遵循统一的三文件约定：

| 文件 | 职责 |
|---|---|
| `index.ts` | 对外类型、创建入口、owner 聚合 |
| `initialize.ts` | 生命周期初始化与 close 收敛 |
| `contracts.ts` 或独立契约文件 | 服务调用契约和错误类型 |
| `composition.ts` | 与运行时服务图的装配点 |

代表性服务包括 `session-system`、`turn-system`、`model-system`、`plugin-system`、`mcp`、`cron`、`sandbox`、`plan`、`pin`、`channel-system`、`content-safety`、`browser-use`、`workspace`、`canvas`、`llm-context-inspector`、`background-bash`、`prompt-config`。

### 基础设施层

`infra/` 是横向支撑层：

- `db/`：SQLite 客户端、schema 定义、迁移脚本、回退恢复、偏好值、写入事务。
- `event-bus/`：进程内、只内存、闭后丢弃的 fan-out 事件通道。
- `runtime-owner/`：进程实例 ID、租约、存活判断与泄露告警。
- `scheduler/`：受运行时背景环境托管的计划任务。
- `sse/`：服务端事件推送和订阅登记。
- `logging/`：运行时日志与指标桥接。
- `storage-retention/`：日志与存储回收策略。
- `file/`：原子写、canonical history JSON/JSONL 版本。
- `util/keyed-operation-queue.ts`：键控并发队列。

**本节源文件**
- [service/session-system/index.ts:1-54](file://packages/local-runtime-v2/src/service/session-system/index.ts#L1-L54)
- [service/session-system/owner.ts:161-260](file://packages/local-runtime-v2/src/service/session-system/owner.ts#L161-L260)
- [infra/event-bus/index.ts:1-50](file://packages/local-runtime-v2/src/infra/event-bus/index.ts#L1-L50)
- [infra/runtime-owner/identity.ts:40-200](file://packages/local-runtime-v2/src/infra/runtime-owner/identity.ts#L40-L200)

## 核心入口与启动顺序

### 服务装配总流程

`services.ts` 暴露两个最重要的构建入口：

- `prepareRuntimeServices({ db, runtimeOwnerKind })`：在构造 V1 宿主前运行，预创建 Skill 开关、legacy credential migration receipt 与 CLI sunset notice。
- `createRuntimeServices(options)`：真正装配完整的运行时服务图，产出 `RuntimeServices`。

`createRuntimeServices` 的执行阶段可以概括为：

```mermaid
flowchart TD
    ResolveCompat["解析兼容层选项"]
    Prepare["prepareRuntimeServices 预构建"]
    Sandbox["初始化沙箱"]
    Inspector["创建运行时 LLM 上下文检查器"]
    GlobalEvent["构造全局事件写入器"]
    Workspace["创建 Workspace"]
    Safety["初始化内容安全服务"]
    PromptSupport["初始化 Prompt 支持"]
    SessionComposition["创建生产会话 composition"]
    SessionSystem["初始化 SessionSystem"]
    TurnSystem["初始化 TurnSystem"]
    Applications["组装应用门面"]
    Lifecycle["创建服务就绪与关闭生命周期"]

    ResolveCompat --> Prepare --> Sandbox --> Inspector --> GlobalEvent --> Workspace --> Safety --> PromptSupport --> SessionComposition --> SessionSystem --> TurnSystem --> Applications --> Lifecycle
```

**图表来源**  
- [services.ts:440-640](file://packages/local-runtime-v2/src/services.ts#L440-L640)

### 服务初始化与关闭顺序

服务层的 `RuntimeServicesLifecycle` 同时维护就绪序列与关闭序列：

**就绪顺序**

1. 准备运行启动并绑定全局事件发布器。
2. 启动 Cron ready（如启用）。
3. 对缺失的 plan lifecycle 做重启恢复排程。
4. 启动 Agent 后台恢复，并在内置 Agent 定义持久就位后 resolve `builtinAgentDefinitionsReady`。

**关闭顺序**

1. 标记 `closed = true`，阻止继续消费未启动的资源。
2. 终止后台 Agent 恢复。
3. 依次关闭 sandbox、workspace、plan、mcp、plugin、turn system、cron、会话系统、Browser Use。
4. 每次关闭捕获异常，不会因单个服务 close 失败掩盖其他服务的失败。

**本节源文件**
- [application/session/runtime-services-lifecycle.ts:40-200](file://packages/local-runtime-v2/src/application/session/runtime-services-lifecycle.ts#L40-L200)
- [services.ts:570-640](file://packages/local-runtime-v2/src/services.ts#L570-L640)

## 应用门面层分析

### `initializeApplications` 的输出结构

`initializeApplications(options)` 不接受聚合转发外壳，而是直接构建一组命名应用：

| 名称 | 类型 | 主要用途 |
|---|---|---|
| `session.query` | `SessionQueryApplication` | 会话列表与树查询 |
| `session.content` | `SessionContentApplication` | 消息、来源、文件、引用折叠、输入摘要和用法 |
| `session.lifecycle` | `SessionLifecycleApplication` | 创建、归档、删除、插件钩子围栏 |
| `session.root` | `SessionRootApplication` | 根会话、事实投影、最佳努力失败回调 |
| `session.diff` | `SessionDiffApplication` | 基于兼容性能力的会话差异 |
| `session.conversationMutation` | `SessionConversationMutationApplication` | 会话级对话变更编排 |
| `queue` | `QueueApplication` | 用户消息入队、附件注册、模型覆盖 |

**本节源文件**
- [application/initialize.ts:20-185](file://packages/local-runtime-v2/src/application/initialize.ts#L20-L185)

### 会话删除与任务子会话保护

`initializeApplications` 把任务子会话删除策略封装进生命周期应用：

- 先递归列出任务子会话。
- 逐个校验删除许可。
- 通过 `turn.sessionDeletion` 触发回合侧清理。
- 最后调用 `deletion.deleteSession`。

```mermaid
flowchart TD
    DeleteRequest["请求删除会话"] --> ListChildren["列举任务子会话"]
    ListChildren --> HasChild{"存在待删除子会话？"}
    HasChild -->|否| SingleDelete["调用 deleteSingleSession"]
    HasChild -->|是| AssertPermit["逐个校验删除许可"]
    AssertPermit --> Recurse["递归处理子任务会话"]
    Recurse --> SingleDelete
    SingleDelete --> TurnDeletion["turn.sessionDeletion(sessionId, cleanup)"]
    TurnDeletion --> CleanupChildren["清理任务子会话"]
    CleanupChildren --> RepoDelete["deletion.deleteSession(sessionId)"]
```

**图表来源**  
- [application/initialize.ts:85-140](file://packages/local-runtime-v2/src/application/initialize.ts#L85-L140)

### 队列应用与附件注册

队列应用接收 `committed` 队列、附件注册表和 `toQueuedMessageInput` 等 wire 工具。这样上层 HTTP 或服务调用只需关注消息输入，不必理解会话内部消息格式。

**本节源文件**
- [application/initialize.ts:140-185](file://packages/local-runtime-v2/src/application/initialize.ts#L140-L185)

## 可插拔服务层分析

### `RuntimeServices` 暴露面

`RuntimeServices` 是一个强类型能力聚合体，包含：

| 分组 | 字段 | 说明 |
|---|---|---|
| Agent | `agent`、`modelSystem`、`modelProviderApplication` | Agent owner、模型系统与模型提供者应用 |
| 会话 | `sessionSystem`、`applications`、`conversation` | 会话系统、业务应用和对话门面 |
| 执行 | `turnSystem`、`sandbox`、`browserUse` | 回合系统、本地沙箱与浏览器自动化 |
| 运维 | `plugin`、`mcp`、`schedule`、`cron` | 插件、MCP、计划任务与定时任务 |
| 配置 | `globalInstructions`、`composerSendBehavior`、`pinService`、`agentFavorites` | 全局指令、发送行为、置顶与会话收藏 |
| 生命周期 | `ready()`、`close()`、`builtinAgentDefinitionsReady` | 就绪与退出契约 |
| Electron | `channelSystem`、`llmContextInspector`、`sessionActivity` | 桌面端额外能力 |

**本节源文件**
- [services.ts:230-330](file://packages/local-runtime-v2/src/services.ts#L230-L330)

### `SessionSystemOwner`

`service/session-system/index.ts` 统一聚合会话相关仓库和服务，并通过 `initializeSessionSystem(options)` 创建生产级图。该工厂创建了会话元数据、消息、使用统计、项目、资产、操作意图、转换、回滚、队列、文件、输入摘要、历史记录、fork 数据和角色权限等。

```mermaid
classDiagram
    class SessionSystemOwner {
        +sessions
        +messages
        +projects
        +diffs
        +files
        +queue
        +stream
        +usage
        +repositories
        +maintenance
    }

    class CommittedQueueService {
        +committed
    }

    class QueueCommittedFactHub {
        +faced events
    }

    class SessionFilesService {
        +listFiles()
        +removeFile()
    }

    class SessionStreamService {
        +streamMessages()
    }

    SessionSystemOwner --> CommittedQueueService : "包含"
    SessionSystemOwner --> SessionFilesService : "包含"
    SessionSystemOwner --> SessionStreamService : "包含"
    CommittedQueueService --> QueueCommittedFactHub : "产生事实"
```

**图表来源**  
- [service/session-system/index.ts:1-54](file://packages/local-runtime-v2/src/service/session-system/index.ts#L1-L54)
- [service/session-system/owner.ts:161-260](file://packages/local-runtime-v2/src/service/session-system/owner.ts#L161-L260)

### `TurnSystemOwner`

`TurnSystemOwner` 承载会话内真实对话执行的最小边界。其关键能力包括：

- 提交回合。
- 停止活跃回合。
- 管理会话生命周期。
- 派发队列。
- 管理 lease 归属。
- 回放持久化恢复。
- 销毁 MCP 会话。
- 访问回执与回执查找。

服务装配中，`initializeRuntimeTurnSystem` 把 plan 准入、goal verifier、标题处理、消息投递、工具策略、输出 token 上限、事件观察和超时控制组合成一个本地 Agent host。

**本节源文件**
- [services.ts:780-1000](file://packages/local-runtime-v2/src/services.ts#L780-L1000)
- [service/turn-system/index.ts:1-100](file://packages/local-runtime-v2/src/service/turn-system/index.ts#L1-L100)

### 服务依赖方向约束

- `application` 可读取 `service/session-system`、`turn-system`、`queue`、`agent`、`model-system` 的门面。
- `service` 之间可以互相注入，但应避免循环；例如 plan 依赖 queue 和 turnSystem 的 receipts/dispatch，而非反向。
- `service` 不得反向依赖 `application` 的门面，只能接受传入的适配器、观察者或配置对象。
- `infra` 对所有层开放，且不应引入业务用例。

```mermaid
graph LR
    Application["application 门面"]
    Turn["turn-system"]
    Session["session-system"]
    Plan["plan"]
    Plugin["plugin-system"]
    Mcp["mcp"]
    Cron["cron"]
    Model["model-system"]
    InfraDb["infra/db"]
    InfraBus["infra/event-bus"]

    Application --> Session
    Application --> Turn
    Application --> Model
    Turn --> Session
    Turn --> Plan
    Plan --> Session
    Plan --> Turn
    Cron --> Turn
    Plugin --> Mcp
    Session --> InfraDb
    Turn --> InfraDb
    Application --> InfraBus
    ServiceLayer["service 层"] --> InfraDb
    ServiceLayer --> InfraBus
```

**图表来源**  
- [services.ts:50-130](file://packages/local-runtime-v2/src/services.ts#L50-L130)
- [services.ts:700-900](file://packages/local-runtime-v2/src/services.ts#L700-L900)

## 基础设施层分析

### 数据库客户端与初始化

`DatabaseClient` 作为单一数据句柄被运行时和多个服务复用。`initializeDatabase` 执行的步骤包括：

1. 计算已应用版本和 pending versions。
2. 按需创建数据库备份。
3. 禁用没有未来执行项的旧版 cron。
4. 分批运行迁移。
5. 回滚或修复 project preference 和 legacy session。
6. 修补 published cron 与 query collapse 表的版本碰撞。
7. 运行全部迁移。
8. 修复 turn ingress allocator。
9. 执行 schema 一致性断言。

该函数返回保留时间范围、恢复计数、disabled legacy schedule count、timings 和可选的 prune backup 回调。这些返回值被 `runtime.ts` 上报并注入到后台 maintenance。

```mermaid
flowchart TD
    ReadVersions["读取已应用版本"]
    Pending["计算 pending migrations"]
    Backup["创建预迁移备份"]
    DisableLegacyCron["禁用无未来运行的 cron"]
    PreBackfill["运行 pre-session 迁移"]
    RecoverProject["恢复 project preference"]
    RecoverSession["恢复 legacy session"]
    RepairProject["修复 project 元数据"]
    FullMigrations["运行全量迁移"]
    RepairIngress["修复 turn ingress allocator"]
    SchemaCheck["断言 schema 一致"]
    Result["返回 DatabaseInitializationResult"]

    ReadVersions --> Pending --> Backup --> DisableLegacyCron --> PreBackfill --> RecoverProject --> RecoverSession --> RepairProject --> FullMigrations --> RepairIngress --> SchemaCheck --> Result
```

**图表来源**  
- [infra/db/initialize.ts:72-160](file://packages/local-runtime-v2/src/infra/db/initialize.ts#L72-L160)

**本节源文件**
- [runtime.ts:170-210](file://packages/local-runtime-v2/src/runtime.ts#L170-L210)
- [infra/db/initialize.ts:1-160](file://packages/local-runtime-v2/src/infra/db/initialize.ts#L1-L160)

### 进程租约与 `rootless-v2-generation` 门控

运行时 owner identity 负责：

- 生成实例 ID。
- 把 PID、startToken 与 instanceId 写入 dataDir。
- 通过 `proper-lockfile` 取得独占锁。
- 判断其他 owner 是否存活。
- 当租约被篡改或冲突时通知 `onCompromised`。
- 在 close 时释放租约并删除租约文件。

v2 根目录 generation 门控用于区分“同一进程的再次启动”与“新的运行时实例”。如果租约已被另一个实例取得，则在未进入健康阶段前拒绝启动。这是防止多进程竞争同一 dataDir 的关键机制。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 创建租约文件 : "进程启动"
    创建租约文件 --> 锁定租约 : "写入 PID 与 startToken"
    锁定租约 --> 活动 : "获得 exclusive lock"
    锁定租约 --> 失败 : "lockfile 冲突"
    活动 --> 活动 : "定期心跳"
    活动 --> 被污染 : "租约被外部修改"
    被污染 --> 失败 : "通知 onCompromised"
    失败 --> 释放资源 : "cleanupFailedStartup"
    活动 --> 关闭 : "宿主 close"
    关闭 --> [*] : "释放锁并删除租约"
```

**图表来源**  
- [infra/runtime-owner/identity.ts:40-200](file://packages/local-runtime-v2/src/infra/runtime-owner/identity.ts#L40-L200)
- [runtime.ts:480-570](file://packages/local-runtime-v2/src/runtime.ts#L480-L570)

**本节源文件**
- [infra/runtime-owner/identity.ts:1-200](file://packages/local-runtime-v2/src/infra/runtime-owner/identity.ts#L1-L200)
- [runtime.ts:430-570](file://packages/local-runtime-v2/src/runtime.ts#L430-L570)

### 事件总线与 SSE

`EventBus` 是进程内广播通道：

- `write` 向所有活跃订阅者投递，单个订阅者抛错不会阻断其余消费者。
- `subscribe` 返回解绑函数。
- `close` 会清空订阅集并 best-effort 通知所有订阅者的 `complete`。
- 关闭后再 `write` 会静默丢弃。

SSE 位于 `infra/sse/`，与运行时 background 生命周期一起启停，避免在宿主未就绪时推送不可消费的 SSE 流。

**本节源文件**
- [infra/event-bus/index.ts:1-50](file://packages/local-runtime-v2/src/infra/event-bus/index.ts#L1-L50)
- [services.ts:620-640](file://packages/local-runtime-v2/src/services.ts#L620-L640)

### File Canonical History

Canonical history 通过 `infra/file/canonical-history*` 提供不可变历史写入与版本追踪。JSON 与 JSONL 两种实现分别适用于不同持久化需求。`package.json` 显式导出 `./canonical-history`，便于上层消费方直接复用同一份 canonical history 合约。

**本节源文件**
- [package.json:14-17](file://packages/local-runtime-v2/package.json#L14-L17)

## 依赖关系分析

```mermaid
graph TB
    Pkg["package.json exports"]
    Root["runtime.ts"]
    ServicesMod["services.ts"]
    AppIndex["application/index.ts"]
    AppInit["application/initialize.ts"]
    SessionIndex["service/session-system/index.ts"]
    TurnIndex["service/turn-system/index.ts"]
    DbInit["infra/db/initialize.ts"]
    EventBus["infra/event-bus/index.ts"]

    Pkg --> Root
    Root --> ServicesMod
    ServicesMod --> AppIndex
    AppIndex --> AppInit
    ServicesMod --> SessionIndex
    ServicesMod --> TurnIndex
    Root --> DbInit
    ServicesMod --> EventBus
    AppInit --> SessionIndex
    AppInit --> TurnIndex
```

**图表来源**  
- [package.json:5-35](file://packages/local-runtime-v2/package.json#L5-L35)
- [runtime.ts:1-90](file://packages/local-runtime-v2/src/runtime.ts#L1-L90)
- [services.ts:1-230](file://packages/local-runtime-v2/src/services.ts#L1-L230)
- [application/initialize.ts:1-60](file://packages/local-runtime-v2/src/application/initialize.ts#L1-L60)

### 包导出与引用约束

`package.json` 中的 `exports` 定义了本包的公共边界：

| 路径 | 作用 |
|---|---|
| `.` | 运行时主入口与索引类型 |
| `./process-local` | 进程本地应用契约 |
| `./cli-service` | CLI 服务入口 |
| `./logging` | 运行时日志导出 |
| `./canonical-history` | 规范历史持久化导出 |
| `./session-system` | 会话服务 owner 导出 |
| `./turn-system` | 回合服务 owner 导出 |
| `./agent` | Agent 公共 API |

这构成严格的对外 API 契约：跨包使用者应只引用上述路径，不应直接导入 `service/*/internal.ts` 或 `infra/**` 下的实现路径。内部测试和同包内实现可以使用相对导入，但外部消费者只能通过 public export 获取能力。

**本节源文件**
- [package.json:1-45](file://packages/local-runtime-v2/package.json#L1-L45)

## 性能与并发考虑

### 启动阶段计时

`runtime.ts` 使用同步与异步两种阶段计时器，收集以下耗时信息：

- `layout_migration_ms`
- `db_open_ms`
- `db_initialize_ms`
- `agent_composition_ms`
- `v1_host_ready_ms`
- `owner_runtime_ms`
- `channel_startup_ms`

`initializeDatabase` 进一步细分 `backupMs`、`migrationsMs`、`schemaCheckMs`。这对诊断大库冷启动、迁移挂起和备份风暴非常关键。

### 并发安全要点

| 组件 | 并发策略 |
|---|---|
| `EventBus.write` | 遍历订阅者时逐一 try/catch，单订阅者错误不阻塞其余订阅者 |
| `EventBus.close` | 复制 active 列表后依次 complete，防止订阅者在析构期间修改集合 |
| `RuntimeOwnerIdentity` | 使用 `proper-lockfile` 保证 dataDir 级别的排他性 |
| `initializeApplications` 子会话删除 | 使用 `attempted` Set 避免死循环，并递归校验每个子任务会话 |
| `RuntimeServicesLifecycle.close` | 每个 close 单独 try/catch，保证链式释放 |
| `initializeDatabase` 迁移 | 分阶段运行，失败时在 `finally` 中记录 `failed` 阶段 |

### 根目录数据迁移门控

布局迁移必须早于正式 v2 表写入。代码注释明确说明：旧的全量 dataDir 快照复制已在启动路径移除，因为 layout migration 本身是可添加的操作，而 schema 迁移自带 SQLite 备份。这样做避免了每个冷启动重复复制大规模目录树。

此外，v2 owner 的 channel 启动被拆成两条路径：只有 builtins 定义可靠后，才允许 IM 频道子系统启动；否则宿主仍被视为 ready，仅记录 detached startup rejected 诊断。

**本节源文件**
- [runtime.ts:120-330](file://packages/local-runtime-v2/src/runtime.ts#L120-L330)
- [infra/db/initialize.ts:1-160](file://packages/local-runtime-v2/src/infra/db/initialize.ts#L1-L160)
- [infra/event-bus/index.ts:1-50](file://packages/local-runtime-v2/src/infra/event-bus/index.ts#L1-L50)

## 最小可用组合示例

由于本包声明为私有 workspace 包，完整最小组合需要满足以下最少依赖：

1. 提供数据目录。
2. 确保数据目录支持硬链接发布。
3. 通过 `createLocalRuntimeHostV2` 创建宿主。
4. 等待 `ready`。
5. 使用返回对象的 `apiHost` 进行 v1 兼容调用。
6. 若处于 v2 owner，还需获取 `application`，并从中拿到 `applications.session`、`applications.queue` 和 `sessionSystem`。

对于极简场景，最小可用组合可理解为：**数据库 + 会话服务**。

| 层级 | 必需能力 |
|---|---|
| infra | `DatabaseClient`、`initializeDatabase`、`EventBus` |
| service | `session-system` |
| application | `initializeApplications` 创建的 `session.*` 和 `queue` |
| 非必需 | `cron`、`browserUse`、`channelSystem`、`llmContextInspector`、Electron 能力 |

`service/session-system/owner.ts` 展示了“一个生产级图只对应一个 shared AppDb”的设计，repository 不持有连接所有权，因此最小组合下仍然可以直接初始化会话仓库、消息仓库和队列仓库。

**本节源文件**
- [runtime.ts:145-230](file://packages/local-runtime-v2/src/runtime.ts#L145-L230)
- [services.ts:440-520](file://packages/local-runtime-v2/src/services.ts#L440-L520)
- [service/session-system/owner.ts:161-200](file://packages/local-runtime-v2/src/service/session-system/owner.ts#L161-L200)

## 新增自定义服务的扩展方法

若要新增一个可插拔服务，建议遵循如下结构：

```text
src/service/<name>/
├── index.ts
├── initialize.ts
├── contracts.ts
└── optional composition or tests
```

具体做法：

1. 在 `service/<name>/contracts.ts` 中声明服务入口类型、输入输出类型与错误类型。
2. 在 `service/<name>/initialize.ts` 中实现初始化函数和 `close` 语义。
3. 在 `service/<name>/index.ts` 中重新导出契约和工厂函数。
4. 在 `services.ts` 中新增服务创建逻辑，并将其添加到 `RuntimeServices` 输出。
5. 如需对外暴露 API，应在 `package.json` 的 `exports` 中添加新路径。
6. 如果需要成为 v2 运行时的公开能力，还应在 `knip.project` 和 `knip.entry` 中标注入口。

```mermaid
flowchart LR
    Contracts["contracts.ts<br/>契约与错误"]
    Initialize["initialize.ts<br/>创建与 close"]
    Index["index.ts<br/>对外聚合"]
    Services["services.ts<br/>RuntimeServices 装配"]
    Package["package.json<br/>public exports"]
    Consumer["上游消费者"]

    Contracts --> Index
    Initialize --> Index
    Index --> Services
    Services --> Package
    Package --> Consumer
```

**图表来源**  
- [service/session-system/index.ts:1-54](file://packages/local-runtime-v2/src/service/session-system/index.ts#L1-L54)
- [services.ts:230-330](file://packages/local-runtime-v2/src/services.ts#L230-L330)
- [package.json:1-45](file://packages/local-runtime-v2/package.json#L1-L45)

### 扩展示例参考

可以参照现有服务的标准结构：

- `initializePluginService` 放在 `service/plugin-system/initialize.ts`，并在 `service/plugin-system/index.ts` 中导出。
- `initializeMcpServiceWithOAuth` 与 MCP OAuth 装配分离，通过 `service/mcp/composition.ts` 组织宿主能力。
- `composeLocalSandboxService` 把描述符、策略和沙箱后端组合在一起。
- `createRuntimeServices` 把这些工厂函数集中拼装为最终产物。

这种拆分方式使单元测试可以只 mount 契约和 initialize 函数，而不必加载完整运行时。

**本节源文件**
- [services.ts:30-120](file://packages/local-runtime-v2/src/services.ts#L30-L120)
- [services.ts:520-640](file://packages/local-runtime-v2/src/services.ts#L520-L640)
- [package.json:36-80](file://packages/local-runtime-v2/package.json#L36-L80)

## 失败回收与启停语义

### `closeRuntimeServiceOwnersAfterFailure` 的回收语义

当 `initializeRuntimeServiceOwners` 抛出错误时，函数会捕获并执行 reverse drain。回收顺序为：

1. Cron。
2. TurnSystem。
3. Plugin。
4. Mcp。
5. SessionSystem。
6. MiniApp。

每个 close 都被单独 try/catch，原始错误仍然向上抛出。这意味着失败回收是尽力而为的：单个服务的 close 失败不会吞掉真实的启动失败原因。

```mermaid
sequenceDiagram
    participant Factory as "initializeRuntimeServiceOwners"
    participant Cron as "CronService"
    participant Turn as "TurnSystemOwner"
    participant Plugin as "PluginService"
    participant Mcp as "McpService"
    participant Session as "SessionSystemOwner"
    participant MiniApp as "MiniApp"

    Factory->>Cron: 初始化
    Factory->>Turn: 初始化
    Factory->>Plugin: 初始化
    Factory->>Mcp: 初始化
    Note over Factory: 某个服务初始化失败
    Factory-->>Factory: catch(error)
    Factory->>Cron: close()
    Factory->>Turn: close()
    Factory->>Plugin: close()
    Factory->>Mcp: close()
    Factory->>Session: close()
    Factory->>MiniApp: close()
    Factory-->>Factory: 抛回原始 error
```

**图表来源**  
- [application/session/runtime-services-lifecycle.ts:28-60](file://packages/local-runtime-v2/src/application/session/runtime-services-lifecycle.ts#L28-L60)
- [services.ts:700-780](file://packages/local-runtime-v2/src/services.ts#L700-L780)

### 宿主级清理

`createLocalRuntimeHostV2Internal` 的顶层 catch 块会：

1. 调用兼容性会话的 `failConversation`。
2. 调用 `cleanupFailedStartup`，依次清理 agent owner、V1 host、数据库、telemetry 绑定等。
3. 重新抛出原始错误。

这保证了即使 `initializeOwnerRuntime`、`startChannelSubsystemAfterOwnerAgentDefinitions` 或 `ownerCompromiseGuard.assertHealthy` 失败，也不会留下无法回收的 Agent owner 或数据库连接。

**本节源文件**
- [runtime.ts:300-430](file://packages/local-runtime-v2/src/runtime.ts#L300-L430)
- [application/session/runtime-services-lifecycle.ts:28-60](file://packages/local-runtime-v2/src/application/session/runtime-services-lifecycle.ts#L28-L60)

## 故障排查指南

### 常见症状与定位思路

| 现象 | 可能原因 | 定位位置 |
|---|---|---|
| 启动后始终未就绪 | database migration 失败、schema 不一致、dataDir 硬链接不支持 | `initializeDatabase`、`assertHardLinkPublicationSupported` |
| 多进程读写冲突 | `RuntimeOwnerIdentity` 租约被抢占 | `infra/runtime-owner/identity.ts` |
| 子会话删除卡住 | 任务子会话递归或锁竞争 | `initializeApplications` 子会话删除逻辑 |
| 频道启动延迟 | v2 owner 等待内置 Agent 定义 | `startChannelSubsystemAfterOwnerAgentDefinitions` |
| Sandbox 初始化失败但没有导致宿主崩溃 | Sandbox 被设计为 best-effort | `initializeSandboxWithoutBlockingStartup` |
| 事件订阅丢失 | EventBus 已关闭 | `EventBus.close` |
| Agent 管理端口不可用 | agentOwner 尚未绑定或已关闭 | `bindV2AgentRuntimeManagementPort` |

### 排查顺序建议

1. 先检查 `stages` 中哪个阶段耗时最高。
2. 再看 `DatabaseInitializationResult.timings`，判断是 backup、migration 还是 schema check 卡住。
3. 如果是 `owner_runtime_ms` 失败，重点检查 MCP、Plugin、TurnSystem 初始化链。
4. 如果是 channel startup，确认 builtin Agent 定义是否持久就位。
5. 如果出现租约冲突，查看 dataDir 中 `v2/runtime-owner-leases` 下的文件与 PID。

**本节源文件**
- [runtime.ts:120-200](file://packages/local-runtime-v2/src/runtime.ts#L120-L200)
- [infra/db/initialize.ts:72-160](file://packages/local-runtime-v2/src/infra/db/initialize.ts#L72-L160)
- [application/session/runtime-services-lifecycle.ts:100-160](file://packages/local-runtime-v2/src/application/session/runtime-services-lifecycle.ts#L100-L160)

## 结论

本地运行时代 v2 通过 `runtime.ts` 严格划分“宿主引导”，`services.ts` 负责“服务装配”，`application/initialize.ts` 负责“用例门面”，`service/` 负责“能力单元”，`infra/` 负责“共享支撑”。这套分层让数据库 schema、迁移、事件总线、调度器和进程租约等复杂机制被收敛在基础设施与装配层，对外暴露的仍是会话、队列、Agent、模型和计划等稳定领域概念。

对外 API 通过 `package.json` 的 `exports` 固定边界，限制跨包直接深入实现目录；启动期通过阶段计时、数据库备份、租约保护和 failure rollback 三重防护保障可用性；扩展点则通过 `index.ts` + `initialize.ts` + `contracts.ts` 的标准结构保持可测试性与低耦合。