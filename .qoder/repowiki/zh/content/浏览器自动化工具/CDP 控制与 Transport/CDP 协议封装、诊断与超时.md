# CDP 协议封装、诊断与超时

<cite>
**本文档引用的文件**
- [cdp-helper.ts](file://packages/browser-core/src/cdp-helper.ts)
- [cdp-helper-contracts.ts](file://packages/browser-core/src/cdp-helper-contracts.ts)
- [cdp-diagnostic-helpers.ts](file://packages/browser-core/src/cdp-diagnostic-helpers.ts)
- [cdp-network-diagnostics.ts](file://packages/browser-core/src/cdp-network-diagnostics.ts)
- [cdp-page-scanner.ts](file://packages/browser-core/src/cdp-page-scanner.ts)
- [cdp-file-upload.ts](file://packages/browser-core/src/cdp-file-upload.ts)
- [operation-timeout.ts](file://packages/browser-core/src/operation-timeout.ts)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与大小约束](#性能与大小约束)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 介绍

本章节聚焦 `browser-core` 中面向 Chromium DevTools Protocol 的三层抽象：**传输控制层**、**页面诊断与扫描能力层**，以及**公开契约边界**。`CDPHelper` 负责 debugger 连接的串行化 attach 与 reset；`cdp-page-scanner` 负责 DOM、可访问性与语义元素查找；`cdp-diagnostic-helpers` 和 `cdp-network-diagnostics` 统一控制台和网络诊断数据的尺寸预算、过滤链与排错提示；`operation-timeout` 通过 `withTimeout`、`abortableDelay` 等工具为每层设定一致的超时边界。

这些模块对外暴露统一的 TypeScript 类型，例如 `CDPConsoleDiagnosticEntry`、`CDPNetworkDiagnosticPage`、`CDPDragGestureOptions`、`CDPFileUploadResult`。它们既是实现细节，也是上层调试数据、网络请求、拖拽手势、文件上传能力的稳定输入输出契约。

## 项目结构

`browser-core/src/cdp-*` 及相关文件按职责分为四类：

| 文件 | 主要职责 |
|---|---|
| `cdp-helper.ts` | `CDPHelper` 生命周期、debugger 连接、DOM 监听、命令发送、截图、拖拽、上传 |
| `cdp-helper-contracts.ts` | CDP 数据、超时常量、拖动参数与结果的公开契约类型 |
| `cdp-diagnostic-helpers.ts` | 诊断条目数量、页面字节数预算、日志开关、URL 与文本脱敏、网络状态匹配 |
| `cdp-network-diagnostics.ts` | 按主帧缓冲网络事件、分页查询、evict 计数、重复查询检测 |
| `cdp-page-scanner.ts` | DOMSnapshot、DOM、Accessibility、Runtime 的融合扫描与语义树 |
| `cdp-file-upload.ts` | 直接设置文件输入或模拟对话框选择器并校验附件数量 |
| `operation-timeout.ts` | `BROWSER_TIMEOUTS`、`withTimeout`、中断错误代码与结构化异常映射 |

```mermaid
graph TB
    Helper["CDPHelper<br/>连接器与命令网关"] --> Scanner["CDPPageScanner<br/>页面扫描与语义树"]
    Helper --> NetworkDiagnostics["CDPNetworkDiagnostics<br/>网络请求缓冲与分页"]
    Helper --> FileUpload["CDPFileUploadHost<br/>文件上传委托"]
    Helper --> Contracts["cdp-helper-contracts.ts<br/>公开契约"]
    Scanner --> Contracts
    NetworkDiagnostics --> Diagnostics["cdp-diagnostic-helpers.ts<br/>诊断常量与脱敏"]
    FileUpload --> Contracts
    Helper --> Timeout["operation-timeout.ts<br/>超时与中断"]
    Scanner --> Timeout
```

**图表来源**
- [cdp-helper.ts:1-200](file://packages/browser-core/src/cdp-helper.ts#L1-L200)
- [cdp-page-scanner.ts:1-120](file://packages/browser-core/src/cdp-page-scanner.ts#L1-L120)
- [cdp-network-diagnostics.ts:1-60](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L60)
- [cdp-diagnostic-helpers.ts:1-25](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L25)
- [cdp-file-upload.ts:1-20](file://packages/browser-core/src/cdp-file-upload.ts#L1-L20)
- [operation-timeout.ts:1-30](file://packages/browser-core/src/operation-timeout.ts#L1-L30)

**本节来源**
- [cdp-helper.ts:1-2248](file://packages/browser-core/src/cdp-helper.ts#L1-L2248)
- [cdp-helper-contracts.ts:1-403](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L403)
- [cdp-diagnostic-helpers.ts:1-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L203)
- [cdp-network-diagnostics.ts:1-298](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L298)
- [cdp-page-scanner.ts:1-1866](file://packages/browser-core/src/cdp-page-scanner.ts#L1-L1866)
- [cdp-file-upload.ts:1-119](file://packages/browser-core/src/cdp-file-upload.ts#L1-L119)
- [operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)

## 核心组件

### `CDPHelper`

`CDPHelper` 是 CDP 协议的统一入口。它接收一个 `BrowserTransport`，并在构造时创建一个 `CDPPageScanner`。`createPageScanner` 把 `transport.start`、`transport.send`、`ensureAttached` 三者交给 scanner，使页面扫描不再直接持有传输细节。

关键内部字段包括：

| 字段 | 语义 |
|---|---|
| `transport` | 当前浏览器 debugger 传输 |
| `cdpDebuggerAttached` | 最近一次 `transport.start()` 是否成功完成 |
| `debuggerResetPromise` | 正在进行的 debugger reset 任务；后续调用串行等待 |
| `domListenerAttached`、`pageDomainEnabled` | DOM、Page、Runtime、Network 域启用状态 |
| `consoleDiagnosticSequence`、`consoleDiagnostics` | 控制台诊断序列号与环形缓冲 |
| `network` | `CDPNetworkDiagnostics` 实例 |
| `isDirty` | DOM 是否需要重新扫描 |

`setTransport(transport)` 在换接新传输时，依次清理旧 DOM 监听、关闭旧 transport、重建 `pageScanner`、重置 `cdpDebuggerAttached`、标记 DOM 脏数据、重置控制台缓冲、关闭保留网络标志，并调用 `network.reset(true)` 让新的 sequence 从零开始。

`getTransport()` 供上层适配器复用同一个 debugger 拥有者，避免重复连接多个调试端口。

**本节来源**
- [cdp-helper.ts:95-200](file://packages/browser-core/src/cdp-helper.ts#L95-L200)
- [cdp-helper.ts:201-270](file://packages/browser-core/src/cdp-helper.ts#L201-L270)

### `ensureAttached(signal?, timeoutMs?)`

该方法承担 debugger attach 的串行化语义：

1. 先执行 `throwIfAborted(signal)`，若外部信号已取消则立即抛出结构化 `AbortError`。
2. 若存在未完成的 `debuggerResetPromise`，使用新的 `timeoutMs` 重新等待该 reset；这保证 detach/reset 不会并发进行。
3. 用 `withTimeout` 包装 `transport.start(attachSignal)`，标签为“CDP debugger attach”。
4. 成功完成后置位 `cdpDebuggerAttached = true`。
5. 返回 `true`。

这意味着：**reset 是串行的**，后续 attach 会等待上一个 reset 结束；而 attach 本身也会被外层操作超时接管。断开由 `detachDebugger(force)` 处理：如果当前未 attach 且没有正在进行 reset，直接返回；否则将 `cdpDebuggerAttached` 置为 `false`，并通过 `resetConnection` 或 fallback 的 `close()` 完成释放。

**本节来源**
- [cdp-helper.ts:235-315](file://packages/browser-core/src/cdp-helper.ts#L235-L315)

### `detach()`、`setTransport()`、`getTransport()` 的重连语义

- `detach()` 停止 DOM 监听，清理控制台缓冲，关闭 network 保留标记，并触发异步 `detachDebugger()`。即使 debugger 尚未 attach，也会尝试恢复状态一致性。
- `setTransport()` 属于“运行时热替换”。它不改变浏览器会话语义，而是替换底层传输、重建扫描器、清空断言缓存。适合多进程 broker、进程重启或 provider 切换场景。
- `getTransport()` 只读暴露当前 transport，便于外层复用 session owner 与事件监听。

`detachDebugger(force)` 中的 `force` 参数同时用于 `recoverTransportAfterInterruption`：当上游希望强制恢复但新 transport 不支持 `resetConnection` 时，可以直接失败而不产生副作用。

**本节来源**
- [cdp-helper.ts:270-330](file://packages/browser-core/src/cdp-helper.ts#L270-L330)
- [cdp-helper.ts:201-240](file://packages/browser-core/src/cdp-helper.ts#L201-L240)

### 事件订阅、截图、可交互元素、拖拽与上传的委托

`startDOMListener` 会先准备 base：确保 debugger 连接、附加 `transport.onEvent` 处理器、按需启用 Page 域、获取 mainFrameId，再并行初始化 dom、console、network 三个域。域初始化通过 `getOrCreateListenerInitialization` 缓存，防止重复 enable。

`sendCommand(method, params, timeoutMs, signal, commandSessionId?)` 是每个 CDP 命令的统一出口：

```mermaid
sequenceDiagram
    participant Caller as "上层调用方"
    participant Helper as "CDPHelper.sendCommand"
    participant Scanner as "CDPPageScanner"
    participant Transport as "BrowserTransport"
    participant Browser as "Chromium CDP"

    Caller->>Helper: sendCommand(method, params, timeoutMs)
    Helper->>Helper: ensureAttached(signal, timeoutMs)
    Helper->>Transport: start(signal)
    Transport-->>Helper: connected
    Helper->>Helper: withTimeout(operation, timeoutMs)
    Helper->>Transport: send(method, params, sessionId, {signal, timeoutMs})
    Transport->>Browser: CDP 命令
    Browser-->>Transport: 返回值或超时
    Transport-->>Helper: promise settle
    Helper-->>Caller: 结果或 OperationTimeoutError
```

**图表来源**
- [cdp-helper.ts:980-1045](file://packages/browser-core/src/cdp-helper.ts#L980-L1045)
- [operation-timeout.ts:120-190](file://packages/browser-core/src/operation-timeout.ts#L120-L190)

事件路由逻辑集中在 `handleDiagnosticMessage`：

- `Network.*` 交给 `CDPNetworkDiagnostics.handleMessage`。
- `Runtime.executionContextCreated/Distroyed/Cleared` 维护 `executionContextFrames`。
- `Runtime.exceptionRevoked` 删除对应异常诊断条目。
- `Page.frameNavigated/frameDetached` 重置 console、network scope 及主帧。
- `Runtime.consoleAPICalled/Runtime.exceptionThrown` 生成 `CDPConsoleDiagnosticEntry`。

具体能力分工如下：

| 能力 | 实现位置 | 委托方式 |
|---|---|---|
| DOM change、console、network | `cdp-helper.ts` | `transport.onEvent` + `handleDiagnosticMessage` |
| DOM 扫描、可交互元素 | `cdp-page-scanner.ts` | `CDPPageScanner.scan` 与 `buildSemanticPageTree` |
| 截图 | `cdp-helper.ts` | `sendCommand('Page.captureScreenshot', ...)` |
| 拖拽手势 | `cdp-helper.ts` | `dispatchDragGesture` 驱动 Input/Pointer CDP |
| 文件上传 | `cdp-file-upload.ts` | `uploadFilesByBackendNodeId` |

截图和拖拽都通过 `sendCommand` 携带超时与 abort signal；截图命令特别注明：对未完成渲染页面的长挂起会卡死 broker 的 30s 工具超时，因此必须受外层 deadline 保护。

**本节来源**
- [cdp-helper.ts:330-700](file://packages/browser-core/src/cdp-helper.ts#L330-L700)
- [cdp-helper.ts:1045-1140](file://packages/browser-core/src/cdp-helper.ts#L1045-L1140)
- [cdp-page-scanner.ts:70-220](file://packages/browser-core/src/cdp-page-scanner.ts#L70-L220)
- [cdp-file-upload.ts:15-119](file://packages/browser-core/src/cdp-file-upload.ts#L15-L119)

## 架构总览

```mermaid
graph TB
    Transport["BrowserTransport"] --> Helper["CDPHelper"]
    Helper --> Scanner["CDPPageScanner"]
    Helper --> Net["CDPNetworkDiagnostics"]
    Helper --> Upload["CDPFileUploadHost"]
    Scanner --> Contracts["cdp-helper-contracts.ts"]
    Net --> Helpers["cdp-diagnostic-helpers.ts"]
    Helper --> Contracts
    Upload --> Contracts
    Scanner --> Timeout["operation-timeout.ts"]
    Helper --> Timeout
    Transport --> Browser["Chromium DevTools Protocol"]
```

**图表来源**
- [cdp-helper.ts:1-2248](file://packages/browser-core/src/cdp-helper.ts#L1-L2248)
- [cdp-page-scanner.ts:1-1866](file://packages/browser-core/src/cdp-page-scanner.ts#L1-L1866)
- [cdp-network-diagnostics.ts:1-298](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L298)
- [cdp-diagnostic-helpers.ts:1-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L203)
- [cdp-helper-contracts.ts:1-403](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L403)
- [operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)

## 详细组件分析

### 公开契约类型：`cdp-helper-contracts.ts`

该文件定义 CDP 数据与行为边界的公开类型。默认超时和路径步数是数字常量，其余为接口、联合类型与取消数据对象。

#### 超时常量与拖拽路径步数

| 常量 | 值 | 语义与约束 |
|---|---|---|
| `DEFAULT_CDP_TIMEOUT_MS` | `15_000` | `sendCommand` 的默认每命令超时。适用于不需要 `BROWSER_TIMEOUTS.cdpCommand=30_000` 的特殊调用 |
| `DRAG_PATH_STEPS` | `8` | 拖拽插值路径的采样点数量 |
| `DRAG_CANCEL_DATA` | 空 items 且 `dragOperationsMask: 0xffff` | 取消拖拽时复用的 `CDPDragData` 对象 |

#### DOM、可访问性与快照

| 类型 | 关键字段 | 语义 |
|---|---|---|
| `DOMNode` | `nodeId`、`backendNodeId`、`nodeName`、`nodeType`、`children`、`frameId` | CDP DOM 节点的最小表示，可用于定位、序列化子树或计算可见元素 |
| `AXNode` | `role`、`name`、`description`、`properties`、`childIds`、`ignored` | Accessibility 节点；可识别无障碍角色、名称与被忽略状态 |
| `DOMSnapshotResult` | `documents[].nodes`、`layout`、`strings` | DOMSnapshot 扁平字符串表、可点击标记、input/textValue/inputChecked/optionSelected 索引 |

`DOMSnapshotResult` 采用索引数组加 `strings` 表的布局，这是为了减少跨协议传输的重复字符串开销。`strings` 中元素被多处引用，因此解包时必须按文档节点的 `nodes` 偏移解释。

#### 拖拽相关

| 类型 | 关键字段 | 语义 |
|---|---|---|
| `CDPDragData` | `items`、`files`、`dragOperationsMask` | HTML5 drag data 模型；空对象即取消态 |
| `CDPDragGestureOptions` | `interceptTimeoutMs`、`commandTimeoutMs`、`signal` | 拦截等待、每个命令的 bounded 超时、外部分配取消 |
| `CDPDragGestureResult` | `mode`、`dragStarted`、`dropDispatched` | 告知调用者是 pointer 模式还是 html5 模式，是否真正触发 drop |

#### 文件上传

| 类型 | 关键字段 | 语义 |
|---|---|---|
| `CDPFileUploadOptions` | `timeoutMs`、`signal` | 对话框等待超时；超过后返回 `FILE_CHOOSER_TIMEOUT` |
| `CDPFileUploadResult` | `filesAttached`、`chooserOpened` | 实际附加文件数；是否打开原生选择器对话框 |

若目标就是已有 `<input type="file">`，实现直接调用 `DOM.setFileInputFiles` 并校验 `files.length === filesAttached`；否则通过 `Page.setInterceptFileChooserDialog` 捕获 `Page.fileChooserOpened`，再向 chooser backend node 写入文件，并最终在 finally 块关闭拦截。

#### 后端节点检查与编辑态

| 类型 | 关键字段 | 语义 |
|---|---|---|
| `CDPBackendNodeInspectionOptions` | `timeoutMs`、`signal`、`commandSessionId` | 限定某个 CDP 会话读取后端节点 |
| `CDPEditableState` | `tag`、`role`、`contentEditable`、`editable`、`focused`、`textLength`、`fingerprint` | 可编辑输入框快照；期望比较结果仅在客户端计算且不回传内容 |
| `CDPFocusedEditableState` | `withinTarget` | 深焦点是否位于目标激活宿主或其后代内 |
| `CDPRenderedState` | `textLength`、`fingerprint` | 页面渲染文字指纹；同样不反向传输内容 |

注意：`matchesExpected` 与 `containsExpected` 被明确标注为“仅页内计算、不回传可编辑或渲染内容”，这是隐私约束的关键点。

#### 控制台诊断

| 类型 | 关键字段 | 语义 |
|---|---|---|
| `CDPConsoleDiagnosticEntry` | `sequence`、`source`、`level`、`timestamp`、`message`、`url`、`lineNumber`、`columnNumber`、`stack` | 单条控制台或异常条目 |
| `CDPConsoleDiagnosticLevelFilter` | `'debug' \| 'info' \| 'log' \| 'warn' \| 'warning' \| 'error'` | 过滤级别；`warning` 会在查询时归一化为 `warn` |
| `CDPConsoleDiagnosticsOptions` | `limit`、`levels`、`filter` | 分页、级别集合与 message 包含搜索 |
| `CDPConsoleDiagnosticsPage` | `entries`、`totalEntries`、`returnedEntries`、`truncated` | 返回分页与截断元信息 |

#### 网络诊断

| 类型 | 字面语义 |
|---|---|
| `CDPNetworkDiagnosticOutcome` | `'pending' \| 'success' \| 'redirect' \| 'http-error' \| 'failed' \| 'canceled' \| 'request failed'` |
| `CDPNetworkDiagnosticStatusFilter` | `'pending' \| 'success' \| 'failed' \| '2xx' \| '3xx' \| '4xx' \| '5xx'` |
| `CDPNetworkDiagnosticResourceType` | 典型 Web 资源类型，未被白名单识别的值会落入 `'other'` |

**本节来源**
- [cdp-helper-contracts.ts:1-200](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L200)
- [cdp-helper-contracts.ts:200-403](file://packages/browser-core/src/cdp-helper-contracts.ts#L200-L403)

### 诊断常量与工具：`cdp-diagnostic-helpers.ts`

| 常量 | 值 | 用途 |
|---|---|---|
| `MAX_CONSOLE_DIAGNOSTIC_ENTRIES` | `200` | 控制台诊断环形缓冲上限 |
| `MAX_CONSOLE_DIAGNOSTIC_PAGE_BYTES` | `48 KiB` | 单页 console JSON 最大字节预算 |
| `MAX_NETWORK_DIAGNOSTIC_ENTRIES` | `200` | 网络请求缓冲上限 |
| `MAX_NETWORK_DIAGNOSTIC_PAGE_BYTES` | `48 KiB` | 单页 network JSON 最大字节预算 |
| `MAX_CONSOLE_STACK_FRAMES` | `8` | 堆栈最多保留 8 帧 |
| `MAX_NETWORK_TEXT_CHARS` | `1_024` | 网络正文脱敏后的最长字符数 |

`browserInputDiagnosticLogger` 提供 `info` 与 `warn`，只有在环境开启 `MAVIS_BROWSER_DEBUG=1` 时才写出到 `console`。这种 opt-in 设计避免在生产环境泄露调试信息。

`sanitizeNetworkDiagnosticUrl(value)` 优先解析 URL：

- `data:` 协议整体替换为 `data:[REDACTED]`。
- `blob:` 保留前缀并对 blob 片段继续应用控制台 URL 脱敏。
- 无法解析时仍然调用通用脱敏器，尽量移除凭据与敏感 query。

`sanitizeNetworkText(value)` 先统一消息再删掉 `data:` 内联文本，最后用 `MAX_NETWORK_TEXT_CHARS` 截断。

`normalizeNetworkResourceType` 做不区分大小写匹配，未知类型一律落到 `'other'`。

`networkStatusMatches(entry, filters)` 支持：

- `pending`、`success`、`failed` 基于 `entry.outcome`。
- `2xx`、`3xx`、`4xx`、`5xx` 由 `entry.status` 除以 100 推导。
- 过滤器为空时表示全部匹配。

`summarizeRemoteObject(remote)` 按优先级返回 `value`、`unserializableValue`、`description`、`subtype='null'`、`className`、`subtype`、`type` 中最有用的文本表示。

`formatConsoleStack(stackTrace)` 最多取 8 个调用帧，格式化函数名、URL、行号和列号。函数名与 URL 分别做消息与 URL 脱敏；行/列均从 0 转为人类视角 1 基索引。

**本节来源**
- [cdp-diagnostic-helpers.ts:1-120](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L120)
- [cdp-diagnostic-helpers.ts:120-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L120-L203)

### 网络诊断过滤链与分页：`CDPNetworkDiagnostics.page(options)`

`page(options)` 是多条件网络过滤的主控函数。其输入包括：

| 选项 | 含义 |
|---|---|
| `afterSequence` | 游标；仅返回严格大于该序列的请求 |
| `status` | 来自 `CDPNetworkDiagnosticStatusFilter` 的多选集合 |
| `resourceTypes` | 资源类型过滤 |
| `filter` | URL 子串匹配 |
| `limit` | 上限 1~200 |
| `readHints` | 是否为诊断查询端点 |

**过滤链顺序：**

```mermaid
flowchart TD
    Start(["page(options)"]) --> Parse["解析 limit、status、resourceTypes、filter、afterSequence"]
    Parse --> FilterAll["按 afterSequence > 阈值过滤"]
    FilterAll --> Status["按 outcome 与 2xx~5xx 过滤"]
    Status --> ResourceType["按 resourceType 过滤"]
    ResourceType --> Substring["按 filter 子串过滤"]
    Substring --> Limit["切取最近的 limitedEntries"]
    Limit --> Build["按序构建候选 page"]
    Build --> SizeCheck{"JSON UTF-8 字节 > 48 KiB？"}
    SizeCheck -->|是| Truncate["截断当前页面"]
    SizeCheck -->|否| AddEntry["加入 entries 继续累加"]
    Truncate --> Page["返回 lastSequence / totalEntries / returnedEntries / truncated"]
    AddEntry --> Page
    Page --> ReadHints{"readHints 开启？"}
    ReadHints -->|否| Return(["无 readHints 响应"])
    ReadHints -->|是| DropCheck["统计 afterSequence 之后的 evict 数量"]
    DropCheck --> RepeatCheck["记录相同 key + revision 的连续重复"]
    RepeatCheck --> Notices["拼接 dropped 与 unchanged repeat 提示"]
    Notices --> Response(["返回 notice / droppedEntries / oldestSequence / unchangedRepeats"])
```

**图表来源**
- [cdp-network-diagnostics.ts:30-140](file://packages/browser-core/src/cdp-network-diagnostics.ts#L30-L140)

**分页与退出条件：**

1. `requestedLimit` 被夹到 `[1, MAX_NETWORK_DIAGNOSTIC_ENTRIES]`。
2. `afterSequence` 会被限制为非负整数。
3. 筛选结果先用 `slice(Math.max(0, totalEntries - limit))` 取最近 N 项，再以逆序逐项尝试拼装完整 page。
4. 每次新增前调用 `Buffer.byteLength(JSON.stringify(candidatePage), 'utf8')`；一旦超过 48 KiB，就放弃该项并返回前面已构建的结果。
5. 最终 page 包含：

| 字段 | 语义 |
|---|---|
| `entries` | 经 `publicEntry` 屏蔽 `requestId`、`startedAtMonotonic`、`loaderId` 的公开条目 |
| `lastSequence` | 当前缓冲的最大 sequence |
| `totalEntries` | 过滤后的总条目数 |
| `returnedEntries` | 本次实际返回条目数 |
| `truncated` | `returnedEntries < totalEntries` |
| `resetCount`、`lastResetAt` | 上次 action 中断后 buffer 重置次数与时间 |
| `droppedEntries`、`oldestSequence` | 诊断查询中发现的不可见历史条目数与最老序列 |
| `unchangedRepeats` | 相同查询在相同 revision 上连续重复的次数 |
| `notice` | 组合后的排错说明 |

**evict 计数与连续重复检测：**

`append(entry)` 插入后，若超出 `MAX_NETWORK_DIAGNOSTIC_ENTRIES`，会从头部移除多余条目，并把每个被移除项的 `sequence` 传给 `NetworkEvictionLedger.record`。`countAfter(afterSequence)` 会遍历 run 区间，统计所有大于 `afterSequence` 的被删除条目。这样 `droppedEntries` 反映的是“客户端已经丢弃、当前查询无法再看到”的数量。

`NetworkQueryRepeats.record(key, revision)` 保存上一次查询的哈希 key 和缓冲区 mutation revision：

- 如果 key 相同且 revision 相同，`repeats` 自增。
- 只要 buffer 中有新请求进入，revision 就会递增；重复查询会得到相同 revision，从而判定“这次查询什么都没抓到”。

**`networkDroppedNotice` 文案要点：**

- 报告 `droppedEntries` 数量；
- 说明每 tab 只保留最新 200 条；
- 告诉用户比 `oldestSequence` 更早的记录已消失；
- 建议以 `afterSequence` 作为 checkpoint，重放触发请求后再查询。

**`networkRepeatNotice` 文案要点：**

- 说明自上次完全相同的查询以来没有 request started/finished/failed；
- 报告连续不变重复次数；
- 建议先操作页面，或使用 `kind: 'network'` 等待带有 filter 的请求完成。

**`markReset` 与 `resetForNavigation` 的关系：**

- `markReset(at)` 给所有 `pending` 请求打 `interrupted=true`，清空 in-flight 请求，累计 reset 次数与时间。
- `resetForNavigation(loaderId?)` 保留与新 loaderId 匹配的请求，清除旧的 evictions 计数，递增 revision。
- `reset(resetSequence?)` 全量清零。
- `resetScope()` 只在主帧监听失效时使用，不清除历史条目，只清空 `mainFrameId` 与请求 map。

**本节来源**
- [cdp-network-diagnostics.ts:1-200](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L200)
- [cdp-network-diagnostics.ts:201-298](file://packages/browser-core/src/cdp-network-diagnostics.ts#L201-L298)
- [cdp-diagnostic-helpers.ts:75-160](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L75-L160)

### 超时体系：`operation-timeout.ts`

`BROWSER_TIMEOUTS` 定义了三层 deadline：

| 配置项 | 毫秒 | 作用层级 |
|---|---|---|
| `cdpCommand` | 30 000 | 单个 CDP 命令或 attach |
| `cdpScan` | 30 000 | 页面扫描 |
| `tabOperation` | 60 000 | 普通 tab 操作 |
| `longTabOperation` | 125 000 | 长时间后台任务 |
| `ipcHandler` | 275 000 | 浏览器 IPC 处理器的顶层 budget |

注释明确指出：内层 deadline 必须早于外层 deadline。隐藏型长期渲染动作可能占用 125s 渲染槽并完成 125s 执行，因此 IPC 层的 275s 需要为两个阶段留出约 25s 清理缓冲。

#### `withTimeout<T>(operation, timeoutMs, label, options)`

`withTimeout` 的行为：

1. 验证 `timeoutMs` 是正有限数，否则抛 `RangeError`。
2. 创建内部 `AbortController`。
3. 如果调用方传入外部 `signal` 且已中止，立即拒绝并关联 `OperationAbortedError`。
4. 注册外部 `signal` 的一次性 abort handler：把原因放入 `OperationAbortedError`，并通过 controller.abort 传播。
5. 启动定时器：`timeoutPromise` 先 reject，再调用 controller.abort，确保结构化超时错误不会被同步 abort 覆盖。
6. 将 `operation` 包装为 promise；若传入函数则用新 signal 执行。
7. `Promise.race([operationPromise, timeoutPromise, externalAbortPromise])` 竞争最先完成者。
8. `finally` 中清除定时器并解除外部 signal listener。

#### 辅助方法

| 方法 | 作用 |
|---|---|
| `abortReason(signal)` | 若 `signal.reason` 是 Error 则直接返回，否则封装为 `OperationAbortedError` |
| `throwIfAborted(signal)` | 已中止则立即抛出 |
| `abortableDelay(ms, signal)` | 可被 abort 的延迟；reject 时清 timer、解 listener |
| `errorCode(error)` | 优先读 `error.code`；否则用正则提取消息中类似 `ACTION_TIMEOUT:` 的大写代码 |
| `browserOperationInterruptionCode(error)` | 标准化中断码 |
| `isBrowserOperationInterruption(error)` | 判断是否为浏览器操作中断 |
| `browserOperationFailure(error)` | 结构化提取 `success:false`、code、原始 error.message、可选 label 与 timeoutMs |

#### 错误码统一映射

| 源 code | 标准化结果 |
|---|---|
| `ABORTED` | `ABORTED` |
| `BROWSER_TRANSPORT_CLOSED` | `BROWSER_TRANSPORT_CLOSED` |
| `ACTION_TIMEOUT` | `BROWSER_OPERATION_TIMEOUT` |
| `BROWSER_OPERATION_TIMEOUT` | `BROWSER_OPERATION_TIMEOUT` |
| `BACKGROUND_RENDER_OPERATION_TIMEOUT` | `BROWSER_OPERATION_TIMEOUT` |
| `BACKGROUND_RENDER_QUEUE_TIMEOUT` | `BROWSER_OPERATION_TIMEOUT` |

`browserOperationFailure` 还从结构化对象中提取 `label` 与 `timeoutMs`。这对上层告警、监控和用户提示非常有用：它可以同时回答“为什么失败”“涉及哪个标签”“等待了多久”。

`OperationTimeoutError` 固定 `code = 'BROWSER_OPERATION_TIMEOUT'`，消息形式为 `BROWSER_OPERATION_TIMEOUT: Operation "<label>" exceeded <timeoutMs>ms`。`OperationAbortedError` 设置 `code = 'ABORTED'`，并把 `reason` 存入 `error.cause`。

`BrowserTransportInterruptionError` 是带 `readonly code` 的 structured error 约定。它的生产者通常是 `browserTransportInterruptionError(code, message)`，配合上层 transport 把连接关闭、超时等失败统一成同一诊断模型。

**本节来源**
- [operation-timeout.ts:1-200](file://packages/browser-core/src/operation-timeout.ts#L1-L200)
- [cdp-helper.ts:990-1055](file://packages/browser-core/src/cdp-helper.ts#L990-L1055)

## 依赖关系分析

```mermaid
classDiagram
    class CDPHelper {
        -transport : BrowserTransport
        -pageScanner : CDPPageScanner
        -network : CDPNetworkDiagnostics
        -cdpDebuggerAttached : boolean
        -debuggerResetPromise : Promise
        +constructor(transport, getInputCoordinateScale)
        +ensureAttached(signal, timeoutMs)
        +detach()
        +setTransport(transport)
        +getTransport()
        +sendCommand(method, params, timeoutMs, signal, sessionId)
        +dispatchDragGesture(source, target, options)
        +getCssViewportSize()
        +startDOMListener(signal)
        +getConsoleDiagnostics(options)
        +getNetworkDiagnostics(options)
    }

    class CDPPageScanner {
        -transport : BrowserTransport
        -command : ScannerCommand
        -ensurePageAttached
        +scan(signal, options)
        +reset()
        +getLastSemanticPageTree()
    }

    class CDPNetworkDiagnostics {
        -sequence : number
        -entries
        -requests : Map
        -evictions : NetworkEvictionLedger
        -queryRepeats : NetworkQueryRepeats
        -resets
        +page(options)
        +handleMessage(method, payload)
        +reset(resetSequence)
        +resetForNavigation(loaderId)
        +markReset(at)
        +resetScope()
    }

    class NetworkEvictionLedger {
        -runs
        +record(sequence)
        +countAfter(afterSequence)
        +clear()
    }

    class NetworkQueryRepeats {
        -last
        +record(key, revision)
    }

    class CDPHelperContracts {
        +DEFAULT_CDP_TIMEOUT_MS
        +DRAG_PATH_STEPS
        +CDPGestureOptions
        +CDPGestureResult
        +CDPFileUploadOptions
        +CDPFileUploadResult
    }

    class DiagnosticHelpers {
        +MAX_CONSOLE_DIAGNOSTIC_ENTRIES
        +MAX_NETWORK_DIAGNOSTIC_ENTRIES
        +sanitizeNetworkDiagnosticUrl(value)
        +sanitizeNetworkText(value)
        +normalizeNetworkResourceType(value)
        +networkStatusMatches(entry, filters)
        +summarizeRemoteObject(remote)
        +formatConsoleStack(stackTrace)
    }

    CDPHelper --> CDPPageScanner : "创建并委托"
    CDPHelper --> CDPNetworkDiagnostics : "持有"
    CDPHelper --> DiagnosticHelpers : "导入常量与脱敏"
    CDPHelper --> CDPHelperContracts : "导入契约"
    CDPNetworkDiagnostics --> NetworkEvictionLedger : "记录 evict"
    CDPNetworkDiagnostics --> NetworkQueryRepeats : "重复查询"
    CDPNetworkDiagnostics --> DiagnosticHelpers : "过滤与脱敏"
```

**图表来源**
- [cdp-helper.ts:1-2248](file://packages/browser-core/src/cdp-helper.ts#L1-L2248)
- [cdp-page-scanner.ts:1-1866](file://packages/browser-core/src/cdp-page-scanner.ts#L1-L1866)
- [cdp-network-diagnostics.ts:1-298](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L298)
- [cdp-helper-contracts.ts:1-403](file://packages/browser-core/src/cdp-helper-contracts.ts#L1-L403)
- [cdp-diagnostic-helpers.ts:1-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L203)

**本节来源**
- [cdp-helper.ts:1-2248](file://packages/browser-core/src/cdp-helper.ts#L1-L2248)
- [cdp-network-diagnostics.ts:1-298](file://packages/browser-core/src/cdp-network-diagnostics.ts#L1-L298)
- [cdp-diagnostic-helpers.ts:1-203](file://packages/browser-core/src/cdp-diagnostic-helpers.ts#L1-L203)

## 性能与大小约束

Cdp 实现使用多项显式预算限制，避免一次性把整个页面、整个控制台或所有网络请求序列化进内存：

| 约束 | 位置 | 效果 |
|---|---|---|
| `MAX_CONSOLE_DIAGNOSTIC_ENTRIES = 200` | `cdp-diagnostic-helpers.ts` | 控制台环形缓冲最多 200 条 |
| `MAX_CONSOLE_DIAGNOSTIC_PAGE_BYTES = 48 KiB` | `cdp-diagnostic-helpers.ts` | console page JSON 达到后提前终止追加 |
| `MAX_NETWORK_DIAGNOSTIC_ENTRIES = 200` | `cdp-diagnostic-helpers.ts` | 网络请求环形缓冲上限 |
| `MAX_NETWORK_DIAGNOSTIC_PAGE_BYTES = 48 KiB` | `cdp-diagnostic-helpers.ts` | network page JSON 达到后提前截断 |
| `MAX_CONSOLE_STACK_FRAMES = 8` | `cdp-diagnostic-helpers.ts` | 控制台堆栈只保留最近 8 帧 |
| `MAX_NETWORK_TEXT_CHARS = 1_024` | `cdp-diagnostic-helpers.ts` | 网络摘要正文截断长度 |
| `limit ∈ [1, 200]` | `cdp-network-diagnostics.ts` | 网络查询不允许无界返回 |
| `afterSequence ≥ 0` | `cdp-network-diagnostics.ts` | 游标始终合法非负 |
| `BROWSER_TIMEOUTS.cdpCommand = 30s` | `operation-timeout.ts` | 单个命令不会无限挂起 |
| `timeoutMs 必须为正有限数` | `operation-timeout.ts` | 非法 timeout 提前报错，避免静默常驻定时器 |

此外，DOM 变更不是每次立即重建语义树，而是通过 `isDirty`、`lastDOMChangeTime`、`domChangeCount` 与 `waitForDOMStable` 合并短时间抖动。控制台远程对象会调用 `Runtime.releaseObject`，避免对象引用泄漏到 Chromium 侧。

## 故障排查指南

### 常见错误与排查步骤

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 连接被占用 | 多个 `BrowserTransport` 指向同一 Chromium，或旧 debugger 未 detach | 调用 `getTransport()` 确认共享唯一 owner；复用已有 helper；必要时调用 `setTransport` 完成干净热替换 |
| `Runtime.evaluate` 返回值过大 | 返回值超过 CDP/序列化限制 | 不要一次性拉取大 DOM；改为服务端脚本或分片；结合 `summary` 而非完整 object handle |
| CDP 命令 30 s 超时 | 页面未完成、长动画、未就绪的 `Page.captureScreenshot` | 先用 `waitForDOMStable`；再用 `sendCommand` 带更小 `commandTimeoutMs`; 观察是否返回 `BROWSER_OPERATION_TIMEOUT` |
| 页面未加载导致节点为空 | 导航未完成、selector 不存在、mainFrame 尚未学习 | 先检查 `getNetworkDiagnostics({ status:['pending','success'], filter:url })`；再 `scan()`；打印 `getMainF rameId()` |
| 网络查询无新条目 | buffer 已 evict；或未启用 `readHints` | 记录 `lastSequence`，重放触发动作后用 `afterSequence` 查询；打开 `readHints` 获得 `droppedEntries` 和提示 |
| 相同查询一直返回同页 | `NetworkQueryRepeats` 检测到相同 key + revision | 使用 `unchangedRepeats`；操作页面或改用 `wait kind: 'network'` |
| 拖拽未 drop | `CDPDragGestureResult.dropDispatched=false` | 查看 `mode`；增大 `interceptTimeoutMs`；缩短或调整坐标缩放 |
| 文件上传未观察到 | `filesAttached !== files.length` | 检查目标是否为 `<input type="file">`；查看 `FILE_CHOOSER_TIMEOUT`、`FILE_UPLOAD_NOT_OBSERVED` |
| 控制台输出为空 | 未到达主帧、未初始化 Runtime、或过滤级别不对 | 调用 `ensureConsoleDiagnosticsReady(signal)`；检查 `levels` 中 `warning` 会被归一为 `warn` |
| 诊断信息泄漏 | 未在测试机开启 opt-in | 生产环境不要把 `MAVIS_BROWSER_DEBUG=1` 设为默认值；只有本地调试才应打开 |

### 示例流程：连接、执行 CDP 命令、处理异常

```mermaid
sequenceDiagram
    participant Client as "调用方"
    participant Helper as "CDPHelper"
    participant Transport as "BrowserTransport"
    participant Browser as "Chromium CDP"

    Client->>Transport: 建立连接到 Chromium 调试端点
    Transport-->>Client: transport 就绪
    Client->>Helper: new CDPHelper(transport)
    Client->>Helper: sendCommand("Runtime.evaluate", { expression })
    Helper->>Helper: ensureAttached(timeoutMs)
    Helper->>Transport: start(attachSignal)
    Transport->>Browser: DevTools connect
    Browser-->>Transport: attached
    Helper->>Transport: send(method, params, timeoutMs, signal)
    Transport->>Browser: Runtime.evaluate
    Browser-->>Transport: value 或错误
    Transport-->>Helper: promise resolve/reject
    Helper-->>Client: 返回值或结构化超时错误
```

**图表来源**
- [cdp-helper.ts:980-1055](file://packages/browser-core/src/cdp-helper.ts#L980-L1055)
- [cdp-helper.ts:235-270](file://packages/browser-core/src/cdp-helper.ts#L235-L270)
- [operation-timeout.ts:120-190](file://packages/browser-core/src/operation-timeout.ts#L120-L190)

#### 处理 `describeCdpException` 抛出的异常

CDP 异常通常由 `browser-state.ts` 中的 `describeCdpException` 与 `isRecord` 等辅助判断。高层调用应遵循以下原则：

1. **先判断是否属于浏览器操作中断。**  
   使用 `isBrowserOperationInterruption(error)` 判断，再使用 `browserOperationFailure(error)` 取出 `code`、`error`、`label`、`timeoutMs`。

2. **区分 `ABORTED` 与 `BROWSER_OPERATION_TIMEOUT`。**  
   `ABORTED` 表示调用方主动取消；`BROWSER_OPERATION_TIMEOUT` 表示命令、attach、scanner 或 transport 层面的 deadline 到期。

3. **对 CDP 连接问题做 recover，但不要吞掉非中断异常。**  
   `sendCommand` 只对 `isBrowserOperationInterruption` 调用 `recoverDebuggerAfterInterruption`；其他 CDP 错误会原样向上抛出。

4. **不要假设 `code` 一定存在。**  
   `errorCode` 会退回从 `Error.message` 正则提取，若都不是大写单词前缀，会返回 `undefined`。

5. **超大返回值应视为“不可序列化”或“需要分片”**，而不是盲目重试。对于截图，应先稳定页面，再使用 `Page.captureScreenshot`，并注意它可能因渲染未完成而长时间挂起。

6. **节点为空时应先查诊断，再改 selector。**  
   用 `getNetworkDiagnostics` 看导航状态，用 `getConsoleDiagnostics` 看前端报错，用 `getLastSemanticPageTree` 对比语义树与实际 UI。

**本节来源**
- [operation-timeout.ts:60-170](file://packages/browser-core/src/operation-timeout.ts#L60-L170)
- [cdp-helper.ts:980-1055](file://packages/browser-core/src/cdp-helper.ts#L980-L1055)
- [cdp-helper.ts:1045-1140](file://packages/browser-core/src/cdp-helper.ts#L1045-L1140)
- [cdp-network-diagnostics.ts:30-140](file://packages/browser-core/src/cdp-network-diagnostics.ts#L30-L140)

## 结论

`CDPHelper` 不是简单的 `BrowserTransport` 代理。它集中实现了三件重要事情：**串行化的 debugger attach/reset**、**稳定的诊断数据边界**，以及**多层级超时映射**。

- `cdp-helper-contracts.ts` 定义了对外公开的 CDP 数据与行为边界，其中 `DEFAULT_CDP_TIMEOUT_MS = 15_000` 和 `DRAG_PATH_STEPS = 8` 是最容易误用也最容易调优的两个数字。
- `cdp-diagnostic-helpers.ts` 把控制台与网络的诊断输出控制在 200 条、48 KiB 的范围内，并提供 `MAVIS_BROWSER_DEBUG=1` 的本地 opt-in 输出。
- `CDPNetworkDiagnostics.page` 的 `afterSequence` 游标、`status` / `resourceTypes` / `filter` 多条件过滤、以及 `droppedEntries`、`oldestSequence`、`unchangedRepeats`、`notice` 构成一套可排错的网络分页契约。
- `operation-timeout.ts` 的 `BROWSER_TIMEOUTS` 与 `withTimeout` 把所有超时收敛到 `BROWSER_OPERATION_TIMEOUT`、`ABORTED` 与 `BROWSER_TRANSPORT_CLOSED`，并通过 `browserOperationFailure` 产出可监控的结构化错误。

正确使用这套 API 的方法是：始终以 `withTimeout`、`signal` 与 `BROWSER_TIMEOUTS` 包裹外部输入，通过公开契约消费诊断数据，并在遇到 `ABORTED`、`BROWSER_OPERATION_TIMEOUT`、连接丢失或空节点时，优先查看诊断分页与 `notice` 文案，再决定是否重试、重放或修改页面动作。