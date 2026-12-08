# 页面快照与 DOM 序列化

<cite>
**本文引用的文件**
- [browser-snapshot.ts](file://packages/browser-core/src/browser-snapshot.ts)
- [dom-serializer.ts](file://packages/browser-core/src/dom-serializer.ts)
- [browser-snapshot-helpers.ts](file://packages/browser-core/src/browser-snapshot-helpers.ts)
- [browser-data-url.ts](file://packages/browser-core/src/browser-data-url.ts)
- [console-diagnostic-sanitizer.ts](file://packages/browser-core/src/console-diagnostic-sanitizer.ts)
- [browser-document-response.ts](file://packages/browser-core/src/browser-document-response.ts)
- [browser-write-record.ts](file://packages/browser-core/src/browser-write-record.ts)
- [browser-state.ts](file://packages/browser-core/src/browser-state.ts)
- [browser-core-contracts.ts](file://packages/browser-core/src/browser-core-contracts.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构与定位](#项目结构与定位)
3. [核心数据结构](#核心数据结构)
4. [架构总览](#架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与内存特征](#性能与内存特征)
8. [常见问题与排障建议](#常见问题与排障建议)
9. [结论](#结论)

## 引言

“页面快照与 DOM 序列化”是浏览器自动化流程把“当前网页”转成模型可读信息的枢纽。整个链路可以拆成四个阶段：

1. **抓取**：通过 CDP 读取可交互元素、DOM 节点和无障碍树，生成带生命周期、页信息和帧引用关系的快照对象。
2. **结构化与暴露**：把内部元素记录转换成面向提示词的精简结构，计算可见性、父区域路径和坐标空间。
3. **压缩**：使用 `DOMSerializer` 把快照转成紧凑的文本或扁平数据，用于发送给 LLM、写入会话上下文或返回给调用方。
4. **安全与元数据**：清洗控制台日志中的凭证，替换超大 Data URL，并把操作结果与页面响应关联起来。

这套机制的目标不是输出完整的 HTML，而是输出“模型能据此选择正确元素并避免重复提交”的最小信息。

```mermaid
flowchart TD
    Start["触发 inspect 或查询"] --> Inspect["BrowserSnapshotSupport.inspect()"]
    Inspect --> SnapshotReady{"存在可用快照？"}
    SnapshotReady -->|"是"| Page["snapshotPage() 分页返回"]
    SnapshotReady -->|"否"| Scan["scanPageUnderstanding() 重新抓取"]
    Scan --> Elements["可交互元素 + 语义树"]
    Elements --> Store["storeBrowserSnapshot() 放入 session"]
    Store --> Page
    Page --> Serialize["exposeElement() / DOMSerializer.serialize()"]
    Serialize --> Output["返回文本或结构化结果"]
    Output --> Log["console-diagnostic-sanitizer 清洗日志"]
    Output --> Record["browser-write-record 记录写操作"]
    Output --> DocResp["browser-document-response 标注待加载请求"]
    Output --> DataUrl["browser-data-url 替换超长 data: 链接"]
```

**图表来源**
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)
- [dom-serializer.ts:123-200](file://packages/browser-core/src/dom-serializer.ts#L123-L200)
- [browser-snapshot-helpers.ts:53-123](file://packages/browser-core/src/browser-snapshot-helpers.ts#L53-L123)
- [console-diagnostic-sanitizer.ts:115-168](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L115-L168)
- [browser-document-response.ts:22-116](file://packages/browser-core/src/browser-document-response.ts#L22-L116)
- [browser-write-record.ts:33-116](file://packages/browser-core/src/browser-write-record.ts#L33-L116)
- [browser-data-url.ts:1-19](file://packages/browser-core/src/browser-data-url.ts#L1-L19)

## 项目结构与定位

| 文件 | 主要职责 | 在本链路上的位置 |
|---|---|---|
| `browser-snapshot.ts` | CDP 抓取、快照创建、分页、语义查询 | 主控制面 |
| `browser-snapshot-helpers.ts` | 元素暴露、可见性、父区域、角色推断 | 结构转换层 |
| `dom-serializer.ts` | DOM/元素列表到紧凑文本 | 输出适配层 |
| `browser-data-url.ts` | `data:` URL 占位符重写策略 | 上下文体积控制 |
| `console-diagnostic-sanitizer.ts` | 日志脱敏与长度限制 | 安全输出层 |
| `browser-document-response.ts` | 主文档请求与响应的观测器 | 副作用追踪层 |
| `browser-write-record.ts` | 写操作的确定性、重试与不可信判定 | 可靠性保障层 |
| `browser-state.ts` | `Snapshot`、`ElementRecord`、`Rect`、会话存储 | 共享类型与状态 |
| `browser-core-contracts.ts` | `BrowserDOMNode`、`BrowserAXNode`、`BrowserInteractiveElement` | 原始协议契约 |

**本节来源**
- [browser-snapshot.ts:1-24](file://packages/browser-core/src/browser-snapshot.ts#L1-L24)
- [dom-serializer.ts:1-34](file://packages/browser-core/src/dom-serializer.ts#L1-L34)
- [browser-state.ts:10-40](file://packages/browser-core/src/browser-state.ts#L10-L40)

## 核心数据结构

### Snapshot

`Snapshot` 是一次页面理解的结果，由 `inspect` 创建，供后续分页和语义查询复用。它同时保存“原始元素列表”“语义源”“序列化后的语义树”以及页基本信息。

关键字段包括：

- `id`：格式为 `browser-snapshot:<generation>-<uuid>`，既作为快照标识，也编码生成期。
- `generation`：与 `session.generation` 绑定，导航后失效。
- `continuationKind`：区分普通 `inspect` 和可编辑元素查询等场景。
- `elements`：本次扫描得到的所有 `ElementRecord`。
- `semanticSource`：未序列化的完整语义树，供分页时按需重建。
- `semanticTree`：已经按当前页面元素裁剪过的轻量语义树。
- `page`：URL、标题、视口、滚动位置和页面尺寸。
- `nextOffset`、`frameRefs`：分页指针与帧到外部引用的映射。

当快照 ID 不属于当前页面或过期时，系统不返回旧偏移，而是从第 0 项重新开始扫描；这样模型无法依赖“老快照的第 300 项一定等于新快照的第 300 项”。

**本节来源**
- [browser-snapshot.ts:163-199](file://packages/browser-core/src/browser-snapshot.ts#L163-L199)
- [browser-state.ts:65-106](file://packages/browser-core/src/browser-state.ts#L65-L106)

### ElementRecord 与 BrowserInteractiveElement

`ElementRecord` 是快照中稳定存在的元素记录，`BrowserInteractiveElement` 则是 CDP 扫描阶段的具体形态。`toElementRecord` 把它们对齐成包含 `ref`、`backendNodeId`、`tag`、`role`、`type`、`selector`、`text`、`rect`、`attributes`、`formState`、`frameId` 等的中间结构。

特别注意：`isInViewport` 来自底层扫描，而真正对外展示的 `inViewport` 会在暴露层用 `viewport.width` 和 `viewport.height` 二次判断。

**本节来源**
- [browser-snapshot.ts:389-415](file://packages/browser-core/src/browser-snapshot.ts#L389-L415)
- [browser-core-contracts.ts:60-86](file://packages/browser-core/src/browser-core-contracts.ts#L60-L86)
- [browser-state.ts:40-64](file://packages/browser-core/src/browser-state.ts#L40-L64)

### RawDomNode 与 AccessibilityNode

`RawDomNode` 是当前代码库对 `BrowserDOMNode` 的兼容性别名，表示 DOM 子树、shadow roots 和内嵌 `contentDocument`。`AccessibilityNode` 对应 `BrowserAXNode`，提供 `role`、`name`、`description` 和无障碍属性。两者共同决定 `elementRole`、`visibleText`、`buildParentRegionPath` 的输出质量。

| 字段 | 典型用途 |
|---|---|
| `nodeId` | DOM 层级遍历键 |
| `backendNodeId` | 无障碍树反向匹配 |
| `nodeName` | 标签推断 role |
| `attributes` | `aria-label`、`title`、`inputmode`、`class` |
| `children` / `shadowRoots` | 递归文本聚合 |
| `role.value` | 显式无障碍角色 |
| `name.value` | 可访问名称 |
| `ignored` | 过滤无效无障碍节点 |

**本节来源**
- [browser-core-contracts.ts:5-23](file://packages/browser-core/src/browser-core-contracts.ts#L5-L23)
- [browser-snapshot.ts:58-60](file://packages/browser-core/src/browser-snapshot.ts#L58-L60)

### Snapshot 分页返回值

`buildSnapshotPage` 构造每个快照页面的用户返回体。它包含 `url`、`title`、`viewport`、`scrollPosition`、`pageHeight`、`pageWidth`、`snapshotId`、`offset`、`totalElements`、`returnedElements`、`elements`、`truncated` 以及可选的 `semanticTree` 或 `semanticTreeOmitted.reason`。

如果返回体超过字节预算，会先移除语义树；仍超出则使用二分搜索尝试只返回前若干元素。若最终仍超限，则抛出 `BROWSER_RESULT_TOO_LARGE`，表明该次 inspect 的摘要体积超过了可接受上限。

**本节来源**
- [browser-snapshot.ts:288-346](file://packages/browser-core/src/browser-snapshot.ts#L288-L346)

## 架构总览

`BrowserSnapshotSupport` 是抽象基类，具体提供者只需实现两个 CDP 读取动作：

- `readBox(session, backendNodeId)`：获取单个元素的几何矩形。
- `readPageSummary(session)`：获取 URL、标题、视口、滚动位置和页面尺寸。

`inspect` 负责协调快照缓存、生成期校验、帧 epoch 捕获、元素扫描、元素映射更新、快照持久化和首屏返回。语义查询 `searchSemantic` 则基于同一份 `semanticSource` 找到语义上下文，再把匹配目标的 `ref` 映射回 `elements`，独立限制返回数量。

```mermaid
graph TB
    Client["工具调用方"] --> Support["BrowserSnapshotSupport.inspect"]
    Support --> Cache["getBrowserSnapshot / storeBrowserSnapshot"]
    Support --> Summary["readPageSummary"]
    Support --> Scan["scanPageUnderstanding"]
    Scan --> Interactive["CDPHelper.getInteractiveElements"]
    Scan --> Semantic["getLastSemanticPageTree"]
    Scan --> Frames["listAttachedFrames"]
    Frames --> FrameScan["AttachedFrameTransport + CDPHelper"]
    FrameScan --> Offset["DOM.getFrameOwner + DOM.getBoxModel"]
    Scan --> ElementMap["session.elementMap.update / replaceOpaqueRefs"]
    Support --> Snapshot["Snapshot 对象"]
    Snapshot --> Page["snapshotPage"]
    Page --> Helpers["exposeElement"]
    Helpers --> Model["LLM 上下文"]
```

**图表来源**
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)
- [browser-snapshot.ts:500-585](file://packages/browser-core/src/browser-snapshot.ts#L500-L585)
- [browser-snapshot.ts:636-746](file://packages/browser-core/src/browser-snapshot.ts#L636-L746)
- [browser-state.ts:244-249](file://packages/browser-core/src/browser-state.ts#L244-L249)
- [browser-state.ts:403-408](file://packages/browser-core/src/browser-state.ts#L403-L408)

## 关键组件详解

### BrowserSnapshotSupport 与 captureSnapshot 行为

`captureSnapshot` 的典型调用路径并不直接以同名函数暴露给用户，而是通过 `inspect` 入口进入。它的主要职责如下：

1. 解析 `snapshotId`、`offset`、`limit`。
2. `limit` 被限制在 `DEFAULT_SNAPSHOT_PAGE_SIZE`（100）到 `MAX_SNAPSHOT_PAGE_SIZE`（200）之间。
3. 如果有快照且 `continuationKind` 为 `inspect`，直接从已有快照切片。
4. 快照不存在但仍在同一次页面生成期内，说明页面已变化或快照过期；此时报告重启原因并从偏移 0 重建。
5. 如果没有快照，则执行新的页面扫描。
6. 扫描时会先捕获帧 epoch，再读取页面摘要，然后进行可交互元素扫描。
7. 扫描结束后再确认 `session.generation`，如导航完成则清空该 URL 下的元素映射并抛出陈旧检查错误。
8. 仅保留仍属于当前帧的元素。
9. 更新 `session.elementMap`，并用 `replaceOpaqueRefs` 替换 opaque ref。
10. 创建 `Snapshot`，存入会话，最后返回首页。

排序优先级由 `compareBrowserSnapshotElements` 决定：位于视口内且可交互的优先，其次是在视口内的元素，再次是可交互元素，最后是其余元素；随后按 y 坐标、x 坐标排序。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Support as "BrowserSnapshotSupport"
    participant Session as "BrowserSessionState"
    participant CDP as "CDPHelper"
    participant Transport as "BrowserTransport"
    participant Map as "session.elementMap"

    Caller->>Support: inspect({ snapshotId?, offset, limit })
    alt 存在有效 inspect 快照
        Support->>Session: getBrowserSnapshot()
        Support->>Support: snapshotPage(snapshot, offset, limit)
        Support-->>Caller: 快照子页
    else 快照缺失或过期
        Support->>Session: captureBrowserFrameEpochs()
        Support->>Support: readPageSummary()
        Support->>CDP: getInteractiveElements()
        Support->>Session: scanPageUnderstanding()
        Support->>Map: update(sourceElements, page, semanticTree)
        Support->>Session: storeBrowserSnapshot()
        Support->>Map: replaceOpaqueRefs(elements)
        Support->>Support: snapshotPage(snapshot, 0, limit)
        Support-->>Caller: 首页 + nextOffset
    end
```

**图表来源**
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)
- [browser-snapshot.ts:26-45](file://packages/browser-core/src/browser-snapshot.ts#L26-L45)

**本节来源**
- [browser-snapshot.ts:26-60](file://packages/browser-core/src/browser-snapshot.ts#L26-L60)
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)

### scanPageUnderstanding 与多 frame 处理

单次快照不仅抓取主 frame，还遍历 `listAttachedFrames()`，为每个 frame 建立独立的 `AttachedFrameTransport` 与 `CDPHelper`，然后并行执行：

- `helper.getInteractiveElements(commandSignal, scanOptions)`
- 解析 frame 偏移

frame 偏移通过 `DOM.getFrameOwner` 得到嵌入 `<iframe>` 的 `backendNodeId`，再用 `DOM.getBoxModel` 取 content/border 四角最小值，叠加父 frame 偏移。这保证 `boundingBox.x/y` 在父 frame 坐标下仍然合理。

扫描结束后：

- 主 frame 与子 frame 的元素合并进统一数组。
- 子 frame 语义树经过 `offsetSemanticTree` 修正矩形。
- 多个语义树经 `mergeSemanticTrees` 合并统计项。
- `commandTimeoutMs` 与 `commandSignal` 通过 `commandOptions` 传递，避免长时间运行阻塞会话。

对于 `readLiveFormState` 为 `true` 的会话，`scanOptions` 会携带 `formState` 和 `passwordFields`，用于拉取控件当前值，而不是仅读取静态属性。

**本节来源**
- [browser-snapshot.ts:417-500](file://packages/browser-core/src/browser-snapshot.ts#L417-L500)
- [browser-snapshot.ts:586-635](file://packages/browser-core/src/browser-snapshot.ts#L586-L635)

### DOMSerializer 的 DOM 与快照序列化

`dom-serializer.ts` 负责把 `InteractiveElement[]` 转成紧凑文本。输入除元素数组外，还需要页面标题、URL、视口、滚动位置和页面高度。

序列化管道按固定顺序执行：

1. **绘制顺序过滤**：把元素按 `paintOrder` 降序排列，认为后绘制的可能遮挡先绘制元素；如果某元素完全被更高绘制序元素包围，则剔除。
2. **包围盒过滤**：找出具有“边界传播”能力的元素，例如按钮、链接、菜单项、选项等；如果非表单元素几乎完全落在这些元素范围内，则认为点击容器已足够，剔除被包含的子孙。
3. **格式化输出**：按 `outputFormat` 生成树形或扁平 JSON。
4. **输出限制**：默认最多 20000 字符，最多 80 个元素；树格式还会为页头页脚预留额外空间。

常量设置体现明显的体积优先倾向：

- `maxTextLength` 默认为 30。
- `bboxContainmentThreshold` 默认为 0.95。
- `PROPAGATING_ELEMENTS` 包含 `a`、`button`。
- `FORM_ELEMENTS` 允许 `input`、`select`、`textarea`、`label` 不受包围盒剔除影响。

`formatAsTree` 会单独筛选 `isInViewport` 元素，并追加隐藏元素统计行；`formatAsFlat` 输出更短的兼容结构，适合需要 JSON 解析的场景。

```mermaid
flowchart TD
    Entry["serialize(elements, pageInfo)"] --> Empty{"elements 为空？"}
    Empty -->|"是"| Header["formatHeader"]
    Empty -->|"否"| Paint["filterByPaintOrder"]
    Paint --> Bbox["filterByBoundingBox"]
    Bbox --> Format{"outputFormat ?"}
    Format -->|"tree"| Tree["formatAsTree"]
    Format -->|"flat"| Flat["formatAsFlat"]
    Tree --> Limit["检查 maxOutputChars 与 maxElements"]
    Flat --> Return["SerializedResult"]
    Limit --> Return
    Header --> Return
```

**图表来源**
- [dom-serializer.ts:123-200](file://packages/browser-core/src/dom-serializer.ts#L123-L200)
- [dom-serializer.ts:201-285](file://packages/browser-core/src/dom-serializer.ts#L201-L285)
- [dom-serializer.ts:286-396](file://packages/browser-core/src/dom-serializer.ts#L286-L396)
- [dom-serializer.ts:397-624](file://packages/browser-core/src/dom-serializer.ts#L397-L624)

**本节来源**
- [dom-serializer.ts:123-200](file://packages/browser-core/src/dom-serializer.ts#L123-L200)
- [dom-serializer.ts:201-396](file://packages/browser-core/src/dom-serializer.ts#L201-L396)
- [dom-serializer.ts:397-624](file://packages/browser-core/src/dom-serializer.ts#L397-L624)

### browser-snapshot-helpers.ts 的工具集

该模块提供的是“如何把一个干净的内部元素变成一条省 token 的说明”，而不是直接生成 DOM。

| 导出 | 作用 |
|---|---|
| `exposeElement` | 裁剪 tag、role、type、selector、text、attributes 长度，计算 `inViewport`、`pointerActionable`、父区域路径与帧引用 |
| `buildParentRegionPath` | 向上回溯 DOM，提取 region、form、main、dialog、article 等结构性区域及其可访问名称 |
| `hasArea` | 判断矩形是否存在有效宽高 |
| `isInActionViewport` | 判断水平方向是否落入视口范围 |
| `isVirtualEditorProxy` | 识别带 `inputmode="none"` 的虚拟编辑器代理节点 |
| `textContent` | 递归拼接 nodeValue、children、shadowRoots 和 contentDocument |
| `elementRole` | 优先使用显式 `role`，其次无障碍 role，最后根据标签推导 |
| `elementType` | 从 tag、role、input type 推导稳定类型名 |
| `isInteractive` | 排除 `hidden`/`aria-hidden`，并根据标签、role、`contenteditable`、`tabindex` 判断 |
| `attributeMap` / `safeAttributes` | 将 CDP 扁平属性数组转为对象，或仅保留安全白名单属性 |

其中 `exposeElement` 会跳过 `data-backend-node-id` 这类合成选择器，因为该属性不会出现在页面真实 DOM 中，会让模型学到永远无法复用的选择器。此外，`coordinateSpace` 不为 `main-frame-viewport` 时不暴露 `rect`，避免传递不可靠坐标。

**本节来源**
- [browser-snapshot-helpers.ts:1-27](file://packages/browser-core/src/browser-snapshot-helpers.ts#L1-L27)
- [browser-snapshot-helpers.ts:28-123](file://packages/browser-core/src/browser-snapshot-helpers.ts#L28-L123)
- [browser-snapshot-helpers.ts:124-200](file://packages/browser-core/src/browser-snapshot-helpers.ts#L124-L200)
- [browser-snapshot-helpers.ts:201-333](file://packages/browser-core/src/browser-snapshot-helpers.ts#L201-L333)

### browser-data-url.ts 的 Data URL 编解码策略

`browser-data-url.ts` 并不做任意 Data URL 的通用编解码，而是提供两件事：

1. `DATA_URL_MIN_OMITTED_CHARS = 256`：只有 payload 长于 256 字符的 Data URL 才会被替换。
2. `OMIT_DATA_URLS_SOURCE`：一个注入页面侧执行的函数字符串，用来把超长内联 base64 替换为 `data:image/png;base64,[omitted N chars]` 形式。

这样做的好处是：小图标保持原文可直接被渲染，而大字体或内联图片不浪费 LLM 的上下文窗口。正则模式覆盖媒体类型、参数列表和直到空白或引号为止的负载。

严格来说，这个文件提供的是“重写逻辑与阈值”，真正的数据变换发生在页面侧表达式中；主机端负责把它拼接到固定的读取表达式里。

**本节来源**
- [browser-data-url.ts:1-19](file://packages/browser-core/src/browser-data-url.ts#L1-L19)

### console-diagnostic-sanitizer.ts 的日志清洗

控制台日志常被框架写成巨大对象、长栈跟踪或包含认证头的字符串。该模块的职责是让这些内容进入提示词时既安全又可读。

| 常量或导出 | 含义 |
|---|---|
| `MAX_CONSOLE_ARGUMENTS = 50` | 最多收集 50 个参数 |
| `MAX_CONSOLE_ARGUMENT_CHARS = 8 * 1024` | 单个参数最多 8 KB |
| `MAX_CONSOLE_ARGUMENT_AGGREGATE_CHARS = 16 * 1024` | 所有参数总和最多 16 KB |
| `MAX_CONSOLE_MESSAGE_CHARS = 4_000` | 最终消息不超过 4000 字符 |
| `MAX_CONSOLE_URL_CHARS = 2_048` | URL 部分最多 2048 字符 |
| `MAX_STRUCTURED_REDACTION_DEPTH = 12` | 结构化清理的最大递归深度 |
| `MAX_STRUCTURED_REDACTION_NODES = 1_000` | 结构化清理的最大节点数 |

`redactStructuredCredentials` 使用显式栈遍历对象，遇到敏感键时用 `[REDACTED]` 替换。敏感键归一化处理连字符和下划线，覆盖 `authorization`、`cookie`、`set-cookie`、各类 token、`apikey`、`clientsecret` 和 `password`。

`sanitizeConsoleMessage` 会：

1. 尝试解析首尾匹配的 JSON 对象或数组。
2. 结构化脱敏成功后再恢复字符串。
3. 用正则替换引号包裹的敏感字段。
4. 规范化所有 `http`、`https`、`ws`、`wss`、`file` URL。
5. 删除 URL 用户名、密码、查询串和哈希。
6. 清理常见凭据赋值片段。

`buildBoundedConsoleDiagnosticMessage` 是外层统一入口，先聚合受限参数，再整体脱敏并截断。

**本节来源**
- [console-diagnostic-sanitizer.ts:1-22](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L1-L22)
- [console-diagnostic-sanitizer.ts:23-114](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L23-L114)
- [console-diagnostic-sanitizer.ts:115-168](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L115-L168)

### browser-document-response.ts 的主文档响应追踪

`BrowserDocumentResponseTracker` 通过监听 `Network.requestWillBeSent` 和 `Network.responseReceived` 事件，记录由当前 Action 触发的主文档请求。它只关心类型为 `Document` 的请求，并且会用传入的 `mainFrameId` 过滤掉其他 session 的事件。

记录内容包括：

- `requestMethod`
- `redirectStatus`
- `httpStatus`
- `url`

`annotate` 会把观察到的响应附加到 `result.navigation` 上。如果 Action 发起了请求但最终没有收到响应、也没有检测到导航，且没有失败，则标记 `navigation.pending = true`，并给出 recovery 提示，提醒调用方不要重复提交。

`describeAndClear` 生成一句话描述，区分 GET 和其他方法：GET 重复无副作用，而非 GET 提交后应当先查看页面，避免重复表单提交。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 追踪中 : beginAction
    追踪中 --> 等待响应 : Network.requestWillBeSent
    等待响应 --> 已完成 : Network.responseReceived
    追踪中 --> 已完成 : beginAction
    已完成 --> 已清除 : annotate / describeAndClear
    已清除 --> 空闲 : beginAction
```

**图表来源**
- [browser-document-response.ts:22-116](file://packages/browser-core/src/browser-document-response.ts#L22-L116)

**本节来源**
- [browser-document-response.ts:1-21](file://packages/browser-core/src/browser-document-response.ts#L1-L21)
- [browser-document-response.ts:22-116](file://packages/browser-core/src/browser-document-response.ts#L22-L116)

### browser-write-record.ts 的快照相关记录

虽然该模块的名字是 write record，它与快照的关系在于：**任何不确定的写都必须配合下一次 inspect 或 query 才能确认**。

核心概念是 `BrowserWriteOutcome`：

| 取值 | 含义 |
|---|---|
| `succeeded` | 结果可信 |
| `failed` | 明确失败 |
| `uncertain` | 可能已发生副作用，需重新读取页面 |

不确定原因包括超时、中断、导航未完成、意外导航、服务器已应答、页面脚本写请求、状态未确认、输入未确认。

`classifyBrowserWriteResult` 会根据 code、`navigation.pending`、`effect.dispatched`、`CHECK_STATE_NOT_APPLIED`、`CHECK_STATE_UNCONFIRMED`、`ACTION_VERIFICATION_UNAVAILABLE`、`append` 和 `inputElsewhere` 等线索分类。`classifyBrowserWriteError` 则针对运行时异常做类似判断。

`BrowserWriteLedger` 保存最近一次写，以及尚未被“成功读页面”验证的不确定写。如果同一个目标再次发起相同写，它会拒绝执行并通过 `UNVERIFIED_WRITE_RETRY` 警告告诉调用方先读取页面；只有显式传入 `confirmRetry` 才允许强制重试。

| 方法 | 快照协作意义 |
|---|---|
| `repeatedBy` | 相同目标的不确定写会被阻止重复 |
| `record` | 写入行为、目标、URL、时间和结果 |
| `markLastUncertain` | provider 事后发现副作用时回退为不确定 |
| `pageRead` | 成功读取页面后清除 unverified 状态 |
| `documentCommitted` | 主帧提交新文档时调整“等待自己的文档”标记 |

```mermaid
flowchart TD
    Write["发起写操作"] --> Classify["classifyBrowserWriteResult / classifyBrowserWriteError"]
    Classify --> Outcome{"outcome ?"}
    Outcome -->|"succeeded"| MarkSucc["record.succeeded"]
    Outcome -->|"failed"| MarkFail["record.failed"]
    Outcome -->|"uncertain"| Unverified["记录 unverified 写"]
    Unverified --> Repeat{"同一目标再次写？"}
    Repeat -->|"是"| Reject["拒绝或输出 UNVERIFIED_WRITE_RETRY"]
    Repeat -->|"否"| WaitRead["等待下一次 inspect / query / screenshot"]
    MarkSucc --> Done["结束"]
    MarkFail --> Done
    WaitRead --> Verified["pageRead() 清理由读验证的状态"]
    Verified --> Done
```

**图表来源**
- [browser-write-record.ts:33-116](file://packages/browser-core/src/browser-write-record.ts#L33-L116)
- [browser-write-record.ts:117-200](file://packages/browser-core/src/browser-write-record.ts#L117-L200)
- [browser-write-record.ts:201-361](file://packages/browser-core/src/browser-write-record.ts#L201-L361)

**本节来源**
- [browser-write-record.ts:33-116](file://packages/browser-core/src/browser-write-record.ts#L33-L116)
- [browser-write-record.ts:117-200](file://packages/browser-core/src/browser-write-record.ts#L117-L200)
- [browser-write-record.ts:201-361](file://packages/browser-core/src/browser-write-record.ts#L201-L361)

## 依赖关系分析

```mermaid
graph LR
    Contracts["browser-core-contracts<br/>原始契约"] --> State["browser-state.ts<br/>Snapshot / Rect / ElementRecord"]
    Contracts --> Snapshot["browser-snapshot.ts"]
    Contracts --> Helpers["browser-snapshot-helpers.ts"]
    Snapshot --> State
    Snapshot --> Helpers
    Snapshot --> Serializer["dom-serializer.ts"]
    Serializer --> Contracts
    Snapshot --> DocumentResp["browser-document-response.ts"]
    Snapshot --> WriteRecord["browser-write-record.ts"]
    Snapshot --> Console["console-diagnostic-sanitizer.ts"]
    Snapshot --> DataUrl["browser-data-url.ts"]
```

**图表来源**
- [browser-core-contracts.ts:1-92](file://packages/browser-core/src/browser-core-contracts.ts#L1-L92)
- [browser-snapshot.ts:1-30](file://packages/browser-core/src/browser-snapshot.ts#L1-L30)
- [dom-serializer.ts:1-10](file://packages/browser-core/src/dom-serializer.ts#L1-L10)
- [browser-document-response.ts:1-2](file://packages/browser-core/src/browser-document-response.ts#L1-L2)
- [console-diagnostic-sanitizer.ts:1-3](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L1-L3)

最关键的耦合点是 `Snapshot` 与 `ElementRecord`：`browser-snapshot.ts` 创建它们，`browser-state.ts` 定义并存储它们，`browser-snapshot-helpers.ts` 消费它们构造 UI 或提示词视图，`dom-serializer.ts` 消费 `InteractiveElement` 生成紧凑文本，而 `browser-write-record.ts` 和 `browser-document-response.ts` 不直接修改快照，但会影响“是否还能信任某个快照”的判断。

**本节来源**
- [browser-state.ts:10-106](file://packages/browser-core/src/browser-state.ts#L10-L106)
- [browser-state.ts:244-408](file://packages/browser-core/src/browser-state.ts#L244-L408)

## 性能与内存特征

### 快照尺寸与分页预算

`browser-snapshot.ts` 中的三个常量构成了快照的基本开销上限：

| 常量 | 默认值 | 用途 |
|---|---|---|
| `DEFAULT_SNAPSHOT_PAGE_SIZE` | 100 | 默认一页元素数 |
| `MAX_SNAPSHOT_PAGE_SIZE` | 200 | 允许的最大一页元素数 |
| `MAX_SNAPSHOT_PAGE_BYTES` | 56 KB | 一页响应体的软预算 |
| `MAX_SEMANTIC_QUERY_RESULTS` | 50 | 语义查询最多返回元素数 |
| `SEMANTIC_ITEM_ROLES` | article、listitem、row、form、region、group | 语义上下文候选角色 |

语义查询还有硬上限：搜索结果截取前 `limit`（最多 50），即使语义树匹配更多，返回元素数也受 `matchingElements.slice(0, MAX_SEMANTIC_QUERY_RESULTS)` 限制。

当 `snapshotPage` 生成的响应体超过 56 KB，代码会：

1. 丢弃语义树。
2. 仍然超限则以二分查找决定保留多少元素。
3. 依旧超限则抛出 `BROWSER_RESULT_TOO_LARGE`。

### DOMSerializer 的成本

`serialize` 的开销主要分布在：

- `filterByPaintOrder`：按绘制序排序并对每个元素检测前面是否完全遮挡它的元素。
- `filterByBoundingBox`：先收集所有“边界传播”元素，再对每个元素检查是否与传播元素重叠达到 `bboxContainmentThreshold`。
- `formatAsTree`：逐行累加字符数，并在接近 `maxOutputChars` 时停止。
- `formatHeader`、`formatAttribute` 中的 URL 解析和文本截断。

默认配置已经把重点放在“减少 token 数”而不是“完整还原页面”。因此对于极大页面，实际送入 LLM 的信息仍可能被 `maxOutputChars` 限制在 20000 字符左右。

### 多 frame 与内存

每增加一个 attached frame，都会：

- 创建一个 `AttachedFrameTransport`。
- 创建一个 scoped `CDPHelper`。
- 并发调用 `getInteractiveElements` 和解析 frame 偏移。
- 若需要偏移，再发 `DOM.getFrameOwner` 和 `DOM.getBoxModel`。

所有子 frame 的可交互元素都会并入主数组，语义树也会合并。因此在包含大量 OOPIF 或嵌套 iframe 的页面中，一次性 `inspect` 的数据量会随 frame 数和元素总数增长。

### 内存优化策略

当前实现已经在多处做了显式限制：

- 快照元素 `offset` 只在有快照且 `continuationKind` 为 `inspect` 时才有意义；否则必须从头开始。
- `elements` 只保留与当前帧 epoch 相符的记录。
- `snapshotPage` 通过字节预算二分缩减元素。
- `exposeElement` 对 tag、role、type、selector、text、属性键、属性值、父区域个数都有限制。
- `console-diagnostic-sanitizer` 有参数个数、单参大小、聚合大小、消息大小、结构化清理深度与节点数限制。
- `browser-data-url` 只替换超长 Data URL。
- `buildSnapshotPage` 截断 `url` 与 `title`。
- `DOMSerializer` 限制元素数量和输出字符数。

建议在更大规模场景中进一步优化的方向：

- 优先使用 `limit` 控制初始元素数，避免全量快照。
- 尽量让 `readLiveFormState` 为 `false`，除非确实需要动态表单值。
- 对极长页面优先考虑语义查询或截图，而不是完整 inspect。
- 在 `inspect` 前先确认导航已完成，避免重复扫描已废弃的 `session.generation`。
- 使用 `DOMSerializer.outputFormat = 'tree'` 与默认配置取得更好的 token 效率。
- 把超大 Data URL 交给 `browser-data-url` 重写，而不是自己拼接 base64。

[本节提供一般性指导，无需特定代码行定位]

## 常见问题与排障建议

### 快照为空或突然失效

典型表现是 `getBrowserSnapshot` 找不到请求的 `snapshotId`，或者翻页时报出快照不再可用。

可能原因与处理方式：

1. **页面已切换**：`snapshotGenerationOf` 会从 id 中提取 generation。如果与当前 `session.generation` 不一致，说明文档已替换，应视为全新快照，从偏移 0 重新开始。
2. **导航期间扫描过期**：`assertInspectionGeneration` 会在扫描完成后再次检查 `session.generation`；如果不一致则清空元素映射并抛错，要求重新 inspect。
3. **快照已被新操作覆盖**：`storeBrowserSnapshot` 会覆盖 `session.snapshot`，旧的 `id` 随之失效。
4. **连续翻页时传入了非本快照的 offset**：只有与 `snapshotId` 同一次的快照才有连续偏移的意义。
5. **`continuationKind` 不匹配**：如果是 `editable` 快照却继续按 `inspect` 读取，会抛出明确的种类不匹配错误。

修复建议是先读取当前页面的最新快照，而不是复用历史 `snapshotId`；如需历史上下文，请重新发起 inspect。

**本节来源**
- [browser-snapshot.ts:100-155](file://packages/browser-core/src/browser-snapshot.ts#L100-L155)
- [browser-snapshot.ts:347-360](file://packages/browser-core/src/browser-snapshot.ts#L347-L360)

### 指定 frame 不生效

`inspect` 内部会主动扫描所有 attached frame，并把每个 frame 的元素加入统一列表；`createFrameRefs` 会为不同 `frameId` 分配不同的外部 frame 引用。但某些 CDP transport 或 TUI headless 连接会把主 frame 事件挂在别的 session id 上，这时需要调用方显式传入 `mainFrameId`，`BrowserDocumentResponseTracker.handle` 才会把这些事件识别为主文档事件。

如果希望聚焦某个 frame，应注意：

- `commandSessionId` 记录了该元素对应的命令 session。
- `frameId` 记录元素所在 frame。
- `frameOffset` 只有在成功解析 owner box model 后才存在。
- 当前实现不把 cache-time 的 frame offset 当作安全的 pointer coordinate；`coordinateSpace` 在子 frame 场景可能为 `unavailable`。
- 视口命中检查仍使用 `main-frame-viewport` 的宽和高，不包含子 frame 相对视口的偏移补偿。

**本节来源**
- [browser-snapshot.ts:417-500](file://packages/browser-core/src/browser-snapshot.ts#L417-L500)
- [browser-document-response.ts:22-67](file://packages/browser-core/src/browser-document-response.ts#L22-L67)
- [browser-snapshot-helpers.ts:53-123](file://packages/browser-core/src/browser-snapshot-helpers.ts#L53-L123)

### 超大页面导致 OOM 或超时

`inspect` 会扫描全部可交互元素并按 `compareBrowserSnapshotElements` 排序；如果页面有数千个元素，`DOMSerializer.filterByBoundingBox` 也可能形成较多边界传播检查。`DOMSerializer` 虽然限制了输出字符数，但它首先接收的是完整元素数组，因此输入本身仍会进入 JavaScript 堆。

缓解方式：

- 调用端用较小的 `limit` 请求首屏元素。
- 启用 `DOMSerializer` 的绘制顺序与包围盒过滤。
- 对富文本或无限滚动页面优先使用 `screenshot`、`wait_for` 或语义查询。
- 避免频繁在活跃导航期间反复调用 `inspect`。
- 关闭 `readLiveFormState`，除非必要。
- 注意 `MAX_SNAPSHOT_PAGE_BYTES` 是响应预算，不是堆内存上限，两者都需要关注。
- 若日志中出现超长栈或 JSON 结构，确认上层通过 `buildBoundedConsoleDiagnosticMessage` 收敛。

[本节提供一般性指导，无需特定代码行定位]

### 触发操作 → 重新抓取快照 → 比对差异 的实际调用模式

推荐工作流为：

1. **首次抓取快照**：调用 `inspect` 获得 `snapshotId`、`elements` 和 `nextOffset`。
2. **选择目标**：从 `elements` 或 `semanticTree` 中选出目标元素 `ref`。
3. **触发操作**：执行 click、fill、submit、drag 等写操作。
4. **检查结果是否为不确定**：如果 `browser-write-record.ts` 返回 `uncertain`，不要立即重复写。
5. **等待页面稳定**：通过 `wait`、`wait_for`，或通过 `browser-document-response.ts` 的观察结果判断是否有 pending 导航。
6. **重新抓取快照**：再次调用 `inspect`，放弃过期 `snapshotId`，拿到新快照与新 `ref`。
7. **选择性比对**：比较新旧快照中的 URL、title、可视 `elements`、`semanticTree` 和 `navigation` 字段，而不是手工 diff 整棵 DOM 树。
8. **必要时只取第一页**：若页面很大，优先用 `limit=100`，仅在需要时继续下一页。

```mermaid
sequenceDiagram
    participant Agent as "Agent 流程"
    participant Snap as "BrowserSnapshotSupport"
    participant Record as "BrowserWriteLedger"
    participant Docs as "BrowserDocumentResponseTracker"
    participant Model as "LLM"

    Agent->>Snap: inspect(limit=100)
    Snap-->>Agent: snapshotId, elements, nextOffset
    Agent->>Model: 基于第一次快照规划操作
    Agent->>Record: 执行点击/填写/提交
    Record-->>Agent: outcome=succeeded 或 uncertain
    Agent->>Docs: beginAction / handle Network 事件
    Note over Record,Docs: 如果 outcome 为 uncertain，不得重复提交
    Agent->>Snap: wait 或 wait_for
    Agent->>Snap: inspect 新快照
    Snap-->>Agent: 新 elements
    Agent->>Model: 比对差异并决策下一步
```

**图表来源**
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)
- [browser-write-record.ts:117-200](file://packages/browser-core/src/browser-write-record.ts#L117-L200)
- [browser-write-record.ts:304-361](file://packages/browser-core/src/browser-write-record.ts#L304-L361)
- [browser-document-response.ts:22-116](file://packages/browser-core/src/browser-document-response.ts#L22-L116)

**本节来源**
- [browser-snapshot.ts:70-199](file://packages/browser-core/src/browser-snapshot.ts#L70-L199)
- [browser-write-record.ts:117-200](file://packages/browser-core/src/browser-write-record.ts#L117-L200)
- [browser-document-response.ts:22-116](file://packages/browser-core/src/browser-document-response.ts#L22-L116)

### 为什么不要用完整 HTML 做提示词上下文

仓库中的设计明显偏向“元素 + 语义树 + 视口信息 + 可选截图”，而不是完整 HTML。原因可以在各层找到证据：

- `DOMSerializer` 只做交互元素序列化，不是 `outerHTML` 输出。
- `DOMSerializer.formatHeader` 只保留标题、URL 路径、视口信息。
- `DOMSerializer.maxOutputChars` 默认 20000，`maxElements` 默认 80。
- `browser-snapshot.ts` 对 `url`、`title`、`text`、`selector`、属性键值和属性值都做了上限。
- `console-diagnostic-sanitizer` 把所有控制台消息限制到 4000 字符。
- `browser-data-url` 把超长 inline 资源替换为简短占位符。
- `buildSnapshotPage` 对超大数据采用语义树省略或截断。

如果你需要完整 HTML，应在测试或调试管线中单独调用 CDP 的 DOM/Snapshot API，而不应把它放进常规 LLM 提示词。

**本节来源**
- [dom-serializer.ts:123-200](file://packages/browser-core/src/dom-serializer.ts#L123-L200)
- [dom-serializer.ts:397-624](file://packages/browser-core/src/dom-serializer.ts#L397-L624)
- [browser-snapshot.ts:288-346](file://packages/browser-core/src/browser-snapshot.ts#L288-L346)
- [console-diagnostic-sanitizer.ts:115-168](file://packages/browser-core/src/console-diagnostic-sanitizer.ts#L115-L168)
- [browser-data-url.ts:1-19](file://packages/browser-core/src/browser-data-url.ts#L1-L19)

## 结论

“页面快照与 DOM 序列化”在这套代码库中是一个分层清晰、目标明确的子系统：

- `browser-snapshot.ts` 承担快照的生命周期与分页，并通过 `continuationKind`、`snapshotId` 与 `generation` 保证每次快照都与当前页面一致。
- `browser-snapshot-helpers.ts` 负责把内部元素暴露成短 token、含可见性与父区域的提示词友好结构。
- `dom-serializer.ts` 承担最终的压缩输出，通过绘制序、包围盒、字符数和元素数多重约束控制提示词规模。
- `console-diagnostic-sanitizer.ts`、`browser-data-url.ts`、`browser-document-response.ts` 和 `browser-write-record.ts` 分别解决安全问题、上下文膨胀、服务器响应可见性和写操作确定性。

在实际使用中，最有效的策略不是获取更多 DOM，而是：

1. 用较小 `limit` 获取首屏。
2. 先 inspect，再做写操作。
3. 对不确定写必须先重新 inspect。
4. 使用语义查询缩小匹配范围。
5. 把超长 base64 和数据 URL 交给专用逻辑处理。
6. 对超大页面用截图或分批扫描替代全量快照。

这样可以同时降低 token 成本、减小内存压力，并显著减少重复提交带来的副作用。

[本节总结不直接分析新增源码，无需列出章节来源]