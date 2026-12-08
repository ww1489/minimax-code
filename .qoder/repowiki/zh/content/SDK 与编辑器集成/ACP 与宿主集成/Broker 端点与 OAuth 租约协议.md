# Broker 端点与 OAuth 租约协议

<cite>
**本文引用的文件**
- [broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts)
- [lease-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [contracts.ts](file://packages/mcode-tools-host/src/contracts.ts)
- [index.ts](file://packages/mcode-tools-host/src/index.ts)
- [runtime-directory.ts](file://packages/mcode-tools-host/src/runtime-directory.ts)
- [endpoints.ts](file://packages/oauth-lease-protocol/src/endpoints.ts)
- [contracts.ts](file://packages/oauth-lease-protocol/src/contracts.ts)
- [node-server.ts](file://packages/oauth-lease-protocol/src/node-server.ts)
- [lease-broker.test.ts](file://packages/mcode-tools-host/test/unit/lease-broker.test.ts)
- [broker-endpoint.test.ts](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts)
- [lease-broker-long-path.test.ts](file://packages/mcode-tools-host/test/unit/lease-broker-long-path.test.ts)
</cite>

## 目录

1. [设计目标与安全边界](#设计目标与安全边界)
2. [Broker 端点分配策略](#broker-端点分配策略)
3. [关键契约类型](#关键契约类型)
4. [租约获取流程](#租约获取流程)
5. [宿主进程接入示例](#宿主进程接入示例)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性特征](#性能与可靠性特征)
8. [故障诊断与恢复](#故障诊断与恢复)
9. [总结](#总结)

## 设计目标与安全边界

Broker 机制的目标是让运行在受限子进程或沙箱中的 Agent 代码，在不持有完整用户认证凭据的前提下获取短命 Access Token。

安全边界如下：

| 角色 | 持有的资产 | 可访问的接口 |
|---|---|---|
| 宿主进程 | `McodeToolsHostAuthSession`、真实凭据、长期会话状态 | `startMcodeToolsAuthLeaseBroker` |
| Broker 服务端 | 随机 `capability`、受 `0700/0600` 权限保护的文件或命名管道 | 仅接受匹配 `capability` 的请求 |
| 子进程调用方 | `endpoint`、`capabilityFile` | 发送 `status`、`lease`、`unauthorized` 请求 |
| 远程后端服务 | `agent-backend`、`agent.default` 租约 | 拒绝其他受众与作用域 |

Broker 返回的结果不是持久化令牌。`McodeToolsAccessTokenLease` 只携带：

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
        +string status
        +number generation
        +number expiresAtMs
    }

    class McodeToolsHostAuthSession {
        +getStatus() McodeToolsAuthStatusSnapshot
        +getAccessToken(minValidityMs) McodeToolsAccessTokenLease
        +handleUnauthorized(generation) retry或logout
        +watch(listener) dispose
    }

    class McodeToolsAuthLeaseBroker {
        +string endpoint
        +string capabilityFile
        +dispose()
    }

    McodeToolsAuthLeaseBroker --> McodeToolsHostAuthSession : "使用"
    McodeToolsAuthLeaseBroker --> McodeToolsAccessTokenLease : "产生"
    McodeToolsAuthLeaseBroker --> McodeToolsAuthStatusSnapshot : "读取"
```

**图表来源**
- [contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)
- [lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)

核心约束包括：

- 租户凭据只保留在宿主侧；Broker 不保存用户名、密码、Refresh Token 等长期材料。
- `accessToken`、`expiresAtMs`、`generation`、固定受众 `agent-backend` 和单一作用域 `agent.default` 构成最小对外面。
- 连接层使用 `capability` 做零值验证；客户端必须知道对应 `capabilityFile` 才能建立合法通信。
- 租约通过 `expiresAtMs` 暴露有效期上限，调用方仍应结合自身重试预算进行过期判断。

**章节来源**
- [contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)
- [contracts.ts:1-120](file://packages/oauth-lease-protocol/src/contracts.ts#L1-L120)
- [node-server.ts:1-90](file://packages/oauth-lease-protocol/src/node-server.ts#L1-L90)

## Broker 端点分配策略

`allocateBrokerEndpoint(dataDir, platform, isolateInstance)` 不实现业务认证逻辑，只负责决定 Broker 使用哪个系统传输地址，并在需要时创建受限私有实例。

### 路径选择判定

```mermaid
flowchart TD
    Start["收到 dataDir、platform 与 isolateInstance"] --> Resolve["解析默认 AuthLeaseEndpoint"]
    Resolve --> CheckLimit["比较 Unix socket 字节限制"]
    CheckLimit --> IsPipe{"是否为命名管道"}
    IsPipe -->|是| CanUseOriginal{"是否启用实例隔离"}
    CanUseOriginal -->|否| UseOriginal["直接返回原始端点"]
    CanUseOriginal -->|是| NeedsIsolation["需要独立实例"]
    CheckLimit -->|不超过限制| CanUseOriginal
    CheckLimit -->|超过限制| NeedsIsolation
    NeedsIsolation --> CreateInstance["创建 mt- 前缀私有目录"]
    CreateInstance --> BuildEndpoint["拼接 socket 名或解析新端点"]
    BuildEndpoint --> ReturnInstance["返回 endpoint 与 cleanup"]
    UseOriginal --> ReturnInstance
    NeedsIsolation --> HomeTooLong{"home 或父目录是否符合预算"}
    HomeTooLong -->|不符合| ThrowError["抛出数据目录过长的错误"]
```

**图表来源**
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [endpoints.ts:1-82](file://packages/oauth-lease-protocol/src/endpoints.ts#L1-L82)
- [runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)

### 传输方式与字节限制

| 平台 | 默认传输 | 最长有效长度 | 条件 |
|---|---|---|---|
| Windows | 命名管道 | 无固定 Byte 限制说明，由 Windows 命名空间处理 | 始终返回命名管道 |
| Linux | Unix domain socket | UTF-8 编码后最多 107 字节 | 名称含结尾 NUL 预留位，实际路径字节数不得超过该值 |
| 类 Unix | Unix domain socket | UTF-8 编码后最多 103 字节 | 适用于 macOS 等非 Linux Unix 环境 |

当满足以下条件时，直接使用 `resolveAuthLeaseEndpoint` 计算出的位置：

- 未设置 `isolateInstance`。
- 当前传输为命名管道。
- 目标 socket path 的 UTF-8 字节数不超过平台限制。

否则进入私有实例分支：

1. 从原始 `endpoint` 中提取 socket 文件名。
2. 从原始 `capabilityFile` 中提取能力文件名。
3. 优先使用 `capabilityFile` 所在目录。
4. 若父目录仍会使最终路径超出限制，改用 `$HOME/.minimax/run`。
5. 父目录必须绝对、且仍能容纳 `mt-XXXXXX/<socketName>`。
6. 使用 `createPrivateBrokerInstance` 创建互斥子目录。
7. 返回新的 `endpoint`、`capabilityFile` 与可回收的 `cleanup()`。

Windows 命名管道不受 Unix socket 长度规则约束，长 profile 会保持原有命名管道与能力文件路径不变。

### 私有实例与清理

私有目录使用 mkdtemp 生成唯一前缀为 `mt-` 的子目录，非 Windows 平台将其目录权限设置为 `0700`。`cleanup()` 递归删除实例目录。这样同一个 profile 下并发启动的隔离实例不会共享 socket，也不会在一个实例退出后影响另一个实例。

```mermaid
sequenceDiagram
    participant Caller as "宿主调用方"
    participant Allocator as "allocateBrokerEndpoint"
    participant RuntimeDir as "createPrivateBrokerInstance"
    participant FS as "文件系统"

    Caller->>Allocator: 传入 dataDir、platform、isolateInstance
    Allocator->>Caller: resolveAuthLeaseEndpoint
    alt path 未超限或允许原始路径
        Allocator-->>Caller: 原始端点加空 cleanup
    else 路径过长或需要实例隔离
        Allocator->>RuntimeDir: 创建 mt- 前缀目录
        RuntimeDir->>FS: mkdir、chmod 0700
        RuntimeDir-->>Allocator: 唯一实例目录
        Allocator-->>Caller: 新 endpoint、新 capabilityFile、cleanup
    end
```

**图表来源**
- [broker-endpoint.ts:22-56](file://packages/mcode-tools-host/src/broker-endpoint.ts#L22-L56)
- [runtime-directory.ts:5-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L5-L34)

**章节来源**
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [endpoints.ts:18-50](file://packages/oauth-lease-protocol/src/endpoints.ts#L18-L50)
- [runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)
- [broker-endpoint.test.ts:28-146](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts#L28-L146)
- [lease-broker-long-path.test.ts:37-120](file://packages/mcode-tools-host/test/unit/lease-broker-long-path.test.ts#L37-L120)

## 关键契约类型

### McodeToolsAuthLeaseBroker

`McodeToolsAuthLeaseBroker` 描述一次 Broker 生命周期。它对外暴露：

| 成员 | 含义 |
|---|---|
| `endpoint` | 可被同一主机上的可信客户端访问的传输端点 |
| `capabilityFile` | 包含唯一 `capability` 的能力文件路径 |
| `dispose()` | 关闭服务器、撤销观察器并回收能力与运行时文件 |

`dispose()` 是幂等的：多次调用不会产生额外副作用；内部使用 `disposed` 标志防止重复失效。

### StartMcodeToolsAuthLeaseBrokerOptions

| 字段 | 语义 |
|---|---|
| `dataDir` | 认证运行时数据目录 |
| `isolateInstance` | 强制为本次请求创建私有 Broker 实例 |
| `session` | 宿主持有的认证会话 |
| `now` | 可选时间源，便于测试 |
| `logger` | 可选日志记录器 |
| `leaseWaitTimeoutMs` | 单次租约等待超时上限，默认为 25 秒 |

参数校验要求 `leaseWaitTimeoutMs` 为安全整数，大于 0 且不大于 25 秒。违反条件会立即抛出 `TypeError`，此时不会创建 Broker。

### McodeToolsHostAuthSession

`McodeToolsHostAuthSession` 是 Broker 与真正凭证提供者之间的桥梁：

- `getStatus()` 返回无需 Access Token 即可读取的快照。
- `getAccessToken(minValidityMs)` 可能触发凭证刷新并返回固定受众与作用的租约对象。
- `handleUnauthorized(generation)` 向调用方反馈上一轮被拒绝的身份状态，并决定是否重新登录或退出。
- `watch(...)` 注册状态观察者，返回取消函数。

### McodeToolsAccessTokenLease

租约包含一个短期访问令牌、到期时间、身份代数以及固定的受众和作用域。Broker 通过 `assertFixedLease` 再次校验：

- 受众必须是 `agent-backend`。
- 作用域数量必须为 1。
- 唯一作用域必须是 `agent.default`。

校验失败会被视为 Broker 内部错误，而不是普通鉴权失败。

### McodeToolsAuthStatusSnapshot

快照用于无凭据探测：

- `status` 来自 `@mavis/oauth-lease-protocol`，包含 `authenticated`、`anonymous`、`refreshing`、`expired`、`error` 等多种状态。
- `generation` 标识本轮授权身份。
- `expiresAtMs` 可能缺失，因此只有成功返回时才写入响应。

**章节来源**
- [contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)
- [lease-broker.ts:19-24](file://packages/mcode-tools-host/src/lease-broker.ts#L19-L24)
- [lease-broker.ts:25-40](file://packages/mcode-tools-host/src/lease-broker.ts#L25-L40)
- [leases-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [contracts.ts:1-30](file://packages/oauth-lease-protocol/src/contracts.ts#L1-L30)
- [contracts.ts:60-115](file://packages/oauth-lease-protocol/src/contracts.ts#L60-L115)
- [lease-broker.test.ts:13-26](file://packages/mcode-tools-host/test/unit/lease-broker.test.ts#L13-L26)

## 租约获取流程

### 协议消息

客户端与服务端之间使用 `AuthLeaseRequest`：

```mermaid
flowchart TD
    Client["客户端"] --> Status["method=status"]
    Client --> Lease["method=lease<br/>minValidityMs"]
    Client --> Unauthorized["method=unauthorized<br/>generation"]
    Unauthorized --> Service["Broker 会话"]
    Lease --> Load["加载并校验租约"]
    Load --> Valid{"是否满足 minValidityMs"}
    Valid -->|是| Success["返回 accessToken、expiresAtMs、generation、audience、scopes"]
    Valid -->|否| Retry["最多两轮 acquirLease"]
    Retry --> Refresh["必要时取得更强租约"]
    Refresh --> Success
    Load --> Fail{"是否仍然可用"}
    Fail -->|否| Unavailable["返回 BROKER_UNAVAILABLE"]
```

**图表来源**
- [contracts.ts:22-55](file://packages/oauth-lease-protocol/src/contracts.ts#L22-L55)
- [lease-broker.ts:140-166](file://packages/mcode-tools-host/src/lease-broker.ts#L140-L166)
- [lease-broker.ts:84-139](file://packages/mcode-tools-host/src/lease-broker.ts#L84-L139)

#### status 请求

`status` 不需要任何凭证。Broker 调用 `getCredentialFreeStatus(session.getStatus())`，并将 `status`、`generation` 及可选的 `expiresAtMs` 写回。此操作不应返回 Access Token，也不应触发强身份流程。

#### lease 请求

`lease` 请求需要 `minValidityMs`，并最终转换为：

```json
{
  "method": "lease",
  "accessToken": "<宿主持有的短期令牌>",
  "expiresAtMs": <毫秒级到期时间>,
  "generation": <当前身份代数>,
  "audience": "agent-backend",
  "scopes": ["agent.default"]
}
```

#### unauthorized 请求

当上层会话检测到本地身份不再有效时，可发送 `unauthorized`，附带导致失效的 `generation`。Broker 随后调用 `session.handleUnauthorized(generation)`，并把 `retry` 或 `logout` 转回给客户端。

### epoch 与 requestEpoch 一致性检查

每个 `acquireLease` 请求在入口处记录 `requestEpoch = epoch`。后续每个异步阶段都会再次调用 `assertRequestCurrent(requestEpoch)`。

- `disposed` 变为真时，所有请求返回 `BROKER_UNAVAILABLE`。
- `epoch` 被 `invalidate()` 递增时，历史 `requestEpoch` 不再匹配，返回 `AUTH_REQUIRED`。
- 身份登出或 `admissionOpen` 被关闭时同样返回 `AUTH_REQUIRED`。

这个设计确保旧的请求不会因为 Watch 延迟、微任务调度或网络往返而继续使用已失效的身份上下文。

### 内存缓存与共享 fence

第一次缓存成功后，Broker 不会立即把相同租约返回给下一个请求，而是执行以下检查：

1. 确认没有并发 `inFlight`。
2. 确认仍处于准入窗口。
3. 确认缓存租约的 `generation` 不低于 `minimumGeneration` 和不低于 `pendingGeneration`。
4. 调用 `waitForLease(session.getStatus(), remaining())` 等待真实状态。
5. 重新比较 `cachedLease` 引用、身份状态、`generation` 与可用性。

这避免了“内存中仍是旧租约、远端已经完成刷新”的一致性问题。测试覆盖了刷新中、已登出、刷新失败等场景。

### 25 秒 `leaseWaitTimeoutMs` 上界

初始参数校验阻止超时参数大于 25 秒。运行时还维护基于 `performance.now()` 的 `deadline`。每次循环与 `acquireLease` 主路径都使用剩余时间。

等待由 `Promise.race(promise, timeout)` 实现。超时构造的错误具有：

- `AuthLeaseProtocolError` 错误码 `BROKER_UNAVAILABLE`。
- `cause.code === 'AUTH_LEASE_WAIT_TIMEOUT'`。
- `cause.message` 描述认证凭据等待超时。

超时只结束等待方，不会取消仍在进行的 `loadValidatedLease`。被放弃的请求最终通过 `.finally(() => inFlight = undefined)` 释放锁。

### `inFlight` 并发去重

第一个 `lease` 请求会设置 `inFlight`。其底层 Promise 完成或失败后会清理引用。多个同时到达的 `lease` 请求共享同一个 Promise，从而避免重复读取、刷新或旋转凭证。

当存在 `inFlight` 时，简单内存缓存也会被跳过，因为可能有另一个请求已经占用了刷新窗口。

### 两轮 `acquireLease` 重试

`acquireLease` 支持最多两次尝试：

| 阶段 | 行为 |
|---|---|
| 第一次 | 读取或启动 `inFlight` 请求，并用 `remaining()` 进行轮询式等待 |
| 第二次 | 如果上次租约无法满足更严格的 `minValidityMs`，再发起一次以更高有效性为目标的操作 |
| 终止 | 达到超时、身份过期或被拒绝时返回 `BROKER_UNAVAILABLE` 或 `AUTH_REQUIRED` |

循环条件还会根据 `current.minValidityMs >= minValidityMs` 停止继续升级。这样可以避免更低效用的请求不断推动更高强度刷新。

### 错误分支

| 错误码 | 触发条件 | 恢复建议 |
|---|---|---|
| `AUTH_REQUIRED` | epoch 不一致、已登出、`generation` 低于 floor、凭证流返回受限错误并映射到登出态、租约无效 | 按 `handleUnauthorized` 结果重试或退出 |
| `BROKER_UNAVAILABLE` | `disposed`、`remaining() <= 0`、Watch 尚未就绪、wait 超时 | 由上层重试并重新建立 Broker 连接 |
| `CAPABILITY_REJECTED` | `capability` 与 `capabilityFile` 内容不匹配 | 检查能力文件是否被其他 Broker 覆盖 |
| `PROTOCOL_MISMATCH` | 版本号不为 1 | 升级客户端或服务端 |
| `INTERNAL_ERROR` | 租约受众、作用域格式不符合断言 | 排查 `session.getAccessToken` 返回值 |

`loadLease` 会把 `AUTH_REQUIRED`、`AUTH_SCOPE_UPGRADE_REQUIRED`、`AUTH_RESOURCE_CONTRACT_MISMATCH` 三类底层凭证错误合并为统一的 `AUTH_REQUIRED`，同时保留原始 `cause` 以便诊断。其他 I/O 异常向上抛出并由 server frame 包装为 `INTERNAL_ERROR`。

### 租约返回结构

服务端最终返回的租约包含固定客户端契约：

| 字段 | 值 |
|---|---|
| `accessToken` | 由 `session.getAccessToken` 返回的短期令牌 |
| `expiresAtMs` | 毫秒时间戳 |
| `generation` | 身份代数 |
| `audience` | `'agent-backend'` |
| `scopes` | `['agent.default']` |

服务端对 `assertFixedLease` 的校验保证了下游服务不会收到意外扩大或缩小的作用域集合。

```mermaid
sequenceDiagram
    participant Client as "OAuth 租约客户端"
    participant Server as "NodeAuthLeaseServer"
    participant Broker as "handleRequest"
    participant Session as "McodeToolsHostAuthSession"

    Client->>Server: status 请求
    Server->>Broker: 校验 capability
    Broker->>Session: getStatus()
    Session-->>Broker: 快照
    Broker-->>Client: status 结果

    Client->>Server: lease 请求
    Server->>Broker: 校验 capability
    Broker->>Broker: acquireLease(minValidityMs)
    Broker->>Session: getAccessToken(minValidityMs)
    Session-->>Broker: 固定受众与作用域的租约
    Broker-->>Client: accessToken、expiresAtMs、generation、audience、scopes

    Client->>Server: unauthorized 请求
    Broker->>Session: handleUnauthorized(generation)
    Session-->>Broker: retry 或 logout
    Broker-->>Client: unauthorized 动作
```

**图表来源**
- [lease-broker.ts:140-166](file://packages/mcode-tools-host/src/lease-broker.ts#L140-L166)
- [lease-broker.ts:84-139](file://packages/mcode-tools-host/src/lease-broker.ts#L84-L139)
- [node-server.ts:91-128](file://packages/oauth-lease-protocol/src/node-server.ts#L91-L128)
- [contracts.ts:22-115](file://packages/oauth-lease-protocol/src/contracts.ts#L22-L115)

**章节来源**
- [lease-broker.ts:41-200](file://packages/mcode-tools-host/src/lease-broker.ts#L41-L200)
- [lease-broker.ts:201-385](file://packages/mcode-tools-host/src/lease-broker.ts#L201-L385)
- [contracts.ts:60-115](file://packages/oauth-lease-protocol/src/contracts.ts#L60-L115)
- [node-server.ts:20-128](file://packages/oauth-lease-protocol/src/node-server.ts#L20-L128)
- [lease-broker.test.ts:56-180](file://packages/mcode-tools-host/test/unit/lease-broker.test.ts#L56-L180)

## 宿主进程接入示例

在宿主进程中创建 Broker 的最小步骤如下：

1. 准备 `dataDir`。
2. 构造 `McodeToolsHostAuthSession`，实现四个方法。
3. 调用 `startMcodeToolsAuthLeaseBroker(options)`。
4. 将 `endpoint` 与 `capabilityFile` 交给 `@mavis/oauth-lease-protocol` 客户端。
5. 向远端服务转发 `status`、`lease`、`unauthorized` 请求。
6. 程序退出前调用 `dispose()`。

示例中的典型流程：

```mermaid
sequenceDiagram
    participant Host as "宿主进程"
    participant Broker as "startMcodeToolsAuthLeaseBroker"
    participant Session as "宿主认证会话"
    participant Client as "OAuth 租约客户端"

    Host->>Session: 初始化会话
    Host->>Broker: startMcodeToolsAuthLeaseBroker
    Broker->>Host: endpoint、capabilityFile
    Host->>Client: createNodeAuthLeaseClient
    Client->>Host: getStatus
    Host->>Broker: 协议 status
    Broker->>Session: getStatus
    Session-->>Host: 快照
    Host-->>Client: 返回状态
    Client->>Host: getLease(minValidityMs)
    Host->>Broker: 协议 lease
    Broker->>Session: getAccessToken(minValidityMs)
    Session-->>Host: 短期租约
    Host-->>Client: 返回租约
```

此处的 `host` 进程承担三个职责：

- 持有真实的认证凭据。
- 将协议请求桥接到本地 Broker。
- 将 Broker 成功结果转发给上游调用方。

`handleUnauthorized` 返回 `retry` 时应引导重新协商身份，返回 `logout` 时应结束当前身份会话并提示重新登录。

**章节来源**
- [index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [lease-broker.ts:35-47](file://packages/mcode-tools-host/src/lease-broker.ts#L35-L47)
- [lease-broker.ts:140-180](file://packages/mcode-tools-host/src/lease-broker.ts#L140-L180)

## 依赖关系分析

```mermaid
graph TB
    HostApp["宿主应用"] --> HostBroker["startMcodeToolsAuthLeaseBroker"]
    HostBroker --> Endpoint["allocateBrokerEndpoint"]
    Endpoint --> ProtocolEndpoint["@mavis/oauth-lease-protocol<br/>resolveAuthLeaseEndpoint"]
    Endpoint --> RuntimeDir["createPrivateBrokerInstance"]
    HostBroker --> Server["startNodeAuthLeaseServer"]
    Server --> Codec["协议编解码与能力校验"]
    HostBroker --> Session["McodeToolsHostAuthSession"]
    HostBroker --> Contracts["Broker 契约类型"]
    Session --> Identity["宿主认证实现"]
```

**图表来源**
- [index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)
- [endpoints.ts:1-82](file://packages/oauth-lease-protocol/src/endpoints.ts#L1-L82)
- [node-server.ts:1-90](file://packages/oauth-lease-protocol/src/node-server.ts#L1-L90)

Broker 模块向 `@mavis/oauth-lease-protocol` 依赖：

- 协议版本与常量。
- `AuthLeaseRequest`、`AuthLeaseSuccessResult`、`AuthLeaseProtocolError`。
- `startNodeAuthLeaseServer`。
- `resolveAuthLeaseEndpoint`、`AuthLeaseEndpoint`。

被 Broker 使用的宿主端类型位于 `mcode-tools-host` 自身：

- `McodeToolsAccessTokenLease`
- `McodeToolsAuthStatusSnapshot`
- `McodeToolsHostAuthSession`
- `McodeToolsAuthLeaseBroker`

这些类型没有被上游导出成外部 API，仅作为宿主集成点。

**章节来源**
- [index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [contracts.ts:1-27](file://packages/mcode-tools-host/src/contracts.ts#L1-L27)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)

## 性能与可靠性特征

- **内存首读**：已有可用租约时可直接返回，减少网络与凭证 I/O。
- **并发归并**：`inFlight` 保证同一刷新周期不被多个租约请求同时推进。
- **共享栅栏**：即使命中缓存，也要用真实状态重新对齐，避免 stale 租约泄露。
- **轮询等待**：`performance.now()` 倒计时配合 `Promise.race`，使 `leaseWaitTimeoutMs` 成为全局上界。
- **有限重试**：最多两轮的 `acquireLease` 足以在低竞争场景获得更优租约。
- **资源集中回收**：`dispose()` 统一关闭服务器、清理能力文件并调用 `endpoint.cleanup()`。
- **框架级连接约束**：默认空闲超时为 30 秒，最大连接数 32，单连接最大请求数 256。
- **帧大小限制**：协议最大帧为 64 KiB，防止大 payload 占用过多内存。

需要注意的是，`inFlight` 只属于单个 Broker 进程。如果上层为同一路径创建了多个 Broker，它们各自维护独立的缓存与并发锁。`isolateInstance` 主要保障不同实例的 socket 位置与能力文件分离。

[本节提供通用指导，不直接分析具体源码文件]

## 故障诊断与恢复

### Broker 连接失败

症状包括 `BROKER_UNAVAILABLE`、`CAPABILITY_REJECTED`、`PROTOCOL_MISMATCH` 或底层监听失败。

排查顺序：

1. 确认 `endpoint` 仍可被客户端访问。
2. 检查 `capabilityFile` 是否存在、未被其他进程删除。
3. 检查能力内容与 `capabilityFile` 中的内容是否一致。
4. 检查端口已被释放，避免旧节点残留。
5. 若发生在初始化期间，捕获异常后重新启动 `startMcodeToolsAuthLeaseBroker`，不要复用已损坏的对象。

`startNodeAuthLeaseServer` 在未指定 `idleTimeoutMs`、`maxConnections`、`maxRequestsPerConnection` 时使用默认保守上限。连接数与请求数耗尽时新连接会被销毁。

### Unix socket 路径过长

Linux 上允许的 socket path 最大长度为 UTF-8 编码后 107 字节；macOS 等类 Unix 环境为 103 字节。测试使用虚拟 home 目录与超长 profile 目录验证了自动重定位行为。

恢复建议：

- 缩短 `dataDir` 层级。
- 移动 `dataDir` 使其父目录位于较短路径。
- 设置 `isolateInstance`，主动使用唯一 `mt-` 实例目录。
- 避免 `/tmp`、`TMPDIR` 成为唯一备选，因为实现明确使用 home 下的 `~/.minimax/run`。

注意测试还校验了 UTF-8 多字节字符按字节而非字符计数，并且最终 endpoint 目录应为 `0700`，能力文件和 socket 文件应为 `0600`。

### 0700 权限校验失败

非 Windows 平台会对 Broker 根目录执行 `0700` 权限校验。若目录属主不是当前用户，或非严格 `0700`，`ensurePrivateBrokerDirectory` 会抛出错误。

恢复建议：

- 移除 `.` 以外的他人读写位。
- 修复目录属主为当前进程用户。
- 删除被符号链接指向的非自身目录。
- 删除冲突的临时文件或能力文件后重试。

### 租约过期

租约由 `expiresAtMs` 控制寿命。上层服务也应自行校验过期，不能只依赖 Broker 轮询。常见原因包括：

- `expiresAtMs` 早于当前请求时间。
- 服务端会话已失效。
- `generation` 已上升，但缓存仍使用旧租约。
- 长时间无活动导致 Watch 回调未刷新状态。

恢复流程为重新请求 `status`，如仍需令牌则再次调用 `lease`；若返回 `unauthorized`，则执行重试或注销。

### 进程退出后 capability 残留

Broker 的 `removeEndpointFiles()` 先删除能力文件，再调用 `endpoint.cleanup()`。非私有实例会保留用户数据目录；私有实例会递归删除实例目录。

异常情况下的清理保证：

- 监听成功后 `dispose()` 清理 socket、能力文件和实例目录。
- 能力文件创建失败时会删除临时文件。
- 监听后 watch 初始化失败时会关闭服务器并删除运行时目录。
- 首次原子写入能力失败也不会把半产物留在能力目标文件中。

若仍发现残留文件，应在应用退出钩子外补充健壮回收：

1. 读取当前 `capabilityFile`。
2. 检查进程或套接字仍存活。
3. 删除孤立能力文件与对应 socket 文件。
4. 仅在确认为私有实例时删除实例目录。
5. 对长 profile 场景特别关注 `~/.minimax/run` 下的 `mt-*` 目录。

### 凭据 I/O 错误与错误掩码

当 `getAccessToken` 抛出非限定的错误时，Broker 会尝试读取 `status`：

- 若底层错误包含受限代码，或当前状态为注销态，映射为 `AUTH_REQUIRED`。
- 若状态读取也失败，则返回 `INTERNAL_ERROR`。
- 普通 I/O 异常不会被误转为 `AUTH_REQUIRED`。

带诊断信息的错误会通过 `authFailureFields` 打印 requestId、method、pid 和部分结构化上下文，但不记录敏感 token、文件路径和刷新密钥。测试覆盖了权限、errno、syscall、retryCount 等字段的输出期望。

```mermaid
stateDiagram-v2
    [*] --> 就绪
    就绪 --> 服务中 : "接收请求"
    服务中 --> 服务中 : "status 返回快照"
    服务中 --> 服务中 : "lease 命中内存租约并再次验证"
    服务中 --> 服务中 : "inFlight 并发去重"
    服务中 --> 服务中 : "轮询等待 refresh 或登录"
    服务中 --> 等待超时 : "leaseWaitTimeoutMs 耗尽"
    等待超时 --> 待关闭
    服务中 --> 待关闭 : "dispose"
    待关闭 --> [*]
```

**图表来源**
- [lease-broker.ts:140-200](file://packages/mcode-tools-host/src/lease-broker.ts#L140-L200)
- [lease-broker.ts:300-385](file://packages/mcode-tools-host/src/lease-broker.ts#L300-L385)

**章节来源**
- [broker-endpoint.test.ts:28-146](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts#L28-L146)
- [lease-broker-long-path.test.ts:37-187](file://packages/mcode-tools-host/test/unit/lease-broker-long-path.test.ts#L37-L187)
- [lease-broker.test.ts:80-200](file://packages/mcode-tools-host/test/unit/lease-broker.test.ts#L80-L200)
- [lease-broker.ts:201-385](file://packages/mcode-tools-host/src/lease-broker.ts#L201-L385)
- [runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)

## 总结

Broker 端点与 OAuth 租约协议共同实现了一个最小可信边界：

- `allocateBrokerEndpoint` 在 Unix socket 限制内尽可能保留原始 profile 路径；路径过长或启用实例隔离时创建受限私有目录。
- `McodeToolsAuthLeaseBroker` 将 `endpoint`、`capabilityFile` 与 `dispose()` 绑定，形成可控生命周期。
- `McodeToolsHostAuthSession` 屏蔽真实凭据细节，只暴露状态、短租约、未授权动作和状态订阅。
- `lease` 流程通过 epoch、`requestEpoch`、`inFlight`、内存缓存和真实状态栅栏保证安全性与并发稳定性。
- `leaseWaitTimeoutMs` 的最大值为 25 秒，既防止无限阻塞，又不会提前取消已在执行的凭证获取。
- 两轮 `acquireLease` 能在多数低竞争场景稳定获得足够有效期的租约。
- 失败分类清晰：`AUTH_REQUIRED` 表示身份层问题，`BROKER_UNAVAILABLE` 表示 Broker 或服务期不可用，`CAPABILITY_REJECTED` 表示凭据能力不一致。
- 权限、路径长度、能力文件与进程退出后的残留文件都有显式校验与清理路径。

集成时应坚持最小原则：宿主持有凭据，子进程只持有短命租约；调用方自行监控 `expiresAtMs` 与 `generation`；Broker 连接失败时优先重试并重建，而非反复传递旧端点。