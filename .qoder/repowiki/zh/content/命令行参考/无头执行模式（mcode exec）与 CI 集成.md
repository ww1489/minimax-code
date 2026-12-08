# 无头执行模式（mcode exec）与 CI 集成

<cite>
**本文档引用的文件**
- [run-exec-command.ts](file://packages/tui/src/cli/run-exec-command.ts)
- [program.ts](file://packages/tui/src/cli/program.ts)
- [contract.ts](file://packages/tui/src/cli/contract.ts)
- [invocation.ts](file://packages/tui/src/headless/invocation.ts)
- [runner.ts](file://packages/tui/src/headless/runner.ts)
- [exit-policy.ts](file://packages/tui/src/headless/exit-policy.ts)
- [error-presentation.ts](file://packages/tui/src/headless/error-presentation.ts)
- [output.ts](file://packages/tui/src/headless/output.ts)
- [contract.ts（headless 结果契约）](file://packages/tui/src/headless/contract.ts)
- [supervisor.ts](file://packages/tui/src/headless/supervisor.ts)
- [data-dir.ts](file://packages/tui/src/runtime/data-dir.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与输出预算](#性能与输出预算)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 简介

`mcode exec [prompt]` 是 Minimax Code 的无头执行入口，用于在 Terminal、GitHub Actions、脚本或其他自动化环境中运行一次 prompt 任务，而不启动 TUI 图形界面。

它的完整行为由命令行解析、参数校验、运行时生命周期、会话恢复、工具执行、超时控制、权限检查与退出码映射共同组成。CI 脚本通常以 `mcode exec "..." || exit $?` 的形式消费退出码；同时通过 `--output-format json` 或 `stream-json` 收集结构化结果与 token 使用信息，并通过 `--continue` / `--session` 复用同一个会话根目录继续工作。

需要注意的是，无头执行不进入 TUI，也不显示交互式权限确认。任何需要用户回复的问题都会直接变成失败结果，因此必须把权限策略设置为 `smart`、`full` 或 `off`，并在配置文件中提前声明规则。

## 项目结构

`mcode exec` 的调用链从命令行程序开始，经过 CLI 选项注册、参数规范化、运行时创建，最终进入 headless runner 并委托给 agent runtime：

```mermaid
flowchart TD
    A["Shell 执行 mcode exec"] --> B["commander 路由到 program.exec"]
    B --> C["cli/contract.ts 应用 exec 选项"]
    C --> D["cli/run-exec-command.ts 读取 stdin 与数据目录"]
    D --> E["runtime/lifecycle.createRuntime<br/>surface=headless"]
    E --> F["headless/runner.runTuiExec"]
    F --> G["headless/output 写 stdout"]
    F --> H["headless/exit-policy.exitCodeForExecResult"]
    F --> I["agent-runtime / local-runtime"]
```

**图表来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)
- [contract.ts:185-244](file://packages/tui/src/cli/contract.ts#L185-L244)
- [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140)
- [runner.ts:150-320](file://packages/tui/src/headless/runner.ts#L150-L320)

**本节来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)
- [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140)

## 核心组件

| 组件 | 职责 | 关键实现位置 |
|---|---|---|
| CLI 命令绑定 | 将 `exec` 子命令挂载到 `mcode` 程序 | [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131) |
| exec 选项注册 | 声明 `[prompt]`、`--input`、`--cwd`、`--model`、`--permission`、`--timeout`、`--max-steps`、`--output-format` 等 | [contract.ts:185-244](file://packages/tui/src/cli/contract.ts#L185-L244) |
| 参数解析与校验 | 把 raw options 转为 `ResolvedTuiExecInvocation`，校验 prompt、输入格式、会话模式、附件、路径与时长 | [invocation.ts:90-210](file://packages/tui/src/headless/invocation.ts#L90-L210) |
| 执行命令入口 | 读取 stdin、构建 dataDir、创建 headless 运行时并调用 runner | [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140) |
| 无头执行器 | 建立会话、执行 turn、监控事件、产出 JSON/文本结果并决定退出码 | [runner.ts:150-450](file://packages/tui/src/headless/runner.ts#L150-L450) |
| 退出码策略 | 把成功、失败、超时、取消、步骤限制与各类错误映射为固定退出码 | [exit-policy.ts:3-64](file://packages/tui/src/headless/exit-policy.ts#L3-L64) |
| 标准输出编码器 | 把事件和最终 `ExecResult` 写入 stdout | [output.ts:15-120](file://packages/tui/src/headless/output.ts#L15-L120) |
| 失败展示 | 生成面向终端用户的 stderr 提示，包括连接重试建议 | [error-presentation.ts:27-85](file://packages/tui/src/headless/error-presentation.ts#L27-L85) |
| 持久流监督者 | 对 runtime stream 做消息去重、游标跟踪与有限恢复 | [supervisor.ts:44-200](file://packages/tui/src/headless/supervisor.ts#L44-L200) |
| 数据目录 | 按环境变量决定 dataDir，避免硬编码默认路径 | [data-dir.ts:44-63](file://packages/tui/src/runtime/data-dir.ts#L44-L63) |

**本节来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)
- [contract.ts:185-244](file://packages/tui/src/cli/contract.ts#L185-L244)
- [invocation.ts:90-210](file://packages/tui/src/headless/invocation.ts#L90-L210)
- [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140)
- [exit-policy.ts:3-64](file://packages/tui/src/headless/exit-policy.ts#L3-L64)

## 架构总览

下图展示一次典型 `mcode exec` 调用的顺序流程：

```mermaid
sequenceDiagram
    participant Shell as "shell"
    participant Program as "program.ts exec"
    participant Runner as "run-exec-command.ts"
    participant Invocation as "invocation.ts"
    participant Runtime as "runtime/lifecycle"
    participant ExecRunner as "headless/runner.ts"
    participant Stream as "headless/supervisor.ts"

    Shell->>Program: "mcode exec \"...\" --option ..."
    Program->>Runner: "runTuiExecCommand(prompt, options)"
    Runner->>Invocation: "resolveTuiExecInvocation()"
    Invocation-->>Runner: "ResolvedTuiExecInvocation"
    Runner->>Runtime: "createRuntime(surface=headless)"
    Runtime-->>Runner: "runtime.adapter"
    Runner->>ExecRunner: "runTuiExec(input, dependencies)"
    ExecRunner->>Stream: "sendMessage(turnId, content)"
    Stream-->>ExecRunner: "message / heartbeat / done"
    ExecRunner-->>Runner: "result + exitCode"
    Runner-->>Shell: "stdout、stderr、process.exitCode"
```

**图表来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)
- [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140)
- [invocation.ts:90-210](file://packages/tui/src/headless/invocation.ts#L90-L210)
- [runner.ts:150-320](file://packages/tui/src/headless/runner.ts#L150-L320)
- [supervisor.ts:44-200](file://packages/tui/src/headless/supervisor.ts#L44-L200)

## 详细组件分析

### CLI 入口：program.ts 中的 exec 子命令

CLI 通过 `applyInteractiveCliContract` 创建 `mcode` 基础程序，再用 `applyExecCliContract` 向同一个 `exec` 命令注册无头专用选项。`exec review` 也挂接在同一 `exec` 子命令下，并使用相同的系统 prompt 选项继承逻辑。

实际 action 会把 `system-prompt-options` 合并回 commandOptions，再交给上层注入的 `options.runExec`。这意味着 exec 的行为与 interactive 命令共用许多系统 prompt 配置基类，但只有 executor 分支才会走 headless 生命周期。

**本节来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)

### 无头命令执行入口：run-exec-command.ts

`runTuiExecCommand` 是 `mcode exec` 的直接进程级入口。它的职责可以拆成以下阶段：

1. 从进程引用、stderr、stdin 与函数注入点构造依赖。
2. 注册 SIGINT、SIGTERM、SIGHUP 取消处理。
3. 调用 `resolveTuiExecInvocation` 完成 prompt、cwd、模型、会话、输入与权限等解析。
4. 解析 dataDir 并加载显式 `--config`，否则仅提示配置文件问题。
5. 以 `surface: 'headless'`、`promptMode`、`permissionMode` 等信息创建运行时。
6. 调用 `runTuiExec` 执行无头任务。
7. catch 块把异常归一化为 `TuiExecError`，打印标准化失败信息，并把 `processRef.exitCode` 设为对应值。
8. finally 块注销信号监听。

权限模式会在进入 runtime 之前转换为 `'auto' | 'bypassPermissions' | 'off'`：

| `--permission` | 运行时权限模式 | 含义 |
|---|---|---|
| `ask` | 不允许 | 无头执行中会立即报错 |
| `smart` | `auto` | 由权限策略自动决策 |
| `full` | `bypassPermissions` | 绕过权限确认 |
| `off` | `off` | 关闭权限能力 |

如果命令行未指定 `--config`，但没有加载出显式配置，`run-exec-command.ts` 会尝试打印 profile config 中的配置问题。这部分只写到 stderr，不会导致任务失败，因为 headless 可能没有主动消费 stderr。

**本节来源**
- [run-exec-command.ts:14-235](file://packages/tui/src/cli/run-exec-command.ts#L14-L235)

### 选项注册：cli/contract.ts 中的 exec 专用选项

以下为 `mcode exec` 上通过 `applyExecCliContract` 实际注册的选项。表中已包含字段名、含义与源码默认值。

| 选项 | 是否注册 | 类型与说明 | 默认值 | 验证行为 |
|---|---|---|---|---|
| `[prompt]` | 是 | 位置参数，要执行的 task | 空时可与 `--input -` 或 `--file` 组合 | 三者全为空时抛出 invocation 错误 |
| `--input <source>` | 是 | 显式输入源，当前仅支持 `-` | 无 | 不是 `-` 时报错 |
| `--input-format <format>` | 是 | `text` 或 `json` | `text` | 非枚举值报 invocation 错误 |
| `--cwd <path>` | 是 | 工作目录 | `process.cwd()` | 不是目录报 invocation 错误 |
| `--file <path>` | 是 | 重复附加文件 | `[]` | 总数超过上限、总大小超过 100 MB、路径不存在或非文件时报错 |
| `--model <provider/model>` | 是 | 单次覆盖模型 | 无 | 后续 model selection 会进一步校验 |
| `--effort <level>` | 是 | 推理强度 | 无 | 未提供时忽略；提供但不能解析为空字符串时报错 |
| `--advisor <provider/model\|off>` | 条件 | 有 advisor 能力时可用 | 无 | 选择无法应用时报 config 错误 |
| `--mode <mode>` | 是 | Context mode：`standard` 或 `lightweight` | `standard` | lightweight 不能与 `--session` / `--continue` 共存 |
| `--prompt-mode <mode>` | 是 | Prompt mode：`tui`、`coding`、`work` | `tui` | 仅接受三个枚举值 |
| `--session <id>` | 是 | 在已有 active Session 中运行 | 无 | 与 `--continue` 互斥 |
| `--continue` | 是 | 继续在 `--cwd` 下的最新活跃 Session | false | 与 `--session` 互斥；找不到会话时报 runtime 错误 |
| `--ptc` | 是 | 为本次进程创建的 session 启用 PTC | false | boolean 标志 |
| `--config <path>` | 是 | 为本进程使用显式 Runtime 配置 | 无 | 必须是文件 |
| `--permission <policy>` | 是 | 权限策略 | `smart` | 无头模式下不接受 `ask` |
| `--timeout <duration>` | 是 | 运行超时，例如 `30s` 或 `2m` | 无 | 非合法时长报 invocation 错误 |
| `--max-steps <count>` | 是 | 最大助手步骤数 | 无 | 非正整数报 invocation 错误 |
| `--output-format <format>` | 是 | 输出格式 | `text` | 接受 `text`、`json`、`stream-json` |
| `--diagnostics-dir <path>` | 是 | 保存有界诊断到一个新目录 | 无 | 为空或不可用时报 invocation 错误 |
| `--output-schema <schema>` | 是 | JSON Schema 文件或内联对象 | 无 | 必须可解析为 JSON object |
| `-o, --output-last-message <path>` | 是 | 把最终 agent 消息写入文件 | 无 | 必须是文件且父目录有效 |

注意：**`--provider`、`--region`、`--log-level`、`--output` 并未出现在 `applyExecCliContract` 的 exec 选项中。** 模型覆盖只能通过 `--model <provider/model>`；region 一般由 login 状态、配置与运行时环境决定；日志级别也不是 exec 的一级选项。CI 实践中应使用 `--output-format`，而不是 `--output`。

**本节来源**
- [contract.ts:185-244](file://packages/tui/src/cli/contract.ts#L185-L244)

### 参数校验与输入解析：headless/invocation.ts

`resolveTuiExecInvocation` 是无头模式最重要的前置校验层。它依次处理 review 分支、显式 input、prompt 与 input 组合冲突、`--session` 与 `--continue` 互斥、context mode、prompt mode、input format、output format、permission policy、effort、advisor、workspace dir、prompt/attachments 非空约束、timeout、maxSteps、config、output schema、output last message 与 diagnostics directory。

主要错误约定如下：

| 触发场景 | 归类 | 示例错误消息 |
|---|---|---|
| `prompt`、`--input`、`--file` 全部为空 | `invocation` | `A prompt, --input -, or at least one --file is required.` |
| prompt 参数与 `--input` 同时提供 | `invocation` | `The prompt argument and --input cannot be combined.` |
| `--session` 与 `--continue` 同时提供 | `invocation` | `--session and --continue are mutually exclusive.` |
| `--mode lightweight` 与会话模式共存 | `invocation` | `--mode lightweight requires a new Session.` |
| `--permission ask` | `invocation` | `--permission ask requires an interactive host. Use the TUI or ACP, or choose smart, full, or off.` |
| `--timeout` 无法解析 | `invocation` | `<option> must be a positive duration such as 500ms, 30s, or 2m.` |
| `--max-steps` 不是正整数 | `invocation` | `<option> must be a positive integer.` |
| `--config` 不是文件 | `invocation` | `--config must reference a file.` |
| `--output-schema` 不是 JSON object | `invocation` | `--output-schema requires a JSON object.` |
| `--diagnostics-dir` 为空 | `invocation` | `--diagnostics-dir cannot be empty.` |
| `--input-format json` 无法解析 | `invocation` | `--input-format json requires valid JSON.` |
| `--effort` 提供但被修剪为空 | `invocation` | `--effort cannot be empty.` |
| workspace dir 不是目录 | `invocation` | `--cwd must reference a directory.` |

附件还有数量和字节级别约束；当附件达到上限后不会再继续拼装更多附件。

**本节来源**
- [invocation.ts:90-210](file://packages/tui/src/headless/invocation.ts#L90-L210)
- [invocation.ts:230-487](file://packages/tui/src/headless/invocation.ts#L230-L487)

### 无头执行主体：headless/runner.ts

`runTuiExec` 负责：

1. 准备 stdout 和 stderr 的 Node writer。
2. 初始化诊断、进度记录与 supervisor。
3. 登录门控 `requireTuiAgentAccess`。
4. 解析会话：按 `--session`、`--continue` 或新建会话确定目标。
5. 检查 session 是否存在待交互：questionnaire 或 pending permission。
6. 应用 `--advisor` 设置，失败则视为配置错误。
7. 计算 turnId、runId 和执行元数据。
8. 构造输出编码器。
9. 委托 `coordinator.execute` 执行业务 turn。
10. 转换 outcome、校验 `--output-schema`、补齐 model replacement 与 usage。
11. 调用 `createExecResult` 生成稳定结构体。
12. 写出最后一条消息，返回退出码。

```mermaid
flowchart TD
    Start(["runTuiExec"]) --> Login["requireTuiAgentAccess"]
    Login --> ResolveSession["按 --session / --continue / 新建确定会话"]
    ResolveSession --> PendingCheck{"是否存在待 questionnaire 或权限请求？"}
    PendingCheck -->|是| FailInteraction["抛出 INTERACTION_NOT_AVAILABLE"]
    PendingCheck -->|否| Advisor["应用 --advisor"]
    Advisor --> Execute["coordinator.execute"]
    Execute --> Outcome["转换 outcome 并校验 output-schema"]
    Outcome --> Facts["补齐 model、usage 与 replacement"]
    Facts --> Result["createExecResult"]
    Result --> WriteLastMessage["写入 --output-last-message"]
    WriteLastMessage --> ExitCode["返回退出码"]
```

**图表来源**
- [runner.ts:150-450](file://packages/tui/src/headless/runner.ts#L150-L450)

**本节来源**
- [runner.ts:150-450](file://packages/tui/src/headless/runner.ts#L150-L450)

### 退出码与失败类别

`MINIMAX_CODE_EXEC_EXIT_CODES` 把任务结果映射为明确的可预测数字。这些值应在 CI 中被当作契约使用：

| 类别 | 退出码 | 典型场景 |
|---|---:|---|
| `success` | `0` | 任务成功完成 |
| `invocation` | `2` | prompt、input、cwd、session 组合、权限、时长、步数等选项无效 |
| `config` | `3` | 显式 `--config`、advisor、model 应用、对话前配置不可用等 |
| `runtime` | `4` | 普通运行时失败 |
| `timeout` | `6` | 超出 `--timeout` |
| `limit` | `7` | 超出 `--max-steps` |
| `internal` | `70` | 未知错误、结果无效、shutdown 异常等 |
| `cancelled` | `130` | SIGINT、SIGTERM、SIGHUP、stdin abort |
| `brokenPipe` | `141` | stdout 管道被关闭 |

`exitCodeForExecResult` 根据 `ExecResult.status` 与 `error.category` 计算；`exitCodeForExecError` 基于 `TuiExecError.kind` 计算。二者都用于命令入口和 runner catch 块。

| ExecResult.status | 映射行为 |
|---|---|
| `succeeded` | `0` |
| `failed` | `config` 为 `3`，`internal` 为 `70`，其他 `4` |
| `timeout` | `6` |
| `cancelled` | `130` |
| `limit_exceeded` | `7` |

**本节来源**
- [exit-policy.ts:3-64](file://packages/tui/src/headless/exit-policy.ts#L3-L64)

### 错误呈现与 stderr 约定

`formatTuiExecFailure` 负责把内部异常转换成终端可读提示。它识别 nested runtime 不支持、硬链接错误、invocation/config/cancelled/brokenPipe/runtime 五类情况。运行时错误会根据是否可重试给出不同重试建议；输出耗尽时会改为降低 effort 的提示。

`formatTuiExecResultFailure` 针对 timeout、step limit、cancelled、config error、internal error 与 structured output 限制分别生成 stderr 提示。它同样会避免让非交互式请求被解释为成功。

需要注意，`brokenPipe` 对应的 stderr 文案会被省略，只保留退出码，避免干扰脚本对 stdout 的解析。

**本节来源**
- [error-presentation.ts:27-116](file://packages/tui/src/headless/error-presentation.ts#L27-L116)

### 标准输出与 JSON 契约

`createHeadlessOutputEncoder` 按 format 选择输出策略：

| format | stdout 内容 | 典型用途 |
|---|---|---|
| `text` | 简化后的 assistant 文本、review text 或结构化对象的 JSON string，末尾加换行 | CI 直接查看修改、diff 或简单提取 |
| `json` | 单条 `ExecResult` JSON 字符串，末尾加换行 | 脚本解析 status、output、usage |
| `stream-json` | 事件投影与 completion 行 | 流水线逐步消费运行过程 |

`writeHeadlessLastMessage` 先写入临时文件，再以原子 rename 替换目标文件，防止 CI 读取部分写入。stdout 写入失败若检测到 `EPIPE`，会转成 `brokenPipe` 退出码，否则转为 `internal`。

`ExecResult` 是稳定的公共契约，包含 `runId`、`sessionId`、`turnId`、`status`、`output`、`error`、`requestedModel`、`model`、`modelReplacement`、`usage`、`usageSource`、`usageIncomplete`、`usageTotalIncludesCacheRead`、`advisor` 与 `durationMs`。当主模型在本轮内调用了 advisor 时，还会附带 `advisor` 摘要。

**本节来源**
- [output.ts:15-140](file://packages/tui/src/headless/output.ts#L15-L140)
- [contract.ts（headless 结果契约）:1-200](file://packages/tui/src/headless/contract.ts#L1-L200)

### 会话恢复与用户交互拒绝

无头模式的会话语义集中在 `resolveSession`、`assertSessionUsable`、`findLatestWorkspaceSession` 与 `assertSessionHasNoPendingInteraction`：

| 场景 | 行为 |
|---|---|
| `--session <id>` | 按 id 获取 session 并校验 |
| `--continue` | 在 cwd 下查找最新非归档 session |
| 既无 session 也无 continue | 新建 session |
| archived session | 抛出 runtime 错误 |
| session 未记录 workspace | 抛出 runtime 错误 |
| workspace 与 `--cwd` 不一致 | 抛出 runtime 错误 |
| 存在 pending questionnaire 或 permission | 抛出 runtime 错误，指示改用 TUI/ACP |
| main turn 出现 `awaiting-user-continuation` | 转为 `failed` 并携带 `INTERACTION_NOT_AVAILABLE` |

这正是无头模式的核心边界：即使模型调用本身成功，只要执行过程中要求人工确认，`runTuiExec` 也会把该次 run 报告为失败。

**本节来源**
- [runner.ts:590-867](file://packages/tui/src/headless/runner.ts#L590-L867)

### 数据目录与 --data-dir 的实际行为

exec **没有** `--data-dir` 选项。dataDir 由 `prepareTuiDataDir` 决定，其优先级是：

1. 环境变量 `MINIMAX_DATA_DIR`。
2. 环境变量 `MAVIS_DATA_DIR`。
3. 默认 profile dataDir。

`prepareTuiDataDir` 还会用 `configureTuiRuntimeEnvironment({ dataDir })` 更新运行时环境，使运行时统一使用同一数据目录。CI 中若要隔离多个并发执行，推荐通过 `MINIMAX_DATA_DIR` 或 `MAVIS_DATA_DIR` 切换，而不是修改源代码选项。

**本节来源**
- [data-dir.ts:44-63](file://packages/tui/src/runtime/data-dir.ts#L44-L63)
- [run-exec-command.ts:39-90](file://packages/tui/src/cli/run-exec-command.ts#L39-L90)

## 依赖关系分析

```mermaid
graph TB
    CLI["program.ts<br/>exec 子命令"] --> Contract["cli/contract.ts<br/>applyExecCliContract"]
    Contract --> RawInv["RawTuiExecOptions"]
    RawInv --> Inv["headless/invocation.ts<br/>resolveTuiExecInvocation"]
    Inv --> ExecCmd["run-exec-command.ts<br/>runTuiExecCommand"]
    ExecCmd --> RuntimeInit["runtime/lifecycle.ts<br/>createRuntime"]
    RuntimeInit --> Runner["headless/runner.ts<br/>runTuiExec"]
    Runner --> Output["headless/output.ts"]
    Runner --> Exit["headless/exit-policy.ts"]
    Runner --> Errors["headless/error-presentation.ts"]
    Runner --> Supervisor["headless/supervisor.ts"]
    Runner --> Result["headless/contract.ts<br/>ExecResult"]
```

**图表来源**
- [program.ts:105-131](file://packages/tui/src/cli/program.ts#L105-L131)
- [contract.ts:185-244](file://packages/tui/src/cli/contract.ts#L185-L244)
- [invocation.ts:90-210](file://packages/tui/src/headless/invocation.ts#L90-L210)
- [run-exec-command.ts:39-140](file://packages/tui/src/cli/run-exec-command.ts#L39-L140)
- [runner.ts:150-450](file://packages/tui/src/headless/runner.ts#L150-L450)

模块之间保持单向推进：CLI 只负责把原始命令行变为 normalized 输入；`runner.ts` 负责协调 runtime、输出与结果；`exit-policy.ts` 与 `error-presentation.ts` 负责退出码和人类可读提示；`supervisor.ts` 负责 durable stream 一致性。

**本节来源**
- [runner.ts:150-450](file://packages/tui/src/headless/runner.ts#L150-L450)

## 性能与输出预算

在无头模式下，输出预算截断、工具结果压缩与 token 计数仍然通过 runtime API 上报，而不是绕过引擎自行估算：

1. **输出预算与工具压缩** 由 application/tool-output-budget 及相关 extension 管理。headless 只是把这些事件与结果投射到 stdout。
2. **token 用量** 在 runner 中通过执行事实补齐。`createExecResult` 接收 `usage`、`usageSource`、`usageIncomplete`、`usageTotalIncludesCacheRead`，并把它们写入稳定 `ExecResult`。
3. **结构化输出预算** 会在 `validateExecOutput` 中进行；空结果、无效 JSON 与 schema 不匹配都会把 `succeeded` 转为带 `STRUCTURED_OUTPUT_INVALID` 错误的 `failed`。
4. **stream-json 事件** 由 `ExecEventProjector` 按 runId、sessionId、turnId 与 resumed 状态投影，适合长时间 CI job 渐进消费。
5. **诊断目录** 通过 `--diagnostics-dir` 记录执行事件、assistant completed 事件、session status、stop confirmed 与失败原因，但不影响主退出契约。

这意味着即使 CI 只解析 `ExecResult.usage.totalTokens`，也不要自己手工拼接模型响应长度；后者不包含缓存命中、thinking token、多 step 用量与实际 serving model 的事实。

**本节来源**
- [output.ts:15-120](file://packages/tui/src/headless/output.ts#L15-L120)
- [runner.ts:280-420](file://packages/tui/src/headless/runner.ts#L280-L420)
- [contract.ts（headless 结果契约）:40-200](file://packages/tui/src/headless/contract.ts#L40-L200)

## 常见问题排查

### 1. prompt 为空导致任务立即返回

如果既没有 positional prompt、也没有 `--input -` 且没有 `--file`，`resolveTuiExecInvocation` 会立刻抛出一个 `invocation` 错误，退出码为 `2`。CI 应当捕获该退出码并输出完整 stderr，而不是误判为“模型没有产出”。

建议做法：

- 始终传递明确 prompt。
- 从环境变量或文件读入提示时，仍要用 `--input -` 显式标注 stdin 输入。
- 如果只传文件，则确保至少提供一个 `--file`，使非空约束通过。

**本节来源**
- [invocation.ts:140-170](file://packages/tui/src/headless/invocation.ts#L140-L170)

### 2. 工作目录不含 package.json 或目录无效

`--cwd` 必须指向真实存在的目录。若不存在，解析器会报 invocation 错误；若解析出来不是目录，也会报错。CI 中常见错误是把相对路径或临时变量传给 `--cwd`，或者把 Git checkout 目录之外的占位目录作为工作区。

此外，如果使用 `--continue`，目标 session 必须有记录的 `workspaceDir`，并且与工作区一致。Git 分叉分支后复用上一个 workspace 的 session，很可能触发 workspace 不一致错误。

**本节来源**
- [invocation.ts:390-420](file://packages/tui/src/headless/invocation.ts#L390-L420)
- [runner.ts:720-800](file://packages/tui/src/headless/runner.ts#L720-L800)

### 3. BYOK 密钥缺失或 provider 认证失败

BYOK 相关错误通常不会被视为 invocation 错误，而是由运行时或认证层向上抛出。最终会被 `normalizeRunError` 归约为 `runtime` 或 `config` 类错误，退出码多为 `4`、`3` 或 `70`。stderr 通常会带有 `tuiErrorDiagnostic` 输出的诊断信息。

排错步骤：

1. 先用 `mcode login --region cn 或 global` 确认区域与账号。
2. 通过 `--config` 指定最小化配置，排除全局 profile 干扰。
3. 用 `--output-format json` 运行，检查 `ExecResult.error.code`、`category` 与 `retryable`。
4. 对 `retryable` 为 `false` 的错误不要重试，例如缺少 BYOK 密钥、缺少模型访问权限或权限策略不允许。
5. 对网络侧临时错误可以按退出码分类重试；对 `CONFIG` 或 `INTERACTION_NOT_AVAILABLE` 不应重试。

**本节来源**
- [error-presentation.ts:27-85](file://packages/tui/src/headless/error-presentation.ts#L27-L85)
- [runner.ts:500-620](file://packages/tui/src/headless/runner.ts#L500-L620)
- [contract.ts（headless 结果契约）:1-60](file://packages/tui/src/headless/contract.ts#L1-L60)

### 4. 网络代理未正确传入

代理相关错误通常是运行时或底层 fetch 层失败，表现为 `runtime` 类错误。由于 stderr 可能未被 CI 控制台完整展示，建议把 stderr 与 `ExecResult.error.message` 一起落盘。

建议操作：

- 在 shell 层确认 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 是否正确导出。
- 在 GitHub Actions 等托管环境中，确认代理是否允许连接到模型的 region。
- 使用较短 `--timeout` 先测试连通性，区分“模型层失败”和“出站连接失败”。
- 若错误提示包含文件系统或本地 socket syscall，优先排查代理与 DNS，而不是 prompt。

**本节来源**
- [error-presentation.ts:40-85](file://packages/tui/src/headless/error-presentation.ts#L40-L85)

### 5. 需要人工介入时的正确选择

无头模式禁止 `--permission ask`，并在遇到 pending questionnaire 或 pending permission 时直接失败。这不是 bug，而是 headless 契约的一部分。

可选方案：

| 需求 | 推荐方式 |
|---|---|
| 完全自动化 | `--permission smart`，在 `config.yaml` 中预先授权 |
| 完全不需要权限确认 | `--permission full` |
| 需要浏览器、桌面或人工确认 | 改用 TUI 或 ACP 模式 |
| 希望流水线能收到明确的人机阻塞信号 | 不设置 `ask`，保持默认 `smart`，让 `INTERACTION_NOT_AVAILABLE` 变成明确失败 |
| 需要在现有对话中继续 | `--continue` 配合正确的 `--cwd` |
| 跳转到指定历史会话 | `--session <id>` 并确保会话未被归档 |

**本节来源**
- [invocation.ts:120-150](file://packages/tui/src/headless/invocation.ts#L120-L150)
- [runner.ts:590-640](file://packages/tui/src/headless/runner.ts#L590-L640)

### 6. 输出预算耗尽

如果 prompt 很大、附件很多、或模型工具结果非常多，可能触发输出预算耗尽。`formatTuiExecResultFailure` 对这一情况会输出专门提示，建议降低 `--effort` 并重试，而不是反复增加 prompt 上下文。

**本节来源**
- [error-presentation.ts:40-85](file://packages/tui/src/headless/error-presentation.ts#L40-L85)

### 7. CI 中的退出码与日志采集模板

推荐在 GitHub Actions 或 shell 中使用如下原则：

```text
mcode exec \
  --cwd "$PWD" \
  --input-format text \
  --output-format json \
  --timeout 5m \
  --max-steps 40 \
  --permission smart \
  '...'
EXITCODE=$?

if [ $EXITCODE -eq 0 ]; then
  # 正常成功
  echo "Task completed."
elif [ $EXITCODE -eq 2 ]; then
  echo "Invalid arguments or prompt. Check stderr." >&2
  exit 2
elif [ $EXITCODE -eq 6 ]; then
  echo "Timeout reached. Increase --timeout or narrow the task." >&2
  exit 6
elif [ $EXITCODE -eq 7 ]; then
  echo "Step limit reached. Increase --max-steps or narrow the task." >&2
  exit 7
elif [ $EXITCODE -eq 130 ]; then
  echo "Execution cancelled by signal." >&2
  exit 130
else
  echo "Runtime or internal failure with exit code $EXITCODE" >&2
  exit $EXITCODE
fi
```

如果要复用同一工作目录的连续任务，可以：

1. 第一次运行使用 `--continue` 或 `--session` 指向最近活跃会话。
2. 通过 `$PWD` 保证 workspaceDir 一致。
3. 第二次运行继续使用同一个 `--cwd`；若需要跨任务共享上下文，优先使用 `--continue`，而不是手动复制 dataDir。
4. 通过 `--output-last-message <path>` 把 final answer 写入版本可控的文件。
5. 不要把 stderr 当成唯一判定依据，应以退出码为主、stderr 为辅。

```mermaid
flowchart TD
    A["mcode exec ..."] --> B{"退出码"}
    B -->|0| S["任务成功"]
    B -->|2| I["输入或调用方参数错误"]
    B -->|4| R["运行时错误"]
    B -->|6| T["超时"]
    B -->|7| L["步骤限制"]
    B -->|130| C["信号取消"]
    B -->|141| P["stdout 管道断开"]
    B -->|70| N["内部错误"]
```

**本节来源**
- [exit-policy.ts:3-64](file://packages/tui/src/headless/exit-policy.ts#L3-L64)
- [output.ts:100-140](file://packages/tui/src/headless/output.ts#L100-L140)

## 结论

`mcode exec` 是一个明确的机器接口：它的契约主要由位置参数、标准化的 option、stdout 的 `ExecResult`、stderr 的人类可读提示以及固定退出码构成。理解其边界的重点是三点：

第一，无头模式不进入 TUI，也不会弹出交互式权限确认。任何 `--permission ask`、pending permission 或 `awaiting-user-continuation` 都会失败。

第二，CLI 选项必须以 `cli/contract.ts` 中 `applyExecCliContract` 为准。常用的是 `--model`、`--input`、`--input-format`、`--cwd`、`--file`、`--mode`、`--prompt-mode`、`--session`、`--continue`、`--config`、`--permission`、`--timeout`、`--max-steps`、`--output-format`、`--diagnostics-dir`、`--output-schema` 与 `--output-last-message`；文档标题提到的 `--provider`、`--region`、`--log-level` 并非 exec 专用选项，`--output` 也应替换为 `--output-format`。

第三，CI 集成应将退出码作为首要判定依据，把 `--output-format json` 的结果用于 status、output、error、usage 与 duration，同时保留 stderr 作为诊断材料。对于需要人工干预的复杂任务，应切换回 TUI 或 ACP，或通过 `--continue` 把长期任务拆解为可在数据目录下复用的阶段。