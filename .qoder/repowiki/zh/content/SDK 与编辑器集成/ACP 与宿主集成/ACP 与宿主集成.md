# ACP 与宿主集成

<cite>
**本文引用的文件**
- [packages/code-acp/acp.js](file://packages/code-acp/acp.js)
- [packages/code-acp/README.md](file://packages/code-acp/README.md)
- [packages/code-acp/package.json](file://packages/code-acp/package.json)
- [packages/mcode-tools-host/src/integration.ts](file://packages/mcode-tools-host/src/integration.ts)
- [packages/mcode-tools-host/src/index.ts](file://packages/mcode-tools-host/src/index.ts)
- [packages/mcode-tools-host/src/broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts)
- [packages/mcode-tools-host/src/lease-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [packages/mcode-tools-host/src/resource.ts](file://packages/mcode-tools-host/src/resource.ts)
- [packages/mcode-tools-host/src/runtime-directory.ts](file://packages/mcode-tools-host/src/runtime-directory.ts)
- [packages/mcode-tools-host/src/contracts.ts](file://packages/mcode-tools-host/src/contracts.ts)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [端到端集成流程](#端到端集成流程)
7. [依赖关系分析](#依赖关系分析)
8. [性能考量](#性能考量)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 介绍

ACP（Agent Client Protocol）在 MiniMax Code 中承担编辑器宿主进程与 mcode-tools 宿主进程的隔离通信职责。仓库中的 `@minimax-ai/code-acp` 是一个零依赖的 ACP 启动入口，负责以当前 Node ABI 解析、缓存或冷启动 `@minimax-ai/code`；mcode-tools 侧则通过 broker endpoint 和认证租约机制管理 `accessToken`，由资源模块生成平台专属 launcher，把 broker 通道和能力令牌交给工具进程。

本文的目标是：

- 说明 `packages/code-acp/acp.js` 如何作为 mcode-tools 宿主的启动入口并暴露 ACP channel。
- 记录 broker endpoint 的路由方式以及 `lease-broker.ts` 的短命令牌申请与回收过程。
- 整理 `resource.ts`、`runtime-directory.ts` 的资源路径约定。
- 汇总 `contracts.ts` 中的协议契约。
- 给出编辑器宿主进程启动 mcode-tools host、连接 ACP channel、请求运行资源并调用工具的完整流程。
- 讨论进程隔离、凭据传递、并发限制、诊断输出及常见故障处理方案。

## 项目结构

mcode-tools 相关实现集中在 `packages/mcode-tools-host` 内，而 ACP 启动器位于 `packages/code-acp`。两者通过环境变量、文件系统能力文件和 `oauth-lease-protocol` 提供的认证租约服务器协作。

```mermaid
graph TB
    Editor["编辑器宿主进程"] --> AcpLauncher["ACP 启动器<br/>packages/code-acp/acp.js"]
    AcpLauncher --> McodeToolsHost["mcode-tools 宿主进程<br/>packages/mcode-tools-host"]
    McodeToolsHost --> BrokerServer["认证租约 Broker<br/>lease-broker.ts"]
    McodeToolsHost --> BrokerEndpoint["Broker Endpoint<br/>broker-endpoint.ts"]
    McodeToolsHost --> ResourceModule["资源与 Launcher<br/>resource.ts"]
    McodeToolsHost --> RuntimeDir["私有运行时目录<br/>runtime-directory.ts"]
    McodeToolsHost --> Contracts["协议契约<br/>contracts.ts"]
    McodeToolsHost --> OauthLease["@mavis/oauth-lease-protocol"]
    Editor --> Contracts
    McodeToolsHost --> Contracts
```

**图示来源**

- [packages/code-acp/acp.js:1-20](file://packages/code-acp/acp.js#L1-L20)
- [packages/mcode-tools-host/src/integration.ts:1-40](file://packages/mcode-tools-host/src/integration.ts#L1-L40)
- [packages/mcode-tools-host/src/lease-broker.ts:1-40](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L40)
- [packages/mcode-tools-host/src/broker-endpoint.ts:1-20](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L20)
- [packages/mcode-tools-host/src/resource.ts:1-45](file://packages/mcode-tools-host/src/resource.ts#L1-L45)
- [packages/mcode-tools-host/src/runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)
- [packages/mcode-tools-host/src/contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)

| 层级 | 主要职责 | 关键实现文件 |
|---|---|---|
| ACP 启动层 | 查找本地 `mcode`、冷启动隔离安装、回答 initialize、代理后续会话 | `acp.js` |
| 宿主集成层 | 校验资源、启动 broker、写入 launcher、释放 launcher 与 broker | `integration.ts` |
| Broker 端点层 | 选择管道或 Unix socket 路径、隔离实例目录 | `broker-endpoint.ts` |
| 租约服务层 | 维护可用 token、刷新等待、鉴权失败处理 | `lease-broker.ts` |
| 资源与 launcher 层 | 校验 manifest、验证嵌入式文件、生成系统 launcher | `resource.ts` |
| 运行时目录层 | 创建仅当前用户可访问的私有 broker 实例目录 | `runtime-directory.ts` |
| 契约层 | 定义 access token lease、鉴权状态、日志接口 | `contracts.ts` |

**本节来源**

- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)
- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)
- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)

## 核心组件

### ACP 启动器

`acp.js` 是 `@minimax-ai/code-acp` 的唯一执行入口，被包声明导出为 `code-acp` binary。它的职责不是直接实现 ACP 协议消息路由，而是保证宿主能够以兼容 Node ABI 的方式找到或引导真实 `mcode` 实现。

关键特性包括：

- 使用 `MCODE_ACP_PACKAGE_NAME`、`MCODE_ACP_TARGET_VERSION`、`MCODE_ACP_EXACT_VERSION`、`MCODE_ACP_NODE_ABI`、`MCODE_ACP_CACHE_DIR` 控制目标包名、版本匹配策略和隔离发布缓存位置。
- 优先复用已就绪的独立缓存，随后探测相邻依赖、官方安装器布局以及 `PATH` 中的 `mcode`。
- 对冷启动情况执行独占锁保护的 npm 安装，并将 `.npmrc` 中的代理键白名单化。
- 提供 Windows CMD 参数转义逻辑，避免 shell 元字符引发意外注入。
- 导出 bootstrap auth methods、基础扩展方法、goal 扩展方法和 session notification，帮助上层决定需要支持哪些 ACP 功能。

该脚本还定义了以下环境约定：

| 环境变量 | 作用 |
|---|---|
| `MCODE_ACP_PACKAGE_NAME` | 要解析的包名，默认 `@minimax-ai/code` |
| `MCODE_ACP_TARGET_VERSION` | 目标主版本，未配置时回退到本包的 `version` |
| `MCODE_ACP_EXACT_VERSION` | 设为 `1` 后按精确语义版本号匹配 |
| `MCODE_ACP_NODE_ABI` | 用于 release cache key 的 Node ABI |
| `MCODE_ACP_CACHE_DIR` | 覆盖 ACp 发布缓存根目录 |
| `MCODE_ACP_NPM_REGISTRY` | 覆盖 npm registry，默认指向公共 npm 源 |
| `MCODE_ACP_USER_NPMRC` | 覆盖允许提取的用户 `.npmrc` 路径 |
| `MCODE_ACP_LOCK_STALE_MS` | 清理卡住的引导目录的时间阈值 |
| `MCODE_ACP_LOCK_TIMEOUT_MS` | 获取引导锁的等待超时 |

**本节来源**

- [packages/code-acp/acp.js:1-95](file://packages/code-acp/acp.js#L1-L95)
- [packages/code-acp/acp.js:95-170](file://packages/code-acp/acp.js#L95-L170)
- [packages/code-acp/acp.js:170-260](file://packages/code-acp/acp.js#L170-L260)
- [packages/code-acp/acp.js:260-420](file://packages/code-acp/acp.js#L260-L420)
- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)

### mcode-tools 宿主集成入口

`packages/mcode-tools-host/src/index.ts` 对外导出协议错误、租约 broker、资源校验结果与集成 API。真正的启动函数位于 `integration.ts`，它封装了资源校验、broker 分配、launcher 安装与统一回收。

`startMcodeToolsHostIntegration` 的典型输入包括数据目录、资源目录、期望构建环境、宿主可执行文件、平台、区域、可选 Bedrock lane、App 专属 launcher 目录以及认证 session。返回对象持有 launcher 路径、broker endpoint、包名与版本，并提供 `dispose`。

如果安装阶段失败，集成层会先尝试移除已分配的 launcher，再关闭 broker，并把错误聚合为单一失败结果。这种设计确保 broker 不会因中途崩溃而长期保留 socket 文件或能力文件。

**本节来源**

- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [packages/mcode-tools-host/src/integration.ts:1-95](file://packages/mcode-tools-host/src/integration.ts#L1-L95)
- [packages/mcode-tools-host/src/integration.ts:95-147](file://packages/mcode-tools-host/src/integration.ts#L95-L147)

### Broker Endpoint

`broker-endpoint.ts` 负责选择一个能被客户端正确访问且长度合法的 broker 端点。它调用 `@mavis/oauth-lease-protocol` 的 `resolveAuthLeaseEndpoint`，并根据平台限制 Unix socket 路径字节上限。

当启用实例隔离、原始路径过长或不适合共享运行时，它会通过 `createPrivateBrokerInstance` 创建随机临时目录，重新计算 endpoint 和能力文件路径，并在 `cleanup` 中递归删除该目录。Linux 上的 Unix socket `sun_path` 需要预留 NUL 终止字节，因此 Linux 的平台限制略窄于其他 Unix 平台。

| 场景 | 行为 |
|---|---|
| 非隔离且端点较短 | 返回解析后的端点，`cleanup` 为空操作 |
| 管道传输 | 使用 OAuth 租约协议的管道端点 |
| Unix socket 过长 | 切换到临时私有目录并重算 capability 文件 |
| 根目录不合法 | 抛出“目录过长”的错误，防止客户端无法连接 |

**本节来源**

- [packages/mcode-tools-host/src/broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [packages/mcode-tools-host/src/runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)

### 认证租约 Broker

`lease-broker.ts` 是 mcode-tools 宿主进程的核心鉴权协调器。它以守护进程内的 Node server 形式运行，使用 oauth-lease-protocol 的 `startNodeAuthLeaseServer` 暴露 `status` 与 `lease` 两个方法。

`handleRequest` 将请求路由到：

- `status`：返回无需凭据的鉴权状态、generation 与可选过期时间。
- `lease`：向下游 `session.getAccessToken(minValidityMs)` 申请一个足够有效的 accessToken，并把 audience、scopes、generation 和过期时间返回给调用方。
- 其他情况或鉴权失效分支：调用 `session.handleUnauthorized(generation)`，根据宿主实现决定继续重试还是登出。

内部维护了多个防护维度：

- 请求 epoch：每个 broker 实例周期内递增，防止跨实例重用旧响应。
- `minimumGeneration`：仅随 `authenticated` 状态推进的下界。
- `pendingGeneration`：标记正在刷新的新 generation，使更严格的短期等待仍能获得自身边界保护。
- `inFlight`：同一最小有效期请求只发一次，其余客户端共享其 promise。
- `waitTimeoutMs`：客户端获取租约的最长等待时间，默认值经过安全整数与正数校验。
- `admissionOpen`：签出状态关闭准入，强制失效内存缓存。

`isUsableLease` 依据 `expiresAtMs` 和调用方要求的 `minValidityMs` 判断当前租约是否可用；`assertFixedLease` 严格校验 audience 和 scopes，拒绝受信任范围被替换的风险。

**本节来源**

- [packages/mcode-tools-host/src/lease-broker.ts:1-100](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L100)
- [packages/mcode-tools-host/src/lease-broker.ts:100-200](file://packages/mcode-tools-host/src/lease-broker.ts#L100-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:200-385](file://packages/mcode-tools-host/src/lease-broker.ts#L200-L385)

### 资源清单与 Launcher

`resource.ts` 是运行资源的权威检查器和 launcher 渲染器。它读取 `manifest.json`，校验 schemaVersion、`buildEnv`、`packageName`、`nodeRange`、`entry`、`bedrockLane`、`auth.protocol` 和嵌入式资源 sha。测试环境、预发环境与生产环境的包名不同：

| 构建环境 | 预期包名 |
|---|---|
| `test` | `@minimax/mcode-tools-test` |
| `staging` | `@minimax/mcode-tools-staging` |
| `prod` | `@minimax/mcode-tools` |

`installMcodeToolsLauncher` 完成以下工作：

1. 校验资源目录中的 manifest 与 cli 文件。
2. 创建仅当前 App 可访问的配置目录 `integrations/mcode-tools/<region>`。
3. 根据平台生成 Posix 或 Windows launcher。
4. 同时写入共享 `<dataDir>/bin` 调度器与 region dispatcher。
5. 若提供 `hostBinDir`，则在 App 专属目录下放置 launcher，并把另一区域写成 fail-closed placeholder。
6. 返回值包含实际 launcher 路径、地区 launcher 路径以及有效资源信息。

POSIX launcher 会把 `MCODE_AUTH_PROVIDER=shared-broker`、`MCODE_AUTH_BROKER_ENDPOINT`、`MCODE_AUTH_BROKER_CAPABILITY_FILE`、`MCODE_REGION` 和可选 `MCODE_EXTRA_HEADERS` 传递给宿主可执行文件。Windows launcher 使用 `set` 设置同名环境变量，并以批处理形式调用目标 `cli.mjs`。

```mermaid
flowchart TD
    Start(["开始安装"]) --> Validate["校验 resourceDir 与 manifest"]
    Validate --> Valid{"校验通过?"}
    Valid -->|否| Fail["抛出资源不匹配或清单无效错误"]
    Valid -->|是| CreateConfig["创建 region 私有时目录"]
    CreateConfig --> Render["渲染当前平台 launcher"]
    Render --> Shared{"存在 App 专属 hostBinDir?"}
    Shared -->|否| WriteShared["写入 dataDir/bin"]
    Shared -->|是| WriteOwned["写入 hostBinDir"]
    WriteOwned --> Placeholder["写入另一区域的占位文件"]
    Placeholder --> WriteShared
    WriteShared --> Return(["返回 launcherPath 与 regionalLauncherPath"])
    Fail --> End(["结束"])
    Return --> End
```

**图示来源**

- [packages/mcode-tools-host/src/resource.ts:45-95](file://packages/mcode-tools-host/src/resource.ts#L45-L95)
- [packages/mcode-tools-host/src/resource.ts:95-200](file://packages/mcode-tools-host/src/resource.ts#L95-L200)
- [packages/mcode-tools-host/src/resource.ts:200-240](file://packages/mcode-tools-host/src/resource.ts#L200-L240)

**本节来源**

- [packages/mcode-tools-host/src/resource.ts:1-95](file://packages/mcode-tools-host/src/resource.ts#L1-L95)
- [packages/mcode-tools-host/src/resource.ts:95-200](file://packages/mcode-tools-host/src/resource.ts#L95-L200)
- [packages/mcode-tools-host/src/resource.ts:200-340](file://packages/mcode-tools-host/src/resource.ts#L200-L340)
- [packages/mcode-tools-host/src/resource.ts:340-470](file://packages/mcode-tools-host/src/resource.ts#L340-L470)
- [packages/mcode-tools-host/src/resource.ts:470-603](file://packages/mcode-tools-host/src/resource.ts#L470-L603)

### 运行时目录与安全约束

`runtime-directory.ts` 负责创建 broker 私有实例目录，并保证目录类型、所有者和权限符合安全要求。非 Windows 平台上，目录必须是当前用户 UID 所有，且有效权限必须为 `0700`。创建失败时会递归删除临时目录并向上抛出原因，避免留下半空目录。

这类约束直接影响 broker 实例能否在其他应用、用户或容器环境中安全共享。若上级目录被设置为宽松权限，broker 分配阶段就会失败，而不是静默降级为全局 socket。

**本节来源**

- [packages/mcode-tools-host/src/runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)

### 协议契约

`contracts.ts` 面向宿主进程内部和上层实现者，统一描述 mcode-tools 所需的认证抽象。

| 类型 | 含义 |
|---|---|
| `McodeToolsAccessTokenLease` | 带过期时间、generation、固定 audience 和 scope 的访问令牌租约 |
| `McodeToolsAuthStatusSnapshot` | 外部 session 的状态快照 |
| `McodeToolsHostAuthSession` | 供 broker 查询状态、申请 token、处理未授权、订阅状态变更的会话接口 |
| `McodeToolsHostLogger` | 最少化的 info 与 warn 输出接口 |

`McodeToolsHostAuthSession.watch` 是租约失效传播的关键：当状态变为 `refreshing`、`authenticated` 或签出时，broker 更新 pending epoch、minimum generation 和 admission 标志，并使失效的缓存租约立即对后续请求不可见。

**本节来源**

- [packages/mcode-tools-host/src/contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)

## 架构总览

ACP 启动器负责让 `mcode` 可用，mcode-tools host 负责启动 broker、验证嵌入资源并生成 launcher。二者之间的桥接发生在宿主启动 mcode-tools 子进程之后：launcher 设置 `MCODE_AUTH_PROVIDER=shared-broker` 和 broker endpoint，子进程再通过 OAuth 租约协议协商 AccessToken。

```mermaid
sequenceDiagram
    participant Editor as "编辑器宿主进程"
    participant Acp as "ACP 启动器 acp.js"
    participant Host as "mcode-tools 宿主进程"
    participant Broker as "认证租约 Broker"
    participant Session as "认证会话"
    participant Resource as "资源与 Launcher"

    Editor->>Acp: "启动 code-acp"
    Acp->>Acp: "解析本地 / 缓存 / PATH mcode"
    Acp-->>Editor: "初始化 ACP 握手或代理后续流量"
    Editor->>Host: "调用 startMcodeToolsHostIntegration"
    Host->>Resource: "validateMcodeToolsResource"
    Resource-->>Host: "返回有效 manifest 与 cli"
    Host->>Broker: "startMcodeToolsAuthLeaseBroker"
    Broker->>Session: "注册 status/watch"
    Host->>Resource: "installMcodeToolsLauncher"
    Resource-->>Host: "返回 launcher 路径"
    Host-->>Editor: "brokerEndpoint、launcherPath、版本信息"
    Editor->>Broker: "status / lease 请求"
    Broker->>Session: "getAccessToken(minValidityMs)"
    Session-->>Broker: "McodeToolsAccessTokenLease"
    Broker-->>Editor: "返回 access token 与过期时间"
```

**图示来源**

- [packages/code-acp/acp.js:1-95](file://packages/code-acp/acp.js#L1-L95)
- [packages/mcode-tools-host/src/integration.ts:60-95](file://packages/mcode-tools-host/src/integration.ts#L60-L95)
- [packages/mcode-tools-host/src/resource.ts:45-95](file://packages/mcode-tools-host/src/resource.ts#L45-L95)
- [packages/mcode-tools-host/src/lease-broker.ts:240-320](file://packages/mcode-tools-host/src/lease-broker.ts#L240-L320)

## 详细组件分析

### Broker 消息路由

`lease-broker.ts` 通过 `handleRequest` 区分请求方法：

- `status`：调用 `getCredentialFreeStatus`，不要求访问令牌即可返回签名状态与 generation。
- `lease`：调用 `acquireLease(request.minValidityMs)`，成功后用 `AUTH_LEASE_AUDIENCE` 和 `AUTH_LEASE_SCOPES` 填充标准字段。
- 其他方法：使缓存失效并进入 `unauthorized` 分支。

```mermaid
flowchart TD
    Request(["收到 AuthLeaseRequest"]) --> CheckDisposed{"broker 是否已停止?"}
    CheckDisposed -->|是| unavailable["返回 BROKER_UNAVAILABLE"]
    CheckDisposed -->|否| Method{"请求方法"}
    Method -->|status| Status["读取 session.getStatus"]
    Status --> StatusResponse["返回 status 与 generation"]
    Method -->|lease| Acquire["acquireLease(minValidityMs)"]
    Acquire --> CacheHit{"内存中有可用租约?"}
    CacheHit -->|是| Verify["校验 status.generation 与有效性"]
    CacheHit -->|否| Inflight["共享 inFlight 请求"]
    Verify --> LeaseValid{"租约满足 minValidityMs?"}
    LeaseValid -->|是| LeaseResponse["返回 accessToken、expiresAtMs、generation"]
    LeaseValid -->|否| Refresh["再次尝试获取或刷新"]
    Inflight --> Refresh
    Refresh --> EnoughTime{"剩余时间足够?"}
    EnoughTime -->|否| unavailable
    EnoughTime -->|是| LeaseResponse
    Method -->|其他| Unauthorized["invalidate 并进入 unauthorized"]
```

**图示来源**

- [packages/mcode-tools-host/src/lease-broker.ts:120-200](file://packages/mcode-tools-host/src/lease-broker.ts#L120-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:240-290](file://packages/mcode-tools-host/src/lease-broker.ts#L240-L290)

#### 短命令牌申请与回收

`lease` 申请的“短命令牌”可以理解为具有最小存活时长要求的 AccessToken 租约。租约生命周期由以下要素组成：

- `minValidityMs`：调用方要求的最低有效期。
- `expiresAtMs`：服务端返回的绝对过期时间。
- `isUsableLease`：判断当前时间距过期仍大于等于 `minValidityMs`。
- `cachedLease`：单实例内存缓存，避免短时间并发重复刷新。
- `inFlight`：同一个有效期内请求只发起一次。
- `waitTimeoutMs`：等待刷新承诺的总超时，超过后抛出 `BROKER_UNAVAILABLE`。
- `dispose`：停止 watch、关闭 server、删除 capability 文件与 broker 实例目录。

租约不是无限持有的永久令牌，它在鉴权状态变化、epoch 递增、`minimumGeneration` 提升或显式 `dispose` 时被视作失效。调用方在接近过期时应请求新的 `lease`。

**本节来源**

- [packages/mcode-tools-host/src/lease-broker.ts:60-120](file://packages/mcode-tools-host/src/lease-broker.ts#L60-L120)
- [packages/mcode-tools-host/src/lease-broker.ts:120-200](file://packages/mcode-tools-host/src/lease-broker.ts#L120-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:290-385](file://packages/mcode-tools-host/src/lease-broker.ts#L290-L385)

### 资源路径约定

`resource.ts` 定义了 mcode-tools 资源的存储与发现约定：

| 路径或名称 | 含义 |
|---|---|
| `<resourceDir>/manifest.json` | 资源清单 |
| `<resourceDir>/<entry>` | 默认 `cli.mjs` |
| `<dataDir>/bin` | 共享 launcher 目录 |
| `<dataDir>/integrations/mcode-tools/<region>` | 仅当前宿主可用的配置文件目录 |
| `<hostBinDir>/mcode-tools[.cmd]` | App 专属调度 launcher |
| `<hostBinDir>/mcode-tools-cn[.cmd]`、`mcode-tools-global[.cmd]` | 区域 launcher 或 fail-closed placeholder |
| broker 端点 | 来自 `resolveAuthLeaseEndpoint` 或 `createPrivateBrokerInstance` 目录下的 socket/pipe |

launcher 渲染阶段还会清洗进程的环境变量，清除 `MAVIS_*`、`MINIMAX_DATA_DIR`、沙箱标记、API base URL、client id、scope、现有 broker endpoint 等敏感上下文，避免父进程凭证污染 mcode-tools 子进程。

**本节来源**

- [packages/mcode-tools-host/src/resource.ts:1-95](file://packages/mcode-tools-host/src/resource.ts#L1-L95)
- [packages/mcode-tools-host/src/resource.ts:95-200](file://packages/mcode-tools-host/src/resource.ts#L95-L200)
- [packages/mcode-tools-host/src/resource.ts:470-560](file://packages/mcode-tools-host/src/resource.ts#L470-L560)

### 类关系与数据结构

```mermaid
classDiagram
    class McodeToolsAccessTokenLease {
        +string accessToken
        +number expiresAtMs
        +number generation
        +readonly scopes
        +string audience
    }

    class McodeToolsAuthStatusSnapshot {
        +status
        +number generation
        +number expiresAtMs
    }

    class McodeToolsHostAuthSession {
        +getStatus() Promise
        +getAccessToken(minValidityMs) Promise
        +handleUnauthorized(generation) Promise
        +watch(listener) Function
    }

    class McodeToolsHostLogger {
        +info(message) void
        +warn(message) void
    }

    class McodeToolsAuthLeaseBroker {
        +string endpoint
        +string capabilityFile
        +dispose() Promise
    }

    class ActiveMcodeToolsHostIntegration {
        +string launcherPath
        +string brokerEndpoint
        +string packageName
        +string version
        +dispose() Promise
    }

    class IntegrationDependencies {
        +validateResource
        +startBroker
        +installLauncher
        +removeLaunchers
    }

    McodeToolsAuthLeaseBroker --> McodeToolsAccessTokenLease : "返回"
    McodeToolsAuthLeaseBroker --> McodeToolsAuthStatusSnapshot : "查询"
    McodeToolsAuthLeaseBroker --> McodeToolsHostAuthSession : "依赖"
    McodeToolsAuthLeaseBroker --> McodeToolsHostLogger : "可选"
    ActiveMcodeToolsHostIntegration --> McodeToolsAuthLeaseBroker : "封装"
```

**图示来源**

- [packages/mcode-tools-host/src/contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)
- [packages/mcode-tools-host/src/lease-broker.ts:15-40](file://packages/mcode-tools-host/src/lease-broker.ts#L15-L40)
- [packages/mcode-tools-host/src/integration.ts:12-35](file://packages/mcode-tools-host/src/integration.ts#L12-L35)

## 端到端集成流程

### 编辑器宿主启动 mcode-tools host

宿主进程应使用 `startMcodeToolsHostIntegration`。它接收数据目录、资源目录、期望构建环境、宿主可执行文件、平台、区域和认证 session。

推荐步骤如下：

1. 准备 `dataDir`，确保其为当前宿主进程可写、且不会被其他主机进程共用。
2. 准备 mcode-tools `resourceDir`，确保其中包含有效的 `manifest.json` 与嵌入式 `cli.mjs`。
3. 调用 `startMcodeToolsHostIntegration`，传入 `expectedBuildEnv`、`resourceDir`、`dataDir`、`executable`、`platform` 与 `region`。
4. 若多宿主共享 `dataDir`，应启用 `isolateBrokerInstance: true`，避免 broker socket 和能力文件互相覆盖。
5. 保存返回对象的 `brokerEndpoint` 和 `launcherPath`。
6. 当宿主退出时调用 `dispose()`，确保 launcher 与 broker 都被回收。

```mermaid
sequenceDiagram
    participant Host as "编辑器宿主进程"
    participant Integration as "startMcodeToolsHostIntegration"
    participant Resource as "validateMcodeToolsResource"
    participant Broker as "startMcodeToolsAuthLeaseBroker"
    participant Installer as "installMcodeToolsLauncher"

    Host->>Integration: "传入 dataDir、resourceDir、session、platform 等"
    Integration->>Resource: "校验 manifest 与嵌入文件"
    Resource-->>Integration: "返回有效 resource"
    Integration->>Broker: "启动认证租约 broker"
    Broker-->>Integration: "返回 endpoint、capabilityFile"
    Integration->>Installer: "生成平台 launcher"
    Installer-->>Integration: "返回 launcherPath、regionalLauncherPath"
    Integration-->>Host: "返回 active integration"
    Host->>Host: "保存 brokerEndpoint"
    Host->>Integration: "dispose()"
    Integration->>Installer: "回收 launcher"
    Integration->>Broker: "关闭 broker"
```

**图示来源**

- [packages/mcode-tools-host/src/integration.ts:60-95](file://packages/mcode-tools-host/src/integration.ts#L60-L95)
- [packages/mcode-tools-host/src/integration.ts:95-147](file://packages/mcode-tools-host/src/integration.ts#L95-L147)

### 连接 ACP Channel 并请求运行资源

ACP 通道的具体 transport 和 JSON-RPC 路由由 `@agentclientprotocol/sdk` 与 `mcode` 实现共同维护。从 `@minimax-ai/code-acp` 的角度看，它是确保底层 `mcode` 可用、ABI 一致、版本兼容，并为 `initialize` 提供及时响应的网关。

典型交互顺序为：

1. 编辑器通过 `npx -y @minimax-ai/code-acp acp` 或直接调用 `code-acp` binary 启动进程。
2. `acp.js` 依次查找缓存版本、相邻依赖、官方安装器、`PATH` 中的 `mcode`。
3. 若未找到，则使用文件锁在 `MCODE_ACP_CACHE_DIR` 下隔离安装目标包。
4. ACP 客户端在启动期可能遇到 cold-start，此时 ACP 启动器先回答 `initialize`，再回放后续会话到真实 `mcode acp`。
5. 宿主获得 `mcode` 进程后，再调用 `startMcodeToolsHostIntegration` 建立 mcode-tools host。
6. 通过 `brokerEndpoint` 请求 OAuth 租约，把 token 交给工具调用链。

### 端到端示例要点

由于本文不复制仓库源码，下面列出宿主实现应调用的关键符号及其职责：

| 符号 | 用途 |
|---|---|
| `startMcodeToolsHostIntegration` | 启动 broker、校验资源、写入 launcher、回收资源 |
| `ActiveMcodeToolsHostIntegration.dispose` | 统一回收 launcher 与 broker |
| `validateMcodeToolsResource` | 独立校验资源清单 |
| `installMcodeToolsLauncher` | 生成 launcher 并返回平台路径 |
| `removeMcodeToolsLaunchers` | 注销当前 App 的所有 launcher |
| `resolveMcodeToolsHostBinDir` | 生成 App 专属 launcher 目录 |
| `ensureMcodeToolsPlaceholderLaunchers` | 初始化 fail-closed placeholder |
| `renderPosixLauncher`、`renderWindowsLauncher` | 生成带 broker 环境变量的 launcher 文本 |
| `BOOTSTRAP_AUTH_METHODS`、`BASE_EXTENSION_METHODS` | 决定 ACP bootstrap 和基础扩展能力 |
| `packageCacheKey`、`quoteWindowsCmdArg` | 缓存命名与 Windows 命令行转义 |

示例调用链可参考以下集成序列。

```mermaid
sequenceDiagram
    participant Shell as "编辑器外壳"
    participant Acpi as "code-acp"
    participant Npm as "隔离 npm"
    participant Mcode as "mcode 主程序"
    participant Tools as "mcode-tools host"
    participant Lease as "OAuth 租约"

    Shell->>Acpi: "启动 acp"
    Acpi->>Acpi: "查找已有 mcode"
    Acpi->>Npm: "冷启动时拉取 @minimax-ai/code"
    Npm-->>Acpi: "安装完成"
    Acpi->>Mcode: "启动 mcode acp"
    Mcode->>Tools: "通过 launcher 调用 host"
    Tools->>Lease: "request lease"
    Lease-->>Tools: "返回 AccessToken"
    Tools-->>Mcode: "携带 broker 能力文件"
    Mcode-->>Shell: "ACP session 可用"
```

**图示来源**

- [packages/code-acp/acp.js:350-500](file://packages/code-acp/acp.js#L350-L500)
- [packages/mcode-tools-host/src/resource.ts:95-200](file://packages/mcode-tools-host/src/resource.ts#L95-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:240-300](file://packages/mcode-tools-host/src/lease-broker.ts#L240-L300)

## 依赖关系分析

mcode-tools host 的模块依赖方向比较清晰：集成层依赖资源模块与 broker，broker 依赖端点分配器和运行时目录模块，两端最终都通过 `contracts.ts` 共享类型。

```mermaid
graph LR
    Contracts["contracts.ts"]
    Index["index.ts"]
    Integration["integration.ts"]
    Resource["resource.ts"]
    LeaseBroker["lease-broker.ts"]
    BrokerEndpoint["broker-endpoint.ts"]
    RuntimeDir["runtime-directory.ts"]

    Index --> Integration
    Index --> LeaseBroker
    Index --> Resource
    Integration --> Resource
    Integration --> LeaseBroker
    LeaseBroker --> BrokerEndpoint
    BrokerEndpoint --> RuntimeDir
    LeaseBroker --> Contracts
    Integration --> Contracts
```

**图示来源**

- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [packages/mcode-tools-host/src/integration.ts:1-20](file://packages/mcode-tools-host/src/integration.ts#L1-L20)
- [packages/mcode-tools-host/src/lease-broker.ts:1-20](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L20)
- [packages/mcode-tools-host/src/broker-endpoint.ts:1-12](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L12)
- [packages/mcode-tools-host/src/runtime-directory.ts:1-4](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L4)

外部依赖方面：

- `@mavis/oauth-lease-protocol` 提供租约协议包名、版本、wireVersion、受众、作用域和 Node server 实现。
- Node 内置模块 `fs`、`path`、`crypto`、`os`、`child_process`、`module`、`url` 承担 IO、路径与子进程生命周期管理。
- `@minimax-ai/code-acp` 保持零运行时依赖，只在冷启动时以 `spawn` 形式调用系统或捆绑 `npm`。

**本节来源**

- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)
- [packages/mcode-tools-host/src/resource.ts:1-20](file://packages/mcode-tools-host/src/resource.ts#L1-L20)
- [packages/mcode-tools-host/src/lease-broker.ts:1-20](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L20)

## 性能考量

### 并发限制

租约服务没有使用全局线程池，而是通过内存对象保护并发请求：

- 相同最小有效期只保留一个 `inFlight` 请求。
- `waitTimeoutMs` 限制单个等待链路最长阻塞时间，避免请求无限挂起。
- `leaseWaitTimeoutMs` 必须在安全整数、正数且不超过 25000 毫秒范围内，否则 broker 构造阶段即抛错。
- 内存缓存只在无飞行请求、未关闭准入且租约满足 `minValidityMs` 时才返回。

这限制了认证刷新风暴对 `session.getAccessToken` 的压力，但不等于全局速率限制器。宿主进程仍需自行控制高并发工具调度的整体限流策略。

### 磁盘 I/O 特征

- `installMcodeToolsLauncher` 至少写入共享 bin 目录、region 配置目录和可选的 App 专属目录。
- `atomicWriteCapability` 使用临时文件写入、同步、重命名，降低能力文件被部分读取的概率。
- `writeFileIfChanged` 避免无内容变化时的不必要重启。
- ACP 冷启动会在 staging 目录安装并发布后再重命名为 ready。

### ACP 启动延迟

`acp.js` 的优先级顺序已经尽量避免重复下载：

1. 已就绪的隔离缓存。
2. 相邻 node_modules。
3. 官方安装器。
4. PATH。

冷启动虽然会走 npm，但通过文件锁、staging 目录隔离、`.npmrc` 代理白名单和 `--prefer-offline` 降低了网络风险。

[本节未引用具体代码行，仅提供通用性能建议]

## 故障排查指南

### broker 连接失败

常见原因包括：

- broker socket 或 pipe 路径超出平台限制。
- 实例目录不隶属于当前用户。
- 非 Windows 上目录权限不是 `0700`。
- 能力文件写入或 reanme 失败。
- broker 已停止而客户端仍在发送请求。

处理方式：

- 检查 `dataDir` 及其上级目录是否可由当前用户独占写入。
- 启用 `isolateBrokerInstance: true`，让 broker 使用随机私有目录而非共享 socket。
- 查看 broker 日志中 `[auth-lease-broker] request_failed` 条目，它会附带请求 id、method、pid 和故障字段。
- 若目录路径过长，确认 `~/.minimax/run` 或原生 home 目录长度是否符合平台限制。
- 调用 `ActiveMcodeToolsHostIntegration.dispose` 清理残留 socket 与 capability 文件。

**本节来源**

- [packages/mcode-tools-host/src/broker-endpoint.ts:20-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L20-L57)
- [packages/mcode-tools-host/src/runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)
- [packages/mcode-tools-host/src/lease-broker.ts:200-240](file://packages/mcode-tools-host/src/lease-broker.ts#L200-L240)

### 租约过期或 AUTH_REQUIRED

`lease` 返回后若不再刷新，可能在后续调用中过期。`BROKER_UNAVAILABLE` 通常表示等待刷新超时、进程已 dispose、或请求 epoch 不匹配。`AUTH_REQUIRED` 通常代表鉴权失效、签名不足或处于 `anonymous` 等状态。

处理建议：

- 每次长任务前重新请求 `lease`，并把 `minValidityMs` 设为任务实际需要保障的生命周期。
- 捕获 `AuthLeaseProtocolError`，并根据其 message 决定是否提示用户登录、重试或退出会话。
- 注意 `session.handleUnauthorized(generation)` 可能返回 `retry` 或 `logout`，宿主需据此驱动上层 UI 或会话状态。
- 不要绕过 `minimumGeneration` 和 `pendingGeneration`，它们用来防止旧 token 与正在刷新或已登出的状态混用。

**本节来源**

- [packages/mcode-tools-host/src/lease-broker.ts:60-120](file://packages/mcode-tools-host/src/lease-broker.ts#L60-L120)
- [packages/mcode-tools-host/src/lease-broker.ts:120-200](file://packages/mcode-tools-host/src/lease-broker.ts#L120-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:300-385](file://packages/mcode-tools-host/src/lease-broker.ts#L300-L385)

### 资源目录不存在或 manifest 不匹配

`validateMcodeToolsResource` 会分别报告 manifest 缺失、JSON 无效、构建环境不匹配、包名不匹配、缺少 `cli.mjs` 和资源文件校验失败。

排查清单：

- 确认 `resourceDir` 中存在 `manifest.json`。
- 确认 `manifest.buildEnv` 与宿主配置的 `expectedBuildEnv` 一致。
- 确认 manifest 中 `packageName` 属于预期的 `test`、`staging` 或 `prod` 包名。
- 确认 `entry` 指向 `cli.mjs`，且该文件存在。
- 确认 embed 资源 sha 与实际文件一致。
- 非测试环境不得填写 `bedrockLane`。

**本节来源**

- [packages/mcode-tools-host/src/resource.ts:45-95](file://packages/mcode-tools-host/src/resource.ts#L45-L95)
- [packages/mcode-tools-host/src/resource.ts:520-603](file://packages/mcode-tools-host/src/resource.ts#L520-L603)

### host 进程被杀

mcode-tools host 使用 `dispose` 组合清理 launcher 和 broker；集成层也会捕获子步骤失败并把多个错误聚合成 `AggregateError`。ACP 侧也有类似的进程存活检测与 stale lock 清扫机制。

建议宿主进程实现：

- 进程退出钩子中调用 `dispose()`。
- 启动时对 `startMcodeToolsHostIntegration` 设置合理超时。
- 监控 broker endpoint 可用性，连续失败时降级或提示用户重启编辑器。
- 检测 ACP 子进程存活，必要时销毁 stale 引导锁、staging 目录并重新尝试。
- 对于 Windows batch、POSIX shell、Unix socket 和 npm 子进程，均应在异常路径中回收 fd 和磁盘资源。

```mermaid
stateDiagram-v2
    [*] --> 待启动
    待启动 --> 校验资源 : "startMcodeToolsHostIntegration"
    校验资源 --> 校验失败 : "manifest 或文件不合法"
    校验资源 --> 启动 broker : "资源有效"
    启动 broker --> broker 失败 : "socket 或权限错误"
    启动 broker --> 安装 launcher : "broker 可用"
    安装 launcher --> 激活 : "launcher 就位"
    激活 --> 激活 : "持续提供 lease"
    激活 --> 清理失败 : "dispose 异常"
    激活 --> 正常关闭 : "成功 dispose"
    校验失败 --> [*]
    broker 失败 --> [*]
    清理失败 --> [*]
    正常关闭 --> [*]
```

**图示来源**

- [packages/mcode-tools-host/src/integration.ts:60-95](file://packages/mcode-tools-host/src/integration.ts#L60-L95)
- [packages/mcode-tools-host/src/lease-broker.ts:200-240](file://packages/mcode-tools-host/src/lease-broker.ts#L200-L240)

### 诊断信息来源

- `[auth-lease-broker] request_failed`：请求级失败详情。
- `[auth-lease-broker] ready protocol=`：broker 成功监听。
- `[auth-lease-broker] dispose transport_error`：关闭传输时的非致命错误。
- `[auth-lease-broker] disposed protocol=`：broker 完成清理。
- ACP 启动失败通常会包含 npm 退出码与 stderr 摘要。
- Bootstrap 阶段会报告 `Timed out waiting for concurrent MiniMax Code bootstrap lock` 或 `ACP bootstrap cancelled`。

这些日志可以通过传入 `logger` 选项消费，或接入宿主自己的 observability 管道。

**本节来源**

- [packages/mcode-tools-host/src/lease-broker.ts:200-240](file://packages/mcode-tools-host/src/lease-broker.ts#L200-L240)
- [packages/code-acp/acp.js:350-500](file://packages/code-acp/acp.js#L350-L500)

## 结论

mcode-tools 的 ACP 集成以三层方式组织：ACP 启动层保证 ABI 兼容和目标包可用，资源层负责清单校验与平台 launcher 生成，broker 层负责认证租约与 token 生命周期的最小化暴露。`contracts.ts` 是这套边界的唯一稳定契约：宿主进程通过 `McodeToolsHostAuthSession` 提供认证能力，broker 返回固定 audience 和作用域的短期 AccessToken。

集成宿主时应关注五个方面：路径与权限、启动超时、租约有效期、并发刷新控制和清理顺序。只要保证 broker 目录私有、能力文件原子写入、租约按最小有效期重新请求、失败时统一回收 launcher 与 broker，ACP 与 mcode-tools host 就可以稳定支撑编辑器中工具调用链的运行。

[本节不直接分析特定源码文件]