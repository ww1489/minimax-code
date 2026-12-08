# 扩展点：plugin-hooks 与 session-report

<cite>
**本文档引用的文件**
- [contracts.ts](file://packages/agent-modules/plugin-hooks/src/contracts.ts)
- [coordinator.ts](file://packages/agent-modules/plugin-hooks/src/coordinator.ts)
- [runner.ts](file://packages/agent-modules/plugin-hooks/src/runner.ts)
- [command-executor.ts](file://packages/agent-modules/plugin-hooks/src/command-executor.ts)
- [command-invocation.ts](file://packages/agent-modules/plugin-hooks/src/command-invocation.ts)
- [effort.ts](file://packages/agent-modules/plugin-hooks/src/effort.ts)
- [output-artifacts.ts](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts)
- [parser.ts](file://packages/agent-modules/plugin-hooks/src/parser.ts)
- [wire-tool-adapter.ts](file://packages/agent-modules/plugin-hooks/src/wire-tool-adapter.ts)
- [index.ts](file://packages/agent-modules/plugin-hooks/src/index.ts)
- [plugin-recommendation-config.ts](file://packages/config/src/plugin-recommendation-config.ts)
- [session-report-service.ts](file://packages/agent-modules/session-report/src/session-report-service.ts)
- [llm-call-report-store.ts](file://packages/agent-modules/session-report/src/llm-call-report-store.ts)
- [session-report-contracts.ts（contracts.ts）](file://packages/agent-modules/session-report/src/contracts.ts)
- [session-report-index.ts](file://packages/agent-modules/session-report/src/index.ts)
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
10. [附录：自定义 Plugin Hook 实现步骤](#附录自定义-plugin-hook-实现步骤)

## 引言
本章节面向扩展点使用者与集成者，系统说明 `plugin-hooks`（插件钩子执行框架）与 `session-report`（会话报告采集服务）两个模块的设计与实现。`plugin-hooks` 定义了一套可被 Host（Desktop/Cloud/local-runtime-v2）调用的“命令式”插件协议边界，并在每个事件到来时按顺序协调多个插件、并行执行、合并决策；在资源开销、输出体积、超时、异常回滚上提供统一的约束。`session-report` 负责在会话结束时把可审计的产物打包成独立快照，并持久化 LLM 调用记录，供上层消费与对外上报。

## 项目结构
`plugin-hooks` 位于 `packages/agent-modules/plugin-hooks/src`，以契约 + 编排 + 执行的分层组织：`contracts.ts` 给出协议边界；`coordinator.ts` 做生命周期与顺序编排；`runner.ts` 作为任务执行器；`command-executor.ts` / `command-invocation.ts` 处理外部进程指令；`effort.ts` / `output-artifacts.ts` 管理资源限制与产物规范；`parser.ts` 负责参数解析；`wire-tool-adapter.ts` 将 hooks 包装为 PiTurnRunner 可调用的标准工具接口。

`session-report` 位于 `packages/agent-modules/session-report/src`，包含报告收集服务、LLM 调用记录持久化以及事件数据结构契约。业务层通过 `local-runtime-v2` 在会话结束处消费该服务。

```mermaid
graph TB
    subgraph "plugin-hooks"
        contracts["contracts.ts<br/>协议边界"]
        parser["parser.ts<br/>参数解析"]
        coordinator["coordinator.ts<br/>生命周期与顺序编排"]
        runner["runner.ts<br/>任务执行器"]
        executor["command-executor.ts<br/>子进程执行"]
        invocation["command-invocation.ts<br/>指令解析与 Shell/Exec 形式"]
        effort["effort.ts<br/>资源开销计量"]
        artifacts["output-artifacts.ts<br/>输出产物规范"]
        wire["wire-tool-adapter.ts<br/>Hook 工具适配"]
    end

    subgraph "session-report"
        reportService["session-report-service.ts<br/>报告收集服务"]
        llmStore["llm-call-report-store.ts<br/>LLM 调用记录持久化"]
        reportContracts["contracts.ts<br/>事件数据结构"]
    end

    contracts --> parser
    contracts --> coordinator
    coordinator --> runner
    runner --> executor
    executor --> invocation
    contracts --> effort
    contracts --> artifacts
    contracts --> wire
    reportContracts --> reportService
    reportContracts --> llmStore
```

**图表来源**
- [contracts.ts:1-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L284)
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)
- [session-report-service.ts:1-200](file://packages/agent-modules/session-report/src/session-report-service.ts#L1-L200)

**小节来源**
- [index.ts](file://packages/agent-modules/plugin-hooks/src/index.ts)
- [session-report-index.ts](file://packages/agent-modules/session-report/src/index.ts)

## 核心组件
- **`contracts.ts`**：声明插件协议的全部公开类型与常量，包括 `PLUGIN_HOOK_EVENTS`、`PluginHookCommandHandler`、`PluginHookEventInput`、`PluginHookDecision`、`PluginHookRunResult`、`PluginHookDiagnostic`、`PluginSubagentRegistration` 等，是插件作者、Host 与运行时之间唯一契约。
- **`coordinator.ts`**：拥有会话级状态（活动插件、空闲计时、显式/空闲 SessionEnd、子代理注册），按 Turn 生命周期编排 `SessionStart` → `UserPromptSubmit` → `Stop/SubagentStop` → `SessionEnd`，并对并发、重试、归属权变更提供保护。
- **`runner.ts`**：从传入处理器清单中筛选匹配项，按 `compareHandlers` 排序后并发调度，合并决策与诊断，统一暴露超时、溢出、进程退出、输入非法等失败码。
- **`command-executor.ts`**：默认本地子进程执行器，限定 64 KiB 输出、支持超时/中止/溢出三类非退出原因，并释放剩余进程组。
- **`command-invocation.ts`**：把 hook 配置中的命令字符串或 exec 形式展开成真实可执行指令，同时兼容远端场景下的 POSIX Shell 展开。
- **`effort.ts`**：把上游 Effort 字段投影为 Compatible/Hook 侧可读的 `{ level }`，仅在值合法时产出。
- **`output-artifacts.ts`**：为不同 SourceFormat 的 Hook 输出设置字符/Token 上限，对超长文本进行溢出写入并限制会话级产物大小与数量，同时清理旧产物。
- **`parser.ts`**：解析 hooks 文档，校验事件名、matcher、timeout 范围、modules 后缀集合，产生 `PluginHookDiagnostic` 供上层修复提示。
- **`wire-tool-adapter.ts`**：把 Hook 适配器转换为 PiTurnRunner 期望的标准工具形参，并提供 MCP/原生入参恢复与路径解析能力。

**小节来源**
- [contracts.ts:1-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L284)
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)
- [command-invocation.ts](file://packages/agent-modules/plugin-hooks/src/command-invocation.ts)
- [effort.ts:1-10](file://packages/agent-modules/plugin-hooks/src/effort.ts#L1-L10)
- [output-artifacts.ts:1-120](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts#L1-L120)
- [parser.ts:1-100](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L100)
- [wire-tool-adapter.ts](file://packages/agent-modules/plugin-hooks/src/wire-tool-adapter.ts)

## 架构总览
以下序列图展示了单次 Turn 的完整调用链路：`local-runtime-v2` 调用 coordinator，coordinator 用 runner 串行触发 `SessionStart`、`UserPromptSubmit`、`Stop`，而中间的工具调用则由 wire-tool-adapter 桥接到 Hook 命令。

```mermaid
sequenceDiagram
    participant Host as "local-runtime-v2"
    participant Coord as "PluginHookCoordinator"
    participant Runner as "PluginHookRunner"
    participant Exec as "CommandExecutor"
    participant Child as "Hook 子进程"

    Host->>Coord: beginTurn(handlers, sessionId, turnId, ...)
    Coord->>Runner: run(SessionStart handlers)
    Runner->>Exec: spawn(command/env/stdin)
    Exec->>Child: 启动 detached 进程
    Child-->>Exec: stdout/stderr(≤64KiB)
    Exec-->>Runner: outcome(exit/timeout/aborted/overflow/error)
    Runner-->>Coord: mergeRunResults(decision, diagnostics)

    Host->>Coord: runEvent(PreToolUse / PostToolUse)
    Coord->>Runner: run(tool-specific handlers)
    Runner->>Exec: spawn(...)
    Exec->>Child: 启动
    Child-->>Exec: structured/plain JSON
    Exec-->>Runner: parsed decision
    Runner-->>Coord: updatedInput / updatedResult
    Coord-->>Host: merged decision

    Host->>Coord: finishTurn(...)
    Coord->>Runner: run(SubagentStop or Stop handlers)
    Runner-->>Coord: final result
    Coord-->>Host: Turn 完成，进入空闲计时
```

**图表来源**
- [coordinator.ts:200-600](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L200-L600)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)

## 详细组件分析

### 插件协议边界：contracts.ts
`contracts.ts` 是整个插件生态的 API 合约。核心要点如下：
- **事件模型**：`PLUGIN_HOOK_EVENTS` 定义了允许的事件名集合，`PluginHookEventName` 为其联合类型，Host 不应引入未登记事件。
- **处理器描述**：`PluginHookCommandHandler` 描述了单个 Hook 的来源格式（MINIMAX/CLAUDE/CODEX）、插件根目录、是否由用户/工程配置文件驱动、事件名、命令与参数（exec/shell 两种形式）、condition/matcher、超时、Codex 专用上下文限制与声明顺序。
- **事件负载**：`PluginHookEventInput` 携带 sessionId、turnId、转写稿路径、cwd、model、permissionMode、effort、promptId、subagentContext、toolProvenance、matcherValue、payload 等字段，其中 payload 由 Host 按需附加（如 agent_id/agent_type）。
- **决策对象**：`PluginHookDecision` 承载最终判断结果、权限决策作用域、PreToolUse 的 updatedInput、SystemMessage、continue/stopReason 等控制字段，是 Host 与模型可见行为的唯一桥梁。
- **诊断对象**：`PluginHookRunDiagnostic` 在 `PluginHookDiagnostic` 之上增加诊断代码与结构化位置信息，诊断代码涵盖 `HOOK_ABORTED`、`HOOK_INVALID_INPUT`、`HOOK_INVALID_OUTPUT`、`HOOK_PROCESS_ERROR`、`HOOK_PROCESS_EXITED`、`HOOK_TIMEOUT`。
- **子代理**：`PluginSubagentRegistration` 用于父/子会话身份映射，使 `SubagentStart`/`SubagentStop` 能携带跨层级上下文。
- **观测接口**：`PluginHookObserver` 允许注入 onHandler/onEvent，对 Hook 生命周期做可观测上报，且内部捕获错误以保证“可观测性必须始终是非关键的”。

**小节来源**
- [contracts.ts:1-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L284)

### 编排引擎：coordinator.ts
`PluginHookCoordinator` 是插件生命周期的“主人”，它维护：
- **会话状态表**：`Map<sessionId, SessionState>`，跟踪活跃插件、空闲锚点、待执行 SessionEnd、transcript 与 SessionEnd cleanup 引用。
- **闲置自动结束**：`SESSION_IDLE_MS = 30 分钟`，若当前没有 Turn 或子代理执行，则调度 `endIdleSession`。
- **显式 SessionEnd 栅栏**：`performSessionEnd` 在未就绪时会以 `SESSION_END_FENCE_RETRY_MS = 1s` 循环重试，直到 Turn 真正空闲；`endAllSessions` 在 logout 扫描失败后仍会把遗留会话重新排队。
- **归属权变更保护**：`bindSessionOwnershipClaim` / `rollbackSessionOwnershipClaim` 配合 `sessionEndFence`，使得新拥有方替换旧持有者在 CAS 层面的正确回退。
- **Turn 准入事务**：`beginTurn` 通过 `captureAdmissionTransaction` 提交承诺；一旦准备阶段失败则回滚已创建的 transcript/产物，避免悬挂资源。
- **顺序语义**：compact 先于 activation，两者均使用 `eventInput('SessionStart', ...)` 区分 source；`stopsTurnLifecycle` 检测 `decision.continue === false || decision.decision === 'deny'` 提前短路。
- **结果上报隔离**：`reportSessionEndResult` 以 `SESSION_END_REPORT_BUDGET_MS = 1s` 限定时序预算，保证下游报告投递不阻塞沙箱释放流程。

```mermaid
flowchart TD
    Start(["beginTurn"]) --> Drain["清空上一个显式 SessionEnd"]
    Drain --> CheckInherited{"是否存在子代理继承?"}
    CheckInherited -->|是| EarlyAllow["返回 allow 空结果"]
    CheckInherited -->|否| CollectPlugins["按 identity 分组插件"]
    CollectPlugins --> RemoveOld["移除不再存在的插件并清理产物"]
    RemoveOld --> DecideSource["resolveSessionStartSource"]
    DecideSource --> RunCompact["运行 compacting SessionStart"]
    RunCompact --> CompactStopped{"compact 停止 Turn?"}
    CompactStopped -->|是| MergeReturn["合并并返回"]
    CompactStopped -->|否| RunActivation["运行 activation SessionStart"]
    RunActivation --> ActivationStopped{"activation 停止 Turn?"}
    ActivationStopped -->|是| MergeReturn
    ActivationStopped -->|否| RunPrompt["运行 UserPromptSubmit"]
    RunPrompt --> MergeReturn
    EarlyAllow --> End(["返回"])
    MergeReturn --> End
```

**图表来源**
- [coordinator.ts:200-600](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L200-L600)

**小节来源**
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [coordinator.ts:600-997](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L600-L997)
- [coordinator.ts:998-1299](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L998-L1299)

### 任务执行器：runner.ts
`PluginHookRunner.run` 的职责是把 Handler 列表变成一次事件的执行结果，关键逻辑包括：
- **不可用适配器跳过**：PostToolUse 需要 vendor tool response 适配时，无法无损投影的 Handler 会被标记为 `HOOK_INVALID_INPUT` 并记录警告。
- **选择与排序**：仅保留 `handler.event === input.event`、source 支持、`matches` 与 `matchesCondition` 通过的处理器，然后按 `compareHandlers` 排序，保证同名插件内稳定有序。
- **事件预算**：普通事件 `ORDINARY_EVENT_BUDGET_MS = 15s`，`SessionEnd` 缩短到 `SESSION_END_BUDGET_MS = 3s`；当某处理器开始时间已超过剩余预算时直接返回 `HOOK_TIMEOUT`。
- **并发调度**：`mapWithConcurrency` 按上限并发执行，每个结果标注 `completionOrder` 以便在 PreToolUse 场景取最新的 Compatible rewrote input。
- **CODEX 优先规则**：首个 CODEX 获胜分支决定 reason 与 stopReason；PreToolUse deny 时删除 updatedInput，防止被阻断命令仍被改写。
- **决策合并**：`mergePluginHookDecisions` 自左向右累加决策，diagnostics 直接拼接。

```mermaid
flowchart TD
    Entry(["run(handlers, input)"]) --> Filter["筛选 event/source/matches/condition 的 Handler"]
    Filter --> Sort["compareHandlers 排序"]
    Sort --> Concurrency{"剩余事件预算 ≤ 0 ?"}
    Concurrency -->|是| Timeout["返回 HOOK_TIMEOUT"]
    Concurrency -->|否| MapExecute["mapWithConcurrency 并发执行"]
    MapExecute --> PerHandler{"每个 Handler 执行结果"}
    PerHandler --> Code["汇总 diagnostic / decision"]
    Code --> CodexRule["应用 CODEX winning reason / stopReason"]
    CodexRule --> PreToolUseCheck{"event 为 PreToolUse ?"}
    PreToolUseCheck -->|是| ApplyRewrite["取最后完成的 compatible updatedInput"]
    ApplyRewrite --> Observe["observer.observeEvent"]
    PreToolUseCheck -->|否| Observe
    Observe --> Return(["返回 merged decision + diagnostics"])
```

**图表来源**
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [runner.ts:200-500](file://packages/agent-modules/plugin-hooks/src/runner.ts#L200-L500)

**小节来源**
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [runner.ts:200-500](file://packages/agent-modules/plugin-hooks/src/runner.ts#L200-L500)

### 指令执行模型：command-executor.ts / command-invocation.ts
- **command-executor**：默认 `spawnHookCommand` 通过 `child_process.spawn` 创建子进程，stdin 先关闭前写入序列化后的 Hook Input，stdout/stderr 采用 64 KiB 上限截断，任何超出都会触发溢出并中断收集。`waitForChild` 对 timeout/signal/overflow 三路竞争，最终以 exit code 为主干返回 outcome；非 exit 原因一律补全 `processKilled`。额外还释放了剩余进程组（`terminateRemainingProcessGroup`）。
- **command-invocation**：`resolveHookCommandInvocation` 把配置中的 `command` + `args` 或 shell 形式展开为实际可执行的 command/args/shell 标志；当 host 指定 remote 时强制使用 POSIX Shell 展开，且不探测本地可执行文件，从而适配远端计算节点。
- **环境变量与占位符**：`prepareExecution` 构造仅含 Hook 变量的环境（用户/工程 handler 走 MINIMAX_HOOKS_DIR/MINIMAX_HOOKS_DATA），其余 handler 暴露 PLUGIN_ROOT/CLAUDE_PLUGIN_ROOT/CODEX_PLUGIN_ROOT 等变量，并依据源格式注入 CLAUDE_EFFORT。命令行占位符通过 `expandHookPlaceholders` 替换。

**小节来源**
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)
- [command-invocation.ts](file://packages/agent-modules/plugin-hooks/src/command-invocation.ts)
- [runner.ts:200-500](file://packages/agent-modules/plugin-hooks/src/runner.ts#L200-L500)

### 资源开销计量：effort.ts
`effort.ts` 只有一个导出函数 `pluginHookEffort(level)`，其语义是把上游 Effort 字串投影为兼容的 `PluginHookEffort`：只有值是 `low | medium | high | xhigh | max` 之一时才返回 `{ level }`，否则返回 `undefined`。该值最终会被写入 `CLAUDE_EFFORT` 环境并透传给 Hook 子进程，成为插件侧“资源开销”的唯一权威来源。

**小节来源**
- [effort.ts:1-10](file://packages/agent-modules/plugin-hooks/src/effort.ts#L1-L10)
- [contracts.ts:1-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L284)

### 输出产物规范：output-artifacts.ts
该文件定义了 Hook 输出的限额与清理策略：
- **限额来源**：`handlerOutputLimit` 根据 sourceFormat 选择策略——CLAUDE 使用 10,000 字符上限；CODEX 使用 `additionalContextLimit`（默认 2,500 token，值为 0 表示禁用 spilling）；其他采用最大 64 KiB 字符上限。
- **长度裁剪**：`spillOversizedHookText` 会裁剪过长的 reason/systemMessage/stopReason/continuePrompt/postToolFeedback/terminalSequence 等字段。
- **updatedResult 特殊处理**：CLAUDE 格式的 `updatedResult` 走 `boundHookOutputValue`，对数组逐项递归、对象递归过滤，并以字节规模上限保护会话产物总量（8 MiB）和文件数（64）。
- **清理职责**：`cleanupPluginHookSessionArtifacts` 集中删除每个插件专属会话目录；`MANAGED_OUTPUT_ROOT` 位于 OS tmpdir，避免污染用户数据区。
- **生命周期绑定**：会话销毁、插件摘除、Turn 失败回滚时都会调用相应清理函数，保证无孤儿目录。

**小节来源**
- [output-artifacts.ts:1-120](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts#L1-L120)

### 参数解析：parser.ts
`parsePluginHookDocuments` 把一组 hooks 文档转化为 `PluginHookSet`（handlers/diagnotics/modules），主要校验点：
- **事件白名单**：不在 `EVENT_NAMES` 内的事件报 `HOOK_EVENT_UNSUPPORTED`。
- **schema 形状**：顶层 `hooks` 必须是对象；事件组只能是数组；`group.hooks` 必须是数组；`matcher` 只接受字符串且在 MINIMAX 下不允许空 matcher。
- **Matcher 合法性**：由 `isValidMatcher` 结合 sourceFormat 判定。
- **声明顺序**：全局递增 `declarationOrder`，最终下发到 `PluginHookCommandHandler.declarationOrder`，保证 Hook 间确定性的执行先后。
- **modules 校验**：MINIMAX 模式下要求 modules 仅含一个相对路径且具备 `.js/.mjs/.cjs/.jsx/.ts/.mts/.cts/.tsx` 后缀，否则给出 `HOOK_MODULES_INVALID` 与对应修复文案。
- **超时默认值与上限**：默认 5,000ms，绝对不得超过 `MAX_TIMEOUT_MS = 10,000ms`。
- **可执行处理器上限**：单份文档最多 `MAX_EXECUTABLE_HANDLERS = 64`，防止滥用。

**小节来源**
- [parser.ts:1-100](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L100)

### 工具适配：wire-tool-adapter.ts
该模块让 Hooks 能够作为标准 Tool 被 `PiTurnRunner` 调用：
- **身份适配**：`adaptToolIdentity` 把 Hook 名称映射为目标工具的 runtime 标识，使 Host 能以统一方式发现。
- **输入适配**：`isMcpToolInput` / `restoreNativeToolInput` / `hasCompatibleJsonShape` / `hasOnlyKeys` 共同完成 MCP 入参形态识别与结构校验，确保 Hook 收到的 payload 符合契约。
- **路径解析**：`resolveHookFilePath` 在 Hook 内相对路径解析时使用 plugin root 而非宿主 cwd。
- **后端决策绑定**：`boundHandlerDecision` 在此处参与最终决策的数值/字符串限制，是 output-artifacts 的限制入口。

**小节来源**
- [wire-tool-adapter.ts](file://packages/agent-modules/plugin-hooks/src/wire-tool-adapter.ts)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)

### 插件推荐机制在业务层的落地：plugin-recommendation-config.ts
`packages/config/src/plugin-recommendation-config.ts` 暴露了业务层对插件推荐的读取与拼装方式。该配置层负责：
- 从配置文件中读取可用插件集合及其元数据（名称、版本、能力标签、来源等）。
- 把推荐结果映射到 Host 侧的“启用插件名单”，供 `PluginHookCoordinator.setEnabledPluginResolver` 订阅。
- 与 `coordinator.ts` 的 `enabledPluginNames` 协同：SessionEnd 阶段按该集合过滤要执行 Hook 的插件，使得推荐配置可直接影响生命周期行为。

因此，插件发现的链路是：**配置文件 → 业务层推荐服务 → 启用名单 → coordinator 过滤 → runner 执行**。推荐本身不参与执行排序，但能决定哪些插件能在当前会话生效。

**小节来源**
- [plugin-recommendation-config.ts](file://packages/config/src/plugin-recommendation-config.ts)
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)

## 依赖关系分析
`plugin-hooks` 的依赖是自顶向下单向流动：契约 → 编排 → 执行 → 指令 → 子系统。

```mermaid
graph LR
    Contracts["contracts.ts"] --> Coordinator["coordinator.ts"]
    Contracts --> Runner["runner.ts"]
    Contracts --> Artifacts["output-artifacts.ts"]
    Contracts --> Parser["parser.ts"]
    Contracts --> Effort["effort.ts"]

    Coordinator --> Runner
    Coordinator --> Artifacts
    Runner --> CommandExecutor["command-executor.ts"]
    Runner --> CommandInvocation["command-invocation.ts"]
    Runner --> WireToolAdapter["wire-tool-adapter.ts"]
    Runner --> Parser
    Runner --> Artifacts
```

**图表来源**
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)

**小节来源**
- [coordinator.ts:1-200](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L200)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)

## 性能考量
- **事件预算分层**：普通事件 15 秒、`SessionEnd` 3 秒；处理器级别还会用“事件起点时刻 + 剩余预算”裁剪每个 handler 的超时，防止单个 Hook 拖垮整轮。
- **并发执行**：命令执行器内部以有限并发拉满吞吐，同时通过 `activeExecutions` 集合追踪所有活跃 Promise，便于 `dispose()` 中全部 `allSettled`。
- **输出体积上限**：子进程 stdout/stderr 上限 64 KiB，避免大文本撑爆内存；Hook 输出的 reason/feedback 等字段再受字符/Tokens 双重限制。
- **产物清理**：会话销毁时统一删除产物目录，并以 `unref()` 定时器降低 Node 进程常驻压力。
- **SessionEnd 批量收尾**：`endIdleSessions` 使用固定并发度与共享释放期限（3 秒），未被覆盖的会话留在沙箱 teardown 阶段继续执行。

[本节为通用性能指导，无需特定文件来源]

## 故障排查指南
以下是各失败码的含义与定位建议：

| 诊断代码 | 含义 | 常见原因 | 排查方向 |
|---|---|---|---|
| `HOOK_INVALID_INPUT` | 输入验证失败或 vendor tool response 无法无损适配 | match/condition 未命中、Payload 结构不符、post-tool adapter 缺失 | 检查 `matches`/`matchesCondition` 与 `wire-tool-adapter` 校验 |
| `HOOK_INVALID_OUTPUT` | 子进程输出非法或超出结构/长度限制 | stdout 不是合法 JSON 或超出上限 | 查看 Hook 输出格式、`additionalContextLimit` |
| `HOOK_PROCESS_ERROR` | 无法启动子进程或其他运行时错误 | 路径不存在、权限不足 | 确认 command/exec 可执行性、`pluginDataDir` 存在 |
| `HOOK_PROCESS_EXITED` | 子进程非零退出 | Hook 自身逻辑异常 | 检查 stderr、exit code=2 的特殊拦截语义 |
| `HOOK_TIMEOUT` | 超过超时/事件预算 | 执行耗时过长 | 调整 `timeoutMs`、优化算法 |
| `HOOK_ABORTED` | 因 Turn 超写、dispose 或栅栏信号中止 | 新的 Turn 抢占、容器回收 | 属正常竞态，无需干预 |

此外，`observeHandler` 与 `observeEvent` 均为 best-effort，即使它们抛出异常也不会改变 Hook 行为，适合接入外部遥测。

**小节来源**
- [runner.ts:200-500](file://packages/agent-modules/plugin-hooks/src/runner.ts#L200-L500)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)

## 结论
`plugin-hooks` 以强契约为核心，把“命令式 Hook”抽象为可预测、可审计、可回滚的执行模型；`coordinator` 负责复杂的生命周期并发安全，`runner` 负责可观测的调度与合并，`command-executor` / `command-invocation` 负责进程与安全边界，`effort` / `output-artifacts` 负责资源与产出约束，`parser` / `wire-tool-adapter` 完成配置与工具桥接。`session-report` 则以独立的方式采集历史树与 LLM 调用记录，保证审计产物不因部分历史丢失而整体失败。两者组合构成了可扩展 Agent 运行时的重要横切能力。

[本节为总结，无需特定文件来源]

## 附录：自定义 Plugin Hook 实现步骤
下面给出从零到测试的完整流程，覆盖定义、执行、注册、容错与报告写入。

### 第一步：定义 Contract
在插件仓库中定义自己的 Hook 输入与输出结构，并通过 `PluginHookDecision` 返回必要字段：
- 至少填充 `decision`（`allow/deny/ask/defer`）；如需阻止模型继续执行，补充 `continue: false` 及 `stopReason`。
- 如需修改工具输入，在 `PreToolUse` 中使用 `updatedInput`；注意 deny 情形下会删除该字段。
- 通过 `reason` / `additionalContext` / `systemMessage` / `continuePrompt` / `postToolFeedback` 传递人类可读解释，长度受 `output-artifacts.ts` 限制。
- 可通过 `systemMessage` 或 `interrupt`（Compatible 的 deny-only 停止请求）表达阻断意图。

参考契约：
- [contracts.ts:1-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L284)

### 第二步：编写 Executor / Runner
Hook 命令可以是 shell-form 或 exec-form 形式。无论哪种形式：
- 从 stdin 读取已序列化的 Hook 输入，从 `pluginRoot`/`pluginDataDir` 读取上下文。
- 返回 JSON；非零退出码中 2 会被视为“显式退出二”的特殊策略，可与结构化输出合并。
- 遵守 64 KiB 输出上限，否则会收到 `HOOK_TIMEOUT`/`HOOK_INVALID_OUTPUT` 类型的降级反馈。
- 如需读取模型 Effort，使用 `CLAUDE_EFFORT` 环境变量（已在 `prepareExecution` 中自动注入）。

参考实现位置：
- [runner.ts:200-500](file://packages/agent-modules/plugin-hooks/src/runner.ts#L200-L500)
- [command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)
- [command-invocation.ts](file://packages/agent-modules/plugin-hooks/src/command-invocation.ts)

### 第三步：注册到 Coordinator
在 Host 侧把解析后的处理器清单交给 `coordinator`：
- 调用 `coordinator.beginTurn({ handlers, sessionId, turnId, prompt, cwd, transcriptPath, model, permissionMode, effort, resumeExistingSession })` 开始 Turn。
- 在工具调用前后分别通过 `coordinator.runEvent(...)` 触发 `PreToolUse` / `PostToolUse`。
- 调用 `coordinator.finishTurn(...)` 触发 `Stop` 或 `SubagentStop`。
- 如需影响会话期启停，使用 `completeTurn` / `completeSessionActivity`；需要显式结束会话时调用 `endSession` / `endAllSessions`。
- 使用 `setEnabledPluginResolver` 对接 `plugin-recommendation-config.ts` 产出的启用名单。

参考实现位置：
- [coordinator.ts:200-600](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L200-L600)
- [plugin-recommendation-config.ts](file://packages/config/src/plugin-recommendation-config.ts)

### 第四步：通过 Test 验证
测试应覆盖以下路径：
- **成功分支**：返回 `allow`、`updatedInput`、`updatedResult`（CLAUDE）。
- **失败分支**：非零退出码、输出非法、超时、OOM 溢出。
- **短路分支**：`continue: false` 或 `deny` 后不应继续执行后续 Handler。
- **并发/去重**：相同插件多次声明时的 `declarationOrder` 稳定性与 `groupByPlugin` 聚合结果。
- **幂等性与回滚**：`beginTurn` 的 admission transaction rollback 应清理产物并恢复 idle 状态。

测试重点可参照：
- [parser.ts:1-100](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L100)
- [runner.ts:1-200](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L200)

### Hook 执行失败、超时与重复调用的容错策略
- **执行失败**：`HOOK_PROCESS_ERROR`、`HOOK_PROCESS_EXITED`、`HOOK_INVALID_OUTPUT` 会以诊断形式累积，不会抛到调用栈；Host 可选择终止 Turn（`continue: false`）或降级继续。
- **超时**：事件预算用完后下一个处理器直接记 `HOOK_TIMEOUT`；命令层也有父子三层超时（event budget → handler.timeoutMs → command-executor watchdog），任何一层触发都返回对应诊断。
- **重复调用**：
  - 同一 Turn 内重复 `beginTurn` 会通过 `drainExplicitSessionEndBeforeTurn` 阻塞等待上一次显式 SessionEnd 清理完毕，并在 2 秒未结束时抛出“Previous Plugin SessionEnd is still finalizing”。
  - 若仍有 `pendingSessionEnd`，直接抛出“Previous Plugin SessionEnd is pending”，防止新旧会话重叠导致 old-session 清理与新 Turn 产生竞态。
  - `endSession` 对同一 sessionId 的并发调用会复用同一个 AbortController + 任务 promise，达到幂等。
  - `activeExecutions` 与 `disposed` 标志保证 `dispose()` 只清理一次。

参考实现位置：
- [coordinator.ts:200-600](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L200-L600)
- [coordinator.ts:998-1299](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L998-L1299)

### 如何把报告写入 session-report store 以供审计
会话报告的采集与服务在 `session-report-service.ts`，其设计要点是：
- **可分片失败**：`collect` 对每个子会话逐个尝试 `inspectSession` / `listChildren` / `collectSessionFiles`，任何一环的失败都会被加入 `skipped` 列表，而不会中断整体收集；`session-report-collection.json` 会带上 schemaVersion 与 skipped 明细。
- **安全扫描**：遍历目录时拒绝符号链接、拒绝路径逃逸（`pathInside`），并把 `llm-call`、`llm-context-inspector`、`.DS_Store`、原子发布临时文件等忽略掉。
- **必需工件校验**：每份会话期望有 `manifest.json`，缺失时记录 `manifest_missing`；task 型会话还会尝试注入 `task-agent-definition.json`，缺失时同样纳入 skipped。
- **唯一性保证**：同名 artifact 只保留一份，其它标记为 `duplicate_artifact`。
- **LLM 调用记录持久化**：`llm-call-report-store.ts` 提供独立的写入能力，配合 session-report 收集的 `*.llm-call.*` 临时文件命名约定，保证审计链路的闭合。

```mermaid
flowchart TD
    C1(["collect(sessionId)"]) --> V1{"sessionId 为空?"}
    V1 -->|是| E1["抛出 session_report_session_id_required"]
    V1 -->|否| W1["collectSubtree(rootSessionId)"]
    W1 --> I1["inspectSession + listChildren"]
    I1 --> F1["collectSessionFiles 逐目录扫描"]
    F1 --> S1{"发现 .llm-call.* 文件?"}
    S1 -->|是| A1["collectLlmCallReportArtifact"]
    S1 -->|否| N1["普通文件 lstat + realpath 校验"]
    A1 --> U1["去重: 同名 artifact"]
    N1 --> U1
    U1 --> T1{"skipped 列表非空?"}
    T1 -->|是| J1["生成 session-report-collection.json"]
    T1 -->|否| O1(["返回 SessionReportManifest"])
    J1 --> O1
```

**图表来源**
- [session-report-service.ts:1-200](file://packages/agent-modules/session-report/src/session-report-service.ts#L1-L200)

**小节来源**
- [session-report-service.ts:1-200](file://packages/agent-modules/session-report/src/session-report-service.ts#L1-L200)
- [llm-call-report-store.ts](file://packages/agent-modules/session-report/src/llm-call-report-store.ts)

[本节为步骤性内容，引用来自具体文件的位置，不含额外实现细节]