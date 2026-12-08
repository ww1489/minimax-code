# 编排与调度：background-task、cron、goal

<cite>
**本文引用的文件**   
- [packages/agent-modules/background-task/src/index.ts](file://packages/agent-modules/background-task/src/index.ts)
- [packages/agent-modules/background-task/src/types.ts](file://packages/agent-modules/background-task/src/types.ts)
- [packages/agent-modules/background-task/src/local.ts](file://packages/agent-modules/background-task/src/local.ts)
- [packages/agent-modules/background-task/src/manager.ts](file://packages/agent-modules/background-task/src/manager.ts)
- [packages/agent-modules/background-task/src/status.ts](file://packages/agent-modules/background-task/src/status.ts)
- [packages/agent-modules/background-task/src/errors.ts](file://packages/agent-modules/background-task/src/errors.ts)
- [packages/agent-modules/background-task/src/id.ts](file://packages/agent-modules/background-task/src/id.ts)
- [packages/agent-modules/background-task/src/in-memory-store.ts](file://packages/agent-modules/background-task/src/in-memory-store.ts)
- [packages/agent-modules/background-task/src/in-memory-output-store.ts](file://packages/agent-modules/background-task/src/in-memory-output-store.ts)
- [packages/agent-modules/cron/src/index.ts](file://packages/agent-modules/cron/src/index.ts)
- [packages/agent-modules/cron/src/types.ts](file://packages/agent-modules/cron/src/types.ts)
- [packages/agent-modules/cron/src/registry.ts](file://packages/agent-modules/cron/src/registry.ts)
- [packages/agent-modules/cron/src/executor.ts](file://packages/agent-modules/cron/src/executor.ts)
- [packages/agent-modules/cron/src/busy-queue.ts](file://packages/agent-modules/cron/src/busy-queue.ts)
- [packages/agent-modules/cron/src/active-hours.ts](file://packages/agent-modules/cron/src/active-hours.ts)
- [packages/agent-modules/cron/src/report-delivery.ts](file://packages/agent-modules/cron/src/report-delivery.ts)
- [packages/agent-modules/cron/src/retired-cleanup.ts](file://packages/agent-modules/cron/src/retired-cleanup.ts)
- [packages/agent-modules/cron/src/host-ports.ts](file://packages/agent-modules/cron/src/host-ports.ts)
- [packages/agent-modules/cron/src/host-utils.ts](file://packages/agent-modules/cron/src/host-utils.ts)
- [packages/agent-modules/goal/src/index.ts](file://packages/agent-modules/goal/src/index.ts)
- [packages/agent-modules/goal/src/types.ts](file://packages/agent-modules/goal/src/types.ts)
- [packages/agent-modules/goal/src/store-port.ts](file://packages/agent-modules/goal/src/store-port.ts)
- [packages/agent-modules/goal/src/kickoff-identity.ts](file://packages/agent-modules/goal/src/kickoff-identity.ts)
- [packages/agent-modules/goal/src/objective-digest.ts](file://packages/agent-modules/goal/src/objective-digest.ts)
- [packages/agent-modules/goal/src/objective-updated.ts](file://packages/agent-modules/goal/src/objective-updated.ts)
- [packages/agent-modules/goal/src/continuation.ts](file://packages/agent-modules/goal/src/continuation.ts)
- [packages/agent-modules/goal/src/final-reply.ts](file://packages/agent-modules/goal/src/final-reply.ts)
- [packages/agent-modules/goal/src/budget-limit.ts](file://packages/agent-modules/goal/src/budget-limit.ts)
- [packages/agent-modules/goal/src/usage-recovery.ts](file://packages/agent-modules/goal/src/usage-recovery.ts)
- [packages/agent-modules/goal/src/tool-defs.ts](file://packages/agent-modules/goal/src/tool-defs.ts)
- [packages/agent-modules/goal/src/tool-impls.ts](file://packages/agent-modules/goal/src/tool-impls.ts)
- [packages/agent-modules/goal/src/verification/verifier-port.ts](file://packages/agent-modules/goal/src/verification/verifier-port.ts)
- [packages/agent-modules/goal/src/verification/subagent.ts](file://packages/agent-modules/goal/src/verification/subagent.ts)
- [packages/agent-modules/goal/src/verification/evaluator-adapter.ts](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts)
- [packages/agent-modules/goal/src/verification/evidence-brief.ts](file://packages/agent-modules/goal/src/verification/evidence-brief.ts)
- [packages/agent-modules/goal/src/verification/transcript-window.ts](file://packages/agent-modules/goal/src/verification/transcript-window.ts)
- [packages/agent-modules/goal/src/verification/verification-policy.ts](file://packages/agent-modules/goal/src/verification/verification-policy.ts)
- [packages/agent-modules/goal/src/verification-interrupted.ts](file://packages/agent-modules/goal/src/verification-interrupted.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可用性考虑](#性能与可用性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

编排与调度子系统把“用户意图”“定时任务”和“后台执行单元”统一成可观测、可恢复的持久化工作流。三个子包承担明确分工：

- `@mavis/background-task` 定义通用后台任务领域模型、状态迁移、输出流存储以及内存测试实现。它是一个无 IO 的设计边界，真正落盘、网络调用和进程调度由宿主实现。
- `@mavis/cron` 提供计划任务注册、有效时段检查、会话保留清理、报告投递，以及与宿主的 session、代理启动、消息队列、IM 渠道等接口解耦。
- `@mavis/goal` 暴露给语言模型的是 `create_goal` / `update_goal` / `get_goal` 工具；其内部完成预算上限、用量恢复、目标摘要、续跑恢复、最终回复与独立验证闭环。

三者并非彼此替代：`cron` 可以触发 Goal 或背景任务，Goal 的工作结果可通过 cron 的报告投递能力送达 IM；背景任务为更长生命周期、需要流式结果的状态机执行提供基础抽象。文档以源码为基础，说明每个包的协作点、边界和数据流向。

[本节不直接分析具体源文件，因此不提供章节来源]

## 项目结构

三个包都遵循“共享契约 + 宿主注入”的组织方式：包内保持纯逻辑或内存实现，IO、配置和运行时对象通过显式参数或宿主工具注入。

```mermaid
graph TB
    subgraph "背景任务模块"
        BTTypes["类型与本地实现"]
        BTStatus["状态辅助"]
        BTManager["任务管理器"]
        BTStore["任务存储契约"]
        BTOutput["输出存储契约"]
        BTInMemory["内存测试实现"]
    end

    subgraph "定时任务模块"
        CRegistry["计划任务注册表"]
        CExecutor["任务执行器"]
        CQueue["忙队列"]
        CActiveHours["有效时段"]
        CReport["报告投递"]
        CCleanup["退休清理"]
        CPorts["宿主端口"]
        CHostUtils["宿主工具"]
    end

    subgraph "目标模块"
        GToolDef["工具定义"]
        GToolImpl["工具实现"]
        GContinuation["续跑与提示"]
        GFinalReply["最终回复门控"]
        GBudget["预算限制"]
        GUsageRecovery["用量恢复"]
        GVerification["独立验证适配器"]
        GStorePort["持久化端口"]
    end

    CRegistry --> CExecutor
    CExecutor --> CQueue
    CExecutor --> CActiveHours
    CExecutor --> CReport
    CExecutor --> CPorts
    CExecutor --> CHostUtils
    CRegistry --> CPorts
    CRegistry --> CHostUtils

    GToolDef --> GToolImpl
    GToolImpl --> GStorePort
    GToolImpl --> GContinuation
    GToolImpl --> GFinalReply
    GToolImpl --> GBudget
    GToolImpl --> GUsageRecovery
    GVerification --> GStorePort

    CExecutor -.可选触发.-> GToolImpl
    CReport -.IM通道.-> CPorts
```

**图示来源**
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/goal/src/tool-impls.ts:1-200](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L200)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

### background-task 结构要点

- `types.ts` 和 `local.ts` 共同描述任务实体、查询、列表、事件、输出流、运行器和存储接口。
- `status.ts` 维护活动状态、终止状态与迁移合法性判断。
- `manager.ts` 是任务生命周期协调器，负责入队、状态变更、停止、完成、失败和事件追加。
- `errors.ts` 定义结构化错误与 `normalizeTaskError` 归一化。
- `id.ts` 提供带前缀的任务 ID 与事件 ID 生成。
- `in-memory-store.ts` 和 `in-memory-output-store.ts` 供测试和适配使用，不做外部 IO。
- `index.ts` 集中导出类型、状态辅助、错误、ID、默认管理器和内存存储。

### cron 结构要点

- `types.ts` 包含计划任务的输入配置、前端导出的 Schema 与运行时任务状态。
- `registry.ts` 在启动时扫描并注册所有计划任务，计算下次运行时间、清理会话历史孤儿。
- `executor.ts` 负责单条执行的完整流程：活跃时段、根会话、会话创建、执行、历史记录写入、报告投递、失败处理。
- `busy-queue.ts` 对忙碌会话中的 cron 结果执行最新一条胜出、过期丢弃的队列机制。
- `active-hours.ts` 用 UTC/指定时区解析当前分钟数并判断窗口。
- `report-delivery.ts` 聚合文本、发送显式频道、批量投递到绑定频道。
- `retired-cleanup.ts` 删除已废弃内置任务配置。
- `host-ports.ts` 声明 CronStore、SessionLifecycle、AgentSpawner、ChannelDelivery、MessageQueue 等端口。
- `host-utils.ts` 注入日志、指标、上下文工厂、AppError 与时序辅助。
- `index.ts` 向上层宿主导出注册器、执行器、清理函数、忙队列、有效时段、类型、Schema 与宿主配置函数。

### goal 结构要点

- `types.ts` 定义线程目标状态、验证枚举、状态原因、提交信号、附件和校验约束。
- `store-port.ts` 是目标模块唯一的持久化入口，决定工具实现与 HTTP API 的行为。
- `tool-defs.ts` / `tool-impls.ts` 向 LLM 暴露三个工具名，并保持与 codex 一致的工具名称约定。
- `kickoff-identity.ts` 标识出由系统/上层排入的目标开启队列项。
- `objective-digest.ts` 生成目标摘要，用于乐观并发检测。
- `objective-updated.ts` 渲染用户编辑后的目标提示。
- `continuation.ts` 负责开启、继续、无进展提示、恢复审计等提示模板。
- `final-reply.ts` 阻止已提交完成的后续工具调用并处理空响应重试。
- `budget-limit.ts` 渲染预算达到上限的提示信息。
- `usage-recovery.ts` 决定账号配额恢复后是否自动重新尝试。
- `verification/*` 封装 evaluator 与 subagent 两种验证后端，并与主工作对话记录裁剪、证据摘要和路由策略协同。

**章节来源**
- [packages/agent-modules/background-task/src/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/cron/src/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [packages/agent-modules/cron/src/host-ports.ts:1-200](file://packages/agent-modules/cron/src/host-ports.ts#L1-L200)
- [packages/agent-modules/goal/src/index.ts:1-200](file://packages/agent-modules/goal/src/index.ts#L1-L200)
- [packages/agent-modules/goal/src/tool-defs.ts:1-200](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L200)

## 核心组件

### background-task 的核心职责

后台任务组件的重点不是自行创建进程，而是提供跨运行时的任务契约与一致性规则：

| 概念 | 作用 |
|---|---|
| `BackgroundTask` | 保存任务 ID、种类、所有者会话、状态、起止时间、父任务、输出引用、错误、用量和元数据。 |
| `TaskStore` | 任务行 CRUD、状态更新、生命周期事件追加。 |
| `TaskOutputStore` | 流式写入、按偏移读取、尾部读取和完结摘要。 |
| `TaskRunner` | 按任务种类执行 `start` 和 `stop`，并可上报运行期句柄。 |
| `DefaultBackgroundTaskManager` | 编排 store、output store、runners，并保证状态迁移和事件追加。 |
| `Status` 辅助 | 把状态划分为活动状态、终止状态与合法迁移。 |

`manager.ts` 中最重要的方法是：

1. `start`：查找 runner，创建任务行，发射 `created`，然后调用 runner.start，并将成功结果写回 `running`，失败写回 `failed`。
2. `stop`：从非终止态进入 `stopping`，通知 runner，再写成 `canceled`，并把 reason 转为 `TASK_CANCELED` 错误。
3. `complete` / `fail`：根据选项写出 `succeeded` 或 `failed`，并可附带 outputRef、usage 与 metadata。
4. `emit`：统一生成 event ID、递增序列号，追加到 store。

这意味着“订阅 deliver”实际上要订阅两类内容：任务行的查询结果，以及 `appendEvent` 追加的任务生命周期事件。当前公共 `index.ts` 没有暴露直接的事件订阅 API；真正的消费者应由宿主的 store 实现或上层 orchestrator 提供轮询/监听。

### cron 的核心职责

定时任务子系统把“配置是否应执行”和“执行后果如何落地”分开：

- `registry.ts` 负责持久化配置扫描、注册任务、跳过无效注册、计算下次运行时间，并在启动后触发会话保留扫描和孤儿清理。
- `executor.ts` 负责单条 execute 的运行时决策。它会检查禁用、活跃时段、重复运行，并区分 root session、new session、session id 三种模式。
- `busy-queue.ts` 解决“会话仍在工作”时 cron 结果的排队与去重。同一 `sessionId:cronName` 只保留最后一条。
- `active-hours.ts` 避免在非允许时间段内意外占用模型资源。
- `report-delivery.ts` 提供收集响应文本、发送显式 channel、批量投递到绑定频道三种能力。
- `retired-cleanup.ts` 防止旧内置任务重启后变成幽灵任务。

### goal 的核心职责

Goal 是面向模型的“长轮次目标”，它并不自己实现所有业务，而是通过 Store 端口、工具定义、提示模板和验证适配器形成完整循环：

- 工具层让模型发起目标、提议结束、只读查看。
- 预算层拒绝越界请求或提示收尾。
- 用量恢复层对账号配额类暂停做确定性自动恢复判定。
- 验证层对 `complete` 提案进行一次独立核查，再决定是否写入完成状态。
- 续跑层保证中断后的下一次对话能安全取回真实状态。

**章节来源**
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/background-task/src/status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)
- [packages/agent-modules/background-task/src/errors.ts:1-76](file://packages/agent-modules/background-task/src/errors.ts#L1-L76)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/cron/src/busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)
- [packages/agent-modules/goal/src/tool-defs.ts:1-200](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L200)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

## 架构总览

下面这张图展示三个包之间的职责边界与实际耦合。背景任务和 Goal 都以“纯逻辑 + 存储端口”的形式降低宿主耦合；Cron 则显式通过 host port 获取 CronStore、会话、代理、IM 和消息队列。

```mermaid
graph LR
    Host["宿主应用"]

    subgraph BackgroundTask
        BManager["DefaultBackgroundTaskManager"]
        BStore["TaskStore"]
        BOps["TaskOutputStore"]
        BR["TaskRunner"]
    end

    subgraph Cron
        Registry["CronRegistry"]
        Executor["CronExecutor"]
        Queue["BusyQueue"]
        Active["ActiveHours"]
        Report["ReportDelivery"]
        Ports["CronStorePort 等"]
        Utils["configureCronHost"]
    end

    subgraph Goal
        ToolDefs["create_goal / update_goal / get_goal"]
        ToolImpls["Tool 实现"]
        Store["ThreadGoalStore 端口"]
        Verif["VerifierPort 适配器"]
    end

    Host --> BManager
    Host --> Registry
    Host --> ToolImpls

    BManager --> BStore
    BManager --> BOps
    BManager --> BR

    Registry --> Executor
    Registry --> Ports
    Registry --> Utils
    Executor --> Queue
    Executor --> Active
    Executor --> Report
    Executor --> Ports
    Executor --> Utils

    ToolImpls --> Store
    ToolImpls --> ToolDefs
    Store --> Verif
```

**图示来源**
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/cron/src/registry.ts:1-200](file://packages/agent-modules/cron/src/registry.ts#L1-L200)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/goal/src/tool-impls.ts:1-200](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L200)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

## 详细组件分析

### 背景任务：任务生命周期

#### 状态机设计

状态分为两类：

- 活动状态：`queued`、`running`、`stopping`。
- 终止状态：`succeeded`、`failed`、`canceled`、`lost`。

`status.ts` 不仅给出两个集合，还实现了三条规则：

1. 相同状态属于合法迁移。
2. 当前已是终止状态时不允许再迁移。
3. 不同初始状态下允许的下一个状态由 `from` 固定决定。

`queued` 可直接进入运行、停止、已完成、失败、取消或丢失；`running` 允许停止、成功、失败、取消、丢失；`stopping` 最终只能落入成功、失败、取消、丢失。这避免了直接由 `stopped` 这类拼写错误或业务误判跳回活动状态的隐患。

#### manager.ts 的关键流程

`start` 会依次完成以下步骤：

```mermaid
flowchart TD
    Start(["start(request)"]) --> FindRunner["按 kind 查找 TaskRunner"]
    FindRunner --> NotFound{"Runner 存在?"}
    NotFound -->|否| ThrowError["抛出 TASK_RUNNER_NOT_FOUND"]
    NotFound -->|是| Create["create 任务行，status=queued"]
    Create --> EmitCreated["appendEvent created"]
    EmitCreated --> RunnerStart["runner.start(task, input)"]
    RunnerStart --> Success{"启动成功?"}
    Success -->|是| MarkRunning["patch status=running，写入 startedAt"]
    MarkRunning --> EmitStarted["appendEvent started"]
    EmitStarted --> ReturnRunning["返回 running 任务"]
    Success -->|否| MarkFailed["patch status=failed，写入 endedAt 与 lastError"]
    MarkFailed --> EmitCompleted["appendEvent completed failed"]
    EmitCompleted --> ReturnFailed["返回 failed 任务"]
```

**图示来源**
- [packages/agent-modules/background-task/src/manager.ts:60-120](file://packages/agent-modules/background-task/src/manager.ts#L60-L120)

`stop` 的流程体现“先标记停止，再回调 runner，最后写回 canceled”的一致性顺序：

1. 若已是终止态，直接返回现有任务，避免重复写入。
2. 若已在 `stopping`，也不重复开始停止流程。
3. 写回 `stopping` 并附加 `stop_requested` 事件。
4. 调用 runner.stop；无论成功失败，都写回 `canceled`，成功时可选附加 `TASK_CANCELED` 错误信息，失败时包装为 `TASK_STOP_FAILED`。

```mermaid
flowchart TD
    Stop(["stop(taskId, reason)"]) --> FetchTask["读取任务"]
    FetchTask --> Terminal{"是否终止态?"}
    Terminal -->|是| ReturnExisting["直接返回当前任务"]
    Terminal -->|否| IsStopping{"是否正在停止?"}
    IsStopping -->|是| ReturnExisting
    IsStopping -->|否| PatchStopping["patch stopping"]
    PatchStopping --> EmitStopRequested["appendEvent stop_requested"]
    EmitStopRequested --> CallStop["runner.stop(taskId, reason)"]
    CallStop --> StopOk{"停止成功?"}
    StopOk -->|是| PatchCanceled["patch canceled，可选写入 TASK_CANCELED"]
    StopOk -->|否| PatchCanceledFail["patch canceled，包装 TASK_STOP_FAILED"]
    PatchCanceled --> EmitCompletedCanceled["appendEvent completed canceled"]
    PatchCanceledFail --> EmitCompletedFailed["appendEvent completed canceled 且 stopFailed"]
    EmitCompletedCanceled --> EndStop(["返回 canceled"])
    EmitCompletedFailed --> EndStop
```

**图示来源**
- [packages/agent-modules/background-task/src/manager.ts:120-175](file://packages/agent-modules/background-task/src/manager.ts#L120-L175)

#### 停止级联终止的解释

任务自身只知道自己被调度的 owner session、tool call 与父任务；真正的级联终止策略应当由宿主或更高层 orchestrator 决定。但 background-task 包已提供级联所需的可靠前提：

- `parentTaskId` 可用于回溯父任务关系。
- `ownerSessionId` 可确定任务归属的用户会话。
- `kind` 允许按 bash、subagent、workflow、custom 分类处理。
- `stopping → canceled` 的迁移路径为宿主统一停掉子任务提供稳定钩子。
- 停止事件携带 reason，适合传入“谁触发了停止”。
- 内存 store 支持按 query 列出未交付任务，适合周期性发现需要取消的剩余分支。

因此，推荐宿主在 stopAll 时采用以下策略：

| 步骤 | 行为 |
|---|---|
| 第一步 | 按 `ownerSessionId` 查询所有活动任务。 |
| 第二步 | 按 `parentTaskId` 构建子任务图。 |
| 第三步 | 先停叶子任务，再停父任务。 |
| 第四步 | 忽略已经处于 `stopping`、`canceled`、`failed`、`succeeded`、`lost` 的任务。 |
| 第五步 | 将单个停止异常隔离为日志与告警，不应导致整个会话停止失败。 |
| 第六步 | 若 store 支持 snapshot 或未交付查询，可在完成后再次确认不再残留活动任务。 |

#### 任务入队、订阅 deliver 与停止示例

由于本包无 IO，代码层面应把“提交任务”“订阅事件”“停止全部”理解为宿主侧的组合操作：

- 提交任务：实例化 `DefaultBackgroundTaskManager`，传入 `TaskStore`、`TaskOutputStore` 和 `TaskRunner[]`，再调用 `start({ kind, ownerSessionId, description, toolCallId, parentTaskId, input })`。
- 订阅 deliver：宿主的 `TaskStore` 实现负责 `appendEvent`。上层消费端通过 `listEvents(taskId?)` 或通过宿主 API/事件总线拉取任务生命周期事件。当收到 `completed` 时，应使用 `readOutput(taskId, { stream })` 取得 `stdout`、`stderr`、`transcript`、`final_result`。
- 调用 stopAll：遍历目标 `ownerSessionId` 下 `undeliveredOnly` 的活动任务，逐个调用 `stop(taskId, 'USER_STOPPED')`；对 `stopping` 或终止态任务静默跳过。
- 产出输出：由实际 runner 通过 `TaskOutputStore.append` 写入 `taskId` 对应的 chunk；读取时使用 `offset` 与 `limitBytes` 分页。

**章节来源**
- [packages/agent-modules/background-task/src/types.ts:1-210](file://packages/agent-modules/background-task/src/types.ts#L1-L210)
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/background-task/src/status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)
- [packages/agent-modules/background-task/src/local.ts:1-200](file://packages/agent-modules/background-task/src/local.ts#L1-L200)
- [packages/agent-modules/background-task/src/in-memory-store.ts:1-172](file://packages/agent-modules/background-task/src/in-memory-store.ts#L1-L172)
- [packages/agent-modules/background-task/src/in-memory-output-store.ts:1-129](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L1-L129)

### cron：注册、轮询与执行

#### registry.ts 注册的计划任务项

`registry.ts` 暴露了以下关键要素：

| 概念 | 含义 |
|---|---|
| `CronRegistryOptions.scheduler` | 必须由宿主提供的 `CronSchedulerPort`；缺失时抛出 `CRON_SCHEDULER_MISSING`。 |
| `CronRegistryOptions.unrefTimers` | 控制短生命周期嵌入主机退出前是否需要保持定时器。 |
| `CronRegistryStartOptions.restoredTaskExecution` | `quarantined` 表示磁盘恢复任务仅注册供检查和修改，不会立即执行。 |
| `start()` | 扫描所有 agent 的配置，构造 `CronTaskState`，注册 job，计算 `nextRun`。 |
| `stop()` | 逐个停止 job，清空任务映射。 |
| `listTasks(agentName)` | 返回给定 agent 的全部任务状态。 |

启动时还会发起两次 fire-and-forget 清理：

1. `cleanupAllCronSessions`：确保 daemon 重启后按持久化的保留策略归档会话，避免因缺少内存 map 而丢失规则。
2. `cleanupOrphanCronSessions(aliveKeys)`：删除用途匹配已不存在 cron 配置的会话孤儿。关键在于，存活键来自磁盘上的配置集合，而不是已成功注册的任务集合；因此临时无法解析 schedule 的任务不会误删用户的会话。

#### executor.ts 的轮询与 busy-queue 排队

`CronExecutor.execute` 的执行主线如下：

```mermaid
flowchart TD
    Enter(["execute(state, options)"]) --> ForceCheck{"options.force?"}
    ForceCheck --> Disabled{"task disabled?"}
    Disabled -->|非强制| SkipDisabled["返回 executed=false reason=disabled"]
    Disabled --> ActiveHours["isWithinActiveHours"]
    ActiveHours --> TimezoneOk{"时区有效?"}
    TimezoneOk -->|否| SkipTimezone["reason=invalid_timezone"]
    TimezoneOk --> RunningCheck{"state.status === running?"}
    RunningCheck -->|是| SkipRunning["reason=already_running"]
    RunningCheck -->|否| SetRunning["设置 state.status=running"]
    SetRunning --> ResolveSession["根据 mode 解析会话"]
    ResolveSession --> SpawnTurn["创建会话并执行 cron 任务"]
    SpawnTurn --> RecordHistory["写入 appendSessionRun"]
    RecordHistory --> Delivery["delivery 或 IM 自动投递"]
    Delivery --> BusyQueue["如果目标会话忙碌，入队最新值"]
    BusyQueue --> Finish(["返回 ExecuteResult"])
```

**图示来源**
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/cron/src/busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)

`busy-queue.ts` 的设计重点有三点：

1. **最新值胜出**。`enqueue` 会替换同 `sessionId:agentName:cronName` 的已有条目，并通过旧的 resolveDrain 返回 `'replaced'`，使原等待方感知它已失效。
2. **过期丢弃**。TTL 为 `TTL_MS = 30 * 60 * 1000`，超过 TTL 的条目在 `drain` 阶段得到 `'expired'`。
3. **释放条件分散**。`finish`、`error`、`abort` 事件都会调用对应 sessionId 的 `drain`，避免消息永久滞留。

注意 `removeCron` 的存在很重要：即使用户删除了 cron 配置，已经进入队列的消息仍可被清理，否则会伪装成 cron 仍在运行。

#### active-hours.ts 的有效时段

`isWithinActiveHours` 的逻辑非常明确：

- 未配置 `activeHours` 时，始终返回 `true`。
- 否则把 start 与 end 转成分钟数。
- 正常区间内要求 `current >= start && current < end`。
- 跨越午夜时，只要 current 落在 `[start, 24:00)` 或 `[0, end)`，就认为有效。
- 时区通过 `Intl.DateTimeFormat` 的 `timeZone` 属性取得当前小时与分钟。

若 timezone 无效，`executor.ts` 会捕获错误并以 `invalid_timezone` 跳过执行，而不是直接抛异常中断调度。

#### report-delivery.ts 的报告投递

该模块提供三类能力：

| 函数 | 作用 |
|---|---|
| `collectCronTurnText` | 按 sessionId 收集 cron 轮次的 agent 文本，跳过 user echo，对 full message 与 chunk 的去重，并在 5 分钟内超时。 |
| `deliverToChannel` | 根据 `delivery: { channel, chatId }` 调用 channel runner 的 `sendProactiveMessage`。 |
| `deliverToAllBoundChannels` | 调用 `listBindingsByAgent` 去重后向所有绑定频道投递；可用 MessageQueue 作为通道限流。 |

`supportsImAutoDelivery` 通过是否存在 `listBindingsByAgent` 方法判断 IM 自动投递能力。即使没有绑定也不会失败；没有 channel delivery 端口则会跳过投递并记录 warn。

#### retired-cleanup.ts 的退休清理

`RETIRIED_CRON_NAMES` 包含 `idle-progress-check`、`hourly-patrol`、`skill-evolve-nightly`。`cleanupRetiredCronTasks` 会遍历每个 agent 目录下的 crons 目录，同时处理新 `.md` 格式和旧的 `<name>/config.yaml` 目录格式。删除失败会被静默忽略，因此它是幂等的，不影响正常启动。

#### host-ports 与 host-utils 的通信方式

Cron 包不直接 import 宿主类的构造函数，而是要求宿主在启动时调用 `configureCronHost(...)`。这样做的收益是：

- `executor.ts` 和 `registry.ts` 通过 `getCronStore`、`getSessionLifecycle`、`getAgentSpawner`、`getChannelDelivery`、`getMessageQueue` 在调用时才查活实例。
- 测试可使用 `resetCronHostForTesting` 重置。
- 日志、指标、AppError、nowMs、formatLocalMonthDayTime 都可通过同一入口覆盖。
- 如果没有注册端口，`host-utils.ts` 中的 fallback 会抛出清晰错误，避免在深层执行时才出现难以诊断的错误。

#### 注册 cron job 的完整配置片段

根据 `types.ts` 中的 Schema 与注释，一个合法的 cron 配置应至少具备 `schedule`、`prompt`、`session` 和 `delivery`。前端配置会进一步接受 frontmatter 字段。完整最小配置形式包括：

| 字段 | 必填 | 说明 |
|---|---|---|
| `schedule` | 是 | 调度表达式或单次任务描述。 |
| `scheduleType` | 否 | 默认 `cron`；也可以是 `once`。 |
| `runAtMs` | 条件必填 | 单次任务时需要绝对毫秒时间戳。 |
| `timezone` | 否 | 影响 `isWithinActiveHours` 的时间基准。 |
| `activeHours` | 否 | `{ start, end }` 形如 `"HH:MM"`。 |
| `session.mode` | 是 | `root`、`sessionId` 或 `new`。 |
| `keepSessions` | 否 | 正整数保留最近 N 条，`null` 不清理，省略表示不清理。 |
| `prompt` | 是 | 新 `.md` 格式的前言之外正文部分。 |
| `delivery.channel` | 是 | 显式投递时必需。 |
| `delivery.chatId` | 是 | 显式投递时必需。 |
| `deleteAfterRun` | 否 | 执行后删除 cron 配置。 |

```text
{
  "schedule": "每 30 分钟",
  "scheduleType": "cron",
  "timezone": "Asia/Shanghai",
  "activeHours": {
    "start": "09:00",
    "end": "18:00"
  },
  "session": {
    "mode": "new",
    "keepSessions": null
  },
  "prompt": "请汇总当前项目的重要变更，并列出下一步建议。",
  "delivery": {
    "channel": "my-feishu-bot",
    "chatId": "chat_123456"
  }
}
```

对于新的 `.md` cron 文件，host 会把 `schedule`、`session`、`delivery` 等字段解析为 `CronConfig`，并把 prompt 放入 markdown body。`StoredSessionConfigSchema` 还兼容旧版 `mode: "main"`，会在加载时转换为 `root`；写入方必须始终输出 `root`。

**章节来源**
- [packages/agent-modules/cron/src/types.ts:1-200](file://packages/agent-modules/cron/src/types.ts#L1-L200)
- [packages/agent-modules/cron/src/registry.ts:1-200](file://packages/agent-modules/cron/src/registry.ts#L1-L200)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/cron/src/busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)
- [packages/agent-modules/cron/src/active-hours.ts:1-43](file://packages/agent-modules/cron/src/active-hours.ts#L1-L43)
- [packages/agent-modules/cron/src/report-delivery.ts:1-200](file://packages/agent-modules/cron/src/report-delivery.ts#L1-L200)
- [packages/agent-modules/cron/src/retired-cleanup.ts:1-70](file://packages/agent-modules/cron/src/retired-cleanup.ts#L1-L70)
- [packages/agent-modules/cron/src/host-ports.ts:1-200](file://packages/agent-modules/cron/src/host-ports.ts#L1-L200)
- [packages/agent-modules/cron/src/host-utils.ts:1-200](file://packages/agent-modules/cron/src/host-utils.ts#L1-L200)

### goal：发起者标识、目标摘要、续跑、最终回复与预算

#### kickoff-identity.ts 发起者标识

`kickoff-identity.ts` 只保留低基数的身份常量与识别函数：

- `THREAD_GOAL_KICKOFF_PREFIX = 'thread-goal-kickoff:'`
- `THREAD_GOAL_KICKOFF_ORIGIN_TYPE = 'thread-goal-kickoff'`
- `readThreadGoalKickoffOriginRecord` 只识别 origin 中的 type 等于该常量的对象。
- `isThreadGoalKickoffQueueItem` 通过 clientRequestId 前缀或 origin 类型判断。

这种设计的意义是：只有上层 Owner（例如 local-runtime-v2）负责组装这些 item；普通 Queue reader 不需要理解 Goal 的实现细节，只需要知道“这条 queue 消息应该交给 Goal 开启流程”。

#### objective-digest.ts 目标摘要

摘要只有一行：对原始 objective 字符串做 SHA-256，并返回 hex 串。它主要用于：

- 比较用户编辑前后的 objective 是否发生变化。
- 参与 CAS 的 `rejectIfObjectiveChangedFrom` 语义。
- 作为 verifier 输入中的 objectiveDigest，证明本次核验针对的确实是上次 turn 提交的版本。

需要注意，这里做的是字符串级哈希，不包含 trim 规范化；因此上游应在提交前进行修剪，避免因为空白差异造成误判。

#### objective-updated.ts 状态变更提示

`renderObjectiveUpdatedPrompt` 把用户的新 objective 以 XML 安全转义后的形式放入 `<untrusted_objective>`，并打印当前已使用 token、token budget 和剩余 token。它的特殊语义在于：

- 用户编辑目标后会清空目标自身的 limit。
- 用量保留不变。
- 提示里明确要求 worker 在继续实质性工作之前，先检查新目标是否带数字上限，必要时调用 `get_goal`，再用 `update_goal(mode="token_budget")` 只设置客观目标明确指出的 cap。
- 禁止从“尽快”“别太贵”之类模糊措辞推断 cap。

因此这个提示既是 UI 提示，也是防止模型把新 objective 当作更高优先级指令的安全边框。

#### continuation.ts 续跑断点恢复

`continuation.ts` 不只是模板，它定义了 Goal 工作协议：

- `renderKickoffPrompt` 注入完整 Goal 契约。
- `renderContinuationPrompt` 追加简短提示，避免每次重复 objective，从而保持缓存前缀稳定。
- `renderNudgePrompt` 在无进展时追加 nudge。
- `DEFAULT_GOAL_RECOVERY_TEMPLATE` 要求 worker 在 resume、预算变化、撤回 turn 或运行时恢复后先调用 `get_goal`，以数据库为准，不在 stale 记忆上继续工作。
- `DEFAULT_GOAL_TERMINAL_AUDITAL_TEMPLATE` 与 `DEFAULT_GOAL_RECOVERY_TERMINAL_AUDIT_TEMPLATE` 提供五回合checkpoint，禁止仅为了心跳而调 `update_goal`。

续跑关键点在于：**不要假设对话历史可信**，必须以 `get_goal` 返回的 `goalId`、`objective`、`status` 为准。

#### final-reply.ts 最终回复生成

`final-reply.ts` 管理“completion proposal accepted”之后的 turn 生命周期。它有四个职责：

1. 向模型返回一次性指令 `GOAL_FINAL_REPLY_INSTRUCTION`。
2. 拒绝此 turn 中的任何后续工具调用，包括再次调 `update_goal`。
3. 当接受提案后的响应为空时，只重试一次。
4. 在 turn 结束时清理 run 与 turn 的关联状态。

判断依据是 `isAcceptedGoalCompletionResult`：它要求 toolName 为 `update_goal`，details.proposal.status 为 `complete` 且 proposal.accepted 为 `true`。

#### budget-limit.ts 预算上限与 usage-recovery.ts 用量恢复

`budget-limit.ts` 只做一件事：在 `tokens_used >= token_budget` 后渲染一条隐藏的内部提示，使 next hidden turn 明确告知 worker 令牌预算已达上限。这不是错误状态切换本身，而是视觉与引导层。

真正的配额恢复策略集中在 `usage-recovery.ts`：

| 函数 | 含义 |
|---|---|
| `THREAD_GOAL_AUTO_RECOVERABLE_USAGE_REASON` | 只有 `usage_limited(provider_quota)` 被视为账号配额自动恢复。 |
| `normalizeUsageRecoveryAtMs` | 过滤空值、非安全整数、过去时间、大于最大窗口的未来时间。 |
| `THREAD_GOAL_USAGE_RECOVERY_MAX_HORIZON_MS` | 最大恢复窗口为 8 天，兼顾周级别滚动窗口和时钟偏差。 |
| `isAwaitingUsageRecovery` | 只做形状检查：`usage_limited` + 正确 reason + 存在的 recoveryAtMs。 |
| `usageRecoveryDelayMs` | 返回需要等待的毫秒数；已过期时返回 0；不可恢复时返回 `undefined`。 |

两个原则非常重要：

1. 只有“明确的账号配额停止”才自动恢复；裸 429 或其他 BYOK 错误必须交给普通 breaker 或手动 resume 路径。
2. 只有可信任的未来回收时间才会被使用；不可信时应视为无自动恢复。

#### tool-defs.ts 与 tool-impls.ts 暴露给子代理的工具

`tool-defs.ts` 的三个工具保持了与 codex 相同的 name：

| 工具 | 执行模式 | 主要约束 |
|---|---|---|
| `create_goal` | sequential | 仅在用户或系统明确要求时创建；不允许凭空猜测；未完成 Goal 存在时必须拒绝。 |
| `update_goal` | sequential | `mode="status"` 提案 `complete` 或 `blocked`；`mode="token_budget"` 更新预算。两者不能混用。 |
| `get_goal` | parallel | 作为 `expected_goal_id`、`expected_updated_at`、`objectiveDigest` 的权威快照。 |

`resolveUpdateGoalMode` 的解析顺序是：

1. 显式 `mode="status"`。
2. 显式 `mode="token_budget"`。
3. 若同时存在状态字段与任一预算字段，返回 `mixed`。
4. 只有预算字段 → `token_budget`。
5. 只有状态字段 → `status`。
6. 都不是 → `none`。

`tool-impls.ts` 中，工具实现是 host-agnostic 的：它们不直接 new store，而是接收 `ThreadGoalStore` 端口和可选 mutation listener；提交失败的提示会通过 `isError` 返回，以便 `GOAL-09` 等要求能被模型识别为错误而非普通输出。

另外，`update_goal` 的预算模式必须严格遵循“先看 `get_goal`，再传 exact `expected_goal_id` 与 `expected_updated_at`”。这是保护并发用户改动和模型改写的关键 CAS 输入。

#### verification 子目录调用链

```mermaid
sequenceDiagram
    participant Host as "Host 结算层"
    participant Port as "VerifierPort.dispatch"
    participant Adapter as "Evaluator/Subagent 适配器"
    participant Brief as "EvidenceBrief"
    participant Window as "TranscriptWindow"
    participant Model as "评估模型或子代理"

    Host->>Port: dispatch(attempt, signal)
    Port->>Adapter: 选择 backend 并校验路由
    Adapter->>Window: boundVerificationTranscript(messages, limits, sizeOf)
    Adapter->>Brief: assembleVerificationEvidence(mode, transcriptWindow, ...)
    Brief-->>Adapter: VerificationEvidence
    Adapter->>Model: call / run attempt
    alt 成功返回 verdict
        Model-->>Adapter: text or finalText
        Adapter-->>Host: VerificationResult
    else 路由、超时、API、schema、崩溃
        Model--xAdapter: 抛出异常或超时
        Adapter-->>Host: VerificationDispatchError
    end
```

**图示来源**
- [packages/agent-modules/goal/src/verification/evaluator-adapter.ts:1-200](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/subagent.ts:1-200](file://packages/agent-modules/goal/src/verification/subagent.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/evidence-brief.ts:1-200](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/transcript-window.ts:1-39](file://packages/agent-modules/goal/src/verification/transcript-window.ts#L1-L39)
- [packages/agent-modules/goal/src/verification/verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)

各文件的职责如下：

| 文件 | 职责 |
|---|---|
| `verifier-port.ts` | 定义 `VerifierPort.dispatch`、`VerificationAttempt`、`VerificationResult`、`VerificationVerdict`、`VerificationDispatchError`、`VerificationTraceRef`。 |
| `evaluator-adapter.ts` | 通过 JSON Schema 解析 evaluator 返回值，最多一次 schema 重试；按 `EvaluatorRouteKind` 检查路由。 |
| `subagent.ts` | 把子代理的 pass / fail / partial 三态映射为 Goal 的四态，其中不可能到达 `impossible`。 |
| `evidence-brief.ts` | 抽取变更、工具调用、附件索引，并限制 brief、evaluator tail、fallback transcript 大小。 |
| `transcript-window.ts` | 保留整条消息后缀，不切割消息。 |
| `verification-policy.ts` | 按 worker 使用的 route 决定 `none`、`evaluator` 或 `subagent`。 |

`verification-policy.ts` 的策略值得单独强调：自有计费 route `managed_token_plan` 与 `minimax_api_key` 可以使用 subagent 验证器；BYOK route `custom_provider` / `configured_provider` 无法消耗用户自己的配额进行二次验证，于是直接接受 worker 自报。这是一个有意的成本与安全权衡，而不是“默认不开验证”。

#### goal kickoff 的最小 API 调用示例

Goal 的“最小调用”不是直接改数据库，而是通过工具契约触发宿主侧的持久化和启动流程。宿主需要完成三步：

1. 提供 `ThreadGoalStore` 实现。
2. 注册 `CreateGoalTool` / `UpdateGoalTool` / `GetGoalTool`。
3. 在 turn 结束后根据 `settleBoundTurn` 或 `recordVerification` 结果做最终状态结算。

调用侧最小序列是：

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Tool as "create_goal 工具"
    participant Store as "ThreadGoalStore"
    participant Worker as "Worker Turn"
    participant Final as "最终回复门控"

    User->>Tool: create_goal(objective, tokenBudget?)
    Tool->>Store: create(sessionId, objective, tokenBudget?, attachments?)
    Store-->>Tool: ThreadGoalState
    Tool-->>User: 写入目标状态
    User->>Worker: 继续工作直到完成
    Worker->>Tool: update_goal(status="complete")
    Tool-->>Final: 记录已接受完成提案
    Final-->>Worker: 拒绝本轮后续工具调用
    Worker-->>User: 写入最终回复
```

**图示来源**
- [packages/agent-modules/goal/src/tool-defs.ts:1-200](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L200)
- [packages/agent-modules/goal/src/tool-impls.ts:1-200](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L200)
- [packages/agent-modules/goal/src/final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)

如果目标已经完成，worker 不能反复调用 `update_goal`。`final-reply.ts` 里的 `refuseToolCall` 会针对已完成提案对应的 agent run 返回 `GOAL_COMPLETION_PROPOSED`，并阻止 `update_goal` 被再次执行。

#### 常见失败路径处理建议

**预算耗尽**

`budget_limited(token)`、`budget_limited(main_turn)`、`budget_limited(active_time)` 都会冻结自动续跑。处理方式应是：

- 模型收到提示后停止新增工作。
- 通过 `final-reply.ts` 的 wrap-up 模板写出本次已完成/未完成的部分。
- 如果原因是 `token_budget`，允许用户在 `update_goal(mode="token_budget")` 中提高或清除额度后再继续。
- 如果是 `active_seconds_limit` 或 `main_turn` 耗尽，预算模式更新不会被允许恢复到 active；需要人工新建目标。

**验证中断**

当验证因超时、协议、运行时、预算耗尽、能力不足或中止而无法产生 verdict 时，会走 `paused(verifier_*)` 或 `paused(route_unavailable)`。`verification-interrupted.ts` 提供了：

- `isVerificationInterruptedReason(reason)` 用于判别是否为验证中断。
- `renderVerificationInterruptedNotice(reason)` 在 resume 后告诉 worker 上次验证未出结论，不会自动重跑。

处理建议是：resume 后走一次普通工作 turn，重新检查工件；确认真实完成后再次提交 `update_goal`。此时宿主会用一次新的 verify 过程验证这次提案。

**Store 不可用**

`ThreadGoalStore` 是 Goal 模块唯一的写入面。若底层 SQLite、HTTP 或连接失败：

- 不要在 `tool-impls.ts` 或 `store-port.ts` 里吞掉异常；应让上层 decide 重试、降级还是直接拒绝。
- 对 `create_goal` 重复提交，宿主应返回带有 `error` 结构的失败结果；类型层已有 `ThreadGoalAlreadyExistsError` 供宿主转换。
- 预算累加失败必须阻止 turn 被当成正常完成。
- 若 store 只提供 read-only 视图，HTTP API 应返回 4xx 而非静默忽略。
- 恢复后必须通过 `get_goal` 的 `decisionEpoch` 重新校验，避免使用过期的 optimistic guard。

**章节来源**
- [packages/agent-modules/goal/src/kickoff-identity.ts:1-26](file://packages/agent-modules/goal/src/kickoff-identity.ts#L1-L26)
- [packages/agent-modules/goal/src/objective-digest.ts:1-6](file://packages/agent-modules/goal/src/objective-digest.ts#L1-L6)
- [packages/agent-modules/goal/src/objective-updated.ts:1-69](file://packages/agent-modules/goal/src/objective-updated.ts#L1-L69)
- [packages/agent-modules/goal/src/continuation.ts:1-153](file://packages/agent-modules/goal/src/continuation.ts#L1-L153)
- [packages/agent-modules/goal/src/final-reply.ts:1-174](file://packages/agent-modules/goal/src/final-reply.ts#L1-L174)
- [packages/agent-modules/goal/src/budget-limit.ts:1-40](file://packages/agent-modules/goal/src/budget-limit.ts#L1-L40)
- [packages/agent-modules/goal/src/usage-recovery.ts:1-93](file://packages/agent-modules/goal/src/usage-recovery.ts#L1-L93)
- [packages/agent-modules/goal/src/tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [packages/agent-modules/goal/src/tool-impls.ts:1-200](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L200)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)
- [packages/agent-modules/goal/src/types.ts:1-200](file://packages/agent-modules/goal/src/types.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/verifier-port.ts:1-140](file://packages/agent-modules/goal/src/verification/verifier-port.ts#L1-L140)
- [packages/agent-modules/goal/src/verification/subagent.ts:1-200](file://packages/agent-modules/goal/src/verification/subagent.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/evaluator-adapter.ts:1-200](file://packages/agent-modules/goal/src/verification/evaluator-adapter.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/evidence-brief.ts:1-200](file://packages/agent-modules/goal/src/verification/evidence-brief.ts#L1-L200)
- [packages/agent-modules/goal/src/verification/transcript-window.ts:1-39](file://packages/agent-modules/goal/src/verification/transcript-window.ts#L1-L39)
- [packages/agent-modules/goal/src/verification/verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [packages/agent-modules/goal/src/verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)

## 依赖关系分析

```mermaid
graph LR
    BTIndex["background-task index"]
    BTManager["BackgroundTaskManager"]
    BTStatus["status helper"]
    BTErrors["errors"]
    BTStore["TaskStore"]
    BTOpt["TaskOutputStore"]

    CRIndex["cron index"]
    CReg["CronRegistry"]
    CExe["CronExecutor"]
    CBQ["BusyQueue"]
    CAH["ActiveHours"]
    CRpt["ReportDelivery"]
    CHP["host-ports"]
    CHU["host-utils"]

    GI["goal index"]
    GTI["tool-impls"]
    GTP["store-port"]
    GVp["verifier-port"]

    BTIndex --> BTManager
    BTManager --> BTStatus
    BTManager --> BTErrors
    BTManager --> BTStore
    BTManager --> BTOpt

    CRIndex --> CReg
    CRIndex --> CExe
    CReg --> CHP
    CReg --> CHU
    CExe --> CBQ
    CExe --> CAH
    CExe --> CRpt
    CExe --> CHP
    CExe --> CHU

    GI --> GTI
    GTI --> GTP
    GTP --> GVp
```

**图示来源**
- [packages/agent-modules/background-task/src/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [packages/agent-modules/background-task/src/manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)
- [packages/agent-modules/cron/src/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/goal/src/index.ts:1-200](file://packages/agent-modules/goal/src/index.ts#L1-L200)

### 包间耦合特征

- `background-task` 只依赖自身的 `status`、`errors`、`id`、`types` 和 store/output store 契约。它不对 cron 或 goal 做任何硬编码。
- `cron` 不直接使用 Goal，但它可以通过宿主编排在 turn 结束时触发 Goal 开启或刷新；它的持久化依赖完全经过 `CronStorePort`。
- `goal` 不关心 host 是谁，只通过 `ThreadGoalStore` 与 `VerifierPort` 交换状态。
- `cron` 的 `busy-queue` 和 `executor` 通过 `eventBus` 解耦 `session.finish`、`session.error`、`session.abort`，并且对 `session.error` / `session.abort` 加了 source allow-list，避免非 turn terminal 事件误 drain。
- `goal` 的 `objective-digest` 既服务于 `store-port.ts` 的 compare-and-set，也服务于 verifier 的 objectiveDigest 完整性检查。

### 潜在风险点

1. **background-task 未导出事件订阅 API**：如果需要流式交付，必须自定义 `TaskStore.appendEvent` 的消费者，或在宿主中扩展 wrapper。
2. **cron busy-queue 的 TTL 固定为 30 分钟**：长时间挂起用户的 cron 结果可能在用户回到 session 后才 drain，也可能因 TTL 过老被丢弃。
3. **goal verification 不是所有 route 都启用**：BYOK route 会跳过验证，这符合成本预期，但不适用于需要强验证的场景。
4. **objectiveDigest 基于原始字符串哈希**，调用方应在提交前规范化并去尾随空白，否则可能触发误淘汰。

**章节来源**
- [packages/agent-modules/background-task/src/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/cron/src/busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)
- [packages/agent-modules/goal/src/verification/verification-policy.ts:1-25](file://packages/agent-modules/goal/src/verification/verification-policy.ts#L1-L25)
- [packages/agent-modules/goal/src/objective-digest.ts:1-6](file://packages/agent-modules/goal/src/objective-digest.ts#L1-L6)

## 性能与可用性考虑

### background-task 的性能注意点

- 内存 store 的默认查询上限是 100，硬上限是 500。
- 列表排序在当前实现中是在内存中对任务数组排序，适用于测试和中等规模任务集。
- 输出读取使用 UTF-8 byte offset 分片，避免把大输出一次性载入 JavaScript string。
- `TaskOutputStore.finalize` 只在任务完成时写入 summary，有助于减少常驻 large record 体积。
- 停止路径中的 `patch → emit → runner.stop → patch` 是串行写；host 应避免对同一 taskId 并发 stop。

### cron 的性能注意点

- `CronRegistry.start()` 会读取全量 cron 配置并创建 job，之后还会异步做全量会话保留扫描和孤儿清理。这两处都应容忍失败而不阻塞服务启动。
- `CronExecutor.historyLocks` 保护 per `(agentName, cronName)` 的历史 JSON 读写，防止 `appendSessionRun` 与 `replaceSessionHistory` 互相覆盖。
- `BusyQueue` 的 key 是 `${sessionId}:${agentName}:${cronName}`，因此不同 agent 或多个 cron 即使写到同一 session 也不会互相覆盖。
- `collectCronTurnText` 有 5 分钟超时无限挂起的防御，并做了 chunk/full-message 去重。

### goal 的性能注意点

- `update_goal` 必须配合 `get_goal` 的 exact epoch 做 compare-and-set，避免 O(N²) 或 409 风暴式的重复重试。
- `assembleVerificationEvidence` 会主动缩减 recentTail、changes、baselineRef、claim，直到低于硬限制。
- `boundVerificationTranscript` 保证整消息不切半，牺牲的是超大首条消息时可能的整体截断。
- `usageRecoveryMaxHorizon` 设为 8 天，避免恶意或非标准 provider 时间戳长期锁死任务。

[本节给出通用指导，不直接分析特定行范围]

## 故障排查指南

### background-task 常见问题

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| `TASK_RUNNER_NOT_FOUND` | 没有注册该 `kind` 的 runner。 | 在 manager 构造前 `registerRunner` 添加 bash / subagent / workflow / custom。 |
| `TASK_ALREADY_EXISTS` | 内存 store 插入同名任务。 | 使用生成的 `bg_<uuid>` task ID，不要把业务 ID 直接当作持久化主键混用。 |
| 停止失败但仍显示 `canceled` | runner.stop 抛错被 `TASK_STOP_FAILED` 包装。 | 检查 runner 是否还在跟踪 pid / sandboxJob / abortController；区分“停止回调失败”和“任务仍然存活”。 |
| 输出为空 | task 尚未完成或未写入 output ref。 | 先等待 `completed`，再按 `stream` 和 `offset` 拉取。 |
| 任务一直 pending | store.snapshotPending 未被消费或 poll reminder 未轮询。 | 检查上层 reminder 是否在 `snapshotPending` / `undeliveredOnly` 后唤醒 owner。 |

### cron 常见问题

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 任务注册后立即失败 | Croner 表达式或 timezone 非法。 | 查看注册时的 `[cron] Failed to register task — invalid schedule?` 日志。 |
| 任务被跳过但未被执行 | disabled、不在 active hours 或 already running。 | 检查 `reason` 是否为 `disabled`、`outside_active_hours`、`invalid_timezone`、`already_running`。 |
| IM 没有收到推送 | channel runner not available 或 `listBindingsByAgent` 不可用。 | 确认 `supportsImAutoDelivery` 为 true，并检查 channel runner 的 isRunning。 |
| 会话没有被清理 | retention sweep 发生在 start 之后；任务可能被其他 process 引用。 | 检查 `startup session retention sweep` 和 `orphan cron session cleanup` 的 warning。 |
| 旧 cron 重新出现 | 遗留于二级 agent 或旧 `.md`/`config.yaml` 布局。 | 确保 `retired-cleanup.ts` 在 `CronRegistry.start` 前执行。 |
| busy-queue 消息丢失 | 超过 30 分钟 TTL。 | 对长耗时任务缩短周期，或在上层改用持久化 queue。 |

### goal 常见问题

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| `create_goal` 报错说未完成 | 会话中仍有非 complete 目标。 | 先用 `get_goal` 查看状态，再通过 `update_goal(status="complete")` 或 `status="blocked"` 关闭。 |
| `update_goal` 被判定为 mixed | 同时传入 status 和预算字段。 | 明确 `mode`，或只传一种语义字段。 |
| 完成提案被拒绝 | epoch 过期或 objective digest 不一致。 | 重新调用 `get_goal` 取最新 `expected_goal_id` 与 `expected_updated_at`。 |
| 验证没有发生 | route 是 BYOK 或 `verificationPolicy` 返回 `none`。 | 如需强验证，使用自有计费 route 或在配置中指定 evaluation/subagent。 |
| 验证中断后 resume 没有继续验证 | 恢复流程只提示上次中断原因。 | 重新执行实际工作后再次提交 `complete` 提案。 |
| store 不可用 | 底层 connection 失败、SQLite 锁定、HTTP 5xx。 | 不要静默吞异常；向上返回可重试错误，并由上层决定退避或拒绝。 |

**章节来源**
- [packages/agent-modules/background-task/src/errors.ts:1-76](file://packages/agent-modules/background-task/src/errors.ts#L1-L76)
- [packages/agent-modules/background-task/src/in-memory-store.ts:1-172](file://packages/agent-modules/background-task/src/in-memory-store.ts#L1-L172)
- [packages/agent-modules/cron/src/executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [packages/agent-modules/cron/src/report-delivery.ts:1-200](file://packages/agent-modules/cron/src/report-delivery.ts#L1-L200)
- [packages/agent-modules/cron/src/retired-cleanup.ts:1-70](file://packages/agent-modules/cron/src/retired-cleanup.ts#L1-L70)
- [packages/agent-modules/goal/src/tool-defs.ts:1-205](file://packages/agent-modules/goal/src/tool-defs.ts#L1-L205)
- [packages/agent-modules/goal/src/tool-impls.ts:1-200](file://packages/agent-modules/goal/src/tool-impls.ts#L1-L200)
- [packages/agent-modules/goal/src/store-port.ts:1-200](file://packages/agent-modules/goal/src/store-port.ts#L1-L200)
- [packages/agent-modules/goal/src/verification-interrupted.ts:1-46](file://packages/agent-modules/goal/src/verification-interrupted.ts#L1-L46)

## 结论

`background-task`、`cron`、`goal` 构成了“通用任务基础设施 + 计划调度 + 长期目标结算”的三层协作体系：

- `background-task` 提供稳定的状态机、输出流契约和错误语义，适合实现 bash、subagent、workflow 等长生命周期任务。宿主通过 `DefaultBackgroundTaskManager` 入队、停止、完成或失败，并通过 store 的事件追加完成 deliver 分发。
- `cron` 负责把静态配置转化为受控制的执行：有效性检查、活跃时段、会话保留、报告投递、会话孤儿清理，以及忙队列的最新值去重。宿主必须显式 `configureCronHost`，才能避免运行时才发现缺失端口。
- `goal` 把“用户想完成的事”固化为 per-session 目标。它对外只暴露 `create_goal`、`update_goal`、`get_goal`，对内用 `ThreadGoalStore` 做状态机，用 `VerifierPort` 做独立核对，用 `final-reply` 阻止完成后的二次篡改，并用 `usageRecovery` 把账号配额恢复变为确定性调度。

三者之间的最佳实践是：

1. 让所有 IO 集中在宿主层，保持三个包的纯契约与测试可行性。
2. 在停止任务时，从叶子向上递归，忽略 `stopping` 与终止态。
3. 在 cron 中优先使用 `activeHours` 和 `messageQueue`，避免在低价值时段阻塞模型。
4. 在 goal 中永远以 `get_goal` 返回的 epoch 和 objectiveDigest 为真值来源，不用 AI 记忆补齐 CAS 所需字段。
5. 在 verification 中使用 route 推导策略，避免误耗 BYOK 配额；遇到中断恢复时不要自动重跑上一次验证。

[本节为总结性内容，不直接引用具体源文件行号]