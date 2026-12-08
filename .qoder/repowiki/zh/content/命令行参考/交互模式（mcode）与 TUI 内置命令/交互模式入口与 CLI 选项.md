# 交互模式入口与 CLI 选项

<cite>
**本文档引用的文件**   
- [packages/tui/src/index.ts](file://packages/tui/src/index.ts)
- [packages/tui/src/cli/main.ts](file://packages/tui/src/cli/main.ts)
- [packages/tui/src/cli/program.ts](file://packages/tui/src/cli/program.ts)
- [packages/tui/src/cli/contract.ts](file://packages/tui/src/cli/contract.ts)
- [packages/tui/src/cli/environment.ts](file://packages/tui/src/cli/environment.ts)
- [packages/tui/src/cli/system-prompt-options.ts](file://packages/tui/src/cli/system-prompt-options.ts)
- [packages/tui/src/cli/provider-command.ts](file://packages/tui/src/cli/provider-command.ts)
- [packages/tui/src/cli/run-exec-command.ts](file://packages/tui/src/cli/run-exec-command.ts)
- [packages/tui/src/headless/invocation.ts](file://packages/tui/src/headless/invocation.ts)
- [packages/tui/package.json](file://packages/tui/package.json)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

`mcode` 是 MCode 的终端交互式前端入口。当用户运行 `mcode`、`mcode exec`、`mcode acp`、`mcode login` 等命令时，Node.js 会由 shebang 启动顶层 `index.ts`；随后该模块依次确定当前包身份、解析启动环境、准备数据目录并设置运行时基础环境变量，最后才惰性加载真正的 CLI 定义和业务逻辑。CLI 选项在多个契约函数中分层注册：全局启动期选项、主程序交互选项、`exec` 子命令、`acp` 系列以及登录、提供商、插件、遥测和 MCP 等管理子命令。

本文档聚焦“如何进入交互模式”以及“全部命令行选项”的完整参考，说明每个选项的类型、默认行为、错误语义以及与 `McodeProviderCliRequest`、`TuiInteractiveLaunchRequest`、`RawTuiExecOptions` 之间的映射，并提供常见失败场景的排查方法。

## 项目结构

`mcode` 可执行入口位于 TUI 包中，其 `package.json` 声明引擎版本要求为 Node.js `>=22.19 <23 || >=24.2 <27`。这意味着较低或未被支持的 Node.js 版本会在启动阶段就被拒绝，而不是继续执行后续网络操作。

```mermaid
flowchart TD
    Node["Node 进程"] --> Shebang["shebang 解析 mcode 命令"]
    Shebang --> IndexTs["packages/tui/src/index.ts"]
    IndexTs --> ResolvePackage["resolveMcodePackageName"]
    ResolvePackage --> InternalCheck["isInternalMcodePackageName"]
    IndexTs --> ResolveEnvOption["resolveTuiStartupEnvironmentOption"]
    IndexTs --> ConfigureRuntime["configureTuiRuntimeEnvironment"]
    IndexTs --> PreparePrefix["prepareMcodePrefixProcess"]
    PreparePrefix --> LazyRun["await import('./cli/main.js')"]
    LazyRun --> MainTs["runTuiCli"]
    MainTs --> Program["createTuiProgram"]
    Program --> Commands[
        "交互<br/>exec<br/>exec review<br/>acp<br/>acp login<br/>login<br/>logout<br/>update<br/>telemetry<br/>provider<br/>plugin<br/>telemetry<br/>mcp"
    ]
```

**图示来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/main.ts:121-235](file://packages/tui/src/cli/main.ts#L121-L235)
- [packages/tui/src/cli/program.ts:69-200](file://packages/tui/src/cli/program.ts#L69-L200)

**章节来源**
- [packages/tui/package.json:8-13](file://packages/tui/package.json#L8-L13)
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)

## 核心组件

### 顶层入口：index.ts

`packages/tui/src/index.ts` 使用 `#!/usr/bin/env node` shebang 作为系统可执行入口。它只做四件事：

1. **解析包名**：通过 `resolveMcodePackageName(fileURLToPath(import.meta.url))` 判断当前是否是内部包。
2. **解析启动环境**：调用 `resolveTuiStartupEnvironmentOption(process.argv.slice(2), internalPackage)`。若抛出异常，则写入标准错误、设置退出码 1 并直接返回。
3. **配置运行时环境**：异步导入 `runtime/data-dir.js` 获取数据目录，然后调用 `configureTuiRuntimeEnvironment`，把 `MINIMAX_DATA_DIR`、`MAVIS_DATA_DIR`、`MAVIS_REGION`、`MAVIS_BUILD_ENV` 和内部标记注入到 `process.env`。
4. **惰性加载 CLI**：调用 `prepareMcodePrefixProcess()` 完成后，再 `await import('./cli/main.js')` 得到 `runTuiCli`。这样可以把大量 CLI 定义、网络代理和子命令实现推迟到真正需要时加载。

无论最终结果如何，`finally` 块都会执行 `prefixProcess.remove()`，保证前缀清理过程不会泄漏。

### CLI 主流程：main.ts 中的 runTuiCli

`runTuiCli` 是整个 CLI 的集中装配点，职责包括：

| 步骤 | 行为 | 失败方式 |
|---|---|---|
| 进程标识 | 设置进程标题为 `minimax-code` | 无 |
| Node 版本校验 | 比较当前 `node.versions.node` 与受支持范围 | 写出提示并设置 `exitCode = 1` |
| 网络代理 | 调用 `configureTuiNetworkProxy`，警告仅写入标准错误 | 解析问题通过警告暴露 |
| 创建程序 | 通过 `createTuiProgram` 注册所有命令 | Commander 自动产生帮助与参数错误 |
| 分派命令 | 将 `launchTui`、`runExec`、`runAcp`、`runLogin`、`runLogout`、`runUpdate`、`runProvider`、`runPlugin`、`runTelemetry`、`runMcp` 注入到对应动作 | 业务错误统一格式化输出 |
| 退出处理 | 根据 `completedCommandExitMode` 决定退出策略 | 非 Windows 立即退出；Windows 自然结束时显式回写退出码 |

`completedCommandExitMode` 区分两种情况：

- **`force`**：只有交互命令分支会赋值。此时 Command 可能仍持有交互式资源，因此代码优先调用 `exit`，不再等待标准输出耗尽。
- **`natural`**：headless、ACP、登录、注销、更新、提供商、插件、遥测和 MCP 均将其设为 `natural`。这些命令通常是批处理性质，因此需要先 drain stdout 与 stderr，并在 Windows 上显式同步 `exitCode`。

**章节来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/main.ts:68-257](file://packages/tui/src/cli/main.ts#L68-L257)

### 程序装配：program.ts

`createTuiProgram` 负责把具体命令注册到一个 Commander `Command` 实例上。它接收以下关键能力：

- 版本号与命令描述。
- `launchTui`：把交互请求转发给实际的前端启动器。
- `runExec`：headless 单次执行入口。
- `runAcp`、`runLogin`、`runLogout`、`runUpdate`、`runProvider`、`runPlugin`、`runTelemetry`、`runMcp`：各子命令的业务入口。
- `exposeManagedBackendLane`：是否暴露 `--lane` 用于受管后端路由。
- `exposeAdvisor`：是否在可用时暴露 `--advisor`。
- `resolveLane`：可替换的 lane 解析逻辑。
- `commandContributions`：扩展点，允许外部贡献命令。

主命令本身被定义为 `mcode`，并通过 `applyInteractiveCliContract` 添加任务参数与启动期选项。此后分别注册 `init`、`exec`、`exec review`、`acp`、`acp login`、`login`、`logout`、`update`、`telemetry status` 及 provider / plugin / telemetry / mcp 相关命令。

**章节来源**
- [packages/tui/src/cli/program.ts:1-120](file://packages/tui/src/cli/program.ts#L1-L120)
- [packages/tui/src/cli/program.ts:121-200](file://packages/tui/src/cli/program.ts#L121-L200)

## 架构总览

```mermaid
graph TB
    subgraph "启动层"
        Index["packages/tui/src/index.ts"]
        Env["packages/tui/src/cli/environment.ts"]
    end

    subgraph "入口层"
        Main["packages/tui/src/cli/main.ts"]
        Program["packages/tui/src/cli/program.ts"]
    end

    subgraph "选项契约层"
        Contract["packages/tui/src/cli/contract.ts"]
        SystemPrompt["packages/tui/src/cli/system-prompt-options.ts"]
    end

    subgraph "头壳执行层"
        Invocation["packages/tui/src/headless/invocation.ts"]
        ExecCommand["packages/tui/src/cli/run-exec-command.ts"]
    end

    subgraph "提供商命令层"
        Provider["packages/tui/src/cli/provider-command.ts"]
    end

    Index --> Env
    Env --> Main
    Main --> Program
    Program --> Contract
    Program --> SystemPrompt
    Contract --> Invocation
    Main --> ExecCommand
    Main --> Provider
```

**图示来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/main.ts:1-200](file://packages/tui/src/cli/main.ts#L1-L200)
- [packages/tui/src/cli/program.ts:69-200](file://packages/tui/src/cli/program.ts#L69-L200)
- [packages/tui/src/cli/contract.ts:1-120](file://packages/tui/src/cli/contract.ts#L1-L120)
- [packages/tui/src/cli/system-prompt-options.ts:1-80](file://packages/tui/src/cli/system-prompt-options.ts#L1-L80)
- [packages/tui/src/headless/invocation.ts:1-120](file://packages/tui/src/headless/invocation.ts#L1-L120)
- [packages/tui/src/cli/run-exec-command.ts:1-60](file://packages/tui/src/cli/run-exec-command.ts#L1-L60)
- [packages/tui/src/cli/provider-command.ts:1-40](file://packages/tui/src/cli/provider-command.ts#L1-L40)

## 详细组件分析

### 入口控制流

```mermaid
sequenceDiagram
    participant Shell as "操作系统外壳"
    participant Index as "index.ts"
    participant Prefix as "prefix-update.ts"
    participant Main as "cli/main.ts"
    participant Program as "cli/program.ts"
    participant Mode as "目标分支"

    Shell->>Index: 执行 mcode
    Index->>Index: resolveMcodePackageName()
    Index->>Index: resolveTuiStartupEnvironmentOption(argv)
    Index->>Index: configureTuiRuntimeEnvironment(dataDir, startupBuildEnvironment)
    Index->>Prefix: prepareMcodePrefixProcess()
    Prefix-->>Index: prefix 就绪
    Index->>Main: await import("./cli/main.js")
    Main->>Main: 校验 Node.js 版本
    Main->>Main: configureTuiNetworkProxy(environment)
    Main->>Program: createTuiProgram(injections).parseAsync(argv)
    Program->>Mode: 分发到交互 / exec / acp / 登录 / 更新 / provider / 插件 / telemetry / mcp
    Mode-->>Main: 设置 completedCommandExitMode
    Main-->>Shell: 退出进程并保留输出
```

**图示来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/main.ts:121-257](file://packages/tui/src/cli/main.ts#L121-L257)
- [packages/tui/src/cli/program.ts:69-200](file://packages/tui/src/cli/program.ts#L69-L200)

### CLI 优先级模型

CLI 选项并非只由命令行决定。整体优先级如下：

1. **命令行**：例如 `--model`、`--session`、`--mode`、`--config`、`--cwd`、`--timeout`、`--proxy`、`--network-proxy-*`。
2. **配置文件 YAML**：`mcode exec` 可通过 `--config` 传入显式 Runtime 配置；未指定时使用当前数据的配置文件，并把其中的问题打印到标准错误。
3. **进程环境变量**：例如 `MCODE_PROVIDER_API_KEY`、`MM_REGION` 及其底层变量 `MAVIS_REGION`、`MINIMAX_DATA_DIR` 等。
4. **数据目录偏好**：如 `readTuiRegionPreference` 读取的数据目录区域偏好。
5. **共享授权范围**：同一数据目录下的单区域复用授权。
6. **默认值**：例如 region 默认为 `cn`，context mode 默认为 `standard`，output format 默认为 `text`，permission 默认为 `smart`。

### 模型名与作用域：`--model` / `MODEL_NAME`

| 维度 | 说明 |
|---|---|
| 选项语法 | `-m, --model <provider/model>` |
| 出现位置 | 交互主命令与 `exec` |
| 类型 | 字符串，格式通常为 `提供商/模型` |
| 默认行为 | 不指定时使用会话或配置中决定的模型 |
| 作用域 | 交互模式仅限本次启动会话；`exec` 仅限本次 Run |
| 转换目标 | `TuiInteractiveLaunchRequest.model`；`ResolvedTuiExecInvocation.model` |
| 解析规则 | 调用头部模型覆盖解析，空白会被修剪 |
| 冲突语义 | 若使用 `--session` 浏览会话而非选择特定会话，组合 `--model` 会报错 |

此外，`McodeProviderCliRequest` 的 `add` action 使用 `models` 数组，其中每项包含 `modelId`，并可附带图像能力、上下文限制和输出限制。它并不直接等同于 `--model <provider/model>`，而是面向远程提供商模型的列表声明。

**章节来源**
- [packages/tui/src/cli/contract.ts:39-120](file://packages/tui/src/cli/contract.ts#L39-L120)
- [packages/tui/src/headless/invocation.ts:200-235](file://packages/tui/src/headless/invocation.ts#L200-L235)
- [packages/tui/src/cli/provider-command.ts:21-40](file://packages/tui/src/cli/provider-command.ts#L21-L40)

### 提供商来源、API Key 与 `MCODE_PROVIDER_API_KEY`

`--provider` 不是普通的一级选项，而是在 `run-provider` 请求结构中体现。`McodeProviderCliRequest` 支持以下动作：

| 动作 | 主要字段 | 与 API Key 的关系 |
|---|---|---|
| `list` | `json` | 不依赖密钥 |
| `add` | `name`、`baseUrl`、`apiFormat`、`models`、`contextLimit`、`outputLimit`、`supportImage`、`apiKeyEnv`、`saveAndUse` | 从 `apiKeyEnv` 或 `MCODE_PROVIDER_API_KEY` 取值 |
| `remove` | `providerId`、`confirmed` | 需要 `--yes` 确认 |
| `test` | `providerId`、`modelId`、`json` | 读取已保存提供商凭据后测试连接 |
| `set-minimax-key` | `apiKeyEnv` | 读取 `apiKeyEnv` 或 `MCODE_PROVIDER_API_KEY` 后设置 MiniMax 密钥 |
| `use` | `source`，取值 `token_plan` 或 `minimax_api_key` | 切换 MiniMax 的来源，不读 API Key |

`MCODE_PROVIDER_API_KEY` 是默认的环境变量名。若未提供密钥，`runMcodeProviderCommand` 会抛出形如“缺少 Provider API key，请设置环境变量或传递 `--api-key-env`”的错误；MiniMax 专用命令也会给出相似提示。当 `saveAndUse` 生效时，若第一个模型连接测试失败，则会阻止保存和选中，并输出下一步检查建议。

**章节来源**
- [packages/tui/src/cli/provider-command.ts:1-120](file://packages/tui/src/cli/provider-command.ts#L1-L120)

### Region：`--region` / `MM_REGION`

Region 的选择经历多层合并：

1. 启动环境层的 `MAVIS_REGION`。
2. 数据目录中的区域偏好。
3. 共享授权域中识别出的单一区域。
4. 默认 `cn`。

CLI 侧，`login`、`acp login` 和 `logout` 暴露 `--region <region>`，合法值为 `cn` 或 `global`。解析器会校验该值，非法值会被视为无效参数。启动期的 `configureTuiRuntimeEnvironment` 会把最终 region 写入 `MAVIS_REGION`，从而向下透传给配置与认证子系统。

文档中提到的 `MM_REGION` 通常指代上层对外部脚本或第三方工具可见的 region 环境变量形式；而源码内部对运行时区域的具体读取键是 `MAVIS_REGION`。若传入 `cn` 以外的其它字符串，运行时区域解析器会忽略它，使后面偏好与默认逻辑生效。

**章节来源**
- [packages/tui/src/cli/program.ts:165-200](file://packages/tui/src/cli/program.ts#L165-L200)
- [packages/tui/src/cli/environment.ts:47-105](file://packages/tui/src/cli/environment.ts#L47-L105)

### 上下文模式与会话控制：`--mode`、`--continue/--session`、`--show-session-picker`、`--workspace-dir`、`--tui-mode`、`--context-mode`、`--ptc`、`--lane`

#### 上下文模式与会话关系

| 选项 | 类型 | 默认值 | 目标字段 | 主要约束 |
|---|---|---|---|---|
| `--mode standard\|lightweight` | 枚举 | `standard` | `TuiInteractiveLaunchRequest.contextMode`、`ResolvedTuiExecInvocation.contextMode` | `lightweight` 必须新建会话 |
| `--session [id]` | 可选字符串 | 省略时触发会话浏览器 | `sessionId` 或 `showSessionPicker` | 不能与 `--continue`、`--resume` 同时使用 |
| `-c, --continue` | 布尔 | `false` | `continueLatestSession` | 只延续当前工作区最新活动会话 |
| `--resume <id>` | 隐藏兼容选项 | — | 兼容性会话 ID | 与 `--session`、`--continue` 互斥 |
| `--workspace-dir <path>` | 路径 | 由上层或 `exec` 的 `--cwd` 决定 | `TuiInteractiveLaunchRequest.workspaceDir`、`ResolvedTuiExecInvocation.workspaceDir` | `exec` 中要求存在且为目录 |
| `--tui-mode regular\|fullscreen` | 枚举 | `regular` | `TuiInteractiveLaunchRequest.tuiMode` | 非法值报无效参数错误 |
| `--ptc` | 布尔 | `false` | `ptc` 与 headless 的 `ptcLaunchOverride` | 不修改 `config.yaml` |
| `--lane <lane>` | 字符串 | 由构建环境与 managed routing 环境解析 | `lane` | test 与 staging 构建才支持 |

#### 会话模式冲突处理

当 `--session`、`--continue`、`--resume` 中任一以上组合超过一种时，CLI 会报告它们不能被一起使用。轻量模式还会被额外拦截：只要涉及已有会话，就会抛出“轻量模式需要新会话”的错误。若 `--session` 不传 id 而展示会话选择界面，则 `--model`、`--advisor` 不被允许，因为它们无法确定要作用的目标会话。

```mermaid
flowchart TD
    Start(["解析会话相关选项"]) --> CheckCombined{"是否同时出现<br/>--session、--continue、--resume 中的多个？"}
    CheckCombined -->|"是"| Conflict["报错：三者不可组合"]
    CheckCombined -->|"否"| CheckLightweight{"是否为 lightweight 模式且存在旧会话相关选项？"}
    CheckLightweight -->|"是"| LightweightError["报错：轻量模式需要新会话"]
    CheckLightweight -->|"否"| CheckSessionMode{"是否使用 --session 但省略 id？"}
    CheckSessionMode -->|"是"| Picker{"是否同时指定了 --model 或 --advisor？"}
    Picker -->|"是"| ModelAdvisorError["报错：--model / --advisor 需配合具体 --session id 或 --continue"]
    Picker -->|"否"| Success(["生成会话请求"])
    CheckSessionMode -->|"否"| Success
```

**图示来源**
- [packages/tui/src/cli/contract.ts:90-190](file://packages/tui/src/cli/contract.ts#L90-L190)
- [packages/tui/src/headless/invocation.ts:90-140](file://packages/tui/src/headless/invocation.ts#L90-L140)

#### workspace-dir 与 cwd 的区别

在 `exec` 中，工作目录来自 `--cwd`，并由 `resolveDirectory` 校验为真实存在的目录；在交互主命令中，工作目录则由 `init` 等分支显式传入 `workspaceDir`。两者最终都落到执行上下文中对应的 `workspaceDir`。

**章节来源**
- [packages/tui/src/cli/contract.ts:75-190](file://packages/tui/src/cli/contract.ts#L75-L190)
- [packages/tui/src/headless/invocation.ts:120-235](file://packages/tui/src/headless/invocation.ts#L120-L235)
- [packages/tui/src/cli/run-exec-command.ts:80-140](file://packages/tui/src/cli/run-exec-command.ts#L80-L140)

### 数据目录、日志、配置、更新与版本

| 选项 | 类型 | 默认行为 | 映射目标 |
|---|---|---|---|
| `--data-dir` | 路径 | 由运行时基础设施计算默认数据目录 | `configureTuiRuntimeEnvironment.dataDir`，随后影响 `MINIMAX_DATA_DIR`、`MAVIS_DATA_DIR` 与 region 偏好读写 |
| `--log-level` | 日志级别 | 由运行时日志配置决定 | 属于 Runtime 配置层，不在顶层交互选项契约中显式声明为 Commander 选项 |
| `--log-file` | 文件路径 | 由运行时日志子系统决定 | 同上 |
| `--config` | 路径 | 未指定时使用 Profile 配置文件 | `ResolvedTuiExecInvocation.configPath`；未指定时会打印 profile 配置问题 |
| `--no-update` | 布尔 | 是否跳过检查/安装更新 | 属于更新流程的开关语义 |
| `--version` | 布尔 | 由 Commander 提供 | `createTuiProgram` 接收 `options.version` 并挂载到 `mcode` 命令 |
| `--help` | 布尔 | 显示帮助信息 | 由 Commander 统一管理 |
| `--proxy` | 字符串 | 由 `network-proxy.ts` 解析 | 网络代理配置 |
| `--network-proxy-*` | 多种 | 结构化代理选项 | 网络代理配置 |

`--config` 在 `exec` 和 `exec review` 中都存在，用于强制本进程使用某个运行时配置文件。如果显式传入，则不会再用 Profile 配置文件；没有显式配置时，代码会尝试读取 Profile 配置并在发现问题时向标准错误打印通知。由于标准错误可能被自动化宿主丢弃，这个通知也起到桌面窗口或 TUI 的重试提示作用。

**章节来源**
- [packages/tui/src/cli/contract.ts:200-286](file://packages/tui/src/cli/contract.ts#L200-L286)
- [packages/tui/src/cli/run-exec-command.ts:60-110](file://packages/tui/src/cli/run-exec-command.ts#L60-L110)
- [packages/tui/src/cli/environment.ts:47-105](file://packages/tui/src/cli/environment.ts#L47-L105)

### Headless 执行与 ACP 分支

`runExec` 在 CLI 层接收 `(prompt, commandOptions, version)` 三个参数，并决定是否携带 `lane`。它延迟引入 `run-tui-exec-command`，然后把原始选项交给 `resolveTuiExecInvocation`。

`RawTuiExecOptions` 中的关键字段包括：

| 字段 | 用途 |
|---|---|
| `review` | 表示 `mcode exec review` |
| `input` / `inputFormat` | 输入内容与文本或 JSON 格式 |
| `cwd` | 工作目录 |
| `file` | 附件路径数组 |
| `model` / `effort` / `advisor` | 模型、推理强度与顾问选择 |
| `mode` | `standard` 或 `lightweight` |
| `promptMode` | `tui`、`coding`、`work` |
| `session` / `continue` | 会话选择，二者互斥 |
| `config` | 显式 Runtime 配置文件路径 |
| `permission` | `smart`、`full`、`off`；`ask` 仅在 TUI 或 ACP 中有效 |
| `timeout` | 持续时间字符串 |
| `maxSteps` | 正整数步数 |
| `outputFormat` | `text`、`json`、`stream-json` |
| `outputSchema` | JSON Schema 文件或对象 |
| `outputLastMessage` | 写入最后消息的文件 |
| `diagnosticsDir` | 诊断目录 |
| `ptc` | 本次执行启用程序化工具调用 |
| `lane` | 受管后端 lane |

ACP 分支则走 `defaultRunAcp`，它延迟引入 `run-acp-command.js`，并根据是否存在 `systemPromptOverrides` 决定 ACP 请求结构。ACP 通过 `acp` 子命令和 `acp login` 子命令两个入口完成 Agent Client Protocol 服务器模式和代理登录。

**章节来源**
- [packages/tui/src/cli/main.ts:236-368](file://packages/tui/src/cli/main.ts#L236-L368)
- [packages/tui/src/cli/contract.ts:200-260](file://packages/tui/src/cli/contract.ts#L200-L260)
- [packages/tui/src/headless/invocation.ts:1-120](file://packages/tui/src/headless/invocation.ts#L1-L120)

## 依赖关系分析

```mermaid
classDiagram
    class RunTuiCliDependencies {
        +processRef
        +platform
        +createProgram
        +supportsNodeVersion
        +launchTui
        +runExec
        +runAcp
        +runLogin
        +runLogout
        +runUpdate
        +runProvider
        +runPlugin
        +runTelemetry
        +runMcp
        +configureNetworkProxy
        +allowStartupEnvironmentSelection
        +outputDrainTimeoutMs
    }

    class TuiInteractiveLaunchRequest {
        +initialPrompt
        +model
        +advisor
        +sessionId
        +showSessionPicker
        +continueLatestSession
        +workspaceDir
        +resumeDraftAfterLogin
        +tuiMode
        +contextMode
        +ptc
        +lane
        +systemPromptOverrides
    }

    class RawTuiExecOptions {
        +review
        +input
        +inputFormat
        +cwd
        +file
        +model
        +effort
        +advisor
        +mode
        +promptMode
        +session
        +continue
        +config
        +permission
        +timeout
        +maxSteps
        +outputFormat
        +outputSchema
        +lane
        +diagnosticsDir
        +ptc
    }

    class McodeProviderCliRequest {
        +action
        +name
        +baseUrl
        +apiFormat
        +models
        +contextLimit
        +outputLimit
        +supportImage
        +apiKeyEnv
        +saveAndUse
        +providerId
        +confirmed
        +source
    }

    RunTuiCliDependencies --> TuiInteractiveLaunchRequest : "传入 launchTui"
    RunTuiCliDependencies --> RawTuiExecOptions : "传递给 runExec"
    RunTuiCliDependencies --> McodeProviderCliRequest : "传递给 runProvider"
```

**图示来源**
- [packages/tui/src/cli/main.ts:34-67](file://packages/tui/src/cli/main.ts#L34-L67)
- [packages/tui/src/cli/contract.ts:18-42](file://packages/tui/src/cli/contract.ts#L18-L42)
- [packages/tui/src/headless/invocation.ts:26-62](file://packages/tui/src/headless/invocation.ts#L26-L62)
- [packages/tui/src/cli/provider-command.ts:12-40](file://packages/tui/src/cli/provider-command.ts#L12-L40)

## 性能考虑

CLI 启动采用惰性 import 模式，把 `./cli/main.js`、运行时 data-dir、`run-tui-exec-command`、`run-acp-command`、`auth-command`、`update.js`、`provider-command`、`plugin-command`、`telemetry-command` 和 `mcp-command` 推迟到首次需要时才加载。这样做可以降低冷启动开销，同时让错误集中在实际调用的出口处抛出。

CLI 在遇到 `completedCommandExitMode === 'natural'` 的场景中会并发 drain stdout 和 stderr，但每个流的 drained 超时由 `outputDrainTimeoutMs` 控制，默认约 250 毫秒。这样可以避免长时间挂起；对于 Windows，自然退出时还会回写 `exitCode`，确保批处理系统拿到准确的退出状态。

Node.js 版本检查和代理解析都在早期进行，可以在较昂贵的 Runtime 初始化之前快速失败。

## 故障排查指南

### Node.js 版本过低或不支持

现象：命令立即输出提示信息并退出。

原因：`runTuiCli` 先读取 `process.versions.node`，再比较 `supportsTuiNodeVersion`。若不符合受支持范围，就写入“Minimax Code 支持的 Node.js 范围与当前版本不一致”的提示，并把 `exitCode` 设置为 1。

处置：升级到满足 `>=22.19 <23 || >=24.2 <27` 的 Node.js 版本。`packages/tui/package.json` 的 `engines` 字段是权威依据。

**章节来源**
- [packages/tui/package.json:8-13](file://packages/tui/package.json#L8-L13)
- [packages/tui/src/cli/main.ts:126-140](file://packages/tui/src/cli/main.ts#L126-L140)

### 未设置 Provider API Key

现象：`provider add`、`provider set-minimax-key` 时报错，提示缺少 API Key。

原因：`runMcodeProviderCommand` 首先用 `request.apiKeyEnv?.trim()` 取默认环境变量名；缺省时使用 `MCODE_PROVIDER_API_KEY`。若结果为空，则抛出“缺少 Provider API key，请设置环境变量或传递 `--api-key-env`”之类的错误。

处置：

1. 设置 `MCODE_PROVIDER_API_KEY=<实际令牌>`。
2. 或者改用 `--api-key-env` 指定自定义环境变量名。
3. 对 `provider add --save-and-use` 时还要确认 `--model` 至少提供一个有效模型 ID，并且服务能连通。

**章节来源**
- [packages/tui/src/cli/provider-command.ts:50-110](file://packages/tui/src/cli/provider-command.ts#L50-L110)

### 代理解析失败

现象：CLI 仍能解析命令，但网络请求失败或提前打印代理警告。

原因：`runTuiCli` 通过 `configureTuiNetworkProxy` 从 environment 和命令行解析代理。警告消息始终写入标准错误，不会导致 Commander 参数解析失败。实际网络失败会传播为顶层 catch，最终格式化错误并设置 `exitCode = 1`。

处置：

1. 先用 `--help` 查看 `--proxy` 与 `--network-proxy-*` 的实际选项。
2. 把代理服务地址填成代理客户端接受的协议形式。
3. 若在容器或受限网络中，优先考虑无需代理的本地 Provider 或已保存的本地提供商配置。

**章节来源**
- [packages/tui/src/cli/main.ts:143-257](file://packages/tui/src/cli/main.ts#L143-L257)

### `--continue` 找不到会话时的提示与退出码

现象：`mcode exec -c` 或交互模式下 `-c` 没有找到活动会话。

原因：`--continue` 在交互契约中表示 `continueLatestSession`，在 headless 契约中表示 `continueSession`，并附加到 `sessionId`。如果当前工作区没有符合条件的活跃会话，底层会话查找或执行流程会把它当作业务失败向外抛出。

退出码规则：

- `runTuiExecCommand` 捕获异常后包装为 `TuiExecError`，通过 `formatTuiExecFailure` 输出标准化提示。
- 退出码由 `exitCodeForExecError(normalized)` 决定，不同类型失败对应不同退出码，而不是固定为 0 或 1。
- 外层 CLI 的 `catch (error)` 会把任何未被正常命令分支处理的异常转为标准错误并设置 `exitCode = 1`，因此 `mcode exec` 失败在非自然成功路径下通常以非零退出码结束。

处置：确认 `--cwd` 指向正确的 Git 工作区；确认最近一次交互会话确实存在于该工作区；也可改用显式 `--session <id>`，从而获得更明确的会话存在性语义。

**章节来源**
- [packages/tui/src/cli/contract.ts:75-120](file://packages/tui/src/cli/contract.ts#L75-L120)
- [packages/tui/src/cli/run-exec-command.ts:90-150](file://packages/tui/src/cli/run-exec-command.ts#L90-L150)
- [packages/tui/src/cli/main.ts:238-257](file://packages/tui/src/cli/main.ts#L238-L257)

### 其它常见 CLI 错误对照表

| 现象 | 最可能的原因 | 建议 |
|---|---|---|
| “三者不可组合” | `--session`、`--continue`、`--resume` 同时出现 | 每次只选择一个会话入口 |
| “轻量模式需要新会话” | 使用 `--mode lightweight` 并引用旧会话 | 省略 `--session`、`--continue`、`--resume` |
| `--mode` 取值无效 | 传入了非 `standard` / `lightweight` 的值 | 使用两个允许枚举之一 |
| `--tui-mode` 取值无效 | 传入了非 `regular` / `fullscreen` 的值 | 只使用两个允许枚举之一 |
| `--permission ask` 在 headless 中失败 | `ask` 要求交互式主机 | 改用 `smart`、`full` 或 `off`，或回到 TUI / ACP |
| `--output-schema` 不是 JSON 对象 | 传入的是无效 JSON 或数组 | 改为 JSON 对象，或提供可解析文件路径 |
| 附件数量或大小超限 | 上传过多或过大文件 | 减少附件数量并控制在 100 MB 以内 |
| `--env` 被拒绝 | 非内部包使用了 `--env` | 只在内部包构建中启用 `--env` |

**章节来源**
- [packages/tui/src/cli/contract.ts:90-190](file://packages/tui/src/cli/contract.ts#L90-L190)
- [packages/tui/src/cli/environment.ts:107-155](file://packages/tui/src/cli/environment.ts#L107-L155)
- [packages/tui/src/headless/invocation.ts:120-200](file://packages/tui/src/headless/invocation.ts#L120-L200)

## 结论

`mcode` 的交互模式入口是一条清晰的短链：shebang → `index.ts` → 包身份与环境解析 → 运行时数据目录与环境变量 → 惰性加载 `runTuiCli` → `createTuiProgram` 命令装配 → 命令分派。CLI 选项分布在启动期环境、交互契约、exec 契约、系统提示选项以及 provider / plugin / telemetry / mcp 等多个契约中，因此阅读时应按“哪个命令层级定义了该选项”来定位。

最关键的约定是：**命令行 > 配置文件 YAML > 进程环境变量 > 数据目录偏好 > 默认值**。若遇到启动失败，应优先检查 Node 版本、API Key 环境变量、代理 URL 和会话参数组合；若遇到执行失败，应重点关注 `TuiExecError` 的诊断信息与 `exitCodeForExecError` 给出的退出码语义。