# ACP 通道与 acp.js 启动入口

<cite>
**本文引用的文件**
- [packages/code-acp/acp.js](file://packages/code-acp/acp.js)
- [packages/code-acp/package.json](file://packages/code-acp/package.json)
- [packages/code-acp/README.md](file://packages/code-acp/README.md)
</cite>

## 目录

1. [文档目标与阅读方式](#文档目标与阅读方式)
2. [项目结构定位](#项目结构定位)
3. [核心组件职责](#核心组件职责)
4. [系统架构总览](#系统架构总览)
5. [环境变量与二进制解析规则](#环境变量与二进制解析规则)
6. [能力清单端点与通知](#能力清单端点与通知)
7. [冷启动、缓存与 npm registry 集成](#冷启动缓存与-npm-registry-集成)
8. [Windows 命令行转义差异](#windows-命令行转义差异)
9. [编辑器端到端调用流程](#编辑器端到端调用流程)
10. [依赖关系分析](#依赖关系分析)
11. [性能与超时特征](#性能与超时特征)
12. [常见问题与排查方法](#常见问题与排查方法)
13. [结论](#结论)

## 文档目标与阅读方式

`packages/code-acp/acp.js` 是 `@minimax-ai/code-acp` 包的零依赖启动脚本，也是 MiniMax Code 作为 Agent Client Protocol 宿主进程的实际入口。它承担以下关键职责：

- 在不向宿主注入第三方 JavaScript 依赖的情况下，找到或安装可兼容的 `mcode` 命令行工具。
- 在 mcode 尚未就绪时立即响应 ACP 的 `initialize`，避免客户端因冷启动 bootstrap 而超时。
- 在本地缓存、相邻模块、官方安装器和系统 PATH 中解析已安装的 `@minimax-ai/code`。
- 根据 Node ABI、包版本和精确匹配模式决定哪些已有安装可以直接复用。
- 通过标准输入输出建立 ACP channel，并在 `initialize` 成功后将后续通信透明桥接到子进程。
- 暴露 `session/activate`、`mcode/session/goal/*`、`mcode/session/delegation/*` 等扩展能力。
- 在 Windows 上处理 `cmd.exe` 参数转义及 `/d /s /c` 约束。

阅读本节前建议先理解整体执行顺序：主函数选择“直接转发本地 mcode”“ACP 引导桥接”或“安装后运行非 acp 命令”。随后再逐步查看环境解析、npm 缓存、初始化请求处理和 Windows 命令行逻辑。

[本节不直接分析具体代码行]

## 项目结构定位

`@minimax-ai/code-acp` 以最小形式发布：只包含入口脚本和元数据。其 package.json 声明了 `code-acp` 二进制指向 `acp.js`，并通过 `engines` 限制仅支持受支持的 Node 运行时版本。该包本身没有运行时依赖，因此可以被任意 Node 宿主、测试、脚手架或其他代理客户端以零额外成本引入。

```mermaid
graph TB
    Host["编辑器或外部 ACP 客户端"] --> AcpJs["ACP 启动脚本<br/>packages/code-acp/acp.js"]
    AcpJs --> LocalMcode["本地可复用 mcode"]
    AcpJs --> CacheDir["隔离缓存目录<br/>~/.minimax-code/acp-releases"]
    AcpJs --> NpmRegistry["npm registry"]
    LocalMcode --> McodeProcess["mcode 子进程"]
    NpmRegistry --> CacheDir
    CacheDir --> McodeProcess
```

**图示来源**
- [packages/code-acp/acp.js:1-50](file://packages/code-acp/acp.js#L1-L50)
- [packages/code-acp/acp.js:220-330](file://packages/code-acp/acp.js#L220-L330)
- [packages/code-acp/acp.js:450-560](file://packages/code-acp/acp.js#L450-L560)
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)

**节来源**
- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)

## 核心组件职责

| 名称 | 主要职责 |
|---|---|
| 能力清单常量 | 定义 `BOOTSTRAP_AUTH_METHODS`、`BASE_EXTENSION_METHODS`、`GOAL_EXTENSION_METHODS` 和 `BASE_EXTENSION_NOTIFICATIONS`。 |
| 环境变量读取器 | 解析 `MCODE_ACP_PACKAGE_NAME`、`MCODE_ACP_TARGET_VERSION`、`MCODE_ACP_EXACT_VERSION`、`MCODE_ACP_NODE_ABI`、`MCODE_ACP_CACHE_DIR` 等。 |
| 本地 mcode 解析器 | 按隔离缓存、相邻依赖、官方安装器、PATH 的顺序查找已安装且 ABI 与版本兼容的 `mcode`。 |
| 冷启动引导器 | 使用 npm 把包安装到 `~/.minimax-code/acp-releases`，并写出 `ready.json`。 |
| ACP 会话桥接器 | 立即回复 `initialize`，收集后续请求，待真实 mcode 就绪后再转发。 |
| Windows 命令行工具 | 实现 `buildSpawnInvocation`、`quoteWindowsCmdArg`、`escapeWindowsCmdCommand`，确保 `cmd.exe` 参数不被截断或错误解释。 |
| 生命周期管理 | 向 SIGINT、SIGTERM、SIGHUP 传播信号，等待 stdout 排空，避免输出被丢弃。 |

**节来源**
- [packages/code-acp/acp.js:25-120](file://packages/code-acp/acp.js#L25-L120)
- [packages/code-acp/acp.js:200-350](file://packages/code-acp/acp.js#L200-L350)
- [packages/code-acp/acp.js:620-780](file://packages/code-acp/acp.js#L620-L780)
- [packages/code-acp/acp.js:780-981](file://packages/code-acp/acp.js#L780-L981)

## 系统架构总览

ACP 启动过程分为三层：

1. **宿主层**：编辑器或外部 ACP 客户端通过 stdio 启动 `code-acp`。
2. **适配层**：`acp.js` 负责版本与 ABI 匹配、缓存管理、npm 引导和请求缓冲。
3. **运行时层**：真正的 `mcode` 或 `mcode acp` 会话进程处理 ACP session、goal 和 delegation 能力。

```mermaid
sequenceDiagram
    participant Editor as "编辑器宿主"
    participant Acp as "acp.js"
    participant Npm as "npm 或 bundled npm"
    participant Cache as "acp-releases 缓存"
    participant Mcode as "mcode 子进程"

    Editor->>Acp: 启动 code-acp acp
    Acp->>Cache: 查询已就绪释放包
    alt 存在兼容二进制
        Acp-->>Editor: 直接转发 mcode stdio
    else 未找到或需要引导
        Acp-->>Editor: 立即响应 initialize
        Acp->>Npm: 安装到临时目录
        Npm->>Cache: 移动到 acp-releases 并写出 ready.json
        Acp->>Mcode: 发送内部 initialize 请求
        Mcode-->>Acp: 返回初始化结果
        Acp-->>Editor: 转发完整 ACP 通信
    end
```

**图示来源**
- [packages/code-acp/acp.js:830-945](file://packages/code-acp/acp.js#L830-L945)
- [packages/code-acp/acp.js:561-660](file://packages/code-acp/acp.js#L561-L660)
- [packages/code-acp/acp.js:60-110](file://packages/code-acp/acp.js#L60-L110)

**节来源**
- [packages/code-acp/acp.js:830-981](file://packages/code-acp/acp.js#L830-L981)

## 环境变量与二进制解析规则

### 关键环境变量

| 变量名 | 默认行为 | 影响范围 |
|---|---|---|
| `MCODE_ACP_PACKAGE_NAME` | `@minimax-ai/code` | 指定要解析或引导的目标包名。 |
| `MCODE_ACP_TARGET_VERSION` | 当前包 `version` | 用于 ABI 与版本兼容性判断，以及 npm 安装目标。 |
| `MCODE_ACP_EXACT_VERSION` | 未启用精确匹配 | 设为 `1` 时要求主版本、次版本和修订号完全一致。 |
| `MCODE_ACP_NODE_ABI` | `process.versions.modules` | 决定 `acp-releases` 缓存目录名称。 |
| `MCODE_ACP_CACHE_DIR` | `~/.minimax-code/acp-releases` | 隔离缓存根目录。 |
| `MCODE_ACP_SKIP_LOCAL_MCODE` | 未设置 | 设为 `1` 可跳过官方安装器和 PATH 中的 mcode，仅使用缓存。 |
| `MCODE_ACP_LOCK_STALE_MS` | `30 * 60 * 1000` | 锁定目录被视为过期的时间。 |
| `MCODE_ACP_LOCK_TIMEOUT_MS` | 同上 | 等待并发 bootstrap 锁的最长时间。 |
| `MCODE_ACP_NPM_REGISTRY` | `https://registry.npmjs.org/` | 引导下载时的 npm registry。 |
| `MCODE_ACP_NPM_BIN` | 自动发现 | 显式指定 npm 可执行文件。 |
| `MCODE_ACP_USER_NPMRC` | 用户根目录下 `.npmrc` | 仅复制允许项生成隔离配置。 |
| `MCODE_PROVIDER_API_KEY` | 未设置 | 用作 API key 认证的环境变量。 |
| `MINIMAX_DATA_DIR` | 用户根目录下的 `.minimax` | 读取是否启用 thread goal。 |
| `MCODE_INSTALL_DIR` | 用户根目录下的 `.minimax-code` | 查找官方安装器布局。 |

### 二进制解析顺序

```mermaid
flowchart TD
    Start["开始解析 mcode"] --> Cache["检查隔离缓存 ready.json"]
    Cache --> Adjacent["检查相邻 node_modules 包版本"]
    Adjacent --> Official["检查官方安装器 current 指针"]
    Official --> PathCheck["遍历 PATH 查找 mcode"]
    PathCheck --> SpawnTest["以 --version 探测版本兼容性"]
    SpawnTest --> Match{"ABI 与版本兼容？"}
    Match -->|"否"| NotFound["返回 null，触发引导流程"]
    Match -->|"是"| Return["返回已绑定节点的二进制或入口"]
```

**图示来源**
- [packages/code-acp/acp.js:220-350](file://packages/code-acp/acp.js#L220-L350)
- [packages/code-acp/acp.js:350-420](file://packages/code-acp/acp.js#L350-L420)
- [packages/code-acp/acp.js:420-500](file://packages/code-acp/acp.js#L420-L500)

#### ABI 与版本兼容规则

版本解析使用简化语义化规则，允许带后缀的形式，但主、次、修订三个数字必须有效。若 `MCODE_ACP_TARGET_VERSION` 为 `0.0.0-dev`，则只要本地包存在可解析的版本即可视为可用。启用精确匹配后，要求三个版本号完全相同；否则按从高到低逐位比较，找到首个大于所需版本的位即认为兼容。

Node ABI 不参与本地路径扫描的严格筛选，但会影响隔离缓存的键值。这意味着不同 Node ABI 的安装彼此隔离，避免同一 Node 版本下的 ABI 差异导致二次编译失败。

**节来源**
- [packages/code-acp/acp.js:150-210](file://packages/code-acp/acp.js#L150-L210)
- [packages/code-acp/acp.js:220-350](file://packages/code-acp/acp.js#L220-L350)

## 能力清单端点与通知

ACP 初始化响应通过 `buildBootstrapInitializeResponse` 构建。它会区分 Goal 功能是否启用，从而动态调整方法和通知集合。如果启用了线程目标，则把 goal 扩展方法插入基扩展方法列表中间，并追加 `mcode/session/goal_update` 通知。

### 基础扩展方法

| 端点 | 用途 |
|---|---|
| `session/activate` | 激活编辑器发起的基础会话。 |
| `mcode/session/activate` | MiniMax Code 专用会话激活路径。 |
| `mcode/session/steer` | 会话级引导控制。 |
| `mcode/session/queue/list` | 查询会话任务队列。 |
| `mcode/session/queue/enqueue` | 入队任务。 |
| `mcode/session/queue/update` | 更新队列任务。 |
| `mcode/session/queue/delete` | 删除队列任务。 |
| `mcode/session/queue/steer` | 控制任务队列调度。 |
| `mcode/session/delegation/get` | 获取委派会话信息。 |
| `mcode/session/delegation/stop` | 停止委派。 |
| `mcode/session/delegation/message` | 向委派会话发送消息。 |
| `mcode/session/delegation/transcript` | 拉取委派会话转录。 |

### Goal 扩展方法

| 端点 | 用途 |
|---|---|
| `mcode/session/goal/get` | 读取线程目标状态。 |
| `mcode/session/goal/create` | 创建线程目标。 |
| `mcode/session/goal/patch` | 部分更新线程目标。 |
| `mcode/session/goal/clear` | 清空线程目标。 |

### 通知

| 通知名 | 含义 |
|---|---|
| `mcode/session/current_session_update` | 当前会话状态变更。 |
| `mcode/session/queue_update` | 队列状态变更。 |
| `mcode/session/delegation_update` | 委派会话状态变更。 |
| `mcode/session/goal_update` | 线程目标变更，仅在启用 Goal 时提供。 |

初始化结果还包含协议版本、agent 名称、显示标题、版本、mcp HTTP/SSE 能力、prompt 图像能力、会话操作能力列表，以及 `_meta.minimax-code/extensions` 中的扩展方法与通知数组。

```mermaid
classDiagram
    class BootstrapInit {
        +protocolVersion
        +agentCapabilities
        +authMethods
        +agentInfo
        +extensionsMethods
        +extensionsNotifications
    }
    class BaseExtension {
        +sessionActivate
        +mcodeSessionMethods
        +queueMethods
        +delegationMethods
    }
    class GoalExtension {
        +goalGet
        +goalCreate
        +goalPatch
        +goalClear
    }
    class Notification {
        +currentSessionUpdate
        +queueUpdate
        +delegationUpdate
        +goalUpdate
    }
    BaseExtension --> BaseExtension : "组成方法集合"
    GoalExtension --> BaseExtension : "条件插入"
    Notification --> BootstrapInit : "写入 _meta.extensions.notifications"
    BootstrapInit --> BaseExtension : "包含"
    BootstrapInit --> GoalExtension : "条件包含"
```

**图示来源**
- [packages/code-acp/acp.js:40-90](file://packages/code-acp/acp.js#L40-L90)
- [packages/code-acp/acp.js:620-720](file://packages/code-acp/acp.js#L620-L720)

**节来源**
- [packages/code-acp/acp.js:40-100](file://packages/code-acp/acp.js#L40-L100)
- [packages/code-acp/acp.js:620-720](file://packages/code-acp/acp.js#L620-L720)

## 冷启动、缓存与 npm registry 集成

冷启动的核心设计是在 bootstrap 期间不阻塞 ACP `initialize`。当 `acp.js` 收到 `method` 为 `initialize` 的请求后，会立即返回引导初始化响应，并把剩余请求和已到达但未解析的行缓冲起来。此时异步的 npm 安装仍在进行。

### 隔离缓存布局

默认缓存根目录为 `~/.minimax-code/acp-releases`。每个包会在其中维护一个由包名、版本和 ABI 构成的目录。完成安装后，脚本先写入临时目录的 `ready.json`，内容记录包名、版本、node ABI 和创建时间，再原子式替换最终目录。这种 staging-then-rename 的方式能降低多进程同时访问半成品缓存的风险。

### 并发锁机制

并发场景可能来自多个编辑器窗口、终端实例或后台任务同时触发首次安装。脚本使用锁目录加 `owner.json` 记录 PID 与启动时间。若现有进程不存在或超过过期时间，新进程可回收锁；若等待超时，则抛出等待bootstrap锁超时的错误。

### 允许的 npm 配置

为避免污染宿主进程环境，npm 子进程的 environment 会被清理为干净副本：

- 默认继承原进程环境变量。
- 过滤除白名单外的 `npm_config_*` 变量。
- 用户 `.npmrc` 只保留 `proxy`、`https-proxy`、`http-proxy`、`noproxy`、`no-proxy`。
- 仅将白名单内的 npm 配置项写入隔离的 `.npmrc-isolated`。
- npm 执行目录优先使用当前 Node 的可执行文件目录，使原生依赖可使用对应 Node ABI。

### 安装参数约束

引导安装不使用保存、package lock、审计、fund 报告，并打开可选依赖安装。这样既加快首次安装速度，也提高在受限网络或离线环境中恢复可用缓存的概率。

```mermaid
flowchart TD
    ReadInit["解析 stdin JSON 行"] --> IsInit{"是 initialize 请求？"}
    IsInit -->|"是"| Answer["立即返回引导初始化响应"]
    IsInit -->|"否"| Buffer["缓冲请求和 request id"]
    Answer --> Bootstrap["异步执行 bootstrap"]
    Buffer --> Bootstrap
    Bootstrap --> CacheReady{"缓存 ready.json 是否存在？"}
    CacheReady -->|"是"| UseCache["直接使用缓存"]
    CacheReady -->|"否"| Install["创建临时目录并执行 npm install"]
    Install --> ReadyFile["写入 ready.json"]
    ReadyFile --> Move["移动为最终缓存目录"]
    UseChild["启动 mcode 子进程"] --> ReplyBuffered["返回已缓冲的请求"]
```

**图示来源**
- [packages/code-acp/acp.js:560-660](file://packages/code-acp/acp.js#L560-L660)
- [packages/code-acp/acp.js:830-945](file://packages/code-acp/acp.js#L830-L945)

**节来源**
- [packages/code-acp/acp.js:330-470](file://packages/code-acp/acp.js#L330-L470)
- [packages/code-acp/acp.js:560-660](file://packages/code-acp/acp.js#L560-L660)
- [packages/code-acp/acp.js:830-945](file://packages/code-acp/acp.js#L830-L945)

## Windows 命令行转义差异

Windows 上命令执行通常通过 `cmd.exe /d /s /c` 完成。`/d` 关闭注册表中的 autoRun，`/s` 对 `/c` 后的字符串进行一次特殊分隔解析，`/c` 表示执行后退出。这些参数要求传入的命令整体放在双引号内，并以独立参数字符串传递。

### `escapeWindowsCmdCommand`

该方法先把 `()`、`]`、`[`、`%`、`!`、`^`、`"`、`` ` ``、`<`、`>`、`&`、`|`、`;`、`,`、空格、`*`、`?` 等字符前插入脱字符，避免它们在 `cmd.exe` 中被解释为管道、重定向、子命令或通配符。

### `quoteWindowsCmdArg`

该方法遵循 cross-spawn 风格的 `cmd.exe` 转义：

1. 先处理引号前方反斜杠数量的翻倍转义。
2. 处理参数末尾的反斜杠数量翻倍，防止反斜杠转义后面的引号。
3. 将整个参数用双引号包裹。
4. 再用 cmd meta 字符正则重新插入脱字符。
5. 当参数是 Node 模块的 `.bin` 包装器命令时，再次对 meta 字符做第二次转义。

第二次转义的原因在于 `.bin\.cmd` 包装器会再次参与 `cmd.exe` 解析，因此需要更严格的脱字符处理。若 `doubleEscapeMetaChars` 为 false，则只做一次转义。

### `buildSpawnInvocation`

该方法识别三种场景：

- Windows 上命令匹配 `.cmd` 或 `.bat`，则封装为 `{ command: ComSpec, args: ['/d', '/s', '/c', '"commandLine"' ], options: { windowsVerbatimArguments: true, windowsHide: true } }`。
- Node 模块 `.bin/*.cmd` 时，对所有参数开启双重 meta 字符转义。
- 非批处理命令直接返回原命令、参数和 `{ windowsHide: true }`。

```mermaid
flowchart TD
    Start["buildSpawnInvocation(command, cmdArgs)"] --> IsWin{"是否为 win32 平台？"}
    IsWin -->|"否"| Direct["返回原始命令和参数"]
    IsWin -->|"是"| IsBat{"命令是否为 .cmd 或 .bat？"}
    IsBat -->|"否"| Direct
    IsBat -->|"是"| JoinLine["拼接转义后的命令与参数"]
    JoinLine --> BinCheck{"是否是 .bin/*.cmd 包装器？"}
    BinCheck -->|"是"| DoubleEscape["参数做第二次 meta 字符转义"]
    BinCheck -->|"否"| SingleEscape["参数做一次 meta 字符转义"]
    DoubleEscape --> CmdSpec["返回 ComSpec /d /s /c 包装"]
    SingleEscape --> CmdSpec
```

**图示来源**
- [packages/code-acp/acp.js:110-160](file://packages/code-acp/acp.js#L110-L160)
- [packages/code-acp/acp.js:150-170](file://packages/code-acp/acp.js#L150-L170)

### 已知行为约束

- 参数中含中文、双字节字符或长路径时，仍应保证 Node 子进程能正确传递，而不是依赖 shell 自行分割。
- 命令中含有 `%`、`!`、`^`、`&`、`|`、`;`、`,`、空格以外的元字符可能被额外转义，这对正常 CLI 参数通常是安全行为，但对极端 shell 脚本拼接场景应保持谨慎。
- `windowsVerbatimArguments: true` 配合 `/d /s /c` 意味着 `args` 不再经过默认的分词处理；因此 `ComSpec` 的 `args` 应为固定数组，不应人为合并为含额外空格的字符串。

**节来源**
- [packages/code-acp/acp.js:110-170](file://packages/code-acp/acp.js#L110-L170)

## 编辑器端到端调用流程

下面给出编辑器宿主从启动 `acp.js` 到激活会话的端到端序列。示例采用 JSON-RPC over stdio，符合 ACP 通信模型；实际字段应以服务端与客户端 SDK 契约为准。

```mermaid
sequenceDiagram
    participant Editor as "编辑器宿主"
    participant Process as "code-acp 进程"
    participant Npm as "npm 进程"
    participant Mcode as "mcode 会话进程"

    Editor->>Process: 通过 spawn 启动 code-acp acp
    Process->>Process: 解析目标包、版本和 ABI
    Process->>Process: 读取本地已安装包
    alt 未命中
        Process->>Process: 立即写 initialize 响应
        Process->>Npm: 异步安装 @minimax-ai/code
        Npm-->>Process: 安装完成并写出 ready.json
    end
    Process->>Mcode: 桥接内部 initialize 请求
    Mcode-->>Process: 返回会话激活结果
    Process-->>Editor: 转发 activate 和后续 ACP 请求
    Editor->>Process: session/activate
    Process->>Mcode: 转发会话激活请求
    Mcode-->>Process: 返回会话上下文
    Process-->>Editor: 返回激活结果
```

### 推荐步骤

| 步骤 | 说明 |
|---|---|
| 1 | 使用 Node 运行 `packages/code-acp/acp.js` 或直接调用 `code-acp` 二进制。 |
| 2 | 通过标准输入输出建立 JSON-RPC channel。 |
| 3 | 发送 `jsonrpc: "2.0"` 的 `initialize` 请求。 |
| 4 | 若 bootstrap 尚未完成，接收引导初始化响应，继续缓冲后续请求。 |
| 5 | 等待 mcode 子进程完成初始化。 |
| 6 | 向 mcode 发起 `mcode/session/activate` 或 `session/activate`。 |
| 7 | 接收 `mcode/session/current_session_update`、队列和委派通知。 |
| 8 | 会话结束后保持进程存活以便复用，或由宿主在需要时重新引导。 |

注意：引导阶段收到的 `initialize` 响应可能不包含完整扩展能力，因为真正的方法集由子进程在真实初始化完成后决定。客户端应在收到引导响应后保持 connection，而不是在第一次成功握手后立即断开。

**节来源**
- [packages/code-acp/acp.js:620-720](file://packages/code-acp/acp.js#L620-L720)
- [packages/code-acp/acp.js:780-945](file://packages/code-acp/acp.js#L780-L945)

## 依赖关系分析

`acp.js` 只依赖 Node 内置模块：

- `child_process.spawn` 和 `spawnSync`：用于调用 mcode、npm 以及探测远程 `mcode --version`。
- `crypto.randomUUID`：为临时目录和 owner 标识提供唯一命名。
- `fs`：用于读写缓存、`ready.json`、`.npmrc-isolated`、`install.json` 和 `owner.json`。
- `module.createRequire`：查找相邻依赖包的位置。
- `os`：读取 home 目录、信号常量等。
- `path`：构造跨平台路径。
- `url.fileURLToPath`：获取入口文件绝对路径，用于识别是否重复执行自身。

```mermaid
graph LR
    Stdin["stdio JSON-RPC"] --> Acp["acp.js"]
    Acp --> Fs["fs"]
    Acp --> Child["child_process"]
    Acp --> Os["os"]
    Acp --> Path["path"]
    Acp --> Url["url"]
    Acp --> Module["module.createRequire"]
    Child --> Mcode["mcode"]
    Child --> Npm["npm"]
    Npm --> Registry["npm registry"]
    Fs --> Cache["acp-releases 缓存"]
```

**图示来源**
- [packages/code-acp/acp.js:1-35](file://packages/code-acp/acp.js#L1-L35)
- [packages/code-acp/acp.js:560-660](file://packages/code-acp/acp.js#L560-L660)

**节来源**
- [packages/code-acp/acp.js:1-35](file://packages/code-acp/acp.js#L1-L35)

## 性能与超时特征

### 冷启动开销

首次冷启动最耗时的环节是 npm 下载与原生模块编译。脚本通过以下方式降低失败风险：

- 立即回复 `initialize`，让 editor 不必等待下载。
- 使用 staging 目录加 `ready.json`，避免读取未完成安装。
- 使用并行锁减少重复安装。
- 使用 `--prefer-offline` 和 `--include=optional` 提高弱网环境成功率。
- 清理不必要的 npm 选项以减少磁盘 IO 和审计耗时。

### 锁等待超时

默认锁过期时间和等待超时都为 `30 * 60 * 1000` 毫秒，可通过 `MCODE_ACP_LOCK_STALE_MS` 和 `MCODE_ACP_LOCK_TIMEOUT_MS` 调整。超时后会抛出等待 bootstrap 锁超时的错误。

### 输出冲刷保护

子进程退出时，若还有 stdout 数据未排空，脚本最多等待约 250 毫秒，再通过回调强制退出。这可以减少日志丢失，但也意味着极端情况下退出不会瞬间完成。

### 进程存活探测

锁定目录拥有者进程若无法 `kill(pid, 0)` 成功，则视为僵尸锁并可回收。若统计文件或 JSON 不可读，也会倾向于回收并尝试重试。

**节来源**
- [packages/code-acp/acp.js:330-470](file://packages/code-acp/acp.js#L330-L470)
- [packages/code-acp/acp.js:720-780](file://packages/code-acp/acp.js#L720-L780)

## 常见问题与排查方法

| 问题 | 可能原因 | 排查步骤 |
|---|---|---|
| 初始化超时 | npm 下载慢、registry 不可达、内存不足、原生模块编译时间长 | 设置 `MCODE_ACP_NPM_REGISTRY`；确认网络可达；增加 `MCODE_ACP_LOCK_TIMEOUT_MS`；检查是否有旧 `.npmrc` 携带私有源或镜像导致失败。 |
| ABI 不匹配 | Node 版本变化导致 `process.versions.modules` 与已安装包不一致 | 设置 `MCODE_ACP_NODE_ABI`；清理 `MCODE_ACP_CACHE_DIR` 中对应版本的缓存；重新引导安装。 |
| npm registry 不可用 | 网络屏蔽、企业代理、全局 `.npmrc` 携带不允许的配置 | 使用 `MCODE_ACP_NPM_REGISTRY`；仅保留 `proxy`、`https-proxy`、`http-proxy`、`noproxy`、`no-proxy`；或通过 `MCODE_ACP_NPM_BIN` 指向可信 npm。 |
| Windows 命令字符被截断 | `cmd.exe` 未使用 `/d /s /c`，或未调用 `quoteWindowsCmdArg` / `escapeWindowsCmdCommand` | 确认通过 `buildSpawnInvocation` 构建启动参数；不要在自定义 shim 中自行拼接含 meta 字符的参数。 |
| `.bin\*.cmd` 二次解析异常 | Node 模块 bin 包装器对 meta 字符做了第二次转义 | 确保使用 `isNodeBinShim` 分支；避免手动拼出含 `%`、`^`、`&`、`|`、`;` 的路径。 |
| 缓存目录权限不足 | 用户无权写 `~/.minimax-code/acp-releases` | 切换用户或使用 `MCODE_ACP_CACHE_DIR` 指向有写权限目录；检查磁盘配额和防病毒软件拦截。 |
| 多编辑器同时引导互相冲突 | 并发启动多个 code-acp 进程 | 使用默认共享锁；或分别使用 `MCODE_ACP_CACHE_DIR` 隔离；增大 `MCODE_ACP_LOCK_TIMEOUT_MS`。 |
| 安装成功但无 `ready.json` | npm 安装了包但未产出 runnable `mcode` bin | 检查目标包版本是否正确；确认 `targetPackage` 与 `targetVersion`；查看 npm stderr。 |
| 官方安装器未被复用 | `current` 指针无效或 `install.json` 记录的原生可执行文件缺失 | 检查 `MCODE_INSTALL_DIR`；修复 `.minimax-code/current`；确认可执行文件存在于记录路径中。 |
| PATH 中的 mcode 被跳过 | `mcode --version` 失败或版本低于 `MCODE_ACP_TARGET_VERSION` | 校验 PATH；移除损坏的 mcode；升级本地 mcode 或删除不兼容版本。 |
| Goal 能力未出现 | 配置中显式禁用 `threadGoal` | 检查 `MINIMAX_DATA_DIR/config.yaml` 中 `threadGoal: false` 配置；修改后重启编辑器。 |
| 初始化后立即退出不产生会话 | stdin 提前结束且无任何缓冲区 | 这是预期退出路径之一；检查客户端是否在发送 `initialize` 后立即关闭 stdio。 |

```mermaid
flowchart TD
    Error["遇到引导或通信异常"] --> Classify{"错误类型"}
    Classify -->|"registry 失败"| Network["检查网络和 npm registry"]
    Classify -->|"ABI 不一致"| Abi["设置 MCODE_ACP_NODE_ABI 并重试"]
    Classify -->|"缓存写失败"| Dir["检查 MCODE_ACP_CACHE_DIR 权限"]
    Classify -->|"Windows 命令异常"| Cmd["使用 buildSpawnInvocation 并避免手动转义"]
    Classify -->|"初始化无输出"| Init["确认 initialize 请求已发出并保持连接"]
    Network --> Retry["调整超时并重新引导"]
    Abi --> Retry
    Dir --> Retry
    Cmd --> Retry
    Init --> Retry
```

**图示来源**
- [packages/code-acp/acp.js:330-470](file://packages/code-acp/acp.js#L330-L470)
- [packages/code-acp/acp.js:560-660](file://packages/code-acp/acp.js#L560-L660)
- [packages/code-acp/acp.js:830-945](file://packages/code-acp/acp.js#L830-L945)

**节来源**
- [packages/code-acp/acp.js:330-470](file://packages/code-acp/acp.js#L330-L470)
- [packages/code-acp/acp.js:560-660](file://packages/code-acp/acp.js#L560-L660)
- [packages/code-acp/acp.js:780-945](file://packages/code-acp/acp.js#L780-L945)

## 结论

`packages/code-acp/acp.js` 是 MiniMax Code ACP 宿主的轻量前置层。它以 Node 内置模块实现零依赖，通过隔离缓存、ABP 感知命名、版本和 ABI 兼容判断、并发锁、Windows 命令转义和请求缓冲，把本地可复用安装与冷启动 npm 引导统一到统一进程中。

对集成方而言，最重要的是：

- 把 ACP `initialize` 放入标准输入流，并持续消费输出，不要因首次握手缓慢就立即终止进程。
- 把 `MCODE_ACP_TARGET_VERSION`、`MCODE_ACP_EXACT_VERSION`、`MCODE_ACP_NODE_ABI` 和 `MCODE_ACP_CACHE_DIR` 纳入宿主环境配置。
- 将 `session/activate`、`mcode/session/activate`、goal 与 delegation 端点视为扩展能力的一部分。
- 在 Windows 上使用内置的 `buildSpawnInvocation`、`quoteWindowsCmdArg` 和 `escapeWindowsCmdCommand`，避免手工拼出易错参数。
- 将初始化失败归因于 network、registry、ABI、缓存权限或版本不匹配时，按表中策略逐项排查。

[本节不直接分析具体代码行]