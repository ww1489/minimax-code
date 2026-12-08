# Runaway Guard 与输出预算

<cite>
**本文引用的文件**   
- [guard.ts](file://packages/agent-modules/runaway-guard/src/guard.ts)
- [state.ts](file://packages/agent-modules/runaway-guard/src/state.ts)
- [fingerprint.ts](file://packages/agent-modules/runaway-guard/src/fingerprint.ts)
- [signals.ts](file://packages/agent-modules/runaway-guard/src/signals.ts)
- [reminder.ts](file://packages/agent-modules/runaway-guard/src/reminder.ts)
- [replay.ts](file://packages/agent-modules/runaway-guard/src/replay.ts)
- [contracts.ts](file://packages/agent-modules/runaway-guard/src/contracts.ts)
- [step-view.ts](file://packages/agent-modules/runaway-guard/src/step-view.ts)
- [index.ts](file://packages/agent-modules/runaway-guard/src/index.ts)
- [runaway-guard.ts](file://packages/agent-extension/src/runaway-guard.ts)
- [tool-output-budget.ts](file://packages/agent-extension/src/tool-output-budget.ts)
- [output-limit-recovery.ts](file://packages/agent-extension/src/output-limit-recovery.ts)
- [terminal-response-recovery.ts](file://packages/agent-extension/src/terminal-response-recovery.ts)
- [system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)
- [runaway-guard-config.ts](file://packages/config/src/runaway-guard-config.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详细分析](#组件详细分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

MiniMax Code 的“防失控保护体系”由两个互补机制组成：

- **Runaway Guard（跑飞守卫）**：在 Agent 单回合执行期间持续观察工具调用轨迹，判断是否存在超长执行、无限循环或异常高频输出。它通过 `StepView` 快照对每个 Step 去重投影，再用指纹哈希进行状态收敛检测；当达到提醒阈值时，向模型注入一次 `<system-reminder>`，并通过 `steer` 引导调整策略。它本身不持有运行期对象、不写持久化存储、不直接访问宿主 IO。
- **Tool Output Budget（工具输出配额）**：对超出阈值的文本型 tool result 做外部化归档，并向模型上下文仅保留可恢复的小量摘要及引用，避免超长响应撑满上下文窗口；配套的 `output-limit-recovery` 与 `terminal-response-recovery` 则负责“截断续读恢复”和“空终端响应重试”。

配置层通过 `RunawayGuardSettings.enabled` 决定整套防护是否生效，远程覆写具有明确优先级语义：缺失或非法的远程值不会让 disabled 变成 enabled。

## 项目结构

围绕这两个机制的主要代码分布在以下位置：

| 层次 | 包 | 主要职责 |
| --- | --- | --- |
| 纯模块 | `packages/agent-modules/runaway-guard` | 零副作用的运行态探测核心 |
| 装配扩展 | `packages/agent-extension/src` | 接入 `@mavis/agent-runtime` 扩展点 |
| 运行时装配 | `packages/local-runtime-v2/src/service/turn-system/runaway-guard` | 生产环境装配（由仓库搜索结果确认） |
| 配置契约 | `packages/config/src/runaway-guard-config.ts` | `RunawayGuardSettings` / 解析策略 |

```mermaid
graph TB
    subgraph "配置层"
        CFG["runaway-guard-config.ts<br/>enabled + parse + resolve"]
    end

    subgraph "Runaway Guard 核心"
        CONTRACTS["contracts.ts<br/>契约类型导出"]
        GUARD["guard.ts<br/>createRunawayGuard()"]
        STATE["state.ts<br/>ShadowState / TurnSummary"]
        FINGER["fingerprint.ts<br/>HMAC + 有界序列化"]
        VIEW["step-view.ts<br/>projectStep"]
        SIGNAL["signals.ts<br/>observeStep"]
        REMIND["reminder.ts<br/>取优先提醒"]
        REPLAY["replay.ts<br/>replayRunawayGuardTrajectory"]
    end

    subgraph "Agent 扩展层"
        RUNEXP["runway-guard.ts<br/>runawayGuardExtension / Shadow"]
        TEOB["tool-output-budget.ts"]
        OUTREC["output-limit-recovery.ts"]
        TERMREC["terminal-response-recovery.ts"]
        SR["system-reminder.ts"]
    end

    CFG --> RUNEXP
    CONTRACTS --> VIEW
    FINGER --> VIEW
    VIEW --> SIGNAL
    SIGNAL --> REMIND
    STATE --> GUARD
    GUARD --> RUNEXP
    RUNEXP --> OUTREC
    OUTREC --> OUTREC
    OUTREC --> SR
    OUTREC --> TERMREC
    RUNEXP --> REPLAY
```

**图表来源**
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)
- [contracts.ts:1-200](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [step-view.ts:1-200](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L200)
- [signals.ts:1-200](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L200)
- [reminder.ts:1-101](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L101)
- [runaway-guard.ts:1-200](file://packages/agent-extension/src/runaway-guard.ts#L1-L200)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)

## 核心组件

Runaway Guard 的核心以 `createRunawayGuard(options)` 为唯一构造入口，返回一个无状态的 `RunawayGuard` 控制器。它在每步被 `observe()` 驱动，并在 turn 结束由 `finishTurn()` 产出统计摘要。所有检测逻辑位于同包内，不依赖 Agent、宿主 IO、Memory 或持久化。

Tool Output Budget 以 `toolOutputBudgetExtension(options)` 暴露为一个 `AgentExtension`，注册到 `after_tool_call`；与之协作的是 `outputLimitRecoveryExtension` 与 `terminalResponseRecoveryExtension`，它们分别挂在 `after_llm_call` 与 `on_step_end` / `after_llm_call` 上。

**本节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)
- [terminal-response-recovery.ts:1-131](file://packages/agent-extension/src/terminal-response-recovery.ts#L1-L131)

## 架构总览

下图展示了“探测 → 决策 → 提示/截断”的完整链路，包括配置如何影响启用状态，以及扩展如何将纯模块挂进运行期。

```mermaid
sequenceDiagram
    participant Host as "运行时宿主"
    participant Ext as "runway-guard.ts 扩展"
    participant Guard as "guard.ts createRunawayGuard"
    participant View as "step-view.ts projectStep"
    participant Det as "signals.ts observeStep"
    participant Rem as "reminder.ts takePreferredReminder"

    Host->>Ext: before_tool_call (收集 trusted provenance)
    Ext-->>Host: undefined
    Host->>Ext: on_step_end (message / toolResults / blockedToolCalls)
    Ext->>Guard: observe(ctx, step, shouldRemind)
    Guard->>View: projectStep(...)
    View-->>Guard: StepView
    Guard->>Det: observeStep(view, sinks, threshold)
    Det-->>Guard: ReminderCandidates
    Guard->>Rem: takePreferredReminder(candidates, ctx, state, threshold)
    Rem-->>Guard: RunawayGuardReminder | undefined
    alt 存在提醒
        Guard-->>Ext: RunawayGuardReminder
        Ext->>Host: event.agent.steer({role:'user', content})
        Ext->>Guard: markReminderInjected(ctx)
    else 无提醒
        Guard-->>Ext: undefined
    end
    Host->>Ext: turn_end
    Ext->>Guard: finishTurn(ctx)
    Guard-->>Ext: TurnSummary
```

**图表来源**
- [runaway-guard.ts:1-200](file://packages/agent-extension/src/runaway-guard.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [signals.ts:1-200](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L200)
- [reminder.ts:1-101](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L101)
- [step-view.ts:1-200](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L200)

## 组件详细分析

### Runaway Guard 核心模块

#### index.ts：公共接口包装

`index.ts` 只承担两件事：从 `contracts.ts` 重新导出全部契约类型，再暴露 `createRunawayGuard` 与 `replayRunawayGuardTrajectory`。这种“契约与实现分离”的方式让测试、回放能力以及上层扩展都可以独立引用类型定义。

**本节来源**
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)

#### contracts.ts：导出的契约类型

契约层定义了整套通信面，可分四组理解：

- **信号种类**：`RunawayGuardSignalKind` 包含 `exact_action_repeat`、`exact_result_repeat`、`same_error_family`、`abab_action_cycle`、`polling_repeat`、`unchanged_progress_repeat`。
- **工具步骤与策略**：`RunawayGuardToolStep` 携带 toolCallId、toolName、arguments、result、verifiedProgress 与 trustedToolProvenance；`RunawayGuardToolPolicy` 声明 `kind`、`projectActionKey`、`isExpectedResult`、`projectProgress`、`projectChildSteps`。
- **进度投影与控制**：`RunawayGuardProgressProjection` 描述 loopKey / progressKey / newFacts / stateChanged / artifactChanged / polling；`RunawayGuardPollingProgressControl` 用 `continuous` / `reset` 模式控制跨步连续性。
- **输入输出与控制器**：`RunawayGuardReplayInput` / `RunawayGuardReplayResult` 用于离线重放；`RunawayGuardObservation` 是观测记录；`RunawayGuardTurnSummary` 是 turn 级摘要；`RunawayGuardOptions` 描述创建选项；`RunawayGuard` 接口暴露 `observe`、`clearDetectionStreaks`、`markReminderInjected`、`finishTurn`。

可信证据链部分还有 `RunawayGuardTrustedToolProvenance`（标记结果来自 builtin 还是 captured-compatibility），使系统能区分“真实结果”和“兼容层推断”，从而正确参与错误族聚合与预期结果判定。

**本节来源**
- [contracts.ts:1-200](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L200)

#### guard.ts：主入口与 run(agent) 包装模式

`createRunawayGuard` 是一个工厂函数，接受 `RunawayGuardOptions`：

- `maxFingerprintBytes`：通过 `positiveInteger` 校验为正整数，缺省取 `DEFAULT_MAX_FINGERPRINT_BYTES`（16 KiB）。
- `remindAfterOccurrences`：若提供必须 ≥ 3，否则进入“仅观测”模式。
- `toolPolicies`：构建为 Map，作为 per-tool 检测策略源。
- 内部维护 `states: Map<string, ShadowState>`，以 `runKey(ctx)` 作为 session+turn 维度隔离键。

返回的控制器方法：

| 方法 | 职责 |
| --- | --- |
| `observe(ctx, step, shouldRemind)` | 递增 stepIndex，提取 toolCallIds，调用 `projectStep` 得到 `StepView`，再交给 `observeStep`，最后通过 `takePreferredReminder` 给出提醒 |
| `clearDetectionStreaks(ctx)` | 清空当前 runKey 下的各类 streak Map |
| `markReminderInjected(ctx)` | 标记本次 turn 已注入过提醒，防止重复 steer |
| `finishTurn(ctx)` | 快照 `TurnSummary` 并从 states 删除该 key |

注意 `shouldRemind` 会被转为 `threshold`：仅在 true 时才传给 `observeStep`，这样“仅观测模式”仍然产生观测，但不会产出提醒候选集合。

内部还定义了 `integerAtLeast`，当 `remindAfterOccurrences` 不是不小于最小值的整数时抛出 `runawayGuardExtension: ... must be an integer >= N` 错误，属于早期参数校验失败而非运行时静默跳过。

**本节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)

#### state.ts：ShadowState 运行态与 StepView 快照序列

`ShadowState` 保存一次 turn 内的所有长寿命检测数据：

- `secret: Buffer`：`randomBytes(32)` 生成的随机密钥，用于 HMAC，保证 fingerprint 不可猜测。
- `stepIndex`：当前步骤序号，随每次 observe 递增。
- `fingerprintSkippedCount`：因超过预算或深度而跳过指纹化的次数。
- `childStepsProjected`：被展开的子调用数量。
- `reminderAttempted` / `reminderInjected`：分别表示“本 turn 是否尝试过生成提醒”与“提醒是否已被注入”。
- `signalStats`：以信号种类为键的 `MutableSignalStats`，记录 `episodeCount`、`maxOccurrences`、`firstStepIndex`、`lastStepIndex`。
- 五类 streak Map：`detectActionStreaks`、`pollingActionStreaks`、`detectResultStreaks`、`errorFamilyStreaks`、`progressStreaks`（后者的值为 `ProgressStreak`，含 `continuousPolling` 与 `reminderEligible`）。
- `recentActionBatches` 与 `activeAbabKey`：用于 abab 动作循环检测。

关键辅助：

- `runKey(ctx)` 用 `\u0000` 拼接 sessionId 与 turnId，是 run 维度的稳定标识。
- `stateFor(states, ctx)` 实现按 runKey 懒创建。
- `snapshotTurnSummary` 把活跃状态压缩成 `RunawayGuardTurnSummary`，其中 signals 由 `snapshotSignalStats` 浅拷贝。
- `recordMaxOccurrences` 更新对应 signal 的 max 出现次数。

**本节来源**
- [state.ts:1-136](file://packages/agent-modules/runaway-guard/src/state.ts#L1-L136)

#### fingerprint.ts：任务指纹去重

指纹化过程分两步：

1. `stableSerializeWithinBudget(value, maxBytes)`：深度受限（`MAX_SERIALIZE_DEPTH = 32`）、体积受限（默认 `DEFAULT_MAX_FINGERPRINT_BYTES = 16 * 1_024`）的 JSON 式序列化。数组/对象会排序键并检查环引用；字符串长度超限时直接失败，使超大消息不被计入指纹；对象属性数限制为 1024。
2. `fingerprint(secret, value)`：对稳定序列化结果做一次 `hmac-sha256`，再 base64url 编码。

对外 API：

- `fingerprintWithinBudget(secret, value, maxBytes)`：失败时返回 `undefined`，调用方可据此区分“未检测到”和“确实重复”。
- `positiveInteger(value, field)`：非正整数抛错，字段名用于报错信息。

这个设计使得相同结构的业务对象总是得到相同 fingerprint，且越大的 payload 反而越早失败，从而天然抑制内存压力。

**本节来源**
- [fingerprint.ts:1-121](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L121)

#### step-view.ts：Step 投影与信任边界

`projectStep` 是把原始 `PiStepEndHookInput` 转换为纯函数式的 `StepView` 的过程。主要工作包括：

- 基于 `blockedToolCalls` 中的 `permission` 拒绝项，建立 `excludedCallIds`，使其不参与旧检测但仍重置连续轮询。
- 遍历 assistant message 的 toolCall block，构造 `RunawayGuardToolStep`，并按 policy 决定行为：
  - `detect`：既看 action 也看 result。
  - `polling`：侧重 action 重复与进度未变，结果被视为预期进度。
  - `exempt`：完全旁路。
- `projectProgressBestEffort` 与 `appendPollingControl` 生成 `ProgressView[]`，区分 `observation` / `reset` / `interrupt` 三种视图。
- `projectActionKeyBestEffort` 得到 actionKey 并进行指纹化；`projectChildSteps` 支持 PTC 等父工具的子调用折叠。
- 结果侧：对 `detect` 策略的 tool result 做指纹并加入 `detectResultKeys`；对 `isError` 且非预期结果的调用计算错误族 key。

返回值 `StepView` 集中了 `detectActionKeys`、`pollingActionKeys`、`detectResultKeys`、`errorFamilyKeys`、`remindableErrorFamilyKeys` 与 `progress` 视图，供 `observeStep` 统一消费。

**本节来源**
- [step-view.ts:1-200](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L200)

#### signals.ts：中断信号转发与重复检测

`observeStep(view, sinks, remindAfterOccurrences?)` 汇总六个检测通道：

| 通道 | 对应 data | 信号种类 | 说明 |
| --- | --- | --- | --- |
| 精确动作重复 | detectActionKeys | exact_action_repeat | 同一 actionKey 连续出现 |
| 轮询动作重复 | pollingActionKeys | polling_repeat | 仅 polling 模式才计 |
| 精确结果重复 | detectResultKeys | exact_result_repeat | 结果指纹相等 |
| 错误族重复 | errorFamilyKeys | same_error_family | 错误族归类 |
| 进度未变 | progress | unchanged_progress_repeat | progressKey 连续不变 |
| ABAB 循环 | detectActionBatchKey | abab_action_cycle | 批级交替 |

内部 `observeRepeatedKeys(previous, current, ...)` 计算 occurrenceCounts，并在跨越阈值 2 时发出第一次观测，随后在达到 `remindAfterOccurrences` 时加入 `reminderCandidates`。

`observeProgress(current, ...)` 维护 `ProgressStreak`：遇到 `interrupt` 视图时清除 continuous 条目；遇到 `reset` 时清空连续轮询状态；对 `verifiedProgress` 直接把 occurrences 归零并标记已验证；对普通进展按 `continuousPolling` 决定是否跨步继承计数。只有 `view.kind === 'detect'` 时才可能触发 `unchanged_progress_repeat` 的提醒候选；连续轮询中 reminderEligible 的项才会贡献 `polling_repeat` 候选。

`emitObservation(sinks.observer, sinks.ctx, sinks.state, kind, occurrences)` 通过 `options.onSignal` 回调上报，`recordMaxOccurrences` 同步最大值。

**本节来源**
- [signals.ts:1-200](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L200)

#### reminder.ts：用户提醒时机与优先级

`takePreferredReminder(candidates, ctx, state, afterOccurrences)` 依据 `REMINDER_CANDIDATE_PRIORITY` 选择第一个可用候选：

1. `unchanged_progress_repeat`
2. `same_error_family`
3. `exact_action_repeat`
4. `polling_repeat`

一旦选中，就会先设置 `state.reminderAttempted = true`，再返回 `{ content, observation }`。这保证了“同一个 turn 至多一次 steer”，即使多个通道同时命中也只发一个。

`reminderContent` 为不同信号种类生成不同提示文案；`polling_repeat` 走专用分支，使用 `<system-reminder>` 标签包裹，其余带 `[runaway guard]` 前缀的指导语。所有非轮询提醒都追加一段“仅限本轮的临时 runtime reminder，不要保存到 Memory/Skills/Persistent Instruction”的约束性后缀。

`isReminderSignalKind(kind)` 允许下游只做提醒的信号种类收窄判断。

**本节来源**
- [reminder.ts:1-101](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L101)

#### replay.ts：恢复与重放场景的状态处理

`replayRunawayGuardTrajectory(input)` 是完全确定性的离线回放：

- 复用 `createRunawayGuard` 之外的实现细节——它自己建 `newShadowState()`，用 `trustedToolProvenanceMap` 与 `verifiedProgressMap` 而不是 best-effort 版本。
- 逐 step 调用 `projectStep` 与 `observeStep`，把观测全部推入数组。
- 返回 `observations`、`summary` 与经过 `replayMetrics` 计算的统计指标：`toolCallCount`、`providerTokens`、`postSignalStepCount`、`postSignalToolCallCount`、`postSignalProviderTokens` 以及 `firstSignalStepIndex`。
- `assistantMessageTokens` 安全地读取 `usage.totalTokens`。

文档注释明确指出：该方法“从不 steering，也没有持久化副作用”，因此可用于 bench、回溯分析与回归校验。

**本节来源**
- [replay.ts:1-107](file://packages/agent-modules/runaway-guard/src/replay.ts#L1-L107)

#### agent 扩展层装配：runway-guard.ts

`runway-guard.ts` 是“纯模块 × 运行期扩展点”的适配层，导出两组扩展：

- `runawayGuardShadowExtension(options)`：仅观测，不 steer。
- `runawayGuardExtension(options)`：在 turn 内最多一次 steer；绝不拒绝某个 tool 也不终止 turn。

`createRunawayGuardExtension(options, afterOccurrences)` 的工作：

1. 用 `toolPolicies`、`maxFingerprintBytes`、`onSignal`、`remindAfterOccurrences` 调用 `createRunawayGuard`。
2. `before_tool_call`：关闭时清空 streak 与 provenance；开启时从 event.toolCall 解析 `task_output` 的 trusted provenance 并暂存。
3. `on_step_end`：被中止或非启用状态时清空状态；否则调用 `guard.observe(...)`，拿到提醒即 `event.agent.steer(...)` 并把 `markReminderInjected` 置位；任何环节 catch 后 fail open。
4. `turn_end`：调用 `guard.finishTurn(ctx)`，通过 `onTurnSummary` 上报 TurnSummary。

`isEnabledBestEffort(getter)` 对宿主动态开关容错，失败回退为 `false`；`shouldApplyReminder(predicate, ctx)` 同样 try/catch，失败时不应用提醒。`readVerifiedProgressBestEffort` 只在 `message.role === 'assistant'` 且有 toolCall 时调用宿主 reader，失败返回空数组。

可信 provenance 通过 `provenanceFor` / `provenanceKey` 按 session+turn 维度缓存，最后在 turn_end 清理。`trustedTaskOutputProvenance` 只识别 name 为 `task_output` 的工具，source 可以是 `builtin` 或未定义（兼容捕获来源）。

**本节来源**
- [runaway-guard.ts:1-263](file://packages/agent-extension/src/runaway-guard.ts#L1-L263)

### Tool Output Budget

#### tool-output-budget.ts：每 tool call 的输出字节配额与截断

`ToolOutputBudgetExtensionOptions` 描述配额与恢复策略：

| 选项 | 含义 |
| --- | --- |
| `maxInlineBytes` | 默认 inline 上限（字节） |
| `getMaxInlineBytes` | 运行时获取上限，缺失/非法/抛错均保持默认 |
| `fallbackPreviewBytes` | 持久化失败时保留 head/tail 预览字节 |
| `perToolMaxInlineBytes` | per-tool 覆盖 |
| `sensitiveTools` | 敏感 tool 清单 |
| `writeArtifact` | 宿主写入 artifact 的能力 |
| `onArtifactError` | artifact 写入异常回调 |

核心 `afterToolCall` 流程：

1. `canRecoverArtifact(toolContext)` 判断：存在 `parentToolCallId`（PTC 子调用）则跳过；否则要求本 turn 提供了 `read` 工具。这一步把引用安全地限定在“有 read 权限的顶层调用”。
2. 抽取 text block 并拼接为 `text`，按 `originalBytes` 算字节。
3. limit 取 `perTool[toolName]` 或 `readLiveMaxInlineBytes(getMaxInlineBytes, default)`，后者在 getter 抛错或返回无效值时回退默认。
4. 未超限则直接放行。
5. 超限后：用 `boundedSourceReferenceMarkers(textBlocks, Math.min(limit, 4_096))` 保留少量源码引用 marker；其余块组装为 artifactText。
6. 调用 `writeArtifact(artifactInput)`：成功则返回带 externalized receipt 的 content，并将 `{ externalized: true, fallback: false, original_bytes, reference, ...metadata }` 合并到 `details.tool_output_budget`；失败则 `notifyArtifactError`，返回 headTailPreview 加 `[tool output truncated: X bytes; artifact persistence failed]`，并把 details 标记为 `externalized: false, fallback: true`。

`headTailPreview(text, budgetBytes, notice)` 用 UTF-8 安全的 `takeUtf8Start` / `takeUtf8End` 切出 head/tail，正确处理高低代理项。`truncateUtf8` 与 `normalizeReceiptText` 用于把收据中的 source 信息控制在固定字节上限，防止巨大参数再次放大。

对于 web_search，另有 `WEB_SEARCH_CONTENT_INLINE_BYTES`（4 KiB）与 `WebSearchContentBudgetExtensionOptions`，可按页持久化 full content，通过 `input.part` 命名页面。

```mermaid
flowchart TD
    Start(["after_tool_call"]) --> CanArt{"canRecoverArtifact?<br/>无 parentToolCallId 且 turn 含 read"}
    CanArt -->|否| End["返回 undefined"]
    CanArt -->|是| Extract["抽取 text blocks 并算 originalBytes"]
    Extract --> Limit{"originalBytes <= limit?"}
    Limit -->|是| End
    Limit -->|否| Markers["boundedSourceReferenceMarkers(< 4096)"]
    Markers --> Write["writeArtifact(artifactInput)"]
    Write --> WOK{"写入成功?"}
    WOK -->|是| Receipt["替换为 externalized receipt + retained markers + media"]
    WOK -->|否| Fallback["headTailPreview + fallback flag"]
    Receipt --> End
    Fallback --> End
```

**图表来源**
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [tool-output-budget.ts:201-400](file://packages/agent-extension/src/tool-output-budget.ts#L201-L400)

#### output-limit-recovery.ts：长输出分段续读恢复

`outputLimitRecoveryExtension(options)` 通过 `decideOutputLimitRecovery(message, messages, maxRetries)` 决定行为：

| decision.kind | 行为 |
| --- | --- |
| `none` | `continue` |
| `recovered` | 通知 onRecovered 并 `continue` |
| `retry` | 通知 onRetry（含 truncatedToolCall）并 `retry { reason: OUTPUT_LIMIT_RETRY_REASON, prompt }` |
| `exhausted` | 通知 onExhausted 并以 `fail { reason: OUTPUT_LIMIT_EXHAUSTED_REASON }` 结束 |

其设计语义是：**在一次可见回复之前被输出限额截断的 LLM 响应会被丢弃并重试一次**，重试提示鼓励模型“简要推理”。观察者仅报告，不改变决策；即使 observer 抛错也不会影响恢复语义（由 `try/catch` 保护）。

`OUTPUT_LIMIT_RETRY_REASON` 与 `OUTPUT_LIMIT_EXHAUSTED_REASON` 来自 `@mavis/context-manager`，供上层识别重试原因。

**本节来源**
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)

#### terminal-response-recovery.ts：与 system-reminder 的配合

`terminalResponseRecoveryExtension` 解决“工具成功但助手返回空白终端响应”的场景：

- `on_step_end` 记录最近一轮 tool 结果状态：`none` / `success` / `error`。
- `after_llm_call` 判断：
  - stopReason 为 `error` 或 `aborted` 直接 continue。
  - 存在 toolCall 或有可见文本 → 如果处于 `recoveryPending` 且已有可见文本，则通知 onRecovered 并取消 pending。
  - 已是 recoveryPending → attempts++，通知 onFailed，fail 并返回 `terminal_empty`。
  - lastToolBatch 不是 success → continue。
  - 否则首次发起 recovery：attempts=1，recoveryPending=true，返回 retry（reason=`terminal_empty`，prompt 默认“工具已完成但响应为空……”）。

配合 `system-reminder.ts`：`systemReminderExtension` 把 `SystemReminderService.buildReminder` 的结果以 `{ content: text }` 形式的 `<system-reminder>` 块注册到 `pi.registerReminderProvider`；它不写 `AssemblyResult.userPromptPrefix`。`resolveContext` 由宿主提供，返回 `null` 时跳过该 turn 的提醒；服务本身 fail-open（返回 `{ text: undefined }`），扩展只在其显式请求诊断时才填充 `onDiagnostic`。

两者的协同效果是：系统在 turn 开头注入必要上下文提醒，turn 末尾若仍是空响应就进行一次受控重试；两者共同减少“看起来成功实际无内容”的产物。

**本节来源**
- [terminal-response-recovery.ts:1-131](file://packages/agent-extension/src/terminal-response-recovery.ts#L1-L131)
- [system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)

### RunawayGuardSettings：配置解析优先级

`runaway-guard-config.ts` 只有 22 行，但定义了全局开关语义：

- `RunawayGuardSettings` 只含只读的 `enabled`。
- `RunawayGuardOverride` 可选 `enabled`。
- `parseRunawayGuardOverride(raw)`：当 raw 不是 object / null / Array 时返回 `{}`；否则只取 `raw.enabled` 且必须在是 boolean 时才放入结果，否则视为“未提供 override”。
- `resolveRunawayGuardConfig(local, remote)`：取值顺序为 `remote.enabled ?? local.enabled ?? true`。

**关键语义**：“missing/invalid remote values mean no override, not enabled=true”。也就是说，remote 字段不存在或不合法时，不会把原本 `local.enabled === false` 强制翻转为 true；只有 remote 确实提供了一个 boolean 值才生效。最终 `enabled` 默认为 `true`，即未提供任何地方配置时默认开启防护。

**本节来源**
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)

## 依赖关系分析

```mermaid
graph LR
    subgraph "Runaway Guard 核心依赖"
        C["contracts.ts"] --> G["guard.ts"]
        C --> SV["step-view.ts"]
        C --> RY["replay.ts"]
        F["fingerprint.ts"] --> SV
        F --> RY
        ST["state.ts"] --> G
        SV --> SG["signals.ts"]
        SG --> RM["reminder.ts"]
        RV["index.ts"] --> G
        RV --> RY
    end
    subgraph "扩展层依赖"
        RG["runway-guard.ts"] --> RV
        TEOB["tool-output-budget.ts"]
        OLR["output-limit-recovery.ts"]
        TRR["terminal-response-recovery.ts"]
        SR["system-reminder.ts"]
    end
    CFG["runaway-guard-config.ts"] --> RG
```

**图表来源**
- [contracts.ts:1-200](file://packages/agent-modules/runaway-guard/src/contracts.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [step-view.ts:1-200](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L200)
- [signals.ts:1-200](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L200)
- [reminder.ts:1-101](file://packages/agent-modules/runaway-guard/src/reminder.ts#L1-L101)
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)

**本节来源**
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [runaway-guard.ts:1-263](file://packages/agent-extension/src/runaway-guard.ts#L1-L263)
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)

## 性能考虑

以下是可直接从源码推断的性能特征与建议：

| 关注点 | 源码依据 | 建议 |
| --- | --- | --- |
| 指纹大小 | `DEFAULT_MAX_FINGERPRINT_BYTES = 16 * 1_024`、`MAX_SERIALIZE_DEPTH = 32`、对象属性上限 1024 | 大型 tool result 会被提前放弃指纹化并计入 `projectionSkippedCount`，因此无需担心无限膨胀 |
| 字符串长度 | 单个 string 超过 `DEFAULT_MAX_FINGERPRINT_BYTES` 直接失败 | 大段文本不会进入指纹流 |
| 每 turn 内存 | `states` 在 `finishTurn` 时按 runKey delete | 每个 turn 结束后释放 |
| per-tool 策略 | `policies = new Map(Object.entries(...))`，初始化 O(n) | 策略表规模很小，开销可忽略 |
| 实时上限查询 | `readLiveMaxInlineBytes` 每次调 `getMaxInlineBytes` | 若宿主代价高，应在外层做轻量缓存 |
| 输出截断 I/O | 超时分支仍等待 `writeArtifact` promise | 宿主的 `writeArtifact` 应尽快落盘以避免阻塞 turn 收尾 |
| 重试开销 | `maxRetries` 传入 `decideOutputLimitRecovery` | 合理设置最大重试，避免无限重试消耗 token |
| 恢复状态 | `terminalResponseRecoveryExtension` 用 Map 存每 turn 状态，turn_end 删 | 状态随 turn 释放 |

[本节为通用性能指导，不直接分析具体源码片段，故不提供 section sources]

## 故障排查指南

### 长时间运行的工具被误杀

**症状**：正常耗时较长的工具或批量操作被反复“阻止”或被提示告警。

**原因与定位**：
- 可能是 `remindAfterOccurrences` 过小（最小为 3）。检查传入 `RunawayGuardOptions.remindAfterOccurrences` 的值。
- 可能是 tool 策略将动作视为 `detect` 而非 `polling`，导致同一 action 频繁命中 `exact_action_repeat`。可通过 `toolPolicies[tool].kind = 'polling'` 切换。
- 查看 TurnSummary 中各信号的 `maxOccurrences` 与 `episodeCount`，通过 `onSignal` 观察 `stepIndex` 定位哪一步。
- 若是 `task_output` 这类“后台任务轮询”，应配合 `RunawayGuardPollingProgressControl.mode = 'continuous'`，让轮询连续性被正确建模。

**缓解**：为需要长耗时的工具单独配置 `projectProgress` 表达有意义的 progressKey，使 `unchanged_progress_repeat` 不再成立；或通过 `readVerifiedProgress` 注入已确认的完成事实。

### 输出截断导致下游 tool 失败

**症状**：tool result 被替换为 receipt，下游无法读到完整内容，搜索或引用工具报错。

**排查要点**：
- 检查 `details.tool_output_budget.externalized` 是否为 true，以及 `reference` 是否可被 `read(path, offset, limit)` 打开。
- 若 `externalized: false` 且 `fallback: true`，说明 `writeArtifact` 抛错，此时模型上下文里只有 head/tail 预览。
- 确认本 turn 启用了 `read` 工具，因为 `canRecoverArtifact` 要求其存在，否则输出不会被外部化——未被外部化时原内容仍在上下文中，可能导致其他溢出问题。
- 检查 `getMaxInlineBytes` 的返回值是否意外变小；非法返回值会被降级回默认 `maxInlineBytes`。
- 注意 `sensitiveTools` 名单会影响是否标记敏感 artifact；敏感工具名需与 host 侧一致。
- `WEB_SEARCH_CONTENT_INLINE_BYTES`（4 KiB）用于分页内容的头尾保留，若搜索结果页很多，应确保后端按 `part`（如 `result-01`）持久化每一页。

**缓解**：修复 `writeArtifact` 失败路径；适当提高 `maxInlineBytes` / `perToolMaxInlineBytes`；必要时针对工具单独提升配额。

### runaway guard disabled 时的风险提示

**风险**：当 `enabled` 为 false 时：

- `runaway-guard` 扩展在 `isEnabledBestEffort` 返回 false 后会调用 `clearDetectionStreaks` 与 `clearTrustedToolProvenance`，整个 turn 不做检测也不 steer。
- 这意味着：异常高频输出、无限动作重复、错误族重复都不会产生任何提示；TurnSummary 也不会生成。
- 若远程配置缺失/非法，`resolveRunawayGuardConfig` 不会把它解释为 “enabled = true”，本地 false 会真正生效。

**缓解**：

- 部署时必须保证 `parseRunawayGuardOverride(remote).enabled` 与 `parseRunawayGuardOverride(local).enabled` 之一为 true，否则防护失效。
- 通过 `onTurnSummary` 监听 summary，一旦出现大量 skipped 或信号 episodeCount > 0，即代表保护曾被触发或接近触发。
- 对需要监控但不应干预的场景，改用 `runawayGuardShadowExtension`（仅观测，不 steer）。

**本节来源**
- [runaway-guard.ts:201-263](file://packages/agent-extension/src/runaway-guard.ts#L201-L263)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [tool-output-budget.ts:201-400](file://packages/agent-extension/src/tool-output-budget.ts#L201-L400)
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)

## 结论

Runaway Guard 与 Tool Output Budget 构成 MiniMax Code 在“行为收敛”和“上下文容量”两条线上互补的保护体系：

- Runaway Guard 通过 `createRunawayGuard` 提供无副作用的 `StepView` 投影 + HMAC 指纹 + streak 累计检测，再通过 `runwayGuard.ts` 的扩展封装把 `steer` 注入到 turn 生命周期中；`replay.ts` 保证同样的确定性规则可以离线重放，便于 benchmark 与回归。
- Tool Output Budget 在 tool result 层面控制文本字节，把超大输出转到 artifact 并提供可恢复的引用回执；`output-limit-recovery` 与 `terminal-response-recovery` 分别在“LLM 响应被截断”和“终端响应为空”两处做恢复与失败兜底，`system-reminder` 则在 turn 起始补充必要上下文。
- `RunawayGuardSettings.enabled` 通过 `parseRunawayGuardOverride` + `resolveRunawayGuardConfig` 给出明确的远程优先语义：缺失不等于 true，本地值为 false 时默认不启用防护。

排错重点在于三类：误杀长耗时工具、artifact 不可恢复导致下游失败、以及防护 disabled 带来的静默风险。上述排查清单均可通过对应的源码路径逐一验证。

[本节为总结性陈述，不直接分析具体源码文件，故不提供 section sources]