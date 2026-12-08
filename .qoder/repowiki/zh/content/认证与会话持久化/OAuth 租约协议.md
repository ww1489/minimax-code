# OAuth 租约协议

<cite>
**本文档引用的文件**
- [contracts.ts](file://packages/oauth-lease-protocol/src/contracts.ts)
- [codec.ts](file://packages/oauth-lease-protocol/src/codec.ts)
- [endpoints.ts](file://packages/oauth-lease-protocol/src/endpoints.ts)
- [node-client.ts](file://packages/oauth-lease-protocol/src/node-client.ts)
- [node-server.ts](file://packages/oauth-lease-protocol/src/node-server.ts)
- [index.ts](file://packages/oauth-lease-protocol/src/index.ts)
- [lease-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts)
- [auth-failure.ts](file://packages/mcode-tools-host/src/auth-failure.ts)
- [broker-endpoint.test.ts](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts)
- [lease-broker-long-path.test.ts](file://packages/mcode-tools-host/test/unit/lease-broker-long-path.test.ts)
</cite>

## 目录

1. [概述](#概述)
2. [项目结构](#项目结构)
3. [协议常量与数据帧](#协议常量与数据帧)
4. [三类请求与响应结构](#三类请求与响应结构)
5. [客户端实现](#客户端实现)
6. [服务端与租约中介](#服务端与租约中介)
7. [Unix Socket 路径与实例隔离](#unix-socket-路径与实例隔离)
8. [端到端调用流程](#端到端调用流程)
9. [依赖关系分析](#依赖关系分析)
10. [性能与超时特性](#性能与超时特性)
11. [故障排查指南](#故障排查指南)
12. [结论](#结论)

## 概述

OAuth 租约协议用于子进程向桌面主机请求短期访问令牌。子进程包括工具宿主、browser program worker 和 MCP connector。该设计不要求这些进程持有长期 refresh token，而是通过一个由桌面主机进程提供的本地 socket 或命名管道，换取有限有效期的 accessToken、过期时间和安全 generation。

核心安全边界包括：

| 保护项 | 说明 |
|---|---|
| 协议版本 | `AUTH_LEASE_PROTOCOL_VERSION = 1`，不支持向后协商 |
| 最大帧大小 | 单个 JSON 帧不超过 `64KB` |
| 最小有效期上限 | `minValidityMs` 默认不能超过 `300s` |
| Capability 校验 | 客户端能力文件必须是恰好 43 位 Base64url 字符 |
| 时间常量比较 | 服务端使用 `timingSafeEqual` 比较 capability |
| 能力文件权限 | Unix 下读取侧要求额外位为 0，写入侧使用 `0o600` |
| request id 约束 | 非空、最多 128 字符，并匹配 `[A-Za-z0-9._:-]+` |
| 请求密钥数量 | 每条请求使用严格白名单字段校验 |

本章节从协议常量、请求类型、错误码、客户端、服务端以及 broker 缓存策略逐步展开，并在最后给出端到端调用示例和常见问题定位方法。

## 项目结构

OAuth 租约协议以独立包形式发布在 `packages/oauth-lease-protocol`，而实际运行时的 broker 实现位于 `packages/mcode-tools-host`。两类代码的职责划分如下。

```mermaid
graph TB
    Client["子进程<br/>工具宿主 / Browser Worker / MCP Connector"] --> ProtocolClient["协议客户端<br/>createNodeAuthLeaseClient"]
    ProtocolClient --> FrameCodec["帧编解码器<br/>encodeAuthLeaseFrame / AuthLeaseFrameDecoder"]
    ProtocolClient --> Contracts["协议契约<br/>request、response、error code"]
    ProtocolClient --> Transport["TCP / Named Pipe / Unix Socket"]
    Transport --> Server["协议服务器<br/>startNodeAuthLeaseServer"]
    Server --> Broker["租约中介<br/>startMcodeToolsAuthLeaseBroker"]
    Broker --> Endpoint["Broker 端点分配<br/>allocateBrokerEndpoint"]
    Broker --> Session["认证会话<br/>getStatus / getAccessToken / handleUnauthorized"]
```

**图表来源**
- [node-client.ts:1-251](file://packages/oauth-lease-protocol/src/node-client.ts#L1-L251)
- [codec.ts:1-57](file://packages/oauth-lease-protocol/src/codec.ts#L1-L57)
- [contracts.ts:1-328](file://packages/oauth-lease-protocol/src/contracts.ts#L1-L328)
- [node-server.ts:1-177](file://packages/oauth-lease-protocol/src/node-server.ts#L1-L177)
- [lease-broker.ts:1-385](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L385)
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)

协议包对外导出统一入口，避免调用方直接依赖内部模块。消费方应导入 `createNodeAuthLeaseClient`、`resolveAuthLeaseEndpoint`、`AUTH_LEASE_PROTOCOL_VERSION`、`AUTH_LEASE_MAX_FRAME_BYTES`、`AUTH_LEASE_MAX_MIN_VALIDITY_MS`，以及 `AuthLeaseProtocolError`。

**小节来源**
- [index.ts:1-5](file://packages/oauth-lease-protocol/src/index.ts#L1-L5)

## 协议常量与数据帧

### 版本与尺寸常量

| 常量名 | 值 | 作用 |
|---|---|---|
| `AUTH_LEASE_PROTOCOL_VERSION` | `1` | 所有请求和响应的 `version` 字段必须等于该值 |
| `AUTH_LEASE_PACKAGE_NAME` | `@mavis/oauth-lease-protocol` | 包标识信息 |
| `AUTH_LEASE_AUDIENCE` | `agent-backend` | 成功 lease 响应中的固定 audience |
| `AUTH_LEASE_SCOPES` | `['agent.default']` | 成功 lease 响应中的固定 scope |
| `AUTH_LEASE_MAX_FRAME_BYTES` | `64 * 1024` | 单帧载荷最大字节数 |
| `AUTH_LEASE_MAX_MIN_VALIDITY_MS` | `5 * 60 * 1000` | `minValidityMs` 的最大允许值 |

注意文档目标中描述的“`minValidityMs` 上限 `300s`”与实际源文件不一致。当前实现的上限是 `300,000` 毫秒，即 `5` 分钟，而不是 `300` 秒。

### 帧格式

所有数据帧采用二进制长度前缀加 UTF-8 JSON 载荷。编码侧先执行 JSON 序列化；序列化失败、载荷为空或超过 `64KB` 时抛出 `INVALID_REQUEST`。解码器逐帧解析：

1. 至少读取 4 字节大端无符号整数作为载荷长度。
2. 长度为零或超过 `64KB` 时清空缓冲并报错。
3. 完整帧未到达时返回已解析帧，继续累积后续数据。
4. 缓冲区增长到超过一帧最大尺寸时，拒绝输入。
5. JSON 解析失败时清空缓冲并报错。

这种设计允许一次 socket 读取包含多个请求或响应，同时确保恶意长度字段不会无限扩张内存。

```mermaid
flowchart TD
    Start["收到二进制数据块"] --> Concat["追加到内部缓冲"]
    Concat --> HasHeader{"缓冲中有 4 字节帧头？"}
    HasHeader -->|否| WaitMore["等待更多数据"]
    HasHeader -->|是| ReadLength["读取载荷长度"]
    ReadLength --> LengthValid{"长度为正且小于等于 64KB？"}
    LengthValid -->|否| ClearAndReject["清空缓冲并报错"]
    LengthValid -->|是| FrameComplete{"帧已完整？"}
    FrameComplete -->|否| ReturnPartial["返回已有帧"]
    FrameComplete -->|是| ParseJson["解析 JSON"]
    ParseJson --> ParseSuccess{"JSON 合法？"}
    ParseSuccess -->|是| Append["加入待返回帧列表"]
    ParseSuccess -->|否| ClearAndReject
    Append --> CheckMore{"还有完整帧？"}
    CheckMore -->|是| ReadLength
    CheckMore -->|否| ReturnAll["返回全部已解析帧"]
```

**图表来源**
- [codec.ts:1-57](file://packages/oauth-lease-protocol/src/codec.ts#L1-L57)

**小节来源**
- [codec.ts:1-57](file://packages/oauth-lease-protocol/src/codec.ts#L1-L57)
- [contracts.ts:1-30](file://packages/oauth-lease-protocol/src/contracts.ts#L1-L30)

## 三类请求与响应结构

协议仅定义三种业务方法：`status`、`lease`、`unauthorized`。

### 通用字段规则

| 字段 | 类型 | 约束 |
|---|---|---|
| `version` | `number` | 必须为 `1` |
| `requestId` | `string` | 非空、最多 128 字符、匹配 `[A-Za-z0-9._:-]+` |
| `capability` | `string` | 必须匹配 `/^[A-Za-z0-9_-]{43}$/` |
| `method` | `'status' \| 'lease' \| 'unauthorized'` | 决定请求结构 |

### status 请求与响应

`status` 不获取 token，只查询当前认证状态和 credential 的 generation。这是低权限检查的理想入口，例如界面展示登录态。

```text
请求
{
  "version": 1,
  "requestId": "...",
  "capability": "...43位Base64url字符串...",
  "method": "status"
}

成功响应
{
  "version": 1,
  "requestId": "...",
  "ok": true,
  "result": {
    "method": "status",
    "status": "...",
    "generation": 3,
    "expiresAtMs": 1234567890123
  }
}
```

`status` 可能返回 `anonymous`、`authorizing`、`authenticated`、`refreshing`、`scope_upgrade_required`、`logging_out`、`logout_pending`、`expired`、`error`。成功响应还允许可选 `expiresAtMs`。

### lease 请求与响应

`lease` 表示“请提供一个可使用的短期访问令牌”。客户端提供 `minValidityMs`，服务端保证返回的有效时长满足或优于该要求。

```text
请求
{
  "version": 1,
  "requestId": "...",
  "capability": "...43位Base64url字符串...",
  "method": "lease",
  "minValidityMs": 60000
}

成功响应
{
  "version": 1,
  "requestId": "...",
  "ok": true,
  "result": {
    "method": "lease",
    "accessToken": "...",
    "expiresAtMs": 1234567890123,
    "generation": 3,
    "audience": "agent-backend",
    "scopes": ["agent.default"]
  }
}
```

响应中的 `audience` 和 `scopes` 是协议级固定值，不应被服务端替换或扩展。`accessToken` 不能为空且最长不超过 `32KB`。

### unauthorized 请求与响应

当后端返回 401 时，客户端发送 `unauthorized`。服务端据此放弃当前 credential，并向顶层会话询问用户应重试还是注销。

```text
请求
{
  "version": 1,
  "requestId": "...",
  "capability": "...43位Base64url字符串...",
  "method": "unauthorized",
  "generation": 3
}

成功响应
{
  "version": 1,
  "requestId": "...",
  "ok": true,
  "result": {
    "method": "unauthorized",
    "action": "retry"
  }
}
```

`action` 只接受 `'retry'` 或 `'logout'`。发送成功后，broker 会调用 `invalidate()`，使内存缓存失效。

```mermaid
sequenceDiagram
    participant Client as "租约客户端"
    participant Server as "协议服务器"
    participant Broker as "租约中介处理器"
    participant Session as "认证会话"

    Client->>Server: "lease{ minValidityMs }"
    Server->>Broker: "handleRequest(lease)"
    Broker->>Session: "getAccessToken(minValidityMs)"
    alt 获取成功
        Session-->>Broker: "accessToken + expiresAtMs + generation"
        Broker-->>Server: "AuthLeaseResult"
        Server-->>Client: "ok response"
    else 失败或需要重新认证
        Broker-->>Server: "AUTH_REQUIRED"
        Server-->>Client: "ok response"
    end

    Client->>Server: "unauthorized{ generation }"
    Server->>Broker: "handleRequest(unauthorized)"
    Broker->>Broker: "invalidate()"
    Broker->>Session: "handleUnauthorized(generation)"
    Session-->>Broker: "retry 或 logout"
    Broker-->>Server: "UnauthorizedResult"
    Server-->>Client: "ok response"
```

**图表来源**
- [contracts.ts:60-200](file://packages/oauth-lease-protocol/src/contracts.ts#L60-L200)
- [lease-broker.ts:180-230](file://packages/mcode-tools-host/src/lease-broker.ts#L180-L230)

**小节来源**
- [contracts.ts:60-200](file://packages/oauth-lease-protocol/src/contracts.ts#L60-L200)
- [contracts.ts:201-328](file://packages/oauth-lease-protocol/src/contracts.ts#L201-L328)

### 错误码

| 错误码 | 含义 | 典型触发位置 |
|---|---|---|
| `AUTH_REQUIRED` | 桌面认证缺失或被要求重新认证 | credential 无效、签名已过期、会话退出 |
| `BROKER_UNAVAILABLE` | broker 不可用、连接失败或请求等待超时 | 网络连接中断、timeout、资源释放 |
| `CAPABILITY_REJECTED` | 客户端 capability 与服务端预期不一致 | capability 随机字符串不匹配 |
| `PROTOCOL_MISMATCH` | `version` 不符合 `AUTH_LEASE_PROTOCOL_VERSION` | 客户端或服务端协议升级 |
| `INVALID_REQUEST` | 字段非法、键数量不对、JSON 无法解析 | 请求校验、能力校验、结果解析 |
| `INTERNAL_ERROR` | 内部凭证约束或意外异常 | broker 内部结果校验失败 |

客户端收到的任何 `ok === false` 响应都会转换成带 `code` 的 `AuthLeaseProtocolError`。此外，未匹配请求、超时、写失败和网络事件都会按约定映射到可用错误码。

**小节来源**
- [contracts.ts:40-75](file://packages/oauth-lease-protocol/src/contracts.ts#L40-L75)
- [contracts.ts:75-140](file://packages/oauth-lease-protocol/src/contracts.ts#L75-L140)

## 客户端实现

### createNodeAuthLeaseClient

客户端构造时必须传入：

| 选项 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `endpoint` | 是 | — | Unix socket、Windows named pipe 或 TCP 地址 |
| `capabilityFile` | 是 | — | 存放 43 位 Base66url capability 的文件 |
| `connectTimeoutMs` | 否 | `5000` | 建立连接超时（毫秒） |
| `requestTimeoutMs` | 否 | `10000` | 单个请求响应超时（毫秒） |

构造函数会通过 `assertAuthLeaseClientEndpoint` 验证 endpoint 与 capability 文件布局。Linux 上要求两者共享同一 `run` 目录，并且文件名必须符合协议约定。Windows 命名管道要求后缀为 16 位十六进制 digest。

能力文件读取具有以下行为：

1. Linux/macOS 下先用 `stat` 检查额外权限位；若不为 0 则拒绝。
2. 用 UTF-8 读取内容并去除空白。
3. 强制匹配 43 位 Base64url 字符集。
4. 任何异常都会被转换回 `BROKER_UNAVAILABLE`，避免泄露敏感路径。

```mermaid
classDiagram
    class NodeAuthLeaseClient {
        -Map pending
        -Socket socket
        -Promise connectionPromise
        -string capability
        -boolean closed
        +getStatus() Promise~AuthLeaseStatusResult~
        +getLease(minValidityMs) Promise~AuthLeaseResult~
        +handleUnauthorized(generation) Promise~AuthLeateUnauthorizedResult~
        +close() void
    }

    class PendingRequest {
        +expectedMethod string
        +resolve(result)
        +reject(error)
        +timer Timeout
    }

    class AuthLeaseFrameDecoder {
        +push(chunk) unknown[]
        +bufferedBytes number
    }

    NodeAuthLeaseClient --> PendingRequest : "维护等待队列"
    NodeAuthLeaseClient --> AuthLeaseFrameDecoder : "解析入站帧"
```

**图表来源**
- [node-client.ts:1-200](file://packages/oauth-lease-protocol/src/node-client.ts#L1-L200)
- [codec.ts:24-57](file://packages/oauth-lease-protocol/src/codec.ts#L24-L57)

### connect 与 ensureConnected

首次调用任何接口时，客户端会建立连接。第二次调用复用同一个 socket，并复用已加载的 capability。连接期间如果创建或加载能力失败，会销毁 socket 并抛出 `BROKER_UNAVAILABLE`。

`ensureConnected` 避免了并发重复建立 socket：

1. 若现有 socket 未销毁，直接返回。
2. 若已有连接 promise，则 await 相同 promise。
3. 否则发起新连接并缓存 promise。
4. 连接完成后加载 capability 文件。
5. 无论成功失败都重置 `connectionPromise`。

### 请求与 pending Map

每个出站请求都会：

1. 生成新的 `randomUUID()`。
2. 将 `{ expectedMethod, resolve, reject, timer }` 写入 `pending`。
3. 启动 `requestTimeoutMs` 定时器。
4. 写入 socket。
5. 网络写失败时删除 entry 并取消定时器。

响应处理阶段：

1. 尝试解析响应 JSON。
2. 用 `requestId` 查找 pending。
3. 找不到则忽略，防止陈旧响应污染新请求。
4. 清除定时器并删除 entry。
5. 若 `ok === false`，以对应 error code 拒绝。
6. 若 `result.method !== expectedMethod`，报 `INVALID_REQUEST`。
7. 否则解决返回值。

断开、错误、关闭、解码失败、超时等场景调用 `rejectPending`，遍历所有未完成任务并统一拒绝。这会触发上层 `BROKER_UNAVAILABLE` 或 `INVALID_REQUEST`。

### close 行为

调用 `close()` 后：

1. 设置 `closed = true`。
2. 立即销毁 socket。
3. 清空 capability。
4. 拒绝全部 pending 任务。
5. 之后直接抛出 `BROKER_UNAVAILABLE`。

```mermaid
flowchart TD
    Call["调用 getStatus / getLease / handleUnauthorized"] --> Closed{"客户端已关闭？"}
    Closed -->|是| RejectUnavailable["拒绝 BROKER_UNAVAILABLE"]
    Closed -->|否| Connect["ensureConnected"]
    Connect --> Request["构建 requestId 和请求对象"]
    Request --> Pending["写入 pending Map"]
    Pending --> Send["写入 socket"]
    Send --> Response{"收到响应？"}
    Response -->|是| Match["找到 requestId 并匹配 method"]
    Match --> Success["resolve 结果"]
    Response -->|否| Timeout{"超出 requestTimeoutMs？"}
    Timeout -->|是| RejectUnavailable
    Timeout -->|否| WaitResponse["等待数据或网络事件"]
```

**图表来源**
- [node-client.ts:46-200](file://packages/oauth-lease-protocol/src/node-client.ts#L46-L200)
- [node-client.ts:200-251](file://packages/oauth-lease-protocol/src/node-client.ts#L200-L251)

**小节来源**
- [node-client.ts:1-251](file://packages/oauth-lease-protocol/src/node-client.ts#L1-L251)
- [endpoints.ts:22-82](file://packages/oauth-lease-protocol/src/endpoints.ts#L22-L82)

## 服务端与租约中介

### startNodeAuthLeaseServer

服务端接收三个关键选项：`endpoint`、`capability`、`handler(request)`。它负责 socket/pipe 监听、连接数量、空闲超时、每连接请求计数和帧解析分发。

初始清理阶段：

1. 校验 `capability` 必须是 43 位 Base64url。
2. Windows named pipe 直接使用 `\.\pipe\...` 路径。
3. Unix path 创建父目录为 `0o700`。
4. 非 Windows 平台先把目录改为 `0o700`。
5. 强制移除旧 socket 文件。
6. 监听成功后把 socket 本身改为 `0o600`。

每个连接的生命周期：

| 阶段 | 行为 |
|---|---|
| 接受连接 | 数量达到上限时直接 destroy |
| 添加 socket | 记录活跃 socket |
| idleTimeout | 默认 30 秒 |
| maxRequestsPerConnection | 默认 256 |
| data | 解码帧并逐个派发 |
| decode failure | 销毁 socket |
| error/close | 从集合移除 |

每个帧首先尝试提取 `requestId`。如果原始帧没有合法的 `requestId`，服务端的 `extractRequestId` 返回 undefined，随后失败分支会销毁 socket，避免把未识别的数据放入错误响应。

对合法 `requestId`，失败会被转换为 `createAuthLeaseFailureResponse`。这样做可以让客户端保留 socket 并继续使用，前提是 `maxRequestsPerConnection` 未被超过。

```mermaid
flowchart TD
    Accept["接受新连接"] --> Count{"是否超过最大连接数？"}
    Count -->|是| Destroy["销毁 socket"]
    Count -->|否| Record["记录 socket 并设置空闲超时"]
    Record --> Receive["data 事件进入解码器"]
    Receive --> DecodeOk{"帧解码成功？"}
    DecodeOk -->|否| Destroy
    DecodeOk -->|是| Loop["逐帧递增计数器"]
    Loop --> MaxCheck{"超过每连接最大请求？"}
    MaxCheck -->|是| Destroy
    MaxCheck -->|否| Handle["extractRequestId"]
    Handle --> Valid{"requestId 有效？"}
    Valid -->|否| Destroy
    Valid -->|是| Parse["parseAuthLeaseRequest"]
    Parse --> Capability{"capability 匹配？"}
    Capability -->|否| Failure["返回 INVALID_REQUEST/CAPABILITY_REJECTED"]
    Capability -->|是| Dispatch["调用 handler"]
    Dispatch --> Response["encodeAuthLeaseFrame 写回"]
```

**图表来源**
- [node-server.ts:30-177](file://packages/oauth-lease-protocol/src/node-server.ts#L30-L177)

**小节来源**
- [node-server.ts:1-177](file://packages/oauth-lease-protocol/src/node-server.ts#L1-L177)

### McodeToolsAuthLeaseBroker

broker 暴露以下配置：

| 选项 | 默认值 | 约束 |
|---|---|---|
| `dataDir` | — | 必须为绝对路径 |
| `isolateInstance` | `false` | 控制是否为每次实例创建私有目录 |
| `session` | — | 提供认证状态、token 刷新、401 恢复 |
| `now` | `Date.now` | 便于测试有效性计算 |
| `logger` | 空日志 | 仅记录失败和生命周期 |
| `leaseWaitTimeoutMs` | `25000` | 必须为正整数，且不超过 25000 |

#### 内存缓存与 inFlight 合并

broker 维护一个简单但重要的缓存结构：

| 状态变量 | 作用 |
|---|---|
| `cachedLease` | 上次确认可用的 accessToken |
| `inFlight` | 正在进行但未完成的 token 刷新 |
| `epoch` | 会话或 broker 失效时递增 |
| `minimumGeneration` | 当前认证状态的最低可用 generation |
| `pendingGeneration` | 刷新态 reservation，防止其他请求误用旧 token |
| `admissionOpen` | 是否在拒绝新请求 |

`acquireLease` 的主要流程：

1. 记录 `requestEpoch` 与 deadline。
2. 若存在缓存、没有飞行中请求、准入开放、generation 高于地板值、且令牌可满足 `minValidityMs`，则走快速路径。
3. 快速路径最终仍会调用 `waitForLease(session.getStatus(), remaining())` 做外部围栏，防止内存缓存绕开其它进程的刷新竞争。
4. 若条件不成立，最多两次进入“共享获取”循环。
5. 通过 `getOrStartLeaseRequest` 合并多个同时刻的 `lease` 请求。
6. `finally` 仅在仍是当前条目时清空 `inFlight`。
7. 返回前先再次判断 `isUsableLease`。
8. 超期、epoch 变化、`admissionOpen` 变为 false 或请求被标记为 `pendingGeneration` 以上时抛出相应错误。

`getOrStartLeaseRequest` 是并发合并的关键：只要 `inFlight` 存在就返回同一个 promise，从而避免重复刷新。

#### epoch、pendingGeneration、minimumGeneration 失效判定

| 判定 | 结果 |
|---|---|
| `disposed` | `BROKER_UNAVAILABLE` |
| `requestEpoch !== epoch` | `AUTH_REQUIRED` |
| `admissionOpen === false` | `AUTH_REQUIRED` |
| `lease.generation < minimumGeneration` | `AUTH_REQUIRED` |
| `lease.generation < pendingGeneration` | `BROKER_UNAVAILABLE` |

订阅回调会更新：

- `statusRevision`。
- `pendingGeneration`：仅当状态为 `refreshing` 时设置为当前 generation。
- `minimumGeneration`：状态为 `authenticated` 或被签出时提高。
- `admissionOpen`：`anonymous`、`authorizing`、`logging_out`、`logout_pending`、`scope_upgrade_required` 会关闭准入。
- `invalidate()` 会在会话退出时被调用。
- `cachedLease` 会在 generation 落后或状态非 `authenticated` 时清空。

#### waitTimeoutMs

`waitTimeoutMs` 默认 `25000` 毫秒。它是客户端在 broker 侧的等待上限，用于限制排队或远端刷新请求的阻塞时间。超时后会抛出 `BROKER_UNAVAILABLE`，并把底层原因附加到 `cause.code === 'AUTH_LEASE_WAIT_TIMEOUT'`。

源码注释明确指出：这个超时只是限制 client 等待，不会取消或释放受保护的 Core commit。因此它不改变 token 刷新本身的生命周期语义。

#### admissionOpen 门控

退出状态会把 `admissionOpen` 设为 `false`。此时任何新的 `lease` 请求都会在 `assertRequestCurrent` 中收到 `AUTH_REQUIRED`，而不是静默进入长时间等待。这是一种防止退出态积压请求的行为保障。

```mermaid
flowchart TD
    Start["acquireLease(minValidityMs)"] --> Epoch["记录 requestEpoch 与 deadline"]
    Epoch --> CacheHit{"缓存满足全部条件？"}
    CacheHit -->|是| StatusFence["await waitForLease(getStatus)"]
    StatusFence --> StillValid{"仍满足缓存条件？"}
    StillValid -->|是| ReturnCached["返回缓存租赁"]
    StillValid -->|否| SharedGet["进入共享获取"]
    CacheHit -->|否| SharedGet
    SharedGet --> Deadline{"剩余时间不足？"}
    Deadline -->|是| Timeout["BROKER_UNAVAILABLE"]
    Deadline -->|是| InFlight["getOrStartLeaseRequest"]
    InFlight --> AwaitLease["await waitForLease"]
    AwaitLease --> Assert["assertRequestCurrent + assertLeaseCurrent"]
    Assert --> Usable{"isUsableLease ?"}
    Usable -->|是| ReturnLease["返回有效租约"]
    Usable -->|否| Retry{"最多再尝试一次？"}
    Retry -->|是| InFlight
    Retry -->|否| Timeout
```

**图表来源**
- [lease-broker.ts:70-200](file://packages/mcode-tools-host/src/lease-broker.ts#L70-L200)
- [lease-broker.ts:320-385](file://packages/mcode-tools-host/src/lease-broker.ts#L320-L385)

**小节来源**
- [lease-broker.ts:1-385](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L385)
- [auth-failure.ts:1-46](file://packages/mcode-tools-host/src/auth-failure.ts#L1-L46)

## Unix Socket 路径与实例隔离

### allocateBrokerEndpoint

Linux/macOS 下 unix socket 的 `sun_path` 有字节长度限制。实现使用：

- Linux：107 字节
- Darwin：103 字节

Windows named pipe 不受此 `sockaddr_un` 限制影响，因此 Windows 总是沿用 `resolveAuthLeaseEndpoint` 输出的命名管道。

`allocateBrokerEndpoint` 的核心逻辑：

1. 用原始 `dataDir` 计算 `original` endpoint。
2. 如果 `isolateInstance === false` 且不是 pipe，同时 UTF-8 字节数不超过系统限制，则直接返回原路径。
3. 否则尝试在原 capability 文件所在目录放置短实例目录。
4. 若仍然放不下，退回到 `$HOME/.minimax/run`。
5. 若 root 相对路径或仍放不下，抛出 “home directory is too long for an OAuth lease socket”。
6. 通过 `createPrivateBrokerInstance` 创建私有目录。
7. 返回新的 endpoint 与 capability 文件路径。
8. `cleanup()` 递归删除私有实例目录。

`isolateInstance` 打开后会产生两个安全性提升：

| 效果 | 说明 |
|---|---|
| 实例目录 | 每次启动生成独立目录 |
| capability | 使用独立随机值 |
| 生命周期 | `cleanup()` 删除该目录 |
| 并发 | 同一 profile 可同时拥有多个互不干扰的 broker |

### 长路径 home 目录处理

测试覆盖了超长中文 user name、超长 profile、太长的 home、symlink 根目录和临时目录限制。关键断言包括：

- 路径长度处于边界时不移动 socket。
- 超出字节预算时才迁移到 `$HOME/.minimax/run`。
- 始终使用 UTF-8 字节长度而非字符长度。
- `TMPDIR` 不影响迁移目标。
- 独立实例的目录名前缀符合 `mt-[A-Za-z0-9]{6}`。
- 第一次 `cleanup()` 后，其余实例的目录仍存在。
- Home 路径过深时抛出包含 “too long” 的错误。
- symlink 应用根目录不会被隐式改写。

```mermaid
flowchart TD
    Input["原始 dataDir"] --> Resolve["resolveAuthLeaseEndpoint"]
    Resolve --> CheckLimit{"UTF-8 字节长度 <= 系统限制？"}
    CheckLimit -->|是| Direct["直接返回原始 endpoint"]
    CheckLimit -->|否| TryRoot{"原 capability 根目录可放下实例名？"}
    TryRoot -->|是| UseOriginal["使用该目录下的 mt-XXXXXX"]
    TryRoot -->|否| UseHome{"$HOME/.minimax/run 可放下？"}
    UseHome -->|是| CreateInstance["创建随机实例目录"]
    UseHome -->|否| Fail["抛出 home 路径过长"]
    CreateInstance --> Output["返回新 endpoint、capabilityFile、cleanup"]
```

**图表来源**
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)

**小节来源**
- [broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [broker-endpoint.test.ts:1-146](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts#L1-L146)

## 端到端调用流程

### 第一阶段：初始化

```text
endpoint = resolveAuthLeaseEndpoint(dataDir, process.platform)
client = createNodeAuthLeaseClient(endpoint)
```

Linux 会得到 `unix` transport，endpoint 形如 `$DATA_DIR/run/mcode-auth-lease-v1.sock`。Windows 会得到 named pipe。

### 第二阶段：获取短期令牌

```text
lease = client.getLease(60000)
accessToken = lease.accessToken
expiresAtMs = lease.expiresAtMs
generation = lease.generation
```

`60000` 表示期望 token 至少还能使用 60 秒。服务端会优先返回满足要求的缓存 token；若无可用缓存，则通过 session 发起一次性刷新并合并后续等待请求。

### 第三阶段：调用后端

```text
response = await backendCall({
  Authorization: `Bearer ${accessToken}`,
  ...
})
```

调用方仍需自行管理 `expiresAtMs`。建议在即将过期或后端返回 401 后再走下一阶段。

### 第四阶段：处理 401

```text
if (response.status === 401) {
  action = await client.handleUnauthorized(generation)
  if (action === 'logout') {
    return exitUserFlow()
  }
  return retryWithFreshToken()
}
```

`handleUnauthorized` 会通知 broker 丢弃当前 credential reservation。broker 将其转发给顶层会话，返回 `retry` 或 `logout`。

```mermaid
sequenceDiagram
    participant App as "工具宿主 / Worker / MCP Connector"
    participant Client as "createNodeAuthLeaseClient"
    participant Broker as "MCode Auth Lease Broker"
    participant Backend as "agent-backend"

    App->>Client: "getLease(60000)"
    Client->>Broker: "lease{ minValidityMs }"
    Broker-->>Client: "{ accessToken, expiresAtMs, generation }"
    Client-->>App: "租约结果"
    App->>Backend: "携带 accessToken 的 HTTP 请求"
    Backend-->>App: "401 Unauthorized"
    App->>Client: "handleUnauthorized(generation)"
    Client->>Broker: "unauthorized{ generation }"
    Broker->>Broker: "invalidate()"
    Broker-->>Client: "{ action }"
    Client-->>App: "retry 或 logout"
```

**图表来源**
- [node-client.ts:100-200](file://packages/oauth-lease-protocol/src/node-client.ts#L100-L200)
- [lease-broker.ts:180-230](file://packages/mcode-tools-host/src/lease-broker.ts#L180-L230)
- [contracts.ts:60-200](file://packages/oauth-lease-protocol/src/contracts.ts#L60-L200)

**小节来源**
- [node-client.ts:46-200](file://packages/oauth-lease-protocol/src/node-client.ts#L46-L200)
- [lease-broker.ts:180-230](file://packages/mcode-tools-host/src/lease-broker.ts#L180-L230)

## 依赖关系分析

OAuth 租约协议层依赖二进制安全编解码器和类型契约，broker 依赖协议服务器、端点分配器和底层认证会话。

```mermaid
graph LR
    Codecs["codec.ts"] --> Contracts["contracts.ts"]
    Endpoints["endpoints.ts"] --> Contracts
    Client["node-client.ts"] --> Codecs
    Client --> Contracts
    Client --> Endpoints
    Server["node-server.ts"] --> Codecs
    Server --> Contracts
    Broker["lease-broker.ts"] --> Contracts
    Broker --> Server
    Broker --> Endpoint["broker-endpoint.ts"]
    Endpoint --> Contracts
```

**图表来源**
- [index.ts:1-5](file://packages/oauth-lease-protocol/src/index.ts#L1-L5)
- [codec.ts:1-3](file://packages/oauth-lease-protocol/src/codec.ts#L1-L3)
- [contracts.ts:1-5](file://packages/oauth-lease-protocol/src/contracts.ts#L1-L5)
- [endpoints.ts:1-6](file://packages/oauth-lease-protocol/src/endpoints.ts#L1-L6)
- [node-client.ts:1-13](file://packages/oauth-lease-protocol/src/node-client.ts#L1-L13)
- [node-server.ts:1-11](file://packages/oauth-lease-protocol/src/node-server.ts#L1-L11)
- [broker-endpoint.ts:1-6](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L6)
- [lease-broker.ts:1-21](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L21)

### 耦合特征

| 维度 | 特征 |
|---|---|
| 包内耦合 | protocol 包保持纯运行时协议职责，不依赖 host |
| broker 依赖 | broker 仅依赖 `startNodeAuthLeaseServer`、`parseAuthLeaseRequest` 和相关类型 |
| 端点解耦 | 长路径和隔离问题集中在 `broker-endpoint.ts` |
| 错误透传 | `AuthLeaseProtocolError` 可携带 cause，用于诊断但不泄露敏感堆栈 |
| 横向风险 | broker 错误会通过 `authFailureFields` 提取少量诊断字段 |

**小节来源**
- [auth-failure.ts:1-46](file://packages/mcode-tools-host/src/auth-failure.ts#L1-L46)

## 性能与超时特性

### 请求合并

多并发 `getLease` 共享同一个 `inFlight.promise`。这样可以减少刷新请求和 credential 写竞争。不过需要注意：

- `getOrStartLeaseRequest` 只有在 `inFlight` 不存在时才会创建新 entry。
- `finally` 只在仍是当前 entry 时清空。
- 若刷新失败，`catch(() => undefined)` 不传播，可能让后续调用者看到 `undefined` 引用。调用方应容忍错误并通过上层异常或状态机重试。

### 缓存优势

内存缓存可以避免重复远程刷新，代价是必须通过 `waitForLease(getStatus())` 重新对齐跨进程共享 fence。这意味着缓存并非完全旁路，仍能感知 `authenticated` 或 `refreshing` 的实时 generation。

### 超时层

| 组件 | 默认值 | 影响 |
|---|---|---|
| 客户端 `connectTimeoutMs` | `5000` ms | 连接建立失败时报 `BROKER_UNAVAILABLE` |
| 客户端 `requestTimeoutMs` | `10000` ms | 单个请求无响应时报 `BROKER_UNAVAILABLE` |
| broker `leaseWaitTimeoutMs` | `25000` ms | 排队或等待远端刷新时拒绝 |
| server `idleTimeoutMs` | `30000` ms | 空闲 socket 被关闭 |
| server `maxRequestsPerConnection` | `256` | 超限后销毁连接 |

建议根据实际后端耗时调整 `requestTimeoutMs`，并确保 `minValidityMs` 远小于后端令牌有效期。这样可以在 token 真正失效前预留换发空间。

### 内存与帧安全

帧大小上限为 64KB，能防止 JSON payload 导致内存膨胀。解码器在长度异常、解析失败或缓冲过大时立即清空，避免脏数据持续驻留。

**小节来源**
- [node-client.ts:13-25](file://packages/oauth-lease-protocol/src/node-client.ts#L13-L25)
- [node-client.ts:130-177](file://packages/oauth-lease-protocol/src/node-client.ts#L130-L177)
- [node-server.ts:10-16](file://packages/oauth-lease-protocol/src/node-server.ts#L10-L16)
- [lease-broker.ts:30-70](file://packages/mcode-tools-host/src/lease-broker.ts#L30-L70)
- [codec.ts:1-57](file://packages/oauth-lease-protocol/src/codec.ts#L1-L57)

## 故障排查指南

### BROKER_UNAVAILABLE 超时

**现象**

- 客户端报 `BROKER_UNAVAILABLE`。
- broker 内部 `cause.code === 'AUTH_LEASE_WAIT_TIMEOUT'`。

**排查步骤**

1. 确认 `resolveAuthLeaseEndpoint(dataDir)` 与 broker 启动参数一致。
2. 检查 socket 或 named pipe 是否存活。
3. 查看 server 端 `maxConnections` 和 `maxRequestsPerConnection` 是否打满。
4. 增大 `requestTimeoutMs` 时，先确认 backend 刷新链路不会长时间挂住。
5. 不要为了绕过 `BROKER_UNAVAILABLE` 把 `leaseWaitTimeoutMs` 设为极大值；它只能增加阻塞窗口，不能取消底层刷新。
6. 观察 `leak-broker.ts` 的 `waitForLease` 超时原因是否包含 `AUTH_LEASE_WAIT_TIMEOUT`。

### socket 长度过长

**现象**

- Linux/macOS 上报 “The MCode home directory is too long for an OAuth lease socket”。
- 或进程在初始化阶段未能创建实例目录。

**原因**

`sockaddr_un.sun_path` 在 Linux 是 107 字节、Darwin 是 103 字节。超出预算后 broker 会尝试 `$HOME/.minimax/run/mt-XXXXXX`。若 home 本身仍然过长，则直接拒绝。

**解决方法**

- 缩短 home、profile、workspace 或 dataDir 路径。
- 不要在 `dataDir` 或 `.minimax` 上挂接极长 symlink。
- 不要把临时目录当作主 dataDir。
- 确认 `allocateBrokerEndpoint` 使用的 `Buffer.byteLength` 是 UTF-8 字节长度，不是字符串长度。

### capability 不匹配

**现象**

客户端报 `CAPABILITY_REJECTED`。

**原因**

broker 启动时用 `randomBytes(32).toString('base64url')` 生成新 capability；写入时使用原子 tmp + rename，非 Windows 平台写成 `0o600`。客户端读取时要求内容正好是 43 个 Base64url 字符，且非 Windows 平台额外位必须为 0。

**解决方法**

- 不要手工覆盖 `mcode-auth-lease-v1.cap`。
- 不要用不同进程的 capability 连接到另一个 broker。
- 确保文件不是由多个实例并行写入。
- 若重启后行为异常，确认 broker 正确调用了 `removeEndpointFiles`。

### 长路径 home 目录

**现象**

- Linux/macOS 下正常 profile 不移动 socket。
- 超长 profile 移动到 `$HOME/.minimax/run`。
- home 太深时报错。
- 同名 `cleanup()` 只删除自己的实例目录。

**关键点**

- `buffer-endpoint.test.ts` 验证了 linux 107、darwin 103 字节边界。
- `broker-endpoint` 测试覆盖 UTF-8 字节长度。
- 独立实例即使共享 profile，也获得独立 endpoint。
- `cleanup()` 删除的是自己创建的实例目录，不会误删共享 `dataDir` 中的用户文件。
- 初始化失败时会清理 capability 文件和临时实例。

### 401 与 generation 错乱

**现象**

后端 401 后 `handleUnauthorized(generation)` 返回 `retry`，但后续 `getLease` 仍在返回旧 generation。

**机制解释**

`unauthorized` 会先调用 `invalidate()`，再调用会话的 `handleUnauthorized`。`minimumGeneration` 在 `authenticated` 或退出态时会提升。`lease.generation < pendingGeneration` 会报 `BROKER_UNAVAILABLE`，阻止使用已被 reservation 覆盖的 token。

**排查步骤**

1. 打印后端收到的 `Authorization`。
2. 核对客户端传入的 `generation`。
3. 观察 broker 状态订阅是否更新了 `minimumGeneration`。
4. 确认刷新状态是 `refreshing`，此时 `pendingGeneration` 不允许复用旧 token。
5. 若状态始终是 `authenticated` 但 generation 不推进，检查 `session.watch` 是否被正确注册和调用。

### 错误消息与安全输出

`AuthLeaseProtocolError.message` 来自固定映射表，避免泄露调试路径。broker 失败日志通过 `authFailureFields` 提取有限字段：`code`、`errno`、`syscall`、`phase`、`file`、`correlationId`、`generation`、`retryCount`。异常本身的 message 和 stack 可能包含凭据，因此不应直接打印原始 error 对象。

**小节来源**
- [contracts.ts:40-75](file://packages/oauth-lease-protocol/src/contracts.ts#L40-L75)
- [node-client.ts:150-177](file://packages/oauth-lease-protocol/src/node-client.ts#L150-L177)
- [node-server.ts:110-140](file://packages/oauth-lease-protocol/src/node-server.ts#L110-L140)
- [lease-broker.ts:180-230](file://packages/mcode-tools-host/src/lease-broker.ts#L180-L230)
- [lease-broker.ts:290-320](file://packages/mcode-tools-host/src/lease-broker.ts#L290-L320)
- [broker-endpoint.ts:20-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L20-L57)
- [broker-endpoint.test.ts:40-146](file://packages/mcode-tools-host/test/unit/broker-endpoint.test.ts#L40-L146)
- [lease-broker-long-path.test.ts:40-187](file://packages/mcode-tools-host/test/unit/lease-broker-long-path.test.ts#L40-L187)
- [auth-failure.ts:1-46](file://packages/mcode-tools-host/src/auth-failure.ts#L1-L46)

## 结论

OAuth 租约协议通过极简帧、强校验和 generation 边界，在工具宿主、browser program worker 与 MCP connector 之间实现了无需长期 refresh token 的短期访问模式。

关键设计要点包括：

1. 协议版本为 `1`，不进行降级协商。
2. 单个帧不能超过 `64KB`。
3. `minValidityMs` 最大值为 `300,000` 毫秒，即 5 分钟。
4. `status`、`lease`、`unauthorized` 三类请求分别承担状态查询、短期 token 获取和 401 恢复职责。
5. 客户端使用 `pending` Map 维护 requestId 到 resolver/rejecter 的映射，并通过 `requestTimeoutMs` 和 socket 事件共同取消未完成请求。
6. 服务端在收到未知 `requestId` 时销毁 socket，但对合法 `requestId` 返回错误，保留连接。
7. broker 使用 `cachedLease`、`inFlight`、`epoch`、`pendingGeneration`、`minimumGeneration` 和 `admissionOpen` 共同实现内存缓存、并发合并与失效判定。
8. Unix socket 路径在 Linux 为 107 字节、Darwin 为 103 字节，超出预算时自动迁移到 `$HOME/.minimax/run`。
9. `isolateInstance` 启用后会创建随机子目录与独立 random capability，并由 `cleanup()` 删除。
10. `leaseWaitTimeoutMs` 默认 `25000` 毫秒，用于限制 broker 侧等待，但不取消底层凭证操作。

对于生产使用，建议显式设置 `requestTimeoutMs`、合理选择 `minValidityMs`，并对 401 统一收敛到 `handleUnauthorized(generation)`。排查时应优先区分 `BROKER_UNAVAILABLE`、`CAPABILITY_REJECTED`、`PROTOCOL_MISMATCH`、`AUTH_REQUIRED` 和 `INVALID_REQUEST`，再结合 path、permission、timeout 和 generation 做分层定位。