# Agent Extensions 横切扩展点

<cite>
**本文引用的文件**   
- [packages/agent-runtime/src/index.ts](file://packages/agent-runtime/src/index.ts)
- [packages/agent-runtime/src/api.ts](file://packages/agent-runtime/src/api.ts)
- [packages/agent-runtime/src/types.ts](file://packages/agent-runtime/src/types.ts)
- [packages/agent-runtime/src/registry.ts](file://packages/agent-runtime/src/registry.ts)
- [packages/agent-runtime/src/resolve.ts](file://packages/agent-runtime/src/resolve.ts)
- [packages/agent-runtime/src/factories.ts](file://packages/agent-runtime/src/factories.ts)
- [packages/agent-core/src/tools/define.ts](file://packages/agent-core/src/tools/define.ts)
- [packages/agent-core/src/tools/bind.ts](file://packages/agent-core/src/tools/bind.ts)
- [packages/agent-core/src/tools/builtin-defs.ts](file://packages/agent-core/src/tools/builtin-defs.ts)
- [packages/agent-core/src/tools/input-validation.ts](file://packages/agent-core/src/tools/input-validation.ts)
- [packages/agent-core/src/tools/result-error.ts](file://packages/agent-core/src/tools/result-error.ts)
- [packages/agent-extension/src/context-manager.ts](file://packages/agent-extension/src/context-manager.ts)
- [packages/agent-extension/src/system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)
- [packages/agent-extension/src/permission.ts](file://packages/agent-extension/src/permission.ts)
- [packages/agent-extension/src/skills.ts](file://packages/agent-extension/src/skills.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言

`@mavis/agent-runtime` 是 `@mavis/agent-core` 之上的可插拔扩展层。它对外暴露 `createAgentRuntime(opts)`、`Registry`、`resolveExtensions()` 以及若干工厂，对扩展作者暴露 `ExtensionAPI`、`ModelContextAssemblyCtx`、`TurnAssemblyCtx`、工具贡献模型和钩子事件契约；对内由 `Registry` 负责：

- 读取 host 的 `{ base, additions, overlays, profile }`；
- 通过 `resolveExtensions` 计算最终加载顺序；
- 从 overlay 中读取 per-profile `param`；
- 调用 `initExtensions(extensions)` 在初始化窗口内收集扩展贡献；
- 通过 `assembleTurn(ctx)` 产出被收窄为 `AgentRuntime` 能力的注册表，并隐藏 owner-scoped `registerTool` 等生命周期内方法。

设计文档中的关键约束包括：扩展之间不允许相互 import；`assembleTurn` 只做装配，不直接构造 host 的 turn 执行输入；`Registry` 只做内存状态，持久化（如 `extensionOverrides`）由 host 负责；扩展顺序由 host 装配顺序决定。

## 项目结构

`@mavis/agent-runtime` 将入口、类型、实现与装配算法拆分到多个模块：

| 文件 | 职责 |
|---|---|
| [packages/agent-runtime/src/index.ts](file://packages/agent-runtime/src/index.ts) | 重新导出运行时入口、工厂、`Registry`、`resolveExtensions` 及 core 工具引用 |
| [packages/agent-runtime/src/api.ts](file://packages/agent-runtime/src/api.ts) | `createAgentRuntime(opts)`，拼装扩展、读 overlay param、运行初始化并返回收窄后的 `AgentRuntime` |
| [packages/agent-runtime/src/types.ts](file://packages/agent-runtime/src/types.ts) | 上下文、贡献类型、钩子命名、API 与运行时界面 |
| [packages/agent-runtime/src/registry.ts](file://packages/agent-runtime/src/registry.ts) | `Registry`：生命周期状态、owner-scoped API、扩展快照、装配与钩子适配 |
| [packages/agent-runtime/src/resolve.ts](file://packages/agent-runtime/src/resolve.ts) | `resolveExtensions(base, additions, overlays, profile)` 的禁用、启用、替换与冲突检测算法 |
| [packages/agent-runtime/src/factories.ts](file://packages/agent-runtime/src/factories.ts) | `createToolExtension`、`createHookExtension`、`createPromptExtension`、`createReminderExtension`、`createExtension` |

内置适配器位于 `@mavis/agent-extension`，例如 [packages/agent-extension/src/context-manager.ts](file://packages/agent-extension/src/context-manager.ts)、[packages/agent-extension/src/system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)、[packages/agent-extension/src/permission.ts](file://packages/agent-extension/src/permission.ts) 和 [packages/agent-extension/src/skills.ts](file://packages/agent-extension/src/skills.ts)。

```mermaid
graph TB
    Host["Host 进程"] --> Runtime["createAgentRuntime"]
    Runtime --> Resolve["resolveExtensions"]
    Resolve --> Registry["Registry"]
    Registry --> Init["initExtensions"]
    Init --> Ext1["扩展 A"]
    Init --> Ext2["扩展 B"]
    Init --> ExtN["扩展 N"]
    Runtime --> AgentRuntime["AgentRuntime"]
    AgentRuntime --> Assemble["assembleModelContext / assembleTurn"]
    Assemble --> Registry
```

**图示来源**   
- [packages/agent-runtime/src/api.ts:15-29](file://packages/agent-runtime/src/api.ts#L15-L29)
- [packages/agent-runtime/src/resolve.ts:19-28](file://packages/agent-runtime/src/resolve.ts#L19-L28)
- [packages/agent-runtime/src/registry.ts:145-174](file://packages/agent-runtime/src/registry.ts#L145-L174)

**本节来源**   
- [packages/agent-runtime/src/index.ts:1-80](file://packages/agent-runtime/src/index.ts#L1-L80)
- [packages/agent-runtime/src/api.ts:1-29](file://packages/agent-runtime/src/api.ts#L1-L29)

## 核心组件

### 运行时装配入口

host 通过 `createAgentRuntime({ base, additions, overlays, profile })` 创建运行时。该函数首先用 `resolveExtensions` 把基础扩展、新增扩展、overlay 覆盖与 profile 合并成最终列表，再根据 profile 从 `overlays` 取 `param` 传给 `Registry`，随后立即调用 `initExtensions`，最后把内部 `Registry` 收窄为外部 `AgentRuntime`。

`AgentRuntime` 只暴露 `assembleModelContext`、`assembleTurn`、`setEnabled`、`listExtensions` 与 `disposeSession`；主机看不到 `registerTool` 这类仅在 `ExtensionAPI` 初始化窗口有效的 owner-scoped 能力。

**本节来源**   
- [packages/agent-runtime/src/api.ts:15-29](file://packages/agent-runtime/src/api.ts#L15-L29)
- [packages/agent-runtime/src/types.ts:393-428](file://packages/agent-runtime/src/types.ts#L393-L428)

### 扩展解析器

`resolveExtensions` 按固定顺序构建最终加载清单，并把顺序作为 handler 执行顺序：

| 阶段 | 行为 |
|---|---|
| 第 0 步 | 把 `base` 与 `additions` 拼成一个 id → 扩展映射；重复 id 立刻报错 |
| 第 1 步 | 以 `base` 为初始结果 |
| 第 2 步 | `disable` 必须存在于 `base`，否则报错 |
| 第 3 步 | `enable` 不得同时出现在 `disable`；id 必须在 `additions` pool 中；按 `additions` 数组顺序追加 |
| 第 4 步 | `replace` 使用替换前列表定位目标，保留位置；target 不存在或 replacement 不在 pool 则报错 |
| 最后 | 扫描最终结果去重，防止替换产生新冲突 |

若指定了 profile 却没有对应 overlay，函数返回 `base` 的浅拷贝；这使没有 overlay 的 host 仍可正常工作。

```mermaid
flowchart TD
    Start(["resolveExtensions"]) --> Pool["合并 base + additions<br/>检查 id 唯一性"]
    Pool --> Overlay{"存在 overlays[profile] ?"}
    Overlay -->|否| BaseOnly["返回 base 副本"]
    Overlay -->|是| Disable["遍历 disable<br/>必须来自 base"]
    Disable --> EnableCheck{"enable 集合校验"}
    EnableCheck --> Conflict{"同一 id 既 enable 又 disable ?"}
    Conflict -->|是| Fail["抛出冲突错误"]
    Conflict -->|否| Missing{"id 是否存在于 additions ?"}
    Missing -->|否| Fail
    Missing -->|是| Append["按 additions 顺序追加 enabled"]
    Append --> Replace["按替换表映射 target 到 replacement"]
    Replace --> FinalUnique["扫描最终结果去重"]
    FinalUnique --> Return(["返回 final list"])
```

**图示来源**   
- [packages/agent-runtime/src/resolve.ts:19-102](file://packages/agent-runtime/src/resolve.ts#L19-L102)

**本节来源**   
- [packages/agent-runtime/src/resolve.ts:1-102](file://packages/agent-runtime/src/resolve.ts#L1-L102)

### 注册表与 Owner-Scoped ExtensionAPI

`Registry` 维护四个生命周期状态：

| 状态 | 含义 |
|---|---|
| `new` | 构造完成，尚未初始化；允许首次 `initExtensions` |
| `initializing` | 正在按顺序执行 `ext.init(ownerApi)`；当前扩展拥有活跃的 `activeLoaded` |
| `ready` | 所有扩展初始化成功；允许 `assembleTurn`、`setEnabled`、`listExtensions`、`disposeSession` |
| `failed` | 某次 init 抛错；清空已注册扩展并拒绝后续 init |

每次 `ext.init(ownerApi)` 会设置 `activeLoaded`，并在 finally 中恢复为 `null`。这样任何非活跃 owner 调用 `pi.registerXxx` 都会失败；重复初始化、并发 init 和部分泄漏贡献都被阻止。

`createExtensionApi(owner)` 生成 owner-scoped 代理对象，其 `params` 来自 overlay param；`registerTool`、`contributeSystemPrompt`、`contributeUserPromptPrefix`、`registerReminderProvider`、`on` 最终都落入对应 `private registerXxx(owner, ...)` 方法，并由 `assertActiveOwner` 校验当前是否在 `initializing` 且是否属于 `owner`。

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Initializing : "initExtensions"
    Initializing --> Ready : "所有 ext.init 成功"
    Initializing --> Failed : "任意 ext.init 抛错"
    Failed --> Failed : "initExtensions 禁止再次调用"
    Ready --> Ready : "assembleTurn / setEnabled / listExtensions / disposeSession"
```

**图示来源**   
- [packages/agent-runtime/src/registry.ts:92-174](file://packages/agent-runtime/src/registry.ts#L92-L174)

**本节来源**   
- [packages/agent-runtime/src/registry.ts:92-290](file://packages/agent-runtime/src/registry.ts#L92-L290)

## 架构总览

扩展 SPI 的核心交互分为三个阶段：

1. **装载阶段：** host 调用 `resolveExtensions` 得到最终扩展顺序；`Registry` 为每个扩展分配 owner，并在 `init` 窗口里接受贡献。
2. **装配阶段：** `assembleModelContext(ctx, seed?)` 产出系统提示前缀与工具；`assembleTurn(ctx, seed?)` 追加用户提示前缀、提醒提供者输出、step 级钩子和 turn 生命周期 handler。
3. **执行阶段：** host 的 turn runner 取得 `AssemblyResult` 后自行组装 turn 输入；注册表不再参与。

```mermaid
sequenceDiagram
    participant Host as "Host"
    participant API as "createAgentRuntime"
    participant Resolve as "resolveExtensions"
    participant Reg as "Registry"
    participant Ext as "扩展"

    Host->>API: "{ base, additions, overlays, profile }"
    API->>Resolve: "解析最终扩展清单"
    Resolve-->>API: "ordered extensions"
    API->>Reg: "new Registry(params)"
    API->>Reg: "initExtensions(extensions)"
    Reg->>Ext: "ext.init(ownerApi)"
    Ext->>Reg: "registerTool / contribute / on"
    API-->>Host: "AgentRuntime"
    Host->>Reg: "assembleTurn(ctx)"
    Reg->>Reg: "snapshot extension states"
    Reg-->>Host: "AssemblyResult"
```

**图示来源**   
- [packages/agent-runtime/src/api.ts:15-29](file://packages/agent-runtime/src/api.ts#L15-L29)
- [packages/agent-runtime/src/resolve.ts:19-28](file://packages/agent-runtime/src/resolve.ts#L19-L28)
- [packages/agent-runtime/src/registry.ts:306-472](file://packages/agent-runtime/src/registry.ts#L306-L472)

## 详细组件分析

### 扩展装配上下文

`ModelContextAssemblyCtx` 是扩展能看到的**最小有界投影**，不包含 `eventWriter`、`llm`、`signal`、`toolContext` 等 host 所有权字段。它提供：

| 字段 | 用途 |
|---|---|
| `sessionId` | 所属会话 |
| `turnId` | 当前轮次 |
| `agentName` | 所属 agent |
| `workspaceDir` | 工作区目录 |
| `agentConfig` | 仅声明为 `Readonly<unknown>`，保持 host schema 中立 |
| `model` | 同样保持中立，需要具体字段时扩展自行断言 |
| `history` | pi runtime 的历史消息投影 |
| `userInput` | 可选的用户输入贡献 |
| `turnIntent` | 脱敏的产品意图 |
| `plan` | plan mode 下提供 canonical path |
| `sessionOrigin` | 记录 session 非用户侧来源 |
| `directUserInput` | 前台用户动作 |
| `nextStepSessionEligible` | 下一轮 eligible 条件 |
| `nextStepEligible` | 是否可显示下一轮卡片 |
| `nextStepUnattended` | 无人值守触发 |
| `nextStepReplyOnly` | 交互式通道只能回复文本 |
| `promptRead` | 可选的动态模板快照 |

`TurnAssemblyCtx` 继承它，并要求 `userInput` 必填，同时增加 `sendsUserMessage` 与 `outputContract`。`sendsUserMessage` 告诉扩展本轮宿主是否真的投递用户消息；续跑场景不会附加消息，因此前缀处理器必须读取该标记而非假设每轮都有入站消息。`outputContract` 携带 host 捕获的输出需求，不含凭证或可变运行时配置。

`UserMessageContribution` 只提供只读 `text`，避免扩展拿到原始 ingress provenance 或传输元数据。`TurnIntent` 只提供 `kind` 与可选属性，让扩展可以在收到精简产品意图的前提下激活显式工作流。

**本节来源**   
- [packages/agent-runtime/src/types.ts:44-176](file://packages/agent-runtime/src/types.ts#L44-L176)

### 工具贡献模型

工具链涉及三个层次：定义层、绑定层与运行时注册层。

| 类型 | 位置 | 作用 |
|---|---|---|
| `defineRuntimeTool(tool)` | [packages/agent-core/src/tools/define.ts](file://packages/agent-core/src/tools/define.ts) | 把平台级 `name`、`schema`、`execute` 等封装为 `RuntimeTool` |
| `bindTool(def)` | [packages/agent-core/src/tools/bind.ts](file://packages/agent-core/src/tools/bind.ts) | 类装饰器把 `ToolDefinition` 与 `ToolImpl` 绑定，并提供 `toRuntimeTool` |
| `builtin-defs.ts` | [packages/agent-core/src/tools/builtin-defs.ts](file://packages/agent-core/src/tools/builtin-defs.ts) | 维护 `read`、`write`、`edit`、`bash`、`grep`、`glob`、`todowrite` 等 LLM 可见定义 |
| `input-validation.ts` | [packages/agent-core/src/tools/input-validation.ts](file://packages/agent-core/src/tools/input-validation.ts) | 按 TypeBox schema 做严格输入校验，不对值强制转换或应用默认值 |
| `result-error.ts` | [packages/agent-core/src/tools/result-error.ts](file://packages/agent-core/src/tools/result-error.ts) | 判定 `isError`、`details.is_error`、`details.ok === false` 三者中的失败语义 |

`registerTool(fn)` 接收的是 `RuntimeToolContribution`，即一个静态 `RuntimeTool` 或 `RuntimeToolFactory`。工厂的返回值有三种可能：

| 返回值 | 语义 |
|---|---|
| `null` | 本 turn 不贡献任何 tool |
| `RuntimeTool` | 贡献一个 tool |
| `RuntimeTool[]` | 一次贡献同一 domain catalog，例如本地 native 工具加 progressive disclosure 出的 MCP tool |

`appendModelContextContributions` 先判断 contribution 是否为工厂函数；若为函数则在装配时求值，然后统一进入“目录聚合”逻辑：`Array.isArray(resolved)` 时展开，否则包装为单元素数组。对于每个 tool，`def.name` 会在已收集名称集合中查重，发现重复时抛出包含 source extension 的错误。`collectSeedToolNames` 还会保护 `seed?.tools` 中的重复 name。

定义、绑定与运行的职责边界如下：

```mermaid
flowchart LR
    Def["defineRuntimeTool<br/>声明 def + impl"] --> RT["RuntimeTool"]
    Bind["bindTool + toRuntimeTool<br/>装饰类绑定定义"] --> RT
    Builtin["builtin-defs.ts<br/>LLM 可见 schema 与说明"] --> RT
    Reg["Registry.registerTool<br/>工厂求值 + 名称去重"] --> Tools["tools 数组"]
    RT --> Tools
    Valid["input-validation.ts<br/>schema 校验"] --> RT
    Err["result-error.ts<br/>失败判定"] --> RT
```

**图示来源**   
- [packages/agent-core/src/tools/define.ts:22-65](file://packages/agent-core/src/tools/define.ts#L22-L65)
- [packages/agent-core/src/tools/bind.ts:34-57](file://packages/agent-core/src/tools/bind.ts#L34-L57)
- [packages/agent-runtime/src/registry.ts:450-491](file://packages/agent-runtime/src/registry.ts#L450-L491)

`input-validation.ts` 区分三种情况：

| 分支 | 返回结果 |
|---|---|
| schema 有效 | `{ valid: true }` |
| schema 无法编译或被识别为不受支持 | `{ valid: false, reason: 'unsupported', issues, paths? }` |
| schema 可用但值无效 | `{ valid: false, reason: 'invalid', issues, paths? }` |

校验器使用 `WeakMap<object, Validator>` 缓存编译结果；对递归或极大 schema 的 issue 枚举有成本上限：最大列出的 schema 节点数、issue 列举工作量和 `uniqueItems` 列表长度都被限制。当 issue 列出太昂贵时，它仍返回 `invalid`，只是提示 issues 未列出，而不是静默降级。

**本节来源**   
- [packages/agent-runtime/src/types.ts:178-200](file://packages/agent-runtime/src/types.ts#L178-L200)
- [packages/agent-runtime/src/registry.ts:418-514](file://packages/agent-runtime/src/registry.ts#L418-L514)
- [packages/agent-core/src/tools/input-validation.ts:11-140](file://packages/agent-core/src/tools/input-validation.ts#L11-L140)
- [packages/agent-core/src/tools/result-error.ts:1-13](file://packages/agent-core/src/tools/result-error.ts#L1-L13)

### 钩子事件与类型映射

`HOOK_NAMES` 是当前 SPI 事件的单一名称来源：

| 事件名 | Handler 类型 | 典型用法 |
|---|---|---|
| `turn_start` | `TurnStartHandler` | 审计、权限或记忆写入前的 turn 入口 |
| `turn_end` | `TurnEndHandler` | turn 结束统计、失败归因 |
| `on_history_changed` | `HistoryChangedHandler` | 历史变更持久化或诊断副作用 |
| `before_llm_call` | `BeforeLlmCallHandler` | 返回决策或空，支持提前短路 |
| `on_llm_call_prepared` | `LlmCallPreparedHandler` | 观测准备完毕 |
| `after_llm_call` | `AfterLlmCallHandler` | 返回决策或空，用于观测与收尾 |
| `before_tool_call` | `BeforeToolCallHandler` | 权限拦截、参数改写或审计 |
| `after_tool_call` | `AfterToolCallHandler` | 工具执行后副作用 |
| `on_step_end` | `StepEndHandler` | step 级完成语义 |

`BeforeLlmCallHandler` 与 `AfterLlmCallHandler` 的返回值可以是 void、`undefined`，也可以是 Pi hook 决策类型。`PiBeforeLlmCallHookDecision` 与 `PiAfterLlmCallHookDecision` 分别控制 call 前与 call 后的决策，例如 `before_llm_call` 可通过 `continue` / `skip` / `replaceMessages` 决定是否压缩历史或替代消息。

PI 层面还有更细粒度的回调签名。`PiBeforeLlmCallHook`、`PiAfterLlmCallHook`、`PiBeforeToolCallHook`、`PiAfterToolCallHook`、`PiOnHistoryChangedHook`、`PiOnStepEndHook` 的输入与决策类型由 `@mavis/agent-core` 定义并通过 `types.ts` 末尾的 re-export 向扩展作者暴露。扩展不必自行重新声明这些跨包契约，只需通过 `ExtensionAPI.on('before_llm_call', fn)` 等 typed overload 注册。

`HOOK_MAPPINGS` 表格把 `PiTurnHooks` 字段名映射到 SPI 事件名和适配方式：

| Pi 字段 | SPI 事件 | 适配器 |
|---|---|---|
| `onLlmCallPreparedHook` | `on_llm_call_prepared` | context |
| `beforeLlmCallHook` | `before_llm_call` | context |
| `afterLlmCallHook` | `after_llm_call` | context |
| `beforeToolCallHook` | `before_tool_call` | tool-context |
| `afterToolCallHook` | `after_tool_call` | tool-context |
| `onHistoryChangedHook` | `on_history_changed` | context |
| `onStepEndHook` | `on_step_end` | context |

SPI 的 tool 钩子还多出一个第三个参数 `ctx: TurnAssemblyCtx`；`wrapToolWithCtx` 把 `(event, signal, ctx)` 包装回 pi 的两参数形参，同时保留返回值。context 钩子的 `wrapWithCtx` 会把 `undefined` 归一化为 `undefined`，从而不改变 `before_llm_call` 的短路语义。

`on_step_end` 是唯一显式写入的新 step 字段；由于旧版 `onTurnEndHook` 兼容 slot 仍然存在，`registry.ts` 注释明确采用 `onStepEndHook` 以避免双写造成 handler 重复执行。

```mermaid
classDiagram
    class HOOK_NAMES {
        +string[] 名称
    }
    class HookHandlerMap {
        +turn_start
        +turn_end
        +on_history_changed
        +before_llm_call
        +on_llm_call_prepared
        +after_llm_call
        +before_tool_call
        +after_tool_call
        +on_step_end
    }
    class ExtensionAPI {
        +params
        +registerTool(contribution)
        +contributeSystemPrompt(fn)
        +contributeUserPromptPrefix(fn)
        +registerReminderProvider(provider)
        +on(event, handler)
    }
    class Registry {
        -extensions Map
        -lifecycleState
        -activeLoaded
        +initExtensions(extensions)
        +assembleTurn(ctx)
        +listExtensions(scope)
    }
    class LoadedExtension {
        +id string
        +tools
        +systemPromptContributors
        +userPromptContributors
        +reminderProviders
        +hookHandlers
    }
    ExtensionAPI --> Registry : "初始化窗口内注册"
    Registry --> LoadedExtension : "管理"
    Registry --> HookHandlerMap : "类型安全存储"
```

**图示来源**   
- [packages/agent-runtime/src/types.ts:183-340](file://packages/agent-runtime/src/types.ts#L183-L340)
- [packages/agent-runtime/src/registry.ts:64-90](file://packages/agent-runtime/src/registry.ts#L64-L90)
- [packages/agent-runtime/src/registry.ts:242-290](file://packages/agent-runtime/src/registry.ts#L242-L290)

**本节来源**   
- [packages/agent-runtime/src/types.ts:183-340](file://packages/agent-runtime/src/types.ts#L183-L340)
- [packages/agent-runtime/src/registry.ts:128-174](file://packages/agent-runtime/src/registry.ts#L128-L174)
- [packages/agent-runtime/src/registry.ts:472-532](file://packages/agent-runtime/src/registry.ts#L472-L532)

### 工厂与扩展最佳实践

#### `createToolExtension`

把一组静态 `RuntimeTool` 或动态工厂包装为扩展。`init` 遍历 `tools` 逐个调用 `pi.registerTool`；`onInit` 允许在执行任何 `registerXxx` 之前完成指标注册、预热等 host 侧准备工作。

#### `createHookExtension`

把 table-driven handlers 安装到 `pi.on(event, handler)`。`wireHandlers` 遍历 `HOOK_NAMES`，把每个 bucket 中的单个 handler 或 handler 数组逐一注册。新增 SPI 事件只需在 `types.ts` 扩展 `HOOK_NAMES` 与 `HookHandlerMap`，无需修改工厂。

#### `createPromptExtension`

把字符串或函数统一归一为 `PromptContributor`，然后按可用性注册 system prompt 与 user prompt prefix。这是 `output-review-preface` 等纯常量场景的理想选择。

#### `createReminderExtension`

把一组 `ReminderProvider` 批量注册为提醒来源。

#### `createExtension` 复合扩展

当某个扩展同时声明 tools、prompt、reminder providers、hook handlers，并且需要一个预 init 步骤时，`createExtension` 能把多种贡献放进一个选项对象。设计文档强调这样能避免 host 把同一个功能拆成多个扩展，从而减少把 `mcp-disclosure-tool`、`mcp-disclosure-prompt` 这类内部 id 暴露给 `listExtensions` 和 enable/disable UI 的风险。

`@mavis/agent-extension` 的推荐形态是**无状态工厂 + host 持有实例**：

| 扩展 | SPI 装配方式 | 最佳实践要点 |
|---|---|---|
| `contextManagerExtension` | `before_llm_call`、可选 `on_history_changed` | 工厂本身不做 IO、不加锁、不读设置；`observer` 的决策副作用应在异常隔离路径中 |
| `systemReminderExtension` | `registerReminderProvider` | `resolveContext(ctx)` 返回 null 表示跳过本轮；服务返回 undefined 文本应转为 null |
| `permissionExtension` | `before_tool_call` | 引擎本身是纯决策函数，host 传入 `decide`、`formatReason`、`onAsk`；ask 失败应保留 block 姿态 |
| `skillsExtension` | `contributeSystemPrompt` 与可选 `registerReminderProvider` | 用 `WeakMap<ModelContextAssemblyCtx, SkillSnapshot>` 保证同一次装配看到同一 snapshot |

context-manager 的 adapter 把 `manager.beforeLlmCall(input)` 的决策原样返回；`observer.onDecision` 只在 decision 解析成功后调用，且异常不会替代成功结果。如果 manager 抛错，observer 异常被吞掉后再重新抛出，保证 Pi loop 仍能感知管理器失败。`onHistoryChanged` 与 `onHistoryChangedError` 则把观察者异常和 reporting 失败分离。

system-reminder 强调 `Reminder.content` 的完整块约定：每个 provider 最多返回一个完整的 `<system-reminder>...</system-reminder>` 块。宿主应保持 provider 顺序，不得再加额外包装。若 service 未来改为 fail-fast，现有 extension 会将错误传播到 `assembleTurn`。

permission 扩展的 `mapDecision` 对 `allow` 调用 `applyRewrittenInput`，在 `toolContext.args` 为普通对象时尽量做 in-place 合并；对 `deny` 与未来未知 `behavior` 一律 fail-closed。`onAsk` 支持 fire-and-forget 与 await-resolve 两种模式，`AbortSignal` 应被阻塞 UI 用于取消等待。

skills 扩展偏离了 §4.3 表格的部分约定：它的 `skill` 工具由 host 保留，因为读取 SKILL.md 不是纯声明操作；扩展只迁移 catalog 渲染与提醒匹配部分，并为 future migration 留出接口。

```mermaid
sequenceDiagram
    participant Host as "Host"
    participant Perm as "permissionExtension"
    participant Engine as "PermissionEngine"
    participant UI as "UI 或异步决策源"
    participant Runner as "PiTurnRunner"

    Runner->>Perm: "before_tool_call(toolContext, signal)"
    Perm->>Engine: "decide({ toolName, input })"
    Engine-->>Perm: "PermissionDecision"
    alt behavior 为 ask 且有 onAsk
        Perm->>UI: "onAsk(decision, summary, signal)"
        UI-->>Perm: "PermissionDecision 或 void"
    end
    alt allow
        Perm->>Runner: "返回 undefined，允许执行"
    else deny 或 ask
        Perm->>Runner: "{ block: true, reason }"
    end
```

**图示来源**   
- [packages/agent-extension/src/permission.ts:108-178](file://packages/agent-extension/src/permission.ts#L108-L178)

**本节来源**   
- [packages/agent-runtime/src/factories.ts:47-228](file://packages/agent-runtime/src/factories.ts#L47-L228)
- [packages/agent-extension/src/context-manager.ts:1-134](file://packages/agent-extension/src/context-manager.ts#L1-L134)
- [packages/agent-extension/src/system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)
- [packages/agent-extension/src/permission.ts:1-178](file://packages/agent-extension/src/permission.ts#L1-L178)
- [packages/agent-extension/src/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)

### AssemblyResult 与 Prompt 消费边界

`assembleTurn` 返回 `AssemblyResult`，其中：

| 字段 | 内容 |
|---|---|
| `systemPromptPrefix` | 各扩展 system prompt contributor 拼接结果 |
| `userPromptPrefix` | seed 前缀与各扩展 user prompt contributor 输出 |
| `tools` | seed 工具加上经工厂求值与名称去重后的工具 |
| `hooks` | `PiTurnHooks` step 级数组 |
| `reminders` | reminder provider 输出的 emission |
| `turnStartHandlers` / `turnEndHandlers` | 转交给 host 的生命周期 handler |
| `diagnostic` | loaded、enabled、disabled 扩展及 tool、reminder 数量 |

需要注意的关键边界是 `reminders`。`registry.ts` 在装配结束后对 reminders 按 priority 降序排序，插入稳定性靠 ES2019+ 的 `Array.prototype.sort` 保持。注释明确指出：**提醒由 registry 独立产生，prompt contributor 不能读取该列表**，宿主可自行决定如何注入和呈现。

```mermaid
flowchart TD
    Start(["assembleTurn"]) --> Seed["复制 seed tools 与前缀"]
    Seed --> Snapshot["快照所有扩展 enabled 状态"]
    Snapshot --> Enabled{"扩展启用?"}
    Enabled -->|否| Disabled["计入 disabledIds"]
    Enabled -->|是| ModelContrib["聚合 model 层 contributions"]
    ModelContrib --> UserContrib["执行 userPromptContributors"]
    UserContrib --> Reminders["执行所有 ReminderProvider.compute"]
    Reminders --> Hooks["按 HOOK_MAPPINGS 生成 PiTurnHooks"]
    Hooks --> Sort["按优先级降序排序 reminders"]
    Sort --> Diag["构建 AssemblyDiagnostic"]
    Diag --> Result(["返回 AssemblyResult"])
```

**图示来源**   
- [packages/agent-runtime/src/registry.ts:334-450](file://packages/agent-runtime/src/registry.ts#L334-L450)

**本节来源**   
- [packages/agent-runtime/src/types.ts:342-392](file://packages/agent-runtime/src/types.ts#L342-L392)
- [packages/agent-runtime/src/registry.ts:334-450](file://packages/agent-runtime/src/registry.ts#L334-L450)

## 依赖关系分析

`@mavis/agent-runtime` 向上被 `@mavis/agent-extension`、host 的 runtime assembler 与 TUI/local/cloud runtime 使用；向下依赖：

| 依赖方向 | 关系 |
|---|---|
| `api.ts` | 依赖 `Registry` 与 `resolveExtensions` |
| `types.ts` | 引用 `@mavis/agent-core/tools`、pi turn runner hook types、TypeBox |
| `registry.ts` | 依赖 `HookHandlerStorage`、`HookHandlerMap` 与 `HOOK_MAPPINGS` |
| `resolve.ts` | 依赖 `ProfileOverlay` 与 `AgentExtension` |
| `factories.ts` | 依赖 `HookHandlers`、`HOOK_NAMES` 与各类 Contributor 类型 |
| index.ts | 转发 `agent-core` 的工具工具函数与 next-step 常量 |

`resolveExtensions` 是单向装配工具，`Registry` 只消费其输出；`createAgentRuntime` 是唯一把 overlay param、扩展加载与类型收窄粘合在一起的入口。扩展自身不应反向 import 其他扩展，因为它们共享的不是模块图而是 host 控制的顺序。

```mermaid
graph TB
    Types["types.ts"] --> Registry["registry.ts"]
    Types --> Factories["factories.ts"]
    Types --> Resolve["resolve.ts"]
    Api["api.ts"] --> Registry
    Api --> Resolve
    Index["index.ts"] --> Api
    Index --> Types
    Index --> Factories
    AgentCore["@mavis/agent-core"] --> Types
    AgentExtension["@mavis/agent-extension"] --> Types
```

**图示来源**   
- [packages/agent-runtime/src/index.ts:20-80](file://packages/agent-runtime/src/index.ts#L20-L80)
- [packages/agent-runtime/src/types.ts:22-40](file://packages/agent-runtime/src/types.ts#L22-L40)

**本节来源**   
- [packages/agent-runtime/src/index.ts:1-80](file://packages/agent-runtime/src/index.ts#L1-L80)
- [packages/agent-runtime/src/resolve.ts:19-28](file://packages/agent-runtime/src/resolve.ts#L19-L28)

## 性能考量

以下观察来自代码的实际实现，而不是理论假设：

| 环节 | 性能特征 |
|---|---|
| `resolveExtensions` | O(n) 扫描 base 与 additions；disable、enable、replace 都是线性操作；最终去重仍是线性 |
| `initExtensions` | 同步迭代扩展数组；任意 one 失败时清空 map 并进入 failed 状态 |
| `snapshotExtensions` | 在第一次 await 前快照所有扩展的 enabled 状态，避免装配期间 enable/disable 混入 |
| `assembleTurn` | 对启用的扩展做一次线性遍历；factory 工具按需 `await` |
| 工具名称去重 | 使用 `Set<string>` 做 O(1) 查重，发现重复立即 throw |
| `Reminders.sort` | 使用稳定排序，priority 相同的项保持 provider 注册顺序 |
| `inputValidation` | 使用 `WeakMap<object, Validator>` 缓存编译结果；对递归 schema 的 issue 枚举设有最大节点与工作量上限 |
| `skillsExtension` | 使用 `WeakMap<ModelContextAssemblyCtx, SkillSnapshot | undefined>` 保证同 turn 强一致快照 |
| `wrapWithCtx` / `wrapToolWithCtx` | 每个 handler 在装配阶段创建闭包，隔离并发调用的 `ctx` |

优化机会主要出现在：

1. 大量 `RuntimeToolFactory` 的场景下，应避免在工厂中做昂贵 I/O；可改用 host 持有的静态工具或 `onInit` 预热。
2. Schema 校验应避免传递过深或递归过深的 JSON Schema；`MAX_LISTABLE_SCHEMA_NODES` 和 `MAX_ISSUE_LISTING_WORK` 已在 `input-validation.ts` 中给出防御，但仍建议 host 主动裁剪大 schema。
3. `on_history_changed`、`on_step_end`、`after_tool_call` 等高频钩子应保持轻量副作用，因为它们是 per-turn 或 per-step 路径的一部分。
4. 不要保存 `ExtensionAPI` 引用到 `init` 之外；`assertActiveOwner` 会在初始化窗口外抛出明确错误。

## 故障排查指南

| 现象 | 可能原因 | 排查方向 |
|---|---|---|
| 启动时抛出 “duplicate extension id in base+additions pool” | base 或 additions 中出现相同 id | 检查 resolve 阶段的 pool 构造 |
| overlay 报 “enables id not in additions” | profile 使用了 additions 中不存在的 id | 确认 enable 列表只指向 additions |
| overlay 报 “both enables and disables” | 同一 id 同时出现在 enable 与 disable | 修正 profile overlay |
| overlay 报 “replaces non-existent target” 或 “replace source not in pool” | replace 表引用了缺失的目标或替换源 | 检查 `overlay.replace` |
| `initExtensions` 第二次调用时报错 | 生命周期不是 `new` | 检查 host 是否多次装配同一个 `Registry` |
| 自定义扩展抛错导致全部清空 | `initExtensions` 捕获异常后清空 extensions 并置为 `failed` | 检查首个失败的 `ext.init` |
| 调用 `pi.registerTool` 时报 “can only be called during extension init()” | 在非 init 生命周期保存并复用 `pi` | 不要在 `init` 之外持有 `ExtensionAPI` |
| owner 超出 init 窗口 | 两个扩展互相借用 `pi`，或跨 async 边界 | 检查 `activeLoaded` 与 try/finally 窗口 |
| 两个工具同名 | 扩展注册的 tool 与 seed 或更早扩展冲突 | 查看 `Duplicate tool name ... registered by an earlier extension` |
| `assembleTurn` 抛错 | seed 中包含重复 tool name 或某 contribution 抛出 | 检查 `collectSeedToolNames` 与具体 contributor |
| `before_llm_call` 决策失效 | 返回非决策值或未处理 `continue`/`skip` | 核对 `BeforeLlmCallHandler` 返回值 |
| permission ask 未弹出 | `onAsk` 返回 void，或缺少 `onAsk` | 选择 await-resolve 或另行实现 UI 重试 |
| skill catalog 未出现 | snapshot 为空或 winners 为空 | 检查 `SkillRegistry.getSnapshot()` |
| system-reminder 不生效 | `resolveContext` 返回 null | 检查 session 与 message request 解析逻辑 |

**本节来源**   
- [packages/agent-runtime/src/resolve.ts:43-102](file://packages/agent-runtime/src/resolve.ts#L43-L102)
- [packages/agent-runtime/src/registry.ts:145-174](file://packages/agent-runtime/src/registry.ts#L145-L174)
- [packages/agent-runtime/src/registry.ts:242-290](file://packages/agent-runtime/src/registry.ts#L242-L290)
- [packages/agent-runtime/src/registry.ts:450-514](file://packages/agent-runtime/src/registry.ts#L450-L514)

## 结论

`@mavis/agent-runtime` 的职责清晰可分为三段：

1. **装配：** `createAgentRuntime` 使用 `resolveExtensions` 确定最终顺序，读取 overlay param，初始化扩展；
2. **类型收敛：** host 得到的 `AgentRuntime` 不暴露 `registerTool` 等 owner-scoped 能力，确保扩展只能在受控生命周期内注册；
3. **横切契约：** `ModelContextAssemblyCtx` 与 `TurnAssemblyCtx` 提供最小投影，`RuntimeToolFactory` 支持 null 短路与一次性目录聚合，`HOOK_NAMES` 与 `HookHandlerMap` 让新增事件保持单点维护，`create*Extension` 把常见扩展场景标准化。

扩展作者应当记住四条设计契约：不允许互相 import、扩展顺序由 host 决定、`assembleTurn` 只做装配、持久化由 host 负责。业务扩展的最佳实践是使用工厂接收 host 实例，在 `init` 窗口内通过 `ExtensionAPI` 注册少量稳定的贡献，并把异步副作用通过 observer、diagnostic sink 或 `onAsk` seam 暴露给 host。

## 附录

### API 分层对照

| 层级 | 类型或函数 | 面向读者 |
|---|---|---|
| Host 入口 | `createAgentRuntime` | host runtime assembler |
| Host 运行时 | `AgentRuntime` | host |
| Test 与高阶 host | `Registry` | 测试与自定义装配 |
| 装配工具 | `resolveExtensions` | 单元测试 |
| 扩展 API | `ExtensionAPI` | 扩展实现者 |
| 扩展数据契约 | `ModelContextAssemblyCtx`、`TurnAssemblyCtx`、`AssemblyResult` | 扩展实现者 |
| 工具契约 | `defineRuntimeTool`、`bindTool`、`toRuntimeTool`、`RuntimeToolFactory` | 工具作者 |
| 校验与错误 | `validateRuntimeToolInput`、`toolResultIsError` | host 与 tool 实现 |

### 推荐扩展开发流程

1. 在 `@mavis/agent-runtime` 中使用 `createToolExtension`、`createHookExtension`、`createPromptExtension`、`createReminderExtension` 或 `createExtension`。
2. 如果扩展只读取 host 提供的服务实例，不要让它成为单例状态机。
3. 如果需要 per-turn 数据，从 `ctx` 读取；不要用闭包持有扩展级可变状态。
4. 如果需要在 UI、日志或指标中观察扩展结果，优先用 observer/diagnostic/onAskError，不要让副作用阻断主决策。
5. 如果扩展需要覆盖默认工具，使用 `overlay.enable` / `overlay.replace`，不要依赖扩展模块的 import 顺序。
6. 如果需要 per-profile 开关，把配置放到 `ProfileOverlay.param` 中，在 `ext.init(pi)` 中读取 `pi.params`。
7. 如果需要持久化，请使用 host 提供的能力，不要把 state 留在 `Registry`。

**本节来源**   
- [packages/agent-runtime/src/types.ts:342-466](file://packages/agent-runtime/src/types.ts#L342-L466)
- [packages/agent-runtime/src/registry.ts:306-532](file://packages/agent-runtime/src/registry.ts#L306-L532)
- [packages/agent-extension/src/context-manager.ts:1-134](file://packages/agent-extension/src/context-manager.ts#L1-L134)
- [packages/agent-extension/src/skills.ts:1-133](file://packages/agent-extension/src/skills.ts#L1-L133)