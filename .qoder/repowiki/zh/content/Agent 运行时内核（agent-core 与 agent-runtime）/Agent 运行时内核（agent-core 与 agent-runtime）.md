# Agent 运行时内核（agent-core 与 agent-runtime）

<cite>
**本文引用的文件**
- [packages/agent-core/package.json](file://packages/agent-core/package.json)
- [packages/agent-core/src/index.ts](file://packages/agent-core/src/index.ts)
- [packages/agent-core/src/bash-subprocess-env.ts](file://packages/agent-core/src/bash-subprocess-env.ts)
- [packages/agent-core/src/prompt-read.ts](file://packages/agent-core/src/prompt-read.ts)
- [packages/agent-core/src/pi-turn-runner/index.ts](file://packages/agent-core/src/pi-turn-runner/index.ts)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts)
- [packages/agent-core/src/pi-turn-runner/types.ts](file://packages/agent-core/src/pi-turn-runner/types.ts)
- [packages/agent-core/src/pi-turn-runner/hooks.ts](file://packages/agent-core/src/pi-turn-runner/hooks.ts)
- [packages/agent-core/src/pi-turn-runner/events.ts](file://packages/agent-core/src/pi-turn-runner/events.ts)
- [packages/agent-runtime/package.json](file://packages/agent-runtime/package.json)
- [packages/agent-runtime/src/index.ts](file://packages/agent-runtime/src/index.ts)
- [packages/agent-runtime/src/api.ts](file://packages/agent-runtime/src/api.ts)
- [packages/agent-runtime/src/factories.ts](file://packages/agent-runtime/src/factories.ts)
- [packages/agent-runtime/src/resolve.ts](file://packages/agent-runtime/src/resolve.ts)
- [packages/agent-runtime/src/registry.ts](file://packages/agent-runtime/src/registry.ts)
- [packages/agent-runtime/src/types.ts](file://packages/agent-runtime/src/types.ts)
- [packages/agent-runtime/src/internal-turn-prompt-read.ts](file://packages/agent-runtime/src/internal-turn-prompt-read.ts)
- [packages/shared/src/llm-error-classifier.ts](file://packages/shared/src/llm-error分类器.ts)
- [packages/shared/src/llm-retry-event.ts](file://packages/shared/src/llm-retry-event.ts)
- [packages/agent-extension/src/context-manager.ts](file://packages/agent-extension/src/context-manager.ts)
- [packages/agent-extension/src/plan-mode.ts](file://packages/agent-extension/src/plan-mode.ts)
- [packages/agent-extension/src/output-limit-recovery.ts](file://packages/agent-extension/src/output-limit-recovery.ts)
- [packages/agent-extension/src/tool-output-budget.ts](file://packages/agent-extension/src/tool-output-budget.ts)
- [packages/agent-extension/src/system-reminder.ts](file://packages/agent-extension/src/system-reminder.ts)
- [packages/agent-extension/src/source-reference.ts](file://packages/agent-extension/src/source-reference.ts)
- [packages/agent-extension/src/session-report.ts](file://packages/agent-extension/src/session-report.ts)
- [packages/agent-extension/src/runaway-guard.ts](file://packages/agent-extension/src/runaway-guard.ts)
- [packages/agent-extension/src/terminal-response-recovery.ts](file://packages/agent-extension/src/terminal-response-recovery.ts)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 介绍

`@mavis/agent-core` 与 `@mavis/agent-runtime` 构成 Agent 运行时内核。前者提供纯粹的 Agent 循环契约、PiTurnRunner 装配层和工具协议；后者在之上定义可插拔扩展 SPI、扩展注册表，并在每个回合开始前装配 prompt、tool、reminder 与钩子。两者共同决定一次用户输入如何进入模型、如何执行工具、如何输出事件、如何继续下一步。

Agent 运行时不直接持有文件系统访问、SQLite、HTTP 服务或进程创建等 IO 实现；主机包（例如 local-runtime 或 cloud-runtime）负责把这些能力注入到 `RunTurnInput`、工具上下文、prompt source 及生命周期回调中。这种设计使运行时可测试，也让 host 能够完全控制序列化边界与权限模型。

## 项目结构

```mermaid
graph TB
    subgraph "agent-core"
        CoreIndex["src/index.ts<br/>公开合约与共享能力"]
        PTI["pi-turn-runner<br/>回合执行器装配层"]
        EventBridge["event-bridge<br/>事件桥接与协议转换"]
        Tools["tools<br/>RuntimeTool 契约"]
        BashEnv["bash-subprocess-env.ts<br/>Bash 环境变量清理"]
        PromptRead["prompt-read.ts<br/>提示词快照与内部转界"]
    end

    subgraph "agent-runtime"
        Api["api.ts<br/>createAgentRuntime 工厂"]
        Registry["registry.ts<br/>扩展注册与装配状态机"]
        Resolve["resolve.ts<br/>base / additions / overlays 解析"]
        Types["types.ts<br/>扩展 SPI 类型与 Hook 名"]
        Factories["factories.ts<br/>扩展构造辅助方法"]
        PromptExt["internal-turn-prompt-read.ts<br/>向后兼容转发"]
    end

    subgraph "agent-extension"
        Extensions["context-manager / plan-mode / output-limit-recovery<br/>tool-output-budget / system-reminder<br/>source-reference / session-report<br/>runaway-guard / terminal-response-recovery"]
    end

    subgraph "shared"
        Classifier["llm-error-classifier.ts"]
        RetryEvent["llm-retry-event.ts"]
    end

    Api --> Resolve
    Api --> Registry
    Registry --> Types
    Registry --> Factories
    PTI --> CoreIndex
    EventBridge --> Tools
    PromptRead --> CoreIndex
    Extensions --> Api
    PTI --> Classifier
    PTI --> RetryEvent
```

**图示来源**
- [packages/agent-core/src/index.ts:1-55](file://packages/agent-core/src/index.ts#L1-L55)
- [packages/agent-core/src/pi-turn-runner/index.ts:1-100](file://packages/agent-core/src/pi-turn-runner/index.ts#L1-L100)
- [packages/agent-runtime/src/api.ts:1-29](file://packages/agent-runtime/src/api.ts#L1-L29)
- [packages/agent-runtime/src/resolve.ts:1-40](file://packages/agent-runtime/src/resolve.ts#L1-L40)
- [packages/agent-runtime/src/registry.ts:1-40](file://packages/agent-runtime/src/registry.ts#L1-L40)

`agent-core` 的入口把协议、`prompt-read` 以及来自 `@mavis/shared` 的引用归并、折叠与暴露出去。子路径导出如 `./protocol`、`./event-bridge`、`./pi-turn-runner`、`./tools`、`./bash-subprocess-env` 与 `./prompt-read` 让调用方按需加载，避免为只消费协议类型的客户端带来整个运行时的加载成本。

`agent-runtime` 是纯 TypeScript 扩展层，其 `exports` 只对外暴露 `createAgentRuntime`、扩展工厂、`Registry`、`resolveExtensions`、prompt 读取类型以及来自 `agent-core/tools` 的工具 API。内部实现通过 named export 向测试开放，业务主机通常只调用 `createAgentRuntime`。

**节内来源**
- [packages/agent-core/src/index.ts:1-55](file://packages/agent-core/src/index.ts#L1-L55)
- [packages/agent-core/package.json:1-90](file://packages/agent-core/package.json#L1-L90)
- [packages/agent-runtime/src/index.ts:1-80](file://packages/agent-runtime/src/index.ts#L1-L80)
- [packages/agent-runtime/package.json:1-26](file://packages/agent-runtime/package.json#L1-L26)

## 核心组件

| 模块 | 主要职责 |
|---|---|
| `PiTurnRunner` | 每轮构建 Agent、订阅事件、桥接 pi 事件、驱动终止、释放 turn 级资源 |
| `event-bridge` | 把 pi 的 `AgentEvent` 转换成宿主协议的 `RuntimeEvent` |
| `tools` | 声明 `RuntimeTool`、`ToolExecutionContext`、`defineRuntimeTool`、工具调用约定 |
| `bash-subprocess-env` | Bash 子进程环境剥离 Layer A / Layer B 与安全策略 |
| `prompt-read` | 提示模板快照、内部 turn 预留与重新绑定 |
| `api` | `createAgentRuntime(opts)` 装配入口 |
| `resolve` | 把 `base`、`additions`、`overlays`、`profile` 变成最终顺序 |
| `registry` | 初始化扩展、管理 enabled 覆盖、合成 `AssemblyResult` |
| `factories` | `createToolExtension`、`createHookExtension`、`createPromptExtension`、`createReminderExtension`、`createExtension` |
| `types` | `ModelContextAssemblyCtx`、`TurnAssemblyCtx`、`HookName`、`HOOK_NAMES`、工具与提醒贡献类型 |
| `internal-turn-prompt-read` | 对 `@mavis/agent-core` 源合约的向后兼容转发 |

`PiTurnRunner.runTurn` 并不自行实现 `runAgentLoop()`；它构造单次 turn 的状态，组装 pi Agent、事件队列、历史游标、hook 与工具，再把代理事件流标准化为宿主需要的 `RuntimeEvent`。每一轮调用都会重建 agent、event bridge、队列和历史 cursor；runner 实例本身只保存进程级默认配置。

**节内来源**
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:1-120](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L1-L120)
- [packages/agent-core/src/pi-turn-runner/index.ts:1-60](file://packages/agent-core/src/pi-turn-runner/index.ts#L1-L60)
- [packages/agent-runtime/src/types.ts:40-120](file://packages/agent-runtime/src/types.ts#L40-L120)

## 架构总览

```mermaid
sequenceDiagram
    participant Host as "主机"
    participant Runtime as "agent-runtime Registry"
    participant Runner as "PiTurnRunner"
    participant Bridge as "event-bridge"
    participant Model as "LLM Provider"
    participant Tools as "Tools"

    Host->>Runtime: createAgentRuntime({ base, additions, overlays, profile })
    Runtime->>Runtime: resolveExtensions()
    Runtime->>Runtime: initExtensions(extensions)
    Runtime-->>Host: AgentRuntime

    Host->>Runtime: assembleTurn(ctx)
    Runtime-->>Host: AssemblyResult{ tools, prompts, reminders, hooks }

    Host->>Runner: runTurn(RunTurnInput)
    Runner->>Bridge: emitRunning()
    Runner->>Model: 请求第一轮模型响应
    Model-->>Runner: message_end
    Runner->>Bridge: 翻译 AssistantMessage
    Runner->>Tools: 执行模型发起的工具
    Tools-->>Runner: ToolResult
    Runner->>Model: 按 hook 决定继续 / 重试 / 失败
    Runner->>Bridge: emitTerminal()
    Runner-->>Host: RunTurnResult
```

**图示来源**
- [packages/agent-runtime/src/api.ts:18-29](file://packages/agent-runtime/src/api.ts#L18-L29)
- [packages/agent-runtime/src/resolve.ts:25-45](file://packages/agent-runtime/src/resolve.ts#L25-L45)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:160-250](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L160-L250)
- [packages/agent-core/src/pi-turn-runner/events.ts:60-130](file://packages/agent-core/src/pi-turn-runner/events.ts#L60-L130)

### Session 与 Turn 的生命周期

Agent 运行时围绕“会话中的回合”组织工作：

1. 主机创建一个 Session，并为每次用户交互分配一个 turnId。
2. `assembleTurn` 使用只读上下文投影拼装本轮所需的 model context、工具、用户系统提示与提醒。
3. `runTurn` 把回合参数交给 `PiTurnRunner`，由 runner 发出 `session.status = running`。
4. pi Agent 根据 start mode 决定是否追加 user message，然后驱动自身逻辑。
5. 工具阶段由串行事件队列保证消息顺序。
6. 模型调用完成后，`after_llm_call` 与 `turnFailure` hook 决定是否继续、重试、恢复或失败。
7. 队列 drain、history flush tail 后，runner 写入最终 `session.status` 帧，终止原因可能是 completed、aborted、failed 或内容审查结果。

Root Session 的含义在当前实现中体现为：同一 sessionId 可以承载多个独立 turn。Runner 以 sessionId + turnId 组合标记事件、指标和恢复状态，而持久化的会话所有权、队列、背景任务则由上层主机或 Session 对象维护。agent-runtime 的 `ModelContextAssemblyCtx` 暴露 `sessionId`、`turnId`、`agentName` 与 `workspaceDir`，以便扩展写出可审计、可定位的记录而不越权持有 Session 写句柄。

**节内来源**
- [packages/agent-runtime/src/types.ts:60-160](file://packages/agent-runtime/src/types.ts#L60-L160)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:120-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L120-L323)
- [packages/agent-core/src/pi-turn-runner/types.ts:260-382](file://packages/agent-core/src/pi-turn-runner/types.ts#L260-L382)

### 回合执行流程

一次回合的典型路径如下：

```mermaid
flowchart TD
    Start(["assembleTurn"]) --> Assemble["汇总 tool / system prompt / user prompt / reminder / hook"]
    Assemble --> EmitRunning["emitRunning 写出 session.status.running"]
    EmitRunning --> CallModel["调用模型，获得 assistant 消息"]
    CallModel --> HasTool{"是否含有 toolCall"}
    HasTool -->|是| ExecuteTool["按工具契约执行，产出 ToolResult"]
    ExecuteTool --> Observe["after_tool_call，source-reference、tool-output-budget 等横切处理"]
    Observe --> ContinueCall{"模型是否需要再次计算"}
    HasTool -->|否| ContinueCall
    ContinueCall -->|需要| CallModel
    ContinueCall -->|不需要| Decide["after_llm_call 与 turn-failure hook 做决策"]
    Decide --> Recovered{"是否 recover / retry"}
    Recovered -->|是| CallModel
    Recovered -->|否| Terminal["flushTail 与 emitTerminal"]
    Terminal --> End(["结束：completed / aborted / failed / contentReview"])
```

**图示来源**
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:180-300](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L180-L300)
- [packages/agent-core/src/pi-turn-runner/events.ts:180-360](file://packages/agent-core/src/pi-turn-runner/events.ts#L180-L360)
- [packages/agent-core/src/pi-turn-runner/hooks.ts:200-260](file://packages/agent-core/src/pi-turn-runner/hooks.ts#L200-L260)

### 事件模型与协议契约

`runtime.ts` 在 `@mavis/protocol` 中定义宿主侧运行时事件的 wire 类型。agent-core 将 `IRuntimeEvent` 暴露为 `RuntimeEvent`，并通过 event-bridge 完成从 pi `AgentEvent` 到该 wire 形状的转换。Runner 对外只保留两类边界：

- `PiEventWriter`：接收 `RuntimeEvent[]`。
- `RunTurnInput`：携带 sessionId、turnId、systemPrompt、userMessage、llm、eventWriter、history、signal、toolConfig、hooks、retray 选项等运行时边界数据。

Runner 在 turn 开始处写出运行状态帧，随后把所有 pi 事件汇成单个串行队列。这一设计保证了并行工具调用不会打乱消息序列，也保证 `on_step_end`、`on_history_changed` 和 terminal frame 的顺序符合旧 runner 预期。

**节内来源**
- [packages/agent-core/src/pi-turn-runner/types.ts:20-40](file://packages/agent-core/src/pi-turn-runner/types.ts#L20-L40)
- [packages/agent-core/src/pi-turn-runner/events.ts:60-130](file://packages/agent-core/src/pi-turn-runner/events.ts#L60-L130)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:160-210](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L160-L210)

### Token 计数、请求预算与路由

`RunTurnInput.llm` 同时包含：

- `maxTokens`：模型侧最大输出。
- `hostMaxOutputTokens`：主机侧硬预算上限。
- `resolveHostMaxOutputTokens()`：在每个物理 provider 请求前重新读取剩余配额。
- `route`：受管 Token Plan、BYOK 或其他配置提供者的低基数标签。
- `firstEventTimeoutMs` 与 `streamIdleTimeoutMs`：首字节与流空闲超时。
- `maxSerializedInputBytes`：最终 context admission 的序列化大小上限。
- `headers` / `turnPhaseHeader`：透传到上游的请求头。

这些字段被下游用于日志指标、内容审查、token 路由和重试行为。例如，指标和诊断代码依据 `route` 区分 managed call 与 BYOK call；`hostMaxOutputTokens` 会取“主机上限、已有请求上限、模型上限”的最小值，不会放宽主机已经收紧的输出空间。

**节内来源**
- [packages/agent-core/src/pi-turn-runner/types.ts:40-160](file://packages/agent-core/src/pi-turn-runner/types.ts#L40-L160)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:120-170](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L120-L170)

## 关键组件详解

### PiTurnRunner 与回合执行

`PiTurnRunner` 是可跨 session 复用的类，但 `runTurn` 为每个 turn 创建新的 Agent、EventBridge、队列和历史游标。调用流程如下：

1. 创建 turn 指标 recorder。
2. `newTurn` 解析 model config、工具列表、stream function、event bridge 与 per-turn ID 序列号。
3. 写出 `session.status = coding_running_status`。
4. 构造 Agent、记录历史、挂载 tool hook 与 LLM hook。
5. `subscribeEvents` 建立串行事件分发。
6. 接入 PTC 工具执行器。
7. 处理已中止信号或转发 abort。
8. 调用 `runAgent`。
9. drain 队列、flush Tail、写出 terminal status。

```mermaid
flowchart TD
    Entry(["runTurn(input)"]) --> Metrics["beginTurn 创建 turn 指标记录器"]
    Metrics --> NewTurn["newTurn 构造 per-turn 状态"]
    NewTurn --> Running["emitRunning"]
    Running --> BuildAgent["newAgent 与 newHistory"]
    BuildAgent --> Hooks["setToolHooks / setLLMHook"]
    Hooks --> Subscribe["subscribeEvents 建立串行队列"]
    Subscribe --> AbortCheck{"signal 已中止？"}
    AbortCheck -->|是| DrainAbort["drain 并写出 aborted"]
    AbortCheck -->|否| RunAgent["runAgent 驱动主循环"]
    RunAgent --> Finalize["drain + history.flushTail"]
    Finalize --> Terminal["emitTerminal"]
    Terminal --> Result(["RunTurnResult"])
    DrainAbort --> Result
```

**图示来源**
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:160-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L160-L323)
- [packages/agent-core/src/pi-turn-runner/events.ts:60-110](file://packages/agent-core/src/pi-turn-runner/events.ts#L60-L110)

#### 最小调用示例

以下是一个面向概念的最小初始化与订阅步骤说明，具体实现应参考仓库中对应测试或使用方封装：

1. 创建扩展运行时。
   - 调用 `createAgentRuntime({ base, additions, overlays, profile })`。
   - 得到 `AgentRuntime`，暴露 `assembleTurn`、`setEnabled`、`listExtensions`、`disposeSession`。
2. 构造 `PiTurnRunner`。
   - 可选注入 `metricsClient`、`logger`、`messageIdAllocator`、`observeLLMRequest` 与 `onLLMRequestFailure`。
3. 准备 `RunTurnInput`。
   - 提供 `sessionId`、`turnId`、`systemPrompt`、`userMessage`、`eventWriter`、`llm.model`、`toolConfig.context`。
4. 等待 `runTurn`。
   - 通过 `eventWriter` 消费 `RuntimeEvent[]`。
   - 通过 `metricsClient` 观察 turn 时长、busy time 与 provider 请求指标。
   - 如果启用 `onLLMRequestFailure`，可在物理请求失败时上报错误分类结果。

**节内来源**
- [packages/agent-runtime/src/api.ts:18-29](file://packages/agent-runtime/src/api.ts#L18-L29)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:60-120](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L60-L120)
- [packages/agent-core/src/pi-turn-runner/types.ts:280-382](file://packages/agent-core/src/pi-turn-runner/types.ts#L280-L382)

### bash-subprocess-env

Bash 子进程环境净化分为两层：

| 层级 | 行为 | 开关 |
|---|---|---|
| Layer A：运行时边界键剥离 | 始终生效 | 无 escape hatch |
| Layer B：provider 与集成凭据清洗 | 按模式生效 | `off` / `scrub` / `strict` |

Layer A 复用运行时边界 key 列表，防止子进程伪装父进程 session 或误绑到父 runtime profile。Layer B 的默认值是 `off`，但在 CI 或 GitHub Actions 中自动提升到 `scrub`。`scrub` 名单刻意不含 `GH_TOKEN`、`GITHUB_TOKEN`、`NPM_TOKEN`，保持与交互式语义的一致性。`strict` 模式基于敏感关键字正则匹配，并保护 `PATH`、`HOME`、`SYSTEMROOT` 等系统变量。

`spawnPreflight` 是唯一允许抛出阻塞 spawn 的主机钩子。桌面运行时用它校验 `rm` shim 是否存在；找不到 shim 时立即失败，而不是静默回退到 `/bin/rm`。

`resolveBashEnvPolicy` 支持传入显式 `mode`、环境变量 `MAVIS_BASH_ENV_SANITIZE`、CI 标记三种决策源，并把 `prependPath`、`removePath`、`allowlist` 合并进最终策略对象。

**节内来源**
- [packages/agent-core/src/bash-subprocess-env.ts:1-120](file://packages/agent-core/src/bash-subprocess-env.ts#L1-L120)
- [packages/agent-core/src/bash-subprocess-env.ts:120-200](file://packages/agent-core/src/bash-subprocess-env.ts#L120-L200)

### prompt-read 分层

`prompt-read` 解决的是“外部提示词缓存与内部 turn 请求”的分层问题：

| 层次 | 责任 |
|---|---|
| `PromptSnapshotSource` | 捕获当前快照与内置快照；读取键返回 found / missing / invalid |
| `PromptReadScope` | 宿主持有的 source 与 immutable snapshot |
| `InternalTurnPromptReadRegistry` | 在 internal turn 提交前预留、记住、重新绑定或丢弃 prompt scope |
| `BoundedInternalTurnPromptReadRegistry` | 容量上限、reservation 与 entries 分离、关闭清理 |
| `BoundedInternalTurnPromptReadRegistry` | agent-runtime 向后兼容再导出 |
| `PromptSnapshotInvalidError` | snapshot 无效时必须重建从 builtin prompt 出发 |

关键语义是：生产宿主要选择快照；消费者只能读取。`BoundedInternalTurnPromptReadRegistry` 用 reservation 集合表示“预留但未记住”，capacity 限制预留与内存条目总数，`take` 与 `discard` 负责清理，`close` 冻结所有操作。计划模式等扩展在 snapshot 为 invalid 时抛出 `PromptSnapshotInvalidError`，让调用方知道本次调用必须重新走 builtin prompt 流程。

**节内来源**
- [packages/agent-core/src/prompt-read.ts:1-101](file://packages/agent-core/src/prompt-read.ts#L1-L101)
- [packages/agent-runtime/src/internal-turn-prompt-read.ts:1-3](file://packages/agent-runtime/src/internal-turn-prompt-read.ts#L1-L3)
- [packages/agent-extension/src/plan-mode.ts:300-367](file://packages/agent-extension/src/plan-mode.ts#L300-L367)

### agent-runtime：api、factories、resolve、registry、types

```mermaid
classDiagram
    class AgentExtension {
        +id
        +description
        +init(pi)
    }

    class ExtensionAPI {
        +registerTool()
        +contributeSystemPrompt()
        +contributeUserPromptPrefix()
        +registerReminderProvider()
        +on(event, handler)
        +params
    }

    class LoadedExtension {
        +enabledGlobal
        +tools
        +systemPromptContributors
        +userPromptContributors
        +reminderProviders
        +hookHandlers
    }

    class Registry {
        +params
        +initExtensions(extensions)
        +setEnabled(extensionId, enabled, scope)
        +assembleTurn(ctx)
    }

    class AgentRuntime {
        +assembleTurn(ctx)
        +setEnabled(id, enabled, scope)
        +listExtensions()
        +disposeSession()
    }

    class CreateToolExtensionOptions
    class CreateHookExtensionOptions
    class CreatePromptExtensionOptions
    class CreateReminderExtensionOptions
    class CreateExtensionOptions

    Registry *-- LoadedExtension
    LoadedExtension *-- ExtensionAPI
    AgentRuntime <|-- Registry
    FactoryHelpers ..> AgentExtension
    Types --> ModelContextAssemblyCtx
    Types --> TurnAssemblyCtx
```

**图示来源**
- [packages/agent-runtime/src/api.ts:1-29](file://packages/agent-runtime/src/api.ts#L1-L29)
- [packages/agent-runtime/src/registry.ts:120-220](file://packages/agent-runtime/src/registry.ts#L120-L220)
- [packages/agent-runtime/src/types.ts:40-200](file://packages/agent-runtime/src/types.ts#L40-L200)
- [packages/agent-runtime/src/factories.ts:1-120](file://packages/agent-runtime/src/factories.ts#L1-L120)

#### api：`createAgentRuntime`

工厂依次做三件事：

1. 调用 `resolveExtensions` 生成最终扩展列表。
2. 从 `opts.overlays[profile]?.param` 取出 per-profile params。
3. 构造 `Registry` 并调用 `initExtensions`。

返回值被收窄为 `AgentRuntime`，因此扩展拥有期内才存在的 owner-scoped `ExtensionAPI` 不会被暴露给宿主。

#### resolve：扩展排序与覆盖

`resolveExtensions` 按固定顺序处理：

1. 用 base + additions 建立 id → extension pool，检测重复 id。
2. 没有 overlay 时直接返回 base。
3. 执行 disable：必须在 base 中存在，否则抛出错误。
4. 执行 enable：冲突则抛错；不存在于 additions 则抛错；按 additions 顺序追加。
5. 执行 replace：target 必须在 result 中；replacement 必须在 pool 中；位置保持不变。
6. 最终检查 final load list 中是否出现重复 id。

算法的核心原则是“构造期失败快、不得静默丢弃未解析 id”。

#### registry：三阶段语义

Registry 有三个清晰阶段：

1. **Construction**：逐个调用 `ext.init(ownerApi)`。每次初始化期间只有当前 owner 的 `ExtensionAPI` 有效。全成功则进入 `ready`；任一失败则进入永久 `failed`。
2. **Assembly**：`assembleTurn` 同步快照所有 enabled 状态，然后遍历 loaded extensions，拼装 tools、prompts、reminders 与 hooks。
3. **Execution**：实际轮次执行由主机和 `PiTurnRunner` 负责，Registry 不参与。

并发约束包括：`setEnabled` 只在 `ready` 下生效；禁用状态在一次 `assembleTurn` 中不会混合新旧值；每轮调用都创建独立的 hook wrapper closure。

#### factories：扩展构造 API

| 工厂 | 用途 |
|---|---|
| `createToolExtension` | 注册静态或 per-turn 工具 |
| `createHookExtension` | 注册生命周期 hook 数组 |
| `createPromptExtension` | 注册 system prompt 与 user prompt prefix |
| `createReminderExtension` | 注册 `ReminderProvider` |
| `createExtension` | 聚合多种贡献的统一构造函数 |

所有工厂都是纯函数，生命周期与捕获的主机状态由宿主管理。新增 `HookHandlerMap` 后，`wireHandlers` 会自动对新事件 bucket 生效，避免每处手写 switch。

**节内来源**
- [packages/agent-runtime/src/resolve.ts:1-102](file://packages/agent-runtime/src/resolve.ts#L1-L102)
- [packages/agent-runtime/src/registry.ts:1-120](file://packages/agent-runtime/src/registry.ts#L1-L120)
- [packages/agent-runtime/src/factories.ts:1-228](file://packages/agent-runtime/src/factories.ts#L1-L228)

### Hook 模型与 PiTurnHooks 映射

agent-runtime 定义统一的 `HookNames`，并由 Registry 中的 `HOOK_MAPPINGS` 把 SPI 事件映射到 `PiTurnHooks` 字段：

| 扩展侧事件 | PiTurnHooks 字段 | 适配器 |
|---|---|---|
| `on_llm_call_prepared` | `onLlmCallPreparedHook` | context |
| `before_llm_call` | `beforeLlmCallHook` | context |
| `after_llm_call` | `afterLlmCallHook` | context |
| `before_tool_call` | `beforeToolCallHook` | tool-context |
| `after_tool_call` | `afterToolCallHook` | tool-context |
| `on_history_changed` | `onHistoryChangedHook` | context |
| `on_step_end` | `onStepEndHook` | context |

`on_step_end` 明确指向 step completion 语义，而不是旧的 per-step slot。虽然 `agent-core` 仍兼容读取 deprecated 的 `onTurnEndHook`，但 agent-runtime 只写入新字段，以避免同一条 step 被两个处理器执行两次。

`PiBeforeLlmCallHookDecision` 支持 continue、skip、respond、replaceRequestMessages、replaceMessages、appendMessage、abort 等语义；`PiAfterLlmCallHookDecision` 支持 continue、replaceText、retry、followUp、recover 与 fail。`PiOnLlmCallPreparedHook` 则是观察者，不再能阻止或改写请求。

**节内来源**
- [packages/agent-runtime/src/types.ts:120-200](file://packages/agent-runtime/src/types.ts#L120-L200)
- [packages/agent-runtime/src/registry.ts:160-220](file://packages/agent-runtime/src/registry.ts#L160-L220)
- [packages/agent-core/src/pi-turn-runner/hooks.ts:1-260](file://packages/agent-core/src/pi-turn-runner/hooks.ts#L1-L260)

### Agent 扩展横切插入点

以下扩展均通过 SPI 的 `before_llm_call`、`after_llm_call`、`on_step_end`、`before_tool_call`、`after_tool_call`、`turn_start`、`turn_end`、`on_history_changed` 等插入点切入内核，但不直接修改其他 extension 的实现。

| 扩展 | 主要插入点 | 横切职责 |
|---|---|---|
| `context-manager` | `before_llm_call`、`on_history_changed` | 在 provider 请求前压缩历史；observer 广播 compaction 状态 |
| `miniapp-diagnostics` | 扩展运行时诊断 | Mini App 相关调试与可观测性 |
| `output-limit-recovery` | `after_llm_call` | 输出被截断时带提示重试，耗尽时报错 |
| `permission` | 工具授权策略 | 按 capability 快照与权限策略决定是否允许工具 |
| `plan-mode` | system prompt、tool、reminder、after_tool_call、after_llm_call、turn_end | 规划模式准入、ExitPlanMode 自动 Review 回退 |
| `source-reference` | `after_tool_call`、`after_llm_call` | 统一 source 引用、证据收集、citation alias 与文件/Web/App 适配 |
| `system-reminder` | `registerReminderProvider` | 聚合 `<system-reminder>` 块，不对用户提示包裹外层 |
| `terminal-response-recovery` | `on_step_end`、`after_llm_call`、`turn_end` | 工具已完成但助手响应为空时最多重试一次 |
| `tool-output-budget` | `after_tool_call` | 超大文本结果外置化并替换为 receipt |
| `wrap-up` | turn 收尾 | 会话结束后的 wrap_up 产物与提示治理 |

#### context-manager

它是首批迁移到 SPI 的扩展。工厂接受 host 持有的 `ContextManager`，在 `before_llm_call` 上挂载压缩决策；`replaceMessages` 映射到 compaction 的替换语义，continue 与 skip 表示无需压缩。Observer 的 `onDecision`、`onError`、`onHistoryChanged`、`onHistoryChangedError` 隔离了 bus 广播、指标与持久化副作用，确保 observer 异常不会掩盖 manager 原始失败。

#### output-limit-recovery

它在 `after_llm_call` 调用 `decideOutputLimitRecovery`，把截断输出视为“visible reply 之前的最后一次机会”：`retry` 携带 reason 与简短提示；`exhausted` 转为 `fail`；`recovered` 继续。Observer 不能改变恢复语义。

#### plan-mode

它贡献三条横切面：

1. Default 模式中通过 prompt read 或内置常量注入计划模式引导。
2. 动态注册 `EnterPlanMode` 与 `ExitPlanMode` 工具。
3. 提供 `plan-mode` reminder，并在 turn 结束时若检测到“更新了 Plan 却以纯文本结束”，代为用户调用 `ExitPlanMode` 提交 Review。

计划模式强调：判断依据不是“第一次工具调用窗口”，而是“谁的决定塑造了这个计划”。

#### tool-output-budget

它在 `after_tool_call` 上统计文本块字节数；超过 `maxInlineBytes` 后，尝试调用 host 提供的 `writeArtifact`。成功时用 receipt + 有限 source reference marker + 媒体 block 替换原结果；失败时写入 head/tail preview，并在 details 中标记 fallback。PTC child 结果不允许外置化引用，因为那会把指针传给程序而非数据。

#### system-reminder

它不写入 `AssemblyResult.userPromptPrefix`，而是注册 reminder provider，交付完整 `<system-reminder>` 块。`resolveContext` 允许 host 在缺少 SR context 时返回 null 跳过；service 内部抛错时由扩展传播，保证 assembleTurn 快速失败。

#### source-reference

这是最复杂的横向能力之一。它为 MCP、App、File 与 Web 结果生成 `ToolSourceReference`，并维护三类 per-turn 状态：引用、evidence 与 generated file paths。它还做 citation alias、冗余去重、Web redirect 归一、历史消息与证据数量上限、终端回复缺失证据时的有界重试，以及 shell 命令中已知文件的复用证据识别。

#### session-report

它监听 `on_llm_call_prepared`，把 systemPrompt、tools、model、thinkingLevel、maxTokens、output schema 等非消息请求环境写入 host 的报告存储。IO 异常仅报告到 `reportFailure`，不会中断 provider 调用。

#### runaway-guard

它提供 shadow 版与观察 + 轻度引导版。二者都不会拒绝工具或中止 turn；shadow 版本只做确定性收敛信号检测，另一版本在超过阈值时向 agent steer 注入 bounded strategy reminder。可信 `task_output provenance`、已验证进度和 isEnabled 开关都被小心地 fail-open。

#### miniapp-diagnostics、miniapp、permission、wrap-up、request-media

它们分别补齐 Mini App 可观测性、Mini App 行为限制、运行时 permission 策略、会话收尾行为与 request media 能力装配。它们的契约由 agent-runtime SPI 与工具上下文支撑，而不是直接耦合主机 Service 接口。

**节内来源**
- [packages/agent-extension/src/context-manager.ts:1-134](file://packages/agent-extension/src/context-manager.ts#L1-L134)
- [packages/agent-extension/src/output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)
- [packages/agent-extension/src/plan-mode.ts:1-200](file://packages/agent-extension/src/plan-mode.ts#L1-L200)
- [packages/agent-extension/src/tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [packages/agent-extension/src/system-reminder.ts:1-96](file://packages/agent-extension/src/system-reminder.ts#L1-L96)
- [packages/agent-extension/src/source-reference.ts:1-240](file://packages/agent-extension/src/source-reference.ts#L1-L240)
- [packages/agent-extension/src/session-report.ts:1-67](file://packages/agent-extension/src/session-report.ts#L1-L67)
- [packages/agent-extension/src/runaway-guard.ts:1-180](file://packages/agent-extension/src/runaway-guard.ts#L1-L180)
- [packages/agent-extension/src/terminal-response-recovery.ts:1-131](file://packages/agent-extension/src/terminal-response-recovery.ts#L1-L131)

### 错误分类、重试与 token 路由

```mermaid
flowchart TD
    Error(["LLM 请求失败"]) --> Normalize["分类 raw / finishReason / statusCode / provider error"]
    Normalize --> Bucket{"归类到 LLM_ERROR_REASONS"}
    Bucket --> Retryable{"是否在 LLM_RETRY_REASONS"}
    Retryable -->|是| TransportRetry["网络 / timeout / rate_limit / tpm_rate_limit / overloaded"]
    Retryable -->|否| FixedError["content_filter / auth / bad_request / credits_exhausted 等不可重试错误"]
    TransportRetry --> RetryEvent["发出 session.llm_retry 事件"]
    FixedError --> MetricLabel["写入 llm_call_total 的 error_reason 标签"]
    MetricLabel --> Reporter["onLLMRequestFailure 与 metrics proxy"]
```

**图示来源**
- [packages/shared/src/llm-error-classifier.ts:1-80](file://packages/shared/src/llm-error-classifier.ts#L1-L80)
- [packages/shared/src/llm-error-classifier.ts:120-200](file://packages/shared/src/llm-error-classifier.ts#L120-L200)
- [packages/shared/src/llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)

`llm-error-classifier.ts` 是 daemon 与插件共享的分类单一事实来源。它把不同来源的错误统一成 `LLMErrorFacts`、`LLMMetricErrorKind` 与 `NormalizedLLMError`。可重试原因是 `timeout`、`network`、`rate_limited`、`tpm_rate_limited` 和 `overloaded`；安全拒绝、鉴权失败、用量用尽、bad request 等不被放入自动重试分支。

`llm-retry-event.ts` 定义了 `session.llm_retry` 事件载荷，包含 scope（agent、compaction、title、archive-title）、status（waiting、recovered、exhausted、cancelled）、attempt、delay、nextRetryAt 和 error 详情。当 `waitingFor` 为 network 时，重试不计入 maxRetries，待网络恢复后再继续。

token 计数相关的路由集中在 `RunTurnInput.llm` 中：

- `route` 用于区分 managed vs BYOK。
- `hostMaxOutputTokens` 与 `resolveHostMaxOutputTokens` 表达输出预算。
- `maxSerializedInputBytes` 与 `before_llm_call` 的 `maxSerializedInputBytes` 共同完成最终上下文准入。
- `payloadTransform` 与 `auxiliaryPayloadTransform` 供 hook 对 provider payload 做一致的形状操作，从而让 token 计数与实际发送形状保持一致。

**节内来源**
- [packages/shared/src/llm-error-classifier.ts:1-80](file://packages/shared/src/llm-error-classifier.ts#L1-L80)
- [packages/shared/src/llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)
- [packages/agent-core/src/pi-turn-runner/types.ts:40-160](file://packages/agent-core/src/pi-turn-runner/types.ts#L40-L160)
- [packages/agent-core/src/pi-turn-runner/hooks.ts:160-260](file://packages/agent-core/src/pi-turn-runner/hooks.ts#L160-L260)

### 协议与序列化约束

| 约束 | 规则 |
|---|---|
| wire 类型 | 事件统一为 `IRuntimeEvent`，runner 只消费 `PiEventWriter` |
| 顺序 | pi 并行 tool 事件经串行 queue 输出，保证历史与 terminal frame 顺序稳定 |
| 取消 | `AbortSignal` 先解除，再由 runner 转发到 `agent.abort()`；abort 事件不会无限残留 listener |
| 幂等 | 同一逻辑 turn 的重试可通过 `eventIdGenerator` 与 `runtimeSeqGenerator` 共享逻辑身份 |
| 提示快照 | 宿主管理 `PromptReadSnapshot`；invalid snapshot 必须抛出 `PromptSnapshotInvalidError` |
| 提示内容 | `Reminder.content` 必须恰好是一个完整 `<system-reminder>` 块 |
| 扩展顺序 | extension 之间不应相互 import；执行顺序来自 host 装配顺序 |
| 序列化边界 | agent-core 不引入 fs、SQLite、HTTP、子进程；host 负责把这些能力注入输入对象 |

**节内来源**
- [packages/agent-core/src/pi-turn-runner/events.ts:60-130](file://packages/agent-core/src/pi-turn-runner/events.ts#L60-L130)
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:230-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L230-L323)
- [packages/agent-core/src/prompt-read.ts:1-101](file://packages/agent-core/src/prompt-read.ts#L1-L101)
- [packages/agent-runtime/src/types.ts:1-40](file://packages/agent-runtime/src/types.ts#L1-L40)

## 依赖关系分析

```mermaid
graph LR
    Shared["shared<br/>llm-error-classifier<br/>llm-retry-event"] --> Core["agent-core<br/>pi-turn-runner / protocol"]
    Protocol["@mavis/protocol<br/>IRuntimeEvent"] --> Core
    Core["agent-core"] --> Runtime["agent-runtime"]
    Runtime --> Extensions["agent-extension"]
    Runtime --> Runner["PiTurnRunner"]
    Runner --> Shared
    Runtime --> Types["agent-runtime types"]
    Runtime --> Registry["agent-runtime registry"]
    Runtime --> Resolve["agent-runtime resolve"]
```

**图示来源**
- [packages/agent-core/src/pi-turn-runner/index.ts:1-100](file://packages/agent-core/src/pi-turn-runner/index.ts#L1-L100)
- [packages/agent-runtime/src/index.ts:1-80](file://packages/agent-runtime/src/index.ts#L1-L80)

agent-core 依赖 `@mavis/protocol`、`@mavis/shared`、pi-coding-agent、TypeBox、Zod 等，但它的 index.ts 不导入任何 host IO；`@mavis/agent-core/tools` 也只暴露运行时工具契约。agent-runtime 依赖 agent-core，并向主机暴露稳定的扩展 SPI。agent-extension 模块集中实现产品横切功能，但它们之间应保持单向依赖 host 契约或 core/runtime 契约，不应反向改变 runner 的轮次主循环。

潜在风险点是：

1. extension 执行顺序影响钩子顺序，但 extension 不得互相 import。
2. `on_llm_call_prepared` 是观察型，无法阻止请求，若某个 host 把重要请求写入遗漏，只能通过修复 pipeline 而不是 hack hook。
3. `after_llm_call` 中的 `replaceText` 不会影响 `after_tool_call` 已选定的工具调用，但可能影响 delivered assistant message。
4. `registry` 的 `failed` 状态一旦产生就会清除全部 contribution，因此扩展 `init` 必须做好部分失败保护。

**节内来源**
- [packages/agent-core/package.json:1-90](file://packages/agent-core/package.json#L1-L90)
- [packages/agent-runtime/package.json:1-26](file://packages/agent-runtime/package.json#L1-L26)
- [packages/agent-runtime/src/registry.ts:1-120](file://packages/agent-runtime/src/registry.ts#L1-L120)

## 性能考虑

1. **每轮对象隔离。** `PiTurnRunner` 不在不同 turn 之间复用 Agent、EventBridge 或队列，减少闭包泄漏风险，代价是每个 turn 有额外初始分配。
2. **串行事件队列。** 这牺牲了部分并行度，换来可预测的消息顺序与 stable ordering，适合 UI 与持久化下游。
3. **capture 按需开启。** `llmCaptureFactory` 默认不注入 capture，只有需要 Inspector 时才参与 turn 装配路径。
4. **指标 spans 在 finally 中结算。** 即使 throw、abort 或提前返回，`settle` 与 `finish` 也会平衡 busy time。
5. **prompt 快照有容量上限。** `BoundedInternalTurnPromptReadRegistry` 默认 128 个槽位，避免 long-lived session 积累 stale snapshot。
6. **提示内容长度控制。** `tool-output-budget` 与 `headTailPreview` 避免一次性把超大文本留在上下文。
7. **输出 token 预算最小化。** `hostMaxOutputTokens` 总是取现有值的最小值，避免下游模型 cap 意外放宽。
8. **重试有上限。** `output-limit-recovery`、`MAX_TURN_FAILURE_RECOVERIES` 与 retry policy 都不允许无限重试同一个 failure。
9. **指标标签保持低基数字符集。** `route`、`caller`、`wake`、`error_reason` 都用枚举或受限字符串，避免高基数 metric cardinality 爆炸。
10. **extension observer 与 reporter 必须失败隔离。** 多个扩展的 observer 都采用 try/catch，确保可观测性错误不会污染主线语义。

[本节不分析具体代码文件，仅提供通用性能指导]

## 故障排查指南

| 现象 | 建议检查点 | 相关文件 |
|---|---|---|
| turn 永远不结束 | 检查 `events.drain()` 是否有阻塞队列、`after_llm_call` 是否抛出、`signal` 是否正确 detach | `pi-turn-runner.ts`、`events.ts` |
| 终端显示空答案 | `terminal-response-recovery` 会重试一次，第二次为空则用 `terminal_empty` 失败 | `terminal-response-recovery.ts` |
| 响应被截断 | `output-limit-recovery` 最多重试一次；超限次数耗尽后报 `OUTPUT_LIMIT_EXHAUSTED_REASON` | `output-limit-recovery.ts` |
| Bash 子进程拿到密钥 | 检查 `MAVIS_BASH_ENV_SANITIZE`、`CI`、`scrub` 白名单与 `spawnPreflight` | `bash-subprocess-env.ts` |
| 提示词行为不一致 | 确认 `PromptReadSnapshot` 是否为 `found`，invalid 时必须抛 `PromptSnapshotInvalidError` | `prompt-read.ts` |
| 扩展生效顺序异常 | 检查 `resolveExtensions` 返回的最终列表顺序与 override 是否覆盖目标 id | `resolve.ts` |
| 扩展注册失败 | Registry 进入 `failed` 并清空 contributions；重复 id 会抛错 | `registry.ts` |
| LLM 指标 label 异常 | 确保错误经由 `llm-error-classifier` 统一归类，不要在各处自定义 bucket | `llm-error-classifier.ts` |
| 客户端收到重复或丢失事件 | 核对 `eventIdGenerator` 与 `runtimeSeqGenerator` 是否随逻辑 turn 稳定复用 | `types.ts`、`pi-turn-runner.ts` |

**节内来源**
- [packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts:230-323](file://packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L230-L323)
- [packages/agent-core/src/pi-turn-runner/events.ts:60-220](file://packages/agent-core/src/pi-turn-runner/events.ts#L60-L220)
- [packages/agent-extension/src/terminal-response-recovery.ts:1-131](file://packages/agent-extension/src/terminal-response-recovery.ts#L1-L131)
- [packages/agent-extension/src/output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)
- [packages/agent-core/src/bash-subprocess-env.ts:120-200](file://packages/agent-core/src/bash-subprocess-env.ts#L120-L200)
- [packages/agent-core/src/prompt-read.ts:1-101](file://packages/agent-core/src/prompt-read.ts#L1-L101)
- [packages/agent-runtime/src/resolve.ts:1-102](file://packages/agent-runtime/src/resolve.ts#L1-L102)
- [packages/agent-runtime/src/registry.ts:1-120](file://packages/agent-runtime/src/registry.ts#L1-L120)
- [packages/shared/src/llm-error-classifier.ts:1-80](file://packages/shared/src/llm-error-classifier.ts#L1-L80)

## 结论

`agent-core` 与 `agent-runtime` 形成清晰的两层内核：

1. `agent-core` 承担纯 TS 的 Agent 循环装配、事件标准化、工具契约、bash 环境安全和内部提示词快照传递。`PiTurnRunner` 是所有 host turn 调用的稳定锚点。
2. `agent-runtime` 用 `createAgentRuntime` 作为唯一入口，用 `resolveExtensions` 确定执行顺序，用 `Registry` 保证扩展初始化、enabled 覆盖与 per-turn 装配处于可证明的安全状态。

Session 与 turn 的边界由 sessionId、turnId、history 投影和 event writer 共同表达；计划、工具输出、源引用、权限、恢复、提醒、会话报告和逃逸 guard 都以 extension 的形式挂在明确的 hook 或提醒接口上。错误分类、重试事件和 token 路由则在 `shared` 与 `types` 中被收敛为低基数、可观测且可解释的行为。

对使用者而言，最重要的几条经验是：

- 不要在 extension 中相互 import，依赖装配顺序；
- 不要把持久化放在 Registry 里；
- 不要用 `on_llm_call_prepared` 阻断请求；
- 输出预算、提示词 snapshot、事件身份与失败分类必须由 host 在 `RunTurnInput` 中正确注入；
- 恢复类 extension 只做有限次补救，失败必须可见。