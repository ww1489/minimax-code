# System Reminder 周期提醒与服务装配

<cite>
**本文档引用的文件**
- [service.ts](file://packages/agent-modules/system-reminder/src/service.ts)
- [registry.ts](file://packages/agent-modules/system-reminder/src/registry.ts)
- [envelope.ts](file://packages/agent-modules/system-reminder/src/envelope.ts)
- [todo-state.ts](file://packages/agent-modules/system-reminder/src/todo-state.ts)
- [evolution.ts](file://packages/agent-modules/system-reminder/src/evolution.ts)
- [providers.ts](file://packages/agent-modules/system-reminder/src/providers.ts)
- [dependencies.ts](file://packages/agent-modules/system-reminder/src/dependencies.ts)
- [blocks.ts](file://packages/agent-modules/system-reminder/src/blocks.ts)
- [collaborators.ts](file://packages/agent-modules/system-reminder/src/collaborators.ts)
- [ask-user-reminders.ts](file://packages/agent-modules/system-reminder/src/ask-user-reminders.ts)
- [mcode-tools-master-reminder.ts](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts)
- [plugin-reference.ts](file://packages/agent-modules/system-reminder/src/plugin-reference.ts)
- [index.ts](file://packages/agent-modules/system-reminder/src/index.ts)
- [types.ts](file://packages/agent-modules/system-reminder/src/types.ts)
- [system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性特性](#性能与可靠性特性)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 简介

`system-reminder` 是一个“框架无关”的系统提醒模块。它的职责是在每个会话轮次（turn）向模型上下文注入一个统一的 `<system-reminder>` 消息块，而不是直接修改用户提示前缀。提醒内容来自一组可插拔 Provider：例如 Agent 环境上下文、协作者变更、插件能力引用、待办事项进度、记忆演化提示、MCode Tools master 可用性与 ask-user 策略等。

这个包与运行时的耦合被刻意压到最低：数据收集、日志、配置读取、日期格式化等 IO 操作由宿主侧的 DataCollector 完成；包内只负责输入组装、过滤、调度、冷却、版本演进与消息封装。扩展适配器位于 `agent-extension`，把 `SystemReminderService.buildReminder` 的结果挂到运行时提醒提供点上。

## 项目结构

本模块位于 `packages/agent-modules/system-reminder/src`，按职责分层组织：

- **编排层**：`service.ts` 协调一次请求的数据收集、Provider 执行、诊断聚合与结果封装。
- **注册表层**：`registry.ts` 以责任链形式保存默认 Provider、框架相关 Provider 与 critical Provider，并提供按框架解析的调用顺序。
- **消息包络层**：`envelope.ts` 定义 `<system-reminder>` 标签边界，并支持从已有提醒中剥离或重新包装。
- **持久状态层**：`todo-state.ts` 维护待办事项的状态摘要、上次提醒轮次与冷却逻辑。
- **版本演进层**：`evolution.ts` 管理记忆写回提醒的指数退避与快照对比。
- **数据契约层**：`types.ts` 定义 SessionInfo、MessageRequest、AgentEnv、ReminderProviderFn 等类型。
- **依赖注入层**：`dependencies.ts` 声明 DataCollector、NudgeRegistry、Logger、ReminderConfig、ModelSelector 等宿主能力接口。
- **Provider 集合层**：`providers.ts` 实现所有内置提醒 Provider、策略覆盖查找、间隔换算与冷启动冷却。
- **区块构建层**：`blocks.ts` 生成各类结构化块，如 agent-context、peers-update、task-completion 等。
- **特殊提醒层**：`plugin-reference.ts`、`mcode-tools-master-reminder.ts`、`ask-user-reminders.ts` 承担三类需独立决策与文案控制的场景。
- **宿主协作点**：`collaborators.ts` 暴露可选默认 NudgeRegistry 记录位，供测试与宿主侧复用。
- **对外导出层**：`index.ts` 集中导出服务、注册表、Provider、类型与工具函数。
- **扩展适配器**：`packages/agent-extension/src/system-reminder.ts` 把服务安装为提醒提供点，并承载上下文解析与诊断回调。

```mermaid
graph TB
    subgraph "会话与运行时"
        Extension["agent-extension system-reminder 适配器"]
        Runtime["运行时 TurnAssemblyCtx"]
    end

    subgraph "系统提醒包"
        Service["SystemReminderService"]
        Registry["SystemReminderRegistry"]
        Envelope["message envelope"]
        Types["类型契约"]
        Dependencies["依赖注入接口"]
        Providers["Providers 与策略"]
        Blocks["Block 构造器"]
        Evolution["Memory 演化状态"]
        Todo["Todo 持久状态机"]
        PluginRef["Plugin 引用提醒"]
        AskUser["Ask User 提醒"]
        McodeTools["MCode Tools Master 提醒"]
    end

    subgraph "宿主数据层"
        Collector["DataCollector 采集器"]
        Logger["Logger / LogContext"]
        ModelSel["ModelSelector"]
        Config["ReminderConfig"]
    end

    Extension --> Service
    Runtime --> Extension
    Service --> Registry
    Service --> Collector
    Service --> Logger
    Service --> Config
    Service --> ModelSel
    Service --> Envelope
    Service --> Evolution
    Service --> Todo
    Registry --> Providers
    Providers --> Blocks
    Providers --> Plugins["plugins / collaborators"]
    Service --> PluginRef
    Service --> AskUser
    Service --> McodeTools
    Providers --> Dependencies
```

**图源**
- [system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)
- [providers.ts:1-200](file://packages/agent-modules/system-reminder/src/providers.ts#L1-L200)
- [blocks.ts:1-200](file://packages/agent-modules/system-reminder/src/blocks.ts#L1-L200)

**本节来源**
- [index.ts:1-60](file://packages/agent-modules/system-reminder/src/index.ts#L1-L60)
- [service.ts:1-30](file://packages/agent-modules/system-reminder/src/service.ts#L1-L30)
- [system-reminder.ts:1-30](file://packages/agent-extension/src/system-reminder.ts#L1-L30)

## 核心组件

| 组件 | 主要职责 | 生命周期角色 | 典型入口 |
|---|---|---|---|
| `SystemReminderService` | 每轮构建完整 `<system-reminder>`；协调数据采集、Provider 调度、诊断与包络封装 | 每个需要发送消息的 turn 调用 `buildReminder` | `buildReminder(session, msg, options)` |
| `SystemReminderRegistry` | 以责任链保存默认、框架专属、critical Provider，并按框架排序 | 实例在运行时构建，按框架解析调用序列 | `append` / `appendCritical` / `appendFor` / `resolve` |
| `todo-state` | 按 session 维护待办摘要与上次提醒轮次 | 随会话新增或清理更新 | `updateTodoState` / `shouldInjectTodoCompletionReminder` |
| `evolution` | 维护 memory 快照与指数退避，产出记忆提醒 | 服务字段级持有；Map 有最大容量 | `getEvolutionReminder` |
| `providers` | 内置提醒业务逻辑、策略覆盖、区间换算、冷启动冷却 | Provider 函数在 registry 初始化时挂载 | `createDefaultRegistry` / 各 provider 导出 |
| `envelope` | `<system-reminder>` 开闭标签与空白分隔规则 | 每次最终文本封装 | `wrapSystemReminderBlocks` / `unwrapSystemReminder` |
| `ask-user-reminders` | 决定政策块与引导块是否注入，并解释原因 | 作为服务拼装的一部分 | `decideAskUserReminders` |
| `plugin-reference` | 检测 `@Plugin` 引用、构建插件能力说明块 | 按需调用 | `buildPluginReferenceReminder` |
| `mcode-tools-master-reminder` | 输出 App/Connector 发现指引或不可用提示 | 由服务或外层选择开关 | `withMcodeToolsMasterReminder` |
| `collaborators` | 记录可选默认 NudgeRegistry，保持与宿主对称设置 | 测试与宿主辅助 | `configureSystemReminderHost` |

**本节来源**
- [service.ts:31-100](file://packages/agent-modules/system-reminder/src/service.ts#L31-L100)
- [registry.ts:12-79](file://packages/agent-modules/system-reminder/src/registry.ts#L12-L79)
- [todo-state.ts:1-95](file://packages/agent-modules/system-reminder/src/todo-state.ts#L1-L95)
- [evolution.ts:30-90](file://packages/agent-modules/system-reminder/src/evolution.ts#L30-L90)
- [providers.ts:40-130](file://packages/agent-modules/system-reminder/src/providers.ts#L40-L130)
- [envelope.ts:1-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L1-L21)
- [ask-user-reminders.ts:1-60](file://packages/agent-modules/system-reminder/src/ask-user-reminders.ts#L1-L60)
- [plugin-reference.ts:1-60](file://packages/agent-modules/system-reminder/src/plugin-reference.ts#L1-L60)
- [mcode-tools-master-reminder.ts:1-32](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts#L1-L32)
- [collaborators.ts:1-50](file://packages/agent-modules/system-reminder/src/collaborators.ts#L1-L50)

## 架构总览

系统提醒的运行时流分为四层：扩展适配层、服务编排层、Provider 链层、数据契约层。

```mermaid
sequenceDiagram
    participant Host as "宿主 TurnAssemblyCtx"
    participant Ext as "system-reminder 适配器"
    participant Svc as "SystemReminderService"
    participant Coll as "DataCollector"
    participant Reg as "SystemReminderRegistry"
    participant Prov as "NamedProvider[]"
    participant Env as "message envelope"

    Host->>Ext: "compute(ctx)"
    Ext->>Ext: "resolveContext(ctx)"
    alt "无 SR 上下文"
        Ext-->>Host: "null"
    else "存在 SR 上下文"
        Ext->>Svc: "buildReminder(session, msg, withDiagnostic?)"
        Svc->>Svc: "incrementTurn(sessionId)"
        Svc->>Coll: "collect(session, msg, turnCount)"
        Coll-->>Svc: "SystemReminderInput"
        Svc->>Svc: "过滤 enable、策略与 allowlist"
        Svc->>Reg: "resolve(frameworkType) 或 resolveCritical(...)"
        loop "每个允许 Provider"
            Reg->>Prov: "fn(data)"
            Prov-->>Svc: "trimmed string 或 undefined"
        end
        Svc->>Svc: "合并 evolution、todo、ask-user、plugin、mcode-tools"
        Svc->>Env: "wrapSystemReminderBlocks(blocks)"
        Env-->>Svc: "full <system-reminder> text"
        Svc-->>Ext: "{text, diagnostic}"
        Ext-->>Host: "{ content } 或 null"
    end
```

**图源**
- [system-reminder.ts:50-96](file://packages/agent-extension/src/system-reminder.ts#L50-L96)
- [service.ts:80-200](file://packages/agent-modules/system-reminder/src/service.ts#L80-L200)
- [registry.ts:60-79](file://packages/agent-modules/system-reminder/src/registry.ts#L60-L79)
- [envelope.ts:10-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L10-L21)

### 服务创建、启动与销毁的生命周期

服务本身没有显式的 start/stop，但它在构造时需要完整的宿主依赖，并在 `buildReminder` 中被反复调用。这意味着：

- **创建阶段**：调用方构造 `DataCollector`、`SystemReminderRegistry`、日志、日志上下文工厂、配置和可选的 `ModelSelector`，再传入 `SystemReminderService` 构造函数。
- **使用阶段**：每次发送消息前，SessionBridge 或其他 host 调用 `buildReminder(session, msg, { withDiagnostic })`。
- **销毁阶段**：会话移除时，宿主的 `DataCollector.onSessionRemoved(sessionId)` 会被调用；`todo-state` 与 `evolution` 的状态在会话级别以 Map key 区分，服务自身不再持有关联的进程资源。

`disableSrModels` 与 `modelSelectionService` 属于可选优化路径：当配置列出要禁用的模型前缀或具体 model 标识时，服务会先 dry-run 模型选择，匹配后进入 `criticalOnly` 模式，只运行标记为 critical 的 Provider。

**本节来源**
- [service.ts:31-80](file://packages/agent-modules/system-reminder/src/service.ts#L31-L80)
- [dependencies.ts:27-65](file://packages/agent-modules/system-reminder/src/dependencies.ts#L27-L65)

### 定时器调度机制

“定时提醒”在本模块中不是传统 OS 定时器，而是以“轮次数 + 间隔 + 退避”的轻量调度形式体现：

| 提醒类型 | 触发依据 | 冷却或间隔逻辑 |
|---|---|---|
| 待办完成提醒 | `shouldInjectTodoCompletionReminder(sessionId, turnCount, interval = 5)` | 相同 active 会话两次提醒之间至少间隔指定轮数 |
| 记忆写回提醒 | `getEvolutionReminder(..., turnCount, state)` | 初始间隔乘 2，上限受配置限制；快照变化时推进间隔，不重置为初始 |
| 冷启动提醒 | `tryEnterColdStart(input, kind, cooldownOverrideMs, now)` | 默认 6 小时冷却，可按 per-provider policy 覆盖 |
| ask-user 政策提醒 | `decideAskUserReminders(..., historyTexts)` | 基于历史用户消息文本是否已含完整 block 判断，非内存计数 |
| 协作者变更、任务完成、Plugin 引用等 | Provider 各自根据输入数据计算 | Provider 内部决定是否返回非空字符串 |

这种设计让提醒不需要全局 cron，而是跟随 `turnCount` 自然增长，避免跨进程的定时漂移；同时通过 `effectiveInterval` 和 Apollo 策略覆盖，宿主仍可动态调整间隔数组。

**本节来源**
- [todo-state.ts:70-95](file://packages/agent-modules/system-reminder/src/todo-state.ts#L70-L95)
- [evolution.ts:90-154](file://packages/agent-modules/system-reminder/src/evolution.ts#L90-L154)
- [providers.ts:150-220](file://packages/agent-modules/system-reminder/src/providers.ts#L150-L220)
- [providers.ts:225-300](file://packages/agent-modules/system-reminder/src/providers.ts#L225-L300)
- [ask-user-reminders.ts:120-165](file://packages/agent-modules/system-reminder/src/ask-user-reminders.ts#L120-L165)

## 关键组件详解

### `Service`：构建提醒的核心编排器

`SystemReminderService` 的职责是确保一次提醒组装过程有序、可诊断、对宿主 IO 透明。它维护三个维度的会话级状态：

1. **轮次计数器**：`turnCounts` 用于 Provider 统计当前会话轮数。
2. **演进状态**：`memorySnapshots`、`nextMemoryReminderAt`、`memoryReminderGap` 等 Map 服务于记忆提醒的退避与快照比较。
3. **诊断与模型禁用**：当请求诊断或模型前缀禁用开启时，记录耗时与 Provider 明细。

构建流程要点：

- 先尝试解析目标模型，确定是否需要跳过普通提醒并只运行 critical Provider。
- 递增轮次。
- 调用 `collector.collect(session, msg, turnCount)` 获取 `SystemReminderInput`。
- 如果启用 skill-evolve 且命中禁用前缀，关闭 skill 提示与提案能力。
- 若 `activeTodoState` 存在，更新其 `lastUpdatedTurn`。
- 计算 evolution reminder。
- 根据 `frameworkType` 选择 Provider 链，并用 per-turn `systemReminders` 和 session-level `reminderAllowlist` 双重过滤。
- 依次执行 provider，记录非空 trim 后的文本。
- 最终以 `wrapSystemReminderBlocks` 输出统一包络。

```mermaid
flowchart TD
    Start(["buildReminder 入口"]) --> Preview["可选：dry run 解析模型<br/>设置 criticalOnly"]
    Preview --> Inc["递增 turnCount"]
    Inc --> Collect["collector.collect(session, msg, turnCount)"]
    Collect --> Gate{"skill-evolve 前缀禁用?"}
    Gate -->|是| DisableSkill["关闭 skill 提醒与提案"]
    Gate -->|否| ContinueA["继续"]
    DisableSkill --> ContinueA
    ContinueA --> UpdateTodo["更新 activeTodoState.lastUpdatedTurn"]
    UpdateTodo --> Evolution["getEvolutionReminder"]
    Evolution --> ResolveProviders["按 frameworkType 解析 Provider 链"]
    ResolveProviders --> Filter{"allowlist 与 sessionAllowlist 过滤"}
    Filter --> Exec["逐个调用 Provider.fn(data)"]
    Exec --> Trim{"输出非空?"}
    Trim -->|是| Append["追加到 blocks"]
    Trim -->|否| Skip["跳过该 Provider"]
    Append --> Diagnostics{"是否请求诊断"}
    Skip --> Diagnostics
    Diagnostics --> Wrap["wrapSystemReminderBlocks(blocks)"]
    Wrap --> End(["返回 text 与 diagnostic"])
```

**图源**
- [service.ts:80-200](file://packages/agent-modules/system-reminder/src/service.ts#L80-L200)
- [envelope.ts:10-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L10-L21)

**本节来源**
- [service.ts:31-200](file://packages/agent-modules/system-reminder/src/service.ts#L31-L200)

### `Registry`：Provider 注册、查询与优先级

`SystemReminderRegistry` 实现责任链风格注册表。注册方式分为四类：

| 方法 | 作用域 | 是否受 full-disable 影响 |
|---|---|---|
| `append(name, fn)` | 所有框架 | 受影响 |
| `appendCritical(name, fn)` | 所有框架 | 不受 full-disable 影响 |
| `appendFor(frameworkType, name, fn)` | 特定框架 | 受影响 |
| `appendCriticalFor(frameworkType, name, fn)` | 特定框架 | 不受 full-disable 影响 |

解析阶段，`resolve(frameworkType)` 返回默认列表加对应框架列表的拼接结果；`resolveCritical(frameworkType)` 会在整个解析结果中筛出 critical 项。这保证了“基础默认 Provider 优先、框架拓展紧随其后”，且 critical Provider 在全局 disabled 模型场景下仍可运行。

```mermaid
classDiagram
    class SystemReminderRegistry {
        -defaults : NamedProvider[]
        -perFramework : Map~AgentFrameworkType, NamedProvider[]~
        +append(name, provider) SystemReminderRegistry
        +appendCritical(name, provider) SystemReminderRegistry
        +appendFor(frameworkType, name, provider) SystemReminderRegistry
        +appendCriticalFor(frameworkType, name, provider) SystemReminderRegistry
        +resolve(frameworkType) NamedProvider[]
        +resolveCritical(frameworkType) NamedProvider[]
    }

    class NamedProvider {
        +name : string
        +fn : ReminderProviderFn
        +critical : boolean
    }

    class ReminderProviderFn {
        <<function type>>
        +call(input) string or undefined
    }

    SystemReminderRegistry --> NamedProvider : "存储"
    NamedProvider --> ReminderProviderFn : "包含"
```

**图源**
- [registry.ts:12-79](file://packages/agent-modules/system-reminder/src/registry.ts#L12-L79)
- [types.ts:105-120](file://packages/agent-modules/system-reminder/src/types.ts#L105-L120)

**本节来源**
- [registry.ts:12-79](file://packages/agent-modules/system-reminder/src/registry.ts#L12-L79)

### `Envelope`：统一消息封装结构

`envelope.ts` 不负责内容语义，只负责格式边界。约定为：

- 外层以 `<system-reminder>` 开头、`</system-reminder>` 结尾。
- 多个 inner block 之间用换行加空行分隔。
- `unwrapSystemReminder` 从已有文本两端去掉标签并 trimmed。
- `wrapSystemReminderBlocks` 接收一个 block 数组，始终产出规范格式。

注意：原文目标提到的“content、kind、deadline、priority”等字段并不是 envelope 的内部对象字段；本轮提醒的统一封包方式是纯字符串 XML-style block，而更细粒度的元信息（如诊断名、是否 fired、执行耗时、是否为 critical）通过 `ProviderDiagnostic` 与 `SystemReminderDiagnostic` 携带。

| 名称 | 含义 | 数据来源 |
|---|---|---|
| 顶层文本 | 完整 `<system-reminder>...</system-reminder>` | `envelope.wrapSystemReminderBlocks` |
| Provider 名称 | 形如 `xxxProvider`，过滤时去除 `Provider` 后缀 | `providers.stripProviderSuffix` |
| Fired | 该 Provider 是否产出可见文本 | service 内循环判定 |
| Output | Provider 输出的 trim 后文本 | service 内聚合 |
| DurationMs | Provider 执行毫秒时间 | service 内基于 `performance.now()` 计算 |
| Critical | 是否为 critical Provider | `registry.NamedProvider.critical` |

**本节来源**
- [envelope.ts:1-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L1-L21)
- [dependencies.ts:100-145](file://packages/agent-modules/system-reminder/src/dependencies.ts#L100-L145)
- [providers.ts:70-100](file://packages/agent-modules/system-reminder/src/providers.ts#L70-L100)
- [service.ts:150-200](file://packages/agent-modules/system-reminder/src/service.ts#L150-L200)

### `TodoState`：待办事项的持久化状态机

`todo-state.ts` 在进程内存中维护 `<session id, record>` 映射，而不是直接写入某个外部数据库。这是“轻量持久化状态机”：会话级存活、无需进程重启恢复，适合提醒节奏控制与摘要展示。

状态结构：

| 字段 | 类型 | 含义 |
|---|---|---|
| `total` | number | 本次快照中的 todo 总数 |
| `active` | number | 非 terminal 状态的 todo 数量 |
| `completed` | number | status 为 completed 的数量 |
| `cancelled` | number | status 为 cancelled 的数量 |
| `lastUpdatedTurn` | number 可选 | 最近一次更新所处的轮次 |
| `lastReminderTurn` | number 可选 | 最近一次输出待办完成提醒的轮次 |

行为规则：

- `summarizeTodoStatuses` 按 `completed` / `cancelled` / 其余分类计数。
- `updateTodoState` 当 total 为 0 或 active 为 0 时删除该会话记录；否则合并现有记录与 lastReminderTurn，保留上次提醒位置。
- `touchTodoStateTurn` 仅刷新 `lastUpdatedTurn`，不改变业务计数。
- `getTodoState` 返回去除了内部 `lastReminderTurn` 的纯摘要。
- `shouldInjectTodoCompletionReminder` 是冷却点：若无记录或未激活则跳过；若距上次提醒小于轮次间隔也跳过；通过则更新 `lastReminderTurn` 并返回摘要。
- `isTodoTerminal` 使用 `{ completed, cancelled }` 集合判定终态。
- `_resetTodoStateForTests` 清空测试内存。

```mermaid
stateDiagram-v2
    [*] --> 未初始化
    未初始化 --> 活跃 : "updateTodoState 出现 active>0"
    活跃 --> 活跃 : "轮次推进并记录 lastUpdatedTurn"
    活跃 --> 提醒等待 : "shouldInjectTodoCompletionReminder 达到轮次间隔"
    提醒等待 --> 活跃 : "记录 lastReminderTurn 并返回摘要"
    活跃 --> 终止 : "total=0 或 active=0"
    终止 --> [*] : "clearTodoState"
```

**图源**
- [todo-state.ts:1-95](file://packages/agent-modules/system-reminder/src/todo-state.ts#L1-L95)

**本节来源**
- [todo-state.ts:1-95](file://packages/agent-modules/system-reminder/src/todo-state.ts#L1-L95)

### `Evolution`：提醒类型的版本演进与迁移策略

`evolution.ts` 是 v3 版本下的记忆写回提醒逻辑。v3 移除了技能内联结晶提醒，把它迁移到每日摘要回推与 05:00 记忆清理多会话扫描路径。因此 `lastSkillReminderAt`、`nextSkillReminderAt`、`skillReminderGap` 仍保留在 `EvolutionState` 上，仅为了兼容旧签名编译期，不再参与当前分支。

演进策略重点：

- 首次调用时克隆当前 memory snapshot，并调用 `boundMap(memorySnapshots)` 防止 Map 无限增长。
- 初始间隔由 `EVOLUTION_CONFIG.MEMORY_REMINDER_INITIAL_INTERVAL` 提供。
- 当 `turnCount` 下降到上次点火之后，认为发生了上下文压缩，会重置退避起点。
- 若无 memory 变化，把间隔翻倍并封顶，然后推送提醒文案。
- 若有 memory 变化，则更新快照基线并按当前间隔前进，保留退避步调，不重置为初始间隔。
- `boundMap(map, max = MAX_MAP_SIZE)` 当 Map 超出 200 条时删除最早键，防止多会话长期运行积累过多条目。
- 快照比对只看 `maxMtime` 与 `files.length`，避免深度 diff 带来的成本。

```mermaid
flowchart TD
    Enter(["getEvolutionReminder"]) --> Snapshot{"是否存在 memorySnapshot?"}
    Snapshot -->|否| ReturnEmpty["返回 undefined"]
    Snapshot -->|是| Init{"首次记录 sessionId?"}
    Init -->|是| Clone["cloneMemorySnapshot<br/>并 boundMap"]
    Init -->|否| CheckTurn["计算 nextAt 与 currentGap"]
    Clone --> CheckTurn
    CheckTurn --> Compaction{"turnCount 低于上次点火?"}
    Compaction -->|是| Reset["重置下一次与间隔为初始值"]
    Compaction -->|否| Decide["取 effectiveNextAt"]
    Reset --> Decide
    Decide --> Fire{"turnCount >= effectiveNextAt?"}
    Fire -->|否| ReturnNone["返回 undefined"]
    Fire -->|是| Changed{"memory 是否变化?"}
    Changed -->|否| Backoff["gap *= 2 封顶<br/>更新 nextAt"]
    Changed -->|是| UpdateBase["更新快照基线<br/>推进 nextAt by activeGap"]
    Backoff --> Text["组装提醒文案"]
    UpdateBase --> ReturnText["返回文案或 undefined"]
    Text --> ReturnText
```

**图源**
- [evolution.ts:30-154](file://packages/agent-modules/system-reminder/src/evolution.ts#L30-L154)

**本节来源**
- [evolution.ts:1-154](file://packages/agent-modules/system-reminder/src/evolution.ts#L1-L154)

### Providers：提醒 Provider 组合装配

`providers.ts` 是本模块的业务中枢。它不仅导出单个 Provider，还集中实现了：

| 能力 | 说明 |
|---|---|
| 命名规范化 | `stripProviderSuffix` 去掉 `Provider` 后缀，使 Apollo `reminder_name` 与 registry name 可对照 |
| 策略覆盖查找 | `findReminderPolicy(input, providerName)` 在 per-turn allowlist 中找到策略条目 |
| 有效间隔 | `effectiveInterval(level, override, defaultIntervals)` 将 Apollo 覆盖或默认数组转成实际 ms |
| 毫秒转换 | `effectiveMs` 与 `effectiveMsOr` 处理 wire protocol 的 `number \| string` |
| 冷启动冷却 | `tryEnterColdStart` 基于会话 + kind 打 key，默认 6 小时窗口 |
| 受众筛选 | `isColdStartAudience` 限定 orchestrator 与手动创建 agent |
| 内置 Provider 导出 | agentContext、peersUpdate、personaMissing、bootstrap、worktreeReminder、teamMemory、relevantMemory、userMemoryUpdate、agentMemoryUpdate、memorySummaryUpdate、dailyMemoryUpdate、identityUpdate、configUpdate、inboundMeta、activePlan、skillEvolutionChannels、asyncAudit、mediaOutput、secretEnv、taskCompletion、boardNudge 等 |

策略来源有三层：

1. **Per-turn allowlist**：由宿主 DataCollector 填入 `input.systemReminders`，是 Apollo IDL field 19 的严格白名单。
2. **Session allowlist**：`session.reminderAllowlist` 可进一步限制某个会话只运行特定 name 的 Provider。
3. **Critical Provider 豁免**：当模型禁用触发全量 disable 时，只有 `critical: true` 的 Provider 仍会运行。

Provider 的输出经过 trim 后才进入 blocks；空字符串或不返回值被视为“不产生提醒”。

**本节来源**
- [providers.ts:40-130](file://packages/agent-modules/system-reminder/src/providers.ts#L40-L130)
- [providers.ts:150-220](file://packages/agent-modules/system-reminder/src/providers.ts#L150-L220)
- [providers.ts:225-300](file://packages/agent-modules/system-reminder/src/providers.ts#L225-L300)
- [service.ts:160-200](file://packages/agent-modules/system-reminder/src/service.ts#L160-L200)

### Blocks：各类提醒区块构造器

`blocks.ts` 是纯函数区块库，不包含运行时 IO。它负责把环境信息、团队信息、计划信息、待办进度、Plugin 能力、异步审计、媒体输出、密钥环境变量等渲染成结构化片段。

值得注意的设计点：

- Peer 列表经过聚合与裁剪，排除 worktrees agent 与会话结束或出错会话，每 agent 最多显示 5 个，其余以 “... and N more” 表示。
- `<agent-context>` 区分 cloud 与 local 场景，cloud 下省略一些本地路径字段，并把 peers 指针替换为 `mavis({ command: "session list", ... })` 用法。
- 某些大段 peer、imported agents 已由行内展开改为精简指针，以降低首条消息的 token 浪费。
- `formatPeersAggregated`、`buildAgentContextBlock`、`buildSlimAgentContextBlock`、`buildPeersUpdateBlock`、`buildTaskCompletionReminderBlock`、`buildAsyncAuditBlock`、`buildMediaOutputReminderBlock`、`buildBoardNudgeBlock` 等都单独导出，便于云侧或测试直接渲染。

**本节来源**
- [blocks.ts:25-200](file://packages/agent-modules/system-reminder/src/blocks.ts#L25-L200)
- [index.ts:95-150](file://packages/agent-modules/system-reminder/src/index.ts#L95-L150)

### Collaborators：宿主协作装配点

`collaborators.ts` 暴露 `SystemReminderHostUtils`，目前只记录可选的默认 NudgeRegistry。它的意图是保持宿主其他 agent-module 子系统设置的对称性：既有构造函数注入的主路径，也有面向测试与辅助工具的 module-scope 默认值。

公开 API：

- `configureSystemReminderHost(opts)`：幂等覆盖默认值，`nudgeRegistry` 缺省时保留上次注册。
- `getDefaultNudgeRegistry()`：供测试与下游 helper 获取同一实例，没有时返回 null。
- `_resetSystemReminderHostForTests()`：清空测试默认值。

**本节来源**
- [collaborators.ts:1-50](file://packages/agent-modules/system-reminder/src/collaborators.ts#L1-L50)

### Ask User Reminders：与 ask-user 工具的联动

`ask-user-reminders.ts` 负责两类提醒：

1. **`<ask-user-policy>` 声明**：声明 `block` / `skip` / `auto` / `goal-skip` 哪种策略在当前上下文中生效。
2. **`<ask-user-guidance>` 引导**：给托管模型提供问题时机、选项长度、推荐项等实践建议。

关键行为：

- 这两个块会被放入用户消息前缀，因此会持久在对话历史里。模块不应每次轮次重复注入，而是检查历史是否已包含完整 block 文本。
- 策略文本必须一字不改地保持不变，否则历史记录匹配会失败并引发一次性重注入。
- `findLatestAskUserPolicyDeclaration` 从最近的历史文本逆向搜索完整 block，选出偏移最大的策略。
- `hasAskUserGuidance` 按完整 guidance 文本做存在性匹配。
- `decideAskUserReminders` 返回 `AskUserReminderDecision`，其中包含 policy 与 guidance 的注入标记、reason 码与 effective 策略。
- 若本轮 tool catalog 中没有 `ask_user`，两者都返回 no-op 决策，reason 为 `no-ask-user-tool`。
- Managed 模型才注入 guidance；BYOK 依赖共享工具描述。

**本节来源**
- [ask-user-reminders.ts:1-200](file://packages/agent-modules/system-reminder/src/ask-user-reminders.ts#L1-L200)

### Plugin Reference：插件引用提醒的特殊加载方式

`plugin-reference.ts` 以“插件声明 + 能力库存”的方式工作，而非把每个 plugin 硬编码进 registry。

核心能力：

- `detectPluginReferencesForMessages(messages, fallbackText, plugins)` 从用户消息或 fallback 文本中解析 `@Plugin` 引用，要求以空白分隔，避免误识别邮件地址或前缀。
- `buildPluginReferenceReminder(plugins, unavailablePluginIds, options)` 为每个选出的 plugin 生成 `<selected-plugin>` 块，包含 app CLI providers、App tools、MCP tools、host tools 与 skills。
- PTC 场景下，tool_search 能力走 `run_code`，普通场景走 `mcp_invoke`，文本会通过 `toolSearchAccess(ptc)` 区分。
- 对于 host capability unavailable 的 plugin，还提供 `hostCapabilityUnavailablePluginIds` 与 `hostCapabilityDelegablePluginIds` 两类细分文案：用户自己未启用 vs 可由子任务委托启用。
- 为避免上下文爆炸，最多输出 8 个 selected plugin 与 8 个 unavailable 条目；剩余部分以 `omitted` 标志说明，并使用 `remaining` 字节预算截断。
- 每个 plugin 块超过 4096 字符时会缩减为只保留 name 与 display_name 的提示行。

这种方式使 system-reminder 包不必了解每个插件包的实际加载路径；宿主只需准备 EffectivePluginCapabilityInventory 列表，并把 detect + build 流程接入提醒组装。

**本节来源**
- [plugin-reference.ts:1-200](file://packages/agent-modules/system-reminder/src/plugin-reference.ts#L1-L200)

### MCode Tools Master Reminder：MCode Tools master 可用性提醒

`mcode-tools-master-reminder.ts` 是独立提醒源，不经过常规 Provider chain 的业务过滤，因为它本质上是“全局 App/Connector 使用约定”，应随 enabled 开关整体切换。

它提供两个入口：

- `buildMcodeToolsMasterReminderBlock(enabled): string`：返回包含 Bash + mcode-tools connector 发现的完整指引，或不可用提示。
- `withMcodeToolsMasterReminder({ reminderText, modelID, enabled }): string | undefined`：把现有的 `<system-reminder>` 内容与 App 指引合并，保证包裹在正确标签内。

注意事项：

- 不可用分支不会告诉模型自行假设 direct-tool fallback，只会说明 App 工具需要通过 Bash 的 mcode-tools 获取。
- enabled 通常由宿主根据是否加载了 mcode-tools-master Skill 及进程可用性判断；包内不做进程探测。
- 该模块依赖 `envelope.unwrapSystemReminder` 与 `wrapSystemReminderBlocks` 保证多次调用也不会嵌套或丢失外层标签。

**本节来源**
- [mcode-tools-master-reminder.ts:1-32](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts#L1-L32)
- [envelope.ts:10-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L10-L21)

### Agent Extension：在 agent-extension 中的注入位置

`packages/agent-extension/src/system-reminder.ts` 不创建服务，只提供装配桥。

适配器定义：

| 属性 | 含义 |
|---|---|
| `id` | 默认 `'system-reminder'`，可被 `options.id` 覆盖 |
| `description` | 默认说明文本，可被 `options.description` 覆盖 |
| `init(pi)` | 调用 `pi.registerReminderProvider`，把服务计算结果转换为 `{ content }` |
| `resolveContext(ctx)` | 把 `TurnAssemblyCtx` 转为 `SessionInfo + MessageRequest`，无法取得时为 null |
| `onDiagnostic` | 可选回调，只在 `withDiagnostic: true` 时调用 |

扩展明确不写入 `AssemblyResult.userPromptPrefix`，而是尊重 SPI 的 `registerReminderProvider` 语义，由 host 把 reminders 按 `AssemblyResult.reminders` 注入 assembler 顺序。

**本节来源**
- [system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)

## 依赖关系分析

system-reminder 包对外部 runtime 的唯一约束是 `dependencies.ts` 中的结构化接口。这些接口的目的是让“IO 重的宿主逻辑留在宿主”，从而让包可被不同 host 满足而不形成反向导入。

```mermaid
graph LR
    Service["SystemReminderService"] --> Types["types.ts"]
    Service --> Dependencies["dependencies.ts"]
    Service --> Evolution["evolution.ts"]
    Service --> Todo["todo-state.ts"]
    Service --> Registry["registry.ts"]
    Service --> Envelope["envelope.ts"]
    Registry --> Providers["providers.ts"]
    Providers --> Blocks["blocks.ts"]
    Providers --> Dependencies
    Providers --> Types
    Providers --> Evolution
    Providers --> Todo
    BlockExports["blocks 导出"] --> Types
    Index["index.ts"] --> All["全部导出汇总"]
    All --> Service
    All --> Registry
    All --> Providers
    All --> Blocks
    All --> Evolution
    All --> Todo
    All --> AskUser["ask-user-reminders.ts"]
    All --> PluginRef["plugin-reference.ts"]
    All --> Mcode["mcode-tools-master-reminder.ts"]
    All --> Envelope
    All --> Collaborators["collaborators.ts"]
```

**图源**
- [index.ts:20-178](file://packages/agent-modules/system-reminder/src/index.ts#L20-L178)
- [dependencies.ts:1-169](file://packages/agent-modules/system-reminder/src/dependencies.ts#L1-L169)

### 依赖契约总览

| 接口 | 所有者 | 用途 | 是否可缺失 |
|---|---|---|---|
| `DataCollector.collect` | 宿主 | 每轮拉取 session、workspace、memory、topic、plan 等数据 | 不能缺失，构造后必填 |
| `DataCollector.onSessionRemoved` | 宿主 | 会话结束时释放 per-session 资源 | 不能缺失 |
| `NudgeRegistry.get` / `clear` | 宿主 | board nudge Provider 读清待办 | Provider 依赖，缺失会导致相关 Provider 失败 |
| `Logger.warn/info/error` | 宿主 | 服务与 Provider 的日志 | 不能缺失 |
| `LogContext.traceId` | 宿主 | 请求链路追踪 | 不能缺失 |
| `ReminderConfig.disableModelPrefixes` | 宿主 | 控制模型预览与 skill 提醒门控 | 可以空数组 |
| `DateFormatter(ts)` | 宿主 | 本地时区日期渲染 | Provider 需要时使用 |
| `ModelSelector.resolveForSend` | 宿主 | dry-run 模型预览 | 仅在 needPreview 时必填 |

**本节来源**
- [dependencies.ts:27-169](file://packages/agent-modules/system-reminder/src/dependencies.ts#L27-L169)

### 内部耦合特征

- `providers.ts` 与 `blocks.ts`、`todo-state.ts`、`evolution.ts` 强耦合：多数 Provider 需要调用 block builder 与冷却/进度工具。
- `service.ts` 是唯一知道如何按 `frameworkType`、`systemReminders`、`reminderAllowlist` 过滤的编排者。
- `index.ts` 集中导出公共 API，避免消费方散落 import。
- `mcode-tools-master-reminder.ts` 和 `plugin-reference.ts` 相对独立，它们通过 `envelope.ts` 与主流程保持松耦合。
- 包没有运行时 logger 依赖，也不直接 import agent-runtime 内部模块，符合设计文档中“framework-agnostic”的定位。

**本节来源**
- [index.ts:1-60](file://packages/agent-modules/system-reminder/src/index.ts#L1-L60)
- [service.ts:1-30](file://packages/agent-modules/system-reminder/src/service.ts#L1-L30)
- [mcode-tools-master-reminder.ts:1-10](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts#L1-L10)
- [plugin-reference.ts:1-5](file://packages/agent-modules/system-reminder/src/plugin-reference.ts#L1-L5)

## 性能与可靠性特性

### 提醒间隔与冷却时间

| 场景 | 默认行为 | 可配置项 |
|---|---|---|
| 待办完成提醒 | 默认每 5 轮检查一次，未达间隔则跳过 | `interval` 参数与 `lastReminderTurn` |
| 记忆写回提醒 | 初始间隔来自 `EVOLUTION_CONFIG`；未命中时间隔翻倍并封顶 | `MEMORY_REMINDER_INITIAL_INTERVAL`、`MEMORY_REMINDER_MAX_INTERVAL` |
| 冷启动提醒 | 默认 6 小时 | `COLD_START_COOLDOWN_MS` 与 provider policy 的 `cooldown_ms` |
| 策略覆盖 | 支持 `override` 数组，按 level 取区间 | `effectiveInterval`、Apollo `ReminderPolicyEntry.intervals` |
| 阻塞型毫秒覆盖 | `number \| string` 安全转换 | `effectiveMs`、`effectiveMsOr` |

### 资源保护机制

- 记忆快照 Map 上限 200 条，通过 `boundMap` 淘汰最旧会话。
- Provider 输出在进入 blocks 前 `trim()`，空输出不计入。
- Plugin 引用提醒只取最多 8 个 selected plugin、8 个 unavailable 条目，并以 12288 字节预算做 final bounded。
- 单 plugin 块超过 4096 字节时降级为最小提示，避免超长上下文导致后续截断。
- 模型禁用路径通过 `criticalOnly` 短路大部分 Provider，减少无效 IO 与分析开销。
- 诊断计时只在 `withDiagnostic === true` 时累积 `performance.now()`。

**本节来源**
- [evolution.ts:20-30](file://packages/agent-modules/system-reminder/src/evolution.ts#L20-L30)
- [evolution.ts:90-154](file://packages/agent-modules/system-reminder/src/evolution.ts#L90-L154)
- [providers.ts:30-45](file://packages/agent-modules/system-reminder/src/providers.ts#L30-L45)
- [providers.ts:150-220](file://packages/agent-modules/system-reminder/src/providers.ts#L150-L220)
- [plugin-reference.ts:100-200](file://packages/agent-modules/system-reminder/src/plugin-reference.ts#L100-L200)
- [service.ts:80-140](file://packages/agent-modules/system-reminder/src/service.ts#L80-L140)

## 常见问题排查

### 重复触发

常见原因：

- Provider 未实现冷却逻辑。若某 Provider 每次都返回固定文本且没有基于 `turnCount`、`env.sessionId` 或 `now` 的判断，就会出现每轮重复。
- 冷启动提醒被错误放开。`tryEnterColdStart` 依赖 `sessionId` 或 `agentName` 作为 key；如果 input env 为空，key 回退到 agentName，同 agent 的不同会话可能共用冷却。
- Todo 提醒没有更新 `lastReminderTurn`。只有 `shouldInjectTodoCompletionReminder` 成功时才应视为已提醒；Provider 应使用该返回值而非自己的内部计数器。
- ask-user 策略检测使用的是完整 block 文本匹配，如果宿主改动了文案，会把历史所有会话误判为“缺失”，造成一次性大批量重注入。

定位方法：

- 开启 `withDiagnostic: true`，查看 `providerDiagnostics[].fired` 与 `durationMs`，确认哪些 Provider 每轮都在输出。
- 打印 `stripProviderSuffix` 后的 name，确认 Apollo allowlist 与实际注册的 name 一致。
- 对冷启动类提醒，增加 `now` 固定注入点以便测试判断时间差。

**本节来源**
- [providers.ts:150-220](file://packages/agent-modules/system-reminder/src/providers.ts#L150-L220)
- [todo-state.ts:70-95](file://packages/agent-modules/system-reminder/src/todo-state.ts#L70-L95)
- [ask-user-reminders.ts:115-170](file://packages/agent-modules/system-reminder/src/ask-user-reminders.ts#L115-L170)
- [service.ts:150-200](file://packages/agent-modules/system-reminder/src/service.ts#L150-L200)

### 提醒未显示

常见原因：

- `resolveContext(ctx)` 返回 null。扩展适配器在 null 时直接返回 null，不调用服务。
- `data.systemReminders` 为严格空数组，cloud-runtime 下所有非 critical Provider 都会被 allowlist 过滤器丢弃。
- `session.reminderAllowlist` 不含该 Provider 的 stripped name。
- Provider 返回空字符串或 undefined。
- 模型命中 `disableSrModels`，服务进入 `criticalOnly`，非 critical Provider 被跳过。
- 输出被外层 trim 成空后未进入 blocks。
- 模板中 `<system-reminder>` 未被 host 注入或被上层处理器删掉。

定位方法：

- 先确认 `resolved !== null`，再确认 `baseProviders` 与 `allowedNames`、`sessionAllowlist` 三者交集。
- 使用 `withDiagnostic` 查看 `providers[].output`。
- 若怀疑模型禁用，检查 `disableSrModels`、`disableModelPrefixes`、`modelSelectionService.dryRun` 返回值。
- 对外部块，用 `unwrapSystemReminder` 验证是否被正确剥离后再二次封装。

**本节来源**
- [system-reminder.ts:60-96](file://packages/agent-extension/src/system-reminder.ts#L60-L96)
- [service.ts:110-200](file://packages/agent-modules/system-reminder/src/service.ts#L110-L200)
- [envelope.ts:10-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L10-L21)

### Provider 初始化失败

常见原因：

- `collect` 抛出异常未被上游捕获。service 内部 catch 的是模型预览异常，Provider 执行异常应由宿主 TurnAssembly 处理。
- `DataCollector` 缺失或返回缺少必需字段的 `SystemReminderInput`。
- `logger` 未注入时，任何 logging Provider 调用都会失败。
- NudgeRegistry 未传入，board nudge Provider 读不到 pending nudge。
- Provider 在构造时访问宿主未就绪资源，例如 plugin inventory 尚未装载。
- Apollo allowlist 使用带 `Provider` 后缀的名称，但服务与 `findReminderPolicy` 都使用 stripped name。

定位方法：

- 在 `createDefaultRegistry()` 后逐步追加 Framework-specific Provider，缩小故障 Provider。
- 检查 `stripProviderSuffix` 后的 name 是否与 Apollo entry 完全一致。
- 为每个 Provider 输出 `name + fired + durationMs` 的诊断项，结合宿主日志 traceId 追踪。
- 用 `_reset*ForTests` 系列辅助方法隔离冷启动、Memory skill、async audit、media output、secret env、todo 等内存状态。

**本节来源**
- [service.ts:90-130](file://packages/agent-modules/system-reminder/src/service.ts#L90-L130)
- [providers.ts:60-130](file://packages/agent-modules/system-reminder/src/providers.ts#L60-L130)
- [index.ts:60-120](file://packages/agent-modules/system-reminder/src/index.ts#L60-L120)

### 与 agent-extension 注入相关的配置核对

| 关注点 | 正确行为 |
|---|---|
| 扩展 id | 默认 `system-reminder`，可通过 `options.id` 覆盖 |
| 上下文解析 | 找不到 SR 上下文时应返回 null，而不是抛错 |
| 诊断回调 | 只在 `withDiagnostic` 为 true 时收到诊断 |
| 返回值 | 有 text 时返回 `{ content }`；无 text 时返回 null |
| 不要改写 userPromptPrefix | 提醒通过 `registerReminderProvider` 发出 |

**本节来源**
- [system-reminder.ts:50-96](file://packages/agent-extension/src/system-reminder.ts#L50-L96)

## 结论

`system-reminder` 包用一个清晰的分层解决了“周期性提醒”的真实需求：不是靠全局定时器，而是围绕会话轮次、冷却间隔、策略覆盖与框架类型来驱动。`service.ts` 是中心编排器，`registry.ts` 提供可扩展的责任链，`envelope.ts` 保证消息边界稳定，`todo-state.ts` 维护轻量状态机，`evolution.ts` 承担记忆提醒的版本演进与退避，`providers.ts` 与 `blocks.ts` 承载业务提醒，`ask-user-reminders.ts`、`plugin-reference.ts` 与 `mcode-tools-master-reminder.ts` 处理三类高关注度、需独立文案与加载方式的能力。

在实际使用中，最容易出问题的地方是 allowlist 名称后缀、冷启动冷却 key、模型禁用路径下的 critical 优先级，以及 ask-user / plugin 引用文案变化导致的“一次性大量重注入”。使用 `withDiagnostic`、`effectiveInterval`、`findReminderPolicy` 和测试 reset helper，可以把这些问题定位到具体的 Provider 与输入数据结构上。