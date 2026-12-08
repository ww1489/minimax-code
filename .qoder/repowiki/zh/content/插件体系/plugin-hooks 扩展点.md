# plugin-hooks 扩展点

<cite>
**本文引用的文件**   
- [packages/agent-modules/plugin-hooks/src/index.ts](file://packages/agent-modules/plugin-hooks/src/index.ts)
- [packages/agent-modules/plugin-hooks/src/parser.ts](file://packages/agent-modules/plugin-hooks/src/parser.ts)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts](file://packages/agent-modules/plugin-hooks/src/command-executor.ts)
- [packages/agent-modules/plugin-hooks/src/coordinator.ts](file://packages/agent-modules/plugin-hooks/src/coordinator.ts)
- [packages/agent-modules/plugin-hooks/src/effort.ts](file://packages/agent-modules/plugin-hooks/src/effort.ts)
- [packages/agent-modules/plugin-hooks/src/output-artifacts.ts](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts)
- [packages/agent-modules/plugin-hooks/src/runner.ts](file://packages/agent-modules/plugin-hooks/src/runner.ts)
- [packages/config/src/plugin-recommendation-config.ts](file://packages/config/src/plugin-recommendation-config.ts)
- [tools/plugins/validate-plugin.mjs](file://tools/plugins/validate-plugin.mjs)
- [docs/hooks.md](file://docs/hooks.md)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [运行时入口与职责划分](#运行时入口与职责划分)
4. [manifest.hooks 解析阶段](#manifesthooks-解析阶段)
5. [命令执行器与子进程边界](#命令执行器与子进程边界)
6. [会话生命周期协调器](#会话生命周期协调器)
7. [观察者、日志、诊断和结果整理](#观察者日志诊断和结果整理)
8. [常量、类型和返回值约定](#常量类型和返回值约定)
9. [技能推荐配置](#技能推荐配置)
10. [外部校验与兼容性注意事项](#外部校验与兼容性注意事项)
11. [典型使用场景](#典型使用场景)
12. [故障排查](#故障排查)
13. [结论](#结论)

## 介绍

`plugin-hooks` 是 MiniMax Code 在 agent turn 生命周期中注入插件逻辑的扩展点。它不直接实现具体业务规则，而是提供一套“声明 → 校验 → 执行 → 合并决策 → 输出限制 → 事务化清理”的完整通道：

- 插件通过 manifest 中的 `hooks` 数组注册事件处理器。
- 解析层把文档转换成内部处理器清单和诊断信息。
- 运行层只统计并执行符合 `type=command`、未声明异步扩展字段的最小安全子集。
- 协调器管理激活插件、30 分钟空闲会话结束以及跨 root/子 agent 的事务性生命周期。
- 执行器在独立进程中执行命令，受超时、输入输出大小和进程信号约束。
- 输出被限制并写入插件数据目录，避免占用会话历史或模型上下文。

用户手册对同步 command Hook 的 JSON 输出方式、`systemMessage` 展示语义、Stop 通知位置、转储行为以及手动检查流程进行了说明，可作为实际部署时的对照依据。

**节来源**
- [docs/hooks.md:1-90](file://docs/hooks.md#L1-L90)

## 项目结构

`packages/agent-modules/plugin-hooks` 采用按职责拆分模块的方式：

| 模块 | 主要职责 |
|---|---|
| `index.ts` | 集中导出运行时 API、类型与常量，对外不暴露内部实现细节 |
| `parser.ts` | 从多个 sources 解析 `hooks` 与 `modules`，生成 `PluginHookSet` |
| `command-executor.ts` | 描述一次命令执行、终止策略和子进程结果 |
| `coordinator.ts` | 管理会话激活、idle 关闭和 SessionEnd 栅栏语义 |
| `effort.ts` | 将平台 effort 值投影为 Compatible Hook shape |
| `output-artifacts.ts` | 限制文本大小、写入托管输出目录并清理会话产物 |
| `runner.ts` | 按事件匹配、排序、并发执行 handler 并合并最终决策 |
| `contracts.ts` | 定义所有公开契约、常量、事件名和判断类型 |

```mermaid
graph TB
    Index["插件扩展点入口<br/>index.ts"] --> Parser["清单解析<br/>parser.ts"]
    Index --> Runner["事件调度与决策合并<br/>runner.ts"]
    Index --> Executor["子进程执行契约<br/>command-executor.ts"]
    Index --> Coordinator["会话生命周期协调器<br/>coordinator.ts"]
    Index --> Effort["效率值投影<br/>effort.ts"]
    Index --> Artifacts["输出限制与清理<br/>output-artifacts.ts"]
    Parser --> Contracts["事件、诊断与处理器契约<br/>contracts.ts"]
    Runner --> Executor
    Runner --> Artifacts
    Coordinator --> Runner
    Coordinator --> Artifacts
    Effort --> Contracts
```

**图表来源**
- [packages/agent-modules/plugin-hooks/src/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)
- [packages/agent-modules/plugin-hooks/src/parser.ts:1-12](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L12)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:1-40](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L40)
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:1-30](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L30)
- [packages/agent-modules/plugin-hooks/src/runner.ts:1-40](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L40)

**节来源**
- [packages/agent-modules/plugin-hooks/src/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)
- [packages/agent-modules/plugin-hooks/src/parser.ts:1-12](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L12)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:1-40](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L40)
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:1-30](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L30)
- [packages/agent-modules/plugin-hooks/src/runner.ts:1-40](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L40)
- [packages/agent-modules/plugin-hooks/src/effort.ts:1-10](file://packages/agent-modules/plugin-hooks/src/effort.ts#L1-L10)

## 运行时入口与职责划分

`index.ts` 是插件扩展点的运行时入口。它将以下能力统一对外暴露：

| 导出项 | 作用 |
|---|---|
| `isSafePluginHookMatcher` | 检查 matcher 是否满足正则、分组和反回朔等安全约束 |
| `parsePluginDocuments` | 解析多个 hooks 文档，返回处理器集合、诊断信息和模块声明 |
| `PluginHookRunner` | 筛选可执行的 handler、调用命令执行器、解析并合并结果 |
| `composePluginHookToolResultContent` | 把工具结果投影为下游可用的内容 |
| `isAllowedPluginHookTerminalSequence` | 判断终端序列是否符合允许规则 |
| `mergePluginHookContext` | 合并来自不同 handler 的上下文 |
| `mergePluginHookDecisions` | 合并多个 handler 的决策 |
| `renderPluginHookRejectionReminder` | 生成被拒绝后的用户提示 |
| `resolvePluginDataDirectory` | 计算 Plugin 的 writable 数据目录 |
| `cleanupPluginHookSessionArtifacts` | 按 session 删除托管输出产物 |
| `pluginHookEffort` | 将 effort 字符串映射为兼容结构体 |

对外契约包括：支持事件名、处理器来源、诊断、事件输入、权限更新、运行结果、观察器等类型；这些类型由 `contracts.ts` 集中定义。

```mermaid
classDiagram
    class PluginHookCoordinator {
        +configureObservability(input) void
        +setSessionEndFence(fence) void
        +activeExecutionSessionIds(rootId) string[]
        +endIdleSessions(sessionIds, signal) Promise~void~
        +endAllSessions(reason, signal) Promise~void~
        +dispose() Promise~void~
    }
    class PluginHookRunner {
        +run(handlers, input, signal) Promise~PluginHookRunResult~
        +configure(config) void
        +dispose() Promise~void~
    }
    class PluginHookCommandExecution {
        +sessionId string
        +command string
        +args string[]
        +shell boolean
        +cwd string
        +env object
        +stdin string
        +timeoutMs number
        +signal AbortSignal
        +pluginDataDir string
        +pluginRoot string
    }
    class PluginHookCommandExecutor {
        +executor(execution) Promise~PluginHookCommandOutcome~
    }
    class PluginHookLogger {
        +warn(fields, message) void
    }
    class PluginHookObserver {
        +onHandler(input) void
        +onEvent(input) void
    }
    PluginHookCoordinator --> PluginHookRunner : "使用"
    PluginHookRunner --> PluginHookCommandExecutor : "调用"
    PluginHookRunner --> PluginHookLogger : "记录警告"
    PluginHookRunner --> PluginHookObserver : "上报处理与事件结果"
```

**图表来源**
- [packages/agent-modules/plugin-hooks/src/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:60-150](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L60-L150)
- [packages/agent-modules/plugin-hooks/src/runner.ts:50-100](file://packages/agent-modules/plugin-hooks/src/runner.ts#L50-L100)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:20-70](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L20-L70)

**节来源**
- [packages/agent-modules/plugin-hooks/src/index.ts:1-48](file://packages/agent-modules/plugin-hooks/src/index.ts#L1-L48)
- [packages/agent-modules/plugin-hooks/src/runner.ts:50-100](file://packages/agent-modules/plugin-hooks/src/runner.ts#L50-L100)

## manifest.hooks 解析阶段

`parsePluginHookDocuments` 接收插件名称、根目录、source format 和一组 `{ sourcePath, value }` 文档，返回三类结果：

1. 已验证的可执行 `PluginHookCommandHandler` 列表。
2. 解析阶段的 `PluginHookDiagnostic`。
3. `modules` 模块声明，供上层按需加载扩展模块，但不会被当作 hook 事件。

### 事件表与顶级键

- `PLUGIN_HOOK_EVENTS` 是所有运行时共享的合法事件名，包括 `SessionStart`、`SessionEnd`、`UserPromptSubmit`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`SubagentStart`、`SubagentStop`、`Stop`、`PreCompact` 和 `PostCompact`。
- 非事件顶级键 `modules`、`description` 会被跳过；其他未知键会被当作不支持的事件并产生诊断。
- `modules` 只接受一个相对路径，路径必须带有受支持的 JS/TS 扩展名，并禁止绝对路径、Windows 盘符、反斜杠和控制字符。

### 支持的 handler 字段

解析器逐行校验 handler，并通过 `diagnostics` 报告非法内容：

| 字段 | 语法要求 | 跳过或未生效语义 |
|---|---|---|
| `type` | 必须是 `command` | 其他值视为不支持 |
| `async` | 若存在则必须为布尔值 | `async=true` 直接跳过了执行 |
| `asyncRewake` | 若存在则必须为布尔值 | 除 CLAUDE 外视为不支持；CLAUDE 下仍会因同步语义跳过 |
| `args` | 可选数组，且每一项必须是字符串 | 非法数组类型或不支持 source format 时跳过 |
| `shell` | CLAUDE 仅接受 `bash` 或 `powershell` | 其他值或不符合 source format 时被跳过 |
| `if` | 可选字符串 | 不在 PreToolUse/PermissionRequest/PostToolUse 上时视为不支持 |
| `command` / `commandWindows` / `command_windows` | Windows 优先取 Windows 变体，否则回退到 `command` | 为空字符串或缺失时报错 |
| `timeout` | 可选整数秒，默认 5 秒，上限 10 秒 | 超出 1～10 范围或不合法将被丢弃 |

### 可执行 handler 数量

解析阶段维护单一累积计数器；当累计达到 64 个可执行 handler 后，后续 handler 不再计入已执行清单，但仍可能继续收集诊断。因此，**单包最多只统计并执行 64 个可执行 handler**。

### matcher 校验与长度

matcher 必须在 256 字符以内。`*` 被视为全部匹配；`UserPromptSubmit` 与 `Stop` 具有更宽松的默认行为。其它模式先尝试 CODEX 允许的 `A-Za-z0-9_|` 与 alternatives 分隔形式，再进入 `isSafePluginHookMatcher`：

- 禁止未闭合反斜杠。
- 禁止滥用带量词的特殊 `)`。
- 禁止非标准分组扩展形式。
- 统计重复量化的原子字符数量，超过阈值会拒绝，防止反回朔攻击。
- 最终用 `RegExp` 做 UTF-8 安全检查。

工具 matcher **大小写敏感**，并且应使用 MiniMax 原生工具名称，例如 `bash`、`read`、`write`、`edit`、`task`；不能用通配别名或大小写变体替代原生名称。

```mermaid
flowchart TD
    StartNode["读取 documents"] --> ReadModules["读取 modules 声明"]
    ReadModules --> ReadEnvelope["读取 hooks 包裹对象"]
    ReadEnvelope --> IterateEvents{"每个 keys 是否为已知事件?"}
    IterateEvents -->|否| ReportUnsupported["记录 HOOK_EVENT_UNSUPPORTED"]
    IterateEvents -->|是| IterateGroups{"groups 是否为数组"}
    IterateGroups -->|否| ReportSchemaInvalid1["记录 HOOK_SCHEMA_INVALID"]
    IterateGroups -->|是| IterateHandlers{"handlers 是否为数组"}
    IterateHandlers -->|否| ReportSchemaInvalid2["记录 HOOK_SCHEMA_INVALID"]
    IterateHandlers -->|是| ValidateType{"type 是否为 command"}
    ValidateType -->|否| ReportUnsupported2["记录 HOOK_HANDLER_UNSUPPORTED"]
    ValidateType -->|是| CheckAsync{"async 或 asyncRewake 是否启用"}
    CheckAsync -->|是| RecordUnsupported3["记录 HOOK_HANDLER_UNSUPPORTED"]
    CheckAsync -->|否| ValidateCommand["校验 command、timeout、args、shell、if"]
    ValidateCommand --> Handled{"达到 64 个可执行 handler?"}
    Handled -->|是| RecordLimit["记录 HOOK_HANDLER_LIMIT_EXCEEDED"]
    Handled -->|否| PushHandler["追加到已执行处理器列表"]
```

**图表来源**
- [packages/agent-modules/plugin-hooks/src/parser.ts:1-12](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L12)
- [packages/agent-modules/plugin-hooks/src/parser.ts:150-260](file://packages/agent-modules/plugin-hooks/src/parser.ts#L150-L260)
- [packages/agent-modules/plugin-hooks/src/parser.ts:260-455](file://packages/agent-modules/plugin-hooks/src/parser.ts#L260-L455)

**节来源**
- [packages/agent-modules/plugin-hooks/src/parser.ts:1-455](file://packages/agent-modules/plugin-hooks/src/parser.ts#L1-L455)

## 命令执行器与子进程边界

`PluginHookCommandExecution` 是运行期最小执行请求；`PluginHookCommandExecutor` 是执行函数签名；`spawnHookCommand` 是默认的本地进程实现。

### 执行参数

| 字段 | 含义 |
|---|---|
| `sessionId` | 所属会话 ID；子 agent 事件指向子会话 |
| `command` | 最终解析过的命令或 shell 命令行 |
| `args` | exec 形式的参数字面量 |
| `shell` | true 表示走 POSIX shell 拼接 |
| `cwd` | 当前工作目录 |
| `env` | 完整环境变量快照，不继承宿主其余变量 |
| `stdin` | wire JSON，序列化后写入子进程标准输入 |
| `timeoutMs` | 该 handler 的实际超时毫秒数 |
| `signal` | 可中止信号 |
| `pluginDataDir` | 插件可写状态目录，启动前先创建 |
| `pluginRoot` | 插件包根目录；config handler 下对应配置目录 |

### cwd 与环境变量

- `cwd` 始终是 event 传入的工作空间目录，不是插件根目录。
- 非远程模式下，`MINIMAX_PROJECT_DIR`、`CLAUDE_PROJECT_DIR`、`CODEX_PROJECT_DIR` 都指向 `input.cwd`。
- 非 config handler 时，Runtime 提供 `PLUGIN_ROOT`，并为各兼容格式暴露同名 root：`MINIMAX_PLUGIN_ROOT`、`CLAUDE_PLUGIN_ROOT`、`CODEX_PLUGIN_ROOT`。
- 输出目录使用 `PLUGIN_DATA` 和 `CLAUDE_PLUGIN_DATA`。
- CLI/project handler 改用 `MINIMAX_HOOKS_DIR`、`MINIMAX_HOOKS_DATA`。
- 如果 handler 声明了 `shell=bash` 或 `shell=powershell`，命令行解析会进行相应 platform override。

### 超时与退出

`PluginHookCommandOutcome` 的语义如下：

| `reason` | 含义 |
|---|---|
| `exit` | 子进程正常退出，附带 `code`、`stdout`、`stderr` |
| `timeout` | 超出 `timeoutMs`，子进程已被终止 |
| `aborted` | 上游 AbortSignal 已触发 |
| `overflow` | stdout 或 stderr 合计超过 64 KiB |
| `error` | 无法启动进程 |

默认 timeout 是 5 秒，单个 timeout 值必须在 1～10 秒之间；最终以毫秒存储，且不超过 10 秒。进程组在 Windows 上使用 taskkill 树形终止，在非 Windows 平台上使用进程组终止信号。

```mermaid
flowchart TD
    Spawn["启动子进程"] --> CollectStdio["读取标准输出和错误流"]
    CollectStdio --> OverflowCheck{"是否超过 64 KiB?"}
    OverflowCheck -->|是| MarkOverflow["标记 overflow 并中断读流"]
    OverflowCheck -->|否| KeepCollecting["继续收集到缓冲区上限"]
    MarkOverflow --> WaitTermination["等待中止、超时或退出"]
    KeepCollecting --> WaitTermination
    WaitTermination --> ExitCode{"退出码是否为零?"}
    ExitCode -->|是| ParseOutput["解析结构化或纯文本输出"]
    ExitCode -->|不为零| OutputError["转换为进程退出失败诊断"]
    ParseOutput --> Decision{"是否有效?"}
    Decision -->|是| BoundDecision["限制输出大小"]
    Decision -->|否| OutputError2["记录无效输出诊断"]
    BoundDecision --> ResultNode["返回 exit 与决策"]
    OutputError --> ResultNode
    OutputError2 --> ResultNode
```

**图表来源**
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:1-120](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L120)
- [packages/agent-modules/plugin-hooks/src/runner.ts:260-420](file://packages/agent-modules/plugin-hooks/src/runner.ts#L260-L420)

**节来源**
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:1-232](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L1-L232)
- [packages/agent-modules/plugin-hooks/src/runner.ts:260-420](file://packages/agent-modules/plugin-hooks/src/runner.ts#L260-L420)

## 会话生命周期协调器

`PluginHookCoordinator` 是 hook 事务性生命周期的主控者。它不重新读取可变插件状态，而是在每次 turn 中使用调用方传入的不可变 handler 快照，从而避免同一个 turn 内出现不一致的插件视图。

### 活跃会话与所有权

- 活跃会话保存在 `Map<string, SessionState>`。
- 子 agent 通过 `PluginSubagentRegistration` 登记父子关系，使 `activeExecutionSessionIds(rootSessionId)` 能递归找到 root 及其全部子执行会话。
- 会话所有权通过 `bindSessionOwnershipClaim` 绑定，失败时用 `rollbackSessionOwnershipClaim` 恢复前一个所有者。

### admitTransaction

`admitTransaction` 语义体现为一个两阶段提交接口：`commit()` 提交 admission，`rollback()` 回滚。它配合 `activeExecutionSessionIds`、`markNextSessionStart` 和 ownership claim，保证在 turn 开始、compact、fork 以及 parent/child 关系变化时不会让旧的 SessionEnd 清理和新 turn 抢占同一份会话资源。

### commit

事务 commit 阶段负责把 activation CAS 与 owner 绑定后的副作用落地，同时把新的 active plugin handlers 纳入下一轮事件调度。对于 SessionStart，它还管理 pending resume marker，使其可在未来 idle 或 logout 结束时被定位。

### sessionEndFence

`PluginHookSessionEndFence` 用于把 SessionEnd 放入 host 提供的栅栏中执行。其回调返回三种状态：

| `status` | 含义 |
|---|---|
| `executed` | SessionEnd 已成功执行，可直接返回结果 |
| `deferred` | 尚未完成，需要重试；`latestActivityAtMs` 可推进下次重试时间 |
| `superseded` | 被更新的会话所有者覆盖，旧会话应放弃清理 |

如果 fence 抛出异常，结果会落为 `deferred`；当 `superseded` 返回时，协调器会移除活跃会话并完成遗留资源的报告与清理。

### 空闲与会话结束预算

- 会话空闲阈值默认为 30 分钟。
- `SESSION_END_BUDGET_MS` 为 3 秒，是 sandbox release 级别的释放总预算，而不是单个会话的延长预算。
- `SESSION_END_CONCURRENCY` 默认最大并发 4。
- Desktop 默认维护 30 分钟空闲定时器；Cloud 禁用该定时器，改由栅栏释放时触发 SessionEnd。
- `endIdleSessions` 会在工作队列上顺序前进，跳过仍活跃或属于新版本 epoch 的会话，避免在超时窗口内产生无界任务增长。

```mermaid
stateDiagram-v2
    [*] --> 活跃
    活跃 --> 空闲 : "turnActive 变为 false 且超过空闲间隔"
    空闲 --> 执行会话结束 : "空闲超时或显式关闭"
    执行会话结束 --> 已提交 : "fence 返回 executed"
    执行会话结束 --> 延迟重试 : "fence 返回 deferred"
    执行会话结束 --> 被新会话覆盖 : "fence 返回 superseded"
    延迟重试 --> 执行会话结束 : "调度下一次 fence"
    被新会话覆盖 --> 已清理 : "放弃旧会话资源"
    已提交 --> 已清理 : "释放活动句柄"
```

**图表来源**
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:1-150](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L150)
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:600-880](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L600-L880)

**节来源**
- [packages/agent-modules/plugin-hooks/src/coordinator.ts:1-1299](file://packages/agent-modules/plugin-hooks/src/coordinator.ts#L1-L1299)

## 观察者、日志、诊断和结果整理

### PluginHookObserver

observer 有两个关键回调：

- `onHandler` 汇报单个 handler 的 `success`、`deny`、`ask`、`error`、`timeout`、`aborted` 以及耗时和是否被杀。
- `onEvent` 汇报整个事件的 `success`、`deny`、`ask`、`degraded`、`timeout`、`aborted`。

### PluginHookLogger

logger 的 `warn` 主要用于记录不可逆的 skip、适配失败和 open-failure 警告，不应被视为业务决策的一部分。

### PluginHookRunDiagnostic 与 PluginHookRunResult

- `PluginHookRunResult` 返回 `decision` 与全部 `diagnostics`。
- 诊断代码包括 `HOOK_ABORTED`、`HOOK_INVALID_INPUT`、`HOOK_INVALID_OUTPUT`、`HOOK_PROCESS_ERROR`、`HOOK_PROCESS_EXITED`、`HOOK_TIMEOUT`。
- 单次 run 的普通事件总预算是 15 秒，SessionEnd 是 3 秒；handler 的 `timeoutMs` 会被缩减为剩余预算内的较小值。

### composePluginHookToolResultContent

该函数把插件产生的工具结果内容调整为下游可用形状，同时把原始结果保留在审计视图中。它与 `updatedInput`、`updatedResult` 配合，确保只有合法的 rewrite 才能影响工具调用。

### isAllowedPluginHookTerminalSequence

该函数只放行安全的真实终端字节；它控制 TUI 或 terminal surface 的输出呈现，不等同于成功业务结果。

### mergePluginHookContext 与 mergePluginHookDecisions

- `mergePluginHookContext` 将多个 handler 输出的上下文合并成统一形态。
- `mergePluginHookDecisions` 根据事件顺序和 source format 决定哪个 handler 的 decision 最终胜出；CODEX 的第一个获胜 reason 和 `continue=false` stop reason 会作为首个获胜结果参与合并。

### renderPluginHookRejectionReminder

当用户交互型权限被拒绝或阻塞时，该方法生成人类可读的提醒；它不影响 model 可见的 canonical history。

### resolvePluginDataDirectory

`resolvePluginDataDirectory(pluginRoot, pluginName)` 返回 `<pluginRoot>/../.plugin-data/<safeName>`。名称中的非法字符会被替换为下划线，并截断至 80 个字符，空结果回退为 `plugin`。这保证了插件脚本与 Agent prompt 共享同一个可写目录，而 Plugin 包根保持只读。

### cleanupPluginHookSessionArtifacts

清理函数会为每个 handler 的 artifact 目录发送 `rm -rf`，并通过目录 lane 串行写入同一路径下的 managed output 目录。每个 session 的文件数量限制为 64，单 session 文件大小上限为 8 MiB，managed output 总量上限为 64 MiB。

**节来源**
- [packages/agent-modules/plugin-hooks/src/runner.ts:1-150](file://packages/agent-modules/plugin-hooks/src/runner.ts#L1-L150)
- [packages/agent-modules/plugin-hooks/src/runner.ts:420-700](file://packages/agent-modules/plugin-hooks/src/runner.ts#L420-L700)
- [packages/agent-modules/plugin-hooks/src/output-artifacts.ts:1-200](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts#L1-L200)

## 常量、类型和返回值约定

### 支持的事件名

`PLUGIN_HOOK_EVENTS` 定义了系统级 hook 事件：

| 事件名 | 典型用途 |
|---|---|
| `SessionStart` | 会话恢复、重启、compact、fork 或插件激活后初始化 |
| `SessionEnd` | 归档、clear、logout、resume_other、idle_timeout |
| `UserPromptSubmit` | 用户提问后、正式进入 tool-use 前 |
| `PreToolUse` | 工具调用前检查或重写输入 |
| `PermissionRequest` | 权限申请拦截 |
| `PostToolUse` | 工具结果后处理、诊断反馈 |
| `SubagentStart` / `SubagentStop` | 子 agent 生命周期 |
| `Stop` | 回答完成后显示系统提示或清理 |
| `PreCompact` / `PostCompact` | 压缩前后 |

### 核心类型

| 类型 | 说明 |
|---|---|
| `PluginHookSourceFormat` | `'MINIMAX' \| 'CLAUDE' \| 'CODEX'` |
| `PluginHookHandlerOrigin` | `'user' \| 'project'`；省略时表示插件自身 |
| `PluginHookEventInput` | 携带 event、session、cwd、transcriptPath、payload、toolProvenance、matcherValue 等运行时上下文 |
| `PluginHookDecision` | 包含 `allow/deny/ask/defer` 及 permission、tool 权限、updatedInput、updatedResult 等业务字段 |
| `PluginHookDiagnostic` | 声明期的通用诊断结构 |
| `PluginHookRunDiagnostic` | 运行期附加 `HOOK_*` 诊断代码 |
| `PluginHookRunResult` | 最终决策加全部诊断 |
| `PluginHookPermissionRuleValue` | 一条基于 `toolName` 的规则 |
| `PluginHookPermissionUpdate` | addRules/replaceRules/removeRules/setMode/addDirectories/removeDirectories |
| `PluginHookPermissionAutoApproval` | `'ordinary_only' \| 'any_prompt'` |
| `PluginHookToolPermissionResolution` | `'allow' \| 'deny' \| 'ask' \| 'defer' \| 'abstain'` |
| `PluginHookSet` | handlers + diagnostics + modules |
| `PluginHookModulesDeclaration` | 一个 hooks 文档中的 `modules` 条目 |
| `PluginHookSessionStartSource` | startup、resume、clear、compact、fork、plugin_activation |
| `PluginHookCommandExecution` | 执行一次命令的请求 |
| `PluginHookCommandOutcome` | 子进程结果或中止原因 |
| `PluginHookCommandExecutor` | 接收 execution 并返回 outcome 的函数 |

### success、error、timeout 的含义

- `success` 表示本次事件已完成，但没有强制停止或拦截效果；默认 `allow`。
- `error` 通常来源于 JSON 解析失败、wire 输入非法、进程无法启动或输出溢出。
- `timeout` 来源于 `HOOK_TIMEOUT` 或事件总预算耗尽。
- 子进程以退出码 `2` 表达明确的阻断决策；非 CODEX SessionEnd 的结构化输出也会参与合并；CODEX SessionEnd 会在非零退出时忽略结构化输出，避免用结果绕过宿主保护。

**节来源**
- [packages/agent-modules/plugin-hooks/src/contracts.ts:1-120](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L1-L120)
- [packages/agent-modules/plugin-hooks/src/contracts.ts:120-284](file://packages/agent-modules/plugin-hooks/src/contracts.ts#L120-L284)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:40-85](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L40-L85)
- [packages/agent-modules/plugin-hooks/src/runner.ts:120-220](file://packages/agent-modules/plugin-hooks/src/runner.ts#L120-L220)

## 技能推荐配置

`plugin-recommendation-config.ts` 控制桌面端插件推荐的开关与被忽略插件列表。它服务于“技能/插件推荐”系统，而不是直接改变某个 hook 的执行逻辑。

### enabled

- `enabled` 是布尔值；缺省值为 `true`。
- 若非布尔值，解析时会回退到默认开启。
- 建议只在明确需要关闭推荐时使用 `false`，不要把它当作通用的性能开关。

### dismissedPlugins

- 值应为字符串数组。
- 名称必须由小写字母开头，后续只能包含小写字母、数字、`.`、`_`、`-`。
- 单个名称不超过 80 字符。
- 按 canonical name 去重。
- 超过 200 条时裁剪为最早保留的前 200 条。
- 无效名称与重复项都会被丢弃。

### 与技能推荐的协同

`parsePluginRecommendationConfig` 把原始配置解析为 `PluginRecommendationConfig`，推荐系统在展示插件清单或提示用户 “don't recommend again” 时应使用此解析结果，而不是直接使用用户配置的原始数组。

| 配置项 | 类型 | 默认值 | 上限 |
|---|---|---|---|
| `enabled` | `boolean` | `true` | 无 |
| `dismissedPlugins` | `string[]` | `[]` | 200 |

**节来源**
- [packages/config/src/plugin-recommendation-config.ts:1-45](file://packages/config/src/plugin-recommendation-config.ts#L1-L45)

## 外部校验与兼容性注意事项

`tools/plugins/validate-plugin.mjs` 是一个面向外部作者的公开 validator。它只实现已发布的 Plugin V1 schema 中能验证的部分，并不复制 Marketplace 或内部 Publisher 的全部规则。

校验重点包括：

- schema 引用必须能被本地解决，否则报告 `SCHEMA_UNSUPPORTED_REF` 或 `SCHEMA_BAD_REF`。
- 非支持的 schema keyword 会输出 warning，而不会静默忽略，确保 validator 不会通过它没有真正检查的规则。
- `uri` format 会尝试构造绝对 URI。
- 类型、枚举、required、属性数量、长度、pattern 等关键字会被检查。
- `$ref` 只支持 same-document JSON pointer。
- `uniqueItems`、`minProperties`、`maxProperties` 等行为按 published schema 的要求判定。

这个 validator 适合作者在发布前运行，但不会代替 `plugin-hooks` 的运行时解析、matcher 安全检查和执行边界。

**节来源**
- [tools/plugins/validate-plugin.mjs:1-200](file://tools/plugins/validate-plugin.mjs#L1-L200)

## 典型使用场景

### 提交后清理

最常用的是 `Stop` 事件。同步 command Hook 只需向标准输出写入单个 JSON 对象并以退出码 0 结束。常见写法：

- `systemMessage`：给用户看一条提示，但不加入 model canonical history、压缩输入、默认 Markdown 导出或 final-answer 复制。
- `additionalContext`：写入插件数据目录或限制长度后的预览文本。
- `decision.continue=false`：仅在协议允许的场景阻止继续执行；注意 CODEX 的非 zero 退出与 `continue` 有不同优先级。
- 不要把 `suppressOutput` 当成 `systemMessage` 的控制器。

```mermaid
sequenceDiagram
    participant Runtime as "运行期"
    participant Runner as "PluginHookRunner"
    participant Executor as "spawnHookCommand"
    participant Hook as "Stop 钩子脚本"
    participant Artifacts as "输出限制组件"
    Runtime->>Runner: "运行 Stop handler 列表"
    Runner->>Executor: "构造执行并设置事件预算"
    Executor->>Hook: "传入 CWD、PLUGIN_ROOT、stdin"
    Hook-->>Executor: "标准输出 JSON 与退出码"
    Executor-->>Runner: "exit、timeout、overflow 或 error"
    Runner->>Artifacts: "限制 reason/context/terminalSequence 大小"
    Artifacts-->>Runtime: "bound 后的 decision 与诊断"
```

**图表来源**
- [docs/hooks.md:1-90](file://docs/hooks.md#L1-L90)
- [packages/agent-modules/plugin-hooks/src/runner.ts:260-420](file://packages/agent-modules/plugin-hooks/src/runner.ts#L260-L420)
- [packages/agent-modules/plugin-hooks/src/output-artifacts.ts:1-150](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts#L1-L150)

### 输出合规拦截

对于 `PreToolUse`、`PermissionRequest`、`PostToolUse`，可以用 `if` 条件限定到特定原生工具。最佳实践是：

- 使用精确的 MiniMax 原生名称，例如 `Bash(rm *)`、`Read(path)`、`Write(file,text)`、`Edit(...)`、`Task(description)`。
- 不要在 matcher 中用不区分大小写的等价名。
- `*` 只应在确实需要匹配全部同名工具时使用。
- 将大型诊断结果写到 `pluginDataDir`，再通过 `additionalContext` 输出摘要。
- 谨慎使用 `updatedResult` 和 `updatedInput`；被 deny 的 `PreToolUse` 不会把 `updatedInput` 带入最终决策。

### 会话开始诊断

`SessionStart` 适合：

- 校验 workspace 是否存在依赖锁或私有 key。
- 准备临时缓存或预编译产物。
- 将诊断写入 data directory，并在后续事件中以精简文本反馈给模型。
- 使用 `activationKey` 检测 capability 或插件重新激活后再重建缓存。
- 不要把整个依赖树原文放进 `systemMessage` 或 `additionalContext`。

### 推荐的最佳实践

| 实践 | 原因 |
|---|---|
| 首选同步 `type=command` | 异步 handler 不被执行 |
| matcher 使用精确名称或 `|` alternatives | 减少误匹配与回溯风险 |
| matcher 总长 ≤ 256 | 超出后被判定为不支持 |
| timeout 设置为 1～10 秒 | 超出范围会被丢弃 |
| 单包控制在 64 个可执行 handler | 超过部分不会执行 |
| 大输出写入 data directory | 避免突破 JSON、token 和会话配额 |
| 只在必需事件上使用复杂 `if` | 降低解析失败和被跳过概率 |
| 使用 `stopReason` 而非长文本 | 保留人类可读原因，同时将细节放在持久位置 |

[本节为概念性与用法指导，不直接分析具体代码片段]

## 故障排查

| 现象 | 可能原因 | 处理方式 |
|---|---|---|
| hook 完全没有执行 | `type` 不是 `command`，或 `async=true` | 改为同步 command handler |
| 只有第一个几个 hook 被执行 | 已达到 64 个 handler 上限 | 合并逻辑或减少声明 |
| matcher 匹配不到工具 | 名称大小写不匹配或使用了非原生别名 | 使用 MiniMax 原生 `bash/read/write/edit/task` |
| `if` 条件不生效 | 事件不在 PreToolUse/PermissionRequest/PostToolUse，或条件不符合函数表达式 | 把条件放到合适事件并保持 `Tool(name args)` 形式 |
| 超时 | 单 handler 超时或 15 秒事件预算耗尽 | 调低 timeout 或拆分逻辑 |
| 输出被截断 | stdout/stderr 超过 64 KiB | 输出路径摘要到 data directory |
| structured stdout 被忽略 | CODEX SessionEnd 非零退出 | 让结构化输出在 zero 退出时返回 |
| 输出过大 | additionalContext、reason、stopReason 超限 | 由 bound 逻辑降级为文件路径 |
| 数据目录不存在 | 插件首次激活 | 由 executor 以 0o700 模式递归创建 |
| hook 被废弃 | matcher 不安全、非法分组、过度回溯或源码校验失败 | 简化 matcher 并运行 validator |
| SessionEnd 未及时执行 | fence 返回 deferred 或 sandbox release budget 到期 | 检查 `latestActivityAtMs` 和空闲会话清理调度 |

`SystemEnd`、`Stop`、`SessionStart`、`UserPromptSubmit`、`PreToolUse`、`PostToolUse` 等事件的通知展示和行为各有差异；`systemMessage` 不会自动触发额外模型调用，也不会被所有 adapter 在所有事件中转发。headless 与 ACP 输出策略也与交互式 TUI 不同。

**节来源**
- [packages/agent-modules/plugin-hooks/src/parser.ts:150-260](file://packages/agent-modules/plugin-hooks/src/parser.ts#L150-L260)
- [packages/agent-modules/plugin-hooks/src/runner.ts:120-220](file://packages/agent-modules/plugin-hooks/src/runner.ts#L120-L220)
- [packages/agent-modules/plugin-hooks/src/command-executor.ts:40-160](file://packages/agent-modules/plugin-hooks/src/command-executor.ts#L40-L160)
- [packages/agent-modules/plugin-hooks/src/output-artifacts.ts:1-200](file://packages/agent-modules/plugin-hooks/src/output-artifacts.ts#L1-L200)
- [docs/hooks.md:1-90](file://docs/hooks.md#L1-L90)

## 结论

`plugin-hooks` 的核心价值在于把插件逻辑限制在一个非常明确的运行时边界内：

- 声明阶段严格解析 `manifest.hooks`，只产出有限数量的可执行 command handler。
- 执行阶段完全隔离在子进程、固定 cwd、干净 env、固定输入输出预算和确定性 abort 信号中。
- 决策阶段按 source format 和 completion order 收敛为统一的 `PluginHookRunResult`。
- 会话阶段通过 coordinator 的 admission、commit 和 sessionEndFence 管理 root 与 child、active 与 inactive、deferred 与 superseded 的状态转换。
- 输出阶段通过 `resolvePluginDataDirectory` 和 artifacts 目录配额，避免 hook 输出污染会话、模型上下文或主机磁盘。

对插件作者而言，最关键的约定是：**只写 `type=command` 的同步脚本，严格控制 matcher、timeout、args、if 和输出大小**；对运营侧而言，`enabled` 与最多 200 条按 canonical name 去重的 `dismissedPlugins` 提供了可控的推荐与抑制机制。

[本节总结全文发现，不引用具体代码段落]