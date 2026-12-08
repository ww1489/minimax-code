# 页面 Transport 与程序式操作结果

<cite>
**本文档引用的文件**
- [browser-transport-types.ts](file://packages/browser-core/src/browser-transport-types.ts)
- [browser-page-transport.ts](file://packages/browser-core/src/browser-page-transport.ts)
- [browser-transport.ts](file://packages/browser-core/src/browser-transport.ts)
- [page-evaluate.ts](file://packages/browser-core/src/program/page-evaluate.ts)
- [locator-resolver.ts](file://packages/browser-core/src/program/locator-resolver.ts)
- [types.ts](file://packages/browser-core/src/program/types.ts)
- [ops.ts](file://packages/browser-core/src/program/ops.ts)
- [host-results.ts](file://packages/browser-core/src/program/host-results.ts)
- [errors.ts](file://packages/browser-core/src/program/errors.ts)
- [browser-tabs.ts](file://packages/browser-core/src/browser-tabs.ts)
- [page-script.ts](file://packages/browser-core/src/program/page-script.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：典型调用流程示例](#附录典型调用流程示例)

## 简介

`Browser Core` 的页面 transport 层负责把底层浏览器会话包装成面向上层 Provider、Electron adapter 与 `program/` 库的稳定契约。它由两个部分组成：一是稳定的传输面（`browser-transport-types.ts`、`browser-page-transport.ts`、`browser-transport.ts`），二是面向 Playwright 风格 API 的程序执行栈（`program/types.ts`、`program/ops.ts`、`program/page-evaluate.ts`、`program/locator-resolver.ts`、`program/host-results.ts`）。

前者保证 Browser Core 不持有 provider 生命周期，只暴露 `send | evaluate | evaluateInAllFrames | listAttachedFrames | onEvent | stopLoading | close`；后者保证 `run_code` 中的每个 Playwright 方法调用都被翻译成一个类型安全的 `ProgramOp`，再由固定页脚本在受控的安全窗口内执行，并把副作用、网络请求、DOM 变更与导航统一返回给上层 program library。

## 项目结构

程序相关代码集中在 `packages/browser-core/src/program`，transport 定义位于同包的根级文件：

```mermaid
graph TB
    subgraph "Transport 契约"
        TTypes["browser-transport-types.ts<br/>BrowserTransportCommandParams"]
        BTransport["browser-transport.ts<br/>BrowserTransport / BrowserPageLifecycle"]
        PTransport["browser-page-transport.ts<br/>BrowserPageTransport Pick"]
    end

    subgraph "程序执行栈"
        Types["program/types.ts<br/>ProgramLocator / ProgramOp"]
        Ops["program/ops.ts<br/>BrowserProgramHost / BrowserProgramOps"]
        Eval["program/page-evaluate.ts<br/>runPageScript"]
        Locator["program/locator-resolver.ts<br/>callAtLocator / callAtBackendNode"]
        HostResults["program/host-results.ts<br/>tab 结果转换"]
        Errors["program/errors.ts<br/>BrowserProgramError"]
        Script["program/page-script.ts<br/>PROGRAM_PAGE_SOURCE"]
    end

    TTypes --> BTransport
    BTransport --> PTransport
    PTransport --> Eval
    Eval --> Locator
    Ops --> Types
    Locator --> Script
    Ops --> HostResults
    HostResults --> Errors
```

**图表来源**
- [browser-transport-types.ts:1-2](file://packages/browser-core/src/browser-transport-types.ts#L1-L2)
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)
- [page-evaluate.ts:1-110](file://packages/browser-core/src/program/page-evaluate.ts#L1-L110)
- [locator-resolver.ts:1-35](file://packages/browser-core/src/program/locator-resolver.ts#L1-L35)
- [types.ts:1-35](file://packages/browser-core/src/program/types.ts#L1-L35)
- [ops.ts:1-30](file://packages/browser-core/src/program/ops.ts#L1-L30)
- [host-results.ts:1-30](file://packages/browser-core/src/program/host-results.ts#L1-L30)

**小节来源**
- [browser-transport-types.ts:1-2](file://packages/browser-core/src/browser-transport-types.ts#L1-L2)
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)

## 核心组件

### Transport 契约

`BrowserTransportCommandParams = Record<string, unknown>` 是 provider transport 命令参数的通用占位类型。它本身不含字段约束，只说明“provider 可接收任意键值”；具体的安全边界不在这里声明，而是由各命令调用方的解析与 CDP 调用侧完成。它的存在意义是让 `BrowserTransport.send` 具备跨实现的一致性签名，而不引入具体协议数据。

`BrowserPageTransport` 是一个 `Pick<BrowserTransport, 'send' | 'evaluate' | 'evaluateInAllFrames' | 'listAttachedFrames' | 'onEvent' | 'stopLoading | close'>`。这是整个设计的关键决策：

1. 它只向 CDPHelper 等内部消费者暴露窄接口，避免第二份 transport 契约随着 Electron 与 headless 实现漂移。
2. 由于 `Pick` 基于单一权威接口，新增的生命周期能力不会意外出现在“页级 view”上。
3. Electron adapter 仍能共享同一 provider transport owner：它拿到的是同一个 `BrowserTransport` 实例上的子集，而不是各自维护另一张接口表。

**小节来源**
- [browser-transport-types.ts:1-2](file://packages/browser-core/src/browser-transport-types.ts#L1-L2)
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)

### 事件与选项

| 名称 | 含义 |
|---|---|
| `BrowserEvaluateOptions.awaitPromise` | 是否等待表达式返回的 Promise。 |
| `BrowserEvaluateOptions.returnByValue` | 是否把返回值按 JSON 拷贝回，而不是返回对象句柄。 |
| `BrowserEvaluateOptions.userGesture` | 声明由用户手势触发，允许某些权限检查以 gesture 为条件。 |
| `BrowserEvaluateOptions.signal` | 调用方中止信号；取消时需拒绝 `ABORTED`。 |
| `BrowserEvaluateOptions.timeoutMs` | 每命令截止时间；Provider 可收紧。 |
| `BrowserTransportEvent.method` | CDP 事件方法名，例如 `Page.frameNavigated`、`Fetch.requestPaused`、`Runtime.exceptionThrown`。 |
| `BrowserTransportEvent.params` | 事件参数。 |
| `BrowserTransportEvent.sessionId` | 承载事件的 CDP session，供跨目标事件路由。 |
| `BrowserTransportCommandOptions.signal` | 仅用于放弃调用方等待并丢弃迟到响应，使已到达 Chromium 的后续命令仍可按新逻辑处理。 |
| `BrowserTransportCommandOptions.timeoutMs` | 单条命令超时，Provider 可替换为更严格的 limit。 |

事件生命周期由 Provider 侧订阅与派发决定。Browser Core 的典型期望顺序是：`connection` / `opened` 建立页面会话 → `onEvent` 开始报告 `Page.javascriptDialogOpening/Closed`、`Page.frameNavigated`、`Fetch.requestPaused`、`Network.requestWillBeSent`、`Runtime.exceptionThrown`、`Runtime.consoleAPIInvoked` 等 → 动作窗口打开时按需开启 Fetch 拦截、计数 DOM 变更与表单提交 → 动作结束或主帧提交新文档后关闭拦截与监听 → `closed` 清理资源。`waitForEvent(method, timeoutMs, options)` 是这一生命周期的同步等待入口；它使用 `commandOptions` 携带 `signal`，因此被上层 command signal 取消时同样会短路。

Provider 需要把这些 CDP 事件映射为统一的 `BrowserTransportEventListener` 回调；当 `jsDialogs` 未提供时，Browser Core 只能依赖 CDP Page domain 的报告，因此 Provider 必须保证 `start(signal)` 完成后已启用 `Page` 域，并且对 `resetConnection()` 后的重连也重新启用。

**小节来源**
- [browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

## 架构总览

下面的时序图把一次程序式调用从 sandbox 走到浏览器主世界的全链路串起来：sandbox 构造 `ProgramOp` → `BrowserProgramOps.run` 分派 → locator resolver 注入固定脚本 → transport.evaluate 进入受保护的 origin window → fetch 拦截与结果上限截断 → 宿主能力完成鼠标、键盘、导航与诊断 → host-results 把失败归一为 `{ ok, error, step }`。

```mermaid
sequenceDiagram
    participant Sandbox as "sandbox run_code"
    participant Ops as "BrowserProgramOps"
    participant Resolver as "locator-resolver"
    participant Transport as "BrowserPageTransport"
    participant Script as "页面 PROGRAM_PAGE_SOURCE"
    participant Effects as "fetch 效果窗口"
    participant Results as "host-results"

    Sandbox->>Ops: "run(op)"
    Ops->>Resolver: "resolve target"
    Resolver->>Transport: "Runtime.evaluate(expression)"
    Transport->>Script: "origin 校验 + effect counter"
    Script->>Effects: "Fetch.enable 跨站请求拦截"
    Effects-->>Script: "mutations / submits / requests"
    Script-->>Transport: "JSON ≤ 256 KiB"
    Transport-->>Ops: "ProgramPageResponse"
    Ops->>Results: "programTabResult / programThrownResult"
    Results-->>Sandbox: "{ ok, value?error, step }"
```

**图表来源**
- [ops.ts:108-183](file://packages/browser-core/src/program/ops.ts#L108-L183)
- [locator-resolver.ts:20-66](file://packages/browser-core/src/program/locator-resolver.ts#L20-L66)
- [page-evaluate.ts:202-273](file://packages/browser-core/src/program/page-evaluate.ts#L202-L273)
- [host-results.ts:170-239](file://packages/browser-core/src/program/host-results.ts#L170-L239)

## 详细组件分析

### Transport 与 `BrowserPageTransport` 的窄契约

`browser-transport-types.ts` 只导出一个泛型占位参数类型：

```ts
export type BrowserTransportCommandParams = Record<string, unknown>;
```

这表示“provider transport 的命令参数字典”。Browser Core 并不在此处枚举字段；真正的字段安全在每次 `send(method, params, sessionId, options)` 的调用点与上层 parser 中完成。因此，任何新的底层协议参数都必须显式进入调用点，而不会悄悄穿透到所有 transport 使用者。

`browser-page-transport.ts` 通过 `Pick` 导出 `BrowserPageTransport`，并从同一模块 `export type` 透传了四个重要类型别名：

| 导出名 | 来源 | 用途 |
|---|---|---|
| `BrowserEvaluateOptions` | `browser-transport.ts` | `evaluate` 的 Promise 等待、返回值拷贝与超时。 |
| `BrowserTransportCommandOptions` | `browser-transport.ts` | `send` 的中止与超时。 |
| `BrowserTransportEvent` | `browser-transport.ts` | CDP 事件三元组。 |
| `BrowserTransportEventListener` | `browser-transport.ts` | 事件回调签名。 |

`Pick` 的目标正是防止契约漂移：如果未来再引入一份仅适用于 headless 的 transport 视图，其差异会被编译期捕获；而 Electron adapter 继续消费 `BrowserTransport` 实例上的相同方法，不需要为 tab 拥有者维护另一套绑定。

**小节来源**
- [browser-transport-types.ts:1-2](file://packages/browser-core/src/browser-transport-types.ts#L1-L2)
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [browser-transport.ts:1-124](file://packages/browser-core/src/browser-transport.ts#L1-L124)

### 程序操作模型

#### `ProgramLocator` 与解析策略

`ProgramLocator` 由可选的 `tabId` 和一段不可变的 `chain` 组成。链中的每一步都是明确枚举的形态：

| `by` | 关键字段 | 解析策略与限制 |
|---|---|---|
| `role` | `role`、可选 `name`、可选 `exact` | `role` 最多 64 字符；`name` 是字符串或正则。 |
| `text` / `label` / `placeholder` | `value`、可选 `exact` | 三者共用 `ProgramTextMatch`。 |
| `css` | `selector` | 普通 CSS 选择器，受最大长度保护。 |
| `ref` | `ref` | 只能作为链的第一步；不能出现在分支内。 |
| `nth` | `index` | 必须是整数。 |
| `filter` | `hasText`、`hasNotText`、`visible` | `filter` 可在链内反复组合。 |
| `or` | `chains` | 选择器列表；每个分支 1～32 步，总共不超过 32 步；不能嵌套另一个 `or`。 |

解析完成后，`describeProgramLocator` 会把定位器转回人类可读的链式写法，用于错误消息与写入目标的跟踪。最大链深度、文本长度、字段数量、超时等均由常量限定，防止 sandbox 输入膨胀导致下游脚本构建爆炸。

**小节来源**
- [types.ts:1-35](file://packages/browser-core/src/program/types.ts#L1-L35)
- [types.ts:356-430](file://packages/browser-core/src/program/types.ts#L356-L430)
- [types.ts:700-768](file://packages/browser-core/src/program/types.ts#L700-L768)

#### 读取与表格操作码

`ProgramReadWhat` 包含：

- 标量读取：`text`、`innerText`、`value`、`selectedText`、`count`、`visible`、`enabled`、`checked`、`innerHTML`、`outerHTML`。
- 属性读取：`{ attr: string }`。
- 元素快照：`ProgramElementRead`，其中 `maxChars` 控制复制内容长度，超长时在副本的 `cut` 中标记截断。

`ProgramFieldWhat` 比读取宽一档，额外支持 `{ element: ProgramElementRead }` 与 `html`（用于 `readAll` 的 `"@html"`）。与之配套的是 `ProgramReadField`，其 `sel` 是在更大匹配结果中进一步筛选用的 selector 片段，`what` 则是实际取什么值。

`ProgramLoadState` 是 `'load' | 'domcontentloaded'`；`ProgramElementState` 是 `'visible' | 'hidden' | 'attached' | 'detached'`；`ProgramMouseButton` 是 `'left' | 'right' | 'middle'`。

**小节来源**
- [types.ts:36-92](file://packages/browser-core/src/program/types.ts#L36-L92)
- [types.ts:315-355](file://packages/browser-core/src/program/types.ts#L315-L355)
- [types.ts:209-214](file://packages/browser-core/src/program/types.ts#L209-L214)

#### `ProgramOp` 联合体的全部操作码

| 操作码 | 关键语义 |
|---|---|
| `goto(url, wait?)` | 仅接受 `http(s):` 或 `about:blank`；启动 DOM listener 缓冲 `waitForResponse` 所需请求。 |
| `back` / `reload` | 按历史项移动；超时后报告 `NO_HISTORY`。 |
| `click` / `dblclick` | 先 probe enabled、pointer 可达；点击后带 `opensNewTab`。 |
| `hover` | 计算坐标后派发 `mouseMoved`，不做 actionability check。 |
| `check` / `uncheck` | 先读状态，必要时 `pinLocatorNode` 后读到原后端节点；确认失败给出 `CHECK_STATE_UNCONFIRMED` / `CHECK_STATE_NOT_APPLIED`。 |
| `fill` / `type` / `press` | 文本与按键输入；`press` 校验修饰键，未知修饰符直接拒绝。 |
| `selectOption(values)` | 至少一个选项，每项受长度保护。 |
| `read(target, what)` | 单元素读取。 |
| `readAll(target, fields, limit?)` | 多行字段读取，`limit` 默认 2000，硬上限 5000。 |
| `rows(target, fields?, limit?, offset?, maxChars?)` | 表格行，`limit` 最大 200、`maxChars` 最大 10000。 |
| `waitFor` | 可按 locator、`state`、`url`、`text`、`load` 任一条件等待。 |
| `waitForResponse(urlIncludes, afterSequence?)` | 在 DOM listener 缓存中按序列号偏移等待响应。 |
| `networkCheckpoint` | 把当前网络诊断位置钉住，供下次 `waitForResponse.afterSequence` 引用。 |
| `observe(mode?)` | `outline` 或 `interactive`，受 `MAX_OBSERVE_ELEMENTS` 限制。 |
| `url` / `title` | 纯事实读取。 |
| `screenshot(fullPage?)` | 截图。 |
| `mouseClick` / `mouseMove` / `mouseWheel` | 视口级指针事件，不走元素与 actionability 检查。 |
| `handleDialog(dialogId, action, promptText?)` | 接受或驳回 JS 对话框。 |
| `evaluate(source, arg?, target?, all?, poll?)` | 交给 `runPageScript`。 |

每个 op 都继承 `tabId` 与 `timeoutMs`，前者决定在哪个 page registry entry 上运行，后者覆盖默认的 5000 ms 动作超时与 30000 ms 等待超时。

**小节来源**
- [types.ts:94-189](file://packages/browser-core/src/program/types.ts#L94-L189)
- [types.ts:209-214](file://packages/browser-core/src/program/types.ts#L209-L214)
- [types.ts:432-638](file://packages/browser-core/src/program/types.ts#L432-L638)

#### `BrowserProgramHost` 宿主能力

`BrowserProgramHost` 是 ops 唯一的外部依赖，其余行为都在页脚本中完成：

| 宿主方法 | 作用 |
|---|---|
| `state` | 当前 `BrowserSessionState`，含 transport、cdpHelper、mainFrameLoad 等。 |
| `dispatchMouse(x, y, type, extra?)` | 主视口级 mouseMoved / mousePressed / mouseReleased。 |
| `dispatchKey(key, modifiers)` | 按键合成。 |
| `enableNetworkForSubmit()` | 为可能被表单提交触发的请求启用网络记录。 |
| `query(input)` | 查询类宿主动作。 |
| `inspect(input)` | inspect 类宿主动作。 |
| `waitFor(input)` | 宿主侧等待。 |
| `screenshot(input)` | 宿主侧截图。 |
| `waitForDocumentReady(accepts, timeoutMs)` | 主帧 ready，按 `url` / `timeOrigin` 变化判断。 |
| `waitForHistoryEntryReady(target, timeoutMs)` | 后退到指定历史项。 |
| `invalidate()` | 导航成功后使旧观察失效。 |
| `invalidateObservation()` | 写操作后刷新观察快照。 |
| `recordPageScriptWrite(url?)` | 非 GET / submit / 导航被视为不确定写入，供下一次写前等待读确认。 |

默认耗时常量如下：

| 常量 | 默认值 | 含义 |
|---|---|---|
| `DEFAULT_ACTION_TIMEOUT_MS` | 5000 | 点击、悬停、填写、读取等操作可等待元素可操作的时长。 |
| `DEFAULT_WAIT_TIMEOUT_MS` | 30000 | 导航、显式 waitFor 与 waitForResponse 的默认超时，与 Playwright 一致。 |
| `READBACK_RETRY_MS` | 50 | 状态回读轮询间隔。 |
| `MAX_READ_ALL_ROWS` | 5000 | `readAll` 最大行数。 |
| `DEFAULT_READ_ALL_ROWS` | 2000 | `readAll` 默认行数。 |
| `READ_ALL_CHAR_BUDGET` | 4 MiB | `readAll` 保留的字符预算，超出部分按截断报告。 |
| `MAX_OBSERVE_ELEMENTS` | 300 | 单次 observe 观察的元素上限。 |

这些常量共同决定了“探测—尝试—确认—放弃”的时间预算：动作探测 5 s，导航与显式等待 30 s，`readAll` 字符预算 4 MiB，观察元素不超过 300。

**小节来源**
- [ops.ts:20-62](file://packages/browser-core/src/program/ops.ts#L20-L62)
- [ops.ts:62-92](file://packages/browser-core/src/program/ops.ts#L62-L92)

### 程序页脚本执行与安全约束

`program/page-evaluate.ts` 中的 `runPageScript` 承担三项职责：构建只允许表达式的安全函数源、检查页面 site、按 origin 开关跨站 fetch 拦截，并统计调用窗内的效果。

安全约束清单如下：

1. **仅允许 http/https 主文档。** `isPageScriptWebPage(url)` 用 `/^https?:\/\//iu` 过滤；`pageScriptFunction` 还会检查 `location.origin === 'null'` 以及 `location.origin !== request.origin`。
2. **origin 不得离开起始地址。** 若 ref 落在不同 origin 的 frame，则返回 `otherFrame`；若页面在调用期间发生导航，返回 `moved`，并由调用的 `scoped` 标志决定是否把新 origin 暴露回来。
3. **单次最长 10 秒。** `EVALUATE_TIMEOUT_MS = 10_000`；超出后返回 `timedOut`，外层 transport 用 `Runtime.terminateExecution` 截停 busy loop，并用 1000 ms 余量等待执行停止。
4. **返回值 JSON 上限 256 KiB。** `MAX_RESULT_BYTES = 256 * 1024`；超过返回 `tooLarge`，不会把巨量对象返回给 Node 进程。
5. **跨站点请求经 CDP Fetch 拦截。** `Fetch.enable` 只在主帧目标生效，模式是 `{ urlPattern: '*', requestStage: 'Request' }`；`pageScriptSite` 用双标签 tld + 已知二级后缀（ac、co、com、edu、gov、ltd、ne、net、or、org、plc）近似得到 eTLD+1，命中不同 site 的请求标记 `blocked`。
6. **效果窗口按调用开合。** `openGates` 在 `waitForFunction` 的重试之间保持正确，主帧提交新文档、`Fetch.disable` 失败、action abort 都会走 `abandon` 或 `endLeftoverPageScriptInterception`。
7. **暂停队列的清理次序为：** 先用空 pattern 的 `Fetch.enable` 阻止新请求进入，再让准备中的请求有 25 ms 时间 pause，最后 drain 已暂停请求的答案并在 1000 ms 内关闭拦截。这样做是为了避免 `Fetch.disable` 提前释放，让仍在 cookie/Blob 读取的请求永远卡住。
8. **非 GET 请求、submit、导航视为不确定写入。** 它们会被 `recordPageScriptWrite(url?)` 记下；下一次写之前必须等待一次读确认，否则可能重复提交。
9. **源码必须是一次表达式。** `assertPageScriptExpression` 分别尝试 `(source)` 与 `[source]` 编译；闭括号会导致两侧都不通过，从而防止表达式包裹外的代码被执行。
10. **审计保留首 4 KiB 源码与首次调用次数。** `AuditsSourceChars` 与 `calls` 便于判断 model 是否塞入了长源码。

```mermaid
flowchart TD
    Start(["页面脚本调用入口"]) --> CheckWeb{"url 是 http/https?"}
    CheckWeb -->|否| RefuseWeb["PAGE_SCRIPT_UNSUPPORTED_PAGE"]
    CheckWeb -->|是| CheckOrigin{"origin 与调用起点一致?"}
    CheckOrigin -->|否| OriginFail["return moved / otherFrame"]
    CheckOrigin -->|是| Compile["编译 (expression) 与 [expression]"]
    Compile --> OkCompile{"编译通过?"}
    OkCompile -->|否| InvalidOp["INVALID_OP"]
    OkCompile -->|是| FetchOn["Fetch.enable 开启跨站拦截"]
    FetchOn --> RunCall["执行 user source / fn(subject, arg)"]
    RunCall --> Limit{"JSON 小于 256 KiB?"}
    Limit -->|否| TooLarge["tooLarge"]
    Limit -->|是| Count["统计 mutations / submits / requests"]
    Count --> NonGet{"非 GET / submit / 导航?"}
    NonGet -->|是| RecordWrite["recordPageScriptWrite"]
    NonGet -->|否| Done(["done({ json })"])
    RecordWrite --> Done
    FetchOn --> Abort{"action 被中止?"}
    Abort -->|是| Abandon["abandon + 快速 disable"]
    Abort -->|否| Done
```

**图表来源**
- [page-evaluate.ts:202-273](file://packages/browser-core/src/program/page-evaluate.ts#L202-L273)
- [page-evaluate.ts:274-470](file://packages/browser-core/src/program/page-evaluate.ts#L274-L470)
- [page-evaluate.ts:472-650](file://packages/browser-core/src/program/page-evaluate.ts#L472-L650)

**小节来源**
- [page-evaluate.ts:60-110](file://packages/browser-core/src/program/page-evaluate.ts#L60-L110)
- [page-evaluate.ts:202-273](file://packages/browser-core/src/program/page-evaluate.ts#L202-L273)
- [page-evaluate.ts:274-470](file://packages/browser-core/src/program/page-evaluate.ts#L274-L470)
- [page-evaluate.ts:472-650](file://packages/browser-core/src/program/page-evaluate.ts#L472-L650)

#### `callProgramPage` / `callAtLocator` / `callAtBackendNode` / `pinLocatorNode`

解析后的 `ProgramOp` 进入 `BrowserProgramOps.run` 分支后，由 locator resolver 完成目标查找。`callProgramPage` 是把 `ProgramPageRequest` 转换为 `programPageExpression` 并通过 `Runtime.evaluate` 执行的通道；它设置 `awaitPromise: true` 与 `returnByValue: true`，并附加 `commandOptions(state)`，使每条请求都带上调用方的中止信号与命令超时。

`callAtRef` 先从 `resolveBrowserSnapshotElement` 取出 `backendNodeId` 与可能的 `commandSessionId`，再通过 `callAtBackendNode` 在本帧 realm 执行探针；若点在框架视口内，再移到主视口像素，否则返回 `frameLocal`，此时 pointer 动作必须拒绝该点。

`framePointerChecked` 对 `checks.pointer` 追加一轮主帧 hit test：先在 frame 元素自身的 realm 测试，跨 origin 时再退到 main frame 的 CDP `Page.getLayoutMetrics` + `DOM.getNodeForLocation`。命中不是 frame owner 就报告 `covered`，超出视口就报告 `outside_viewport`；滚动后仍未命中也不允许落点。

`pinLocatorNode` 的作用是“记住这次操作真正点击到的后端节点”，以便 `setChecked` 的 state read-back 不因页面重建而落到其他同名控件上。它配合 `armClick` / `checkState` / `clickReached` 三个探针，在 1000 ms 内最多轮询 50 ms 一次；只有确证命中且状态改变后才成功，否则区分“仍未 settle”“reach 未知”“根本未被应用”三种失败，避免对跟随服务器响应的 checkbox 反复点击造成二次提交。

**小节来源**
- [locator-resolver.ts:20-66](file://packages/browser-core/src/program/locator-resolver.ts#L20-L66)
- [locator-resolver.ts:67-160](file://packages/browser-core/src/program/locator-resolver.ts#L67-L160)
- [locator-resolver.ts:161-220](file://packages/browser-core/src/program/locator-resolver.ts#L161-L220)
- [ops.ts:470-587](file://packages/browser-core/src/program/ops.ts#L470-L587)

#### `host-results.ts` 的结果翻译

`host-results.ts` 的作用是把 host 侧 tab 行为的结果、失败与原操作对象转成 program library 可以统一消费的格式。

| 导出 | 含义 |
|---|---|
| `PROGRAM_POPUP_WAIT_MS` | 2000。点击打开了新 tab 时，等待该页面开始打开的最大时间。 |
| `PROGRAM_POPUP_POLL_MS` | 25。等待新 tab 时的轮询粒度。 |
| `CARRYOVER_NOTICE` | 告诉模型 single-step `mark_tab` 的 carryover 语义。 |
| `PROGRAM_CARRYOVER_NOTICE` | program 路径上 `keep()` 对应的 carryover 提示。 |
| `PROGRAM_TAB_OPS` | 在 session tab registry 而非某页运行的 tab op：`newPage`、`tabs`、`selectTab`、`closeTab`、`keep`、`show`。 |
| `readProgramKeepOp(op)` | 从 keep 输入取出 `tabId`；没有 tabId 时报 `INVALID_OP` 并给出恢复建议。 |
| `programTabFailure(code, tabId)` | 把 `TAB_NOT_FOUND` / `TAB_LIMIT_REACHED` 转为带 `code`、`message`、`retryable`、`recovery` 的标准失败三元组，附加 `tabId`。 |
| `programTabNotControlledError(tabId)` | Agent 未控制的页面（用户页或未 take control 的页）上执行写的错误，强调要用 `page.bringToFront()`。 |
| `programCloseNotOwnedFailure(tabId)` | program 不允许关闭非自己创建的页；用户页关闭返回 `TAB_NOT_CONTROLLED`。 |
| `programOpTabId(op)` | 返回 op 自身的 `tabId`，其次返回 `target.tabId`，否则是 `null` 代表当前 tab。 |
| `programTabResult(op, result, startedAt, rawOp)` | host 自身结果的正常或失败封装。 |
| `programThrownResult(op, error, startedAt, rawOp)` | 抛出的 failure 封装为 `{ ok: false, error, step }`；program op 不应抛出。 |

`programTabFailure` 的关键在于它复用 `browserErrorTripleResult`，把 `reason` 与 `next` 拼进标准错误三元组，再把稳定的 `code` 与 `tabId` 一并放回。这样上层 program library 可以用同一分支处理三类结果：

1. 正常页 op 的 `ok: true`。
2. 缺失 tab / 达到 tab 上限的 `ok: false`，带有 `TAB_NOT_FOUND` 或 `TAB_LIMIT_REACHED`。
3. 抛出 `BrowserProgramError` 的 `ok: false`，带有 `code`、`message`、`retryable` 与可选 `recovery`。

```mermaid
flowchart TD
    Result(["host 返回 result"]) --> IsObject{"是对象?"}
    IsObject -->|否| WrapEmpty["wrap 为空 record"]
    IsObject -->|是| KeepRecord["沿用 record"]
    KeepRecord --> SuccessCheck{"success 为 false?"}
    WrapEmpty --> SuccessCheck
    SuccessCheck -->|是| BuildCode["code 来自 code 或 BROWSER_OP_FAILED"]
    BuildCode --> BuildMessage["拼接 message，去重复前缀"]
    BuildMessage --> AttachRecovery["附 recovery 当字符串存在"]
    AttachRecovery --> FailResult["返回 { ok: false, error, step }"]
    SuccessCheck -->|否| OkResult["返回 { ok: true, value, step }"]
```

**图表来源**
- [host-results.ts:170-239](file://packages/browser-core/src/program/host-results.ts#L170-L239)

**小节来源**
- [host-results.ts:1-60](file://packages/browser-core/src/program/host-results.ts#L1-L60)
- [host-results.ts:60-170](file://packages/browser-core/src/program/host-results.ts#L60-L170)
- [host-results.ts:170-239](file://packages/browser-core/src/program/host-results.ts#L170-L239)

## 依赖分析

```mermaid
graph LR
    TTypes["browser-transport-types.ts"]
    BTrans["browser-transport.ts"]
    PTrans["browser-page-transport.ts"]
    Types["program/types.ts"]
    Ops["program/ops.ts"]
    Eval["program/page-evaluate.ts"]
    Locator["program/locator-resolver.ts"]
    Results["program/host-results.ts"]
    Errors["program/errors.ts"]
    Tabs["browser-tabs.ts"]
    PScript["program/page-script.ts"]

    TTypes --> BTrans
    BTrans --> PTrans
    PTrans --> Eval
    Eval --> PScript
    Ops --> Types
    Ops --> Locator
    Ops --> Eval
    Ops --> Errors
    Locator --> PScript
    Locator --> Types
    Results --> Errors
    Results --> Types
    Results --> Tabs
```

**图表来源**
- [browser-transport-types.ts:1-2](file://packages/browser-core/src/browser-transport-types.ts#L1-L2)
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [page-evaluate.ts:1-35](file://packages/browser-core/src/program/page-evaluate.ts#L1-L35)
- [locator-resolver.ts:1-18](file://packages/browser-core/src/program/locator-resolver.ts#L1-L18)
- [ops.ts:1-30](file://packages/browser-core/src/program/ops.ts#L1-L30)
- [host-results.ts:1-18](file://packages/browser-core/src/program/host-results.ts#L1-L18)

依赖方向清晰呈现三层边界：

1. **契约层**：`browser-transport-types.ts` 与 `browser-transport.ts` 不受 program 目录影响。
2. **适配层**：`browser-page-transport.ts` 只做 `Pick` 收窄与 `export type` 透传，不引用 program 实现。
3. **执行层**：`program/*` 可以依赖 transport 的类型与运行时方法，但 transport 不反向依赖 program。

潜在风险是 `program/errors.ts` 中的 `programFailureFrom` 同时接受 `BrowserProgramError` 与普通 `Error`，并通过正则 `/^([A-Z][A-Z0-9_]+):/u` 从消息中提取 code；这意味着只要 provider 或上游把代码前缀放进错误消息，就可能成为新的稳定 code。修改该正则时必须视为契约变更。

**小节来源**
- [browser-page-transport.ts:1-26](file://packages/browser-core/src/browser-page-transport.ts#L1-L26)
- [errors.ts:320-380](file://packages/browser-core/src/program/errors.ts#L320-L380)

## 性能考量

这套机制在多处做了显式预算，适合高并发 turn 场景：

| 约束 | 数值 | 性能影响 |
|---|---|---|
| `EVALUATE_TIMEOUT_MS` | 10 s | busy loop 不会无限阻塞一个 turn。 |
| `EVALUATE_STOP_MARGIN_MS` | 1 s | 留给 `Runtime.terminateExecution` 收尾，避免长期悬挂执行上下文。 |
| `MAX_RESULT_BYTES` | 256 KiB | 返回体不撑大 IPC 与日志。 |
| `MAX_EVALUATE_SOURCE_CHARS` | 64 KiB | 限制注入脚本体积。 |
| `MAX_EVALUATE_ARG_CHARS` | 256 KiB | 限制传入 page script 的参数。 |
| `REQUEST_DRAIN_MS` | 50 | 收尾时让刚排队的请求有机会进入检测窗口。 |
| `REQUEST_PREPARATION_MS` | 25 | 给 cookie/Blob 预留 prepare 时间。 |
| `ANSWER_DRAIN_MS` | 1000 | 确保已暂停请求都能得到 `continue` / `fail` 答案。 |
| `MAX_LISTED_REQUESTS` | 20 | `ProgramPageScriptEffects.requests` 最多列出 20 项，完整数量在 `requestCount`。 |
| `AUDIT_SOURCE_CHARS` | 4 KiB | 审计源码有限制。 |
| `MAX_CHAIN_STEPS` | 32 | 防止 locator 树递归展开。 |
| `MAX_READ_ALL_ROWS` | 5000 | 表格读入内存有硬上限。 |
| `DEFAULT_READ_ALL_ROWS` | 2000 | 默认批量大小不至于一次性吞掉整页。 |
| `READ_ALL_CHAR_BUDGET` | 4 MiB | 超大表格按预算截取，剩余行数上报截断。 |
| `MAX_OBSERVE_ELEMENTS` | 300 | 观察快照不无界增长。 |
| `MAX_VALUE_CHARS` | 1 MiB | `fill` / `type` 值上限。 |
| `MAX_TIMEOUT_MS` | 120 s | 单个 op 的超时上限。 |

此外，`recordPageScriptWrite` 引入的是“不确定写”语义，而不是无条件加锁：下一个写操作会在执行前等待一次读确认，而不是让整个 program 串行化。这降低了对纯读程序的延迟，也能避免对非 GET 请求误判成幂等写。

[本节为一般性指导，未直接分析具体源码行]

## 故障排查指南

### 新 tab 弹出后未启动

症状：`click` 返回 `opensNewTab`，但下一条对 tab 的操作报 `TAB_NOT_FOUND`。

原因：`PROGRAM_POPUP_WAIT_MS = 2000`，`PROGRAM_POPUP_POLL_MS = 25`。如果页面的弹窗动画很慢，2 s 内页面尚未 commit 新文档，下一页的 tab registry 里还没有可用条目。

解决方案：

1. 先调用 `programTabFailure('TAB_NOT_FOUND', tabId)` 对应的处理路径，不要把它当成普通 not found。
2. 在业务层重试，或在 `afterSequence` 上挂 `waitForResponse`，让导航已经真正发出后再查 tab。
3. 如需更长窗口，不要在 program 参数里绕过常量；应通过外部轮询 `browser.tabs()` 确认页面真正可用。

### `selectTab` 与 `bringToFront` 混淆导致的写拒绝

症状：program 写操作返回 `TAB_NOT_CONTROLLED`，或 `programCloseNotOwnedFailure` 返回同样的 `code`。

原因：`PROGRAM_TAB_OPS` 里的 tab 操作走 session tab registry，而写操作要拿下的页必须由 Agent 持有。Agent 获取控制权的 API 是 `page.bringToFront()`，不是 `select_tab`。`select_tab` 只是调整 Agent 视角；`page.bringToFront()` 才把控制权交给 agent browser control 才能写。

解决方案：

```json
{
  "op": "evaluate",
  "source": "window.focus()"
}
```

在真实写入前先调用带 `bringToFront` 语义的 tab 切换，再发 fill / click / handleDialog。关闭时也要确保它是 `browser.newPage(url)` 或本程序打开的弹窗，否则会触发 `programCloseNotOwnedFailure`，恢复提示明确建议只关闭自己创建的页。

### `program_keep` 遗漏导致 turn 结束清理

症状：turn 结束后，页面被关闭，下一 turn 找不到。

原因：`PROGRAM_CARRYOVER_NOTICE` 说明 carryover 只在下一个 turn 有效；如果没有调用 `page.keep()`，该页仍然会在当前 turn 结束时关闭。这与 `CARRYOVER_NOTICE` 对 single-step `mark_tab` 的描述一致。

解决方案：

1. 在 turn 结束时把需要的页传给 `keep({ deliverable?: boolean })`。
2. 若希望跨 turn 携带并交付给上层，用 `deliverable: true`。
3. 读取 keep 输入时必须经过 `readProgramKeepOp`，否则 `tabId` 不存在会立刻抛 `INVALID_OP`，错误信息中会提示“需要从 browser.page() / browser.tabs() / browser.newPage(url) 得到的页调用 keep()”。

### `readAll` 超出 4 MiB 被截断

症状：`readAll` 返回的数据比预期短，且出现截断说明。

原因：`DEFAULT_READ_ALL_ROWS = 2000`，`MAX_READ_ALL_ROWS = 5000`，`READ_ALL_CHAR_BUDGET = 4 * 1024 * 1024`。超过预算后，超出部分不再包含在 value 中，而是被标记为截断，调用方可据此判定需要分页或缩小字段。

解决方案：

1. 先缩小 `fields`，去掉 `html` 或过宽的 `attr`。
2. 降低 `limit`。
3. 如果需要完整 HTML，改用 `readAll` 中的 `"@html"` 单独读取，或切换到 `rows` 并控制 `maxChars`，后者最大 10000。
4. 对超大表格考虑按 `limit` / `offset` 分页拉取。

### `evaluate` 被认定为 busy loop

症状：`evaluate` 长时间返回 `timedOut`，然后抛出中止错误。

原因：`EVALUATE_TIMEOUT_MS = 10_000`。即使表达式本身很快，`Runtime.terminateExecution` 的代价和后续 drain 也需要约 1 s 余量；如果循环真的在跑，终止过程也会带来额外开销。

解决方案：

1. 把死循环改造成轮询 Promise + `setTimeout`，并在超时后 resolve。
2. 使用 `poll: true` 的 `waitForFunction` 语义，让 `page-evaluate` 在内置窗口内轮询，避免手工忙等。
3. 若页面不允许 `Fetch.enable`，会直接抛 `PAGE_SCRIPT_UNAVAILABLE`，应改用 locator 读取方法。

### 缺少 `afterSequence` 导致 `waitForResponse` 漏命

症状：新开页或跳转后，`waitForResponse` 匹配到了跳转前的历史请求。

原因：`windowRequests` 通过 `state.cdpHelper.getNetworkDiagnostics({ afterSequence, limit: 200 })` 拉取窗口内请求；没有 checkpoint 时会从零开始扫描，可能带回跳转前的请求。

解决方案：在发起新请求前执行 `networkCheckpoint`，并把返回值传给 `waitForResponse.afterSequence`；随后再次 checkpoint 可累积增量序列。

**小节来源**
- [host-results.ts:22-60](file://packages/browser-core/src/program/host-results.ts#L22-L60)
- [types.ts:432-638](file://packages/browser-core/src/program/types.ts#L432-L638)
- [page-evaluate.ts:274-470](file://packages/browser-core/src/program/page-evaluate.ts#L274-L470)

## 结论

`browser-transport-types.ts` 与 `browser-page-transport.ts` 构成一层薄而稳定的传输面：前者声明“命令参数可以是任意 key-value”，后者用 `Pick` 只把页级必需的七个成员暴露给内部消费者，既防止 Electron 与 headless 的第二份契约漂移，又让 Electron adapter 继续共享同一个 provider transport owner。

`browser-transport.ts` 定义了 `BrowserEvaluateOptions`、`BrowserTransportCommandOptions`、`BrowserTransportEvent`、`BrowserTransportEventListener`，把 CDP 的连接、打开、关闭与页面级事件抽象成 provider-neutral 的回调契约。Provider 的责任是用自己的 WebSocket/target 管理这些事件，并确保 `start()` 启用 Page domain、`send()` 对中止与超时返回结构化 `ABORTED` / `BROWSER_OPERATION_TIMEOUT`。

`program/` 目录把 sandbox 的 Playwright 风格 API 翻译为 `ProgramOp`：`ProgramLocator` 的 8 种 `by` 在 `parseLocator` 中集中解析，所有字符串、数组、坐标与超时都带边界；`ProgramOp` 的联合体覆盖了导航、交互、读取、表格、等待、截图、鼠标与页脚本。`BrowserProgramHost` 是唯一对外能力门，`DEFAULT_ACTION_TIMEOUT_MS = 5000` 与 `DEFAULT_WAIT_TIMEOUT_MS = 30000`、`READALL` 系列的 2000/5000/4 MiB 与 `MAX_OBSERVE_ELEMENTS = 300` 共同形成预算墙。

`runPageScript` 是安全核心：只允许 `http(s)` 与初始 origin、只接受单个表达式、最大执行 10 s、最大返回值 256 KiB、跨站请求经 `Fetch.enable` 拦截并在效果窗口内统计 DOM 变更、表单提交、请求与导航；非 GET / submit / 导航记录为不确定写，下一次写前等待读确认。`programTabResult`、`programThrownResult`、`programTabFailure`、`programTabNotControlledError`、`programCloseNotOwnedFailure`、`programOpTabId` 把 tab 生命周期失败与异常统一成 `{ ok, error: { code, message, retryable, recovery }, step }`，使上层 program library 能无差别地读取正常 tab op、缺失 tab 与抛出的 failure。

[本节为总结，未直接分析具体源码行]

## 附录：典型调用流程示例

### 通过 `BrowserPageTransport.evaluate` 执行页面无副作用脚本

典型用法是先确认 URL 满足 http/https，再用 `evaluate(expression, { returnByValue: true })` 获得 JSON 结果；如果脚本需要等待元素状态，应使用 `poll: true` 而不是手工 `while(true)`，否则容易触及 10 s 上限。返回值超过 256 KiB 时不要继续放大结果，而是改为分批读取字段。

对于无副作用的探测，如 `document.readyState` 或简单 DOM 查询，通常只使用 `returnByValue: true`；如果需要执行异步任务并返回 Promise 的值，才设置 `awaitPromise: true`。

### 通过 `BrowserPageTransport.onEvent` 监听网络并分页拉取

Provider 侧应当：

1. 在 `start()` 中注册 `onEvent`，把 CDP 的 `Page`、`Fetch`、`Network`、`Runtime`、`Console` 事件转换为统一的 `BrowserTransportEvent`。
2. 对 `Page.frameNavigated` 更新主 frame id，以便 `isMainFrameCommit` 在新文档提交时正确关闭拦截。
3. 对 `Fetch.requestPaused` 保存 `requestId`、URL、method 与 `sessionId`，并把 method 统一转大写。
4. 在动作窗口结束后，调用 `getNetworkDiagnostics({ afterSequence })` 分页拉取诊断。
5. 用 `afterSequence` 做增量拉取，避免把整个 session 的网络缓冲一遍遍搬进内存。

`page-evaluate.ts` 中的 `windowRequests` 展示了如何将 diagnostic buffer 与 fetch 窗口所见合并：diagnostic 中的阻断请求会被 fetch 报告的 `blocked: true` 修正，而未进入 buffer 的新请求也会补入。

### 将 `programTabResult` 的结果反序列化为 `BrowserEvaluateOptions` 与 `ScreenshotCaptureContext`

`programTabResult(op, result, startedAt, rawOp)` 不关心具体 value 的结构，它只生成 `{ ok, value, step }` 或 `{ ok: false, error, step }`，并填充 `durationMs` 与 `rawOp` 反查到的 `target` 描述。因此上层可以在拿到结果后：

1. 若 `ok: true`，把 `result` 按当前操作语义解释；对 `evaluate` 就是 `BrowserEvaluateOptions` 期望的原始返回值，对 `screenshot` 就是截图载荷。
2. 若 `ok: false`，读 `error.code`、`error.message`、`error.retryable` 与 `error.recovery`，把 `step.code` 用作诊断索引。
3. 对 screenshot 的具体上下文对象，应在 `BrowserProgramHost.screenshot(input)` 内部把 input 解析为 `ScreenshotCaptureContext`；`programTabResult` 只需原样透传，不假设 shape。

### 常见失败对照表

| 现象 | `code` | 推荐处理方式 |
|---|---|---|
| 定位不到元素 | `LOCATOR_NOT_FOUND` | 用 `details.candidates` 选择 selector；若 `count > 1` 改用 `all()` / `readAll()` / `rows()`。 |
| 匹配到多个元素 | `LOCATOR_AMBIGUOUS` | 用 `first()`、`last()`、`nth()` 或精确 iframe 链。 |
| 目标不可点击 | `NOT_ACTIONABLE` | 先关闭遮挡层、展开折叠容器，或改用 link 的 `href`。 |
| 新 tab 未就绪 | `TAB_NOT_FOUND` | 等待 `afterSequence` 后再查 tabs，或使用 popup 轮询。 |
| 已达到 tab 上限 | `TAB_LIMIT_REACHED` | 关闭不需要的页再重试。 |
| 对未控制页写入 | `TAB_NOT_CONTROLLED` | 先用 `page.bringToFront()`。 |
| 尝试关闭非自有页 | `TAB_NOT_CONTROLLED` | 不关闭用户页或 MiniApp 页。 |
| 页面不是 http/https | `PAGE_SCRIPT_UNSUPPORTED_PAGE` | 先用 `goto` 打开网页，或用 locator 方法读取。 |
| evaluate 超时 | `TIMEOUT` | 把 busy loop 改为带 Promise 的轮询。 |
| 请求过大 | `tooLarge` | 缩小结果或分批读取。 |
| navigate 后请求污染 | — | 先 `networkCheckpoint` 再 `waitForResponse(afterSequence)`。 |

**小节来源**
- [host-results.ts:60-170](file://packages/browser-core/src/program/host-results.ts#L60-L170)
- [errors.ts:320-404](file://packages/browser-core/src/program/errors.ts#L320-L404)
- [page-evaluate.ts:274-470](file://packages/browser-core/src/program/page-evaluate.ts#L274-L470)