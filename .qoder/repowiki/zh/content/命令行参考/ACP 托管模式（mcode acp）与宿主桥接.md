# ACP 托管模式（mcode acp）与宿主桥接

<cite>
**本文引用的文件**   
- [run-acp-command.ts](file://packages/tui/src/cli/run-acp-command.ts)
- [stdio.ts](file://packages/tui/src/acp/stdio.ts)
- [agent.ts](file://packages/tui/src/acp/agent.ts)
- [main.ts](file://packages/tui/src/cli/main.ts)
- [contract.ts](file://packages/tui/src/cli/contract.ts)
- [run-exec-command.ts](file://packages/tui/src/cli/run-exec-command.ts)
- [acp.js](file://packages/code-acp/acp.js)
- [mcode-tools-entry.ts](file://packages/tui/src/cli/mcode-tools-entry.ts)
- [mcode-tools-environment.ts](file://packages/tui/src/cli/mcode-tools-environment.ts)
- [broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts)
- [integration.ts](file://packages/mcode-tools-host/src/integration.ts)
- [protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [mcode.ts](file://packages/code-sdk/src/mcode.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件分析](#关键组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

`mcode acp` 将 `tui` 进程暴露为 Agent Client Protocol 宿主：编辑器或其他 Host 通过标准输入输出发送 ACP 消息，`tui` 负责建立或复用运行时、处理认证、创建会话并驱动对话。ACP 宿主的实际启动入口由 `run-tui-command.ts` 所在的 CLI 层调用，并通过 `@agentclientprotocol/sdk` 完成协议绑定；`code-acp/acp.js` 则承担零依赖外壳职责，确保每次调用都使用正确 Node ABI、包名和版本约束的 `mcode`，并在冷启动时立即响应 ACP 初始化请求。

本文的目标是说明：

- `run-acp-command.ts` 如何将 `tui` 进程转为 ACP 宿主。
- `acp.js` 如何发现并转发请求。
- `mcode-tools-entry.ts` 与 `mcode-tools-environment.ts` 在短命工具场景下的环境与生命周期差异。
- ACP 连接语法、启动参数、握手流程、事件结构与关闭语义。
- 与 `mcode exec`、`mcode` 在权限、上下文和工作树上的边界。
- 从 `@agentclientprotocol/sdk` 发起最小集成步骤。
- mcode-tools 租约、OAuth 状态与会话数据的一致性、隔离问题。
- 常见问题的排查要点和日志位置。

[无需来源：本节为总体说明，不直接分析特定源码文件]

## 项目结构

`mcode acp` 涉及三层代码：

| 层级 | 主要文件 | 职责 |
|---|---|---|
| Host 引导层 | [acp.js](file://packages/code-acp/acp.js) | 解析缓存环境、检查兼容性、启动 `mcode`、传递启动选项、保持标准 I/O 流稳定 |
| CLI 控制层 | [main.ts](file://packages/tui/src/cli/main.ts)、[run-acp-command.ts](file://packages/tui/src/cli/run-acp-command.ts)、[run-exec-command.ts](file://packages/tui/src/cli/run-exec-command.ts) | 分发 `acp` 与 `exec` 命令、构建运行时选项、接管进程信号 |
| ACP 协议实现层 | [stdio.ts](file://packages/tui/src/acp/stdio.ts)、[agent.ts](file://packages/tui/src/acp/agent.ts) | 建立 ndjson Stream、连接 ACP SDK、注册方法、调度 Turn、处理认证与区域切换 |

```mermaid
flowchart TB
    Host["编辑器 Host<br/>Agent Client Protocol 客户端"] --> Launcher["acp.js"]
    Launcher --> Mcode["mcode"]
    Mcode --> CliMain["CLI 主路由<br/>main.ts"]
    CliMain --> AcpCommand["runTuiAcpCommand<br/>run-acp-command.ts"]
    AcpCommand --> RuntimeLifecycle["延迟加载运行时生命周期"]
    AcpCommand --> ServeStdio["serveTuiAcpStdio<br/>stdio.ts"]
    ServeStdio --> AcpAgent["createTuiAcpAgent<br/>agent.ts"]
    AcpAgent --> RuntimeAdapter["运行时适配器"]
```

**图表来源**
- [acp.js:1-120](file://packages/code-acp/acp.js#L1-L120)
- [main.ts:296-316](file://packages/tui/src/cli/main.ts#L296-L316)
- [run-acp-command.ts:48-180](file://packages/tui/src/cli/run-acp-command.ts#L48-L180)
- [stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)
- [agent.ts:1-110](file://packages/tui/src/acp/agent.ts#L1-L110)

**章节来源**
- [main.ts:296-316](file://packages/tui/src/cli/main.ts#L296-L316)
- [run-acp-command.ts:1-180](file://packages/tui/src/cli/run-acp-command.ts#L1-L180)
- [acp.js:1-120](file://packages/code-acp/acp.js#L1-L120)

## 核心组件

### ACP 进程宿主

`runTuiAcpCommand` 不负责解析所有 CLI 参数，而是接受版本、依赖注入对象、可选 lane 与系统提示词覆盖值后直接启动 ACP 服务。它的关键行为包括：

1. 从进程引用中获取 stdin/stdout/stderr，用于后续 ACP 数据流。
2. 读取 `MCODE_PROVIDER_API_KEY`，以便在未显式调用认证前仍可进入 ACP 工作模式。
3. 确定数据目录与工作目录，并将 `surface` 设为 `acp`，把权限作用域固定为进程级。
4. 异步加载运行时生命周期，使 ACP 可以在 Runtime 完全初始化前尽早回复 initialize 请求。
5. 将区域切换操作串行化，避免并发认证造成运行时代码重复启停。
6. 通过 `serveTuiAcpStdio` 将标准输入输出转换为 ACP 连接。
7. 在最终清理阶段等待可能的区域切换完成后关闭运行时报错。

这一分层方式使 `acp.js` 不必理解 TUI 内部 API，只需保证 Node 环境、`mcode` 执行环境和 ACP 消息通道可用。

**章节来源**
- [run-acp-command.ts:48-180](file://packages/tui/src/cli/run-acp-command.ts#L48-L180)

### ACP stdio 连接

[stdio.ts](file://packages/tui/src/acp/stdio.ts) 是一个薄封装：它把 Writable 与 Readable 转换为 Web Streams，再交给 `acp.ndJsonStream`；随后通过 `createTuiAcpAgent` 创建代理对象并连接该流。断开连接时，它会传入中止原因；如果调用方提供了 AbortSignal，则在信号触发时关闭连接。

```mermaid
flowchart TD
    Start["serveTuiAcpStdio 调用"] --> BuildStream["将输入输出转换为 Web Streams"]
    BuildStream --> CreateAgent["createTuiAcpAgent 创建 Agent"]
    CreateAgent --> Connect["调用 connect 建立 ACP 连接"]
    Connect --> WaitForClose["等待 connection.closed"]
    WaitForClose --> Cleanup["移除事件监听并完成关闭"]
```

**图表来源**
- [stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)

**章节来源**
- [stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)

### Agent 逻辑

[agent.ts](file://packages/tui/src/acp/agent.ts) 是 ACP 能力中心。当前可观察到的职责包括：

- 导出认证方法列表，支持交互式登录与环境变量 API Key。
- 区分中国大陆区域与国际区域的账号、密钥与网关。
- 提供 `CreateTuiAcpAgentOptions` 接口，描述运行时、版本号、区域切换回调、区域持久化回调以及初始 API Key 来源。
- 将 ACP `initialize`、线程控制、Turn 执行、扩展通知、权限与问答交互等映射到内部会话与运行时。

认证方法的命名策略非常重要：由于中国大陆与 Global 账号体系分离，方法名称会显式声明区域，而不是继承进程初始环境变量中的区域。这使得同一个 ACP 进程不会因为历史偏好而误用错误的账号默认值。

**章节来源**
- [agent.ts:1-140](file://packages/tui/src/acp/agent.ts#L1-L140)

### acp.js 引导器

`acp.js` 的核心目标是保证：

- ACP 初始化响应尽可能快。
- 子进程使用的 `mcode` 与其所在 Node 安装共享 ABI。
- 未本地安装 `mcode` 时，根据版本目标按需拉取兼容版本。
- Windows 下正确使用 `cmd.exe` 转义规则。
- 只保留当前 ACP 进程需要的 npm 依赖缓存路径，避免污染全局环境。

其中：

- `BOOTSTRAP_AUTH_METHODS` 定义了浏览器无头环境可用的登录方法集合。
- `BASE_EXTENSION_METHODS` 与 `GOAL_EXTENSION_METHODS` 决定 ACP 扩展能力的暴露面。
- `isVersionCompatible` 负责判断已安装版本的三元组是否与目标版本兼容。
- `buildSpawnInvocation` 与 `quoteWindowsCmdArg` 统一 Windows 与类 Unix 系统的子进程调用形式。

当没有现成 `mcode` 时，`acp.js` 仍应能在标准 I/O 上尽快返回 ACP 初始化所需能力，否则编辑器的 ACP 宿主初始化超时会导致整体不可用。

**章节来源**
- [acp.js:1-170](file://packages/code-acp/acp.js#L1-L170)

### mcode-tools 短命环境

[mcode-tools-entry.ts](file://packages/tui/src/cli/mcode-tools-entry.ts) 只是极薄的入口：调用环境配置函数后动态引入嵌入的工具 CLI。真正的隔离逻辑集中在 [mcode-tools-environment.ts](file://packages/tui/src/cli/mcode-tools-environment.ts)。

短命工具的生命周期具有以下特点：

- 父进程通过 `activateTuiMcodeToolsHostEnvironment` 注入运行时可执行文件、Broker 端点、Broker 能力文件、配置文件目录与区域。
- 子进程通过 `configureMcodeToolsChildEnvironment` 校验必需字段，清除可能泄漏的主机 OAuth 与 Broker 环境键，然后设置 `ELECTRON_RUN_AS_NODE`、`MCODE_REGION`、`MCODE_CONFIG_DIR`、`MCODE_AUTH_PROVIDER=shared-broker`、`MCODE_AUTH_BROKER_ENDPOINT` 以及 `MCODE_AUTH_BROKER_CAPABILITY_FILE`。
- 返回的对象提供 `ensureCommandPath` 与 `restore`，用于恢复 PATH 与原先的环境变量。
- 若主机环境不完整或区域不是 `cn` 与 `en` 之一，子进程直接抛出错误，而不是以部分环境变量运行潜在具有更高权限的工具。

这意味着 mcode-tools 在 ACP 模式下是“被继承的环境 + 短生命周期进程”组合，而不是独立的全局常驻 Agent。它的凭据协商通过 Broker 租赁协议完成，因此必须与主进程的 OAuth 状态一致，同时其命令行搜索路径必须能定位到安装程序写入的可执行文件。

**章节来源**
- [mcode-tools-entry.ts:1-6](file://packages/tui/src/cli/mcode-tools-entry.ts#L1-L6)
- [mcode-tools-environment.ts:1-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L1-L142)

### mcode exec 的运行模型

[run-exec-command.ts](file://packages/tui/src/cli/run-exec-command.ts) 采用“一次性任务”模型：

- 解析提示词、工作目录、配置路径、附件、模型、努力级别、会话标识、诊断目录、超时和最大步数等。
- 创建 `headless` surface 的运行时。
- 将 `smart`、`full`、`off` 权限值转换为运行时权限模式。
- 通过 `runTuiExec` 运行后得到退出码。
- 捕获异常后用 `TuiExecError` 归一化并输出格式化失败信息。

这与 ACP 的持续多轮会话形成对比：`mcode exec` 更像批处理命令，而 `mcode acp` 面向编辑器中的长生命线程与多轮 Turn。

**章节来源**
- [run-exec-command.ts:1-120](file://packages/tui/src/cli/run-exec-command.ts#L1-L120)

## 架构总览

下图把宿主层、Shell 壳、CLI 路由、ACP 层与 mcode-tools 层串联起来。

```mermaid
graph TB
    subgraph "编辑器 Host"
        AcpClient["ACP SDK 客户端"]
    end

    subgraph "ACP 启动链"
        AcpJs["acp.js"]
        NodeCache["Node ABI 与包缓存"]
        McodeCli["mcode CLI"]
    end

    subgraph "tui 进程"
        MainRouter["CLI 主路由<br/>main.ts"]
        AcpCommand["run-acp-command.ts"]
        StdioBridge["acp/stdio.ts"]
        AgentImpl["acp/agent.ts"]
        Runtime["本地运行时"]
    end

    subgraph "mcode-tools 子系统"
        ToolsEntry["mcode-tools-entry.ts"]
        ToolsEnv["mcode-tools-environment.ts"]
        Broker["OAuth 租约 Broker"]
    end

    AcpClient --> AcpJs
    AcpJs --> NodeCache
    AcpJs --> McodeCli
    McodeCli --> MainRouter
    MainRouter --> AcpCommand
    AcpCommand --> StdioBridge
    StdioBridge --> AgentImpl
    AgentImpl --> Runtime
    MainRouter --> ToolsEntry
    ToolsEntry --> ToolsEnv
    ToolsEnv --> Broker
```

**图表来源**
- [acp.js:1-120](file://packages/code-acp/acp.js#L1-L120)
- [main.ts:296-316](file://packages/tui/src/cli/main.ts#L296-L316)
- [run-acp-command.ts:48-180](file://packages/tui/src/cli/run-acp-command.ts#L48-L180)
- [mcode-tools-environment.ts:38-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L38-L142)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)

## 关键组件分析

### ACP 连接与握手流程

ACP 连接基于 ndjson 消息。对于 Host 侧，`@agentclientprotocol/sdk` 提供 `ndJsonStream`、`connect`、`listThreads`、`turn`、`startTurn` 等方法族；对于 tui 侧，ACP 通过 `createTuiAcpAgent` 暴露会话控制与 Turn 执行能力。

```mermaid
sequenceDiagram
    participant Host as "编辑器 Host"
    participant AcpSdk as "@agentclientprotocol/sdk"
    participant TuiAcceptor as "serveTuiAcpStdio"
    participant AcgFactory as "createTuiAcpAgent"
    participant Runtime as "本地运行时"

    Host->>AcpSdk: "构造 Agent 并建立 ACP 连接"
    AcpSdk->>TuiAcceptor: "发送 initialize"
    TuiAcceptor->>AcgFactory: "创建 ACP Agent"
    AcgFactory->>Runtime: "准备会话适配器"
    Runtime-->>AcgFactory: "返回会话能力"
    AcgFactory-->>AcpSdk: "返回 agent.initialize 结果"
    Host->>AcpSdk: "调用 listThreads"
    AcpSdk->>AcgFactory: "线程枚举与状态"
    AcgFactory->>Runtime: "查询或建立会话"
    Runtime-->>AcgFactory: "会话元数据"
    Host->>AcpSdk: "调用 turn/startTurn"
    AcpSdk->>AcgFactory: "调度 Turn"
    AcgFactory->>Runtime: "执行提示并产出结果"
    Runtime-->>AcgFactory: "Turn 事件流"
    AcgFactory-->>Host: "流式消息与终结结果"
```

**图表来源**
- [stdio.ts:18-37](file://packages/tui/src/acp/stdio.ts#L18-L37)
- [agent.ts:95-140](file://packages/tui/src/acp/agent.ts#L95-L140)

#### 连接语法

ACP 通常通过标准输入输出传输 JSON Lines 格式的 RPC 消息。SDK 层通过 `ndJsonStream` 完成流解码与帧同步，因此上层代码一般不需要手动拼接行尾，而是直接使用 SDK 提供的方法对象。

在调试与脚本层面，需要注意：

- ACP 标准消息使用换行分隔。
- Host 需要保证标准输入与标准输出均不被其他日志抢占。
- 连接中断时应关闭 SDK 端连接，以避免 `tui` 侧残留挂起的异步请求。
- 如果 ACP 客户端与 `mcode` 之间版本差异过大，应先确认底层 `@agentclientprotocol/sdk` 与 `acp.js` 解析期望是否一致。

[无需来源：本节为通用协议约定说明]

#### ACP 相关启动选项

| 选项或变量 | 含义 | 影响范围 |
|---|---|---|
| `--host`、`--port` | 不属于 `mcode acp` 自身的标准 ACP 运行方式 | `mcode acp` 通过标准输入输出而非 TCP 监听工作；如需网络协议请使用 `mcode provider`、`mcode run` 或 `mcode mcp` 相关命令 |
| `--workspace` | ACP 的工作目录通常来自 `cwd` 或宿主传入的环境 | 由 `runTuiAcpCommand` 默认取进程当前工作目录，可通过依赖注入替代 |
| `--debug` | 调试模式会影响 CLI 与运行时日志记录 | 属于 CLI 层选项，ACP 的实际日志仍依赖 `tui` 与运行时观测机制 |
| `--lane` | 测试或预发构建的受管后端通道 | 由 `runTuiAcpCommand` 透传进运行时选项 |
| `MCODE_PROVIDER_API_KEY` | ACP 初始化后即可使用的 MiniMax API Key | 提前取出并放入 ACP Agent 选项，即使客户端不调认证方法也可工作 |
| `MCODE_ACP_TARGET_VERSION` | `acp.js` 目标包版本 | 控制本地安装检测与缓存安装匹配 |
| `MCODE_ACP_EXACT_VERSION` | 是否要求精确匹配 | 控制 `acp.js` 版本比对严格性 |
| `MCODE_ACP_NODE_ABI` | 目标 Node ABI | 避免 Node ABI 不匹配导致已安装包无法加载 |
| `MCODE_ACP_CACHE_DIR` | ACP 依赖释放目录 | 避免依赖写入宿主全局安装位置 |
| `MCODE_ACP_PACKAGE_NAME` | ACP 目标包名 | 默认为 `@minimax-ai/code` |

需要注意的是，ACP 宿主模式的核心通信通道是标准输入输出，不是 `--host --port` 这类 TCP 监听从 `mcode exec` 派生出的概念。对端口进行文档化之前，必须以实际 CLI 定义为准；本文优先描述仓库中已经实现的 ACP 标准 I/O 契约。

**章节来源**
- [run-acp-command.ts:48-130](file://packages/tui/src/cli/run-acp-command.ts#L48-L130)
- [acp.js:30-170](file://packages/code-acp/acp.js#L30-L170)
- [main.ts:296-316](file://packages/tui/src/cli/main.ts#L296-L316)

### 事件消息与结束语义

ACP 宿主与 Editor Host 之间通过 SDK 定义的会话消息交换。本仓库中与事件校验相关的最小规范位于 code-sdk 的协议解析层，例如：

- 每行必须是 JSON。
- 事件包含 `schemaVersion`。
- 事件至少包含 `type` 与 `sessionId`。
- 特殊事件如 `item.` 类型与 `exec.completed` 拥有更严格的字段校验。

```mermaid
flowchart TD
    Line["一行输出"] --> TryParse{"能否解析为 JSON？"}
    TryParse -->|"否"| ErrorLine["报告无效输出"]
    TryParse -->|"是"| CheckObject{"是否为对象？"}
    CheckObject -->|"否"| InvalidObject["报告非对象事件"]
    CheckObject -->|"是"| CheckSchema{"schemaVersion 是否受支持？"}
    CheckSchema -->|"否"| VersionError["报告协议版本不匹配"]
    CheckSchema -->|"是"| CheckFields{"是否包含 type 与 sessionId？"}
    CheckFields -->|"否"| MissingField["报告缺少必需字段"]
    CheckFields -->|"是"| HandleType{"是否是已知事件类型？"}
    HandleType -->|"是"| ValidatePayload["按类型校验 item 或 result"]
    HandleType -->|"否"| PassThrough["透传未知事件类型"]
    ValidatePayload --> End["返回事件"]
    PassThrough --> End
```

**图表来源**
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

关于关闭语义，`runTuiAcpCommand` 与 `stdio.ts` 共同承担责任：

1. 进程收到 `SIGINT`、`SIGTERM`、`SIGHUP` 时创建中止信号。
2. `stdio.ts` 监听 AbortSignal 并在关闭时把原因传递给连接。
3. 无论 Runtime 是否已开始初始化，finally 块都会取消信号处理器并尝试等待区域切换 Promise。
4. 若存在有效 runtime，则在 finally 中关闭它，避免长时间驻留的资源。

`mcode exec` 的终止语义则不同：它围绕单次 invocation 生命周期，信号会取消当前stdin读取与执行；异常会被包装为 `TuiExecError`，并写入 stderr、设置进程退出码后结束。

**章节来源**
- [run-acp-command.ts:85-190](file://packages/tui/src/cli/run-acp-command.ts#L85-L190)
- [stdio.ts:18-37](file://packages/tui/src/acp/stdio.ts#L18-L37)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [run-exec-command.ts:37-120](file://packages/tui/src/cli/run-exec-command.ts#L37-L120)

### 与 mcode exec、mcode 的边界

| 维度 | `mcode acp` | `mcode exec` | `mcode` |
|---|---|---|---|
| 通信通道 | 标准输入输出 + ACP ndjson 消息 | 命令行参数、stdin 与 stdout 文本事件 | 多种命令，含 login、update、provider、plugin、telemetry、mcp 等 |
| 会话形态 | 长期存在的线程、Turn 流、可扩展会话能力 | 一次性任务 | 交互或批量命令 |
| surface | `acp` | `headless` | 由各 CLI 子命令决定 |
| 权限作用域 | 固定为进程级，不会因 Desktop 或其他 Runtime 改变 | 通过 `permission` 映射到自动、绕过或关闭 | 由具体命令解析 |
| 上下文模式 | 由 ACP 客户端控制会话状态 | 通过 `context-mode` 控制 | 由各命令合约决定 |
| 工作树管理 | 默认使用进程当前工作目录或由宿主明确设置 | 使用 `--cwd` 指定的工作目录 | 视命令而定 |
| 超时与最大步数 | 通过 ACP Turn 控制 | 通过 `timeout-ms`、`max-steps` | 视命令而定 |
| 认证入口 | ACP auth 方法或环境变量 | 可由会话配置与 profile 决定 | `login`、`logout` 等命令 |
| 返回值 | 流式 Turn 结果与事件 | 标准化 exitCode 与 stderr | 视命令契约 |

`mcode exec` 适合脚本化一次性任务；ACP 适合编辑器内长生命周期、允许中间暂停询问并随时继续的多轮 Agent 工作。

**章节来源**
- [run-acp-command.ts:60-100](file://packages/tui/src/cli/run-acp-command.ts#L60-L100)
- [contract.ts:150-230](file://packages/tui/src/cli/contract.ts#L150-L230)
- [run-exec-command.ts:37-120](file://packages/tui/src/cli/run-exec-command.ts#L37-L120)
- [main.ts:296-368](file://packages/tui/src/cli/main.ts#L296-L368)

### mcode-tools 租约、OAuth 状态与会话数据

mcode-tools 在 ACP 场景中处于辅助工具层。它通过 Broker 租赁协议完成短期凭据协商，再通过短命子进程执行工具命令。

关键一致性约束如下：

| 关注点 | 行为 |
|---|---|
| Broker 端点 | 由 `allocateBrokerEndpoint` 决定。管道长度受限的系统可能切换到 `~/.minimax/run` 下的私有实例 |
| 能力文件 | 每个 Broker 实例携带独立的 capability file，仅对该目录内的客户端可见 |
| 会话数据目录 | 由父进程显式注入 `MCODE_CONFIG_DIR`，避免子进程继承主进程的真实账户目录 |
| OAuth 状态 | 子进程删除原始 `MCODE_*` OAuth 键后重新设置，使其只能走 `shared-broker` 协商 |
| 区域一致性 | 只接受 `cn` 与 `en`；非法值直接抛出，阻止混用中国大陆与 Global 凭据 |
| 隔离性 | 当 dataDir 可能被其他 Host 共享时，需要启用 Broker 实例隔离 |
| 清理 | `startMcodeToolsHostIntegration` 与 returned `ActiveMcodeToolsHostIntegration.dispose` 均会在成功、失败与回收路径中清理 launcher 与 Broker |

```mermaid
flowchart TD
    HostStart["启动 mcode-tools 集成"] --> Validate["验证资源清单与构建环境"]
    Validate --> Broker["分配并启动 OAuth 租约 Broker"]
    Broker --> Launcher["安装启动器并写入 broker 端点、能力文件和配置目录"]
    Launcher --> ChildProc["生成短命子进程环境"]
    ChildProc --> CleanKey["删除可能泄露的主机 OAuth 环境变量"]
    CleanKey --> SetSharedBroker["设置为 shared-broker 模式"]
    SetSharedBroker --> RunTool["执行工具命令"]
    RunTool --> Dispose["移除启动器并释放 Broker"]
    Broker -.-> Isolate["dataDir 共享时启用私有实例"]
```

**图表来源**
- [integration.ts:1-147](file://packages/mcode-tools-host/src/integration.ts#L1-L147)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [mcode-tools-environment.ts:38-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L38-L142)

**章节来源**
- [integration.ts:1-147](file://packages/mcode-tools-host/src/integration.ts#L1-L147)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [mcode-tools-environment.ts:1-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L1-L142)

### 编辑器宿主的最小用法

从 `@agentclientprotocol/sdk` 建立的典型 Host 流程应为：

1. 通过 SDK 提供的 Agent 构造函数建立连接。
2. 等待 `initialize` 完成后再调用 `listThreads`。
3. 首次使用时通过 `startTurn` 建立线程和 Turn；已有线程可通过 `turn` 提交消息。
4. 订阅 agent message、Turn update、会话更新及扩展通知。
5. 遇到 `permission` 或 `question-required` 等用户决策回调时，收集必要信息并写回 SDK。
6. 会话结束后关闭连接，让 `tui` 侧完成 finally 清理。

在 ACP 宿主侧，这些能力由 `createTuiAcpAgent` 注册的 ACP 方法与交互管线承担；Host 不应假设任意字符串 RPC 都能工作，而应以 SDK 公开能力为准。

```mermaid
flowchart LR
    Init["SDK 初始化"] --> Connect["建立 ACP 连接"]
    Connect --> ListThreads["listThreads"]
    ListThreads --> DecideThread{"是否存在目标线程？"}
    DecideThread -->|"否"| StartTurn["startTurn 创建新线程"]
    DecideThread -->|"是"| UseTurn["使用现有线程调用 turn"]
    StartTurn --> Subscribe["订阅 agent message 与 Turn 更新"]
    UseTurn --> Subscribe
    Subscribe --> PermissionCheck{"是否需要权限或用户问答？"}
    PermissionCheck -->|"是"| ProvideAnswer["回写 permission/question-required 结果"]
    PermissionCheck -->|"否"| ContinueFlow["继续 Turn 流水线"]
    ProvideAnswer --> ContinueFlow
    ContinueFlow --> Close["关闭 ACP 连接"]
```

[无需来源：本节描述 SDK 层通用用法，不展示仓库内具体类体实现]

## 依赖关系分析

`mcode acp` 的外部依赖主要集中在两个方向：编辑器端的 ACP SDK 实现，以及运行时本地的 `tui`。

```mermaid
graph LR
    Editor["编辑器或自动化 Host"] --> Sdk["@agentclientprotocol/sdk"]
    Sdk --> CodeAcp["acp.js"]
    CodeAcp --> Mcode["mcode CLI"]
    Mcode --> TuiMain["tui CLI main.ts"]
    TuiMain --> RunAcp["runTuiAcpCommand"]
    RunAcp --> Stdio["acp/stdio.ts"]
    Stdio --> Acg["acp/agent.ts"]
    Acg --> Runtime["本地运行时与运行时适配器"]
    TuiMain --> McodeTools["mcode-tools-entry.ts"]
    McodeTools --> Env["mcode-tools-environment.ts"]
    Env --> Broker["mcode-tools OAuth 租约 Broker"]
```

**图表来源**
- [main.ts:296-316](file://packages/tui/src/cli/main.ts#L296-L316)
- [run-acp-command.ts:48-180](file://packages/tui/src/cli/run-acp-command.ts#L48-L180)
- [acp.js:1-120](file://packages/code-acp/acp.js#L1-L120)
- [mcode-tools-entry.ts:1-6](file://packages/tui/src/cli/mcode-tools-entry.ts#L1-L6)
- [mcode-tools-environment.ts:1-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L1-L142)

耦合特征：

- `runTuiAcpCommand` 通过依赖注入抽象进程、数据目录、Runtime 生命周期与 stdio 服务，有利于单元测试与嵌入式集成。
- `acp.js` 解耦了 Node 环境选择、包发现与 `cmd.exe` 调用细节，减少调用方维护成本。
- ACP 协议本身委托给 `@agentclientprotocol/sdk`，因此版本不匹配的问题首先体现在 SDK 与 Host 实现之间的交互层。
- mcode-tools 与主进程只在启动阶段通过环境变量绑定，运行期仅通过 Broker 端点与能力文件协商凭据。

**章节来源**
- [run-acp-command.ts:1-180](file://packages/tui/src/cli/run-acp-command.ts#L1-L180)
- [acp.js:1-170](file://packages/code-acp/acp.js#L1-L170)
- [mcode-tools-environment.ts:38-142](file://packages/tui/src/cli/mcode-tools-environment.ts#L38-L142)

## 性能考虑

ACP 模式应避免以下低效模式：

1. **冷启动阻塞初始化**。`runTuiAcpCommand` 已为 ACP 预留后台异步初始化，使 initialize 不必长时间等待 SQLite 或 Runtime 构造。Host 层应避免反复重建 `MCode` 实例；[mcode.ts](file://packages/code-sdk/src/mcode.ts) 中 SDK 自身也是为一次实例解析 CLI，但 ACP Host 通常使用 `@agentclientprotocol/sdk` 的直接连接方式。
2. **并发区域切换**。区域切换通过 `pendingRegionSwitch` 串行化，重复 `authenticate` 不会并行重启运行时报错。
3. **频繁重建连接**。每个 ACP 连接应尽量承载一个或多个会话 Turn；频繁重连会增加认证、会话重建和 Broker 协商开销。
4. **长会话中的大对象累积**。ACP 消息通过标准 I/O 流式传递，大量聚合响应应在 Host 层限制内存上限并尽快消费。
5. **mcode-tools 重复启动**。Broker 生命周期由集成层统一管理，重复启动前应重用已有的 launcher 与 endpoint，除非会话、region、平台或数据目录发生变化。

[无需来源：本节为通用性能建议]

## 故障排查指南

| 现象 | 可能原因 | 排查位置与处理方式 |
|---|---|---|
| ACP 启动时报端口占用 | 通常不是 `mcode acp` 的报错位置 | `mcode acp` 使用标准输入输出，而非 TCP 监听；请确认编辑器并未同时启动多个 `mcode acp` 子进程或重复绑定同一终端设备；若使用的是 provider 或 mcp 命令，请单独排查那些命令绑定的端口 |
| host 绑定失败 | ACP 不监听 TCP host；失败通常表示子进程 stdin/stdout/stderr 不可用 | 检查 Host 是否正确设置标准输入输出；确认 `acp.js` 生成的 shell 调用未截断流；Windows 下确认 cmd 参数转义未破坏 `mcode` 入口 |
| ACP SDK 版本不匹配 | SDK 与 `mcode` 包版本不一致 | 检查 `MCODE_ACP_TARGET_VERSION`、`MCODE_ACP_EXACT_VERSION`、`MCODE_ACP_NODE_ABI`；确认 `acp.js` 的版本比较结果与预期一致；code-sdk 的 event schemaVersion 不匹配时会抛出明确版本错误 |
| mcode-tools 无法启动 | 环境变量缺失、路径无效、Broker 端点不可见、OAuth 能力文件不可读 | 检查 `__MAVIS_MCODE_TOOLS_*` 是否完整；确认 `MCODE_AUTH_PROVIDER=shared-broker`、`MCODE_AUTH_BROKER_ENDPOINT`、`MCODE_AUTH_BROKER_CAPABILITY_FILE`、`MCODE_CONFIG_DIR`、`MCODE_REGION`；Windows 上检查管道长度与 socket 能力目录长度；查看 [broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57) 抛出的 home 目录过长错误 |
| 凭据刷新失败 | Broker 会话失效、capability 文件过期、区域切换后缓存未重置 | 检查 `startMcodeToolsHostIntegration` 是否重新创建 Broker；确认 session 变化后调用 `dispose`；查看集成层在失败路径是否同时清理 launcher 与 Broker |
| 认证方法区域不一致 | 进程初始环境与 ACP 认证方法默认区域冲突 | ACP 认证方法明确声明 `cn` 或 `global`；API Key 方法也有独立区域标识。确保 Host 显式选择合适的认证方法，不要把 Global 偏好带入中国大陆账号流程 |
| 控制台输出串流 | ACP 与控制台输出竞争 stdin/stdout | `runTuiAcpCommand` 已将 console 重定向到 stderr；Host 不应再次劫持标准输入输出 |
| 会话未正常退出 | 连接未关闭，或者 Runtime 正在等待 Turn settle | 确保 SDK 连接被关闭；调用方关闭时应传递合理的 AbortSignal，让 finally 能够等待 `pendingRegionSwitch` 并关闭 Runtime |

**章节来源**
- [acp.js:60-170](file://packages/code-acp/acp.js#L60-L170)
- [run-acp-command.ts:100-190](file://packages/tui/src/cli/run-acp-command.ts#L100-L190)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [broker-endpoint.ts:25-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L25-L57)
- [integration.ts:80-147](file://packages/mcode-tools-host/src/integration.ts#L80-L147)

## 结论

`mcode acp` 把 tui 进程封装为 ACP 宿主，其价值在于：Host 可以用统一的 Agent Client Protocol 接入完整的对话、会话、Turn、工具和权限流程，而不必直接了解 TUI 的内部 API。`acp.js` 负责保证 Node ABI、包查找、版本兼容性与 Windows shell 的正确调用；`runTuiAcpCommand` 负责会话生命周期、认证方法、区域切换与连接清理；`stdio.ts` 与 `agent.ts` 把 ACP 消息转换为运行时会话。

mcode-tools 在此模式中不是主会话控制器，而是一个借助共享 Broker 的短命工具子系统：它与主进程保持环境变量绑定，但在子进程启动时主动消除可能泄漏的 OAuth 主环境变量，并通过 `shared-broker` 协商凭据。这种设计降低了重复持有令牌的风险，但也要求 Host 正确处理 Broker 实例隔离、launcher 清理和会话数据目录隔离。

在实际集成时，应优先以 `@agentclientprotocol/sdk` 作为唯一契约入口，避免猜测 ACP 内部 RPC 名称；使用 `listThreads`、`turn`、`startTurn` 等 SDK 方法，订阅 agent 事件并处理权限与问答回调；最终通过关闭连接触发 ACP 宿主的 finally 清理链路。

[无需来源：本节为总结性说明]