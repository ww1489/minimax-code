# Agent 横向能力模块（agent-modules）

<cite>
**本文档引用的文件**   
- [background-task/index.ts](file://packages/agent-modules/background-task/src/index.ts)
- [background-task/types.ts](file://packages/agent-modules/background-task/src/types.ts)
- [background-task/manager.ts](file://packages/agent-modules/background-task/src/manager.js)
- [background-task/status.ts](file://packages/agent-modules/background-task/src/status.js)
- [background-task/in-memory-store.ts](file://packages/agent-modules/background-task/src/in-memory-store.ts)
- [background-task/in-memory-output-store.ts](file://packages/agent-modules/background-task/src/in-memory-output-store.ts)
- [context-manager/index.ts](file://packages/agent-modules/context-manager/src/index.ts)
- [context-manager/manager.ts](file://packages/agent-modules/context-manager/src/manager.js)
- [context-manager/settings.ts](file://packages/agent-modules/context-manager/src/settings.js)
- [context-manager/provider-budget.ts](file://packages/agent-modules/context-manager/src/provider-budget.js)
- [context-manager/output-limit.ts](file://packages/agent-modules/context-manager/src/output-limit.js)
- [conversation-contract/index.ts](file://packages/agent-modules/conversation-contract/src/index.ts)
- [conversation-contract/process-local.ts](file://packages/agent-modules/conversation-contract/src/process-local.js)
- [cron/index.ts](file://packages/agent-modules/cron/src/index.ts)
- [cron/registry.ts](file://packages/agent-modules/cron/src/registry.ts)
- [cron/executor.ts](file://packages/agent-modules/cron/src/executor.js)
- [cron/host-utils.ts](file://packages/agent-modules/cron/src/host-utils.js)
- [goal/index.ts](file://packages/agent-modules/goal/src/index.ts)
- [goal/types.ts](file://packages/agent-modules/goal/src/types.js)
- [goal/store-port.ts](file://packages/agent-modules/goal/src/store-port.js)
- [goal/continuation.ts](file://packages/agent-modules/goal/src/continuation.js)
- [goal/tool-defs.ts](file://packages/agent-modules/goal/src/tool-defs.js)
- [goal/tool-impls.ts](file://packages/agent-modules/goal/src/tool-impls.js)
- [goal/verification/subagent.ts](file://packages/agent-modules/goal/src/verification/subagent.js)
- [goal/verification/evaluator-adapter.ts](file://packages/agent-modules/goal/src/verification/evaluator-adapter.js)
- [mcp/index.ts](file://packages/agent-modules/mcp/src/index.ts)
- [mcp/runtime/connection-pool.ts](file://packages/agent-modules/mcp/src/runtime/connection-pool.js)
- [mcp/runtime/auth.ts](file://packages/agent-modules/mcp/src/runtime/auth.js)
- [mcp/runtime/transport/factory.ts](file://packages/agent-modules/mcp/src/runtime/transport/factory.js)
- [mcp/runtime/tool-name.ts](file://packages/agent-modules/mcp/src/runtime/tool-name.js)
- [permission/index.ts](file://packages/agent-modules/permission/src/index.ts)
- [permission/permission-core.ts](file://packages/agent-modules/permission/src/permission-core.js)
- [permission/host-utils.ts](file://packages/agent-modules/permission/src/host-utils.js)
- [plugin-hooks/index.ts](file://packages/agent-modules/plugin-hooks/src/index.ts)
- [plugin-hooks/coordinator.ts](file://packages/agent-modules/plugin-hooks/src/coordinator.js)
- [plugin-hooks/runner.ts](file://packages/agent-modules/plugin-hooks/src/runner.js)
- [plugin-hooks/parser.ts](file://packages/agent-modules/plugin-hooks/src/parser.js)
- [runaway-guard/index.ts](file://packages/agent-modules/runaway-guard/src/index.ts)
- [runaway-guard/guard.ts](file://packages/agent-modules/runaway-guard/src/guard.js)
- [runaway-guard/contracts.ts](file://packages/agent-modules/runaway-guard/src/contracts.js)
- [session-report/index.ts](file://packages/agent-modules/session-report/src/index.ts)
- [session-report/llm-call-report-store.ts](file://packages/agent-modules/session-report/src/llm-call-report-store.js)
- [session-report/session-report-service.ts](file://packages/agent-modules/session-report/src/session-report-service.js)
- [skills/index.ts](file://packages/agent-modules/skills/src/index.ts)
- [skills/registry.ts](file://packages/agent-modules/skills/src/registry.js)
- [system-reminder/index.ts](file://packages/agent-modules/system-reminder/src/index.ts)
- [system-reminder/service.ts](file://packages/agent-modules/system-reminder/src/service.js)
- [system-reminder/providers.ts](file://packages/agent-modules/system-reminder/src/providers.js)
- [agent-extension/index.ts](file://packages/agent-extension/src/index.ts)
- [agent-extension/context-manager.ts](file://packages/agent-extension/src/context-manager.ts)
- [agent-extension/permission.ts](file://packages/agent-extension/src/permission.ts)
- [agent-extension/skills.ts](file://packages/agent-extension/src/skills.ts)
- [agent-extension/system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)
- [agent-extension/session-report.ts](file://packages/agent-extension/src/session-report.ts)
- [agent-extension/runaway-guard.ts](file://packages/agent-extension/src/runaway-guard.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构总览](#项目结构总览)
3. [核心组件一览](#核心组件一览)
4. [架构总览：模块如何被 agent-extension 与 agent-core 组合挂载](#架构总览模块如何被-agent-extension-与-agent-core-组合挂载)
5. [逐个模块详解](#逐个模块详解)
   - [background-task：后台任务领域模型与队列契约](#background-task后台任务领域模型与队列契约)
   - [context-manager：上下文窗口与记忆切片](#context-manager上下文窗口与记忆切片)
   - [conversation-contract：会话契约](#conversation-contract会话契约)
   - [cron：计划任务调度](#cron计划任务调度)
   - [goal / thread-goal：目标拆解与编排](#goal--thread-goal目标拆解与编排)
   - [mcp：MCP 工具发现与调用](#mcpmcp-工具发现与调用)
   - [permission：权限网关](#permission权限网关)
   - [plugin-hooks：插件钩子扩展点](#plugin-hooks插件钩子扩展点)
   - [runaway-guard：超时与输出限额保护](#runaway-guard超时与输出限额保护)
   - [session-report：会话报告](#session-report会话报告)
   - [skills：技能目录与管理](#skills技能目录与管理)
   - [system-reminder：周期性提醒](#system-reminder周期性提醒)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量：并发、内存与可观测性](#性能考量并发内存与可观测性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

---

## 引言

`@mavis/agent-modules` 是 MiniMax Code 代理体系中的**横切能力层**。它把与具体运行环境无关的公共抽象抽取为独立包，供 `@mavis/agent-runtime`、`@mavis/local-runtime`、`@mavis/tui` 等多个上层运行时复用。其设计原则可以概括为三条：

1. **IO 隔离**：大多数模块（`background-task`、`goal`、`conversation-contract`、`system-reminder`）声明“自包含且不直接访问持久化”，通过 Host Port、回调或注入参数换取数据。这样同一份逻辑可以同时跑在桌面进程、云端沙箱与测试容器中。
2. **SPI 装配**：业务行为定义在 agent-modules 中，`@mavis/agent-extension` 只负责把实现装配成 agent-runtime 的 `AgentExtension`，不构造引擎实例、不选择宿主配置。
3. **状态所有权分离**：`goal` 明确区分 MODEL（通过 `update_goal` 提议）、USER（通过 `/goal/*` REST 表面转换状态）、SYSTEM（按会计预算自动降级），只有 HOST 才拥有最终的状态落地权。

本文逐一说明每个模块的职责、对外接口、配置项与典型用法，并给出 goal 编排与 cron 调度的最小配置示例，最后讨论并发限制、内存占用以及可观测性接入点。

---

## 项目结构总览

agent-modules 内部采用“按能力分目录”的组织方式，每个子目录是一个独立的 npm package（由各自的 `package.json` 声明），并通过各自根下的 `index.ts` 导出稳定的公开面。与这些包协作的主要外部角色包括：

```mermaid
graph TB
    subgraph "运行时装配层"
        EXT["agent-extension<br/>AgentExtension SPI 适配"]
    end

    subgraph "agent-modules 横向能力层"
        BG["background-task"]
        CM["context-manager"]
        CC["conversation-contract"]
        CR["cron"]
        GOAL["goal"]
        MCP["mcp"]
        PERM["permission"]
        PH["plugin-hooks"]
        RG["runaway-guard"]
        SR["session-report"]
        SK["skills"]
        SM["system-reminder"]
    end

    subgraph "上层运行时"
        RT["agent-runtime / local-runtime"]
        TUI["tui"]
        PROTO["protocol / shared 类型"]
    end

    EXT --> CM
    EXT --> PERM
    EXT --> SK
    EXT --> SM
    EXT --> SR
    EXT --> RG

    BG --> RT
    CR --> RT
    GOAL --> RT
    MCP --> RT
    PH --> RT
    SR --> RT

    CC --> PROTO
    SK --> PROTO
```

**图示来源**
- [agent-extension/index.ts:1-110](file://packages/agent-extension/src/index.ts#L1-L110)
- [context-manager/index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [cron/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [goal/index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)

各模块之间的横向耦合度很低：除 `cron` 与 `background-task` 同属“异步执行”范畴、`session-report` 消费 agent-runtime 的 LLM 事件外，其余模块之间几乎不存在直接 import 关系。它们共同消费的“运行时抽象”来自 `agent-runtime` 的 Extension API（`ExtensionAPI`、`TurnAssemblyCtx`、`BeforeToolCallHandler`、`StepEndHandler`）。

**章节来源**
- [agent-extension/index.ts:1-110](file://packages/agent-extension/src/index.ts#L1-L110)

---

## 核心组件一览

下表汇总每个模块的**职责、核心导出、主要配置项与挂载位置**。

| 模块 | 职责 | 核心导出 | 关键配置项 | 挂载位置 |
| --- | --- | --- | --- | --- |
| background-task | 后台任务领域模型、生命周期、状态机与内存实现 | `DefaultBackgroundTaskManager`、`InMemoryTaskStore`、`InMemoryTaskOutputStore` | `BackgroundTaskManagerOptions`、`InMemoryTaskStoreOptions`、`InMemoryTaskOutputStoreOptions` | local-runtime 自行持有；无 extension 包装 |
| context-manager | 每次 LLM 调用前压缩历史，保持上下文窗口不超过阈值 | `ContextManager`、`decideOutputLimitRecovery`、各类 token 估算器 | `ContextManagerSettings`、`SegmentCompactionTokenBudget` | `contextManagerExtension(manager, observer)` |
| conversation-contract | 会话实体、创建输入、查询选项等契约类型 | `ConversationSessionCreateInput`、`ConversationSessionListOptions`、会话标题归一化工具 | 无运行期配置，仅类型 | 纯类型契约，被 protocol/shared 消费 |
| cron | 定时任务注册、扫描磁盘恢复、执行排程、主动时段控制 | `CronRegistry`、`BusyQueue`、`configureCronHost` | `CronRegistryOptions`、`CronRegistryStartOptions` | `CronRegistry.start()` 在宿主启动时调用 |
| goal | 线程目标（Thread Goal）的状态机、预算、验证与工具定义 | `CreateGoalTool`、`UpdateGoalTool`、`GetGoalTool`、渲染函数 | `ThreadGoalCreateInput`、`ThreadGoalBudgetLimits`、`ThreadGoalStore` | 由 local-runtime 绑定到 SQL 存储后作为工具暴露 |
| mcp | MCP 服务连接池、认证、工具名登记与传输工厂 | `McpConnectionPool`、`createTransport`、`buildProcessEnv` | `McpConnectionPoolOptions`、`HttpTransportConfig`、`StdioTransportConfig` | 由 tools/mcp-disclosure 侧消费 |
| permission | 工具调用前允许/拒绝/询问决策的确定性与云分流策略 | `PermissionEngine` 系列 reducer、`modeToAskPolicy`、`shouldUseCloudClassify` | `PermissionMode`、`PermissionRule`、`CommandIntent` | `permissionExtension(decide, options)` |
| plugin-hooks | 插件钩子的会话激活、空闲结束围栏、命令执行协调 | `PluginHookCoordinator`、`PluginHookRunner`、`parsePluginHookDocuments` | `PluginHookCoordinatorOptions`、`PluginHookSessionEndFence` | 由 run/turn 管线根据声明式文档动态装配 |
| runaway-guard | 检测重复/收敛的受限信号并注入提示，防无限循环 | `createRunawayGuard`、`replayRunawayGuardTrajectory` | `RunawayGuardOptions`、`RunawayGuardToolPolicy` | `runawayGuardExtension(options)` / `runawayGuardShadowExtension` |
| session-report | 捕获 LLM 调用的非消息环境用于审计回溯 | `SessionLlmCallReportCapability`、`LlmCallReportStore` | 无 | `sessionReportExtension(reports)` |
| skills | 技能目录读取、扫描、快照与目录文本渲染 | `SkillRegistry`、`renderAvailableSkillsCatalog`、`createSkillRegistry` | `SkillRenderOptions`、`SkillRegistryWatchOptions` | `skillsExtension({ registry, renderOptions, matcher })` |
| system-reminder | 责任链模式组装 `<system-reminder>` 块，定期推送背景提示 | `SystemReminderService`、`SystemReminderRegistry`、`createDefaultRegistry` | `ReminderPolicyEntry`、`ReminderPolicyFrequency` | `systemReminderExtension({ service, resolveContext })` |

**章节来源**
- [background-task/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [context-manager/index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [cron/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [goal/index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)
- [plugin-hooks/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)
- [session-report/index.ts:1-3](file://packages/agent-modules/session-report/src/index.ts#L1-L3)
- [skills/index.ts:1-24](file://packages/agent-modules/skills/src/index.ts#L1-L24)
- [system-reminder/index.ts:1-178](file://packages/agent-modules/system-reminder/src/index.ts#L1-L178)

---

## 架构总览：模块如何被 agent-extension 与 agent-core 组合挂载

`@mavis/agent-extension` 是唯一承担“领域模块 → agent-runtime SPI”映射职责的包。它遵循设计文档 §4.3 表规定的装配约定，自身不构建引擎实例，也不决定 host profile。下图展示了这种分层装配关系。

```mermaid
sequenceDiagram
    participant Host as "宿主进程(local-runtime)"
    participant Ext as "agent-extension"
    participant SPI as "@mavis/agent-runtime"
    participant Mod as "agent-modules 具体实现"

    Host->>Ext: 导入 createAgentRuntime / extension 工厂
    Ext->>Mod: 传入 manager / registry / service 等实现实例
    Ext->>SPI: pi.on('before_llm_call') / before_tool_call
    SPI->>Ext: TurnAssemblyCtx 进入
    Ext->>Mod: 调用 manager.beforeLlmCall(input)
    Mod-->>Ext: PiBeforeLlmCallHookDecision
    Ext-->>SPI: decision / rewrittenInput

    Note over Mod,SPI: 以 permission、context-manager、skills、system-reminder为例<br/>均由 extension 桥接，宿主保留状态所有权
```

**图示来源**
- [agent-extension/context-manager.ts:1-134](file://packages/agent-extension/src/context-manager.ts#L1-L134)
- [agent-extension/permission.ts:1-178](file://packages/agent-extension/src/permission.ts#L1-L178)
- [agent-extension/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)

其中值得注意的两点：

- **extension 是“无状态工厂”**：`context-manager` 明确说明该适配器不创建锁、不读设置，所有状态都放在 Host 侧的 `Map<sessionId, ...>` 中，符合 §4.4 FAQ Q6 的边界要求。
- **失败开放（fail-open）**：多数 extension 对观察者错误做 swallow 处理，保证一次上报失败不会替换掉一个成功的 manager 结果；`session-report-extension` 捕获写入异常后再走 `reportFailure` 回调，且双重 catch 保证既不中断 provider call 也不中断诊断上报。

### 插件钩子扩展点与自定义逻辑接入

插件钩子不是通过 extension SPI 注册的，而是通过**声明式文档 + 解析器 + 协调器**的方式在 turn 启动时动态装配。`plugin-hooks` 提供：

- `parsePluginHookDocuments`：解析插件描述中的钩子声明，返回 `PluginHookModulesDeclaration`。
- `isSafePluginHookMatcher`：校验匹配条件是否安全。
- `PluginHookRunner`：按声明顺序执行处理器，合并返回的决策与上下文。
- `PluginHookCoordinator`：管理会话级生命周期、空闲关闭围栏、订阅者与子代理关联。

自定义逻辑通过向 coordinator 注册 `PluginHookCommandHandler` 并在 `PluginHookDecision` 中返回 `allow`、`deny` 或 `ask` 来介入，也可以返回 `ToolPermissionResolution` 改变某次工具调用的许可结果。`coordinator.setSessionEndFence(...)` 让宿主要在会话释放前完成清理；`coordinator.bindSessionOwnershipClaim` / `rollbackSessionOwnershipClaim` 配合 CAS 保证只有当前所有者能提交变更。

**章节来源**
- [plugin-hooks/coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [plugin-hooks/runner.ts:1-150](file://packages/agent-modules/plugin-hooks/src/runner.js#L1-L150)
- [plugin-hooks/parser.ts:1-100](file://packages/agent-modules/plugin-hooks/src/parser.js#L1-L100)

---

## 逐个模块详解

### background-task：后台任务领域模型与队列契约

`@mavis/background-task` 设计上**完全不依赖 IO**，仅提供跨运行时统一的任务词汇、生命周期契约、状态辅助函数，以及用于测试和适配器的轻量内存实现。真正的 TaskStore、TaskOutputStore、TaskRunner 由各 cloud/desktop 运行时自行提供。

#### 核心数据结构

- `BackgroundTaskKind = 'bash' | 'subagent' | 'workflow' | 'custom'` 标记任务来源。
- `BackgroundTaskStatus` 覆盖 `queued` → `running` → (`stopping` → `succeeded` / `failed` / `canceled`) / `lost` 的生命周期。
- `TaskLifecycleEvent` 以 `created` / `started` / `output_updated` / `stop_requested` / `status_changed` / `completed` 六种事件描述流转。
- `TaskOutputChunk` 支持按 `stdout` / `stderr` / `transcript` / `final_result` 四类流分段产出，`offset` + `limitBytes` 支持断点续拉。

#### 对外接口

| 名称 | 作用 |
| --- | --- |
| `DefaultBackgroundTaskManager` | 维护 Runner 注册表、入队、状态机推进、事件追加与未交付过滤 |
| `InMemoryTaskStore` | 基于 Map 的内存 TaskStore 实现，含 `undeliveredOnly` 语义 |
| `InMemoryTaskOutputStore` | 内存 TaskOutputStore 实现 |
| `canTransitionTaskStatus` / `isActiveTaskStatus` / `isTerminalTaskStatus` | 状态转移合法性判定 |
| `createBackgroundTaskId` / `createTaskLifecycleEventId` | 稳定 ID 生成 |

#### 用户停止级联

`TaskQuery.undeliveredOnly` 字段明确表达“只返回尚未投递完成的任务”这一语义。当用户在 UI 上点击取消时，`stop` 请求会触发任务状态进入 `stopping`，随后 `checkLiveness` 或 Runner 的 stop 回调将其推至 `canceled`，最终产出一条 `completed` 事件并进入已归档列表。`TaskError.code` 与 `details` 字段允许上层区分“任务未找到”、“状态非法迁移”、“Runner 不存在”三类错误。

```mermaid
stateDiagram-v2
    [*] --> queued : StartTaskRequest
    queued --> running : Runner.start()
    running --> stopping : stop(requested by user)
    stopping --> succeeded : completion
    stopping --> canceled : cancel
    running --> failed : error
    running --> lost : liveness lost
    succeeded --> [*]
    canceled --> [*]
    failed --> [*]
    lost --> [*]
```

**图示来源**
- [background-task/types.ts:1-200](file://packages/agent-modules/background-task/src/types.ts#L1-L200)
- [background-task/status.ts:1-120](file://packages/agent-modules/background-task/src/status.js#L1-L120)

#### 典型用法

```text
// 伪代码示意，实际实现位于 background-task 包内
const manager = new DefaultBackgroundTaskManager({
  store: new InMemoryTaskStore(),
  outputStore: new InMemoryTaskOutputStore(),
});
await manager.startTask({
  kind: 'bash',
  ownerSessionId,
  description,
  input,
});
// 轮询未交付任务并更新状态
```

**章节来源**
- [background-task/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)
- [background-task/types.ts:1-200](file://packages/agent-modules/background-task/src/types.ts#L1-L200)

---

### context-manager：上下文窗口与记忆切片

`context-manager` 解决的核心问题是：**LLM 对话历史会随轮数增长而超出模型上下文窗口**，必须在每次 LLM 调用前做一次有预算约束的“压缩”。

#### 关键组件

| 名称 | 职责 |
| --- | --- |
| `ContextManager` | 维护每会话的压缩状态、令牌计数、压缩决策 |
| `computeCompactionTriggerAt` | 计算触发压缩的令牌阈值（来源于 `settings.ts` 中的默认设置） |
| `countProjectedReplayMessages` | 计算重放消息投影的预估条数 |
| `resolveSegmentCompactionBudget` / `resolveDynamicMaxTokens` | 按 provider 与片段粒度拆分预算 |
| `BpeTokenEstimator` / `createDefaultTokenEstimator` | BPE 估算与默认估算器工厂 |
| `countMessagesWithVisualPricing` | 带视觉定价的消息 token 计数 |
| `estimatePreparedContextUsage` / `readContextWindowTokens` | 已准备上下文的 token 使用估算 |
| `decideOutputLimitRecovery` | 输出超限后的恢复决策 |
| `acquireImageDecode` / `imageDecodeLimits` | 图片解码配额与租约控制 |
| `boundRequestMedia` / `selectRequestImages` | 请求媒体预算内的图片选择与编码 |

#### 对外配置项

`ContextManagerSettings` 控制压缩触发点，`SegmentCompactionTokenBudget`、`SegmentForegroundBudget`、`SegmentRebuildShares` 控制片段维度预算，`ProviderBudget` 系列函数则针对特定 provider 给出差异化预算上限。`DEFAULT_CONTEXT_MANAGER_SETTINGS` 提供开箱即用的默认值，`isValidCompactionTriggerSetting` 负责校验。

#### 与 agent-extension 的集成

`contextManagerExtension` 通过 `pi.on('before_llm_call')` 挂接 `manager.beforeLlmCall`，返回 `PiBeforeLlmCallHookDecision`：`replaceMessages` 映射到压缩替换，`continue` / `skip` 表示无需压缩。可选的 `ContextManagerExtensionObserver` 提供 `onDecision`、`onError`、`onHistoryChanged` 三个钩子，允许宿主广播 compaction.started/completed/failed 指标。

```mermaid
flowchart TD
    Start(["LLM 调用前"]) --> Eval["评估是否需要压缩"]
    Eval --> Need{"需要?"}
    Need -- 否 --> Skip["return continue/skip"]
    Need -- 是 --> Budget["计算片段预算与最大 token"]
    Budget --> Compress["执行压缩/重排序/摘要"]
    Compress --> Replace["return replaceMessages"]
    Replace --> End(["注入新历史"])
    Skip --> End
```

**图示来源**
- [context-manager/index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [context-manager/settings.ts:1-100](file://packages/agent-modules/context-manager/src/settings.js#L1-L100)

**章节来源**
- [context-manager/index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [agent-extension/context-manager.ts:1-134](file://packages/agent-extension/src/context-manager.ts#L1-L134)

---

### conversation-contract：会话契约

`conversation-contract` 是纯粹的**类型契约层**，定义了会话实体的完整形态，避免宿主与后端之间散落的类型漂移。

#### 关键类型

- `ConversationSource`：会话来源枚举，包括 `api`、`cron`、`task`、`background-task`、`team`、`thread-goal`、`questionnaire`、`communication`、`code_review`、`greeting`、`miniapp` 以及 `channel:wechat/feishu/telegram` 等 IM 渠道。
- `ConversationSessionKind`：`conversation` / `task` / `peek` / `channel` / `cron` / `unknown`。
- `ConversationSessionStatus`：`idle` / `started` / `error` / `aborted` / `interrupted`。
- `ConversationSession`：会话主记录，包含 `sessionId`、`agentName`、`workspaceDir`、`runtime`、`sessionType`（root/branch）、`title`、`parentSessionId`、`visibility`、`purpose`、`effectiveModel`、`scratchpadPath`、`sideChat`、`createdBySessionId` 等字段。
- `ConversationSessionCreateInput`：创建入参，支持显式指定 `effectiveModel`、`taskModelSelection`、`runLocationRequest`、`pluginAgentDefinition`、`origin` 等。
- `ConversationSessionListOptions`：查询过滤，可按 `agentName`、`originCronId`、`parentSessionId`、`includeHidden`、`includePurposePrefix`、`search`、分页游标等过滤。
- `ConversationModelThinkingSelection` 与 `ConversationModelThinkingBudgets`：用户选择的思考级别及其四档预算（minimal / low / medium / high）。
- `ConversationRunLocation` / `ConversationRunLocationRequest`：worktree 选择的位置，mode 取 `current` / `new-worktree` / `existing-worktree`，前者用于已有工作区，后两者让宿主在 workspace 下原子地创建或附加 worktree。
- `TRUSTED_LEGACY_IM_ROOT_PURPOSE_MARKER`：`'[mavis:trusted-legacy-im-root]'`，一个只写一次的标志，用来识别被采纳 IM 凭证路由的受信任旧根。
- `normalizeConversationSessionTitle`：归一化标题，去除多余空白并截断到 `SESSION_TITLE_MAX_UNICODE_LENGTH = 50`。

#### 典型用法

`processLocal` 暴露本地会话流程的实现入口；上游 `local-runtime` 的 sessions 目录按这套契约读写数据库。

**章节来源**
- [conversation-contract/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)
- [conversation-contract/process-local.ts:1-120](file://packages/agent-modules/conversation-contract/src/process-local.js#L1-L120)

---

### cron：计划任务调度

`cron` 是从 daemon 中提取出的计划任务编排子系统，宿主只需在启动时一次性调用 `configureCronHost(...)` 注入 `CronStorePort`、`SessionLifecyclePort`、`AgentSpawnerPort`，以及可选的 `ChannelDeliveryPort` / `MessageQueuePort`。

#### 核心导出

| 名称 | 职责 |
| --- | --- |
| `CronRegistry` | 任务注册、磁盘扫描恢复、启停、下次触发时间计算 |
| `CronExecutor` | 单次任务执行与结果回填 |
| `BusyQueue` | 带 TTL 的排队器，防止同一 trigger 短时间内重复执行 |
| `getCurrentTime` / `parseTime` / `timeToMinutes` / `isWithinActiveHours` | 时间与主动时段计算 |
| `cleanupRetiredCronTasks` | 回收退休任务的持久化清理 |
| `configureCronHost` / `getMetricsReporter` / `resetCronHostForTesting` | 宿主注入与测试重置 |

#### 主要配置项

- `CronRegistryOptions.unrefTimers`：短时嵌入式宿主设为 true 以允许进程在一批请求结束后退出；长期守护进程保持默认 false。
- `CronRegistryStartOptions.restoredTaskExecution`：磁盘恢复的任务是否立即执行——`enabled` 即正常执行，`quarantined` 则仅注册供检查与后续用户修改，不立即执行。
- `SchedulingPort.assertSchedulable(config)` 用于校验表达式合法。

#### 状态与配置对象

`types.ts` 暴露 `CronConfig`、`CronFrontmatter`、`SessionConfig`、`ActiveHoursConfig`、`DeliveryConfig`、`CronExecutionStatus`、`CronTaskState`、`CronTaskResponse`，并提供 `normalizeSessionConfig`、`resolveReportToRoot` 两个归一化工具，以及一系列 Zod Schema（`CronConfigSchema`、`CronFrontmatterSchema`、`DeliveryConfigSchema`、`ActiveHoursSchema`、`SessionConfigSchema`、`StoredSessionConfigSchema`）用于前端展示与校验。

#### 最少配置与代码示例（示意）

```text
// 宿主启动时的最少装配示意
configureCronHost({
  scheduler: hostSchedulerPort,
  store: hostCronStore,
  sessionLifecycle: hostSessionLifecyclePort,
  agentSpawner: hostAgentSpawnerPort,
});

const registry = new CronRegistry(executor, eventBus, {
  unrefTimers: false, // 守护进程保持常驻
});
await registry.start({ restoredTaskExecution: 'enabled' });

// 后续通过 store / REST 注册任务，调度器自动按表达式触发
```

```mermaid
sequenceDiagram
    participant Store as "CronStorePort"
    participant Reg as "CronRegistry"
    participant Sch as "CronSchedulerPort"
    participant Exec as "CronExecutor"
    participant Bus as "CronEventBusPort"

    Store-->>Reg: listAll() 返回所有配置
    Reg->>Reg: 组装 CronTaskState
    Reg->>Sch: createJob(config, {unref}, onTick)
    Sch-->>Reg: job with nextRun()
    loop 调度到达
      Reg->>Exec: execute(task)
      Exec-->>Reg: ExecuteResult
      Reg->>Store: 写入 lastRun / lastResult / nextRun
      Reg->>Bus: 分发触发事件
    end
```

**图示来源**
- [cron/registry.ts:1-120](file://packages/agent-modules/cron/src/registry.ts#L1-L120)
- [cron/host-utils.ts:1-120](file://packages/agent-modules/cron/src/host-utils.js#L1-L120)

**章节来源**
- [cron/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [cron/registry.ts:1-120](file://packages/agent-modules/cron/src/registry.ts#L1-L120)

---

### goal / thread-goal：目标拆解与编排

`@mavis/goal` 提供的是 codex 风格的 **Thread Goal** 原语：它是一个在每个会话内唯一的、跨轮次存活的目标。模块刻意不复制旧的 GoalEngine v2 的 producer/verifier 双 agent 形状，而是聚焦状态机、验证端口与面向 LLM 的工具定义。

#### 状态模型

`THREAD_GOAL_STATUSES` 为 `active` / `paused` / `blocked` / `complete` / `budget_limited` / `usage_limited`；`TERMINAL_STATUSES` 标识终态。状态原因来自 `THREAD_GOAL_STATUS_REASONS`，涵盖 `complete(worker_proposal)`、`complete(verifier_met)`、`complete(user_requested)`、`paused(user_requested)`、`paused(message_undelivered)`、`paused(infra_retryable)`、`paused(accounting_unavailable)`、`paused(questionnaire_failed)`、`paused(verifier_unavailable)`、`paused(route_unavailable)`、`paused(verifier_timeout)`、`paused(verifier_protocol)`、`paused(verifier_runtime)`、`paused(verifier_budget)`、`paused(verifier_capability)`、`paused(verifier_aborted)`、`paused(no_progress)`、`paused(no_progress_after_completion_claim)`、`blocked(worker_reported)`、`blocked(safety_policy)`、`blocked(verifier_impossible)`、`budget_limited(token)`、`budget_limited(main_turn)`、`budget_limited(active_time)`、`usage_limited(provider_quota)`、`usage_limited(rate_limit)`。

`THREAD_GOAL_VERIFICATIONS` 支持 `'none' | 'evaluator' | 'subagent'` 三种验证后端。

#### 三层状态所有权

| 主体 | 能力 |
| --- | --- |
| MODEL | 可通过 `update_goal` 提议 `complete` / `blocked`，或在显式用户请求时对 token 预算做守卫编辑；但无法覆盖并发用户修改（durable writes 由 Host 保护） |
| USER | 通过 `/goal/*` REST 表面进行除 re-entry 外的所有转换：暂停 active、随时停止、恢复 paused/blocked/usage_limited；把 complete 或 budget_limited 恢复到 active 会被 409 拒绝 |
| SYSTEM | 通过绑定的会计核算把 active → budget_limited 自动降级，与 token 增量原子同步 |

#### 对外接口

| 名称 | 作用 |
| --- | --- |
| `CreateGoalTool` / `CreateGoalToolDef` | 创建目标，幂等替换已完成目标 |
| `UpdateGoalTool` / `UpdateGoalDef` | 变更状态、token/request 预算等，`hasUpdateGoalTokenBudgetIntent` 区分预算意图 |
| `GetGoalTool` / `GetGoalToolDef` | 查询目标 |
| `CONTINUATION_STATUSES` / `isContinuationStatus` / `isTerminalStatus` | 是否继续轮转或已终态 |
| `validateThreadGoalObjective` | 目标文案校验 |
| `renderKickoffPrompt` / `renderContinuationPrompt` / `renderNudgePrompt` / `renderRecoveryPrompt` / `renderTerminalAuditPrompt` | 各类提示模板渲染 |
| `digestThreadGoalObjective` | 目标摘要指纹 |
| `fingerprintThreadGoalReply` / `fingerprintThreadGoalToolCall` | 对比回复与工具调用指纹防抖 |
| `boundVerificationTranscript` | 限制取证窗口大小 |
| `createEvaluatorVerifierAdapter` / `createSubagentVerifierAdapter` | evaluator 与 subagent 两种验证后端适配 |

#### 最少配置与代码示例（示意）

```text
// 宿主装配示意
const store = new SqliteThreadGoalStore(connection);
const continuationRenderer = {
  kickoff: renderKickoffPrompt,
  continuation: renderContinuationPrompt,
  recovery: renderRecoveryPrompt,
  terminalAudit: renderTerminalAuditPrompt,
};
const verificationAdapter = createSubagentVerifierAdapter({
  dispatch: ...,
  maxTailChars: MAX_EVALUATOR_TAIL_CHARS,
});
const toolSet = [
  new CreateGoalTool(store, continuationRenderer),
  new UpdateGoalTool(store, continuationRenderer),
  new GetGoalTool(store),
];
```

```mermaid
flowchart TD
    Enter(["本轮进入 Goal 上下文"]) --> Inspect["get_goal 读取可信源"]
    Inspect --> State{"状态判断"}
    State -->|complete| Verify{"证据是否达标?"}
    Verify -->|是| MarkComplete["update_goal status=complete"]
    MarkComplete --> FinalReply["写入最终回复"]
    State -->|blocked| BlockedCheck{"阻塞是否连续三次?"}
    BlockedCheck -->|是| MarkBlocked["update_goal status=blocked"]
    BlockedCheck -->|否| Progress["继续推进工作"]
    State -->|active| Progress
    State -->|no_goal/different| Stop["停止 Goal 工作"]
    Progress --> Continuation["下一轮继续"]
```

**图示来源**
- [goal/types.ts:1-150](file://packages/agent-modules/goal/src/types.js#L1-L150)
- [goal/continuation.ts:1-120](file://packages/agent-modules/goal/src/continuation.js#L1-L120)

#### 验证与取证

`goal/src/verification` 目录下封装了两种验证实现：`evaluator-adapter.ts` 用 evaluator 模型裁决（附带 JSON schema、生命周期与失败码），`subagent.ts` 启用独立子代理执行校验。`evidence-brief.ts` 收敛证据长度常量（`MAX_EVALUATOR_TAIL_CHARS`、`MAX_SUBAGENT_VERIFICATION_PROMPT_CHARS`、`MAX_TRANSCRIPT_FALLBACK_CHARS`、`MAX_VERIFICATION_BRIEF_CHARS`），`transcript-window.ts` 裁剪转录窗口，`verification-policy.ts` 按路由选择验证模式，`verifier-port.ts` 定义统一端口与结果结构。

**章节来源**
- [goal/index.ts:1-231](file://packages/agent-modules/goal/src/index.ts#L1-L231)
- [goal/types.ts:1-150](file://packages/agent-modules/goal/src/types.js#L1-L150)
- [goal/store-port.ts:1-120](file://packages/agent-modules/goal/src/store-port.js#L1-L120)
- [goal/continuation.ts:1-120](file://packages/agent-modules/goal/src/continuation.js#L1-L120)
- [goal/tool-defs.ts:1-120](file://packages/agent-modules/goal/src/tool-defs.js#L1-L120)
- [goal/tool-impls.ts:1-120](file://packages/agent-modules/goal/src/tool-impls.js#L1-L120)

---

### mcp：MCP 工具发现与调用

`@mavis/mcp` 提供 MCP 服务器连接的通用运行时：连接池、认证、工具名登记、传输工厂、错误描述。

#### 核心导出

| 名称 | 作用 |
| --- | --- |
| `McpConnectionPool` | 连接池，支持按 server identity 复用与查找 |
| `describeMcpCallError` | 把原始错误转为人类可读信息 |
| `McpAuthRequiredError` / `findMcpAuthRequiredError` | 需要认证的判别与响应事件 |
| `createTransport` / `createHttpTransport` / `createStdioTransport` / `buildProcessEnv` | 传输工厂与 stdio 环境构建 |
| `buildMcpServerRuntimeName` / `buildMcpToolRuntimeName` | 工具名到运行期命名空间 |
| `McpNameRegistry` / `configuredMcpNameKey` / `pluginMcpNameKey` | 登记表，区分配置驱动与插件驱动的名称空间 |

#### 传输与配置

`runtime/types.ts` 暴露 `McpConnection`、`McpConnectionKey`、`McpConnectionState`、`McpCallOptions`、`McpToolInfo`、`ResolvedMcpServer`、`McpPoolMetrics`、`TransportConfig` 及派生的 `HttpTransportConfig`、`SseTransportConfig`、`StdioTransportConfig`。`MCP_DEFAULTS` 与 `MCP_RUNTIME_TOOL_NAME_MAX_LENGTH` 提供默认值与名称长度限制。

```mermaid
classDiagram
    class McpConnectionPool {
        +connect(server) McpConnection
        +lookup(name) ResolvedMcpServer
        +metrics() McpPoolMetrics
    }
    class McpConnection {
        +call(toolName, params) McpToolCallResult
        +state McpConnectionState
    }
    class McpNameRegistry {
        +add(resolved) void
        +lookup(plugin, server) string
    }
    McpConnectionPool --> McpConnection : "持有"
    McpConnectionPool --> McpNameRegistry : "登记名称"
```

**图示来源**
- [mcp/runtime/connection-pool.ts:1-120](file://packages/agent-modules/mcp/src/runtime/connection-pool.js#L1-L120)
- [mcp/runtime/tool-name.ts:1-60](file://packages/agent-modules/mcp/src/runtime/tool-name.js#L1-L60)

**章节来源**
- [mcp/index.ts:1-51](file://packages/agent-modules/mcp/src/index.ts#L1-L51)

---

### permission：权限网关

`permission` 是一个纯决策引擎：给定 `(toolName, input, ctx) => PermissionDecision`，由 Host 负责传递 `ToolPermissionContext`（host 特有规则 / 模式 / 沙箱状态）。

#### 公开面分类

1. **确定性安全检查器（tools/\*）**：bash 相关拆词、AST 解析、heredoc 扫描、rm 目标解析、Windows 原生删除重写、safe-command 白名单、path-capability、shell-tokenize、fs-permission、fs-input。
2. **核心协议与 reducer**：`permission-core.ts` 提供默认的生成式策略还原，并定义 `CommandIntent` / `ExecutionPlan` 结构化契约。
3. **危险模式注册表**：`classifier/dangerous-patterns.ts` 内的 HARD/SOFT 规则集被工具检查器在内部分别消费。
4. **云服务关联网关**：`cloud-classify-client.ts` 提供 `shouldUseCloudClassify` 与 API URL 解析；`http-cloud-gateway-client.ts` / `in-memory-cloud-gateway-client.ts` 分别是 HTTP 与内存实现；`cloud-gateway.ts` 定义 `CloudGatewayClient`、`CloudClassifyVerdict` 等。
5. **原因格式化**：`reason-format.ts` 被门面与未来 cloud-runtime 共享，提供 `formatDecisionReason`、`formatAutoClassifierReason`、`formatBlockedToolReason`、`localeOrDefault`。
6. **ask 策略**：`ask-policy.ts` 的 `modeToAskPolicy` 决定 auto 模式下的放行粒度。
7. **会话渲染**：`conversation-renderer.ts` 把会话上下文渲染进 ask 面板。

#### 最少配置与代码示例（示意）

```text
// 宿主装配示意
configurePermissionHost({
  logger,
  regionAndBuild,
  datetime,
  configWriter,
  messageStore,
  sessionResolver,
  agentResolver,
  store: hostPermissionStore,
  getManagedAuthToken,
  promptProvider,
});

// 扩展装配
const extension = permissionExtension({
  decide: async (summary) => {
    const engine = new PermissionEngine(hostConfig, hostCtx);
    return engine.checkPermission(summary.toolName, summary.input, hostCtx);
  },
  formatReason: formatDecisionReason,
  onAsk: (decision, summary) => /* 用户界面阻断等待 */,
});
```

#### permissionExtension 决策映射

`permissionExtension` 把 pi 的 `BeforeToolCallResult` 与 `PermissionDecision` 对齐：`allow` 会把 `rewrittenInput` 回写到 `toolContext.args` 后返回 undefined 放行；`deny` 返回 `{ block: true, reason }`；`ask` 若宿主提供了 `onAsk` 且返回 `PermissionDecision` 则以该结果为准，否则按 block 处理。`applyRewrittenInput` 会在原地浅拷贝合并，避免破坏宿主持有的引用。

```mermaid
flowchart TD
    Call(["工具调用"]) --> Decide["decide(summary)"]
    Decide --> Behavior{"behavior"}
    Behavior -->|allow| Rewrite["写入 rewrittenInput"]
    Rewrite --> Allow["返回 undefined 放行"]
    Behavior -->|deny| Block["返回 block=true + reason"]
    Behavior -->|ask| AskFlow{"onAsk 存在?"}
    AskFlow -->|否| Block
    AskFlow -->|是| AwaitUser["等待用户决策"]
    AwaitUser --> Mapped["映射为新的 decision"]
    Mapped --> Block
    Mapped --> Allow
```

**图示来源**
- [permission/index.ts:1-200](file://packages/agent-modules/permission/src/index.ts#L1-L200)
- [agent-extension/permission.ts:1-178](file://packages/agent-extension/src/permission.ts#L1-L178)

**章节来源**
- [permission/index.ts:1-200](file://packages/agent-modules/permission/src/index.ts#L1-L200)
- [permission/permission-core.ts:1-120](file://packages/agent-modules/permission/src/permission-core.js#L1-L120)
- [permission/host-utils.ts:1-100](file://packages/agent-modules/permission/src/host-utils.js#L1-L100)

---

### plugin-hooks：插件钩子扩展点

如前所述，插件钩子通过声明式文档解析出模块清单，再由协调器按会话粒度假活、按 turn 派发命令。其边界与并发要点如下：

- **会话空闲关闭定时器**：`SESSION_IDLE_MS = 30 * 60 * 1_000`，默认启用；云侧禁用并改在沙箱 idle-release fence 中触发 SessionEnd，以保证 Hook 仍能在有沙箱的环境中执行。
- **SessionEnd 预算**：`SESSION_END_BUDGET_MS = 3_000`、`SESSION_END_REPORT_BUDGET_MS = 1_000`，并发限制 `SESSION_END_CONCURRENCY = 4`，重试间隔 `SESSION_END_FENCE_RETRY_MS = 1_000`，可恢复的会话标记上限 `MAX_RESUMABLE_SESSION_MARKERS = 1_024`。
- **所有权证明（ownership claim）**：`bindSessionOwnershipClaim` / `rollbackSessionOwnershipClaim` 保证失败的候选者不能越权提交变更。
- **可观察性**：`configureObservability({ logger, observer })` 下发给 runner，`onSessionEndResult` 让宿主的输出投影在短时预算内尽量落盘而不阻塞桌面端生命周期动作。

**章节来源**
- [plugin-hooks/coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [plugin-hooks/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)

---

### runaway-guard：超时与输出限额保护

`runaway-guard` 检测“重复/收敛的受限信号”并在达到阈值时注入提示，从而抑制 agent 的无效死循环。

#### 核心导出

| 名称 | 作用 |
| --- | --- |
| `createRunawayGuard` | 创建守卫实例，接收 `toolPolicies`、`maxFingerprintBytes`、`onSignal`、`remindAfterOccurrences` |
| `replayRunawayGuardTrajectory` | 回放轨迹用于调试 |
| 若干类型 | `RunawayGuardSignalKind`、`RunawayGuardToolPolicyKind`、`RunawayGuardToolStep`、`RunawayGuardTrustedToolProvenance`、`RunawayGuardProgressProjection`、`RunawayGuardVerifiedToolProgress`、`RunawayGuardReplayInput` / `ReplayResult`、`RunawayGuardOptions`、`RunawayGuardReminderObservation`、`RunawayGuardControllerDecision`、`RunawayGuardTurnSummary`、`RunawayGuardReminder`、`RunawayGuard` |

#### extension 行为

`runawayGuardShadowExtension` 只做观察，不 steering；`runawayGuardExtension` 默认 `remindAfterOccurrences = 3`，在 turn 内至多尝试一次 steer，永不拒绝工具调用也不中止 turn。

关键细节：

- 通过 `trustedTaskOutputProvenance` 识别来自 `task_output` 工具的受信任输出来源（`builtin` / `captured-compatibility`），避免误判。
- `turn_end` 时调用 `guard.finishTurn(ctx)` 产出 `RunawayGuardTurnSummary`。
- `clearDetectionStreaks` 在 turn abort、开关关闭时清理 streak。
- 任何探测、主机事实、steering、observer 错误都 fail-open，保证不被副作用拖垮主流程。

```mermaid
sequenceDiagram
    participant Pi as "@mavis/agent-runtime"
    participant Ext as "runawayGuardExtension"
    participant Guard as "RunawayGuard"

    Pi->>Ext: before_tool_call(event, signal, ctx)
    Ext->>Ext: 收集受信任 task_output 来源
    Pi->>Ext: on_step_end(event, ctx)
    Ext->>Guard: observe(ctx, {message, toolResults, blockedToolCalls, trustedToolProvenance, verifiedProgress})
    alt 达到提醒阈值
      Guard-->>Ext: reminder
      Ext->>Pi: agent.steer(role='user', content=reminder.content)
    else 未达阈值
      Guard-->>Ext: null
    end
    Pi->>Ext: turn_end(_event, ctx)
    Ext->>Guard: finishTurn(ctx)
```

**图示来源**
- [runaway-guard/index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [agent-extension/runaway-guard.ts:1-200](file://packages/agent-extension/src/runaway-guard.ts#L1-L200)

**章节来源**
- [runaway-guard/index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)
- [runaway-guard/contracts.ts:1-120](file://packages/agent-modules/runaway-guard/src/contracts.js#L1-L120)
- [runaway-guard/guard.ts:1-120](file://packages/agent-modules/runaway-guard/src/guard.js#L1-L120)

---

### session-report：会话报告

`session-report` 捕获 LLM 调用的**非消息环境**，包括系统提示词、工具清单、模型标识、thinking level、token 上限、缓存保留时长、输出 schema 等，为事后审计与问题回溯提供证据。

#### 核心导出

- `SessionLlmCallReportCapability`：宿主侧报告能力的最小 shape（`writeCurrent` 必需，`reportFailure` 可选）。
- `LlmCallReportStore`：报告写入存储。
- `SessionReportService`：服务入口。

#### 与 agent-extension 的集成

`sessionReportExtension` 注册 `LlmCallPreparedHandler`，订阅 `on_llm_call_prepared` 事件，把 `input.sessionId`、`turnId`、`envelope`（含 schemaVersion、systemPrompt、tools、model/provider/api、thinkingLevel、maxTokens、hostMaxOutputTokens、maxSerializedInputBytes、cacheRetention、outputSchema、outputRevisionInstruction）写入报告。写入失败走 `reportFailure(sessionId, message)` 回调，形如 `session_llm_call_evidence_failed:...`；二次 catch 确保既不打断 provider call 也不阻断诊断上报。

注意该 extension “only adapter” 的定位：报告仓储由宿主拥有，且 compaction/rewind/fork 通知由宿主独立于 turn 生命周期绑定。

**章节来源**
- [session-report/index.ts:1-3](file://packages/agent-modules/session-report/src/index.ts#L1-L3)
- [session-report/llm-call-report-store.ts:1-100](file://packages/agent-modules/session-report/src/llm-call-report-store.js#L1-L100)
- [session-report/session-report-service.ts:1-100](file://packages/agent-modules/session-report/src/session-report-service.js#L1-L100)
- [agent-extension/session-report.ts:1-67](file://packages/agent-extension/src/session-report.ts#L1-L67)

---

### skills：技能目录与管理

`skills` 模块负责扫描 `SKILL.md`、建立索引、维持快照并提供目录文本渲染。

#### 核心导出

| 名称 | 作用 |
| --- | --- |
| `SkillRegistry` / `createSkillRegistry` | 目录注册与快照 |
| `dumpSkillRegistry` | 转储快照 |
| `renderAvailableSkillsCatalog` | 把快照渲染为 catalog 文本 |
| `resolveSkillContentVariables` | 解析技能内容变量 |

#### 类型

`SkillEntry`、`SkillSnapshot`、`SkillViewEntry`、`SkillCatalogRender`、`SkillDiagnostic`、`SkillDiagnosticLevel`、`SkillLoser`、`SkillRefreshMetrics`、`SkillRegistryDump`、`SkillRegistryWatcher`、`SkillRegistryWatchOptions`、`SkillRenderMetrics`、`SkillRenderOptions`、`SkillSourceKind`、`SkillSourceRoot`。

#### 与 agent-extension 的集成

`skillsExtension` 通过 `pi.contributeSystemPrompt` 把目录注入系统提示，默认用 `<available_skills>\n...\n</available_skills>` 包裹以保持与 `packages/local-runtime/src/skills/builtin.ts` 字节级一致；也可传 `null` 禁用包裹，或传 `<tagName>` 形式字符串自定义标签。如果宿主提供 `matcher(TurnAssemblyCtx, snapshot) => Reminder | null`，还会通过 `pi.registerReminderProvider` 注册 per-turn 的技能匹配提醒。

关键实现细节：`snapshotsByAssemblyCtx` 是一个 `WeakMap<ModelContextAssemblyCtx, SkillSnapshot | undefined>`，同一个上下文（代表一次 assembly / one turn）只缓存一份快照，不同上下文不共享快照，以便目录贡献者与提醒匹配器看到相同版本。

```mermaid
flowchart TD
    Init(["init(pi)"]) --> Contribute["contributeSystemPrompt(ctx)"]
    Contribute --> Cache["WeakMap.getOrCompute(snapshot)"]
    Cache --> Empty{"snapshot.winners 为空?"}
    Empty -->|是| Noop["返回 null"]
    Empty -->|否| Render["renderAvailableSkillsCatalog(snapshot, renderOptions)"]
    Render --> Wrap["wrapCatalog(catalog, header)"]
    Wrap --> Inject["返回系统提示片段"]
```

**图示来源**
- [skills/index.ts:1-24](file://packages/agent-modules/skills/src/index.ts#L1-L24)
- [agent-extension/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)

**章节来源**
- [skills/index.ts:1-24](file://packages/agent-modules/skills/src/index.ts#L1-L24)
- [skills/registry.ts:1-120](file://packages/agent-modules/skills/src/registry.js#L1-L120)
- [agent-extension/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)

---

### system-reminder：周期性提醒

`system-reminder` 采用**责任链模式**：`SystemReminderRegistry` 按 framework type 追加 `ReminderProviderFn`，`createDefaultRegistry` 预装全部内置提供者，`SystemReminderService` 编排数据收集与提供者执行。

#### 架构要点

- 宿主提供一个 IO 较重的 `DataCollector` 实现；本包保持 IO-free，只负责块组装与调度。
- 所有运行时协作者（logger、request context、config、date formatting）都是注入的，因此从不导入 runtime host 包。
- 宿主侧典型用法见模块头注释：构造 collector → `createDefaultRegistry(formatLocalDateTime)` → `registry.append(...)` → 构造 `SystemReminderService`。

#### 内置提供者

`providers.ts` 导出大量 provider 与 block builder，例如 `agentContextProvider`、`peersUpdateProvider`、`activePlanReminderProvider`、`memorySkillReminderProvider`、`proactiveMemoryProvider`、`memoryTopicsProvider`、`personaMissingProvider`、`createBranchNotificationProvider`、`pendingSessionRemindersProvider`、`taskCompletionReminderProvider`、`evolutionReminderProvider`、`bootstrapProvider`、`worktreeReminderProvider`、`teamMemoryProvider`、`relevantMemoryProvider`、`userMemoryUpdateProvider`、`agentMemoryUpdateProvider`、`memorySummaryUpdateProvider`、`dailyMemoryUpdateProvider`、`identityUpdateProvider`、`configUpdateProvider`、`inboundMetaProvider`、`skillEvolutionChannelsProvider`、`skillSignalReportingProvider`、`asyncAuditProvider`、`mediaOutputReminderProvider`、`secretEnvReminderProvider`。对应 block 构建器（`buildAgentContextBlock`、`buildPeersUpdateBlock`、`buildMemoryTopicsBlock`、`buildIdentityUpdateBlock`……）也一并暴露，供 cloud-runtime 等旁路消费。

#### 其他功能

- `updateTodoState` / `getTodoState` / `clearTodoState` / `touchTodoStateTurn` / `summarizeTodoStatuses` / `isTodoTerminal`：待办状态管理。
- `configureSystemReminderHost` / `getDefaultNudgeRegistry`：宿主配置注入。
- `boundMap` / `getEvolutionReminder`：进化状态与 bound map。
- `buildMcodeToolsMasterReminderBlock` / `withMcodeToolsMasterReminder`：Mcode Tools master 提醒块。
- `unwrapSystemReminder` / `wrapSystemReminderBlocks`：信封包裹/解包。
- `buildAskUserGuidanceBlock` / `buildAskUserPolicyBlock` / `decideAskUserReminders` / `findLatestAskUserPolicyDeclaration` / `hasAskUserGuidance`：ask-user 提醒策略与规则。
- 冷启动冷却常量 `COLD_START_COOLDOWN_MS` 与多个 `_reset*ForTests` 测试辅助方法。

#### 与 agent-extension 的集成

`systemReminderExtension` 把 `SystemReminderService.buildReminder` 的结果作为单个 reminder 发射。宿主必须提供 `resolveContext(ctx) => { session, msg } | null`：返回 null 表示本次 turn 跳过（如后台任务场景）；抛出异常会向上冒泡到 assembleTurn。service 内部出错时返回 `{ text: undefined }` 而非抛错，extension 据此判断是否省略提醒。可选的 `onDiagnostic(diagnostic, ctx)` 接收每 turn 的诊断；注意 service 内部 debug store 产生的诊断不会走该回调。

**章节来源**
- [system-reminder/index.ts:1-178](file://packages/agent-modules/system-reminder/src/index.ts#L1-L178)
- [system-reminder/service.ts:1-120](file://packages/agent-modules/system-reminder/src/service.js#L1-L120)
- [system-reminder/providers.ts:1-120](file://packages/agent-modules/system-reminder/src/providers.js#L1-L120)
- [agent-extension/system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)

---

## 依赖关系分析

整体来看，agent-modules 各包之间没有强依赖环，依赖方向基本是单向的：`agent-extension` → 各 agent-modules → agent-runtime SPI。

```mermaid
graph LR
    EXT["agent-extension"] --> CM["context-manager"]
    EXT --> PERM["permission"]
    EXT --> SK["skills"]
    EXT --> SM["system-reminder"]
    EXT --> SR["session-report"]
    EXT --> RG["runaway-guard"]

    BG["background-task"] --> RT["@mavis/agent-runtime"]
    CR["cron"] --> RT
    GOAL["goal"] --> RT
    MCP["mcp"] --> RT
    PH["plugin-hooks"] --> RT

    CC["conversation-contract"] --> SH["shared / protocol 类型"]
    SK --> SH
```

**图示来源**
- [agent-extension/index.ts:1-110](file://packages/agent-extension/src/index.ts#L1-L110)
- [cron/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [background-task/index.ts:1-65](file://packages/agent-modules/background-task/src/index.ts#L1-L65)

从耦合角度看，`permission` 模块内部最复杂：它同时依赖 `tools/*` 下的确定性检查器、`classifier/` 下的危险模式、`cloud-*` 下的云关联网关、`reason-format` 的原因格式化、`ask-policy` 与 `conversation-renderer`，并由 `host-utils` 注入宿主协同；但对外统一通过 `permission-core` 的 reducer 与 `host-utils` 的配置函数暴露，形成清晰的单入口。

`cron` 模块同样采用集中注入方式：`configureCronHost` 是唯一的宿主注入点，`getCronStore`、`logger`、`nowMs` 等横切助手都在该处打通，`CronRegistry` 通过 private getter `cronStore` 与 `scheduler` 获取依赖，缺失时抛出 `CRON_SCHEDULER_MISSING` 错误。

**章节来源**
- [permission/index.ts:1-200](file://packages/agent-modules/permission/src/index.ts#L1-L200)
- [cron/registry.ts:1-120](file://packages/agent-modules/cron/src/registry.ts#L1-L120)

---

## 性能考量：并发、内存与可观测性

### 并发限制

- **plugin-hooks SessionEnd**：最大并发 `SESSION_END_CONCURRENCY = 4`，重试间隔 1s，报告预算 1s，总预算 3s，可恢复会话标记上限 1024。这保证了长尾清理不会撑爆内存，也不会拖住桌面端的关键路径。
- **background-task**：`TaskQuery.limit` + `cursor` 支持分页扫描，`limitBytes` 控制输出读取体积；`TaskLivenessModel` 支持 `lease` / `poll` / `callback` 三种模型，宿主可按负载选择更省资源的探活策略。
- **cron BusyQueue**：按 `TTL_MS` 去重同一 trigger 的快速抖动，避免短周期内重复调度。
- **runaway-guard**：每个 turn 最多一次 steer，永不拒绝工具、永不中止 turn，避免检测逻辑成为新的瓶颈。
- **skills**：快照按 `WeakMap<ModelContextAssemblyCtx, ...>` 弱引用缓存，同一 turn 共享快照，避免多次遍历目录。

### 内存占用

- **context-manager** 是内存敏感点，因为会缓存历史与 token 计数。通过 `ContextManagerSettings` 控制压缩触发点、`SegmentCompactionTokenBudget` 按片段分配预算、`ProviderBudget` 针对 provider 差异化，并把图片解码放入 `imageDecodeGate` 的配额机制（`imageDecodeLimits` + lease）以避免大图一次性打爆内存。
- **session-report** 只捕获 `systemPrompt` / `tools` / model 元信息，不捕获消息体本身，显著减少证据体积。
- **goal 取证**：`evidence-brief.ts` 里的 `MAX_*_CHARS` / `MAX_*_MESSAGES` 常量强制裁剪证据大小，`transcript-window.ts` 限制转录窗口，`reply-fingerprint.ts` 用指纹比较减少冗余比对。

### 可观测性接入点

| 模块 | 接入点 |
| --- | --- |
| context-manager | `ContextManagerExtensionObserver.onDecision` / `onError` / `onHistoryChanged` / `onHistoryChangedError` |
| session-report | `options.reportFailure(sessionId, message)` |
| runaway-guard | `onSignal` / `onReminder` / `onTurnSummary` |
| plugin-hooks | `coordinator.configureObservability({ logger, observer })` 与 `onSessionEndResult` |
| cron | `CronRegistryOptions` 携带的 `getMetricsReporter()`、`CronMutationMetricsContext`、`CronTriggerMetricsContext` |
| permission | `PermissionHostUtils` 注入的 `logger` 以及 `formatReason` 输出 |
| skills | `SkillRegistryWatcher`、`SkillRenderMetrics`、`SkillRefreshMetrics` |
| background-task | `TaskLifecycleEvent` 的 `appendEvent` 可供上游采集 |

**章节来源**
- [plugin-hooks/coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [context-manager/index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [agent-extension/session-report.ts:1-67](file://packages/agent-extension/src/session-report.ts#L1-L67)
- [agent-extension/runaway-guard.ts:1-200](file://packages/agent-extension/src/runaway-guard.ts#L1-L200)
- [cron/index.ts:1-83](file://packages/agent-modules/cron/src/index.ts#L1-L83)
- [background-task/types.ts:1-200](file://packages/agent-modules/background-task/src/types.ts#L1-L200)

---

## 故障排查指南

### background-task

- 现象：任务状态停留在 `queued` 或 `lost`。
- 排查：确认 `TaskRunner` 是否已通过 `DefaultBackgroundTaskManager` 正确注册；`kind` 是否与注册匹配；`checkLiveness` 是否因 `lease` 超时而返回 `lost`。错误类型可区分 `TaskRunnerNotFoundError`、`TaskAlreadyExistsError`、`InvalidTaskStatusTransitionError`、`TaskNotFoundError`、`BackgroundTaskError`。

### cron

- 现象：恢复任务未执行。
- 排查：检查 `CronRegistryStartOptions.restoredTaskExecution` 是否为 `quarantined`——此时恢复任务仅注册不立即执行；检查 `assertSchedulable` 是否抛错；确认 `CronSchedulerPort` 已通过 `configureCronHost` 注入，否则会报 `CRON_SCHEDULER_MISSING`。

### goal

- 现象：目标卡在 `active` 不结束。
- 排查：确认是否正确调用 `update_goal mode="status" status="complete"`；是否在满足“严格 blocked 阈值（连续三回合）”后才设置 `blocked`；是否被 `budget_limited` 拦截。可通过 `fingerprintThreadGoalReply` / `fingerprintThreadGoalToolCall` 核对重复调用；可用 `verify_thread_goal` 查看 `LastVerificationV1` 与 `LastWorkerProposalV1`。

### permission

- 现象：工具调用被无条件阻塞。
- 排查：检查 `PermissionModeProfile` 与实际模式是否一致；若走 cloud 分支，确认 `shouldUseCloudClassify` 返回值与 `AUTO_CLASSIFIER_TIMEOUT_MS_DEFAULT = 60_000` 超时是否合理；若使用 `ask` 策略但未实现 `onAsk`，则会退化为 block——这是预期行为，宿主需自行 fan-out 到 UI 通道并在 LLM 重试轮次中重新发起。

### plugin-hooks

- 现象：会话退出后仍有残留输出或未完成清理。
- 排查：确认 `setSessionEndFence` 已挂载、`onSessionEndResult` 已在预算内写入；检查会话是否因 `idle_timeout` 而提前结束（30 分钟空闲阈值）。注意 `autonomousIdleSessionEnd` 在云侧默认被禁用。

### runaway-guard

- 现象：一直出现重复提醒。
- 排查：检查 `remindAfterOccurrences` 设置（默认 3）；确认 `toolPolicies` 指纹长度 `maxFingerprintBytes` 未被设得过小而频繁命中；确认 `isEnabled` 开关未按期望关闭。

### session-report

- 现象：未收到任何报告。
- 排查：确认宿主实现了 `reports.writeCurrent`；若 `writeCurrent` 抛错，会通过 `reportFailure` 回调收到形如 `session_llm_call_evidence_failed:` 的通知，可在该回调里定位失败原因。

### skills

- 现象：目录未出现在提示词中。
- 排查：检查 `registry.getSnapshot().winners.length === 0`——空目录不会生成任何内容；确认 `header` 参数是否传入了非法标签形（应仅为 `<tagName>` 形式，属性会被剥离）。

### system-reminder

- 现象：提醒完全不产生。
- 排查：宿主 `resolveContext` 若返回 null 就会被静默跳过；若抛错会向上冒泡到 assembleTurn。如需诊断请传入 `onDiagnostic`，并注意 service 内部 debug store 产生的诊断不会走该回调。

**章节来源**
- [background-task/errors.ts:1-80](file://packages/agent-modules/background-task/src/errors.js#L1-L80)
- [cron/registry.ts:1-120](file://packages/agent-modules/cron/src/registry.ts#L1-L120)
- [goal/types.ts:1-150](file://packages/agent-modules/goal/src/types.js#L1-L150)
- [agent-extension/session-report.ts:1-67](file://packages/agent-extension/src/session-report.ts#L1-L67)
- [agent-extension/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)
- [agent-extension/system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)

---

## 结论

`agent-modules` 是一套以“职责单一 + 无 IO + 宿主注入依赖”为核心设计准则的横向能力集合。`agent-extension` 以极薄的适配层把这些能力挂载到 agent-runtime 的 Extension SPI 上，而 `agent-runtime` 与 `local-runtime` 则负责真正的引擎实例化与 host profile 选择——这一分层让同一份 `@mavis/background-task`、`@mavis/context-manager`、`@mavis/permission`、`@mavis/cron`、`@mavis/goal`、`@mavis/session-report`、`@mavis/skills`、`@mavis/system-reminder` 能够同时服务于桌面、云端与测试容器。

对使用者而言，最重要的实践要点有三条：

1. **状态所有权交给宿主**：不要在 extension 或适配器里持有多余可变状态，用 `Map<sessionId, ...>` 或宿主提供的 store/port 承载。
2. **始终 fail-open**：观测、诊断、输出侧的错误都不能影响主调用链（`session-report` 的双重 catch、`runaway-guard` 的检测/steering/observer 容错、`context-manager` 的观察者优先级策略都体现了这一点）。
3. **用配置而不是分支控制能力开关**：`ContextManagerSettings`、`CronRegistryOptions`、`PluginHookCoordinatorOptions`、`RunawayGuardOptions`、`McpConnectionPoolOptions`、`SkillRegistryWatchOptions` 等配置对象是统一的扩装点，新增行为应优先通过配置与可插拔 port/adapter 完成。

对于并发与资源，重点关注 session-end 并发上限（4）、背景任务的分页/分页游标、`busy-queue` 的 TTL 去抖、goal 取证字符上限与图片解码配额，这些都是生产环境中最容易触发的瓶颈点。对于可观测性，上述每个模块都给出了明确的接入点（observer、diagnostic、metrics reporter、`onSignal`/`onReminder`/`onTurnSummary`、`writeCurrent` / `reportFailure`），接入后即可串联到统一的日志与指标体系中。