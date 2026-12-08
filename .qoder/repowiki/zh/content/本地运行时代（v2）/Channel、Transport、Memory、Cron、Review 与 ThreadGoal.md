# Channel、Transport、Memory、Cron、Review 与 ThreadGoal

<cite>
**本文引用的文件 **
- [services.ts](file://packages/local-runtime-v2/src/services.ts)
- [runtime.ts](file://packages/local-runtime-v2/src/runtime.ts)
- [channel-system/index.ts](file://packages/local-runtime-v2/src/service/channel-system/index.ts)
- [channel-system/initialize.ts](file://packages/local-runtime-v2/src/service/channel-system/initialize.ts)
- [channel-system/contracts.ts](file://packages/local-runtime-v2/src/service/channel-system/contracts.ts)
- [channel-system/legacy-credential-receipt.ts](file://packages/local-runtime-v2/src/service/channel-system/legacy-credential-receipt.ts)
- [cron/index.ts](file://packages/local-runtime-v2/src/service/cron/index.ts)
- [cron/initialize.ts](file://packages/local-runtime-v2/src/service/cron/initialize.ts)
- [cron/composition.ts](file://packages/local-runtime-v2/src/service/cron/composition.ts)
- [cron/runtime-session-ports.ts](file://packages/local-runtime-v2/src/service/cron/runtime-session-ports.ts)
- [cron/runtime-delivery.ts](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts)
- [cron/orchestration/cron.service.ts](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts)
- [cron/orchestration/executor.ts](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts)
- [cron/orchestration/schedule.ts](file://packages/local-runtime-v2/src/service/cron/orchestration/schedule.ts)
- [prompt-config/index.ts](file://packages/local-runtime-v2/src/service/prompt-config/index.ts)
- [session-system/index.ts](file://packages/local-runtime-v2/src/service/session-system/index.ts)
- [workspace/index.ts](file://packages/local-runtime-v2/src/service/workspace/index.ts)
- [workspace/initialize.ts](file://packages/local-runtime-v2/src/service/workspace/initialize.ts)
- [plugin-system/index.ts](file://packages/local-runtime-v2/src/service/plugin-system/index.ts)
- [mcp/index.ts](file://packages/local-runtime-v2/src/service/mcp/index.ts)
- [review/index.ts](file://packages/local-runtime-v2/src/review/index.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件深度分析](#关键组件深度分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

---

## 引言

MiniMax Code 的 `local-runtime-v2` 本地运行时 v2 以“服务装配图”的方式组织进程启动逻辑。Channel 通道系统、Cron 调度编排、Prompt 配置、Workspace、Plugin System、MCP、Session System、内存与会话历史、代码 Review，以及线程目标等能力并不由业务层直接构造，而是通过统一的服务注册入口 `services.ts` 组装为一个 `RuntimeServices` 对象。该对象随后被 TUI、API、CLI、Agent Host 和宿主应用消费。

本文重点说明：

- `initializeOptionalChannelSystem` 与 `LegacyCredentialMigrationReceipt` 如何在运行时中可选装配，以及与 `host-connector-system` gateway、`internal-contracts` 的关系定位。
- Cron 服务如何通过 `composeRuntimeCronSessionPorts`（当前实现为 `createRuntimeCronSessionPorts`）、`createRuntimeCronSessionPorts` 和 `createOptionalRuntimeCronTurnDelivery` 接入会话系统，并区分 `adapters/`、`orchestration/` 与持久化层的职责。
- Prompt 配置、Memory、Review、Workspace、Plugin System、MCP 如何随 services 生命周期一起准备。
- 每个主要服务对外暴露的入口类型、配置选项、依赖关系与典型调用场景。
- 在自定义 application 中注入这些服务的最小方式。

需要强调的是，本仓库中的“Channel / Transport / Memory / Cron / Review / ThreadGoal”并非全部位于同一包。它们分布在：

| 概念 | 主要位置 | 说明 |
| --- | --- | --- |
| Channel | `service/channel-system` | 外部通道事件到内部 Turn 的生命周期与最终回复投递 |
| Transport | `shared/runtime-transport`、`protocol/local.ts`、`protocol/runtime.ts` | 远程与本地运行的传输契约 |
| Session Memory | `service/session-system`、`infra/db/schema` | 会话、消息、diff、遗留迁移与计划变更状态 |
| Cron | `service/cron`、`infra/scheduler`、`infra/db/schema/cron.ts` | 定义、运行记录、调度器适配与执行编排 |
| Review | `service/review`、`service/content-safety`、`agent-tools/desktop` | 代码审查提示、策略与内容安全 |
| Workspace | `service/workspace` | Git 操作、HTML 预览与根工作区能力 |
| Plugin System | `service/plugin-system` | App / Skill / Cloud Transport / Publication |
| MCP | `service/mcp` | OAuth、工具代理、运行时能力与插件认证端口 |
| Thread Goal | `agent-modules/goal`、`src/thread-goal` | 会话级目标、子 Agent 执行与校验 |

**本节来源**
- [runtime.ts:30-52](file://packages/local-runtime-v2/src/runtime.ts#L30-L52)
- [services.ts:46-55](file://packages/local-runtime-v2/src/services.ts#L46-L55)
- [session-system/index.ts:1-54](file://packages/local-runtime-v2/src/service/session-system/index.ts#L1-L54)

---

## 项目结构

`local-runtime-v2` 采用按“基础设施 → service 层 → application 层 → runtime 入口”的分层结构：

- `infra/`：数据库、调度器、事件总线、文件、配置读取、日志等横切基础设施。
- `service/`：每个业务能力一个独立服务包，提供初始化函数、领域门面、适配器与编排类。
- `application/`：基于 service 的组合产物，面向 API、Agent Host、CLI、TUI 和外部应用。
- `runtime.ts`：V2 宿主创建流程，负责数据布局迁移、数据库打开、服务准备、V1 兼容与关闭。
- `services.ts`：服务清单、依赖装配、可选能力开关、`RuntimeServices` 导出。

```mermaid
graph TB
    Runtime["运行时入口<br/>runtime.ts"] --> Services["服务装配器<br/>services.ts"]
    Services --> Infrastructure["基础设施<br/>infra/"]
    Services --> ServiceLayer["服务层<br/>service/"]
    ServiceLayer --> SessionSystem["会话系统<br/>service/session-system"]
    ServiceLayer --> Cron["定时任务<br/>service/cron"]
    ServiceLayer --> Channel["通道系统<br/>service/channel-system"]
    ServiceLayer --> PromptConfig["Prompt 配置<br/>service/prompt-config"]
    ServiceLayer --> Workspace["工作区<br/>service/workspace"]
    ServiceLayer --> PluginSystem["插件系统<br/>service/plugin-system"]
    ServiceLayer --> Mcp["MCP<br/>service/mcp"]
    ServiceLayer --> Review["Review 与内容安全<br/>service/review、service/content-safety"]
    Application["应用组合产物<br/>application/"] --> Runtime
    Application --> Services
    Services --> ApiHost["TUI / CLI / Agent Host"]
```

**图表来源 **
- [runtime.ts:30-52](file://packages/local-runtime-v2/src/runtime.ts#L30-L52)
- [services.ts:369-460](file://packages/local-runtime-v2/src/services.ts#L369-L460)

**本节来源**
- [runtime.ts:30-52](file://packages/local-runtime-v2/src/runtime.ts#L30-L52)
- [services.ts:369-460](file://packages/local-runtime-v2/src/services.ts#L369-L460)

---

## 核心组件

### Channel 通道系统

Channel 系统的目标是把外部通信通道产生的运行时事件转换为 Session 内部的 Turn 事件或最终回复。它暴露三个入口：

| 出口 | 作用 |
| --- | --- |
| `initializeOptionalChannelSystem` | 根据启用标志返回 owner 或未定义 |
| `ChannelSystemOwner` | 生命周期观察者和最终回复观察者 |
| `LegacyCredentialMigrationReceipt` | 只重试一次的历史凭据迁移完成标记 |

`ChannelSystemOwner` 包含：

- `terminalReplies`：订阅 `RuntimeEvent`，从消息源读取 turn 列表，从会话源解析 workspace，再通过产品提供的 final reply delivery 投递。
- `turnLifecycle`：在执行前后可通知打字状态与生命周期回调。

```mermaid
classDiagram
    class ChannelSystemOwner {
        +terminalReplies
        +turnLifecycle
    }
    class ChannelTurnLifecycle {
        +beforeExecution(input)
        +end(input)
    }
    class ChannelFinalReplyObserver {
        +observeRuntimeEvent(input)
    }
    class LegacyCredentialMigrationReceipt {
        +run(action)
    }
    ChannelSystemOwner --> ChannelTurnLifecycle : "使用"
    ChannelSystemOwner --> ChannelFinalReplyObserver : "使用"
```

**图表来源 **
- [channel-system/index.ts:1-3](file://packages/local-runtime-v2/src/service/channel-system/index.ts#L1-L3)
- [channel-system/initialize.ts:1-26](file://packages/local-runtime-v2/src/service/channel-system/initialize.ts#L1-L26)
- [channel-system/contracts.ts:1-96](file://packages/local-runtime-v2/src/service/channel-system/contracts.ts#L1-L96)
- [channel-system/legacy-credential-receipt.ts:1-15](file://packages/local-runtime-v2/src/service/channel-system/legacy-credential-receipt.ts#L1-L15)

`initializeOptionalChannelSystem` 接收 `enabled` 与 `InitializeChannelSystemOptions`。当启用时，构建 `ChannelTurnLifecycle` 和 `ChannelFinalReplyObserver`；否则返回 `undefined`。这使其成为可拔插能力，而不是必须存在的单例。

#### 与 host-connector-system 和 internal-contracts 的关系

Channel 系统在 `services.ts` 中由 `ownsElectronRuntimeCapabilities(runtimeOwnerKind)` 决定是否开启。这意味着：

- 桌面宿主和拥有 Electron 能力的 runtime 会获得 channel owner。
- 嵌入式 CLI 或非 electron 宿主将不获得 channel system。
- 外部通道通过通道协议进入 run time，经过 turn lifecycle 与 message source，再进入 session-system、turn-system 与 conversation contract。

`internal-contracts` 在此处体现为跨模块的类型约束，例如通道上下文、提交消息、message source、display message record 等。它们使 channel-system 不必直接了解 session-system 的内部状态，只需遵循共享类型契约。

`LegacyCredentialMigrationReceipt` 的职责很窄：检查偏好值是否已标记迁移完成；若未标记则执行传入动作，然后写回偏好值。它由 prepare 阶段创建，并通过 `prepareRuntimeServices().v1.runLegacyImCredentialMigration` 暴露给 V1 兼容性路径，避免重复迁移。

**本节来源**
- [channel-system/initialize.ts:1-26](file://packages/local-runtime-v2/src/service/channel-system/initialize.ts#L1-L26)
- [channel-system/contracts.ts:1-96](file://packages/local-runtime-v2/src/service/channel-system/contracts.ts#L1-L96)
- [channel-system/legacy-credential-receipt.ts:1-15](file://packages/local-runtime-v2/src/service/channel-system/legacy-credential-receipt.ts#L1-L15)
- [services.ts:540-620](file://packages/local-runtime-v2/src/services.ts#L540-L620)
- [services.ts:620-788](file://packages/local-runtime-v2/src/services.ts#L620-L788)

### Cron 定时任务服务

Cron 是一个“定义驱动 + 调度器 + 执行编排 + 会话投递”的系统。其对外入口包括：

| 名称 | 类型或值 | 用途 |
| --- | --- | --- |
| `InitializedCronService` | 返回值接口 | 持有 `CronService`、`isSessionOwnedByDefinition`、`ready()`、`close()` |
| `CronService` | 领域接口 | 定义、分页查询、创建、更新、删除、手动触发与运行记录 |
| `createRuntimeCronSessionPorts` | 工厂函数 | 把 Cron session ports 绑定到 agent session、session-system、turn-service |
| `createOptionalRuntimeCronTurnDelivery` | 工厂函数 | 按需返回 Cron turn delivery port |
| `initializeCronService` | 初始化函数 | 创建 metrics、composition、scheduler handler、recover pending runs |

```mermaid
flowchart TD
    Start(["Cron 调度器触发或手动触发"]) --> Accept["接受调度触发<br/>acceptScheduledTrigger"]
    Accept --> InsertPending["写入待执行运行记录"]
    InsertPending --> Queue["加入执行队列"]
    Queue --> ResolveDefinition{"找到有效定义?"}
    ResolveDefinition -->|否| MarkNotFound["记录 CRON_NOT_FOUND"]
    ResolveDefinition -->|是| CreateOrReuse["创建或重用运行"]
    CreateOrReuse --> CreateSession["创建 Cron 会话或附加已有目标会话"]
    CreateSession --> DeliverTurn["投递文本 turn"]
    DeliverTurn --> Terminal["更新终端运行状态"]
    MarkNotFound --> End(["结束"])
    Terminal --> End
```

**图表来源 **
- [cron/composition.ts:90-150](file://packages/local-runtime-v2/src/service/cron/composition.ts#L90-L150)
- [cron/orchestration/executor.ts:110-180](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L110-L180)
- [cron/orchestration/cron.service.ts:110-190](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts#L110-L190)

#### adapters、orchestration 与 cron-run history 存储的分工

| 层次 | 文件 | 职责 |
| --- | --- | --- |
| adapters | `definition.repository.ts`、`run.repository.ts`、`metrics.client.ts`、`session-creation.adapter.ts` | 定义、运行记录的 SQLite 读写、指标客户端、会话创建适配器 |
| orchestration | `cron.service.ts`、`executor.ts`、`lifecycle.ts`、`schedule.ts` | 领域门面、CAS 执行循环、数据生命周期、cron 表达式与 scheduler 表达式转换 |
| infra/db/schema | `schema/cron.ts`、`migration-*.ts` | 运行表、索引、迁移与 legacy recovery |
| infrastructure | `infra/scheduler/index.ts` | 定时任务注册、获取、生命周期 |

`toSchedulerSchedule` 和 `toCronSchedule` 在两个方向上转换 scheduler 的通用调度模型和 cron 领域模型。`executor.ts` 维护在途执行、手动执行泵、调度器事件泵，并使用事务与 CAS 收敛重复触发、重启和并发情况。

#### Cron 如何接入会话系统

`createRuntimeCronSessionPorts` 把 Cron 的会话能力映射到：

- 通过 `sessions.records.createInternalSession` 创建内部 branch 型 cron 会话。
- 通过 `lifecycle.mutateSession` 设置有效模型。
- 通过 `turns.steer` 发送 cron 文本输入。
- 通过 `deletion.deleteTaskOwnedSessionById` 丢弃非保留型 cron 会话。
- 通过 `sessions.sessions.repository.detachCronSessions` 从定义剥离目标会话。

`deliverRuntimeCron` 则把 Cron 请求转换为 turn steer 调用，携带 `producerId`、`idempotencyKey` 和 `provenance`。如果 `result.delivered` 为 false，则生成错误码并通过 `reportFailure` 上报。

```mermaid
sequenceDiagram
    participant Scheduler as "调度器"
    participant Executor as "CronExecutor"
    participant Definition as "定义仓储"
    participant Runs as "运行记录仓储"
    participant Ports as "运行时会话端口"
    participant Turns as "TurnService"
    participant Product as "产物报告器"

    Scheduler->>Executor: acceptScheduledTrigger(schedulerId, triggerId)
    Executor->>Definition: getBySchedulerId(schedulerId)
    Definition-->>Executor: definition
    Executor->>Runs: insertPendingScheduled
    Runs-->>Executor: run
    Executor->>Executor: enqueue(runId)
    Executor->>Runs: create or resolve run
    Executor->>Ports: sessionCreation.create(request)
    Ports-->>Executor: sessionId
    Executor->>Ports: delivery.deliver(sessionId, text)
    Ports->>Turns: steer(sessionId, input, provenance)
    Turns-->>Ports: steer result
    Ports->>Product: reportFailure if rejected
    Product-->>Executor: delivery result
    Executor->>Runs: update terminal status
```

**图表来源 **
- [cron/runtime-session-ports.ts:1-114](file://packages/local-runtime-v2/src/service/cron/runtime-session-ports.ts#L1-L114)
- [cron/runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)
- [cron/composition.ts:100-160](file://packages/local-runtime-v2/src/service/cron/composition.ts#L100-L160)
- [cron/orchestration/executor.ts:110-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L110-L200)

`initializeCronService` 的关键点是：

1. 先创建 metrics 和 composition。
2. `ready()` 会上报引擎已启动并恢复待执行任务。
3. `close()` 仅调用 executor 关闭。
4. 当 `options.scheduler` 缺失时，`initializeRuntimeCron` 直接抛出错误，表明 Cron 必须由拥有 Scheduler 的 runtime 提供。

**本节来源**
- [cron/index.ts:1-7](file://packages/local-runtime-v2/src/service/cron/index.ts#L1-L7)
- [cron/initialize.ts:1-78](file://packages/local-runtime-v2/src/service/cron/initialize.ts#L1-L78)
- [cron/composition.ts:1-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L1-L185)
- [cron/runtime-session-ports.ts:1-114](file://packages/local-runtime-v2/src/service/cron/runtime-session-ports.ts#L1-L114)
- [cron/runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)
- [cron/orchestration/cron.service.ts:1-190](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts#L1-L190)
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)
- [cron/orchestration/schedule.ts:1-22](file://packages/local-runtime-v2/src/service/cron/orchestration/schedule.ts#L1-L22)

### Prompt Config、Memory、Review、Workspace、Plugin System、MCP

这些服务虽然不属于 Channel/Cron，但共同构成 services 装配的核心分支。

| 服务 | 主要导出 | 主要配置 | 核心依赖 |
| --- | --- | --- | --- |
| Prompt Config | `PromptConfigService`、`LocalPromptFileReader`、`initializeRuntimePromptSupport`、`bindRuntimeServicePromptLifecycle` | promptConfig、dataDir、plugin | plugin、session-system、db、event bus |
| Session Memory | `initializeSessionSystem`、`SessionSystemOwner`、legacy-migration 类型 | sessionV2 compatibility、dataDir、db | sqlite、消息、diff、plan documents、queue |
| Review | review 配置、content-safety、turn safety | safety.review | session-system、turn-system、product.executor |
| Workspace | `initializeWorkspaceSystem` | git 配置 | Git 操作、HTML preview |
| Plugin System | `initializePluginService`、`SkillEnabledState`、cloud transport error types | skill、database、logger、mcp、minimapp | db、mcp、agent host config |
| MCP | `initializeMcpServiceWithOAuth`、`mcpDeliveryServices`、`pluginMcpAuthDependencies` | mcp、dataDir、nowMs、metrics | oauth-core、plugin、tool public facade |
| Channel | `initializeOptionalChannelSystem` | product.typing、finalReplies、messages、sessions | message source、session source、final reply delivery |
| Cron | `initializeCronService`、`createRuntimeCronSessionPorts`、`createOptionalRuntimeCronTurnDelivery` | db、scheduler、sessionPorts、metrics、modelSelection | sqlite、scheduler、session-system、turn-system |

#### prompt-config 的子模块

`prompt-config` 不仅提供本地 prompt 文件读取，还提供运行时 prompt support 绑定：

- `LocalPromptFileReader`：负责本地 prompt 文件读取。
- `initializeRuntimePromptSupport`：初始化运行时 prompt 快照、prompt 配置与服务关联生命周期。
- `withRuntimePromptSupportRollback`：允许在服务失败时回滚部分 prompt 能力。
- `bindRuntimeServicePromptLifecycle`：把 session/application 生命周期与 prompt service 挂钩。
- `createRuntimePromptAuthNotifier`：配合 `notifyAuthContextChanged` 通知认证上下文变化。

Prompt Config 对 memory 的影响主要体现在：prompt snapshot、prompt file reader 与 session 中的 prompt-related state 共存。真正的消息与 diff 存储在 session-system 及对应 db schema 中。

#### Memory 子模块边界

session-system index 导出大量子模块，包括：

- sessions
- messages
- diffs
- projects
- files
- queue
- stream
- usage
- fork
- mutation
- legacy-migration

此外还重导出 `createLegacyOpencodeReadonlySource`，表示旧版 opencode 会话可通过只读来源兼容。`memory` 不是独立 `service/memory` 模块，而是记忆能力的语义落点位于 session-system 与 `infra/db` schema。

#### Review

review 通常与 content-safety、turn-system、agent tools 的 desktop 输出安全写器协作。它在服务装配中参与 turn admission、turn 安全和 output safety 管线；并在 plan lifecycle 和 review fallback 失败路径中上报最佳努力错误。

#### Workspace

workspace 是最轻量服务之一，提供 git 能力与 HTML preview 服务。`initializeWorkspaceSystem` 返回 `git` 和 `htmlPreview`。

#### Plugin System

plugin system 支持 app、skill、cloud transport 和 publication。它通过 `initializePluginService` 注册，并可注入 `listReservations`、`mcp`、`database`、`logger`。`initializeCronService` 和 `initializeRuntimeServices` 会在合适的时机把 `CronService` 绑定到 agent cleanup，并在 plugin 就绪后继续构建 miniapp、turn system、conversation、agent application。

#### MCP

MCP 提供 OAuth、tool public facade、auth ports、delivery services 和 runtime capability。它在服务装配早期初始化，因为 plugin system 和 miniapp 可能依赖 mcp auth 和 runtime 能力。

**本节来源**
- [prompt-config/index.ts:1-13](file://packages/local-runtime-v2/src/service/prompt-config/index.ts#L1-L13)
- [session-system/index.ts:1-54](file://packages/local-runtime-v2/src/service/session-system/index.ts#L1-L54)
- [workspace/index.ts:1-8](file://packages/local-runtime-v2/src/service/workspace/index.ts#L1-L8)
- [workspace/initialize.ts:1-27](file://packages/local-runtime-v2/src/service/workspace/initialize.ts#L1-L27)
- [plugin-system/index.ts:1-15](file://packages/local-runtime-v2/src/service/plugin-system/index.ts#L1-L15)
- [mcp/index.ts:1-18](file://packages/local-runtime-v2/src/service/mcp/index.ts#L1-L18)
- [services.ts:540-788](file://packages/local-runtime-v2/src/services.ts#L540-L788)
- [services.ts:788-1320](file://packages/local-runtime-v2/src/services.ts#L788-L1320)

---

## 架构总览

下面的序列图展示运行时从创建到 ready 的过程中，这些服务的装配顺序。

```mermaid
sequenceDiagram
    participant Main as "宿主 main"
    participant Runtime as "createLocalRuntimeHostV2"
    participant Prepare as "prepareRuntimeServices"
    participant Services as "createRuntimeServices"
    participant Session as "会话系统"
    participant Plugin as "插件系统"
    participant Mcp as "MCP"
    participant Channel as "Channel 系统"
    participant Cron as "Cron 服务"

    Main->>Runtime: 创建 V2 宿主
    Runtime->>Runtime: 布局迁移与数据库初始化
    Runtime->>Prepare: 准备技能状态与迁移回执
    Runtime->>Services: 创建运行时服务
    Services->>Mcp: 初始化 MCP
    Services->>Plugin: 初始化插件系统
    Services->>Session: 生产会话组合
    Services->>Channel: 可选初始化 Channel
    Services->>Cron: initializeRuntimeCron
    Cron->>Session: 绑定会话端口
    Cron->>Services: 等待 ready()
    Services-->>Main: 返回 RuntimeServices
```

**图表来源 **
- [runtime.ts:180-300](file://packages/local-runtime-v2/src/runtime.ts#L180-L300)
- [runtime.ts:850-900](file://packages/local-runtime-v2/src/runtime.ts#L850-L900)
- [services.ts:460-788](file://packages/local-runtime-v2/src/services.ts#L460-L788)
- [services.ts:1150-1195](file://packages/local-runtime-v2/src/services.ts#L1150-L1195)
- [cron/initialize.ts:30-78](file://packages/local-runtime-v2/src/service/cron/initialize.ts#L30-L78)

---

## 关键组件深度分析

### ChannelSystemOwner 与迁移回执

`ChannelSystemOwner` 是一个极简所有者对象，只承载两类能力：

1. 最终回复观察者：从 `RuntimeEvent` 反查消息与会话，把通道侧 turn 的最终产物投递给上层 product。
2. turn 生命周期：在进入与退出 turn 时通知 typing 和 end 回调。

`LegacyCredentialMigrationReceipt` 的设计原则是幂等。它只管理单一偏好键，避免历史 IM 凭据迁移被执行两次。迁移执行权交给调用方，receipt 只保证“至少执行一次且最多执行一次”。

```mermaid
flowchart LR
    Check["检查迁移偏好值"] --> Done{"已完成?"}
    Done -->|是| Skip["直接跳过"]
    Done -->|否| Execute["执行 action"]
    Execute --> Mark["写入完成偏好值"]
    Mark --> Skip
```

**图表来源 **
- [channel-system/legacy-credential-receipt.ts:1-15](file://packages/local-runtime-v2/src/service/channel-system/legacy-credential-receipt.ts#L1-L15)

**本节来源**
- [channel-system/initialize.ts:1-26](file://packages/local-runtime-v2/src/service/channel-system/initialize.ts#L1-L26)
- [channel-system/contracts.ts:1-96](file://packages/local-runtime-v2/src/service/channel-system/contracts.ts#L1-L96)
- [channel-system/legacy-credential-receipt.ts:1-15](file://packages/local-runtime-v2/src/service/channel-system/legacy-credential-receipt.ts#L1-L15)

### Cron 执行时序

Cron 执行存在两条入口：

- 调度器回调：`acceptScheduledTrigger` 快速持久化 pending run 后立即返回，再由后台 pump 解析会话并投递 turn。
- 手动触发：`kickManual` / `prepareManual` 立即返回 pending run，并在后台完成会话关联与交付。

两者共享同一个执行泵和 CAS 语义，因此重复触发、进程重启或并发 queue drain 不会造成重复会话或丢失结果。

```mermaid
classDiagram
    class CronService {
        +listDefinitions(query)
        +getDefinition(cronId)
        +createDefinition(command)
        +updateDefinition(command)
        +deleteDefinition(command)
        +triggerManualRun(cronId)
    }
    class CronExecutor {
        +kickManual(request)
        +acceptScheduledTrigger(envelope)
        +prepareManual(request)
        +recoverPendingRuns()
        +close()
    }
    class SqliteCronDefinitionRepository {
        +listPage(query)
        +get(cronId)
        +getBySchedulerId(schedulerId)
    }
    class SqliteCronRunRepository {
        +insertPendingScheduled(...)
        +recordTerminal(run, result)
    }
    class CronDataLifecycle {
        +create(...)
        +update(...)
        +delete(...)
    }
    CronService --> CronExecutor : "委托执行"
    CronExecutor --> SqliteCronDefinitionRepository : "读取定义"
    CronExecutor --> SqliteCronRunRepository : "读写运行记录"
    CronExecutor --> CronDataLifecycle : "持久生命周期"
```

**图表来源 **
- [cron/orchestration/cron.service.ts:1-190](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts#L1-L190)
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)
- [cron/composition.ts:1-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L1-L185)

**本节来源**
- [cron/orchestration/cron.service.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts#L1-L200)
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)
- [cron/composition.ts:90-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L90-L185)

### Cron 与 Session/Turn 的边界

Cron 不应直接操作 turn 流，而应通过 `CronSessionPorts` 和 `CronTurnDeliveryPort`：

- `sessionCreation`：创建会话、重命名、丢弃、解绑目标会话。
- `delivery`：向已有会话投递 cron turn。
- `turns.steer`：真正进入 turn 系统，带 idempotency key 与 provenance。

这种边界设计让 Cron 在 no-session-host 环境下仍可安全返回执行失败结果，而不导致 uncaught rejection。

```mermaid
flowchart TD
    Delivery["Cron 交付"] --> Steering["TurnService.steer"]
    Steering --> Success{"投递成功?"}
    Success -->|是| ReturnDelivered["返回 delivered"]
    Success -->|否| ReportError["reportFailure 上报错误码"]
    ReportError --> ReturnRejected["返回 delivered=false"]
```

**图表来源 **
- [cron/runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)

**本节来源**
- [cron/runtime-session-ports.ts:1-114](file://packages/local-runtime-v2/src/service/cron/runtime-session-ports.ts#L1-L114)
- [cron/runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)

### services.ts 的统一注册机制

`services.ts` 承担以下职责：

1. 准备可复用的 shared state，如 `SkillEnabledState`、`LegacyCredentialMigrationReceipt`、`CliSunsetNotice`。
2. 创建 `prepareRuntimeServices`，供测试和宿主复用。
3. 创建 `createRuntimeServices`，构建 session-system、plugin、miniapp、mcp、canvas、plan、turn-system、cron、channel、workspace、sandbox、browser-use 等。
4. 把 `CronService` 通过 `compatibility.cron.bindAgentCleanup` 注入 agent 清理。
5. 把 `CronTurnDeliveryPort` 以 `cronDelivery` 字段放入 `RuntimeServices`。
6. 仅在 electron runtime owner 下引入 channel system。
7. 把所有 owner 通过 `createRuntimeServicesLifecycle` 统一管理 start/recovery/close。

```mermaid
flowchart TD
    Options["CreateRuntimeServicesOptions"] --> Prepared["prepareRuntimeServices"]
    Prepared --> Shared["共享能力<br/>迁移回执、技能状态"]
    Options --> Composition["createProductionSessionComposition"]
    Composition --> Owners["initializeRuntimeServiceOwners"]
    Owners --> Mcp["MCP"]
    Owners --> Plugin["Plugin System"]
    Owners --> Session["Session System"]
    Owners --> Turn["Turn System"]
    Owners --> Cron["Cron Service"]
    Owners --> Channel["Channel System"]
    Owners --> Applications["Application Layer"]
    Composed["createRuntimeServices"] --> Lifecycle["createRuntimeServicesLifecycle"]
    Lifecycle --> Ready["RuntimeServices.ready"]
    Lifecycle --> Close["RuntimeServices.close"]
```

**图表来源 **
- [services.ts:369-460](file://packages/local-runtime-v2/src/services.ts#L369-L460)
- [services.ts:460-788](file://packages/local-runtime-v2/src/services.ts#L460-L788)
- [services.ts:1150-1195](file://packages/local-runtime-v2/src/services.ts#L1150-L1195)

**本节来源**
- [services.ts:369-788](file://packages/local-runtime-v2/src/services.ts#L369-L788)
- [services.ts:1150-1195](file://packages/local-runtime-v2/src/services.ts#L1150-L1195)

---

## 依赖关系分析

### 服务间的强依赖

| 服务 | 上游依赖 | 下游消费者 |
| --- | --- | --- |
| Channel | product.finalReplies、product.typing、messages、sessions | turn-system、session-system、host connector |
| Cron | scheduler、db、session-system、turn-system、product.executor | api、agent cleanup、history、plan lifecycle |
| Prompt Config | plugin、prompt assets、session-system、event bus | turn-system、agent application、conversation |
| Workspace | git 工具、HTML preview | runtime lifecycle、session reporting |
| Plugin System | db、mcp、skill config、logger | miniapp、turn extensions、plugin hook session |
| MCP | dataDir、oauth、plugin auth port、metrics | plugin system、api、cli |
| Session Memory | sqlite、messages、diff、queue、mutation | all conversation consumers |
| Review | safety、turn-system、product.executor | turn admission、output safety、plan lifecycle |
| Thread Goal | goal subsystem、subagent execution、config | agent-turn runner、goal budget、verification |

```mermaid
graph TB
    Db["SQLite AppDb"] --> SessionMemory["Session Memory"]
    Db --> CronRepo["Cron 定义与运行记录"]
    Scheduler["SchedulerClient"] --> CronExecutor["CronExecutor"]
    CronExecutor --> SessionMemory
    CronExecutor --> TurnSystem["TurnService"]
    PromptConfig["Prompt Config"] --> SessionMemory
    PluginSystem["Plugin System"] --> Mcp["MCP"]
    Mcp --> PluginSystem
    Workspace["Workspace"] --> RuntimeLifecycle["Runtime Lifecycle"]
    Channel["Channel System"] --> TurnSystem
    Review["Review / Content Safety"] --> TurnSystem
    Review --> SessionMemory
    ThreadGoal["Thread Goal"] --> TurnSystem
    ThreadGoal --> SessionMemory
```

**图表来源 **
- [services.ts:460-788](file://packages/local-runtime-v2/src/services.ts#L460-L788)
- [cron/composition.ts:90-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L90-L185)
- [cron/orchestration/executor.ts:110-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L110-L200)

**本节来源**
- [services.ts:460-788](file://packages/local-runtime-v2/src/services.ts#L460-L788)
- [cron/composition.ts:1-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L1-L185)
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)

### 可选依赖与降级路径

1. Channel 系统：没有 electron runtime owner 时为 undefined。
2. Cron 服务：只有拥有 scheduler 的 runtime 才初始化；否则 `initializeRuntimeCron` 抛错。
3. Cron delivery port：即使 cron 服务存在，也可通过 overrides 替换默认实现。
4. Model selection：如果没有外部 model selection port，composer 提供基于 `/` 的简单解析。
5. Session creation 与 delivery：在没有 session ports 时使用 FAIL_CLOSED 版本，避免空引用。

这些降级策略使同一套服务层可以在桌面宿主、嵌入式 CLI、测试环境和无 session-host 环境中编译通过，并在运行时给出明确错误。

**本节来源**
- [services.ts:1150-1195](file://packages/local-runtime-v2/src/services.ts#L1150-L1195)
- [cron/composition.ts:50-90](file://packages/local-runtime-v2/src/service/cron/composition.ts#L50-L90)
- [cron/runtime-delivery.ts:13-25](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L13-L25)

---

## 性能考虑

1. **延迟初始化。** Cron `ready()` 与 scheduler 启动后的 recover 分离，避免启动阻塞调度器。
2. **异步执行泵。** Cron executor 使用 `inFlight`、`queue` 和泵 Promise，防止同一 cronId 的多次触发产生不可控并发。
3. **事务优先。** scheduled trigger 的 pending 写入在事务中完成，失败时立即返回错误码。
4. **比较并交换。** 终端状态写入使用 CAS，使重复调度、重启、队列排空收敛到单一权威结果。
5. **最小页面。** Cron 定义分页最大 200，service 默认 50，避免全量加载影响响应时间。
6. **best effort 报告。** `trackDetached` 与 `reportFailure` 用于不影响已提交结果的路径。
7. **启动路径优化。** `runtime.ts` 注释明确移除了每次冷启动都进行 whole dataDir 复制的 layout migration 快照，改用 additive migration。

**本节来源**
- [runtime.ts:170-200](file://packages/local-runtime-v2/src/runtime.ts#L170-L200)
- [cron/orchestration/executor.ts:100-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L100-L200)
- [cron/orchestration/cron.service.ts:30-120](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts#L30-L120)
- [cron/composition.ts:120-185](file://packages/local-runtime-v2/src/service/cron/composition.ts#L120-L185)

---

## 故障排查指南

### Cron 相关常见问题

| 现象 | 可能原因 | 处理建议 |
| --- | --- | --- |
| 创建 Cron 时报 scheduler 缺失 | 当前 runtime 不拥有 Scheduler | 在拥有 electron runtime capabilities 的宿主中启用 scheduler，或将 Cron 作为可选服务 |
| 调度触发但未生成 run | definition 不存在或事务写入失败 | 检查 `CRON_NOT_FOUND` 与 `CRON_PERSIST_FAILED`，确认 schedulerId 与 definition 一致 |
| cron 被投递失败 | session archived、目标 agent 不匹配、target session 不存在 | 查看 `deliverRuntimeCron` 的错误码；使用 `sessionCreation` 重新创建或修正目标会话 |
| 同名 cron 重复执行 | 手动触发或调度器多次回调 | executor 已通过 idempotency key 与 pending run 合并；若仍异常，检查 runId 是否与调度器信封一致 |
| 重启后 cron 未恢复 | `recoverPendingRuns` 被禁用 | 确保 `initializeCronService` 的 `recoverPendingRuns` 默认为 true |
| 会话无法删除 | 会话被 active cron 定义拥有 | 使用 `isSessionOwnedByDefinition` 判断；应删除 scheduled task 而非直接删除会话 |

```mermaid
stateDiagram-v2
    [*] --> 待执行
    待执行 --> 创建会话中 : "接受触发"
    创建会话中 --> 投递会话中 : "会话创建成功"
    创建会话中 --> 失败 : "会话创建错误"
    投递会话中 --> 已完成 : "turn 成功"
    投递会话中 --> 投递失败 : "turn 被拒绝"
    投递失败 --> 已完成 : "记录终端状态"
    失败 --> 已完成 : "记录失败状态"
    已完成 --> [*]
```

**图表来源 **
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)
- [cron/runtime-delivery.ts:26-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L26-L50)

### Channel 相关问题

- 通道最终回复未出现：检查 `terminalReplies` 是否被连接到 product 的 final replies delivery。
- typing 不更新：确认 `turnLifecycle` 是否通过 `ChannelTurnLifecycleOptions.typing` 提供 start/end 投递。
- 历史 IM 凭据反复迁移：确认 `LegacyCredentialMigrationReceipt.run` 是否被包装在一次迁移动作中，并且偏好值可写。

### Review 与安全性问题

- turn 被拒绝：检查 turn admission policy、plan entry、questionnaire 和 session 状态。
- 输出安全告警：检查 content-safety service、safety.review 配置与 product executor 的 `reportFailure`。
- review fallback 失败：plan lifecycle 会使用 best-effort 报告，不应当中断主流程。

**本节来源**
- [services.ts:1150-1320](file://packages/local-runtime-v2/src/services.ts#L1150-L1320)
- [cron/orchestration/executor.ts:1-200](file://packages/local-runtime-v2/src/service/cron/orchestration/executor.ts#L1-L200)
- [cron/runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)
- [channel-system/initialize.ts:1-26](file://packages/local-runtime-v2/src/service/channel-system/initialize.ts#L1-L26)

---

## 结论

`local-runtime-v2` 的服务层以“初始化函数 + 组合工厂 + 对外类型契约”的模式组织，Channel、Cron、Prompt Config、Memory、Review、Workspace、Plugin System 和 MCP 均通过 `services.ts` 集中装配，并由 `runtime.ts` 控制数据布局迁移、数据库初始化、owner lifecycle 和关闭顺序。

对扩展者而言，最重要的实践是：

- 不要直接构造底层仓储或调度器；通过 `initializeCronService`、`initializePluginService`、`initializeMcpServiceWithOAuth`、`initializeWorkspaceSystem`、`initializeOptionalChannelSystem` 等入口获得稳定对象。
- 理解 Cron 的三层结构：定义与运行存储、调度与生命周期编排、会话与 turn 投递。
- 理解 Channel 的可拔插性：它是 electron runtime 的增强能力，通过 `ChannelSystemOwner` 暴露 minimal interface。
- 理解 Session Memory 实际位于 session-system 与 db schema，而不是单一 memory service。
- 理解 review 与安全管线位于 turn admission 与 output safety 中间。
- 在自定义 application 中，应该拿到 `RuntimeServices`，再按需取得 `cron`、`channelSystem`、`promptConfig`、`workspace`、`plugin`、`mcp`、`sessionSystem`、`turnSystem` 等能力。

**本节来源**
- [services.ts:369-1320](file://packages/local-runtime-v2/src/services.ts#L369-L1320)
- [runtime.ts:170-300](file://packages/local-runtime-v2/src/runtime.ts#L170-L300)