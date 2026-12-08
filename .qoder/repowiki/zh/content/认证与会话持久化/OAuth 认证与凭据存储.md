# OAuth 认证与凭据存储

<cite>
**本文引用的文件 **
- [packages/oauth-core/src/auth-core.ts](file://packages/oauth-core/src/auth-core.ts)
- [packages/oauth-core/src/state-store.ts](file://packages/oauth-core/src/state-store.ts)
- [packages/oauth-core/src/token-provider.ts](file://packages/oauth-core/src/token-provider.ts)
- [packages/oauth-core/src/factory.ts](file://packages/oauth-core/src/factory.ts)
- [packages/oauth-core/src/index.ts](file://packages/oauth-core/src/index.ts)
- [packages/oauth-core/src/credential-store/types.ts](file://packages/oauth-core/src/credential-store/types.ts)
- [packages/oauth-core/src/credential-store/file-store.ts](file://packages/oauth-core/src/credential-store/file-store.ts)
- [packages/oauth-core/src/credential-store/factory.ts](file://packages/oauth-core/src/credential-store/factory.ts)
- [packages/oauth-core/src/contracts.ts](file://packages/oauth-core/src/contracts.ts)
- [packages/oauth-core/src/refresh-owner.ts](file://packages/oauth-core/src/refresh-owner.ts)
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
10. [附录：示例代码路径](#附录示例代码路径)

## 引言

MiniMax Code 的用户登录和令牌获取由 `oauth-core` 包统一管理。对外调用方通常不直接操作文件系统，而是通过 `MCodeTokenProvider`、`MCodeAuthManager` 或 `MCodeOAuthCore` 完成设备授权、令牌刷新、登出和本地凭据清理。该模块把“可恢复的内存状态”“跨进程锁”“`auth-state.json`”“本地凭据文件”以及 OAuth 客户端调用组合成一个一致的状态机，避免因进程退出、磁盘写入失败或并发访问导致凭据不一致。

## 项目结构

本节关注与 OAuth 认证相关的入口文件和职责划分。

```mermaid
graph TB
  Factory["factory.ts<br/>createMCodeAuthManager / createMCodeTokenProvider"] --> Core["auth-core.ts<br/>MCodeOAuthCore"]
  Factory --> CredentialFactory["credential-store/factory.ts<br/>createCredentialStore"]
  CredentialFactory --> FileStore["credential-store/file-store.ts<br/>FileStore"]
  TypeDefs["credential-store/types.ts<br/>CredentialStore 抽象"] --> FileStore
  Provider["token-provider.ts<br/>MCodeTokenProvider / MCodeAuthManager"] --> Core
  State["state-store.ts<br/>AuthStateStore / AuthStatus"] --> Core
  Contracts["contracts.ts<br/>AccessTokenLease / scopes"] --> Provider
  RefreshOwner["refresh-owner.ts<br/>RefreshOwner 新鲜度围栏"] --> Core
```

**图示来源**
- [packages/oauth-core/src/factory.ts:1-53](file://packages/oauth-core/src/factory.ts#L1-L53)
- [packages/oauth-core/src/token-provider.ts:1-54](file://packages/oauth-core/src/token-provider.ts#L1-L54)
- [packages/oauth-core/src/credential-store/factory.ts:1-8](file://packages/oauth-core/src/credential-store/factory.ts#L1-L8)
- [packages/oauth-core/src/credential-store/file-store.ts:1-219](file://packages/oauth-core/src/credential-store/file-store.ts#L1-L219)
- [packages/oauth-core/src/state-store.ts:1-171](file://packages/oauth-core/src/state-store.ts#L1-L171)
- [packages/oauth-core/src/auth-core.ts:1-215](file://packages/oauth-core/src/auth-core.ts#L1-L215)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)
- [packages/oauth-core/src/contracts.ts:1-27](file://packages/oauth-core/src/contracts.ts#L1-L27)

### 关键职责

| 文件 | 职责 |
|---|---|
| `factory.ts` | 创建命名空间、凭据存储、OAuth HTTP 客户端与 `MCodeOAuthCore`，再包装为 `createMCodeTokenProvider` 或 `createMCodeAuthManager`。 |
| `auth-core.ts` | 实现 `MCodeOAuthCore`，负责登录、设备授权、轮询、刷新、登出、会话变更检测、状态发布和诊断写入。 |
| `token-provider.ts` | 提供只读接口 `MCodeTokenProvider` 和交互式 `MCodeAuthManager`，屏蔽内部细节。 |
| `state-store.ts` | 定义 `AUTH_STATE_SCHEMA_VERSION`、`AuthStatus` 枚举、`AuthState` 结构与持久化校验器。 |
| `credential-store/types.ts` | 声明 `CredentialStore` 抽象、`StoredCredential` 结构与错误类型。 |
| `credential-store/file-store.ts` | 实现当前仅支持的 `storeKind = 'file'`，包含权限检查、链接保护、原子写入与修复逻辑。 |
| `refresh-owner.ts` | 生成当前进程的 `RefreshOwner.pid + startedAtMs`，用于判断跨进程刷新持有者是否仍然存活。 |
| `contracts.ts` | 公开 `MCODE_OAUTH_SCOPES`、`MCODE_OAUTH_AUDIENCE`、`AccessTokenLease` 等跨层契约。 |

**小节来源**
- [packages/oauth-core/src/factory.ts:1-53](file://packages/oauth-core/src/factory.ts#L1-L53)
- [packages/oauth-core/src/token-provider.ts:1-54](file://packages/oauth-core/src/token-provider.ts#L1-L54)
- [packages/oauth-core/src/state-store.ts:1-171](file://packages/oauth-core/src/state-store.ts#L1-L171)
- [packages/oauth-core/src/credential-store/types.ts:1-99](file://packages/oauth-core/src/credential-store/types.ts#L1-L99)
- [packages/oauth-core/src/credential-store/file-store.ts:1-219](file://packages/oauth-core/src/credential-store/file-store.ts#L1-L219)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)
- [packages/oauth-core/src/contracts.ts:1-27](file://packages/oauth-core/src/contracts.ts#L1-L27)

## 核心组件

### `MCodeOAuthCore`：状态机、刷新围栏与登录流程

`MCodeOAuthCore` 是认证的核心协调者。构造时它会：

1. 创建 `AuthStateStore`，指向命名空间下的 state 文件。
2. 创建 `CrossProcessAuthLock`，保证登录、刷新、登出在同一时刻只有一个流程真正执行持久化写入。
3. 创建 `FileStore`，用于存放 refresh journal 记录 `namespaceHome/refresh/auth.json`。
4. 将默认授权租约设为 10 分钟、状态轮询间隔设为 250 毫秒。

对外暴露的公共方法包括：

| 方法 | 语义 |
|---|---|
| `login(options)` | 发起设备授权、返回 `userCode` 与 `verificationUriComplete`，并在后台轮询直至成功。 |
| `cancelLogin()` | 中止正在进行的设备授权，抛出自定义取消错误。 |
| `getAccessToken(options)` | 返回满足最小可用性的 `AccessTokenLease`；不足或不可用时进入刷新或报认证缺失。 |
| `handleUnauthorized(context)` | 以调用方持有的 generation/loginEpoch 做安全比对，决定 `retry` 还是 `logout`。 |
| `logout({ revoke })` | 正常登出，可选择撤销服务器端刷新令牌。 |
| `resetLocalCredentials()` | 清除无法读取或损坏的本地凭据，返回匿名状态。 |
| `watch(listener)` | 基于文件监听持续发布 `AuthStatusSnapshot`。 |
| `getStatus()` | 返回当前快照，同时处理中断的 credential 提交与失效处理。 |

### `AuthStateStore`：schema 版本与敏感字段过滤

`AuthStateStore` 使用 `parseState` 强制校验所有持久化状态。当前受支持的 schema 版本常量如下：

| 常量 | 值 | 含义 |
|---|---:|---|
| `AUTH_STATE_SCHEMA_VERSION` | `2` | 当前写版本。要求 `storeKind === 'file'`。 |
| `AUTH_STATE_MIN_SUPPORTED_SCHEMA_VERSION` | `1` | 最旧可读版本。支持 `'os-keyring'` 与 `'file'`。 |

`AuthState.storeKind` 的约束意味着：v2 文件中必须来自当前 `file` 凭据存储；如果旧构建产出的 `'os-keyring'` 文件被 v2 读取器遇到，会抛出 `TypeError('Invalid OAuth state.')`，从而阻止按未知格式消费历史数据。

解析器还会递归拒绝任何匹配 `access_token`、`refresh_token`、`device_code`、`code_verifier` 等模式的字段。只要磁盘上的 `auth-state.json` 包含这些 key，读或写都会触发 `TypeError`；这属于文件级别的数据污染问题，而不是网络错误。

### `CredentialStore` 与 `FileStore`

`CredentialStore` 是一个键值存储抽象，服务键形式为 `{ service, account }`。它只提供 `get`、`put`、`delete`、`healthCheck`、`clear` 五个公开能力。

`FileStore` 是当前唯一实现，其行为要点如下：

- `kind` 固定为 `'file'`。
- 实际文件路径为 `authHome/auth.json`。
- 非 Windows 平台打开文件时使用无符号跟随、非阻塞模式，避免 FIFO 或符号链接造成读取阻塞。
- 若文件所有者不是当前用户、可被组或其他用户写入，则视为非私有文件并抛出 `CredentialStorePermissionError`。
- 修复阶段尝试将模式恢复为只允许 owner 读取，但某些文件系统即使成功也不一定会生效，因此二次检查失败时仍抛错。
- `clear()` 会删除 `auth.json`；找不到文件不算失败。
- `parsePayload` 会把每条 record 交给 `parseStoredCredential`，解析失败统一转为 `CredentialRecordCorruptError`。

### `RefreshOwner`：跨进程新鲜度围栏

`currentRefreshOwner()` 保存当前进程 PID 以及进程启动时的性能时间原点。当某个 `refresh.id` 在磁盘上残留时：

- 如果是当前进程，则要求 `startedAtMs` 完全一致，防止不同登录请求复用同一内存事务。
- 如果是其他进程，则通过 `process.kill(pid, 0)` 发出生存探测。
- 未指定 owner 时返回 `true`，原因是中间开发版本可能写入 fence 但未记录 owner。

这种“PID + startedAtMs”设计的目的，是让一个已崩溃进程的内存中 pending grant 不再被视为合法；同时只依赖“正面证据”排除新对象，避免用陈旧存活信号误判。

### Token provider 与 auth manager

`token-provider.ts` 不持有认证状态，只转发调用：

- `MCodeTokenProvider` 暴露 `getStatus`、`getAccessToken`、`handleUnauthorized`。
- `MCodeAuthManager` 扩展了 `login`、`cancelLogin`、`logout`、`resetLocalCredentials`、`watch`。
- `createTokenProvider(core)` 把 scope 列表固定为 `MCODE_OAUTH_SCOPES`。
- `createAuthManager(core)` 组合 token provider 与交互方法。

`factory.ts` 中的 `createCore` 负责把选项转换成真实对象：创建命名空间、通过 `createCredentialStore` 创建 `FileStore`、初始化 `HttpOAuthClient`，并把 `migrateLegacyAuthNamespace` 作为 `initialize` 钩子注册。

**小节来源**
- [packages/oauth-core/src/auth-core.ts:1-215](file://packages/oauth-core/src/auth-core.ts#L1-L215)
- [packages/oauth-core/src/auth-core.ts:601-1011](file://packages/oauth-core/src/auth-core.ts#L601-L1011)
- [packages/oauth-core/src/auth-core.ts:1012-1348](file://packages/oauth-core/src/auth-core.ts#L1012-L1348)
- [packages/oauth-core/src/state-store.ts:1-171](file://packages/oauth-core/src/state-store.ts#L1-L171)
- [packages/oauth-core/src/credential-store/types.ts:1-99](file://packages/oauth-core/src/credential-store/types.ts#L1-L99)
- [packages/oauth-core/src/credential-store/file-store.ts:1-219](file://packages/oauth-core/src/credential-store/file-store.ts#L1-L219)
- [packages/oauth-core/src/token-provider.ts:1-54](file://packages/oauth-core/src/token-provider.ts#L1-L54)
- [packages/oauth-core/src/factory.ts:1-53](file://packages/oauth-core/src/factory.ts#L1-L53)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)
- [packages/oauth-core/src/contracts.ts:1-27](file://packages/oauth-core/src/contracts.ts#L1-L27)

## 架构总览

下图展示外部应用如何从 factory 走到设备授权、状态轮询、凭证写入和令牌刷新。

```mermaid
sequenceDiagram
  participant App as "应用"
  participant Manager as "MCodeAuthManager"
  participant Core as "MCodeOAuthCore"
  participant Store as "AuthStateStore"
  participant Lock as "跨进程锁"
  participant Http as "HttpOAuthClient"
  participant Cred as "FileStore"

  App->>Manager: login()
  Manager->>Core: login()
  Core->>Lock: withLock(...)
  Lock-->>Core: 获得锁后开始
  Core->>Store: write status=authorizing + authorization.leaseId
  Core->>Http: startDeviceAuthorization()
  Http-->>Core: userCode / verificationUri / expiresInSec
  Core->>Store: publish userCode 与 verificationUri
  Core-->>App: onDeviceAuthorization(userCode, verificationUriComplete)
  Core->>Http: pollDeviceToken(authorization)
  Http-->>Core: accessToken / refreshToken / expiresInSeconds
  Core->>Cred: put storedCredential
  Core->>Store: write status=authenticated
  Core-->>Manager: { status: authenticated, generation }
```

**图示来源**
- [packages/oauth-core/src/auth-core.ts:247-297](file://packages/oauth-core/src/auth-core.ts#L247-L297)
- [packages/oauth-core/src/auth-core.ts:613-673](file://packages/oauth-core/src/auth-core.ts#L613-L673)
- [packages/oauth-core/src/auth-core.ts:818-869](file://packages/oauth-core/src/auth-core.ts#L818-L869)
- [packages/oauth-core/src/auth-core.ts:950-985](file://packages/oauth-core/src/auth-core.ts#L950-L985)
- [packages/oauth-core/src/factory.ts:37-53](file://packages/oauth-core/src/factory.ts#L37-L53)
- [packages/oauth-core/src/token-provider.ts:27-53](file://packages/oauth-core/src/token-provider.ts#L27-L53)

## 详细组件分析

### 设备授权与状态轮询流程

`mcode login` 的实际流程由 `MCodeOAuthCore.login` 驱动。其典型分支如下：

1. 先等待初始化；同一个登录 promise 会被重用，避免多次并发登录。
2. 取得跨进程锁后读取现有 state。
3. 若已有 `refreshing` 且包含 refresh 交易，则尝试恢复上次未完成的事务，否则继续。
4. 若已有凭证且 `state.generation` 与 `credential.generation` 一致，且状态为 `authenticated`、`expired` 或 `refreshing`，则走快速路径：当前有效返回 `authenticated`，过期或缺少权限时走 refresh。
5. 若已有 `authorizing` 且租约尚未过期，则进入等待分支，轮询其他进程完成的授权。
6. 否则写入 `authorizing` 状态与 `authorization.leaseId`，清掉旧的刷新暂存，并成为设备授权拥有者。
7. 发起 `startDeviceAuthorization`。
8. 调用 `publishAuthorizationProgress` 把 `userCode`、`verificationUri` 和可选的 `verificationUriComplete` 写回 `auth-state.json`。
9. 调用 `onDeviceAuthorization`，让上层显示用户代码和验证地址。
10. 调用 `pollDeviceToken` 轮询服务器直到授权完成。
11. 在锁内完成 `commitLogin`：再次断言状态仍是 `authorizing` 且 leaseId 相同，写入新的 `storedCredential`，随后写入 `authenticated` 状态。

`publishAuthorizationProgress` 只接受当前 `authorizing` 且 `leaseId` 匹配的 state，避免把用户代码错误地覆盖到另一个登录请求。

`waitForAuthorization` 每 `statePollIntervalMs`（默认 250 毫秒）轮询一次 state。它只在首次发现 `userCode` 和 `verificationUri` 存在时才调用回调；若其他进程成功完成登录，则校验凭证 generation 后返回 `authenticated`；若租约超时或状态离开 `authorizing`，则返回空结果，外层循环继续或结束。

```mermaid
flowchart TD
  Start(["login 入口"]) --> Init["initialize()"]
  Init --> GetLock["取得跨进程锁"]
  GetLock --> ReadState["读取 auth-state.json"]
  ReadState --> CheckConflict{"存在活跃会话?"}
  CheckConflict -->|"有效凭证"| QuickAuth["返回 authenticated"]
  CheckConflict -->|"过期或许可不足"| RefreshOrAuthorize["尝试刷新或进入 authorizing"]
  CheckConflict -->|"无会话"| Prepare["写入 authorizing + leaseId"]
  Prepare --> DeviceAuth["发起 device authorization"]
  DeviceAuth --> Publish["写入 userCode 与 verificationUri"]
  Publish --> PollServer["轮询服务端令牌"]
  PollServer --> Commit["写入 credential 并改为 authenticated"]
  Commit --> Done(["返回 LoginResult"])
  QuickAuth --> Done
  RefreshOrAuthorize --> PendingWait{"等待其他进程完成?"}
  PendingWait -->|"未超时且仍为 authorizing"| PollServer
  PendingWait -->|"其他条件"| Done
```

**图示来源**
- [packages/oauth-core/src/auth-core.ts:247-297](file://packages/oauth-core/src/auth-core.ts#L247-L297)
- [packages/oauth-core/src/auth-core.ts:613-673](file://packages/oauth-core/src/auth-core.ts#L613-L673)
- [packages/oauth-core/src/auth-core.ts:818-869](file://packages/oauth-core/src/auth-core.ts#L818-L869)
- [packages/oauth-core/src/auth-core.ts:950-985](file://packages/oauth-core/src/auth-core.ts#L950-L985)

**小节来源**
- [packages/oauth-core/src/auth-core.ts:247-297](file://packages/oauth-core/src/auth-core.ts#L247-L297)
- [packages/oauth-core/src/auth-core.ts:601-673](file://packages/oauth-core/src/auth-core.ts#L601-L673)
- [packages/oauth-core/src/auth-core.ts:818-869](file://packages/oauth-core/src/auth-core.ts#L818-L869)
- [packages/oauth-core/src/auth-core.ts:950-985](file://packages/oauth-core/src/auth-core.ts#L950-L985)

### 令牌刷新与跨进程恢复

`refreshCredential` 的执行顺序很关键：

1. 随机生成 `transactionId`。
2. 计算新的 generation：取 `max(state.generation, credential.generation) + 1`。
3. 立即写出 `status = 'refreshing'` 及 `refresh.id`、`owner`。这一步发生在真正的网络请求之前，因此它是跨进程可见的“freshness fence”。
4. 调用 `persistRefresh(state, 'prepare_refresh', 'auth-state.json')`，确保状态至少能落盘。
5. 发起 `oauthClient.refreshToken`。
6. 成功后记录 `pendingRefresh` 并调用 `resumeRefreshCommit`。
7. 失败时：若是 `invalid_grant`，标记 `pendingRefreshInvalidation`，并把 state 推进到 `anonymous`；其他失败进入恢复分支，保留原 session 或 `expired` 以便重启后重新尝试。

`resumeRefreshCommit` 需要同时满足以下条件才继续：

- state 仍为 `refreshing`。
- `generation` 与 `refresh.id` 仍匹配。
- `assertRefreshCurrent` 通过。
- 当前 commit 没有被更新的 `pendingRefreshInvalidation` 抢占。
- 没有活跃的 `pendingRefreshRollback` 抢夺同一 id。

若 `committed.generation !== state.generation`，代码会把新的 credential 先写到 refresh journal，再用 `persistRefresh` 逐步提交到 `auth.json` 和 `auth-state.json`，最后清理内存中的 pending 引用，并尽可能删除 stale journal。

当刷新持有者进程已不存在时，`isRefreshOwnerAlive(owner)` 返回 `false`。此时不会再重试那个可能已经失效的前代 refresh token，而是把 pending invalidation 推进为 `anonymous`，删除凭据，使后续 `readUsableCredential` 抛出 `AuthRequiredError`。

```mermaid
flowchart TD
  Enter(["refreshCredential"]) --> CreateTx["生成 transactionId 与 newGeneration"]
  CreateTx --> WriteState["写入 refreshing + refresh.fence"]
  WriteState --> RefreshCall["调用 refresh_token"]
  RefreshCall --> Success{"成功?"}
  Success -->|"是"| Stage["记录 pendingRefresh 并提交"]
  Stage --> PersistJournal["stage_credentials"]
  PersistJournal --> PersistAuthJson["commit_credentials"]
  PersistAuthJson --> PersistState["commit_state"]
  PersistState --> Lease(["返回 AccessTokenLease"])
  Success -->|"否"| InvalidGrant{"invalid_grant?"}
  InvalidGrant -->|"是"| Invalidation["标记刷新失效 → anonymous"]
  Invalidation --> RequiredError(["抛出 AuthRequiredError"])
  InvalidGrant -->|"否"| Restore["恢复 authenticated 或 expired"]
  Restore --> ResumeFail["resumeRefreshCommit 回滚"]
  ResumeFail --> Fail(["抛出原网络或协议错误"])
```

**图示来源**
- [packages/oauth-core/src/auth-core.ts:1109-1190](file://packages/oauth-core/src/auth-core.ts#L1109-L1190)
- [packages/oauth-core/src/auth-core.ts:1192-1212](file://packages/oauth-core/src/auth-core.ts#L1192-L1212)
- [packages/oauth-core/src/auth-core.ts:1214-1280](file://packages/oauth-core/src/auth-core.ts#L1214-L1280)
- [packages/oauth-core/src/auth-core.ts:1282-1300](file://packages/oauth-core/src/auth-core.ts#L1282-L1300)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)

**小节来源**
- [packages/oauth-core/src/auth-core.ts:1085-1348](file://packages/oauth-core/src/auth-core.ts#L1085-L1348)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)

### `handleUnauthorized` 的调用链与返回值

`handleUnauthorized(context)` 接收的是上一次成功时记录的 `generation`，必要时还携带 `loginEpoch`。

- 首先等待初始化。
- 取得跨进程锁后读取 usable credential。
- 若上下文传入了 `loginEpoch`，则要求当前凭据的 `loginEpoch` 与其完全一致，否则认为当前进程对应的登录会话已被替换，抛出 `AuthSessionChangedError`。
- 若上下文未传 `loginEpoch`，但当前 credential 的 `generation > context.generation`，同样抛出 `AuthSessionChangedError`，因为老请求无法证明新 generation 仍属于自己的登录。
- 若当前 generation 更大，返回 `'retry'`。
- 若当前 generation 更小，返回 `'logout'`，表示本地登录已经比这次请求更新，应主动退回到登出侧处理。
- 否则说明这是“本次登录持有的同一个令牌被远程拒绝”，在锁内调用 `refreshCredential(current, { rejected: true })` 并返回 `'retry'`。

若捕获到 `requiresInteractiveLogin` 的错误集合，例如 `AuthRequiredError`、`AuthScopeUpgradeRequiredError`、`AuthResourceContractMismatchError`，则返回 `'logout'`。这意味着该异常不能靠简单重试解决，必须由 UI 或 CLI 引导重新登录。

```mermaid
sequenceDiagram
  participant Caller as "API 调用方"
  participant Provider as "MCodeTokenProvider"
  participant Core as "MCodeOAuthCore"
  participant Store as "CredentialStore"

  Caller->>Provider: handleUnauthorized({ generation, loginEpoch? })
  Provider->>Core: handleUnauthorized(context)
  Core->>Core: initialize()
  Core->>Store: readUsableCredential(requiredScopes=true)
  alt 比较 loginEpoch
    Core->>Core: assertSameLoginEpoch
    alt epoch 不匹配
      Core-->>Caller: 抛出 AuthSessionChangedError
    end
  else 未传 loginEpoch 且 generation 更大
    Core-->>Caller: 抛出 AuthSessionChangedError
  end
  alt generation 更大
    Core-->>Caller: 'retry'
  else generation 更小
    Core-->>Caller: 'logout'
  else generation 相同
    Core->>Core: refreshCredential(rejected=true)
    Core-->>Caller: 'retry'
  end
```

**图示来源**
- [packages/oauth-core/src/auth-core.ts:343-374](file://packages/oauth-core/src/auth-core.ts#L343-L374)
- [packages/oauth-core/src/token-provider.ts:27-45](file://packages/oauth-core/src/token-provider.ts#L27-L45)

**小节来源**
- [packages/oauth-core/src/auth-core.ts:343-374](file://packages/oauth-core/src/auth-core.ts#L343-L374)

### `logout` 与 `resetLocalCredentials` 的差异

| 方法 | 前置条件 | 是否撤销刷新令牌 | 失败行为 |
|---|---|---|---|
| `logout({ revoke })` | 优先走 `logoutStoredCredential`，正常读取 state 与最新凭据。 | 传入 `revoke = true` 且能读到凭据时尝试撤销。 | 若凭据无法读取、不可信或损坏，则回退到 `resetStoredCredentials`。 |
| `resetLocalCredentials()` | 直接进入 `resetStoredCredentials({ revoke: false, requireJournalRemoved: true })`。 | 不撤销服务器刷新令牌。 | 要求 refresh journal 能被移除；若 journal 也无法删除，该方法会失败。 |

`logoutStoredCredential` 的典型路径：

1. 写出 `logging_out` 状态，继承上一代 refresh 信息。
2. 若 `revoke` 且能拿到凭据，调用 `revokeToken`。
3. 撤销失败时写入 `logout_pending`，返回 `{ status: 'logout_pending', generation }`。
4. 撤销成功则删除当前 credential 并提交 `anonymous`。

`resetStoredCredentials` 的设计重点在于“登出不应该被磁盘错误阻断”。它会在跨进程锁内执行：

- 读取 state，出错就当作 null。
- 可选地读取 logout credential，失败时记录 `unreadable`。
- 仅在 `bestEffort && unreadable` 时返回 undefined，从而让 publishedGeneration 不会绑定到一个看不到的记录。
- 根据 options.revoke 决定是否尝试 `revokeToken`。
- 始终调用 `credentialStore.clear()`。
- 若 `requireJournalRemoved` 为 true，则必须能移除 refresh journal。
- 最终写 `anonymous` 并清空 pending refresh。

**小节来源**
- [packages/oauth-core/src/auth-core.ts:376-573](file://packages/oauth-core/src/auth-core.ts#L376-L573)

### `AuthState` 状态机与失效语义

#### 状态含义

| 状态 | 典型来源 | 客户端行为 |
|---|---|---|
| `anonymous` | 初始态、注销完成、刷新被明确拒绝后清理完成。 | 需要调用 `login`。 |
| `authorizing` | 刚创建 device authorization lease，等待用户浏览器授权或外部轮询完成。 | 轮询 state；收到 `authenticated` 时停止。 |
| `authenticated` | 成功完成设备授权并写入凭证。 | 可继续使用 access token；过期后再刷新。 |
| `expired` | 快照时发现 `expiresAtMs <= now()`，或刷新回滚到保持过期。 | 应刷新；刷新失败时需重新登录。 |
| `refreshing` | 已预留新 generation，正在进行 refresh token 请求。 | 消费者需在共享锁内恢复 commit。 |
| `scope_upgrade_required` | `getStatus()` 发现已登录但缺少所需 scope。 | 提示用户扩大授权范围后重新登录。 |
| `logging_out` | 正常登出第一步已完成。 | 等待 credential 被删除并提交 `anonymous`。 |
| `logout_pending` | 正常登出触发了 `revoke`，但网络撤销失败。 | 建议重试登出或由用户显式登出。 |
| `error` | state 与 credential generation 不一致，或 resource contract 不匹配。 | 通常应清除本地状态或重新登录。 |

#### generation 与 `refresh.id` 的失效语义

`generation` 是一个单调递增编号：

- 每次 `commitLogin` 增加 1。
- 每次刷新前先计算 `max(state.generation, credential.generation) + 1` 并写出，再发起网络请求。
- 旧 lease 通过 `handleUnauthorized` 中的 `generation` 比较知道本地是否有更晚的登录。
- `publishedGeneration` 会把 `state?.generation ?? 0` 与 `credential?.generation ?? 0` 一起考虑；若 state 不可读或从未写 over，则以 `Date.now()` 作为 floor，保证新登录一定能压倒更早的旧记录。

`refresh.id` 是一个随机 UUID，代表一次完整的刷新交易：

- 每个交易有独立的 `id`，因此后续 login/refresh 不会产生冲突。
- `readPendingRefresh` 先用内存中的 `pendingRefresh.credential` 匹配，再退回到 `refresh/auth.json` journal 匹配同一 id。
- `resumeRefreshCommit` 只接受 `state.refresh.id` 与 expected 完全一致的交易，否则会抛 `AuthSessionChangedError`。
- 一旦 `assertRefreshOwnerAlive` 判定所有者不在，交易被视作不可信，直接推进 `pendingRefreshInvalidation`，不再重试该前代 refresh token。

#### `RefreshOwner.pid + startedAtMs` 的新鲜度 fence

`currentRefreshOwner()` 记录：

- `pid`: 当前进程 ID。
- `startedAtMs`: 进程性能时间原点的整数毫秒。

`isRefreshOwnerAlive(candidate)` 的规则是：

- 没有 candidate 时返回 `true`，兼容旧构建。
- 同一 PID 且 `startedAtMs` 相同，视为自己。
- 其他 PID 通过 `process.kill(pid, 0)` 做存活探测，只有 ESRSCH 才算不存在。
- 其它系统报错仍被视为进程仍可能在运行，体现“只用正面证据丢弃”的原则。

这条 fence 的意义是：即使磁盘上残留 `refresh.id`，也不能假定该进程的内存 grant 仍然成立；反之，如果确认是同一进程、同一 time origin，则允许继续完成已提交的刷新。

#### `AUTH_STATE_SCHEMA_VERSION=2` 与 `storeKind='file'`

解析器要求：

- `schemaVersion` 落在 `[1, 2]`。
- `clientId` 必须是 `mcode-public`。
- `audience` 必须是 `agent-backend`。
- `scopes` 是字符串数组。
- `buildEnv` 和 `region` 可选，但二者同时出现时必须属于 `{ dev, test, staging, prod }` 和 `{ cn, en }`。
- `generation` 是非负安全整数。
- 当 `schemaVersion === 1` 时，`storeKind` 可以是 `'os-keyring'` 或 `'file'`。
- 当 `schemaVersion === AUTH_STATE_SCHEMA_VERSION` 即 2 时，`storeKind` 必须是 `'file'`。

这个约束保证了未来对凭证格式、命名空间或存储后端进行破坏性升级时，老二进制可以拒绝读取未知或不相容的记录。

```mermaid
stateDiagram-v2
  [*] --> anonymous
  anonymous --> authorizing : "login"
  authorizing --> authenticated : "poll 成功并提交"
  authorizing --> anonymous : "取消或错误，释放租约"
  authenticated --> expired : "expiresAtMs <= now()"
  authenticated --> refreshing : "getAccessToken 需要刷新"
  expired --> refreshing : "getAccessToken 进入刷新"
  refreshing --> authenticated : "resumeRefreshCommit 成功"
  refreshing --> anonymous : "invalid_grant 或刷新持有者失效"
  anonymous --> error : "state/credential generation 不一致"
  error --> anonymous : "resetLocalCredentials 或 logout"
```

**图示来源**
- [packages/oauth-core/src/state-store.ts:20-37](file://packages/oauth-core/src/state-store.ts#L20-L37)
- [packages/oauth-core/src/auth-core.ts:573-597](file://packages/oauth-core/src/auth-core.ts#L573-L597)
- [packages/oauth-core/src/auth-core.ts:1085-1348](file://packages/oauth-core/src/auth-core.ts#L1085-L1348)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)

**小节来源**
- [packages/oauth-core/src/state-store.ts:1-171](file://packages/oauth-core/src/state-store.ts#L1-L171)
- [packages/oauth-core/src/auth-core.ts:214-597](file://packages/oauth-core/src/auth-core.ts#L214-L597)
- [packages/oauth-core/src/auth-core.ts:1085-1348](file://packages/oauth-core/src/auth-core.ts#L1085-L1348)
- [packages/oauth-core/src/refresh-owner.ts:1-27](file://packages/oauth-core/src/refresh-owner.ts#L1-L27)

## 依赖关系分析

```mermaid
classDiagram
  class MCodeOAuthCore {
    +login()
    +cancelLogin()
    +getAccessToken()
    +handleUnauthorized()
    +logout()
    +resetLocalCredentials()
    +getStatus()
    +watch()
  }

  class AuthStateStore {
    +read()
    +write()
  }

  class CredentialStore {
    <<interface>>
    +get()
    +put()
    +delete()
    +healthCheck()
    +clear()
  }

  class FileStore {
    +kind
    +get()
    +put()
    +delete()
    +healthCheck()
    +clear()
  }

  class MCodeTokenProvider {
    <<interface>>
    +getStatus()
    +getAccessToken()
    +handleUnauthorized()
  }

  class MCodeAuthManager {
    <<interface>>
    +login()
    +cancelLogin()
    +logout()
    +resetLocalCredentials()
    +watch()
  }

  MCodeTokenProvider --> MCodeOAuthCore : "转发"
  MCodeAuthManager --> MCodeTokenProvider : "组合"
  MCodeAuthManager --> MCodeOAuthCore : "新增交互"
  MCodeOAuthCore --> AuthStateStore : "读写 AuthState"
  MCodeOAuthCore --> CredentialStore : "读写 StoredCredential"
  FileStore ..|> CredentialStore : "实现 file"
```

**图示来源**
- [packages/oauth-core/src/auth-core.ts:198-215](file://packages/oauth-core/src/auth-core.ts#L198-L215)
- [packages/oauth-core/src/token-provider.ts:8-53](file://packages/oauth-core/src/token-provider.ts#L8-L53)
- [packages/oauth-core/src/credential-store/types.ts:20-41](file://packages/oauth-core/src/credential-store/types.ts#L20-L41)
- [packages/oauth-core/src/credential-store/file-store.ts:86-132](file://packages/oauth-core/src/credential-store/file-store.ts#L86-L132)

### 工厂创建路径

外部一般通过以下两条路径创建认证管理器：

1. `createMCodeTokenProvider(options)` → `createTokenProvider(createCore(options))`。
2. `createMCodeAuthManager(options)` → `createAuthManager(createCore(options))`。

`createCore` 会：

- 调用 `createAuthNamespace(options)`。
- 调用 `createCredentialStore({ authHome, root })` 得到 `FileStore`。
- 新建 `HttpOAuthClient`，使用 `endpoints.deviceAuthorizationEndpoint`、`tokenEndpoint`、`revocationEndpoint` 等配置。
- 把 `migrateLegacyAuthNamespace(namespace)` 作为 `initialize` 传入。

**小节来源**
- [packages/oauth-core/src/factory.ts:1-53](file://packages/oauth-core/src/factory.ts#L1-L53)
- [packages/oauth-core/src/credential-store/factory.ts:1-8](file://packages/oauth-core/src/credential-store/factory.ts#L1-L8)

## 性能考量

1. **轮询间隔**：默认 250 毫秒的文件读取与 JSON 解析开销较低，但在高频刷新场景下应限制并发请求数，避免频繁竞争 `auth.lock`。
2. **最小有效期**：`satisfiesMinValidity` 不仅检查 `remainingMs > 0`，还要求 `remainingMs >= minValidityMs`。这样可减少短期连接中反复刷新令牌的请求风暴。
3. **锁粒度**：`handleUnauthorized`、`refreshCredential`、`commitLogin`、`logout`、`releaseAuthorizationLease` 都在 `withLock` 内写入多个文件。高吞吐客户端应避免在 `await getAccessToken` 上阻塞长时间业务逻辑。
4. **刷新 journal**：每次刷新可能写入三个文件：`auth-state.json`、`refresh/auth.json`、`auth.json`。正常情况下很快落盘；若父进程崩溃，journal 会在下一次 refresh 或 `clearPendingRefresh` 中被清理。
5. **状态快照**：`watch` 每次回调都调用 `getStatus()`，其中包括可选的健康检查和状态解析。UI 层应避免在高频事件处理器中做重工作。

[本节为通用指导，不需要特定源码引用]

## 故障排查指南

### 权限不足导致 state-store.read 抛错

`AuthStateStore.read()` 在 `root` 存在但未准备成功时会返回 `null`；但如果文件存在却因权限无法读取，会调用 `toPosixPermissionError(error)` 向上抛出 POSIX 转换后的错误。

对于凭证存储，`FileStore` 的非 Windows 路径会通过 `openPrivateFile` 严格检查：

- 文件必须是普通文件。
- `uid` 必须等于 `process.getuid()`。
- 不能有 group/other 写权限。
- 不能是符号链接或 FIFO。

若不符合，会抛出 `CredentialStorePermissionError`。`requiresLocalCredentialReset` 会将这类错误识别为“仅重置本地凭据才可恢复”，因此 `logout` 和 `handleUnauthorized` 中的交互错误判断会把它纳入可退回登出的范围。

**排查步骤：**

1. 检查 `dataDir` 所在目录是否被其他用户修改过权限。
2. 检查 `authHome` 与 `namespaceHome` 是否指向预期目录。
3. 在非 Windows 环境确认 `auth-state.json` 和 `auth.json` 没有 group/other 写位。
4. 若不确定能否安全修复，优先调用 `resetLocalCredentials()`，不要手动 `chmod -R 777`。

### 磁盘写坏导致的 TypeError

`AuthStateStore.parseState` 会执行两步危险检查：

1. 如果顶层值不是对象，或对象中包含匹配 `access[_-]?token`、`refresh[_-]?token`、`device[_-]?code`、`code[_-]?verifier` 的 key，会抛出 `TypeError`。
2. 如果 `schemaVersion` 超出范围、`status` 不在已知集合、`clientId` 不为 `mcode-public`、`audience` 不为 `agent-backend`，或 `storeKind` 不满足当前 schema 约束，也会抛出 `TypeError`。

此外，`parseState` 中的 `JSON.parse(raw)` 如果返回非对象，也统一转换为 `TypeError('Invalid OAuth state.')`。

**排查步骤：**

1. 确认没有日志工具直接 dump access token、refresh token 或 code verifier 到 `auth-state.json`。
2. 确认写入进程与读取进程使用相同版本的构建产物，避免 v2 reader 遇到 v1 os-keyring store。
3. 若 `auth-state.json` 确实损坏，调用 `resetLocalCredentials()` 或删除状态目录后重新 `mcode login`。

### `AuthDomainConflictError`：不同 buildEnv/region

`assertLoginStateDomain` 在登录开始时检查：

- 没有 state 或 state 是 `anonymous` 时通过。
- state 含 `buildEnv` 和 `region`。
- state 的 `buildEnv` 与 `region` 必须与请求 namespace 完全一致。

若已登录到 `prod/en`，而当前选项构造了 `prod/cn`，就会抛出 `AuthDomainConflictError`。提示信息会同时打印 active 与 requested 的 buildEnv/region。

**排查步骤：**

1. 确认 `dataDir`、`buildEnv`、`region` 是否与目标后端一致。
2. 若确实要切换区域，请先调用 `logout({ revoke: true })`。
3. 若本地文件权限不可读，`logout` 会降级到 `resetStoredCredentials`，但仍不会自动更换 region。
4. 如果问题是跨用户目录串用，请分别使用独立 `dataDir`。

### 401 后必须重新 device authorize 的原因

HTTP 层对 refresh 失败的判定集中在 `isInvalidRefreshGrant`：只有当错误是 `OAuthProtocolError`、`code === 'invalid_grant'` 且 `httpStatus === 400` 时，`refreshCredential` 才会进入明确的刷新拒绝分支，记录 `pendingRefreshInvalidation`，并把 state 推进到 `anonymous`。

这种情况下：

- 服务端已经拒绝对应 refresh token。
- 客户端不再重试该前代 token。
- `readUsableCredential` 会在匹配 pending invalidation 时抛出 `AuthRequiredError`。
- `handleUnauthorized` 中 `requiresInteractiveLogin` 会把 `AuthRequiredError` 转为 `'logout'`。

因此，401/`invalid_grant` 之后，仅重试旧 token 是不够的；必须先完成一次新的设备授权。

**排查步骤：**

1. 观察 `handleUnauthorized` 返回值是否为 `'logout'`。
2. 若返回值是 `'logout'`，调用 `login` 重新获得 `userCode`。
3. 若刷新失败原因是临时网络错误，`refreshCredential` 会进入 `rejected` 分支或正常失败分支，不应直接跳过重试。
4. 如果刷新持有者进程已在内存中消失，会看到 fresh fence 失效逻辑，而不是普通 retry。

### 常见错误速查表

| 错误 | 触发位置 | 含义与建议 |
|---|---|---|
| `AuthRequiredError` | `readUsableCredential`、`commitLogin`、`finishRefreshInvalidation` | 当前状态不可用；`handleUnauthorized` 应返回 `logout`，引导重新登录。 |
| `AuthLoginCancelledError` | `runLogin`、`sleepWithSignal` | `cancelLogin()` 中断了设备授权，应静默处理或重新发起登录。 |
| `AuthSessionChangedError` | `assertSameLoginEpoch`、`resumeRefreshCommit`、`assertRefreshCurrent` | 当前进程对应的登录已变化，不得直接使用旧 access token。 |
| `AuthScopeUpgradeRequiredError` | `validateRequestedScopes`、`assertCredentialContract` | 权限不足；需让用户重新授权或调整 scope。 |
| `AuthResourceContractMismatchError` | `credentialFromGrant`、`getStatus` | 凭证 client、tokenType 或 audience 不匹配，应重新登录。 |
| `AuthDomainConflictError` | `assertLoginStateDomain` | 已登录区域与当前 buildEnv/region 不一致。 |
| `CredentialStorePermissionError` | `FileStore.openPrivateFile`、`ensurePrivateMode` | 凭证文件不安全；调用 `resetLocalCredentials()`。 |
| `CredentialRecordCorruptError` | `parseStoredCredential`、`parsePayload` | 凭证记录损坏；调用 `resetLocalCredentials()`。 |
| `AuthRefreshCommitPendingError` | `resumeRefreshCommit` | 刷新仍在进行中，需要在上次事务结束后再继续。 |

**小节来源**
- [packages/oauth-core/src/state-store.ts:39-86](file://packages/oauth-core/src/state-store.ts#L39-L86)
- [packages/oauth-core/src/state-store.ts:121-171](file://packages/oauth-core/src/state-store.ts#L121-L171)
- [packages/oauth-core/src/credential-store/file-store.ts:86-219](file://packages/oauth-core/src/credential-store/file-store.ts#L86-L219)
- [packages/oauth-core/src/credential-store/types.ts:42-99](file://packages/oauth-core/src/credential-store/types.ts#L42-L99)
- [packages/oauth-core/src/auth-core.ts:80-141](file://packages/oauth-core/src/auth-core.ts#L80-L141)
- [packages/oauth-core/src/auth-core.ts:1085-1348](file://packages/oauth-core/src/auth-core.ts#L1085-L1348)

## 结论

MiniMax Code 的 OAuth 认证层以 `MCodeOAuthCore` 为中心，用 `AuthStateStore` 做全局状态快照，用 `CredentialStore` 抽象隔离凭据格式，用跨进程锁和 `refresh.id` + `RefreshOwner` 围栏保证刷新不被并发与进程崩溃打破。`AUTH_STATE_SCHEMA_VERSION=2` 与 `storeKind='file'` 的组合提供了向后兼容的安全门：v2 阅读器不会误读旧 `os-keyring` 数据。

对外使用时，推荐策略是：

- 通过 `createMCodeAuthManager` 获取完整生命周期 API。
- 获取令牌时使用 `getAccessToken`，让内部逻辑决定是否刷新。
- 监听 `watch`，把 `anonymous`、`authorizing`、`authenticated`、`expired`、`scope_upgrade_required` 等状态同步给界面。
- 收到 401 或 `'logout'` 时执行 `login`，而不是只重试旧 token。
- 遇到文件或权限错误时优先选择 `resetLocalCredentials()`。

## 附录：示例代码路径

以下为“如何写调用方代码”的路径指引，不重复粘贴具体实现。

### 示例一：获取 AccessTokenLease

推荐调用链是：

`factory.createMCodeAuthManager(options)` → `provider.getAccessToken({ minValidityMs })` → `MCodeOAuthCore.getAccessToken(...)` → 可能的 `handleUnauthorized` → `refreshCredential(...)`。

参考路径：

- [packages/oauth-core/src/token-provider.ts:27-45](file://packages/oauth-core/src/token-provider.ts#L27-L45)
- [packages/oauth-core/src/auth-core.ts:299-341](file://packages/oauth-core/src/auth-core.ts#L299-L341)

`AccessTokenLease` 保证 `scopes` 为 `MCODE_OAUTH_SCOPES`，`audience` 为 `MCODE_OAUTH_AUDIENCE`，并通过 `generation` 与 `expiresAtMs` 让上层判断是否需要重新登录。

### 示例二：监听 watch(AuthStatusSnapshot)

`MCodeOAuthCore.watch` 使用 Node.js `watchFile`，每隔 `statePollIntervalMs` 调用一次 `getStatus()`，然后调用传入的 listener。返回的清理函数用于取消监听。

UI 层应根据 `AuthStatusSnapshot.status`、`generation` 和 `expiresAtMs` 更新头像、登录按钮、权限提示或重新登录入口。

参考路径：

- [packages/oauth-core/src/auth-core.ts:559-582](file://packages/oauth-core/src/auth-core.ts#L559-L582)
- [packages/oauth-core/src/token-provider.ts:8-25](file://packages/oauth-core/src/token-provider.ts#L8-L25)

### 示例三：处理三类认证错误

| 错误类型 | 捕获时机 | 建议动作 |
|---|---|---|
| `AuthRequiredError` | 无可用 credential、状态非法、刷新被明确拒绝 | `handleUnauthorized` → `'logout'` → 调用 `login`。 |
| `AuthSessionChangedError` | `loginEpoch` 变化或 local generation 跳变 | 取消本请求，通知 UI 当前登录已改变。 |
| `AuthTokenExpiredError` | 网络层或上层检测到 access token 过期 | 通过 `handleUnauthorized` 交给 core 决策；core 可能返回 `'logout'` 并要求重新 device authorize。 |

参考路径：

- [packages/oauth-core/src/auth-core.ts:54-97](file://packages/oauth-core/src/auth-core.ts#L54-L97)
- [packages/oauth-core/src/auth-core.ts:343-374](file://packages/oauth-core/src/auth-core.ts#L343-L374)

### 示例四：完整登录、刷新与登出链路

```mermaid
sequenceDiagram
  participant UI as "CLI/TUI"
  participant Manager as "MCodeAuthManager"
  participant Provider as "MCodeTokenProvider"
  participant Core as "MCodeOAuthCore"

  UI->>Manager: login({ onDeviceAuthorization })
  Manager-->>UI: 用户输入 userCode
  UI->>Provider: getAccessToken({ minValidityMs })
  Provider->>Core: 内部尝试 getAccessToken
  alt 本地令牌有效
    Core-->>Provider: AccessTokenLease
  else 已过期或需要刷新
    Provider->>Core: handleUnauthorized(generation)
    Core-->>Provider: 'retry' 或 'logout'
    opt logout
      UI->>Manager: logout({ revoke })
      Manager-->>UI: LogoutResult
      UI->>Manager: login()
    end
  end
  UI->>Manager: getStatus()
  UI->>Manager: watch(snapshot => ... )
```

**图示来源**
- [packages/oauth-core/src/token-provider.ts:27-53](file://packages/oauth-core/src/token-provider.ts#L27-L53)
- [packages/oauth-core/src/auth-core.ts:247-374](file://packages/oauth-core/src/auth-core.ts#L247-L374)
- [packages/oauth-core/src/auth-core.ts:559-582](file://packages/oauth-core/src/auth-core.ts#L559-L582)

**小节来源**
- [packages/oauth-core/src/factory.ts:1-53](file://packages/oauth-core/src/factory.ts#L1-L53)
- [packages/oauth-core/src/token-provider.ts:1-54](file://packages/oauth-core/src/token-provider.ts#L1-L54)
- [packages/oauth-core/src/auth-core.ts:247-582](file://packages/oauth-core/src/auth-core.ts#L247-L582)