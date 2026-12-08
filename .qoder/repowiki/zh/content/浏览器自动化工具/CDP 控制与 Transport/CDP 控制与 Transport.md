# CDP 控制与 Transport

<cite>
**本文引用的文件**
- [packages/browser-core/src/cdp-helper.ts](file://packages/browser-core/src/cdp-helper.ts)
- [packages/browser-core/src/cdp-helper-contracts.ts](file://packages/browser-core/src/cdp-helper-contracts.ts)
- [packages/browser-core/src/browser-page-transport.ts](file://packages/browser-core/src/browser-page-transport.ts)
- [packages/browser-core/src/browser-transport.ts](file://packages/browser-core/src/browser-transport.ts)
- [packages/browser-core/src/cdp-network-diagnostics.ts](file://packages/browser-core/src/cdp-network-diagnostics.ts)
- [packages/browser-core/src/cdp-diagnostic-helpers.ts](file://packages/browser-core/src/cdp-diagnostic-helpers.ts)
- [packages/browser-core/src/operation-timeout.ts](file://packages/browser-core/src/operation-timeout.ts)
- [packages/browser-core/src/program/host-results.ts](file://packages/browser-core/src/program/host-results.ts)
- [packages/browser-core/src/program/types.ts](file://packages/browser-core/src/program/types.ts)
- [packages/browser-core/src/program/page-evaluate.ts](file://packages/browser-core/src/program/page-evaluate.ts)
- [packages/browser-core/src/program/ops.ts](file://packages/browser-core/src/program/ops.ts)
- [packages/browser-core/src/program/errors.ts](file://packages/browser-core/src/program/errors.ts)
- [packages/local-runtime-v2/src/service/browser-use/index.ts](file://packages/local-runtime-v2/src/service/browser-use/index.ts)
- [packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts](file://packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构与职责分层](#项目结构与职责分层)
3. [核心契约与接口约定](#核心契约与接口约定)
4. [CDP 辅助层实现](#cdp-辅助层实现)
5. [浏览器页面 Transport 包装](#浏览器页面-transport-包装)
6. [网络诊断、错误诊断与超时策略](#网络诊断错误诊断与超时策略)
7. [Program Worker 结果与跨进程行为边界](#program-worker-结果与跨进程行为边界)
8. [端到端工作流程](#端到端工作流程)
9. [Provider 无关性设计](#provider-无关性设计)
10. [常见连接问题与排查方法](#常见连接问题与排查方法)
11. [结论](#结论)

## 引言

本章节聚焦 `browser-core` 中面向 Chromium 的 CDP 控制通道，以及将底层 DevTools Protocol 转换为浏览器操作接口的中间层。该层承担三项基础职责：

- 管理浏览器调试器连接、命令超时、事件订阅和中断恢复；
- 暴露可被上层 `BrowserPageTransport`、`BrowserCoreSession` 与 Program 执行路径使用的统一页面传输契约；
- 以 Provider 无关的 Transport 抽象隔离 Electron 与原生 headless Chromium，使同一套动作语义能在不同实现上运行。

需要注意的是，当前仓库中的 `program/` 目录主要描述“页面操作协议、元素定位、动作编排、断言失败与 Host API”的共享逻辑，而非一个独立的浏览器进程管理器。真正的浏览器工作进程启停与通道管理位于 `local-runtime-v2` 的服务层。本文将按代码事实说明这些边界，并在需要时补充运行时层的位置。

## 项目结构与职责分层

`browser-core/src` 中与 CDP 和 Transport 直接相关的文件可分为四层：

| 分层 | 主要文件 | 职责 |
|---|---|---|
| Transport 契约 | `browser-transport.ts`、`browser-page-transport.ts` | 定义浏览器页面生命周期、命令发送、事件监听与评估接口；同时给出 Electron 适配用的窄视图 |
| CDP 封装 | `cdp-helper.ts`、`cdp-helper-contracts.ts` | 维护 CDP 调试器、启用 Dom/Page/Runtime/Network 域、扫描页面、截图、控制台与网络诊断 |
| 诊断支撑 | `cdp-diagnostic-helpers.ts`、`cdp-network-diagnostics.ts` | 统一清理诊断消息、统计请求状态、记录查询重复和丢包提示 |
| 超时与中断 | `operation-timeout.ts` | 为所有 CDP 和页面操作提供可超时的调度信号 |
| Program 语义 | `program/*.ts` | 描述 program op 类型、元素定位、动作执行及 host 结果归一化 |

```mermaid
graph TB
    Contract["BrowserTransport 契约<br/>browser-transport.ts"]
    PageView["页面级 Transport 视图<br/>browser-page-transport.ts"]
    Helper["CDPHelper<br/>cdp-helper.ts"]
    Contracts["CDP 契约<br/>cdp-helper-contracts.ts"]
    Network["CDP 网络诊断<br/>cdp-network-diagnostics.ts"]
    Diagnostics["诊断辅助工具<br/>cdp-diagnostic-helpers.ts"]
    Timeout["超时与中断<br/>operation-timeout.ts"]
    ProgramOps["Program 操作语义<br/>program/ops.ts"]
    Evaluate["页面脚本执行<br/>program/page-evaluate.ts"]

    Contract --> PageView
    Contract --> Helper
    Helper --> Contracts
    Helper --> Network
    Helper --> Diagnostics
    Helper --> Timeout
    Helper --> PageView
    ProgramOps --> Helper
    ProgramOps --> Evaluate
    Evaluate --> Timeout
```

**图表来源**
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [packages/browser-core/src/cdp-helper.ts:1-120](file://packages/browser-core/src/cdp-helper.ts#L1-L120)
- [packages/browser-core/src/cdp-helper-contracts.ts:1-120](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L120)
- [packages/browser-core/src/cdp-network-diagnostics.ts:1-60](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L60)
- [packages/browser-core/src/cdp-diagnostic-helpers.ts:1-60](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L60)
- [packages/browser-core/src/operation-timeout.ts:1-60](file://packages/browser-core/src/operation-timeout.ts#L1-L60)
- [packages/browser-core/src/program/ops.ts:1-60](file://packages/browser-core/src/program/ops.ts#L1-L60)

**本节来源**
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [packages/browser-core/src/cdp-helper.ts:1-120](file://packages/browser-core/src/cdp-helper.ts#L1-L120)

## 核心契约与接口约定

### BrowserTransport 与 CdpTransport

`BrowserTransport` 是 Provider 无关的页面传输下限。它只要求具体 Provider 实现以下能力：

| 成员 | 含义 | 关键约束 |
|---|---|---|
| `start(signal?)` | 附加页面并启用必要 CDP 会话 | Provider 必须在返回前完成必要的 Domain 初始化 |
| `resetConnection?()` | 在命令超时或取消后重置连接而不关闭页面 | 未实现时应允许 fallback 到 `close()` |
| `stopLoading()` | 停止页面加载 | 通常用于导航等待的兜底终止 |
| `close()` | 释放页面与 Provider 资源 | 不应仅作为调试器断开 |
| `send(method, params?, sessionId?, options?)` | 发送一个 CDP 命令 | 必须把调用者取消映射为 `ABORTED`，命令超时映射为 `BROWSER_OPERATION_TIMEOUT` |
| `evaluate(expression, options?)` | 在页面上下文中执行表达式 | 上层可用 `awaitPromise`、`returnByValue` 等选项 |
| `evaluateInAllFrames?(...)` | 在所有已附加帧上下文执行 | 原生 Provider 通过已附加目标会话路由 |
| `listAttachedFrames?()` | 返回扁平化的 OOPIF 会话 | 供拖拽状态等探针读取 iframe |
| `onEvent(listener)` | 订阅 Provider 事件 | 返回注销函数 |
| `waitForEvent(method, timeoutMs?, options?)` | 等待单个事件 | 可用于导航、对话框与特定响应 |

`CdpTransport` 目前只是 `BrowserTransport` 的向后兼容别名，表明当前代码以通用契约为主，而不是保留一份独立的历史名称。

**本节来源**
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

### BrowserEvaluateOptions 与事件类型

`BrowserEvaluateOptions` 表达一次页面 JavaScript 调用的语义：是否等待 Promise、是否传回值、是否视为用户手势、是否在调用外部取消时立即停止，以及命令级超时。

`BrowserTransportEvent` 由 Provider 上报，包含事件方法名、参数和可选的 CDP `sessionId`。`BrowserTransportEventListener` 是其回调函数签名。这两者是 `cdp-helper.ts` 中 DOM 变化、控制台和网络诊断分发的基础数据结构。

**本节来源**
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

### browser-page-transport.ts 的窄契约

`BrowserPageTransport` 使用 `Pick` 只保留真正由页面级逻辑需要的字段：`send`、`evaluate`、`evaluateInAllFrames`、`listAttachedFrames`、`onEvent`、`stopLoading`、`close`。同时从 `browser-transport.ts` 重新导出 `BrowserEvaluateOptions`、`BrowserTransportCommandOptions`、`BrowserTransportEvent` 和 `BrowserTransportEventListener`。

这种设计防止出现第二个逐渐漂移的 Transport 契约，也让依赖方只声明最小表面。Electron 可以通过自己的实现覆盖这些方法，而 CDP 实现也只需满足同样接口。

```mermaid
classDiagram
    class BrowserTransport {
        +start(signal)
        +resetConnection()
        +stopLoading()
        +close()
        +send(method, params, sessionId, options)
        +evaluate(expression, options)
        +evaluateInAllFrames(expression, options)
        +listAttachedFrames()
        +onEvent(listener)
        +waitForEvent(method, timeoutMs, options)
    }

    class BrowserPageTransport {
        +send(method, params, sessionId, options)
        +evaluate(expression, options)
        +evaluateInAllFrames(expression, options)
        +listAttachedFrames()
        +onEvent(listener)
        +stopLoading()
        +close()
    }

    class BrowserTransportEvent {
        +method
        +params
        +sessionId
    }

    class BrowserEvaluateOptions {
        +awaitPromise
        +returnByValue
        +userGesture
        +signal
        +timeoutMs
    }

    BrowserPageTransport ..|> BrowserTransport : "Pick 投影"
```

**图表来源**
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

**本节来源**
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)

## CDP 辅助层实现

### CDPHelper 的角色

`CDPHelper` 不是对 Chrome Driver 的简单封装，而是一个“页面操作控制器”。它持有 `BrowserTransport`，创建 `CDPPageScanner`，负责：

- 确保 CDP debugger 已启动并附加；
- 惰性启用 `Page`、`DOM`、`Runtime`、`Network` 域；
- 维护 DOM 变化标志，避免每次重复扫描；
- 收集控制台输出、异常堆栈和网络请求；
- 在命令中断后保持同一次页面会话，并安全地重新建立监听；
- 通过 `CDPNetworkDiagnostics` 提供分页的网络查询。

构造函数接收 `BrowserTransport` 和一个坐标缩放回调；内部用 transport 的 `start`、`sendCommand` 和事件注册构造页面扫描器。

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:1-160](file://packages/browser-core/src/cdp-helper.ts#L1-L160)

### 连接与调试器附加

`ensureAttached(signal, timeoutMs)` 首先检查外部 abort 状态，然后等待可能的调试器复位 Promise，最后通过 `transport.start(attachSignal)` 发起真实连接。整个过程受 `BROWSER_TIMEOUTS.cdpCommand` 默认保护。

`detach()`、`detachDebugger(force)`、`recoverDebuggerAfterInterruption(timeoutMs)`、`recoverTransportAfterInterruption(timeoutMs, force)` 共同构成中断恢复链路：

- 新 Provider 优先走 `resetConnection`；
- 旧实现退化为 `close()`；
- 网络缓冲区会先标记 reset，再移除 DOM 监听、重置扫描器和控制台诊断；
- 如果存在待处理的 JavaScript 弹窗守护守卫，则延迟恢复，避免因调试器重建丢失弹窗回调。

```mermaid
flowchart TD
    Start(["进入 ensureAttached"]) --> CheckAbort["检查 AbortSignal"]
    CheckAbort --> HasReset{"是否存在调试器复位 Promise？"}
    HasReset -->|是| WaitReset["等待复位且不超过命令超时"]
    HasReset -->|否| CallStart["调用 transport.start"]
    WaitReset --> CallStart
    CallStart --> AttachSuccess["设置 cdpDebuggerAttached"]
    AttachSuccess --> Done(["返回成功"])
    CallStart --> AttachFailed["抛出超时或中断错误"]
```

**图表来源**
- [packages/browser-core/src/cdp-helper.ts:120-220](file://packages/browser-core/src/cdp-helper.ts#L120-L220)
- [packages/browser-core/src/operation-timeout.ts:130-200](file://packages/browser-core/src/operation-timeout.ts#L130-L200)

### 事件订阅与诊断域启动

DOM 监听并不一开始就全部启用，而是按“base → dom → console → network”的顺序初始化：

1. `startDOMListener` 先保证 base 就绪；
2. 并行尝试 `DOM.enable`、`Runtime.enable`、`Network.enable`；
3. base 阶段查找根框架并同步主 frameId；
4. 每个 Listener 初始化过程都记录 Promise，并通过 `domListenerGeneration` 保证旧任务被丢弃；
5. `attachDOMMessageListener` 注册跨域消息分发，并把 `sessionId` 附加的事件过滤为 OOP 帧事件。

当检测到 `DOM.childNodeInserted`、`DOM.childNodeRemoved`、`DOM.attributeModified` 等变更时，`isDirty` 被置位，从而让下一次语义树构建按需刷新。

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:220-420](file://packages/browser-core/src/cdp-helper.ts#L220-L420)

### 页面交互与截图

CDP 层的页面交互并非在 `cdp-helper.ts` 内实现完整的高级 UI 自动化，而是通过以下方式完成：

- `evaluate` 与 `send` 作为原始命令入口；
- 扫描器通过快照、DOM 文档和 AX 树构建可交互元素集合；
- 输入、鼠标和拖拽相关类型集中在 `cdp-helper-contracts.ts`；
- `captureSnapshot` 与截图结果以 `CDPRenderedState`、`CDPConsoleDiagnosticEntry`、`CDPFileUploadResult` 等类型暴露给上层；
- 截图所需的渲染状态、坐标系、视口信息与 DOM 可交互判定由扫描器与契约共同约束。

因此，上层应把 `send`、`evaluate`、`onEvent`、`stopLoading` 和 `close` 视为 CDP 能力的实际边界；高级 UI 动作建议经过 `program/` 的操作层或 `BrowserCore`，而不是手工拼接 CDP JSON-RPC 结构。

### getNodesBySelector 的实现方式

当前实现没有名为 `getNodesBySelector` 的公开方法。CDP 相关节点查询主要通过 `CDPPageScanner` 和快照结构完成：快照节点包含 `backendNodeId`、`nodeName`、`nodeType`、`nodeValue`、`attributes`、`frameId`、`shadowRoots` 和 `contentDocument`。

若上层需要按选择器获取后端节点，应在 `CDPPageScanner` 提供的接口基础上完成；`cdp-helper.ts` 通过 `createPageScanner` 注入 transport 的生命周期和命令发送，使扫描器能始终与同一 CDP 会话保持一致。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Helper as "CDPHelper"
    participant Scanner as "CDPPageScanner"
    participant Transport as "BrowserTransport"
    participant Page as "Chromium 页面"

    Caller->>Helper: startDOMListener()
    Helper->>Transport: send("Page.enable")
    Transport-->>Helper: 已启用
    Helper->>Transport: send("Page.getFrameTree")
    Transport-->>Helper: 根框架信息
    Helper->>Transport: send("DOM.enable")
    Transport-->>Helper: DOM 域就绪
    Helper->>Transport: onEvent(handler)
    Transport-->>Helper: DOM 变更消息
    Helper->>Helper: 标记 isDirty
    Caller->>Helper: 获取语义元素或截图
    Helper->>Scanner: 基于快照重建元素
    Scanner->>Transport: evaluate / send
    Transport-->>Page: DevTools 命令
    Page-->>Transport: CDP 返回值
    Transport-->>Caller: 结构化结果
```

**图表来源**
- [packages/browser-core/src/cdp-helper.ts:260-540](file://packages/browser-core/src/cdp-helper.ts#L260-L540)
- [packages/browser-core/src/cdp-helper-contracts.ts:1-100](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L100)

## 浏览器页面 Transport 包装

`browser-page-transport.ts` 不新增方法，只做两件事：

1. 重新导出 `BrowserEvaluateOptions`、`BrowserTransportCommandOptions`、`BrowserTransportEvent`、`BrowserTransportEventListener`；
2. 把 `BrowserTransport` 投影为只读最小 API。

这种“只读 View”模式带来三个好处：

- **稳定性**：`CDPHelper` 不需要知道 Provider 是否有 `downloadDirectory`、`openTab`、`jsDialogs` 等可选成员；
- **演进安全**：新增 Provider 能力不会污染已有的页面传输消费者；
- **多实现共存**：Electron 与 headless Chromium 可以同时实现同一个 Pick 表面，由更高层选择具体实例。

```mermaid
flowchart LR
    Impl["BrowserTransport 提供者"]
    Pick["browser-page-transport.ts 的 Pick"]
    Consumer["CDPHelper 与页面操作"]

    Impl -->|实现全部接口| Pick
    Pick -->|仅提供所需成员| Consumer
```

**图表来源**
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

**本节来源**
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)

## 网络诊断、错误诊断与超时策略

### 网络诊断：CDPNetworkDiagnostics

`CDPNetworkDiagnostics` 保存一页内主帧的网络请求缓冲，并服务于 query kind `network` 与 wait kind `network`。它的核心设计包括：

- 以 `mainFrameId` 过滤非主帧请求；
- `Network.requestWillBeSent` 创建条目、支持重定向结束上一个 pending 请求；
- `Network.responseReceived` 写入状态码并归类 HTTP 错误；
- `Network.loadingFinished` 与 `Network.loadingFailed` 结束请求；
- 以 `sequence` 排序分页，并按状态、资源类型、URL filter 和 `afterSequence` 切分；
- 限制每页字节数为 `MAX_NETWORK_DIAGNOSTIC_PAGE_BYTES`；
- 连接重置后保留旧条目，但标注 `resetCount`、`lastResetAt`；
- 使用 `NetworkEvictionLedger` 计算最近超出缓存的条数；
- 使用 `NetworkQueryRepeats` 检测完全相同的网络查询是否一直无进展。

当模型在无 new request 的情况下重复查询，或缓冲区因内存限制丢弃更早条目时，会通过 `notice` 字段提示正确用法：携带 `lastSequence`，复现动作后再查询。

```mermaid
flowchart TD
    Receive["收到 Network 事件"] --> IsMain{"是否主帧请求？"}
    IsMain -->|否| Ignore["忽略"]
    IsMain -->|是| Kind{"事件类型"}
    Kind -->|requestWillBeSent| Create["创建 pending 条目"]
    Kind -->|responseReceived| Apply["应用响应并分类状态"]
    Kind -->|loadingFinished| Finish["标记 success 并清除请求"]
    Kind -->|loadingFailed| Fail["标记 failed 并清理错误文本"]
    Create --> Query["page(options) 分页过滤"]
    Apply --> Query
    Finish --> Query
    Fail --> Query
    Query --> Limit["限制条目数量与总字节数"]
    Limit --> Result(["返回 CDPNetworkDiagnosticsPage"])
```

**图表来源**
- [packages/browser-core/src/cdp-network-diagnostics.ts:1-160](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L160)

**本节来源**
- [packages/browser-core/src/cdp-network-diagnostics.ts:1-200](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L200)

### 错误诊断：cdp-diagnostic-helpers

该模块承担三类责任：

- **大小上限**：控制台和网络诊断条目最多 200 条，单页最多 48 KiB；
- **敏感信息清理**：对 URL、控制台消息、堆栈、请求体文本进行脱敏；
- **远程对象摘要**：将 `CDPRemoteObjectSummary` 转为人类可读字符串。

对于 data URL、blob URL、超长 text、堆栈帧数和函数名长度均有裁剪规则。`describeCdpException` 在 `browser-state.js` 附近参与异常结构化，但诊断侧提供的是可序列化的条目和字符串摘要，以便跨进程上报。

**本节来源**
- [packages/browser-core/src/cdp-diagnostic-helpers.ts:1-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L203)

### operation-timeout.ts 的超时与重试语义

该文件不直接处理业务重试，而是定义结构化中断和超时：

| 常量 | 默认值 | 用途 |
|---|---:|---|
| `cdpCommand` | 30,000 | 单次 CDP 命令与调试器附加 |
| `cdpScan` | 30,000 | CDP 页面扫描 |
| `tabOperation` | 60,000 | 标签页操作 |
| `longTabOperation` | 125,000 | 长标签页操作 |
| `ipcHandler` | 275,000 | 上层 IPC 总预算 |

`withTimeout(operation, timeoutMs, label, options)` 是整体超时引擎：

- 拒绝无效超时；
- 把外部 `AbortSignal` 与本地定时器绑定；
- 先在定时分支拒绝，再调用 `controller.abort(error)`；
- 无论正常完成还是失败，都会清理定时器与外部事件监听。

`browserOperationInterruptionCode` 会把 `ABORTED`、`BROWSER_TRANSPORT_CLOSED`、`ACTION_TIMEOUT`、`BACKGROUND_RENDER_QUEUE_TIMEOUT` 等结构化错误统一收敛到 `BrowserOperationInterruptionCode`，使上层能够区分“用户取消”“Transport 关闭”和“浏览器操作超时”。

值得注意的一点是：当前代码没有自动重试实现，重试应由调用方根据 `BROWSER_OPERATION_TIMEOUT`、`TIMEOUT` 等编码做幂等性判断。Program 动作的可重试性由 `RETRYABLE_CODES` 和 `BrowserProgramError.retryable` 表达。

```mermaid
stateDiagram-v2
    [*] --> 运行中
    运行中 --> 已完成 : "Promise 提前完成"
    运行中 --> 超时 : "达到 withTimeout 时限"
    运行中 --> 中止 : "外部 AbortSignal 触发"
    超时 --> 清理 : "clearTimeout 与 removeEventListener"
    中止 --> 清理 : "清理外部监听"
    已完成 --> 清理
    清理 --> [*]
```

**图表来源**
- [packages/browser-core/src/operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)

**本节来源**
- [packages/browser-core/src/operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)

## Program Worker 结果与跨进程行为边界

### 当前代码中的 program 是什么

`packages/browser-core/src/program/` 描述的是 PTC Turn 中 `run_code` 或 `run_script` 所使用的“页面操作程序”协议，不是浏览器进程本身。它包括：

- `types.ts`：`ProgramLocator`、`ProgramOp`、`ProgramEvaluateOp`、`ProgramLoadState`、`ProgramElementState`、`ProgramPageScriptEffects` 等；
- `ops.ts`：`BrowserProgramHost` 与 `BrowserProgramOps.run(op)`，把 op 转发到 goto、click、fill、evaluate、screenshot 等内部方法；
- `page-evaluate.ts`：页面脚本执行的安全校验、站点 eTLD+1 判定、最大结果大小、轮询与效果采集；
- `host-results.ts`：把宿主页面的 tab 操作或抛出的失败转换成 program 结果；
- `errors.ts`：`BrowserProgramError` 及其候选人、不可点击信息和失败工厂；
- `locator-resolver.ts`、`page-script.ts`：定位解析与页面端脚本；
- `actionability.ts`：元素可点击性、重试与等待提交；
- `ops.ts` 中的 `BrowserProgramHost` 提供了 `query`、`inspect`、`waitFor`、`screenshot` 等桥接方法。

### Program 与 BrowserCore 的结果衔接

`programTabResult`、`programThrownResult`、`programTabFailure`、`programTabNotControlledError`、`programCloseNotOwnedFailure` 把底层 tab 操作、失败和权限控制错误统一成 `{ ok, value?, error, step }`。这个形状正是上层 program 库消费的结果。

`readProgramKeepOp` 把 keep 操作解析为 `tabId` 和 `carryover/deliverable` 保留策略。`programOpTabId` 支持从操作自身 `tabId` 或 `target` 中提取目标页。这样，宿主页面拿到的 tab ID 可以再次作为 locator 或 keep 的参数传递。

**本节来源**
- [packages/browser-core/src/program/types.ts:1-120](file://packages/browser-core/src/program/types.ts#L1-L120)
- [packages/browser-core/src/program/host-results.ts:1-200](file://packages/browser-core/src/program/host-results.ts#L1-L200)
- [packages/browser-core/src/program/ops.ts:1-120](file://packages/browser-core/src/program/ops.ts#L1-L120)
- [packages/browser-core/src/program/page-evaluate.ts:1-120](file://packages/browser-core/src/program/page-evaluate.ts#L1-L120)
- [packages/browser-core/src/program/errors.ts:1-120](file://packages/browser-core/src/program/errors.ts#L1-L120)

### 浏览器进程启停与 Channel 通信的实际位置

仓库中没有名为 `worker-process.ts`、`worker-bootstrap.ts`、`program-launcher.ts`、`program-manager.ts`、`program-channel.ts`、`program-config.ts` 的文件。与浏览器 Program Worker 和进程通道相关的路径位于 `local-runtime-v2` 中：

- `packages/local-runtime-v2/src/service/browser-use/index.ts`：Browser Use 服务聚合点；
- `packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts`：Program Executor 与 guest worker 协调；
- `packages/local-runtime-v2/src/service/browser-use/program/guest/worker-path.ts`：guest worker 路径解析。

这些文件负责：

1. 启动 guest worker；
2. 打开宿主机与 guest 之间的 channel；
3. 把宿主持有的 `BrowserCore` 或 transport 能力交给 worker；
4. 把 worker 返回的 page 操作结果转换为 `program/` 期望的结构；
5. 在连接失败、超时或 guest 退出时上报统一错误。

由于上述实现处于另一个 package，此处不再猜测内部字段；对外面开发者而言，最稳的假设是：**`program/` 只负责 op 语义与结果归一化，真正的工作进程生命周期的细节位于 `local-runtime-v2`**。

```mermaid
graph TB
    Subprocess["浏览器 Guest Worker<br/>local-runtime-v2"]
    Channel["宿主机与 Worker 的 Channel"]
    Executor["Program Executor"]
    ProgramCore["browser-core program/"]
    Transport["BrowserTransport"]

    Subprocess --> Channel
    Executor --> Channel
    Channel --> ProgramCore
    ProgramCore --> Transport
```

[此图为概念关系图，不直接映射单一源码文件]

**本节来源**
- [packages/local-runtime-v2/src/service/browser-use/index.ts](file://packages/local-runtime-v2/src/service/browser-use/index.ts)
- [packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts](file://packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts)

## 端到端工作流程

### 连接到 Chromium 并准备页面

典型流程是：

1. 高层 Provider 创建 `BrowserTransport`；
2. `CDPHelper` 构造时拿到 transport；
3. 首次扫描或诊断调用先执行 `ensureAttached`；
4. DOM 监听初始化并启用 `Page`、`DOM`、`Runtime`、`Network` 域；
5. 主帧 ID 确定后开始记录控制台和网络事件；
6. 后续所有 command 通过 `send` 发送，并由 `withTimeout` 控制。

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:120-220](file://packages/browser-core/src/cdp-helper.ts#L120-L220)
- [packages/browser-core/src/cdp-helper.ts:220-420](file://packages/browser-core/src/cdp-helper.ts#L220-L420)

### 执行页面 JavaScript

`page-evaluate.ts` 对 `program` 路径的 evaluate 做了额外约束：

- 只接受纯表达式或函数源码；
- 只允许 http/https 页面；
- 结果序列化后不超过 `MAX_RESULT_BYTES`；
- 运行时间窗口内拦截跨站请求并统计 mutations、submits 与 requests；
- 超时后可能通过 `Runtime.terminateExecution` 配合 transport 等待 margin 强制停止。

对于普通 `BrowserTransport.evaluate`，则由 Provider 决定是否启用 CDP `Runtime.evaluate`、Promise 等待、返回值序列化与超时传播。

**本节来源**
- [packages/browser-core/src/program/page-evaluate.ts:1-200](file://packages/browser-core/src/program/page-evaluate.ts#L1-L200)
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

### 截图

Program 路径下，`screenshot` 操作最终经由 `BrowserProgramOps.screenshot(fullPage)`，并使用 host 提供的截图能力。截图的具体二进制数据、像素转换和存储路径由 Provider 或上层 Browser Core 处理；`CDPHelper` 提供的是渲染状态、坐标缩放与诊断能力。

### 事件与网络观察

`onEvent` 订阅的消息由 `attachDOMMessageListener` 分发到 DOM 脏标记与诊断处理器。`waitForEvent(method, timeoutMs, options?)` 让上层按事件方法等待导航、对话框等。网络观察推荐使用 `CDPHelper.network.page(...)` 并携带 `afterSequence`、`status`、`resourceTypes`、`filter`，避免重复无进展查询。

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:220-540](file://packages/browser-core/src/cdp-helper.ts#L220-L540)
- [packages/browser-core/src/cdp-network-diagnostics.ts:1-160](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L160)

## Provider 无关性设计

该层的关键取舍是：**Protocol 是 CDP，契约是 Transport**。

| 决策 | 优点 | 代价 |
|---|---|---|
| 用 `BrowserTransport` 作为唯一页面下层接口 | Electron 和 headless Chrome 共享动作语义 | Provider 必须理解命令超时与中断结构码 |
| 用 `Pick<...>` 导出 `BrowserPageTransport` | 减少副作用接口扩散 | 新增页面能力仍需更新 Pick |
| 超时集中在 `operation-timeout.ts` | 调用方无需重复编写 timer 清理 | 所有超时都必须显式传入 `label`，否则诊断信息较少 |
| 诊断只返回清理后的条目 | 适合跨进程上报 | 原始大对象不会被序列化，调试时需开启环境变量 |
| Program op 在 `browser-core` 中定义 | 宿主和 guest 可用同一套类型 | 进程边界外的 binary/channel 编解码不在该目录 |

`BrowserTransport` 还明确允许 `resetConnection?()` 作为可选能力，并用注释说明：未实现的 Provider 可在 timeout recovery 中退回 `close()`。这是一种容错取舍——优先保持页面会话，只在必要时销毁 provider 资源。

**本节来源**
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)
- [packages/browser-core/src/browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [packages/browser-core/src/operation-timeout.ts:1-60](file://packages/browser-core/src/operation-timeout.ts#L1-L60)

## 常见连接问题与排查方法

### 无法连接到 Chromium

| 现象 | 可能原因 | 排查方法 |
|---|---|---|
| `CDP debugger attach` 超时 | Chromium 未启动、端口不可达或已崩溃 | 检查启动命令、远程调试端口、代理和网络 |
| `Page.enable` 或 `DOM.enable` 失败 | 页面已分离、session 过期或 Provider 实现不完整 | 查看 `enableListenerDomain` 捕获的 interruption |
| 主帧 ID 为空 | `Page.getFrameTree` 返回结构不符合预期 | 确认当前目标确实是 main frame |
| 诊断消息收不到 | 事件监听尚未初始化或已卸载 | 检查 `domListenerAttached` 与 domain 初始化顺序 |

排查时优先关注 `withTimeout` 的 label，它会把“CDP debugger attach”“CDP debugger recovery”等阶段写进超时错误。

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:120-220](file://packages/browser-core/src/cdp-helper.ts#L120-L220)
- [packages/browser-core/src/cdp-helper.ts:260-540](file://packages/browser-core/src/cdp-helper.ts#L260-L540)

### CDP 命令超时

`BROWSER_TIMEOUTS.cdpCommand` 默认 30 秒，默认由 `ensureAttached` 和 listener domain 启用使用。命令级超时还可通过 `BrowserTransportCommandOptions.timeoutMs` 提供。如果底层 `send` 未按契约把超时转换为 `BROWSER_OPERATION_TIMEOUT`，则上层无法将其识别为可恢复的中断。

推荐做法是让 Provider 在 `send` 中对外层 signal 做早返回，并在超时后返回结构化错误。

**本节来源**
- [packages/browser-core/src/operation-timeout.ts:1-120](file://packages/browser-core/src/operation-timeout.ts#L1-L120)
- [packages/browser-core/src/browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

### Worker 启动失败

虽然 `program/` 目录不包含 worker launcher，但宿主与 worker 通信的典型失败来源是：

- worker 进程找不到或启动失败；
- channel 建立超时；
- guest 返回格式不符合 `host-results.ts` 期望；
- 宿主 tab 已被关闭，result 无法关联到 `tabId`。

排查顺序应为：先确认 guest worker 存活，再检查 channel 是否返回有效 result，最后用 `programTabResult`、`programThrownResult` 与 `programTabFailure` 的输出定位是 tab 不存在、未受控还是 host 抛出。

**本节来源**
- [packages/browser-core/src/program/host-results.ts:1-200](file://packages/browser-core/src/program/host-results.ts#L1-L200)
- [packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts](file://packages/local-runtime-v2/src/service/browser-use/program/program-executor.ts)

### 使用示例与参考路径

因为本说明应避免直接粘贴实现代码，以下是正确的调用位置和参数约定：

| 操作 | 参考位置 |
|---|---|
| 连接并附加调试器 | [ensureAttached](file://packages/browser-core/src/cdp-helper.ts#L120-L160) |
| 启用 DOM、控制台、网络诊断 | [startDOMListener](file://packages/browser-core/src/cdp-helper.ts#L260-L340) |
| 发送 CDP 命令 | [CDPHelper.sendCommand 调用处](file://packages/browser-core/src/cdp-helper.ts#L380-L540) |
| 网络诊断分页 | [CDPNetworkDiagnostics.page](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L160) |
| 控制台与网络诊断清理 | [cdp-diagnostic-helpers](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L120) |
| 页面 JavaScript 执行 | [program page-evaluate](file://packages/browser-core/src/program/page-evaluate.ts#L1-L120) |
| Program screenshot 入口 | [BrowserProgramOps.run](file://packages/browser-core/src/program/ops.ts#L120-L220) |
| 宿主结果格式化 | [programTabResult](file://packages/browser-core/src/program/host-results.ts#L120-L200) |
| 超时与中断 | [withTimeout 与 BROWSER_TIMEOUTS](file://packages/browser-core/src/operation-timeout.ts#L1-L200) |

**本节来源**
- [packages/browser-core/src/cdp-helper.ts:120-540](file://packages/browser-core/src/cdp-helper.ts#L120-L540)
- [packages/browser-core/src/cdp-network-diagnostics.ts:1-160](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L160)
- [packages/browser-core/src/program/ops.ts:120-L220](file://packages/browser-core/src/program/ops.ts#L120-L220)
- [packages/browser-core/src/program/host-results.ts:120-L200](file://packages/browser-core/src/program/host-results.ts#L120-L200)
- [packages/browser-core/src/operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)

## 结论

CDP 控制与 Transport 层的核心价值在于把“Chromium 的异步协议”转化为“稳定、可超时、可诊断、可中断”的页面传输抽象。`BrowserTransport` 是契约中心，`CDPHelper` 是 CDP 状态的实际控制者，`browser-page-transport.ts` 把契约收紧为页面消费者真正需要的子集，`cdp-network-diagnostics.ts` 与 `cdp-diagnostic-helpers.ts` 保证诊断体积可控并可跨进程使用，而 `operation-timeout.ts` 提供统一的死亡线和中断分类。

`program/` 目录进一步扩展了这一抽象：它以结构化 op 替代隐式状态，通过 `BrowserProgramHost` 把页面操作与宿主能力分开，再通过 `host-results.ts` 把底层 tab 失败翻译成 program 可用的结果。真正的浏览器进程启停、channel 和 guest worker 生命周期不属于该目录，而是在 `local-runtime-v2` 的服务层实现，这样 `browser-core` 才能继续专注于协议与语义，而不是具体进程管理。