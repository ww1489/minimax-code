# 资源目录、运行时路径与 Launcher 生命周期

<cite>
**本文引用的文件**
- [packages/mcode-tools-host/README.md](file://packages/mcode-tools-host/README.md)
- [packages/mcode-tools-host/src/resource.ts](file://packages/mcode-tools-host/src/resource.ts)
- [packages/mcode-tools-host/src/runtime-directory.ts](file://packages/mcode-tools-host/src/runtime-directory.ts)
- [packages/mcode-tools-host/src/integration.ts](file://packages/mcode-tools-host/src/integration.ts)
- [packages/mcode-tools-host/src/index.ts](file://packages/mcode-tools-host/src/index.ts)
- [packages/mcode-tools-host/src/resource-manifest.mjs](file://packages/mcode-tools-host/src/resource-manifest.mjs)
- [packages/mcode-tools-host/src/lease-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [packages/mcode-tools-host/test/unit/resource.test.ts](file://packages/mcode-tools-host/test/unit/resource.test.ts)
- [packages/mcode-tools-host/test/unit/resource-manifest.test.ts](file://packages/mcode-tools-host/test/unit/resource-manifest.test.ts)
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心数据模型](#核心数据模型)
4. [系统架构](#系统架构)
5. [关键组件分析](#关键组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与设计特征](#性能与设计特征)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

mcode-tools 是一个由 Host 应用安装、分发和清理的嵌入式 CLI 资源。它不持有凭据，也不直接连接生产环境 API；Host 作为唯一的凭据所有者启动 OAuth 租约 Broker，Launcher 将子进程绑定到该 Broker。资源目录负责提供 `manifest.json`、CLI 入口以及可选的原生包；运行期路径在 `<dataDir>/bin` 中同时暴露共享分发器和 App 专属 launcher；Launcher 生命周期则贯穿验证、写入、占位保护与回收。

整体目标是让多个共享同一个 `dataDir` 的 Desktop 或 TUI 安装包各自运行自己的可执行文件、注册表和 Broker，避免“后写者覆盖”导致的跨账号调用。

**章节来源**
- [packages/mcode-tools-host/README.md:1-23](file://packages/mcode-tools-host/README.md#L1-L23)
- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)

## 项目结构

`@mavis/mcode-tools-host` 将资源校验、Broker 生命周期、Launcher 分发与应用集成解耦为独立模块：

| 模块 | 职责 |
|---|---|
| `resource.ts` | 定义 `McodeToolsManifest` 与 `ValidatedMcodeToolsResource`，实现资源校验、App 专属 bin 目录解析、launcher 安装与移除、占位符保护。 |
| `resource-manifest.mjs` | 校验 schema v3/v4、`entry`、`nativePackages`、`resources` 路径与 SHA-256，并拒绝符号链接及未声明目录。 |
| `runtime-directory.ts` | 创建受保护的临时 Broker 实例目录，强制真实目录、当前用户所有权和 0o700 权限。 |
| `integration.ts` | 组合资源验证、Broker 启动与 launcher 安装；封装成功状态与双向回收。 |
| `lease-broker.ts` | 分配 Broker 端点、管理认证租约生命周期与失效机制。 |
| `index.ts` | 对外统一导出契约、Broker、资源与集成 API。 |
| 测试文件 | 覆盖 resource 输入、schema、Launcher 隔离与多 App 场景。 |

```mermaid
graph TB
    ResourceTS["resource.ts<br/>资源、路径与 Launcher"] --> ManifestMJS["resource-manifest.mjs<br/>Schema 与完整性"]
    ResourceTS --> RuntimeDir["runtime-directory.ts<br/>Broker 私有目录"]
    IntegrationTS["integration.ts<br/>Host 集成编排"] --> ResourceTS
    IntegrationTS --> LeaseBroker["lease-broker.ts<br/>OAuth 租约 Broker"]
    IndexTS["index.ts<br/>对外导出"] --> IntegrationTS
    IndexTS --> ResourceTS
    TestResource["resource.test.ts"] --> ResourceTS
    TestManifest["resource-manifest.test.ts"] --> ManifestMJS
    TestIsolation["launcher-isolation.test.ts"] --> ResourceTS
```

**图表来源**
- [packages/mcode-tools-host/src/resource.ts:1-12](file://packages/mcode-tools-host/src/resource.ts#L1-L12)
- [packages/mcode-tools-host/src/resource-manifest.mjs:1-8](file://packages/mcode-tools-host/src/resource-manifest.mjs#L1-L8)
- [packages/mcode-tools-host/src/runtime-directory.ts:1-4](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L4)
- [packages/mcode-tools-host/src/integration.ts:1-10](file://packages/mcode-tools-host/src/integration.ts#L1-L10)
- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)

**章节来源**
- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [packages/mcode-tools-host/README.md:1-23](file://packages/mcode-tools-host/README.md#L1-L23)

## 核心数据模型

### McodeToolsManifest

`McodeToolsManifest` 是 mcode-tools 嵌入资源的元数据约束，其字段含义如下：

| 字段 | 类型 | 行为与约束 |
|---|---|---|
| `schemaVersion` | `3 \| 4` | 决定原生资源集合和校验规则。v3 表示仅含 `cli.mjs`；v4 额外允许 `registry-js` 许可证及 Windows x64/arm64/ia32 预编译文件。 |
| `packageName` | 字符串 | 必须等于按 `expectedBuildEnv` 推导的预期包名，否则报告 mcode-tools package mismatch。 |
| `version` | 字符串 | 非空字符串，随 `ActiveMcodeToolsHostIntegration.version` 暴露给调用方。 |
| `gitSha` | 字符串 | 非空字符串，用于产物溯源。 |
| `buildEnv` | `'test' \| 'staging' \| 'prod'` | 必须与 `expectedBuildEnv` 精确匹配。 |
| `bedrockLane` | 字符串 | 仅在 test buildEnv 中被允许；非 test 构建携带 lane 会被拒绝。 |
| `nodeRange` | 字符串 | 非空字符串，表示 Node 版本范围。 |
| `entry` | `'cli.mjs'` | 固定为 `cli.mjs`；任何变化都会导致 manifest 兼容失败。 |
| `auth.mode` | `'shared-broker'` | 禁止使用 `shared-local`，且不允许附带平台元信息。 |
| `auth.protocol` | 对象 | 要求 `name`、`version`、`wireVersion` 与实际租赁协议导出一致。 |
| `nativePackages` | 数组 | v3 必须为空；v4 只能有一个 `registry-js`，且 napiVersion 为 `3`、version 为语义化版本。 |
| `resources` | 数组 | 首项必须是 `{ path: 'cli.mjs', sha256 }`，其后按排序匹配 v4 的 native 资源；所有 SHA-256 都必须合法且与文件系统内容一致。 |

此外，`parseManifest` 会逐项检查 `packageName`、`version`、`gitSha`、`nodeRange` 是否为非空字符串，`bedrockLane` 是否为字符串，并对旧字段进行显式拒绝。`McodeToolsRegion` 取值为 `cn` 或 `en`，但内部 dispatcher 把 `en` 视为 `global`。

### ValidatedMcodeToolsResource

`validateMcodeToolsResource` 成功后返回三种运行时引用：

| 字段 | 含义 |
|---|---|
| `rootDir` | 传入的 `resourceDir`，用于后续资源扫描。 |
| `cliPath` | `<resourceDir>/<manifest.entry>`，即嵌入 CLI 的绝对路径。 |
| `manifest` | 经过结构化解析后的 manifest 对象。 |

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:18-55](file://packages/mcode-tools-host/src/resource.ts#L18-L55)
- [packages/mcode-tools-host/src/resource.ts:56-88](file://packages/mcode-tools-host/src/resource.ts#L56-L88)
- [packages/mcode-tools-host/src/resource.ts:540-603](file://packages/mcode-tools-host/src/resource.ts#L540-L603)
- [packages/mcode-tools-host/src/resource-manifest.mjs:17-70](file://packages/mcode-tools-host/src/resource-manifest.mjs#L17-L70)
- [packages/mcode-tools-host/test/unit/resource.test.ts:27-57](file://packages/mcode-tools-host/test/unit/resource.test.ts#L27-L57)

## 系统架构

Host 应用通过 `startMcodeToolsHostIntegration` 完成三个阶段：

1. **资源验证。** 校验 manifest JSON、schema v3/v4、build env、package name、CLI 入口与资源 SHA-256。
2. **Broker 启动。** 分配一个本地端点，可选择私有临时 socket 目录，并在能力文件中写入一次性能力码。
3. **Launcher 分发。** 生成 region 专属 launcher、全局 dispatcher 和私有可能配置文件，再按需替换 `hostBinDir` 中的 fail-closed placeholder。

```mermaid
sequenceDiagram
    participant Host as "Host 应用"
    participant Integration as "integration.ts"
    participant Resource as "resource.ts"
    participant Manifest as "resource-manifest.mjs"
    participant Broker as "lease-broker.ts"
    participant FS as "文件系统"

    Host->>Integration: startMcodeToolsHostIntegration(options)
    Integration->>Resource: validateMcodeToolsResource()
    Resource->>FS: 读取 manifest.json
    Resource->>Manifest: validateEmbeddedResourceManifest()
    Resource->>FS: 校验 CLI 与 embedded 资源 SHA-256
    Manifest-->>Resource: 已声明资源清单
    Resource-->>Integration: ValidatedMcodeToolsResource
    Integration->>Broker: startMcodeToolsAuthLeaseBroker()
    Broker->>FS: 写入 socket 与 capability 文件
    Integration->>Resource: installMcodeToolsLauncher()
    Resource->>FS: 写入 configDir、region launcher、dispatcher、placeholder
    Resource-->>Integration: launcherPath、regionalLauncherPath、resource
    Integration-->>Host: ActiveMcodeToolsHostIntegration
```

**图表来源**
- [packages/mcode-tools-host/src/integration.ts:49-103](file://packages/mcode-tools-host/src/integration.ts#L49-L103)
- [packages/mcode-tools-host/src/resource.ts:56-88](file://packages/mcode-tools-host/src/resource.ts#L56-L88)
- [packages/mcode-tools-host/src/resource-manifest.mjs:63-95](file://packages/mcode-tools-host/src/resource-manifest.mjs#L63-L95)
- [packages/mcode-tools-host/src/lease-broker.ts:48-70](file://packages/mcode-tools-host/src/lease-broker.ts#L48-L70)

**章节来源**
- [packages/mcode-tools-host/src/integration.ts:49-147](file://packages/mcode-tools-host/src/integration.ts#L49-L147)

## 关键组件分析

### 资源校验器 validateMcodeToolsResource

`validateMcodeToolsResource` 是启动前第一道可信边界。它的顺序不可互换：

1. 查找 `manifest.json`；不存在时抛出 manifest 缺失错误。
2. 安全解析 JSON；解析失败时报 manifest not valid JSON。
3. 通过 `parseManifest` 校验 `schemaVersion`、`entry`、必填字符串、`buildEnv`、`auth.mode`、`auth.protocol`、`bedrockLane` 及旧平台字段。
4. 用 `expectedBuildEnv` 校验 manifest `buildEnv` 与 `packageName`。
5. 拼接 `cliPath` 并确认 CLI 存在。
6. 调用 `validateEmbeddedResourceFiles` 校验完整资源集合、路径排序、SHA-256 和符号链接。

如果任一步骤失败，不会留下部分写入状态。只有返回 `ValidatedMcodeToolsResource`，后续步骤才能认为 CLI 和资源哈希均符合发布产物快照。

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:56-88](file://packages/mcode-tools-host/src/resource.ts#L56-L88)
- [packages/mcode-tools-host/src/resource-manifest.mjs:63-95](file://packages/mcode-tools-host/src/resource-manifest.mjs#L63-L95)
- [packages/mcode-tools-host/test/unit/resource.test.ts:88-111](file://packages/mcode-tools-host/test/unit/resource.test.ts#L88-L111)

### Schema v3 与 v4 兼容性

v3 面向历史 staging/prod 锁：`nativePackages` 必须为空，`resources` 只允许 `cli.mjs`。v4 增加 `registry-js` 相关资源，用于 CLI 的系统代理发现。两者共同约束包括：

| 检查项 | v3 | v4 |
|---|---:|---:|
| `schemaVersion` | 接受 | 接受 |
| `entry` | `cli.mjs` | `cli.mjs` |
| `nativePackages.length` | `0` | `1` |
| `nativePackages[0].name` | 不适用 | 必须为 `registry-js` |
| `nativePackages[0].napiVersion` | 不适用 | 必须为 `3` |
| `nativePackages[0].version` | 不适用 | 语义化版本字符串 |
| `resources` 数量 | `1` | 原始清单加 v4 native 条目数 |
| `resources[0].path` | `cli.mjs` | `cli.mjs` |
| 资源哈希格式 | 64 位十六进制 | 64 位十六进制 |
| 目录限制 | 除 `cli.mjs` 外不得出现新目录 | 允许 `native/win32-*` 下的预编译文件 |
| 符号链接 | 拒绝 | 拒绝 |

`validateEmbeddedResourceManifest` 会先按路径排序，并与预期数组做字符串比较；这意味着既不能增删条目，也不能改变期望顺序。`validateEmbeddedResourceFiles` 再次遍历根目录，确保磁盘内容完全等于 `manifest.json` 中的 `resources` 加上 `manifest.json` 自身。

**章节来源**
- [packages/mcode-tools-host/src/resource-manifest.mjs:10-95](file://packages/mcode-tools-host/src/resource-manifest.mjs#L10-L95)
- [packages/mcode-tools-host/test/unit/resource-manifest.test.ts:42-76](file://packages/mcode-tools-host/test/unit/resource-manifest.test.ts#L42-L76)

### resolveMcodeToolsHostBinDir 的路由设计

`resolveMcodeToolsHostBinDir` 输出 `<dataDir>/bin/hosts/<buildEnv>-<sha16>`，其中 `sha16` 是可执行文件名的 UTF-8 SHA-256 前 16 个十六进制字符。

设计动机有三层：

1. **解决最后写者竞争。** 多个 Desktop 包（Test、Staging、Internal、Release）默认使用相同 `dataDir`，并且某些包共享同一 `buildEnv`。如果只用 `<dataDir>/bin`，第二个安装的 App 会重写第一个的 launcher。
2. **用可执行文件身份稳定定位。** Host 可执行文件是区分已安装包的唯一标识；launcher 已经 `exec` 该文件，因此即使两个 App 都是 `staging` 构建，仍可映射到不同目录。
3. **保持可读命名。** `buildEnv` 后缀让问题排查时可直观看到目标构建环境。

App 专属目录由单个 Host App 拥有；共享 `<dataDir>/bin` 保留为 shell、旧 host 或其他外部调用者的回退入口。

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:92-105](file://packages/mcode-tools-host/src/resource.ts#L92-L105)
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts:84-133](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts#L84-L133)

### installMcodeToolsLauncher 的安装流程

函数首先重复调用 `validateMcodeToolsResource`，保证部署路径上的资源快照仍有效。随后依次执行：

1. 计算共享 bin 目录 `integrations/mcode-tools/<region>`，以递归方式创建并以 `0o700` 初始化。
2. 选择 POSIX 或 Windows launcher 渲染路径。
3. 准备全局 dispatcher：Windows 用 `.cmd`，Unix 用 shell script。
4. 如果不存在 `hostBinDir`，或与共享 bin 相同，则直接写入共享目录并返回。
5. 如果是 App 专属目录，则写入 region dispatcher 和 region launcher，并把另一 region 的文件写成 placeholder。
6. 始终同步一份共享 dispatcher，供应用进程之外的调用者使用。

POSIX launcher 清除继承的 `MAVIS_*`、`MINIMAX_DATA_DIR`、沙盒、API/Auth URL、客户端 ID、scope、auth provider、broker endpoint 等环境变量，设置 `ELECTRON_RUN_AS_NODE=1`、`MCODE_REGION`、`MCODE_CONFIG_DIR`、`MCODE_AUTH_PROVIDER=shared-broker`，必要时写入 `MCODE_EXTRA_HEADERS`，最终 `exec` 宿主可执行文件和 CLI。Windows launcher 用 `set local DisableDelayedExpansion` 和显式清空变量实现同类隔离。

当 `hostBinDir` 指向 App 专属目录时，dispatcher 被改写为固定 `ownRegion`，不再探测兄弟 launcher。这样，另一个 region 在此目录里只能是 placeholder，从而无法解析到其他 App 的共享复制品。

```mermaid
flowchart TD
    Start(["installMcodeToolsLauncher"]) --> Validate["validateMcodeToolsResource"]
    Validate --> PrepareConfig["创建 0o700 配置目录"]
    PrepareConfig --> ChooseOS{"Windows ?"}
    ChooseOS -->|是| RenderWinLauncher["渲染 Windows launcher"]
    ChooseOS -->|否| RenderUnixLauncher["渲染 POSIX launcher"]
    RenderWinLauncher --> Dispatcher["渲染 dispatcher"]
    RenderUnixLauncher --> Dispatcher
    Dispatcher --> IsAppOwned{"是否指定 App 专属 hostBinDir ?"}
    IsAppOwned -->|否| WriteShared["写入 dataDir/bin 共享 launcher 与 dispatcher"]
    IsAppOwned -->|是| WriteOwn["写入 App 专属 launcher 与 region dispatcher"]
    WriteOwn --> PlaceOther["另一 region 写 fail-closed placeholder"]
    PlaceOther --> WriteShared
    WriteShared --> Return(["返回 launcherPath、regionalLauncherPath、resource"])
```

**图表来源**
- [packages/mcode-tools-host/src/resource.ts:107-176](file://packages/mcode-tools-host/src/resource.ts#L107-L176)
- [packages/mcode-tools-host/src/resource.ts:468-536](file://packages/mcode-tools-host/src/resource.ts#L468-L536)

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:107-176](file://packages/mcode-tools-host/src/resource.ts#L107-L176)
- [packages/mcode-tools-host/test/unit/resource.test.ts:59-111](file://packages/mcode-tools-host/test/unit/resource.test.ts#L59-L111)

### ensureMcodeToolsPlaceholderLaunchers 的安全机制

Agent bash 会先在 `hostBinDir` 中解析 `mcode-tools`，再回退到 `<dataDir>/bin`。若 App 专属目录为空，shell 可能走到共享目录的最后一份 launcher，从而执行其他 App 的 CLI 和 broker。

`ensureMcodeToolsPlaceholderLaunchers` 通过以下措施阻断该风险：

| 机制 | 说明 |
|---|---|
| 现有文件优先 | 使用 `wx` 创建模式，已存在的 real 或 placeholder launcher 不会被覆盖。 |
| 只补全缺失项 | 对仍然缺少的 launcher 名称写入 placeholder，不对已有 launcher 动刀。 |
| 明确退出码 | placeholder 向标准错误输出“此 App 中 mcode-tools 不可用”，并以退出码 127 结束。 |
| 不清空目录 | 即使集成处于禁用、启动失败或尚未就绪状态，目录仍存在，保证 PATH 解析稳定失败而非静默回退。 |
| 回收时复位 | `removeMcodeToolsLaunchers` 对 `hostBinDir` 执行 `resetToPlaceholderLaunchers`，而不是删除 launcher。 |

placeholder 内容会根据平台分别生成 Windows batch 和 POSIX shell 脚本，同时在清理时删除不属于当前平台的 launcher。

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:178-222](file://packages/mcode-tools-host/src/resource.ts#L178-L222)
- [packages/mcode-tools-host/src/resource.ts:374-420](file://packages/mcode-tools-host/src/resource.ts#L374-L420)
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts:135-190](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts#L135-L190)

### createPrivateBrokerInstance 的错误分支

`createPrivateBrokerInstance` 在父目录上创建 `prefix + mkdtemp` 临时目录，其行为分为三个校验阶段：

```mermaid
flowchart TD
    Ensure["确保父目录存在并具备 0o700 权限"] --> Mktemp["mkdtemp 创建 mt-XXXXXX 临时目录"]
    Mktemp --> SetUnix{"非 Windows ?"}
    SetUnix -->|是| ApplyPerm["chmod 0o700"]
    SetUnix -->|否| Ready["返回目录"]
    ApplyPerm --> Lstat["lstat 读取目录元数据"]
    Lstat --> CheckType{"是真实目录 ?"}
    CheckType -->|否| FailType["抛出“不是真实目录”错误"]
    CheckType -->|是| CheckUID{"UID 属于当前用户 ?"}
    CheckUID -->|否| FailUID["抛出“不是当前用户拥有”错误"]
    CheckUID -->|是| CheckMode{"mode & 07777 == 0700 ?"}
    CheckMode -->|否| FailMode["抛出“实际有效权限不足 0700”错误"]
    CheckMode -->|是| Ready
    ApplyPerm --> TryOK{"设置权限成功 ?"}
    TryOK -->|否| Cleanup["递归删除临时目录并抛出错误"]
```

**图表来源**
- [packages/mcode-tools-host/src/runtime-directory.ts:5-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L5-L34)

错误分支包含三类：

| 分支 | 触发条件 | 结果 |
|---|---|---|
| 非真实目录 | 目标路径已被普通文件、管道或其他设备占据 | 抛出目录非真实目录错误。 |
| 用户所有权不符 | macOS/Linux 下 `uid` 不等于当前进程 UID | 抛出目录必须由当前用户拥有的错误。 |
| 特殊位非法 | 非 Windows 下 `mode & 0o7777` 不等于 `0o700` | 抛出需要有效 0700 权限的错误。 |
| 权限设置失败 | 系统权限策略阻止 `chmod` | 尝试递归删除刚刚创建的临时目录，然后向外抛出底层错误。 |

由于 mkdir、chmod、lstat 和 rm 都是异步 Promise，函数会在失败时确保残留临时目录被清理；但父目录本身不递归删除，由上层控制数据目录生命周期。

**章节来源**
- [packages/mcode-tools-host/src/runtime-directory.ts:1-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L1-L34)

### Host 应用完整安装与启动流程

下面的序列描述了从宿主应用角度启动 mcode-tools 的标准调用路径。它对应 `startMcodeToolsHostIntegration` 的组合行为及其 try/catch 清理逻辑。

```mermaid
sequenceDiagram
    participant App as "Host 应用"
    participant Integration as "startMcodeToolsHostIntegration"
    participant Broker as "startMcodeToolsAuthLeaseBroker"
    participant Resource as "installMcodeToolsLauncher"
    participant Agent as "Agent bash / shell"

    App->>Integration: 传入 dataDir、resourceDir、executable、platform、region
    Integration->>Integration: validateResource(resourceDir, expectedBuildEnv)
    Integration->>Broker: startBroker(dataDir, isolateInstance?, session)
    Broker->>Broker: allocateBrokerEndpoint 与写入 capability 文件
    Integration->>Resource: installLauncher(executable, brokerEndpoint, brokerCapabilityFile, hostBinDir?)
    Resource->>Resource: 写入 region launcher 和 dispatcher
    Resource->>Resource: 若有 hostBinDir 则填入另一 region 的 placeholder
    Integration-->>App: ActiveMcodeToolsHostIntegration
    Agent->>Resource: 解析并执行 hostBinDir/mcode-tools
    Resource->>Broker: 使用 shared-broker 发起 lease 请求
    Broker-->>Resource: 返回短生命期 Access Token
```

**图表来源**
- [packages/mcode-tools-host/src/integration.ts:49-103](file://packages/mcode-tools-host/src/integration.ts#L49-L103)
- [packages/mcode-tools-host/src/resource.ts:107-176](file://packages/mcode-tools-host/src/resource.ts#L107-L176)
- [packages/mcode-tools-host/src/lease-broker.ts:48-70](file://packages/mcode-tools-host/src/lease-broker.ts#L48-L70)

**章节来源**
- [packages/mcode-tools-host/src/integration.ts:49-147](file://packages/mcode-tools-host/src/integration.ts#L49-L147)

## 依赖关系分析

资源模块对外暴露的类型与函数由 `index.ts` 统一导出，形成稳定的三层 API：

```mermaid
classDiagram
    class McodeToolsManifest {
        +number schemaVersion
        +string packageName
        +string version
        +string gitSha
        +string buildEnv
        +string bedrockLane
        +string nodeRange
        +string entry
        +object auth
        +array nativePackages
        +array resources
    }

    class ValidatedMcodeToolsResource {
        +string rootDir
        +string cliPath
        +McodeToolsManifest manifest
    }

    class ResourceExports {
        +validateMcodeToolsResource(options)
        +resolveMcodeToolsHostBinDir(options)
        +installMcodeToolsLauncher(options)
        +ensureMcodeToolsPlaceholderLaunchers(options)
        +removeMcodeToolsLaunchers(options)
    }

    class ManifestExports {
        +validateEmbeddedResourceManifest(value)
        +validateEmbeddedResourceFiles(rootDir, manifest)
    }

    class IntegrationExports {
        +startMcodeToolsHostIntegration(options)
    }

    ResourceExports --> McodeToolsManifest : "读取并返回"
    ResourceExports --> ValidatedMcodeToolsResource : "构造"
    ResourceExports --> ManifestExports : "调用 schema 校验"
    IntegrationExports --> ResourceExports : "依赖资源与 launcher"
```

**图表来源**
- [packages/mcode-tools-host/src/index.ts:1-5](file://packages/mcode-tools-host/src/index.ts#L1-L5)
- [packages/mcode-tools-host/src/resource.ts:18-55](file://packages/mcode-tools-host/src/resource.ts#L18-L55)
- [packages/mcode-tools-host/src/resource-manifest.mjs:17-95](file://packages/mcode-tools-host/src/resource-manifest.mjs#L17-L95)
- [packages/mcode-tools-host/src/integration.ts:49-77](file://packages/mcode-tools-host/src/integration.ts#L49-L77)

关键耦合点：

| 组件 | 直接依赖 | 设计意图 |
|---|---|---|
| `resource.ts` | `resource-manifest.mjs` | 把 schema 与文件系统遍历与路径/launcher 逻辑分离。 |
| `integration.ts` | `resource.js`、`lease-broker.js` | 编排启动顺序并提供统一 dispose 清理。 |
| `lease-broker.ts` | `@mavis/oauth-lease-protocol` | 仅承担租约协议交互，不应访问 Electron 或凭据存储。 |
| `runtime-directory.ts` | Node `fs/promises` | 提供幂等的私有 Broker 目录语义。 |

测试还覆盖了多桌面包共享 `dataDir` 的行为，尤其是 `resolveMcodeToolsHostBinDir` 如何基于不同可执行文件产生不同 hosts 目录，以及 `installMcodeToolsLauncher` 如何保留另一 App 的 regional launcher。

**章节来源**
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts:31-200](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts#L31-L200)
- [packages/mcode-tools-host/test/unit/resource-manifest.test.ts:1-76](file://packages/mcode-tools-host/test/unit/resource-manifest.test.ts#L1-L76)

## 性能与设计特征

本模块没有重型 I/O 循环，主要操作集中在启动阶段的一次 manifest 解析、一次目录枚举和若干小文件写入。值得注意的性能与安全权衡如下：

| 决策 | 收益 | 成本或限制 |
|---|---|---|
| `writeFileIfChanged` 先读后原子改名 | 避免无意义覆盖，减少 inode 更新。 | 需要临时文件和重命名；写入失败时会落盘临时文件。 |
| `samePath` 使用 `path.resolve` 归一化 | 防止相对路径造成的误判。 | 不会跟随符号链接。 |
| 资源 SHA-256 逐个读取 | 在 CLI 启动前发现损坏或篡改的资源。 | 资源变大时校验时间线性增长；应在构建阶段锁定哈希。 |
| 共享目录保留最后一份副本 | 兼容 shell 和外部工具直接调用。 | 必须在回收时按可执行文件过滤，否则会误删其他 App 的 launcher。 |
| 专用 `hostBinDir` 固定 region dispatcher | 防止多 App 间交叉解析，满足 fail-closed 目标。 | 每个已安装 App 都需要自己的 hosts 子目录。 |
| Broker 临时目录强制 `0o700` | 避免同机其他进程通过 socket 或 capability 获得租约。 | 目录被占满或权限受限时需要干净回退。 |

`launchers.removeOwnedLauncherSet` 通过逐文件读取并判断 launcher 是否以当前可执行文件名开头来识别归属，这使其能兼容较早版本生成的 launchers，代价是在大规模 `dataDir` 下会产生更多文件读取。

**章节来源**
- [packages/mcode-tools-host/src/resource.ts:223-263](file://packages/mcode-tools-host/src/resource.ts#L223-L263)
- [packages/mcode-tools-host/src/resource.ts:492-512](file://packages/mcode-tools-host/src/resource.ts#L492-L512)
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts:238-378](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts#L238-L378)

## 故障排查指南

### manifest.json 缺失或不可解析

**现象**

启动时报 `mcode-tools manifest is missing` 或 `mcode-tools manifest is not valid JSON`。

**原因**

- 资源目录未按打包流程生成 `manifest.json`。
- manifest 位于错误层级，例如缺少 `resources/mcode-tools/` 前缀。
- JSON 末尾存在注释、单引号、BOM 或截断。

**处理步骤**

1. 确认 `resourceDir` 与 `manifest.json` 实际一致。
2. 打开 manifest，确保最外层是对象，不存在注释或非标准 JSON。
3. 重新执行资源打包流程，不要手动编辑产物。
4. 如需验证结构，对照 `validateEmbeddedResourceManifest` 的 schema v3 或 v4 条件。

**相关代码位置**

- [packages/mcode-tools-host/src/resource.ts:56-70](file://packages/mcode-tools-host/src/resource.ts#L56-L70)
- [packages/mcode-tools-host/src/resource-manifest.mjs:21-26](file://packages/mcode-tools-host/src/resource-manifest.mjs#L21-L26)

### schema 版本不匹配或路径异常

**现象**

报错中包含 `schema is incompatible`、`paths or hashes are invalid`、`unsupported native resources`。

**原因**

- `schemaVersion` 既不是 `3` 也不是 `4`。
- `entry` 不是 `cli.mjs`。
- v3 的 `nativePackages` 不为空，或 v4 缺少/多出 `registry-js`。
- 资源路径列表长度、首项或排序与期望不一致。
- `sha256` 不符合 64 位十六进制格式。

**处理步骤**

1. 确认构建产物使用了正确的 schema。
2. v3 资源只包含 `cli.mjs`。
3. v4 资源包含 `cli.mjs` 和 `native/registry-js.LICENSE` 及 Windows `native/win32-arm64/registry.node`、`win32-ia32/registry.node`、`win32-x64/registry.node`。
4. 重新生成所有 SHA-256，不要手工对齐哈希。
5. 检查打包器是否插入了多余文件或调整了资源顺序。

**相关代码位置**

- [packages/mcode-tools-host/src/resource-manifest.mjs:21-70](file://packages/mcode-tools-host/src/resource-manifest.mjs#L21-L70)
- [packages/mcode-tools-host/test/unit/resource-manifest.test.ts:31-76](file://packages/mcode-tools-host/test/unit/resource-manifest.test.ts#L31-L76)

### 嵌入式资源 SHA-256 不匹配

**现象**

报错提示某个 `path` 的 sha256 does not match its manifest。

**原因**

- CLI 或 native 二进制被调试器、压缩器或编辑器修改。
- 部署阶段做了二次拷贝、解压错误或增量构建未重新签名。
- Git diff、换行符转换或文本编辑器意外改写了资源。

**处理步骤**

1. 找到报错路径。
2. 重新执行构建脚本生成新的资源目录和 manifest。
3. 不要在 CI 之外修改嵌入产物。
4. 若怀疑符号链接泄露，检查 `native` 目录下是否存在间接文件。

**相关代码位置**

- [packages/mcode-tools-host/src/resource-manifest.mjs:72-95](file://packages/mcode-tools-host/src/resource-manifest.mjs#L72-L95)
- [packages/mcode-tools-host/test/unit/resource.test.ts:101-111](file://packages/mcode-tools-host/test/unit/resource.test.ts#L101-L111)

### 目录权限非法或 Broker 目录不受保护

**现象**

非 Windows 平台出现 Broker directory must be a real directory owned by the current user 或 requires effective 0700 permissions。

**原因**

- 目标目录已被其他用户创建。
- 目录是软链接或普通文件。
- 文件系统设置了 SUID/SGID/Sticky 等特殊位。
- `dataDir/run` 下存在残留 socket 或 capability 文件。

**处理步骤**

1. 删除旧的 `dataDir/run/mt-<label>` 残留目录。
2. 确保当前进程拥有 `dataDir` 及其 `run` 子目录。
3. 在非 Windows 平台检查 `stat -c '%a %U' dataDir/run/mt-<label>`。
4. 不要通过 `chmod 777` 绕过安全检查。
5. 若权限设置失败，临时目录应被自动删除，检查是否有遗留文件。

**相关代码位置**

- [packages/mcode-tools-host/src/runtime-directory.ts:14-34](file://packages/mcode-tools-host/src/runtime-directory.ts#L14-L34)

### placeholder 未清理或 Launcher 仍指向旧 App

**现象**

- Agent 解析 `mcode-tools` 却得到“此 App 中 mcode-tools 不可用”。
- 另一个 App 重启后仍在运行上一个 Broker 的 launcher。
- 共享目录里的 regional launcher 仍然被其他 App 可写或可执行。

**原因**

- 应用未正确调用 `ensureMcodeToolsPlaceholderLaunchers`。
- `removeMcodeToolsLaunchers` 未传入正确的 `dataDir`、`executable`、`region` 或 `hostBinDir`。
- 手动在 `hosts/<buildEnv>-<sha16>` 中删除了 real launcher，但未重新填充 placeholder。
- Windows symlink 或 POSIX permission 阻止写入。

**处理步骤**

1. 检查 `<dataDir>/bin/hosts/<buildEnv>-<sha16>/` 是否仍存在，且包含 `mcode-tools`、`mcode-tools-cn`、`mcode-tools-global`。
2. 确认 App 专属 dispatcher 不包含兄弟 region 探测逻辑。
3. 调用与启动参数一致的 `removeMcodeToolsLaunchers`。
4. 不要手动删除共享 `<dataDir>/bin/mcode-tools`，除非确认没有其他 App 正在使用该目录。
5. 若 Windows 拒绝替换 launcher，检查目录权限与 Antivirus/企业策略，再恢复 placeholder 后重试安装。

**相关代码位置**

- [packages/mcode-tools-host/src/resource.ts:178-222](file://packages/mcode-tools-host/src/resource.ts#L178-L222)
- [packages/mcode-tools-host/src/resource.ts:223-263](file://packages/mcode-tools-host/src/resource.ts#L223-L263)
- [packages/mcode-tools-host/test/unit/launcher-isolation.test.ts:238-378](file://packages/mcode-tools-host/test/unit/launcher-isolation.test.ts#L238-L378)

### Windows symlink 或路径注入错误

**现象**

- Windows 上创建 launcher 时被拒绝。
- Launcher 路径中出现受控字符或未转义引号。
- Windows batch 值转义抛出不受支持字符。

**原因**

- 目标目录不可写、被占用或被安全策略锁定。
- executable、cliPath 或 broker capability 路径含换行、回车、零字节或双引号。
- 文件句柄被其他进程保留。
- Windows 上以 `flag: 'wx'` 写入时同名 placeholder 已存在。

**处理步骤**

1. 检查 `<dataDir>/bin` 和 hosts 目录的 ACL。
2. 避免在 Windows 可执行路径中使用换行、零字节和双引号。
3. 确认 Windows launcher 使用 `\"<executable>\" \"<cliPath>\" %*` 形式的引号包裹，而非原始反斜杠拼接。
4. placeholder 创建遇到 `EEXIST` 时应被视为正常跳过，不需要回滚整个安装。
5. 若怀疑跨进程持有句柄，关闭可能的 Shell、IDE、索引服务或旧 Agent 后再重试。

**相关代码位置**

- [packages/mcode-tools-host/src/resource.ts:420-467](file://packages/mcode-tools-host/src/resource.ts#L420-L467)
- [packages/mcode-tools-host/src/resource.ts:577-588](file://packages/mcode-tools-host/src/resource.ts#L577-L588)
- [packages/mcode-tools-host/src/resource.ts:589-598](file://packages/mcode-tools-host/src/resource.ts#L589-L598)

### Bedrock lane 不合法或非测试构建携带 lane

**现象**

报错提示 non-test manifest must not select a Bedrock lane 或 Bedrock lane is invalid。

**原因**

- production/staging 构建包含 `bedrockLane`。
- lane 包含空格、冒号、点以外的非法字符。
- lane 前后存在空白字符，但未被 trim 后的值拒绝。

**处理步骤**

1. 仅允许 test buildEnv 携带 Bedrock lane。
2. lane 只能使用字母、数字、下划线、点、连字符。
3. 检查打包流水线是否在非 test 构建中硬编码了 lane。

**相关代码位置**

- [packages/mcode-tools-host/src/resource.ts:561-576](file://packages/mcode-tools-host/src/resource.ts#L561-L576)

## 结论

mcode-tools 资源目录、运行时路径和 launcher 的生命周期围绕“资源可验证、Broker 有边界、launcher 有归属”展开：

- `McodeToolsManifest` schema v3 和 v4 共同构成发布物契约，不允许新增未知资源或绕过 `cli.mjs` 入口。
- `validateMcodeToolsResource` 在 launcher 写入前完成 JSON、schema、build env、package name、CLI 存在性和 SHA-256 全部校验。
- `resolveMcodeToolsHostBinDir` 用可执行文件名摘要派生 App 专属目录，化解多 Desktop 包共享 `dataDir` 时的最后写者竞争。
- `installMcodeToolsLauncher` 为 POSIX 和 Windows 分别生成 launcher，写入区域专属配置目录，把 region dispatcher 固定在 App 专属目录，并保持共享分发器供外部回退。
- `ensureMcodeToolsPlaceholderLaunchers` 和 `removeMcodeToolsLaunchers` 共同实现 fail-closed：目录永不回到共享目录，而是先打印明确错误并以退出码 127 停止。
- `createPrivateBrokerInstance` 通过真实目录、当前用户所有权和有效权限检查，阻止 Broker socket 被同机其他主体接管。

对于宿主开发者，推荐在每次启动流程中按 `validateResource → startBroker → installLauncher → ensurePlaceholders` 的顺序执行，并在 `dispose` 中对 launcher 回收与 Broker 释放分别捕获错误，再通过 `AggregateError` 向上报告。资源变更只在构建流水线发生；运行时无需信任磁盘内容，而要用 manifest 与哈希重建可信边界。