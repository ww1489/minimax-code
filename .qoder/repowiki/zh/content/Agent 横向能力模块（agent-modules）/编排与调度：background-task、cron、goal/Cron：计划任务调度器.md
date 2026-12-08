# Cron：计划任务调度器

<cite>
**本文档引用的文件**   
- [types.ts](file://packages/agent-modules/cron/src/types.ts)
- [index.ts (cron 模块导出)](file://packages/agent-modules/cron/src/index.ts)
- [registry.ts](file://packages/agent-modules/cron/src/registry.ts)
- [executor.ts](file://packages/agent-modules/cron/src/executor.ts)
- [busy-queue.ts](file://packages/agent-modules/cron/src/busy-queue.ts)
- [active-hours.ts](file://packages/agent-modules/cron/src/active-hours.ts)
- [report-delivery.ts](file://packages/agent-modules/cron/src/report-delivery.ts)
- [retired-cleanup.ts](file://packages/agent-modules/cron/src/retired-cleanup.ts)
- [host-ports.ts](file://packages/agent-modules/cron/src/host-ports.ts)
- [host-utils.ts](file://packages/agent-modules/cron/src/host-utils.ts)
- [schedule.ts (local-runtime-v2 编排)](file://packages/local-runtime-v2/src/service/cron/orchestration/schedule.ts)
- [cron.service.ts (local-runtime-v2 编排)](file://packages/local-runtime-v2/src/service/cron/orchestration/cron.service.ts)
- [runtime-delivery.ts (local-runtime-v2)](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

Cron 是 minimax-code 中用于“周期性触发后台 Agent 任务”的子系统。它被抽取为独立的 `agent-modules/cron` 包，通过**宿主端口（port）**契约解耦了 agent-core 与具体宿主实现，最终在 `local-runtime-v2` 中被编排进完整的数据面（定义 CRUD、运行记录、会话归档、IM 投递）。

其核心价值：

- 提供 `CronJobItem` / `CronConfig` 等配置模型与 Zod schema 校验；
- 通过 `CronRegistry` 把磁盘上的 cron 配置注册成可调度的 job；
- 由 `CronExecutor` 执行轮询与任务派发，并用 `BusyQueue` 做 busy-session 排队去重；
- 通过 `active-hours.ts` 根据时区控制活跃时段；
- 通过 `report-delivery.ts` 把结果写回 IM 或会话；
- 通过 `retired-cleanup.ts` 清理已退休（已禁用/到期/迁移）的任务文件；
- 通过 `host-ports.ts` + `host-utils.ts` 暴露时间、模型、会话等宿主通信能力。

本仓库中 cron 的实现分两层：
- **内核层**（`agent-modules/cron`）：与宿主无关的调度逻辑、类型、端口契约。
- **编排层**（`local-runtime-v2/src/service/cron`）：面向 HTTP API 的 `CronService`、仓储适配器、运行时会话端口桥接，以及 `schedule.ts` 中的 `CronSchedule` ↔ `Schedule` 双向转换。

## 项目结构

Cron 内核层文件组织按职责划分，下图展示了各文件之间的静态依赖与导出边界。

```mermaid
graph TB
    subgraph "agent-modules/cron"
        types["types.ts<br/>配置 schema + 状态类型"]
        hostPorts["host-ports.ts<br/>宿主端口契约"]
        hostUtils["host-utils.ts<br/>logger/metrics/nowMs/port 槽位"]
        registry["registry.ts<br/>CronRegistry"]
        executor["executor.ts<br/>CronExecutor"]
        busyQueue["busy-queue.ts<br/>BusyQueue"]
        activeHours["active-hours.ts<br/>活跃时段"]
        reportDelivery["report-delivery.ts<br/>IM 投递"]
        retiredCleanup["retired-cleanup.ts<br/>退休任务清理"]
        index["index.ts<br/>统一导出"]
    end

    subgraph "local-runtime-v2"
        sched["schedule.ts<br/>CronSchedule <-> Schedule"]
        svc["cron.service.ts<br/>CronService"]
        rtDel["runtime-delivery.ts<br/>turns.steer 投递"]
    end

    index --> registry
    index --> executor
    index --> reportDelivery
    index --> retiredCleanup
    index --> busyQueue
    index --> activeHours

    registry --> executor
    registry --> hostUtils
    executor --> busyQueue
    executor --> activeHours
    executor --> reportDelivery
    executor --> hostPorts
    executor --> hostUtils
    reportDelivery --> hostPorts
    busyQueue --> hostUtils

    sched --> svc
    svc --> exec
    rtDel --> svc
```

**图表来源**
- [index.ts (cron 模块导出):1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [registry.ts:1-50](file://packages/agent-modules/cron/src/registry.ts#L1-L50)
- [executor.ts:1-60](file://packages/agent-modules/cron/src/executor.ts#L1-L60)
- [schedule.ts:1-22](file://packages/local-runtime-v2/src/service/cron/orchestration/schedule.ts#L1-L22)

**章节来源**
- [index.ts (cron 模块导出):1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)

## 核心组件

### `CronConfig` 与 `CronTaskState`

`types.ts` 是所有 cron 配置的**权威 schema 与类型**位置。它同时服务于 HTTP API 入参与存储侧（daemon store）向后兼容。

关键字段与校验规则如下：

| 字段 | 类型 | 含义与校验规则 |
| --- | --- | --- |
| `disabled` | boolean（默认 false） | 是否禁用该任务；false 表示启用 |
| `schedule` | string（min 1） | cron 表达式字符串 |
| `scheduleType` | `'cron' \| 'once'`（默认 `'cron'`） | 循环定时还是单次任务 |
| `runAtMs` | number（正整数） | 单次任务的具体触发毫秒时间戳 |
| `deleteAfterRun` | boolean | 单次任务执行后是否删除配置 |
| `timezone` | string | 活跃时段与 nextRun 计算使用的时区 |
| `activeHours` | `{ start, end }` | HH:MM 格式时间窗口，仅在该时段内允许触发 |
| `prompt` | string（min 1） | 注入给 Agent 的提示词（仅后端配置使用） |
| `session` | `StoredSessionConfigSchema` | 会话目标模式，见下 |
| `delivery` | `{ channel, chatId }` | 显式 IM 投递目标，optional |
| `report_to_root` / `report_to_main` | boolean（已废弃） | 保留只读，读取 legacy 自动投递偏好 |

`session` 有三种模式：

- `mode: 'root'` — 写入根会话（Root Session）；
- `mode: 'sessionId'` — 写入指定 `sessionId`（必须非空）；
- `mode: 'new'` — 每次运行创建独立新会话，并支持 `keepSessions` 控制可见历史条数（undefined=默认 3，null=全部保留，number≥1=最近 N 条，其余归档）。

`StoredSessionConfigSchema` 额外接受历史别名 `mode: 'main'`，并在 parse 时转换为 `mode: 'root'`；而输入端 `SessionConfigSchema` **拒绝** `main`，强制客户端发送 `root`。

运行时任务状态 `CronTaskState` 保存 `enabled`、`lastRun`、`lastResult`、`lastError`、`nextRun`、`status`（`idle` / `running` / `skipped`）等元信息，键为 `(agentName, cronName)`，可选携带持久化的稳定 `cronId`。

**章节来源**
- [types.ts:1-220](file://packages/agent-modules/cron/src/types.ts#L1-L220)

### `BusyQueue`

`BusyQueue` 是“目标会话繁忙时的消息排队器”，用于避免拖垮宿主。

- **Key 格式**：`${sessionId}:${agentName}:${cronName}`，保证 per-cron per-session 唯一。
- **Latest-wins 去重**：同 key 重复入队会取消旧 entry 的 resolve，并把旧 promise 标记为 `replaced`，仅保留最后一条。
- **TTL 淘汰**：条目过期阈值 `TTL_MS = 30 * 60 * 1000`（30 分钟），超时在 drain 时被丢弃，resolve 结果为 `expired`。
- **生命周期钩子**：任一 session 终端事件（`finish` / `error` / `abort`）都会调用 `drain(sessionId)`，使排队消息有机会在会话空闲后被发出。若 session 从未 finish（例如 crash），`eventBus` 上监听到的错误/中断也会触发 drain，避免消息永久滞留。
- **批量移除**：`removeCron(agentName, cronName)` 可清理被删除 cron 的队列项，返回移除数量，resolve 为 `removed`。
- **失败隔离**：`drain` 中每个 `sendFn` 包裹 try/catch，单条失败不影响其它条目。

`BusyQueueDrainResult` 取值：`sent` | `expired` | `removed` | `replaced` | `failed`。

**章节来源**
- [busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)

### `isWithinActiveHours`

活跃时段判断是纯函数，输入 `activeHours` 与 `timezone`，输出布尔值。未配置 `activeHours` 时直接返回 `true`。

- 使用 `getCurrentTime(timezone)` 得到当前小时的 `hours` / `minutes`，其中带时区时使用 `Intl.DateTimeFormat('en-US', { timeZone })` 解析；
- `timeToMinutes` 将 `{h,m}` 归一化为 `h*60 + m`；
- 若 `start <= end`（如 09:00-18:00），判断 `current >= start && current < end`；
- 若 `start > end`（跨午夜，如 22:00-06:00），判断 `current >= start || current < end`。

**章节来源**
- [active-hours.ts:1-43](file://packages/agent-modules/cron/src/active-hours.ts#L1-L43)

### 退休清理：`retired-cleanup.ts`

`cleanupRetiredCronTasks(agentsDir, fileStore)` 在 daemon 启动时、`CronRegistry.start()` **之前**调用，扫描每个 agent 的 crons 目录，删除已知已被移除或迁移的内置 cron 任务配置，防止“幽灵执行”。

目前已收录的退休任务名：

| 名称 | 原因 |
| --- | --- |
| `idle-progress-check` | 2026-05-04 退役（噪音默认） |
| `hourly-patrol` | 2026-05-04 退役（噪音默认） |
| `skill-evolve-nightly` | 2026-05-04 从 cron 迁移到 internal-skills |

它支持当前 `.md` 格式与旧的 `<name>/config.yaml` 目录格式，对缺失文件静默忽略，具备幂等性。`RetiredCronFileStore` 接口（`listAgentNames` / `removeCronConfig` / `removeLegacyCronDir`）供测试注入 mock，默认使用空操作 `noopRetiredCronFileStore`。

**章节来源**
- [retired-cleanup.ts:1-70](file://packages/agent-modules/cron/src/retired-cleanup.ts#L1-L70)

## 架构总览

Cron 在 `local-runtime-v2` 中的调度链路可分为两条：

1. **legacy 内核驱动路径**（agent-core 内部）：`CronRegistry.start()` → 扫描磁盘 → `createJob` → scheduler tick → `CronExecutor.execute` → `BusyQueue` → 实际 run。
2. **v2 编排路径**（HTTP API）：`CronService`（`cron.service.ts`）持久化定义 → 转换为底层 `Schedule`（`schedule.ts`）→ Scheduler 触发 → `prepareManual` / executor 派发的 run → 会话与报告投递。

下图展示从注册到执行再到投递的完整数据流。

```mermaid
sequenceDiagram
    participant Host as "Host / v2 Service"
    participant Registry as "CronRegistry"
    participant Scheduler as "CronSchedulerPort"
    participant Executor as "CronExecutor"
    participant BQ as "BusyQueue"
    participant Session as "SessionLifecyclePort"
    participant Report as "report-delivery"
    participant Channel as "ChannelDeliveryPort"

    Host->>Registry: start()
    Registry->>Registry: cronStore.listAll()
    Registry->>Scheduler: createJob(config, onTick)
    Scheduler-->>Registry: Job(nextRun)
    Note over Registry: 启动时异步 sweep 会话保留 & orphans

    Scheduler->>Executor: onTick() => execute(state)
    Executor->>Executor: enabled? / activeHours? / running?
    Executor->>Session: resolve root/new sessionId
    alt session busy
        Executor->>BQ: enqueue(sendFn)
        Note over BQ: latest-wins dedup, TTL=30min
    else session free
        Executor->>Executor: spawn agent turn
        Executor->>Report: collectCronTurnText(...)
        Report->>Report: IM_AUTO_DELIVERY_PROMPT_NOTE
        Report->>Channel: deliverToChannel / deliverToAllBoundChannels
    end
```

**图表来源**
- [registry.ts:100-180](file://packages/agent-modules/cron/src/registry.ts#L100-L180)
- [executor.ts:120-220](file://packages/agent-modules/cron/src/executor.ts#L120-L220)
- [report-delivery.ts:1-120](file://packages/agent-modules/cron/src/report-delivery.ts#L1-L120)

**章节来源**
- [registry.ts:1-200](file://packages/agent-modules/cron/src/registry.ts#L1-L200)
- [executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)

## 详细组件分析

### `CronRegistry` — 任务注册中心

`CronRegistry` 是注册表的门面，持有 `Map<string, { state, job }>`（key 为 `taskKey(agentName, cronName)`），维护全局开关 `globalEnabled` 与可选的 `eventBus`。

关键行为：

- **构造**：接收 `executor`、可选 `eventBus`、`options`（含 `unrefTimers`、`scheduler`、`cronHost`）。
- **scheduler 注入点**：`scheduler` getter 在未注入时会抛 `AppError`（code `CRON_SCHEDULER_MISSING`），强制宿主注入而非依赖 agent-core 定时器。
- **`start(startOptions)`**：读取 `cronStore.listAll()`，为每个配置构建 `CronTaskState`（`restoredTaskExecution === 'quarantined'` 时初始 `enabled=false`），调用 `createJob`，计算 `nextRun` 并存入 Map。注册失败仅 log error，不阻断整体启动。随后异步做两件事：
  - `executor.cleanupAllCronSessions()` 应用上次重启后丢失的 retention；
  - `executor.cleanupOrphanCronSessions(aliveKeys)` 清理孤儿会话（基于 `configs` 而非 `this.tasks`，因此 schedule 校验失败的 cron 不会误删其历史）。
- **`stop()`**：遍历停止所有 job 并清空 map。
- **`listTasks(agentName)`**：返回某 agent 的全部 `CronTaskState`，并在返回前刷新 `nextRun`。

`CronRegistryStartOptions` 的 `restoredTaskExecution` 区分 `enabled` 与 `quarantined`——沙箱克隆恢复任务时可先注册供检查与用户修改，但不立即执行。

**章节来源**
- [registry.ts:1-200](file://packages/agent-modules/cron/src/registry.ts#L1-L200)

### `CronExecutor` — 执行引擎

`CronExecutor` 负责单次触发的完整流程，并持有每 cron 的 `historyLocks`（Promise 链）以保证 `appendSessionRun` 与 `replaceSessionHistory` 串行化，避免并发覆盖历史 JSON。

构造函数中订阅 `eventBus`：

- `session.finish`：无论成功失败都 drain BusyQueue，并异步 `cleanupAllCronSessions()`；
- `session.error`：仅当 `source === 'session-bridge'` 才 drain（过滤掉 session-title-service 等非 terminal 源）；
- `session.abort`：排除 `source === 'session-service'` 的情况。

`execute(state, options)` 主流程：

1. **前置判定**（非 `force` 时执行）：
   - `!state.enabled` → `{ executed:false, reason:'disabled' }`；
   - `isWithinActiveHours(...)` 失败 → `{ reason:'outside_active_hours' }`；
   - 时区无效 → `{ reason:'invalid_timezone' }`；
   - `status === 'running'` → `{ reason:'already_running' }`（同一任务防重入）。
2. 置 `status = 'running'`，解析 `SessionLifecyclePort`、`AgentSpawnerPort`、`CronStorePort`、`MessageQueuePort`。
3. 解析会话：`normalizeSessionConfig` 后按 `root` / `sessionId` / `new` 分支获取或创建 sessionId。
4. 生成 prompt（插入 `IM_AUTO_DELIVERY_PROMPT_NOTE`），通过 `MessageQueuePort` 以 `CRON_MESSAGE_LANE` 入队 `steer` 调用，携带 `producerId: \`cron:${agentName}\`` 与 `provenance.source='cron'`。
5. 使用 `collectCronTurnText` 订阅响应流，累计 agent 文本；结束后按配置投递。
6. `ExecuteResult` 返回 `{ executed, reason?, sessionId?, queuedSend? }`，其中 `queuedSend` 为排队的 busy-send Promise。

`cancelQueuedCron(agentName, cronName)` 返回 BusyQueue 中移除的数量。

**章节来源**
- [executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)

### `report-delivery.ts` — 报告投递

该模块包含三类能力：

- **`collectCronTurnText(sessionBridge, input, onComplete)`**：监听 session bridge 的 `onResponse`，仅累加 `source==='cron'` 的 agent 内容，跳过 user role echo，按 `msg_id` 做 chunk/full-message 去重，在 `end` 标志到来或 5 分钟超时后调用 `onComplete`。
- **`deliverToChannel(state, delivery, text, sessionId, cronHost)`**：针对显式 `delivery: { channel, chatId }`。取 runner 后调用 `runner.sendProactiveMessage(chatId, text, { sessionId })`；runner 不可用或文本为空则静默返回；异常仅 log 不抛错，作为降级。
- **`deliverToAllBoundChannels(agentName, text, cronSessionId, cronHost)`**：通过 `channelDelivery.listBindingsByAgent(agentName)` 枚举绑定，按 `(clientName, chatId)` 去重；离线 runner 跳过；有 `messageQueue` 时走 `enqueue(CRON_MESSAGE_LANE, bucketKey, sendTask, { timeoutMs: 30_000 })`，否则直发；逐 channel try/catch，单个失败不影响其它投递。

`supportsImAutoDelivery(cronHost)` 判断宿主是否提供 `listBindingsByAgent`，用以决定是否追加 `IM_AUTO_DELIVERY_PROMPT_NOTE`——与 daemon 的 `!!this.channelBindingStore` 能力检查保持一致。

**章节来源**
- [report-delivery.ts:1-200](file://packages/agent-modules/cron/src/report-delivery.ts#L1-L200)

### `host-ports.ts` — 宿主端口契约

该文件定义了 cron 编排所依赖的所有结构性端口，采用“按 shape 匹配（duck typing）”风格，无需显式 `implements`：

| 端口 | 作用 |
| --- | --- |
| `CronStorePort` | 配置文件增删改查与会话历史（`get`/`listByAgent`/`listAll`/`create`/`update`/`delete`/`appendSessionRun`/`getSessionHistory`/`replaceSessionHistory`/`deleteSessionHistory`），可选 `getByCronId` / `resolveKeyByCronId` |
| `SessionLifecyclePort` | 会话生命周期（`getRootSession`/`getSession`/`getSessionStatus`/`setSessionArchived`/`deleteSession`） |
| `AgentSpawnerPort` | 启 Agent 子进程 |
| `ChannelDeliveryPort` | IM 通道投递（`getRunner`/`listBindingsByAgent`） |
| `MessageQueuePort` | 消息队列（`CRON_MESSAGE_LANE` 路由） |
| `CronEventBusPort` | `on(event, handler)` 事件总线 |
| `CronSessionBridgePort` | `onResponse(handler)` 流式应答 |

辅助常量包括 `Role`（user/agent）、`MessageSource`（api/channel:feishu/cron/cron-report/system 等）、`CronSessionType`（Branch=0, Root=1）、`CronMessageLane` 等。这些常量保证了“语义标签不得混入指标标签”的设计约束（如 `CronDeliveryTarget`）。

**章节来源**
- [host-ports.ts:1-200](file://packages/agent-modules/cron/src/host-ports.ts#L1-L200)

### `host-utils.ts` — 宿主工具与方法

`configureCronHost(hostUtils)` 在宿主启动时一次性注册：

- `cronStore`：`CronStorePort` 实例；
- `sessionLifecycle`：`SessionLifecyclePort` 实例；
- `agentSpawner`：`AgentSpawnerPort` 实例；
- `channelDelivery`：`ChannelDeliveryPort` 实例（可选）；
- `messageQueue`：`MessageQueuePort` 实例（可选）；
- `logger`、`metrics`、`backgroundCtx`、`AppError`、`nowMs`、`formatLocalMonthDayTime`。

所有方法通过 `get*` 函数在**调用时**求值，使得“import-after-swap”也能拿到宿主的真实实现。未注册的 slot 会通过 `fallbackThrow` 抛出明确错误，便于快速定位配置遗漏。

其中 `CronDatetimeHelpers` 暴露 `nowMs()` 与 `formatLocalMonthDayTime()`，默认回退为 `Date.now()` 与本地格式化；`MetricsReporter` 暴露 `incr/gauge/latency`，默认 `noopMetricsReporter`。

**章节来源**
- [host-utils.ts:1-200](file://packages/agent-modules/cron/src/host-utils.ts#L1-L200)

### `schedule.ts`（v2 编排层）— `CronSchedule` 转换

`toSchedulerSchedule(schedule)` 把上层 `CronSchedule` 转成 `Schedule`：

- `kind === 'once'` 保持原样；
- 否则转为 `{ kind: 'cron', expression, timezone?, maxRuns? }`。

`toCronSchedule(schedule)` 反向转换，把内部的 `'cron'` 映射为 `'recurring'`，其余字段透传。这样 v2 服务可以面向稳定的 `CronSchedule` 模型，而底层 Scheduler 使用自己的 `Schedule` 契约。

**章节来源**
- [schedule.ts:1-22](file://packages/local-runtime-v2/src/service/cron/orchestration/schedule.ts#L1-L22)

### `runtime-delivery.ts`（v2 编排层）— 向 Turn 投递报告

`createOptionalRuntimeCronTurnDelivery(cronEnabled, override, turns, reportFailure)` 在 cron 启用时返回一个 `CronTurnDeliveryPort`，`deliver` 即调用 `deliverRuntimeCron`。

`deliverRuntimeCron(turns, request, reportFailure)` 通过 `turns.steer` 发起一次隐式对话，携带：

- `producerId: \`cron:${request.cronId}\``
- `idempotencyKey: request.runId`（幂等键）
- `provenance.source = 'cron'`，`routingFingerprint = \`cron:${request.cronId}:${request.runId}\``

若 `result.delivered` 为 true 则返回 `{ delivered: true }`；否则把 reason 转为大写 errorCode（前缀 `CRON_DELIVERY_`）并通过 `reportFailure` 回调，返回 `{ delivered: false, errorCode, error }`。这提供了清晰的失败回溯机制。

**章节来源**
- [runtime-delivery.ts:1-50](file://packages/local-runtime-v2/src/service/cron/runtime-delivery.ts#L1-L50)

### 最小可用的 cron job 配置片段

在 cron 配置 YAML/frontmatter 中，一个最小可用配置至少需要：

- `schedule`: 合法的 cron 表达式（Zod 要求非空字符串）；
- `prompt`: 非空提示词（仅在 server-side config 中使用）；
- `session`: 会话目标（默认 `mode: 'new'`）；
- `delivery`: 可选 `{ channel, chatId }`（两者均须非空）。

`scheduleType` 默认 `'cron'`；若是 `'once'` 则需额外指定 `runAtMs`（正整数）；`activeHours` 可省略，省略等价于始终允许；`timezone` 可省略，省略使用宿主本地时区。`deleteAfterRun` 用于单次任务完成后自动删除配置。

注意：`report_to_root` / `report_to_main` 是遗留字段，仅读且不会再写入 root。

**章节来源**
- [types.ts:1-220](file://packages/agent-modules/cron/src/types.ts#L1-L220)

## 依赖关系分析

下图展示内核层各模块的引用关系，突出 `registry.ts` → `executor.ts` → `busy-queue.ts` 这条核心链路，以及 `report-delivery.ts` 的分支投递。

```mermaid
graph LR
    types["types.ts"] --> registry["registry.ts"]
    types --> executor["executor.ts"]
    types --> reportDelivery["report-delivery.ts"]

    hostPorts["host-ports.ts"] --> executor
    hostPorts --> reportDelivery

    hostUtils["host-utils.ts"] --> registry
    hostUtils --> executor
    hostUtils --> busyQueue["busy-queue.ts"]

    activeHours["active-hours.ts"] --> executor

    executor --> busyQueue
    executor --> reportDelivery
    reportDelivery --> hostPorts
    busyQueue --> hostUtils
```

**图表来源**
- [index.ts (cron 模块导出):1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [executor.ts:1-60](file://packages/agent-modules/cron/src/executor.ts#L1-L60)
- [busy-queue.ts:1-20](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L20)

**章节来源**
- [index.ts (cron 模块导出):1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)

## 性能考量

### 轮询间隔与有效时段的权衡

- 上游 scheduler（`CronSchedulerPort.createJob`）负责按表达式计算 `nextRun`，cron 本身只做**触发后的即时校验**。若把轮询粒度做得很细，会在非活跃时段白白消耗 CPU 与 IO；因此应把**时间窗口裁剪**放在 `schedule` 表达式层面，而 `activeHours` 只作为最后一道安全门（`isWithinActiveHours` 是 O(1) 的纯函数，开销极小）。
- 对于大量 job，建议把活跃时段收敛到工作小时，减少无效触发次数。

### 大量 job 下的内存占用

- `CronRegistry.tasks` 以 Map 保存所有 job，其 `job.nextRun()` 只在 `start()` 与 `listTasks()` 时调用，避免频繁计算开销。
- `BusyQueue` 以 Map 承载排队项，key 含 `sessionId`，因此在多 session 场景下天然线性增长。由于每次 drain 会清空该 session 的全部条目，只要 session 定期 finish，队列不会无限膨胀。
- `TTL_MS = 30` 分钟上限保证过期条目迟早被丢弃。
- `CronExecutor.historyLocks` 是 per-cron 的 Promise 链，长度等于并发写历史的 goroutine 数；正常情况下为常数级别。

### 指标与可观测性

通过 `getMetricsReporter().incr('cron_engine_started_total')` 等指标点观察引擎启动与触发频次。`CronRegistry`、`CronExecutor`、`report-delivery`、`busy-queue` 各自都有详尽的 `logger.debug/info/warn/error` 调用，便于按 `agentName` / `cronName` / `sessionId` 检索。

[本节为通用指导，无需特定源码引用]

## 故障排查指南

### 时间偏差导致重复触发

- **现象**：`activeHours` 配置的时间段内出现两次执行，或预期应跳过却被触发。
- **原因**：系统时钟漂移或 `timezone` 与宿主不一致，导致 `getCurrentTime` 拿到的时间落在窗口外又被拉回。
- **排查**：查看日志中 `[cron] Skipping — outside active hours` 与 `[cron] Invalid timezone in activeHours config`；确认 `schedule.timezone` 与宿主一致。注意 `isWithinActiveHours` 使用 `currentTime >= start && currentTime < end`，边界时刻需注意 `< end` 的半开区间语义。

### `busy-queue` 满导致排队丢弃

- **现象**：任务结果未在 IM 中收到，日志出现 `[cron] Discarding expired queued entry`。
- **原因**：目标 session 长时间 busy，条目超过 `TTL_MS=30min` 被丢弃，或上一条被新版本覆盖（`replaced`）。
- **处理**：降低 cron 频率；确认下游 session 是否正常 finish（`session.finish` 是 drain 的触发条件之一）；检查 `busyQueue.size()` / `getQueuedCount(sessionId)` 监控积压情况。

### report 投递超时

- **现象**：日志出现 `[cron] Failed to deliver response to channel` 或 listener 5 分钟超时警告。
- **原因**：runner 不可用（`runner?.isRunning` 为 false）、IM 通道离线、或 `collectCronTurnText` 的 `RESPONSE_LISTENER_TIMEOUT_MS = 5 * 60 * 1000` 已到仍未收到 `end`。
- **处理**：确认 `delivery.channel` 对应的 runner 状态；对 `deliverToAllBoundChannels` 而言，单个 channel 失败不会中断其它投递，属于 best-effort 设计；如需强一致，请改用显式 `delivery` 并在外部重试。

### host 端口不可用

- **现象**：抛 `[@mavis/cron] No X registered. Hosts must call configureCronHost(...) before cron orchestration runs.`。
- **原因**：`configureCronHost` 未调用或某个 slot 为空，`fallbackThrow` 被触发。
- **处理**：确保在 `CronRegistry.start()` 之前完成 `configureCronHost`，并传入 `cronStore`、`sessionLifecycle`、`agentSpawner`、`channelDelivery`（可选）、`messageQueue`（可选）。缺少 `scheduler` 会抛出 `CRON_SCHEDULER_MISSING`。

### 会话历史丢失或覆盖

- **原因**：并发读写 `<cronName>.sessions.json`。
- **保护**：`CronExecutor.historyLocks` 以 `Promise` 链串行化所有 append/replace 路径；`appendSessionRun` 与 `replaceSessionHistory` 之间不会乱序。

**章节来源**
- [executor.ts:1-200](file://packages/agent-modules/cron/src/executor.ts#L1-L200)
- [busy-queue.ts:1-153](file://packages/agent-modules/cron/src/busy-queue.ts#L1-L153)
- [report-delivery.ts:1-200](file://packages/agent-modules/cron/src/report-delivery.ts#L1-L200)
- [host-utils.ts:1-200](file://packages/agent-modules/cron/src/host-utils.ts#L1-L200)

## 结论

`cron` 模块在 minimax-code 中扮演“周期触发后台 Agent”的关键角色，其设计要点可归纳为：

1. **严格边界**：`types.ts` 集中定义所有 schema 与类型，Zod 校验在入库时完成，storage 侧通过 `StoredSessionConfigSchema.transform` 兼容 `main` → `root` 的命名演进。
2. **可扩展的端口契约**：`host-ports.ts` 仅声明真正被调用的方法，新增特性只需扩展 port；`host-utils.ts` 的延迟加载 slot 让 import-after-swap 也能生效。
3. **资源保护**：`BusyQueue` 以 latest-wins 去重与 30 分钟 TTL 保护宿主不被忙期拖垮；`CronExecutor.execute` 的 `force` 开关与 `status === 'running'` 双重防御保证任务不重入。
4. **活跃时段与时区**：`active-hours.ts` 的 O(1) 判断结合 `timezone`，把无效时段提前拦截在调度层。
5. **报告投递的优雅降级**：`report-delivery.ts` 三种投递路径（自动 IM 收集、显式 channel、全量 bound channels）均为 best-effort，失败仅 logging 不中断主线。
6. **生命周期管理**：`retired-cleanup.ts` 在启动早期幂等地清理退休任务，防止幽灵执行；`CronRegistry.start()` 的 orphan 清理与 retention sweep 保证重启后状态一致。
7. **v2 编排对接**：`local-runtime-v2` 通过 `CronService` + `schedule.ts` 把业务模型稳定地交给底层调度器，`runtime-delivery.ts` 用 `turns.steer` + 幂等键完成报告回写。

综合来看，cron 子系统通过“类型先行 + 端口抽象 + 队列限速 + 异步下沉”的组合，在复杂宿主环境下实现了可靠、可观测、可扩展的计划任务能力。

[本节为总结性内容，不包含具体源码分析]