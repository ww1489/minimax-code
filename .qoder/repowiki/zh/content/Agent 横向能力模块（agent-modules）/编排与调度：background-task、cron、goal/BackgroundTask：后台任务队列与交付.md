# 后台任务队列与交付

<cite>
**本文引用的文件**
- [index.ts](file://packages/agent-modules/background-task/src/index.ts)
- [types.ts](file://packages/agent-modules/background-task/src/types.ts)
- [status.ts](file://packages/agent-modules/background-task/src/status.ts)
- [id.ts](file://packages/agent-modules/background-task/src/id.ts)
- [errors.ts](file://packages/agent-modules/background-task/src/errors.ts)
- [manager.ts](file://packages/agent-modules/background-task/src/manager.ts)
- [in-memory-store.ts](file://packages/agent-modules/background-task/src/in-memory-store.ts)
- [in-memory-output-store.ts](file://packages/agent-modules/background-task/src/in-memory-output-store.ts)
- [local.ts](file://packages/agent-modules/background-task/src/local.ts)
- [store.ts](file://packages/local-runtime/src/background-task/store.ts)
- [service.ts](file://packages/local-runtime/src/background-task/service.ts)
- [delivery.ts](file://packages/local-runtime/src/background-task/delivery.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心类型契约](#核心类型契约)
4. [架构概览](#架构概览)
5. [关键组件分析](#关键组件分析)
6. [实现差异：本地持久化与内存实现](#实现差异本地持久化与内存实现)
7. [依赖关系分析](#依赖关系分析)
8. [性能考虑](#性能考虑)
9. [问题排查指南](#问题排查指南)
10. [结论](#结论)
11. [附录：代码使用要点](#附录代码使用要点)

## 简介

`background-task` 模块是 Agent 运行时的一个共享域层，用于抽象“在进程内或跨会话启动一个长时间运行的任务，并通过持久化的任务记录和输出流通知宿主”的过程。它的设计目标不是替代同步的 `runSession`，而是为 cron 定时调用、用户会话报告汇总、UI 异步刷新和子会话结果聚合这类场景提供可插拔的任务入口。

该包明确以无 IO 的共享类型为核心：跨运行时共享任务模型、生命周期约束、状态判断逻辑以及面向测试的内存实现；而云和桌面运行时各自提供 `TaskStore`、`TaskOutputStore` 和 `TaskRunner` 的实际实现。调用方通过 `DefaultBackgroundTaskManager` 发起任务，再由底层 runner 负责真正执行任务、写入输出并进入终止状态。

本文件面向需要以异步任务形式调用 Agent 的开发者，重点说明：

- 为什么把“启动 agent session 并在完成后通知宿主”抽象成任务队列，而不是直接调用同步会话接口。
- `TaskPayload`、`TaskStatus`、`OutputStore`、`TaskStore`、`DeliverCallback` 等核心接口的字段语义与约束。
- Manager 的生命周期、并发注册、停止级联与错误类之间的关系。
- `local.ts` 的本地领域契约、SQLite/文件层存储与两个内存实现的选用建议。
- ID 生成约定、交付调度、常见问题与性能边界。

[本节不直接分析具体源码行，因此不附“章节来源”]

## 项目结构

`background-task` 分为两层：

| 层级 | 主要职责 | 代表文件 |
|---|---|---|
| 共享类型与轻量实现 | 定义 `BackgroundTask`、`TaskStore`、`TaskOutputStore`、`TaskRunner`、状态机辅助函数及内存测试实现 | `types.ts`、`status.ts`、`id.ts`、`errors.ts`、`manager.ts`、`in-memory-store.ts`、`in-memory-output-store.ts` |
| 本地领域契约 | 为 local runtime 提供更丰富的查询、提示快照、插件派生子任务标记等契约 | `local.ts` |
| 本地运行时服务 | 基于 SQLite、文件系统、会话上下文、交付调度和恢复机制的完整任务管理 | `packages/local-runtime/src/background-task/store.ts`、`service.ts`、`delivery.ts` |

```mermaid
graph TB
    SharedTypes["共享类型<br/>types.ts"] --> StatusLogic["状态约束<br/>status.ts"]
    SharedTypes --> Errors["错误类<br/>errors.ts"]
    SharedTypes --> IdGen["ID 生成<br/>id.ts"]
    Manager["DefaultBackgroundTaskManager<br/>manager.ts"] --> SharedTypes
    Manager --> StoreImpl["InMemoryTaskStore<br/>in-memory-store.ts"]
    Manager --> OutputImpl["InMemoryTaskOutputStore<br/>in-memory-output-store.ts"]
    LocalDomain["Local 领域契约<br/>local.ts"] --> LocalStore["SQLite / 文件存储<br/>store.ts"]
    LocalStore --> Service["LocalBackgroundTaskService<br/>service.ts"]
    Service --> Delivery["交付调度器<br/>delivery.ts"]
```

**图表来源**
- [types.ts:1-30](file://packages/agent-modules/background-task/src/types.ts#L1-L30)
- [status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)
- [id.ts:1-11](file://packages/agent-modules/background-task/src/id.ts#L1-L11)
- [errors.ts:1-76](file://packages/agent-modules/background-task/src/errors.ts#L1-L76)
- [manager.ts:1-40](file://packages/agent-modules/background-task/src/manager.ts#L1-L40)
- [in-memory-store.ts:1-28](file://packages/agent-modules/background-task/src/in-memory-store.ts#L1-L28)
- [in-memory-output-store.ts:1-22](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L1-L22)
- [local.ts:1-40](file://packages/agent-modules/background-task/src/local.ts#L1-L40)
- [store.ts:1-25](file://packages/local-runtime/src/background-task/store.ts#L1-L25)
- [service.ts:1-30](file://packages/local-runtime/src/background-task/service.ts#L1-L30)
- [delivery.ts:1-35](file://packages/local-runtime/src/background-task/delivery.ts#L1-L35)

**章节来源**
- [index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [manager.ts:1-60](file://packages/agent-modules/background-task/src/manager.ts#L1-L60)

## 核心类型契约

### 任务与状态

`BackgroundTaskKind` 支持 `bash`、`subagent`、`workflow`、`custom`，允许不同 runner 解释相同任务模型。`BackgroundTaskStatus` 是当前运行时的统一状态词表：

| 状态 | 含义 | 是否可达终点 |
|---|---|---|
| `queued` | 任务已创建，等待 runner 启动 | 否 |
| `running` | runner 已开始执行 | 否 |
| `stopping` | 已收到停止请求，正在让底层运行环境退出 | 否 |
| `succeeded` | 任务成功完成 | 是 |
| `failed` | 任务抛出错误 | 是 |
| `canceled` | 被主动停止或取消 | 是 |
| `lost` | 长时间无法确认存活，由恢复流程判定 | 是 |

`BackgroundTask` 包含任务身份、会话归属、时间戳、输出引用、最后错误和用量信息。`BackgroundTaskPatch` 排除不可变字段，允许对剩余字段做幂等更新。`TaskQuery` 支持按任务集合、会话、父任务、类别、状态、时间和游标分页查询；`undeliveredOnly` 标识尚未交付的结果集。

**章节来源**
- [types.ts:1-30](file://packages/agent-modules/background-task/src/types.ts#L1-L30)
- [types.ts:30-100](file://packages/agent-modules/background-task/src/types.ts#L30-L100)
- [types.ts:100-150](file://packages/agent-modules/background-task/src/types.ts#L100-L150)

### 输出接口与读取约束

`TaskOutputStore` 暴露四个操作：

| 方法 | 语义 |
|---|---|
| `append(chunk)` | 追加输出块，返回带 URI 的 `TaskOutputRef` |
| `read(taskId, options)` | 从指定偏移或流方向读取，可能截断并返回下一个偏移 |
| `tail(taskId, limitBytes)` | 读取尾部固定字节区间，适合增量轮询 |
| `finalize(taskId, summary)` | 提交最终摘要，供 UI 或宿主快速展示 |

`TaskOutputReadResult.truncated` 表示下游还有更多内容；`nextOffset` 可用于下次续读。`TaskOutputChunk.stream` 区分标准输出、标准错误、转录和最终结果四类。

**章节来源**
- [types.ts:55-95](file://packages/agent-modules/background-task/src/types.ts#L55-L95)

### 启动请求与 Runner 契约

`StartTaskRequest<TInput>` 携带任务类别、会话归属、输入参数和可选元数据。`TaskRuntimeHandle` 表示 runner 创建的运行时句柄，可能包含 PID、沙箱作业 ID、子会话 ID 和中止控制器。`TaskRunner<TInput>` 规定 runner 必须实现 `start` 和 `stop`，并可声明 `checkLiveness`、`getRuntimeState` 等可选能力。

`TaskLivenessModel` 描述存活检测策略：租约模式、轮询模式和回调模式。对应的 `TaskLivenessState` 是 `alive`、`completed`、`lost`、`unknown`。

**章节来源**
- [types.ts:135-210](file://packages/agent-modules/background-task/src/types.ts#L135-L210)

### 事件与交付回调

任务生命周期事件包括 `created`、`started`、`output_updated`、`stop_requested`、`status_changed`、`completed`。每条事件带有全局递增的序列号，便于持久化后重放或排序。

需要特别注意：**共享层不定义名为 `DeliverCallback` 的单函数回调**。交付在 manager 中表现为生命周期事件的持久化，由上层 `deliver` 或 `scheduleLocalBackgroundTaskDelivery` 等调度逻辑消费；本地运行时的交付则通过会话渠道、批处理窗口、重试退避和用户停止抑制共同决定何时真正唤醒宿主。文档中使用“`deliver` 回调”时，应理解为宿主侧订阅交付事件的消费点，而非本层的单一函数参数。

**章节来源**
- [types.ts:110-130](file://packages/agent-modules/background-task/src/types.ts#L110-L130)
- [manager.ts:190-212](file://packages/agent-modules/background-task/src/manager.ts#L190-L212)
- [delivery.ts:35-60](file://packages/local-runtime/src/background-task/delivery.ts#L35-L60)

### 状态转换约束

`canTransitionTaskStatus` 是状态的权威判定点：

```mermaid
flowchart TD
    Start(["当前状态"]) --> IsTerminal{"是否已终止？"}
    IsTerminal -->|"是"| Deny["不允许再次跳转"]
    IsTerminal -->|"否"| FromQueued{"当前是否为 queued？"}
    FromQueued -->|"是"| Allowed1["允许 running、stopping、succeeded、failed、canceled、lost"]
    FromQueued -->|"否"| FromRunning{"当前是否为 running？"}
    FromRunning -->|"是"| Allowed2["允许 stopping、succeeded、failed、canceled、lost"]
    FromRunning -->|"否"| FromStopping{"当前是否为 stopping？"}
    FromStopping -->|"是"| Allowed3["允许 succeeded、failed、canceled、lost"]
    FromStopping -->|"否"| Deny
    Allowed1 --> Ok["允许转换"]
    Allowed2 --> Ok
    Allowed3 --> Ok
    Deny --> End(["结束"])
    Ok --> End
```

**图表来源**
- [status.ts:18-41](file://packages/agent-modules/background-task/src/status.ts#L18-L41)

**章节来源**
- [status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)

## 架构概览

下图把“谁做什么”映射到真实文件：

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Manager as "DefaultBackgroundTaskManager"
    participant Store as "TaskStore"
    participant Runner as "TaskRunner"
    participant Output as "TaskOutputStore"
    participant Deliverer as "交付调度层"

    Caller->>Manager: start(StartTaskRequest)
    Manager->>Store: create(task with queued)
    Store-->>Manager: BackgroundTask
    Manager->>Runner: start(task, input)
    alt runner 启动成功
        Manager->>Store: patch status = running
        Manager->>Manager: 记录 started 事件
        Runner-->>Manager: TaskRuntimeHandle
        Runner->>Output: append(output chunk)
        Runner->>Manager: complete 或 fail
        Manager->>Output: finalize(summary)
        Manager->>Store: patch terminated state
        Manager->>Manager: 记录 completed 事件
        Manager->>Deliverer: 触发 deliver
    else runner 抛错
        Manager->>Store: patch status = failed
        Manager->>Manager: 记录 completed 事件
    end
```

**图表来源**
- [manager.ts:65-140](file://packages/agent-modules/background-task/src/manager.ts#L65-L140)
- [types.ts:135-210](file://packages/agent-modules/background-task/src/types.ts#L135-L210)
- [delivery.ts:60-100](file://packages/local-runtime/src/background-task/delivery.ts#L60-L100)

**章节来源**
- [manager.ts:41-140](file://packages/agent-modules/background-task/src/manager.ts#L41-L140)
- [service.ts:260-300](file://packages/local-runtime/src/background-task/service.ts#L260-L300)
- [delivery.ts:60-120](file://packages/local-runtime/src/background-task/delivery.ts#L60-L120)

## 关键组件分析

### DefaultBackgroundTaskManager

Manager 是队列式任务入口。它接受 `TaskStore`、`TaskOutputStore`、可选 runner 集合和时间工厂、ID 生成器。构造函数会注册初始 runner；`registerRunner` 禁止同一 `kind` 重复注册，抛出 `TaskRunnerAlreadyRegisteredError`。

`start` 的工作顺序为：

1. 查找对应 runner。
2. 用 `taskIdGenerator` 生成唯一任务 ID。
3. 以 `queued` 状态写入 store。
4. 发出 `created` 事件。
5. 调用 runner 的 `start`。
6. 成功后把状态改为 `running`，设置 `startedAt` 和可选 `outputRef`。
7. 发出 `started` 事件。
8. 失败时写回 `failed`、`endedAt` 和标准化后的 `lastError`。

`stop` 在遇到已终止状态或已是 `stopping` 时直接返回当前记录，避免重复修改。未终止时先写 `stopping`，再调用 runner 的 `stop`；无论底层是否抛错，都会落盘 `canceled`。如果传入 reason，则以 `TASK_CANCELED` 记录错误；底层抛错则记录 `TASK_STOP_FAILED` 并附加 `stopFailed` 标志。

`complete` 与 `fail` 都拒绝已进入终止状态的二次变更。`complete` 可在写入终止状态前调用 `outputStore.finalize`；`fail` 使用 `normalizeTaskError` 规范化异常。

`emit` 将生命周期事件持久化到 store，事件 ID 来自 `eventIdGenerator`，序列号逐次递增。

```mermaid
stateDiagram-v2
    [*] --> Queued : "create + store.create"
    Queued --> Running : "runner.start 成功"
    Queued --> Failed : "runner.start 失败"
    Running --> Stopping : "stop"
    Stopping --> Canceled : "runner.stop 或异常"
    Running --> Succeeded : "complete"
    Running --> Failed : "fail"
    Stopping --> Succeeded : "外部完成"
    Stopping --> Failed : "外部失败"
    Succeeded --> [*]
    Failed --> [*]
    Canceled --> [*]
```

**图表来源**
- [manager.ts:65-212](file://packages/agent-modules/background-task/src/manager.ts#L65-L212)
- [status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)

**章节来源**
- [manager.ts:1-212](file://packages/agent-modules/background-task/src/manager.ts#L1-L212)

### 错误体系

所有业务异常继承 `BackgroundTaskError`，具备统一的 `code` 与 `details`。常用类型如下：

| 错误类 | 编码 | 典型原因 |
|---|---|---|
| `TaskNotFoundError` | `TASK_NOT_FOUND` | `get` 或 `patch` 找不到任务 |
| `TaskAlreadyExistsError` | `TASK_ALREADY_EXISTS` | `create` 遇到重复任务 ID |
| `TaskRunnerNotFoundError` | `TASK_RUNNER_NOT_FOUND` | 未知 `kind` |
| `TaskRunnerAlreadyRegisteredError` | `TASK_RUNNER_EXISTS` | 重复注册同一 runner 类型 |
| `InvalidTaskStatusTransitionError` | `INVALID_TASK_STATUS_TRANSITION` | 违反 `canTransitionTaskStatus` |
| `normalizeTaskError` | 保持原编码或回退 `TASK_ERROR` | 把运行时异常转换为可序列化错误对象 |

**章节来源**
- [errors.ts:1-76](file://packages/agent-modules/background-task/src/errors.ts#L1-L76)

### 本地领域的增强契约

`local.ts` 不仅导出共享类型的副本，还扩展了本地运行时需要的内容：

- `isDeleted` 软删除标记。
- `deliveredAt` 作为幂等的“已完成且已消费”闭锁。
- `excludeDeliveryDeferred` 帮助调用者只查询那些仍可能唤醒会话的任务行。
- `BackgroundTaskCheckpointSnapshot` 和 `reminderSnapshot` 供 UI 或宿主做后台任务面板和提醒。
- `PluginSpawnOrigin` 与 `readPluginSpawnOrigin` 标记由插件启动的子任务。这些任务没有拥有方的 turn 或 tool call，结果不会投递给主 Agent，只有插件自身得到完成通知。

这意味着：若你的 cron 或汇总任务是由插件间接启动的子会话，不应假设其结果会自动出现在主会话的消息通道中。

**章节来源**
- [local.ts:40-180](file://packages/agent-modules/background-task/src/local.ts#L40-L180)

### ID 生成约定

`createBackgroundTaskId` 使用 Node 原生随机 UUID 并加上 `bg_` 前缀；`createTaskLifecycleEventId` 使用 `bge_` 前缀。

前缀的价值在于：

- 日志中的任务 ID 与事件 ID 更容易区分。
- 本地文件存储层会校验任务 ID 仅含字母、数字和下划线与连字符；非法值会阻止文件目录生成。
- `memory://background-task/{taskId}` 形式的输出引用 URI 可直接用于前端调试或测试断言。

**章节来源**
- [id.ts:1-11](file://packages/agent-modules/background-task/src/id.ts#L1-L11)
- [store.ts:395-405](file://packages/local-runtime/src/background-task/store.ts#L395-L405)
- [in-memory-output-store.ts:22-35](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L22-L35)

## 实现差异：本地持久化与内存实现

### 本地运行时存储

本地存储分为两个职责独立的实现：

| 实现 | 主要介质 | 适用场景 |
|---|---|---|
| `SqliteLocalBackgroundTaskStore` | SQLite + JSON 记录列 | 长期保存任务元数据、事件、提醒快照 |
| `FsLocalTaskOutputStore` | 任务目录下的文件 | 大体积输出流、尾部读取、UTF-8 安全截断 |

SQLite 层在 `patch` 上显式检查状态转换，并使用 `runInImmediateTransaction` 包裹插入和更新，确保任务记录一致性。`snapshotPending` 一次性加载非终端任务，方便回收和失活检测。`reminderSnapshot` 计算未完成交付数与终端任务数，并按 `ended_at_ms`、`task_id` 排序取少量未完成结果。

输出存储每个任务一个目录，默认输出文件命名为 `output.log`，可选 `summary.txt`。读取时按 UTF-8 字节边界对齐，避免截断多字节字符。

**章节来源**
- [store.ts:30-200](file://packages/local-runtime/src/background-task/store.ts#L30-L200)
- [store.ts:200-280](file://packages/local-runtime/src/background-task/store.ts#L200-L280)
- [store.ts:280-429](file://packages/local-runtime/src/background-task/store.ts#L280-L429)

### 内存实现

`InMemoryTaskStore` 维护任务 Map 与事件数组；`list` 支持 cursor、默认排序限制 100、最大限制 500。`updateStatus` 在 `failed`、`canceled`、`lost` 状态自动附加 `lastError`。

`InMemoryTaskOutputStore` 以字符串块拼接内容；默认 output kind 为 `memory`，URI 前缀为 `memory://background-task/`。`read` 按 UTF-8 字节范围切片，`tail` 默认读取最后 8192 字节。

```mermaid
classDiagram
    class TaskStore {
        +create(task)
        +get(taskId)
        +list(query)
        +patch(taskId, patch)
        +updateStatus(taskId, status, reason)
        +appendEvent(event)
    }
    class TaskOutputStore {
        +append(chunk)
        +read(taskId, options)
        +tail(taskId, limitBytes)
        +finalize(taskId, summary)
    }
    class InMemoryTaskStore {
        -tasks
        -events
        -now
        +create(task)
        +list(query)
        +patch(taskId, patch)
    }
    class SqliteLocalBackgroundTaskStore {
        -dataDir
        -nowMs
        +create(task)
        +snapshotPending()
        +reminderSnapshot(ownerSessionId, limit)
    }
    class InMemoryTaskOutputStore {
        -outputs
        -kind
        -uriPrefix
        +append(chunk)
        +read(taskId, options)
        +tail(taskId, limitBytes)
    }
    class FsLocalTaskOutputStore {
        -dataDir
        +append(chunk)
        +read(taskId, options)
        +tail(taskId, limitBytes)
    }
    TaskStore <|.. InMemoryTaskStore
    TaskStore <|.. SqliteLocalBackgroundTaskStore
    TaskOutputStore <|.. InMemoryTaskOutputStore
    TaskOutputStore <|.. FsLocalTaskOutputStore
```

**图表来源**
- [in-memory-store.ts:1-120](file://packages/agent-modules/background-task/src/in-memory-store.ts#L1-L120)
- [in-memory-output-store.ts:1-129](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L1-L129)
- [store.ts:30-220](file://packages/local-runtime/src/background-task/store.ts#L30-L220)
- [store.ts:240-320](file://packages/local-runtime/src/background-task/store.ts#L240-L320)

### 选择建议

| 场景 | 推荐实现 | 理由 |
|---|---|---|
| 单元测试或集成测试 | `InMemoryTaskStore` + `InMemoryTaskOutputStore` | 零 I/O、可确定性地验证状态转换和输出顺序 |
| CLI 快速原型或短期工具 | 内存实现 + 自定义 `now` | 时间可控、无需磁盘布局 |
| 生产桌面或托管运行期 | SQLite + 文件输出 | 支持长进程、重启后恢复、输出尾读与摘要 |
| 需要 delivery retry 与 user stop 抑制的生产流程 | 本地服务 + `delivery.ts` | 有 burst 限流、会话开关、停止抑制和定时恢复 |

**章节来源**
- [in-memory-store.ts:80-172](file://packages/agent-modules/background-task/src/in-memory-store.ts#L80-L172)
- [in-memory-output-store.ts:60-129](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L60-L129)
- [store.ts:350-429](file://packages/local-runtime/src/background-task/store.ts#L350-L429)

## 依赖关系分析

```mermaid
graph LR
    Types["types.ts"] --> Status["status.ts"]
    Types --> Errors["errors.ts"]
    Types --> IdGen["id.ts"]
    Manager["manager.ts"] --> Types
    Manager --> Status
    Manager --> Errors
    Manager --> IdGen
    InMemStore["in-memory-store.ts"] --> Status
    InMemStore --> Errors
    InMemOutput["in-memory-output-store.ts"] --> Types
    LocalTs["local.ts"] --> Status
    LocalStore["store.ts"] --> SharedTypes["共享类型与错误"]
    Service["service.ts"] --> Store
    Service --> Delivery["delivery.ts"]
```

**图表来源**
- [manager.ts:1-40](file://packages/agent-modules/background-task/src/manager.ts#L1-L40)
- [in-memory-store.ts:1-28](file://packages/agent-modules/background-task/src/in-memory-store.ts#L1-L28)
- [store.ts:1-25](file://packages/local-runtime/src/background-task/store.ts#L1-L25)
- [service.ts:1-30](file://packages/local-runtime/src/background-task/service.ts#L1-L30)

**章节来源**
- [manager.ts:1-40](file://packages/agent-modules/background-task/src/manager.ts#L1-L40)
- [local.ts:1-30](file://packages/agent-modules/background-task/src/local.ts#L1-L30)

## 性能考虑

| 关注点 | 代码行为 | 实践建议 |
|---|---|---|
| 并发任务上限 | shared manager 不内置全局并发信号量；并发控制由 caller 或 runner 编排 | 对 cron、汇总等批量任务自行做并发配额 |
| 列表查询开销 | 内存实现在 list 中复制全部任务并按 query 过滤；默认限制 100，硬上限 500 | 长列表中始终使用 `limit` 和 `cursor` |
| 输出写入 | 内存实现追加到数组并拼接字符串；文件层逐段写入 UTF-8 文件 | 大量中间输出尽量使用 `stderr` 或分节 `final_result`，避免超大单条 `stdout` |
| 背压与续读 | `read` 和 `tail` 返回 `nextOffset` 和 `truncated` | 读取循环需跟踪 offset，不要反复从头读取 |
| 长时间输出流磁盘占用 | 本地输出每个任务一个目录，`summary.txt` 可单独写入摘要 | 对仅需最终结果的后台任务尽早 `complete` 并清理中间输出 |
| 交付风暴 | `delivery.ts` 使用 burst window、最大吞吐和冷却间隔 | 不要在循环中为每个任务串行触发立即发送，交由调度器去重 |
| 心跳与存活 | runner 可选择 lease/poll/callback 三种存活模型 | 长时间任务优先暴露 `checkLiveness`，避免丢失状态 |
| 停止成本 | `stopping` → `canceled` 可能捕获底层异常 | 对不可中断的底层进程应提供超时和监控告警 |

**章节来源**
- [in-memory-store.ts:40-80](file://packages/agent-modules/background-task/src/in-memory-store.ts#L40-L80)
- [in-memory-output-store.ts:60-110](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L60-L110)
- [store.ts:290-360](file://packages/local-runtime/src/background-task/store.ts#L290-L360)
- [delivery.ts:35-55](file://packages/local-runtime/src/background-task/delivery.ts#L35-L55)
- [types.ts:135-210](file://packages/agent-modules/background-task/src/types.ts#L135-L210)

## 问题排查指南

### 任务卡在 in-progress

这里的准确术语是 **running** 或 **stopping**，而不是通用的 “in-progress”。排查步骤：

1. 检查任务当前状态是否为 `running` 或 `stopping`。
2. 查看 `lastError` 和 `endedAt`：若缺少 `endedAt`，说明任务仍未进入终止状态。
3. 若处于 `stopping`，确认 runner 的 `stop` 是否完成了 `canceled` 写盘；失败路径会记录 `TASK_STOP_FAILED`。
4. 对本地实现检查是否有 `lost` 恢复任务：`startup-recovery` 会在运行期把长时间无法存活的任务标记为 `lost`。
5. 对 long-running runner，确保上报 `updated_at` 或使用 `liveness` 模式，使 host 能发现失活任务。

**章节来源**
- [manager.ts:140-200](file://packages/agent-modules/background-task/src/manager.ts#L140-L200)
- [status.ts:1-41](file://packages/agent-modules/background-task/src/status.ts#L1-L41)
- [service.ts:80-130](file://packages/local-runtime/src/background-task/service.ts#L80-L130)

### Deliver 未触发

`deliver` 并非 `DefaultBackgroundTaskManager` 的同步返回值，而是通过 `completed` 事件和交付调度链触发。常见原因：

- 任务未完成：`queue` 和 `running` 都不是终态。
- 被用户停止抑制：`isTaskDeliverySuppressed` 或会话停止窗口打开时，交付会返回 `busy`、`deferred` 或 `skipped`，但不会丢弃信息；后续轮询或下一次任务提醒仍会继续尝试。
- 交付会话已关闭：`closeLocalBackgroundTaskDelivery` 会使新调度直接跳过。
- 已经消费：`deliveredAt` 存在时，`markDelivered` 会把已有完成任务视为已被消费。
- 主机处于 child worker session：本地服务会跳过此类会话的交付。

建议同时检查 `background_task_delivery_suppressed_total` 指标中的 `reason`，以及 `stop_requested` 与 `completed` 事件是否成对出现。

**章节来源**
- [delivery.ts:60-200](file://packages/local-runtime/src/background-task/delivery.ts#L60-L200)
- [service.ts:180-220](file://packages/local-runtime/src/background-task/service.ts#L180-L220)
- [manager.ts:140-212](file://packages/agent-modules/background-task/src/manager.ts#L140-L212)

### 输出流截断或不可用

- `read` 的 `truncated` 为 `true` 时，必须带上 `nextOffset` 继续读取，不能认为已经拿到完整内容。
- `tail` 返回的是尾部固定字节，并不保证覆盖全部内容。
- 文件层读取使用 UTF-8 字节边界对齐；若应用侧自行用 `char.length` 代替 byte length，会造成偏移错位。
- 空任务读取不会抛错，而是返回空内容和未定义的 `outputRef`，需要调用方区分“尚未产出”和“已结束但无输出”。
- 内存输出流的 `outputRef.kind` 默认为 `memory`，实际生产输出通常是 `file`，可通过 `kind` 分支处理。

**章节来源**
- [in-memory-output-store.ts:60-129](file://packages/agent-modules/background-task/src/in-memory-output-store.ts#L60-L129)
- [store.ts:300-429](file://packages/local-runtime/src/background-task/store.ts#L300-L429)

### stopAll 后仍有残留句柄

shared manager 没有全局 `stopAll`。生产环境中应当：

1. 使用 `store.list({ statuses: ACTIVE_TASK_STATUSES })` 取出活跃任务集合。
2. 对每个任务调用 `stop(taskId, reason)`。
3. 复用 `Stop` 的幂等保护：terminal 状态和重复 `stopping` 都会立即返回，不会重复请求底层停止。
4. 检查 `lastError.code` 是否为 `TASK_STOP_FAILED` 或 `TASK_CANCELED`，判断是成功取消还是底层停止失败。
5. 若进程中存在仍在排队的待交付批次，应等待交付调度器被关闭或不再重新入队；`delivery.ts` 内部以 `WeakMap` 管理调度器，主机关闭时应先调用关闭钩子。

对于测试场景，建议构造一组已知 taskIds，然后分别调用停止方法并校验状态变为 `canceled`。

**章节来源**
- [manager.ts:140-190](file://packages/agent-modules/background-task/src/manager.ts#L140-L190)
- [delivery.ts:40-50](file://packages/local-runtime/src/background-task/delivery.ts#L40-L50)
- [types.ts:100-120](file://packages/agent-modules/background-task/src/types.ts#L100-L120)

## 结论

`background-task` 把“启动 agent session 并在完成后通知宿主”拆解为三部分：

1. **稳定的任务领域模型与状态机**：由 `BackgroundTask`、`BackgroundTaskStatus` 和 `canTransitionTaskStatus` 保证跨运行时代码共享一致语义。
2. **可插拔执行与持久化抽象**：`TaskRunner`、`TaskStore`、`TaskOutputStore` 让测试使用内存实现，生产使用 SQLite 与文件层。
3. **受控的交付通道**：manager 记录生命周期事件，交付调度层负责去重、批处理、会话停止抑制和重试，避免 UI 或宿主被瞬时高峰打满。

对使用者而言，最重要的纪律是：以 `queued` / `running` / `stopping` / `succeeded` / `failed` / `canceled` / `lost` 七个状态字面量进行判断；以 `TaskStore.patch` 和状态转换函数更新状态；以 `TaskOutputStore.read` 的 `offset` 和 `truncated` 控制输出消费；并通过 `stop` 或批量查询实现优雅停止，而不是绕过 manager 直接访问底层句柄。

[本节为总结性内容，不直接分析具体源码行，因此不附“章节来源”]

## 附录：代码使用要点

以下片段以路径说明代替直接粘贴代码。

### 向队列提交任务并提交结果

- 创建任务：通过 `manager.start(request)`，其中 `request.kind`、`request.ownerSessionId`、`request.input`、`request.metadata` 应与 runner 预期一致。
- 写入输出：runner 内部调用 `outputStore.append`，并保留返回的 `TaskOutputRef`。
- 提交结果：在任务成功路径调用 `manager.complete(taskId, { status: 'succeeded', outputRef, summary, usage, metadata })`；异常路径调用 `manager.fail(taskId, error)`。
- 若需观察过程事件，可从 `manager.store.appendEvent` 的事件列表或通过 `watch` 迭代获取 `TaskLifecycleEvent`。

参考文件：

**章节来源**
- [manager.ts:65-140](file://packages/agent-modules/background-task/src/manager.ts#L65-L140)
- [types.ts:135-210](file://packages/agent-modules/background-task/src/types.ts#L135-L210)

### 订阅 deliver 事件

- 短连接测试：调用 `store.listEvents()` 并查找 `type === 'completed'` 的事件。
- 宿主侧：监听 `BackgroundTaskManager.watch` 返回的异步可迭代事件流；本地实现通过 `scheduleLocalBackgroundTaskDelivery` 进入批处理交付通道。
- 生产通知：使用 `markDelivered` 把已完成任务的 `deliveredAt` 设为当前时间，避免重复唤醒。

参考文件：

**章节来源**
- [types.ts:110-130](file://packages/agent-modules/background-task/src/types.ts#L110-L130)
- [delivery.ts:55-120](file://packages/local-runtime/src/background-task/delivery.ts#L55-L120)
- [service.ts:180-220](file://packages/local-runtime/src/background-task/service.ts#L180-L220)

### 批量停止全部任务

```mermaid
flowchart LR
    List["列出活跃任务"] --> Stop["逐个调用 stop"]
    Stop --> Check["检查 lastError.code"]
    Check --> Terminal{"是否到达 canceled？"}
    Terminal -->|"是"| Done["清理句柄"]
    Terminal -->|"否"| Retry["重试或记录告警"]
    Done --> WaitOutput["等待输出收尾"]
    Retry --> WaitOutput
    WaitOutput --> Close["关闭交付调度器"]
```

**图表来源**
- [manager.ts:140-200](file://packages/agent-modules/background-task/src/manager.ts#L140-L200)
- [delivery.ts:40-50](file://packages/local-runtime/src/background-task/delivery.ts#L40-L50)

参考文件：

**章节来源**
- [types.ts:100-120](file://packages/agent-modules/background-task/src/types.ts#L100-L120)
- [manager.ts:140-200](file://packages/agent-modules/background-task/src/manager.ts#L140-L200)
- [store.ts:350-395](file://packages/local-runtime/src/background-task/store.ts#L350-L395)