# Runaway Guard 运行保护（超时与输出限额）

<cite>
**本文档引用的文件**
- [index.ts](file://packages/agent-modules/runaway-guard/src/index.ts)
- [contracts.ts](file://packages/agent-modules/runaway-guard/src/contracts.ts)
- [guard.ts](file://packages/agent-modules/runaway-guard/src/guard.ts)
- [state.ts](file://packages/agent-modules/runaway-guard/src/state.ts)
- [fingerprint.ts](file://packages/agent-modules/runaway-guard/src/fingerprint.ts)
- [step-view.ts](file://packages/agent-modules/runaway-guard/src/step-view.ts)
- [signals.ts](file://packages/agent-modules/runaway-guard/src/signals.ts)
- [reminder.ts](file://packages/agent-modules/runaway-guard/src/reminder.ts)
- [replay.ts](file://packages/agent-modules/runaway-guard/src/replay.ts)
- [runaway-guard-config.ts](file://packages/config/src/runaway-guard-config.ts)
- [package.json](file://packages/agent-modules/runaway-guard/package.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [对外接口与统一导出](#对外接口与统一导出)
4. [架构总览](#架构总览)
5. [核心组件分析](#核心组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源约束](#性能与资源约束)
8. [典型配置项](#典型配置项)
9. [回放与调试](#回放与调试)
10. [常见问题排查](#常见问题排查)
11. [结论](#结论)

## 简介

Runaway Guard 是位于 `@mavis/runaway-guard` 包中的“回合内运行保护”能力。它并不直接持有 Agent、生命周期、持久化或 Host I/O 对象，而是以 step 为粒度观察一次 Agent 轮次（Turn）中工具调用的动作、结果、错误类别和进度变化，从而识别以下典型失控形态：

- 相同工具调用反复执行且参数未有效变化。
- 相同的结果再次返回。
- 相同的工具报错族不断重试。
- 连续读取同一后台任务却无明确完成事件。
- A-B-A-B 式动作循环。
- 已验证工作目标的进度长期不变化。

它的目标是让上层在 Turn 内及时得到结构化信号，以便注入提醒、采取降级或中止策略，避免无限工具调用或超长输出拖住终端。

该包通过 `createRunawayGuard` 创建只属于一个运行实例的保护器；`observe` 接收每次 step；`finishTurn` 生成汇总信息；`replayRunawayGuardTrajectory` 则可离线重放已捕获的轨迹，用于定位误报与调整策略。

## 项目结构

包处于 workspace 私有状态，类型定义位于 `src` 目录，主导出仅暴露必要的公共接口与工厂函数。

```mermaid
graph TB
    Index["对外导出 index.ts"] --> Guard["运行时控制器 guard.ts"]
    Index --> Replay["轨迹回放 replay.ts"]
    Guard --> State["状态 state.ts"]
    Guard --> Signals["信号检测 signals.ts"]
    Guard --> Reminder["提醒策略 reminder.ts"]
    Guard --> StepView["Step 投影 step-view.ts"]
    StepView --> Fingerprint["指纹 fingerprint.ts"]
    Replay --> StepView
    Replay --> Signals
    Replay --> State
    Replay --> Fingerprint
    Contracts["消息契约 contracts.ts"] --> Guard
    Contracts --> StepView
    Contracts --> Replay
```

**图表来源**
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [replay.ts:1-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L1-L107)
- [step-view.ts:1-60](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L60)
- [signals.ts:1-70](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L70)
- [reminder.ts:1-30](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L30)
- [fingerprint.ts:1-40](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L40)
- [contracts.ts:1-60](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L60)

**章节来源**
- [package.json:1-23](file://packages/agent-modules/runaway-guard/package.json#L1-L23)
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)

## 对外接口与统一导出

`index.ts` 承担唯一导出门面职责。它对外的设计原则是“类型优先、实现隐藏”：

- 通过 `export { type ... }` 集中暴露所有运行时可见的数据结构和输入输出类型。
- 仅以 `createRunawayGuard` 作为工厂，把运行时生命周期绑定到由 `@mavis/agent-core` 提供的 `PiStepEndHookInput` step 数据上。
- 通过 `replayRunawayGuardTrajectory` 提供无需注册任何 Hook 的可测试回溯入口。

这种拆分的意义在于：生产 Turn 与离线回放在数据结构上对齐，但只有前者可以携带提醒决策副作用入口。

| 导出名称 | 用途 |
|---|---|
| `type RunawayGuard*` 系列类型 | 描述 step、policy、observation、summary、reminder、options 等全部交互结构 |
| `createRunawayGuard` | 按选项创建一次 Turn 内的检测器和提醒选择器 |
| `replayRunawayGuardTrajectory` | 用已捕获步骤流重放 detector，并统计首次信号位置与后续行为 |

**章节来源**
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [package.json:1-23](file://packages/agent-modules/runaway-guard/package.json#L1-L23)

## 架构总览

Runaway Guard 的处理流程围绕「step → 视图投影 → 去重键 → 触发信号 → 可选提醒」展开。

```mermaid
sequenceDiagram
    participant Hook as "Agent Turn Hook"
    participant Guard as "createRunawayGuard"
    participant View as "Step 投影 step-view.ts"
    participant Detector as "信号检测 signals.ts"
    participant Reminder as "提醒策略 reminder.ts"
    participant Consumer as "上层观察者 onSignal"
    participant State as "状态 state.ts"

    Hook->>Guard: "observe(ctx, step, shouldRemind)"
    Guard->>State: "stateFor(ctx)"
    Guard->>View: "projectStep(message, toolResults, state, policies)"
    View-->>Guard: "StepView"
    Guard->>Detector: "observeStep(view, threshold)"
    Detector->>Consumer: "emitObservation(每个信号)"
    Detector-->>Guard: "候选提醒集合"
    Guard->>Reminder: "takePreferredReminder"
    Reminder-->>Guard: "可选 RunawayGuardReminder"
    Guard-->>Hook: "undefined 或 RunawayGuardReminder"
```

**图表来源**
- [guard.ts:20-60](file://packages/agent-modules/runaway-guard/src/guard.ts#L20-L60)
- [step-view.ts:40-120](file://packages/agent-modules/runaway-guard/src/step-view.ts#L40-L120)
- [signals.ts:20-70](file://packages/agent-modules/runaway-guard/src/signals.ts#L20-L70)
- [reminder.ts:12-45](file://packages/agent-modules/runaway-guard/src/reminder.ts#L12-L45)
- [state.ts:75-95](file://packages/agent-modules/runaway-guard/src/state.ts#L75-L95)

## 核心组件分析

### 控制器：guard.ts

`createRunawayGuard` 不接触文件系统、Agent、内存存储或持久化，它维护一份每 run 的 `ShadowState` map，并暴露四个方法：

| 方法 | 语义 | 返回值 |
|---|---|---|
| `observe(ctx, step, shouldRemind)` | 递增步索引、投影 StepView、执行全部信号检测，并在开启提醒阈值时选择最高优先级提醒 | 未开启阈值时返回 `undefined`；否则返回 `RunawayGuardReminder | undefined` |
| `clearDetectionStreaks(ctx)` | 清除当前 turn 的全部重复检测和 poll 计数 | 无返回值 |
| `markReminderInjected(ctx)` | 标记提醒已成功注入，避免下次再产生重复提醒 | 无返回值 |
| `finishTurn(ctx)` | 快照汇总并从 Map 中释放状态 | 若存在对应 run key，则返回 `RunawayGuardTurnSummary` |

内部还定义了 `integerAtLeast`，要求 `remindAfterOccurrences` 为不小于 3 的整数；不符合条件会在工厂阶段抛出异常，而不是静默降级。

```mermaid
flowchart TD
    Start(["开始 observe"]) --> AcquireState["取得 ShadowState<br/>并递增 stepIndex"]
    AcquireState --> Project["投影 StepView"]
    Project --> Observe["observeStep 收集候选提醒"]
    Observe --> Threshold{"是否应提醒"}
    Threshold -->|"否"| ReturnUndefined["返回 undefined"]
    Threshold -->|"是"| Pick["按优先级选取提醒"]
    Pick --> Mark["记录 reminderAttempted"]
    Mark --> ReturnReminder["返回 RunawayGuardReminder"]
    ReturnUndefined --> End(["结束"])
    ReturnReminder --> End
```

**图表来源**
- [guard.ts:20-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L20-L80)

**章节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)

### 运行时状态：state.ts

`ShadowState` 保存单个 run 内的完整观测记忆。它的设计强调“安全随机密钥 + 可增量统计 + Turn 结束时可快照”。

关键字段如下：

| 字段 | 类型 | 作用 |
|---|---|---|
| `secret` | `Buffer` | 通过 `randomBytes(32)` 生成的 per-run 密钥，用于 HMAC 指纹，防止跨 run 复用指纹 |
| `stepIndex` | number | 自增步号，作为信号观测的位置标识和统计窗口边界 |
| `fingerprintSkippedCount` | number | 指纹被预算截断而跳过检测的次数 |
| `childStepsProjected` | number | 由子工具步骤投影产生的条目数，可用于判断 child 观察是否真正生效 |
| `reminderAttempted` | boolean | 本轮是否已经发出过一次提醒 |
| `reminderInjected` | boolean | 外层确认后标记提醒已成功注入，避免反复选择同一提醒 |
| `signalStats` | Record\<SignalKind, MutableSignalStats\> | 每种信号的累计发生次数、最大出现次数及首次最后步索引 |
| `detectActionStreaks` | Map | “精确动作重复”计数器 |
| `pollingActionStreaks` | Map | “轮询重复”计数器 |
| `detectResultStreaks` | Map | “精确结果重复”计数器 |
| `errorFamilyStreaks` | Map | “同错误族重复”计数器 |
| `progressStreaks` | Map | 基于 `loopKey` 的工作目标持续观察序列 |
| `recentActionBatches` | string[] | 最近 4 个检测动作批摘要，用于 A-B-A-B 判断 |
| `activeAbabKey` | string \| undefined | 当前正在处理的 A-B-A-B 组合，避免对同一组合重复报警 |

`newShadowState` 使用固定初始值，包括每个信号的 `episodeCount` 与 `maxOccurrences` 起始为 0。`snapshotTurnSummary` 将 mutable 状态转为稳定不可变的 `RunawayGuardTurnSummary`。`runKey` 使用 `\u0000` 分隔 `sessionId` 与 `turnId`，确保同一个 session 下的多个 Turn 不会共享检测记忆。`clearDetectionStreaks` 会清空所有 streak 表与 active ABAB key，但不重置 `stepIndex`，因此它能用于在同一长 Turn 内切换策略。

**章节来源**
- [state.ts:1-136](file://packages/agent-modules/runaway-guard/src/state.ts#L1-L136)

### 指纹与压缩：fingerprint.ts

指纹模块负责把可能很大的工具参数、结果、错误信息和进度投影压缩成长度有界、顺序确定、可去重的摘要，然后再做 HMAC 签名。关键特性包括：

- `DEFAULT_MAX_FINGERPRINT_BYTES` 默认为 16 KiB。
- `MAX_SERIALIZE_DEPTH` 限制序列化深度为 32，避免深层嵌套耗尽内存。
- `positiveInteger` 强制为正整数，否则会抛出带字段名的错误。
- `stableSerializeWithinBudget` 采用受限写入器，超过预算字节立即终止并返回 `undefined`。
- 数组和记录类型会建立 `Set<object>` 引用环检查，避免引用环导致死循环。
- 记录键最多处理 1024 个，单个字符串键不超过默认预算。
- `isRecord` 是轻量判别函数，用于控制哪些对象可以被序列化。
- `fingerprint` 使用 `sha256` 与 HMAC base64url 编码，保证相同输入总是产生相同输出。

该算法的目的不是加密隐私信息，而是在不泄露真实大文本的前提下，实现“相同语义的工具调用和结果仍然命中同一指纹”。由于指纹失败会被视为“跳过此次检测”，所以短路径防御比绝对精准更重要。

**章节来源**
- [fingerprint.ts:1-121](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L121)

### Step 视图与投影：step-view.ts

`projectStep` 是一次 Turn 的核心投影函数。它接受助手消息、工具结果、已有 state、tool policy、最大指纹预算、经过校验的 host progress 以及受信任工具来源，然后输出供 detector 使用的扁平键集与进度视图。

主要职责包括：

1. 从 `blockedToolCalls` 中筛选 permission 拒绝的工具 ID，使这些调用不再参与旧检测逻辑，但仍能参与进度连续性中断判定。
2. 遍历 assistant message 中的 `toolCall` block，构造 `RunawayGuardToolStep`。
3. 应用 `projectProgressBestEffort`；host 提供的 verified progress 只能用来观察或中断连续 polling，不能自行激活 continuous polling。
4. 将子工具步骤投影到当前 step 的键空间，使程序内多次 read、task 等待等场景不被误判为顶层 step 级重复。
5. 计算 action key、result key 和 error family key。
6. 根据排序后的键集计算 A-B-A-B 批键。
7. 返回排序后且稳定的 `detectActionKeys`、`pollingActionKeys`、`detectResultKeys`、`errorFamilyKeys` 和 `progress`。

Error family 解析遵循三层优先级：先尝试结构化 `error_code`、`errorCode`、`code` 或 `status`；其次尝试预分类模式如 `timeout`、`rate_limit`、`network`、`auth`、`permission`、`not_found`、`invalid_argument`、`process_exit`；最后才把归一化后的首段文本控制在 1 KiB 内进行哈希。

`validChildStep`、`projectChildSteps`、`childActionKeys`、`childErrorFamilyKey` 共同保证：缺少参数的子步骤不会产生虚假动作或结果身份；没有参数时只允许通过工具自身上报的错误码进行跨工具错误族分组。

```mermaid
classDiagram
    class StepView {
        +detectActionKeys
        +pollingActionKeys
        +detectResultKeys
        +errorFamilyKeys
        +remindableErrorFamilyKeys
        +progress
        +detectActionBatchKey
    }
    class ProgressView {
        +type
        +kind
        +loopKey
        +progressKey
        +verifiedProgress
        +continuousPolling
        +reminderEligible
    }
    class RunawayGuardToolStep {
        +toolCallId
        +toolName
        +arguments
        +result
        +verifiedProgress
        +trustedToolProvenance
    }
    class RunawayGuardProgressProjection {
        +loopKey
        +progressKey
        +newFacts
        +stateChanged
        +artifactChanged
        +polling
    }
    StepView --> ProgressView : "包含"
    StepView --> RunawayGuardToolStep : "消费"
    StepView --> RunawayGuardProgressProjection : "消费"
```

**图表来源**
- [step-view.ts:15-40](file://packages/agent-modules/runaway-guard/src/step-view.ts#L15-L40)
- [step-view.ts:40-120](file://packages/agent-modules/runaway-guard/src/step-view.ts#L40-L120)
- [contracts.ts:12-65](file://packages/agent-modules/runaway-guard/src/contracts.ts#L12-L65)

**章节来源**
- [step-view.ts:1-593](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L593)
- [contracts.ts:1-65](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L65)

### 信号检测：signals.ts

`observeStep` 是实际检测引擎，它依次观察五类检测通道和一个 A-B-A-B 滑动窗：

1. `exact_action_repeat`：相同动作键再次出现。
2. `polling_repeat`：按 polling mode 统计连续轮询。
3. `exact_result_repeat`：相同结果键再次出现。
4. `same_error_family`：相同错误族再次出现。
5. `unchanged_progress_repeat`：同一工作目标的进度键保持不变。
6. `abab_action_cycle`：最近四期动作批形成 A B A B 且中间两期不同。

当 occurrences 从不足 2 增长到至少 2 时，都会向 `observer` 发送一次 observation。这是最基础级别的“至少第二次重复”通知。

progress 通道支持 `reset`、`interrupt`、普通 observation 三种情况。遇到 `interrupt` 会清除所有 continuousPolling 的 streak，同时清空临时 polling candidate 集合。`reset` 会清理除显式指定 loopKey 之外的 continuous polling streak。只有在 `remindAfterOccurrences` 启用时，才会继续积累 reminder candidates。

A-B-A-B 检测要求最近 4 期动作批严格满足 `a === c` 且 `b === d`，且 `a !== b`，否则主动清空 `activeAbabKey`。这可以避免偶发相邻重复直接误报。

`emitObservation` 会把 episode 计数、firstStepIndex 与 lastStepIndex 写入 `signalStats`，并通过 `notifyBestEffort` 异步调用 observer。即使 observer 抛错或被 reject，也不会影响 Turn 执行。这是一个重要的容错设计：detector 本身不应成为 Turn 故障源。

| 信号种类 | 触发含义 | 是否可直接变成提醒 |
|---|---|---|
| `exact_action_repeat` | 相同工具调用动作重复达到阈值 | 是 |
| `exact_result_repeat` | 相同结果键重复达到阈值 | 否，仅观测 |
| `same_error_family` | 相同错误族重复达到阈值 | 是 |
| `abab_action_cycle` | 最近四期检测到 A-B-A-B 模式 | 否，仅观测 |
| `polling_repeat` | 可信连续轮询无进展达到阈值 | 是 |
| `unchanged_progress_repeat` | 工作进度长期不变达到阈值 | 是 |

**章节来源**
- [signals.ts:1-280](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L280)

### 提醒策略：reminder.ts

`takePreferredReminder` 按固定优先级从高到低选择第一个尚未尝试过的提醒：

1. `unchanged_progress_repeat`
2. `same_error_family`
3. `exact_action_repeat`
4. `polling_repeat`

优先级顺序体现了一个重要语义：比起简单提示“不要重复某个工具调用”，更值得告诉模型“工作进度确实没变”“同一错误族已重复 N 次”或“同一后台任务已连续读取 N 次”。

提醒内容分为两类：

- `polling_repeat`：生成带 `<system-reminder>` 标签的多行系统提醒，说明已连续读取多少次相同后台任务，建议停止轮询并等待自动完成通知。
- 其他提醒：生成 `[runaway guard]` 前缀的指导文本，并附加一段免责声明，明确要求这不是用户偏好或持久规则，不得保存到 Memory、Skill 或其他持久指令文件。

提醒一旦被选定，控制器就会把 `reminderAttempted` 置为 `true`。这是“一次 Turn 只投送一次首选提醒”的关键锁。`markReminderInjected` 用于外层确认真正成功注入，但它不会自动解除 `reminderAttempted`；因此若外层希望继续检测下一阶段，应在合适的生命周期位置调用 `clearDetectionStreaks`。

**章节来源**
- [reminder.ts:1-101](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L101)

### 轨迹回放：replay.ts

`replayRunawayGuardTrajectory` 是一个无副作用的回放函数。它使用与生产代码完全一致的 `projectStep`、`observeStep`、`positiveInteger`、`newShadowState` 和 `snapshotTurnSummary`，但禁止 steering 和写持久状态。

| 输入 | 含义 |
|---|---|
| `sessionId` / `turnId` / `agentName` | 组装 `RunawayGuardRunIdentity` |
| `steps` | 待重放的 message、toolResults、blockedToolCalls、verifiedProgress、trustedToolProvenance |
| `toolPolicies` | 与 production 一致的工具策略映射 |
| `maxFingerprintBytes` | 指纹预算，未提供时使用默认值 |

| 输出 | 含义 |
|---|---|
| `observations` | 检测到的全部 RunawayGuardObservation |
| `summary` | snapshotTurnSummary |
| `metrics.toolCallCount` | 整个轨迹中的工具调用总数 |
| `metrics.providerTokens` | 整个轨迹中的 provider token 总量 |
| `metrics.firstSignalStepIndex` | 首次信号出现的步索引 |
| `metrics.postSignalStepCount` | 首次信号之后的 step 数量 |
| `metrics.postSignalToolCallCount` | 首次信号之后的工具调用数量 |
| `metrics.postSignalProviderTokens` | 首次信号之后的 provider token 数量 |

`assistantMessageTokens` 只对 role 为 assistant 的消息计数，且要求 `totalTokens` 是有限的非负数字，否则计为 0。这保证了回放指标不会被畸形消息破坏。

回放的价值在于：可以把运行时的 `summary.signals[*].episodeCount`、`projectionSkippedCount`、`childStepsProjected` 与实际 `firstSignalStepIndex` 对照，判断信号是在哪个 step 之后出现、是否出现得太早、以及首次信号后是否仍存在大量工具调用。

**章节来源**
- [replay.ts:1-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L1-L107)

### 消息契约：contracts.ts

`contracts.ts` 是 agent-extension 与 TUI、agent runtime 之间协作的结构基础。下面按主题归纳关键契约。

#### 信号与工具策略

- `RunawayGuardSignalKind`：六种信号类型。
- `RunawayGuardToolPolicyKind`：`detect`、`polling`、`exempt`。
- `RunawayGuardToolPolicy`：声明 tool 的动作键投影、预期结果、进度投影和子步骤投影。
- `RunawayGuardChildStep`：父工具视角的子调用，没有工具结果正文。

#### 进度投影

- `RunawayProgressProjection` 必须由工具提供方给出 `loopKey` 与 `progressKey`。
- `polling` 的 `mode` 只允许 `continuous` 或 `reset`。
- `RunawayGuardVerifiedToolProgress` 是由 host 在调度时机捕获的结构化事实，其 `toolCallId` 必须在调用上下文中合法存在。

#### Turn 与回放

- `RunawayGuardReplayStep` 复用 `PiStepEndHookInput['message']` 与 `toolResults`。
- `RunawayGuardReplayInput` 与 `RunawayGuardReplayResult` 组成离线分析契约。
- `RunawayGuardObservation` 与 `RunawayGuardTurnSummary` 是面向观察者和上层聚合的基本结构。

#### 控制器与提醒

- `RunawayGuardOptions` 声明 factory 接受的 toolPolicies、maxFingerprintBytes、`remindAfterOccurrences` 和 `onSignal`。
- `RunawayGuardReminder` 包含纯文本内容与关联的 `RunawayGuardReminderObservation`。
- `RunawayGuardControllerDecision` 目前只定义 `'remind'` 动作，便于将来扩展控制面。
- `RunawayGuard` 是控制器抽象接口，`observe`、`clearDetectionStreaks`、`markReminderInjected`、`finishTurn` 一起构成 Turn 生命周期协议。

**章节来源**
- [contracts.ts:1-208](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L208)

## 依赖关系分析

```mermaid
graph LR
    Guard["guard.ts"] --> State["state.ts"]
    Guard --> StepView["step-view.ts"]
    Guard --> Signals["signals.ts"]
    Guard --> Reminder["reminder.ts"]
    StepView --> Fingerprint["fingerprint.ts"]
    StepView --> Contracts["contracts.ts"]
    Signals --> Contracts
    Signals --> State
    Reminder --> Contracts
    Guard --> Contracts
    Replay["replay.ts"] --> StepView
    Replay --> Signals
    Replay --> State
    Replay --> Fingerprint
    Replay --> Contracts
    Index["index.ts"] --> Guard
    Index --> Replay
```

**图表来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [step-view.ts:1-60](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L60)
- [signals.ts:1-70](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L70)
- [reminder.ts:1-20](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L20)
- [replay.ts:1-30](file://packages/agent-modules/runaway-guard/src/replay.ts#L1-L30)
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [contracts.ts:1-30](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L30)

依赖方向很清晰：

- `guard.ts` 是唯一的运行时编排者，不直接 import 外部服务。
- `step-view.ts` 是唯一需要理解 `PiStepEndHookInput` 结构的模块。
- `signals.ts` 是纯函数式检测中心。
- `reminder.ts` 只提供首选提醒内容和信号过滤。
- `replay.ts` 是对生产流程的一次确定性镜像。
- `contracts.ts` 是被广泛消费的唯一消息契约来源。

潜在脆弱点主要集中在：

- `step-view.ts` 会多次构造 Map、Set、正则匹配和 JSON 序列化，如果单次 step 的工具结果非常大，指纹预算截断会更频繁地增加 `projectionSkippedCount`。
- `signals.ts` 对所有 signal 都尝试调用 observer；虽然被 `try/catch` 包裹，但如果 observer 始终同步阻塞，仍可能拉长 step 处理时间。
- `reminder.ts` 一旦设置 `reminderAttempted`，同一 run key 就不会再产生提醒，因此“首轮正常但后面又重复”的场景需要使用 `clearDetectionStreaks`。

**章节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [step-view.ts:100-220](file://packages/agent-modules/runaway-guard/src/step-view.ts#L100-L220)
- [signals.ts:230-280](file://packages/agent-modules/runaway-guard/src/signals.ts#L230-L280)
- [reminder.ts:12-40](file://packages/agent-modules/runaway-guard/src/reminder.ts#L12-L40)

## 性能与资源约束

| 机制 | 默认值或上限 | 目的 |
|---|---|---|
| `DEFAULT_MAX_FINGERPRINT_BYTES` | 16 KiB | 限制序列化与 HMAC 输入大小 |
| `MAX_SERIALIZE_DEPTH` | 32 | 防止深层嵌套耗尽调用栈 |
| 记录键上限 | 1024 个 | 防止过宽对象进入指纹 |
| 错误文本上限 | 1 KiB | 避免长堆栈直接进入指纹 |
| 错误文本提取上限 | 4 KiB | 避免大型 text content 块阻塞序列化 |
| 错误码上限 | 128 字符 | 保持结构化错误码短且稳定 |
| 子步骤无效捕获 | 失败时返回空列表 | 防止自定义 projection 抛出导致 Turn 崩溃 |
| observer 失败 | 一律 catch 掉 | 保证 detector 不会影响主流程 |

当指纹预算不足时，模块不会报错，而是把失败记入 `shadowState.fingerprintSkippedCount`，并把某些 key 视为“未观察到”。这意味着：**过早截断的主要风险不是挂死，而是漏检**。

另外，`recordMaxOccurrences` 每次都更新 `signalStats[signalKind].maxOccurrences`，因此 `snapshotTurnSummary.signals.*.maxOccurrences` 可以直接反映某一信号在一次 Turn 内的峰值规模。

**章节来源**
- [fingerprint.ts:1-121](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L121)
- [state.ts:25-95](file://packages/agent-modules/runaway-guard/src/state.ts#L25-L95)
- [step-view.ts:350-430](file://packages/agent-modules/runaway-guard/src/step-view.ts#L350-L430)
- [signals.ts:230-280](file://packages/agent-modules/runaway-guard/src/signals.ts#L230-L280)

## 典型配置项

### 工厂选项

| 选项 | 类型 | 是否必填 | 说明 |
|---|---|---|---|
| `toolPolicies` | `Readonly<Record<string, RunawayGuardToolPolicy>>` | 否 | 按工具名覆盖策略，决定 detect、polling 或 exempt |
| `maxFingerprintBytes` | positive integer | 否 | 默认 16 KiB；必须是大于 0 的整数 |
| `remindAfterOccurrences` | integer ≥ 3 | 否 | 省略时只观测不生成提醒 |
| `onSignal` | `(observation) => void \| Promise<void>` | 否 | 每次发生信号都会被调用 |

注意 `maxFingerprintBytes` 由 `positiveInteger` 校验：非整数、非有限正数都会抛出错误，而不是降级为默认值。这一点不同于 `remindAfterOccurrences`，后者会先保留 `undefined` 表示“关闭提醒候选筛选”。

### 远端本地配置合并

`runaway-guard-config.ts` 暴露的最小运行时配置是：

| 配置项 | 类型 | 默认策略 |
|---|---|---|
| `enabled` | boolean | 远端不存在、无效或为 `null`/array 时不视为 `true` |
| `remote enabled` | boolean | 若有效，优先于本地 |
| `local enabled` | boolean | 仅在远端缺失时回退 |
| 最终 default | true | 两者都不可用时启用 |

这个实现的保守性很重要：**缺失或损坏的远程 override 不会让保护功能意外打开**。不过当前 `parseRunawayGuardOverride` 不区分 `false`、`undefined`、`null`、array 以外的非法值，而是直接忽略它们并返回空 override。

**章节来源**
- [contracts.ts:160-208](file://packages/agent-modules/runaway-guard/src/contracts.ts#L160-L208)
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)

## 回放与调试

回放 API 是最可靠的诊断入口。推荐诊断流程如下：

1. 使用与生产完全相同的 `toolPolicies` 和 `maxFingerprintBytes`。
2. 传入被中断的 `steps` 数组。
3. 查看 `summary.projectionSkippedCount`：如果偏高，说明很多键因指纹预算而跳过了检测。
4. 查看 `summary.childStepsProjected`：如果是 0，可能需要检查 `projectChildSteps` 是否正确暴露了子调用。
5. 查看 `firstSignalStepIndex`：若为 `undefined`，说明整条轨迹没有任何信号；否则确认信号是否在最早的可能 step 被发出。
6. 比较 `postSignalStepCount`、`postSignalToolCallCount`、`postSignalProviderTokens`：这能回答“信号发出后 Agent 是否仍在长轮转”。
7. 对比 `summary.signals.*.episodeCount` 与 `maxOccurrences`：二者差距很大时，说明同一信号出现过更长周期的波动。
8. 对疑似误报的轨迹，逐步缩小 `maxFingerprintBytes` 或调整 `projectActionKey`，直到 action key 不再把不同意图归成一类。

如果需要在测试中排除某一步的干扰，也可以先用 `clearDetectionStreaks` 清除状态，再继续回放剩余 steps。

```mermaid
flowchart TD
    Start(["开始回放"]) --> ApplyPolicies["应用 toolPolicies 与 maxFingerprintBytes"]
    ApplyPolicies --> Loop["逐 step 重新投影"]
    Loop --> Detect["observeStep 累积观察"]
    Detect --> FirstSignal{"是否存在 firstSignalStepIndex"}
    FirstSignal -->|"否"| NoSignal["报告无信号轨迹"]
    FirstSignal -->|"是"| Metrics["计算首次信号后调用量与 token 量"]
    Metrics --> PolicyCheck["检查 projectActionKey 与 budget"]
    PolicyCheck --> Conclusion["定位过早截断、重复误判或遗漏 child 的步骤"]
```

**图表来源**
- [replay.ts:20-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L20-L107)

**章节来源**
- [replay.ts:1-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L1-L107)

## 常见问题排查

### 问题一：正常输出被过早截断

**表现**：模型在输出较长时被提前阻断，或日志中出现较高 `projectionSkippedCount`。

**根因线索**

- `DEFAULT_MAX_FINGERPRINT_BYTES` 为 16 KiB，超出后会直接返回 `undefined`。
- `writeStableRecord` 遇到键过多或键过长时会放弃序列化。
- `errorFamily` 会把原始错误文本裁剪到 1 KiB，最长抽取文本为 4 KiB。
- `MAX_SERIALIZE_DEPTH = 32` 可能截断深层对象。

**排查步骤**

1. 查看回放结果中的 `projectionSkippedCount`。
2. 对比 `summary.childStepsProjected`，确认 child 步骤是否正常进入投影。
3. 提高 `maxFingerprintBytes`，但要警惕 OOM 风险。
4. 对高频长文本改用 `projectActionKey`，只保留稳定字段。
5. 如果问题只出现在某些工具结果上，改为 `exempt` 策略隔离诊断。

**关键词**

- `projectionSkippedCount`
- `maxFingerprintBytes`
- `DEFAULT_MAX_FINGERPRINT_BYTES`
- `childStepsProjected`
- `exempt`

**章节来源**
- [fingerprint.ts:1-121](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L121)
- [step-view.ts:200-430](file://packages/agent-modules/runaway-guard/src/step-view.ts#L200-L430)
- [replay.ts:85-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L85-L107)

### 问题二：重复 step 被误判

**表现**：本来合理的探索过程被视为 `exact_action_repeat`。

**根因线索**

- `projectActionKey` 缺省时直接使用完整 `arguments`。
- 工具可能在每次调用中加入 timestamp、requestId、traceId 等不稳定字段。
- child 步骤缺少 arguments 时，`childActionKeys` 直接返回 `undefined`，此时不会产生重复检测，但也无法准确区分不同调用。
- `detectActionKeys`、`detectResultKeys` 等都会在投影末尾排序，顺序稳定性不影响去重，但会影响批键。

**排查步骤**

1. 检查 `toolPolicies[toolName].projectActionKey`。
2. 用回放比对不同调用是否产出相同 action key。
3. 对搜索、list、read 这类自然可能重复的工具使用 `polling` 或 `exempt`。
4. 如果错误分类过于宽泛，检查 `errorFamily` 是否进入了 text 分支而非结构化错误码。
5. 关注 `remindableErrorFamilyKeys` 只在 `policy === 'detect'` 时加入，因此 `polling` 的 same-error-family 不会直接成为提醒候选。

**关键词**

- `exact_action_repeat`
- `projectActionKey`
- `detectActionKeys`
- `detectResultKeys`
- `same_error_family`
- `remindableErrorFamilyKeys`
- `childActionKeys`

**章节来源**
- [step-view.ts:120-220](file://packages/agent-modules/runaway-guard/src/step-view.ts#L120-L220)
- [step-view.ts:350-520](file://packages/agent-modules/runaway-guard/src/step-view.ts#L350-L520)
- [signals.ts:20-70](file://packages/agent-modules/runaway-guard/src/signals.ts#L20-L70)

### 问题三：reminder 风暴

**表现**：同一 Turn 中反复收到提醒，或本应只提示一次的提醒一直重复。

**根因线索**

- `takePreferredReminder` 一旦返回，就会把 `reminderAttempted` 设为 `true`。
- 只要 run key 相同且未调用 `clearDetectionStreaks`，`shouldRemind` 为真时不会再产生新的 preferred reminder。
- 然而每次 step 的 `emitObservation` 仍会继续向 `onSignal` 发送 observation。
- `polling_repeat` 会生成带 `<system-reminder>` 的系统标签消息，容易看起来像“刷屏”。

**排查步骤**

1. 确认上层只对首选 reminder 注入内容，而不是无条件显示全部 observations。
2. 如果需要恢复新一轮检测，使用 `clearDetectionStreaks`。
3. 若提醒确实已注入，使用 `markReminderInjected` 记录状态。
4. 对于长时间轮询任务，只让受控的 `continuous` polling observation 参与共享提醒额度。
5. 不要把提醒内容当作 user preference，因为模块已强制附加“临时提醒、不持久化”的警告。

**关键词**

- `reminderAttempted`
- `markReminderInjected`
- `clearDetectionStreaks`
- `polling_repeat`
- `<system-reminder>`
- `episodeCount`

**章节来源**
- [reminder.ts:12-60](file://packages/agent-modules/runaway-guard/src/reminder.ts#L12-L60)
- [signals.ts:230-270](file://packages/agent-modules/runaway-guard/src/signals.ts#L230-L270)
- [guard.ts:60-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L60-L80)

### 问题四：超时和输出限额相关误解

Runaway Guard 本身并没有名为 `timeout` 的信号类型。`timeout` 只作为错误类别出现在 `ERROR_CATEGORIES` 中，用于把超时错误归入同一错误族，从而参与 `same_error_family` 和 child 错误族聚类。因此：

- 真正的超时需要由 Bash 子进程、浏览器操作、网络 fetch 或模型推理层提供 `details` 或错误文本。
- 输出限额通常需要由 output-limit 恢复层、TUI tail、工具 result 压缩等模块配合，而不是仅靠 Runaway Guard。
- 如果终端卡死，应同时检查 `lastStepIndex`、`postSignalStepCount` 和 post-signal tool call count，而不仅看是否出现了 timeout 错误分类。

**关键词**

- `same_error_family`
- `timeout`
- `errorFamily`
- `postSignalStepCount`
- `lastStepIndex`

**章节来源**
- [step-view.ts:540-593](file://packages/agent-modules/runaway-guard/src/step-view.ts#L540-L593)
- [replay.ts:60-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L60-L107)

## 结论

Runaway Guard 的设计重心非常明确：**在一个 Agent Turn 内，尽可能以低成本、低侵入的方式识别工具调用中的重复、停滞和机械循环，并提供最多一次的首选提醒。**

它通过以下机制达成这一目标：

- 用 per-run 随机 secret 与 HMAC 指纹，避免明文隐私信息进入观测通道。
- 用指纹预算、序列化深度、记录键数和错误文本来保证内存和 CPU 使用可控。
- 用 `StepView` 把复杂 message 与 tool results 标准化为动作键、结果键、错误族键和进度键。
- 用 `signals.ts` 分别统计五种重复模式和 A-B-A-B 周期，并在第二次重复时即发出 observation。
- 用 `reminder.ts` 的固定优先级阻止重复提醒，同时明确提醒的“临时性”。
- 用 `replay.ts` 提供一个与生产等价、零副作用的回放入口，用于定位过早截断、重复误判和遗漏 child 步骤。
- 用 `contracts.ts` 把上层 agent-extension 与 TUI 之间的数据结构固定下来，避免类型漂移。

在实际部署时，最需要注意的是三项平衡：**指纹预算、child 步骤投影和 reminder 频次**。三者之一配置不当，都会表现为“过度保护”或“保护不足”。回放 API 和 `RunawayGuardTurnSummary` 是解决这两类问题的第一手依据。