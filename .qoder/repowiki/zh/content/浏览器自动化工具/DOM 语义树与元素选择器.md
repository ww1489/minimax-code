# DOM 语义树与元素选择器

<cite>
**本文引用的文件**
- [browser-semantic-tree.ts](file://packages/browser-core/src/browser-semantic-tree.ts)
- [browser-semantic-serializer.ts](file://packages/browser-core/src/browser-semantic-serializer.ts)
- [browser-semantic-registry.ts](file://packages/browser-core/src/browser-semantic-registry.ts)
- [browser-selector-candidates.ts](file://packages/browser-core/src/browser-selector-candidates.ts)
- [browser-unique-selector.ts](file://packages/browser-core/src/browser-unique-selector.ts)
- [browser-selector-diagnostics.ts](file://packages/browser-core/src/browser-selector-diagnostics.ts)
- [element-map-manager.ts](file://packages/browser-core/src/element-map-manager.ts)
- [browser-input-diagnosis.ts](file://packages/browser-core/src/browser-input-diagnosis.ts)
- [browser-editable-field.ts](file://packages/browser-core/src/browser-editable-field.ts)
- [browser-ref-rebind.ts](file://packages/browser-core/src/browser-ref-rebind.ts)
- [browser-ref-selector.ts](file://packages/browser-core/src/browser-ref-selector.ts)
- [browser-hover-semantic.ts](file://packages/browser-core/src/browser-hover-semantic.ts)
- [browser-query.ts](file://packages/browser-core/src/browser-query.ts)
- [browser-query-rows.ts](file://packages/browser-core/src/browser-query-rows.ts)
</cite>

## 目录

1. [引言](#引言)
2. [相关模块结构](#相关模块结构)
3. [核心数据模型](#核心数据模型)
4. [语义树构建流程](#语义树构建流程)
5. [节点注册与去重机制](#节点注册与去重机制)
6. [语义序列化过程](#语义序列化过程)
7. [选择器候选收集链路](#选择器候选收集链路)
8. [唯一选择器计算方式](#唯一选择器计算方式)
9. [选择失败诊断说明](#选择失败诊断说明)
10. [元素快照映射管理](#元素快照映射管理)
11. [输入与可交互识别能力](#输入与可交互识别能力)
12. [端到端操作链路示例](#端到端操作链路示例)
13. [常见问题与修复方案](#常见问题与修复方案)
14. [性能与维护建议](#性能与维护建议)
15. [结论](#结论)

## 引言

浏览器自动化中，页面会不断刷新、重建节点、重新渲染组件。如果只记录某个 DOM 节点的内存地址或动态 ID，下一次定位就会失败。因此该代码库围绕三件事工作：

1. **把当前页面的 DOM、无障碍信息、布局快照和可交互元素统一成稳定的语义节点。**
2. **把这些语义节点序列化成人类与模型可读的轻量结构，同时保留可用于操作的 `ref` 与坐标。**
3. **在目标缺失时生成解释、候选和回退选择器，并尽量用位置与属性恢复因重新渲染而漂移的元素引用。**

这些能力分布在 `browser-semantic-tree.ts`、`browser-semantic-serializer.ts`、`browser-semantic-registry.ts`、选择器相关模块以及输入诊断与查询模块中。文档按“构建语义树 → 序列化 → 匹配选择器 → 定位元素 → 执行操作”的顺序展开，并在最后补充常见问题与修复建议。

## 相关模块结构

```mermaid
graph TB
    Registry["CanonicalNodeRegistry<br/>跨来源节点注册"]
    TreeBuilder["buildSemanticPageTree<br/>语义树构建入口"]
    Serializer["serializeSemanticTreePage<br/>序列化输出"]
    Candidate["resolveSelectorCandidates<br/>选择器候选"]
    Unique["UNIQUE_SELECTOR_SOURCE<br/>页面无界唯一选择器"]
    Diagnostics["diagnoseSelectorMiss<br/>选择失败诊断"]
    ElementMap["ElementMapManager<br/>元素快照映射"]
    Query["BrowserQuerySupport<br/>查询入口"]
    InputDiag["diagnoseUnfocusedInput<br/>输入定位诊断"]
    RefRebind["findReplacementNode<br/>重新渲染回填"]
    RefSel["interpretRefAsSelector<br/>ref 到选择器解释"]
    Editable["EDITABLE_FIELD_SOURCE<br/>字段判读源码"]
    Hover["resolveBrowserHoverSemantic<br/>悬浮语义结果"]
    Rows["rowsExpression / parseRowsRequest<br/>行读取"]

    Registry --> TreeBuilder
    TreeBuilder --> Serializer
    Query --> Diagnostics
    Query --> Rows
    Diagnostics --> Candidate
    Candidate --> Unique
    Serializer --> Query
    ElementMap --> Query
    InputDiag --> Editable
    RefRebind --> Editable
    RefSel --> Query
    Hover --> Query
```

**图表来源**
- [browser-semantic-registry.ts:10-134](file://packages/browser-core/src/browser-semantic-registry.ts#L10-L134)
- [browser-semantic-tree.ts:190-443](file://packages/browser-core/src/browser-semantic-tree.ts#L190-L443)
- [browser-semantic-serializer.ts:37-161](file://packages/browser-core/src/browser-semantic-serializer.ts#L37-L161)
- [browser-selector-candidates.ts:1-717](file://packages/browser-core/src/browser-selector-candidates.ts#L1-L717)
- [browser-unique-selector.ts:1-70](file://packages/browser-core/src/browser-unique-selector.ts#L1-L70)
- [browser-selector-diagnostics.ts:1-252](file://packages/browser-core/src/browser-selector-diagnostics.ts#L1-L252)
- [element-map-manager.ts:28-590](file://packages/browser-core/src/element-map-manager.ts#L28-L590)
- [browser-query.ts:1-810](file://packages/browser-core/src/browser-query.ts#L1-L810)
- [browser-input-diagnosis.ts:1-160](file://packages/browser-core/src/browser-input-diagnosis.ts#L1-L160)
- [browser-editable-field.ts:1-23](file://packages/browser-core/src/browser-editable-field.ts#L1-L23)
- [browser-ref-rebind.ts:1-233](file://packages/browser-core/src/browser-ref-rebind.ts#L1-L233)
- [browser-ref-selector.ts:1-54](file://packages/browser-core/src/browser-ref-selector.ts#L1-L54)
- [browser-hover-semantic.ts:1-105](file://packages/browser-core/src/browser-hover-semantic.ts#L1-L105)
- [browser-query-rows.ts:1-371](file://packages/browser-core/src/browser-query-rows.ts#L1-L371)

## 核心数据模型

`browser-semantic-tree.ts` 定义了语义树的内部表示和对外契约：

| 接口 | 主要职责 | 关键特性 |
|---|---|---|
| `SemanticNodeProvenance` | 语义信息来自 `dom`、`snapshot` 还是 `ax` | 一个节点可同时具备多个来源 |
| `CanonicalNode` | 以 `frameId:backendNodeId` 为稳定键 | 保存 DOM、布局、无障碍、可交互元素、父子键及来源集合 |
| `SemanticNode` | 面向语义逻辑的节点 | 包含角色、名称、层级、状态、坐标空间、子节点和数据来源数组 |
| `SemanticPageTree` | 语义树根容器 | 含 `roots`、统计信息和截断标志 |
| `AgentSemanticNode` | 序列化后的对外表示 | 可能携带 `ref`、`frame`、`actionable`、`rect`、`flattened` |
| `AgentSemanticTreePage` | 序列化页面结果 | 含 `version`、`roots` 和全局截断标志 |
| `SemanticTargetRef` | 目标与帧引用 | `ref` 由元素映射生成，`frameRef` 标识所属帧 |
| `SemanticTreeBuildInput` | 语义树构建输入 | 提供主帧 ID、DOM、无障碍、布局和可交互元素 |

`AgentSemanticNode` 中的 `flattened` 表示树已达到嵌套预算，不再继续下沉，而是把整个已保留子树平铺为直接子项。这样不会丢失角色的名称与文本，也不会造成 JSON 对象层数超出宿主环境的序列化限制。

**本节来源**
- [browser-semantic-tree.ts:1-130](file://packages/browser-core/src/browser-semantic-tree.ts#L1-L130)

## 语义树构建流程

`buildSemanticPageTree` 是语义树的统一入口。它并不直接从 DOM 树递归出最终语义结果，而是先交给 `CanonicalNodeRegistry` 完成稳定节点对齐，再逐节点计算角色、名称、描述、状态和可交互性，最后组装成语义树。

```mermaid
flowchart TD
    Start["进入 buildSemanticPageTree"] --> Registry["创建 CanonicalNodeRegistry"]
    Registry --> AddDom["添加 DOM 树"]
    Registry --> AddSnapshot["添加布局快照记录"]
    Registry --> AddAx["添加无障碍节点"]
    Registry --> AddInteractive["添加可交互元素"]
    AddInteractive --> CanonicalNodes["读取全部规范节点"]
    CanonicalNodes --> SemanticLoop["遍历每个规范节点"]
    SemanticLoop --> Hidden{"语义隐藏或无意义?"}
    Hidden -->|是| Skip["跳过并统计折叠数量"]
    Hidden -->|否| Role["计算 role、name、description、state"]
    Role --> Save["保存 SemanticNode 并建立索引"]
    Save --> ParentFind["查找最近语义父节点"]
    ParentFind --> Roots["放入子树或 roots"]
    Roots --> Stats["计算统计信息"]
    Stats --> End(["返回 SemanticPageTree"])
```

**图表来源**
- [browser-semantic-tree.ts:190-443](file://packages/browser-core/src/browser-semantic-tree.ts#L190-L443)
- [browser-semantic-registry.ts:17-134](file://packages/browser-core/src/browser-semantic-registry.ts#L17-L134)

### 角色来源优先级

角色解析优先使用无障碍 `role`；其次使用可交互元素的类型；再次使用 `role` 属性；最后使用标签映射。例如 `input` 会根据 `type` 映射为 `checkbox`、`radio`、`button` 或 `textbox`，普通标签则查 `TAG_ROLES`，无法识别时使用 `generic`。

### 名称与描述来源

名称按以下顺序取最短可用值：无障碍名称、目标文本、`aria-label`、`title`、`placeholder`、`alt`，以及在允许的情况下继承后代文本。描述主要取无障碍 `description`。标题层级优先采用无障碍 `level`，否则回退到 `h1` 至 `h6` 标签。

### 状态来源

状态首先遍历无障碍属性白名单，包括 `checked`、`disabled`、`readOnly`、`required`、`expanded`、`selected` 等，随后补充对应的 ARIA 属性。若没有有效状态字段，`state` 不会被写入序列化结果。

### 是否有意义的判断

如果一个节点不是可交互节点，需要满足以下条件之一才进入语义树：

1. 属于结构角色。
2. 属于文本上下文角色且有名称或描述。
3. 有状态且角色不是空壳。

被标记为语义隐藏的节点会被跳过，检查条件包括 `hidden`、`aria-hidden="true"`、`type="hidden"` 的 `input`，以及布局上的 `display`、`visibility` 和透明度。

**本节来源**
- [browser-semantic-tree.ts:131-443](file://packages/browser-core/src/browser-semantic-tree.ts#L131-L443)

## 节点注册与去重机制

`CanonicalNodeRegistry` 负责把多个来源的节点对齐到一个稳定键上。关键设计如下：

| 输入方法 | 行为 |
|---|---|
| `addDOMTree` | 深度遍历 DOM 子树和 Shadow DOM，还处理内嵌 `contentDocument`；为每个节点记录 DOM 父子键 |
| `addSnapshotRecords` | 通过后端节点 ID 反查已有键，再绑定布局信息 |
| `addAXTree` | 先用后端节点 ID 找对应键，找不到则基于主帧 ID 建立临时键，最后根据无障碍父子关系填充 `axParentKey` |
| `addInteractiveElements` | 把可交互元素绑定到同一后端节点键，并记录语义来源别名 |
| `values` / `get` | 供语义树构建阶段遍历 |

稳定键由 `frameId` 与 `backendNodeId` 组成。若同一后端节点出现在不同 frame，或通过无障碍树引入但没有 DOM 节点，则可能使用 `ax:${nodeId}` 这样的占位键。对带 `semanticBackendNodeId` 的可交互元素，系统会把它的语义来源节点记录下来，使语义计算可以回到更准确的 AX 或 DOM 源节点。

```mermaid
classDiagram
    class CanonicalNode {
        +string key
        +string frameId
        +number backendNodeId
        +object dom
        +object layout
        +object ax
        +object target
        +string domParentKey
        +string axParentKey
        +string semanticSourceKey
        +Set provenance
    }

    class CanonicalNodeRegistry {
        -Map nodes
        -Map keysByBackendNodeId
        +addDOMTree(root)
        +addSnapshotRecords(records)
        +addAXTree(nodes)
        +addInteractiveElements(elements)
        +get(key)
        +values()
    }

    CanonicalNodeRegistry --> CanonicalNode : "维护唯一实例"
```

**图表来源**
- [browser-semantic-registry.ts:10-134](file://packages/browser-core/src/browser-semantic-registry.ts#L10-L134)

**本节来源**
- [browser-semantic-registry.ts:10-134](file://packages/browser-core/src/browser-semantic-registry.ts#L10-L134)

## 语义序列化过程

`serializeSemanticTreePage` 承担从内部语义树到 Agent 可读树的责任。它接收三个重要参数：

1. `tree`：完整的 `SemanticPageTree`。
2. `refs`：`targetKey` 到 `SemanticTargetRef` 的稳定映射。
3. `allowedRefs`：当前上下文允许的 ref 集合。

### 预算控制

序列化不是一次简单拷贝，而是受以下预算约束：

| 选项 | 默认值 | 作用 |
|---|---:|---|
| `maxNodes` | 200 | 防止结果节点过多 |
| `maxBytes` | 12,000 | 防止 JSON 字节过大 |
| `SEMANTIC_TREE_MAX_LEVELS` | 10 | 最多保留 10 层结构 |

当达到节点或字节预算时，结果被标记为 `truncated`，停止继续写入更多子节点。

### 可交互优先排序

序列化会对子节点排序，让允许使用的可交互节点排在前面。这一策略让模型更容易命中点击、填写等操作目标。

### 扁平化兜底

到达倒数第二层时，序列化工具会把剩余子树展平为一级子数组，并标记 `flattened: true`。这样做避免深层 JSON 超过 Electron 严格结构化克隆的深度阈值（约 32 层），同时保证 `ref`、`role`、`name`、`text`、`rect` 和 `state` 不因截断而丢失。

```mermaid
flowchart TD
    Root["传入 SemanticPageTree"] --> Count["统计各子树的可交互数量"]
    Count --> Select["过滤不允许的 ref 和无动作上下文"]
    Select --> Serialize["按级别与预算序列化"]
    Serialize --> Budget{"超过节点或字节预算?"}
    Budget -->|是| Truncate["标记 truncated 并终止分支"]
    Budget -->|否| Children["递归序列化子节点"]
    Children --> Level{"是否达到倒数第二层?"}
    Level -->|是| Flatten["展平剩余子树并标记 flattened"]
    Level -->|否| Nest["保持正常嵌套"]
    Truncate --> Result(["返回 AgentSemanticTreePage"])
    Flatten --> Result
    Nest --> Result
```

**图表来源**
- [browser-semantic-serializer.ts:37-161](file://packages/browser-core/src/browser-semantic-serializer.ts#L37-L161)

**本节来源**
- [browser-semantic-serializer.ts:1-161](file://packages/browser-core/src/browser-semantic-serializer.ts#L1-L161)

## 选择器候选收集链路

选择器不能只在执行侧硬编码，必须在页面快照中解释用户给出的选择器，找出最接近目标的现有元素。`browser-selector-candidates.ts` 实现的是页面上基于可见词、类和属性的轻权重候选打分。

### 输入规格

| 字段 | 含义 |
|---|---|
| `tag` | 元素标签 |
| `role` | 无障碍角色 |
| `text` | 可达可见文本；表单字段的实时值不会被读取 |
| `selector` | 已验证的唯一选择器 |
| `count` | 重复结构匹配到的元素数量 |
| `matched` | 该元素与目标选择器共享的选择器词汇 |
| `hidden` | 无布局框或处于 `visibility: hidden` |

最大候选数量被限制为 `MAX_SELECTOR_CANDIDATES = 5`，序列化总长度也受 `MAX_SELECTOR_CANDIDATES_BYTES` 约束。

### 解析策略

系统先切分出顶层选择器分支，再解析每个复合选择器中的标签、`id`、类、属性选择和伪类。解析时跳过引号和括号内容，以避免把 `[aria-label="a b"]` 之类的内容误切成组合符。标签、类、属性和文字分别设有最大字符数和条目数限制，保证结果可稳定序列化。

### 打分维度

候选元素得分来源于：

1. 自身的类和 id。
2. 自身短可见文本。
3. 稀有词权重：越少的词区分度越高。
4. 祖先复合选择器的贡献，占比上限较低，并以最后一个复合选择器为准。
5. 标签名或该标签角色产生的词匹配。

纯标签或纯属性名可以加分但不足以单独 qualifying，从而避免所有 `div` 都被视为“接近目标”。

**本节来源**
- [browser-selector-candidates.ts:1-200](file://packages/browser-core/src/browser-selector-candidates.ts#L1-L200)

## 唯一选择器计算方式

页面侧选择器构建器集中在 `browser-unique-selector.ts` 中。它以字符串形式持有生成函数，并通过 `UNIQUE_SELECTOR_SOURCE` 注入到页面环境执行，这样可以减少运行时对 Node.js 原生对象的依赖。

### 简单选择器生成

对于单个元素，系统按顺序尝试以下形式：

| 尝试顺序 | 说明 |
|---|---|
| `#id` | 符合 JavaScript 标识符规则的稳定 ID |
| 高价值属性 | `name`、`data-testid`、`data-test`、`data-qa`、`data-cy`、`data-role`、`data-ui-id`、`aria-label`、`title`、`placeholder`、`for` |
| 类名前缀 | 最多取前若干个符合标识符规则的类 |
| 链接的 `href` | 仅用于 `a` 元素 |
| 标签名 | 作为最后备选 |

### 路径回退

当简单选择器不可用或仍匹配多个元素时，系统沿父级向上最多搜索 8 层，构造 `tag:nth-of-type(index)` 尾段，并与最近可用的锚点简单选择器拼接。拼接过程中会尝试不同长度的尾部，直到找到长度不超过预算且能唯一匹配的目标。

### 校验方式

所有候选选择器都会在元素所在根节点上用 `querySelectorAll` 校验。只有匹配数量等于 1 且确实命中目标时才返回。异常情况会被吞掉并返回 `false`，保证页面脚本不会因为非法选择器中断上层诊断流程。

**本节来源**
- [browser-unique-selector.ts:1-70](file://packages/browser-core/src/browser-unique-selector.ts#L1-L70)

## 选择失败诊断说明

当选择器未命中时，`browser-selector-diagnostics.ts` 把失败原因写成结构化诊断，帮助系统区分“选择器语法错误”“祖先链错误”“页面结构变化”和“目标不存在”。

### 诊断数据结构

| 字段 | 作用 |
|---|---|
| `selectorTail` | 最终复合选择器及其在当前页面的匹配数 |
| `url` | 实际执行选择的页面地址 |
| `pageControls` | 按钮、输入控件、链接数量，用于区分空页和控制很多但未被选中 |
| `consecutiveMisses` | 同一页面上的连续失败次数 |
| `missingLandmark` | 首段地标选择器为空时的信息 |
| `candidates` | 基于页面事实的附近元素 |

### 选择器尾与头部

两个工具函数可以在不破坏引号和方括号的前提下提取选择器的最后一部分或第一部分。这对区分“主体选择器本身没匹配”与“最后一步没有匹配成功”很重要。

### 地标检测

页面往往希望“读正文区域”，因此常以 `main`、`form`、`[role=dialog]` 开头。诊断会检测这类地标选择器是否存在于页面；若不存在，则提示模型不要盲目猜测 `body`。

### 诊断结果的使用场景

诊断通常由查询入口调用，并把结果转为 `STALE_ELEMENT_REF` 或查询失败响应。连续失败还会增加 streak 计数，让重复盲猜获得更强引导。候选元素则帮助模型理解当前页面到底有哪些相似控件，而不必重新请求整页。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Diagnostics as "diagnoseSelectorMiss"
    participant Page as "页面脚本"
    participant Candidates as "选择器候选"

    Caller->>Diagnostics: "传入 session 与 selector"
    Diagnostics->>Diagnostics: "提取 selector tail 与 landmark head"
    Diagnostics->>Page: "评估 URL、tail 匹配数、地标匹配数与控制数量"
    Page-->>Diagnostics: "返回页面上限定的事实"
    Diagnostics->>Candidates: "解析目标选择器并收集候选"
    Candidates-->>Diagnostics: "返回少量本地评分后的候选"
    Diagnostics-->>Caller: "返回结构化诊断"
```

**图表来源**
- [browser-selector-diagnostics.ts:1-252](file://packages/browser-core/src/browser-selector-diagnostics.ts#L1-L252)
- [browser-selector-candidates.ts:1-200](file://packages/browser-core/src/browser-selector-candidates.ts#L1-L200)

**本节来源**
- [browser-selector-diagnostics.ts:1-252](file://packages/browser-core/src/browser-selector-diagnostics.ts#L1-L252)

## 元素快照映射管理

`ElementMapManager` 负责把当前页面的可交互元素、页面信息和可选语义树保存在本地缓存中，并向调用方提供轻量状态。它既维护 URL 路径维度的 LRU 缓存，又维护一次快照生命周期内的不透明 ref 映射。

### 缓存与持久化

| 功能 | 行为 |
|---|---|
| `getUrlPath` | 使用 host 加 pathname 作为键，忽略 query 和 hash |
| `getFileName` | 用 URL 路径哈希生成文件名 |
| `update` | 更新元素、语义树、页面信息并写入 LRU 表 |
| `evictLRU` | 删除最少使用的条目并清理磁盘文件 |
| `saveToFile` | 把 URL、页面信息和元素列表落盘 |
| `needsUpdate` | 判断是否需要重新扫描 |
| `clearByUrl` | 清除指定 URL 的缓存项和文件 |

### 语义树绑定

每次 `update` 都可以附带同一个快照周期生成的 `SemanticPageTree`。获取 API 提供 `getSemanticPageTree`，使后续查询与元素映射始终基于同一次扫描。

### 不透明 ref 生命周期

除了传统元素映射，管理器还暴露一组以当前快照生成期为单位的方法：

- `replaceOpaqueRefs`：原子替换当前快照的全部 `ref → ElementRecord`。
- `getElementByOpaqueRef`：只解析本轮快照生成的 ref。
- `hasOpaqueRef` / `clearOpaqueRef`：判断并清空本轮快照 ref。

这确保旧快照中的 ref 不会泄漏到新的快照上下文中，是解决“快照漂移”的关键保障。

```mermaid
flowchart TD
    Action["浏览器动作或查询开始"] --> Update["调用 update 写入 urlPath、elements 与语义树"]
    Update --> Cache{"缓存是否已满?"}
    Cache -->|是| Evict["淘汰最久未使用的缓存项"]
    Cache -->|否| Persist["按 URL 路径写入文件"]
    Evict --> Persist
    Persist --> Opaque["用 replaceOpaqueRefs 设置当前快照 ref"]
    Opaque --> Read["getSimpleBrowserState / generateSimpleMapString"]
    Read --> Cleanup["快照完成后 clearOpaqueRefs"]
```

**图表来源**
- [element-map-manager.ts:28-590](file://packages/browser-core/src/element-map-manager.ts#L28-L590)

**本节来源**
- [element-map-manager.ts:28-590](file://packages/browser-core/src/element-map-manager.ts#L28-L590)

## 输入与可交互识别能力

输入相关模块共同回答一个问题：**“这段文本、点击或悬停应该落到哪个真实字段。”**

### 可编辑字段判定

`browser-editable-field.ts` 导出的是可在页面无侵入执行的布尔函数：

| 条件 | 是否为可编辑字段 |
|---|---:|
| `textarea` | 是 |
| `input[type]` 不在排除列表中 | 是 |
| `isContentEditable === true` | 是 |
| `role` 为 `textbox` 或 `searchbox` | 是 |

排除列表包括 `button`、`checkbox`、`color`、`file`、`hidden`、`image`、`radio`、`range`、`reset`、`submit`。由于该函数以源码字符串形式传递，其他模块可以直接拼接到 CDP 执行环境中，保证写路径、输入诊断和 ref 回填使用同一标准。

**本节来源**
- [browser-editable-field.ts:1-23](file://packages/browser-core/src/browser-editable-field.ts#L1-L23)

### 输入聚焦诊断

`browser-input-diagnosis.ts` 主要解决一类问题：用户在屏幕上点的地方是字段 B，但指令却落到字段 A；更常见的是，页面无输入框遮罩，焦点被移动到另一个元素，后续 `fill` 或 `type` 打到了别处。

诊断会做两件事：

1. 按目标中心坐标找出真正接收输入的字段。
2. 查找当前活跃焦点所在的另一个可编辑字段。

结果返回 `coveredBy` 和 `focusMovedTo`。两者都可能附带最新 snapshot 中的 `ref`。若存在诊断结果，系统会进一步给出恢复建议：`fill` 可直接重试目标字段，`type` 则应先读取新聚焦字段中的文本，避免重复粘贴。

```mermaid
flowchart TD
    Target["收到 backendNodeId 和目标中心点"] --> Resolve["DOM.resolveNode 取得对象"]
    Resolve --> Run["页面无脚本 FIND_INPUT_FIELDS"]
    Run --> Hit{"点击中心命中哪一字段?"}
    Hit --> Covered["记录覆盖字段 coveredBy"]
    Hit --> Active{"activeElement 指向何处?"}
    Active --> Focus["记录焦点字段 focusMovedTo"]
    Covered --> Describe["生成人类可读描述"]
    Focus --> Describe
    Describe --> Recover["根据 fill 或 type 给出恢复建议"]
```

**图表来源**
- [browser-input-diagnosis.ts:1-160](file://packages/browser-core/src/browser-input-diagnosis.ts#L1-L160)

**本节来源**
- [browser-input-diagnosis.ts:1-160](file://packages/browser-core/src/browser-input-diagnosis.ts#L1-L160)

### 框架重新渲染回填

`browser-ref-rebind.ts` 解决“inspect 时拿到的 ref 在下一次动作时已经不属于当前 UI”的问题。系统记录 inspected 元素的标签、`id`、`data-testid`、`name`、`aria-label`、`type`、`role` 和在视口中的位置，然后让页面脚本在文档中搜索具有相同标识、仍是可编辑字段、并且仍在原位置的元素。

判定规则包括：

1. 至少有一个 identity 属性；若是 `name` 或 `aria-label`，还必须在全局范围内唯一。
2. 仍可通过 `isEditable` 判读。
3. 拥有可见布局框。
4. 中心点距离不超过固定像素容差。
5. 多元素命中时再用 `elementFromPoint` 选出真正位于表面的元素。
6. 返回的新 `backendNodeId` 必须与原始值不同。

回填只适用于 `fill`、`type`、`paste` 等写入输入的操作。点击、勾选、下拉或拖拽不使用回填，因为那些操作的语义是“点这个位置”，而不是“保持这个身份”。

**本节来源**
- [browser-ref-rebind.ts:1-233](file://packages/browser-core/src/browser-ref-rebind.ts#L1-L233)

### ref 自动解释为选择器

`browser-ref-selector.ts` 在动作执行前检查 `ref`。如果它不符合已知的 ref 形式、不是快照可解析的 ref、也不是当前不透明 ref，而且是一个恰好匹配一个元素的 CSS 选择器，就会把它转换成 `selector` 字段，并附带 `targetInterpretedAs: 'selector'` 说明。这缓解了开发者混用 `ref` 与 CSS 选择器时的兼容问题。

**本节来源**
- [browser-ref-selector.ts:1-54](file://packages/browser-core/src/browser-ref-selector.ts#L1-L54)

### 悬浮语义增强

`browser-hover-semantic.ts` 接收 CDP 提供的 hover 前后快照，输出统一的 `BrowserHoverSemanticEffect`。它优先使用目标本身的 `name`，否则在附近候选中选择与目标链接、角色为 tooltip 或覆盖层更接近的结果，并为来源打上 `aria-label`、`aria-labelledby`、`aria-describedby`、`hover-tooltip` 或 `hover-overlay` 置信度标签。纯数字或计数字串会被当作无实质名称，避免把按钮计数误认为 Tooltip。

**本节来源**
- [browser-hover-semantic.ts:1-105](file://packages/browser-core/src/browser-hover-semantic.ts#L1-L105)

## 端到端操作链路示例

以下以“填写姓名并提交”为例，展示完整链路。它不是单一函数调用，而是多个模块协同的结果。

```mermaid
sequenceDiagram
    participant User as "调用方"
    participant Query as "BrowserQuerySupport"
    participant Map as "ElementMapManager"
    participant Tree as "buildSemanticPageTree"
    participant Ser as "serializeSemanticTreePage"
    participant Diag as "诊断与候选"
    participant Uniq as "UNIQUE_SELECTOR_SOURCE"

    User->>Query: "发起语义查询"
    Query->>Map: "获取或生成快照"
    Map->>Tree: "构建 SemanticPageTree"
    Tree-->>Map: "返回语义树"
    Query->>Ser: "序列化到 AgentSemanticTreePage"
    Ser-->>Query: "返回含 ref 的可读树"
    Query->>Query: "在语义树上查找目标"
    Query->>Diag: "目标选择器未命中"
    Diag->>Uniq: "计算唯一选择器"
    Uniq-->>Diag: "返回可校验选择器"
    Diag-->>Query: "返回诊断与候选"
    Query-->>User: "返回定位结果或恢复建议"
```

### 步骤说明

| 阶段 | 参与模块 | 产物 |
|---|---|---|
| 查询页面 | `browser-query.ts` | 快照、元素或语义树 |
| 构建语义节点 | `browser-semantic-tree.ts` | `SemanticPageTree` |
| 注册与对齐 | `browser-semantic-registry.ts` | 稳定 `CanonicalNode` |
| 序列化 | `browser-semantic-serializer.ts` | `AgentSemanticTreePage` |
| 生成选择器 | `browser-unique-selector.ts` | 唯一选择器 |
| 收集候选 | `browser-selector-candidates.ts` | 近似的可点击或可填写元素 |
| 解释失败 | `browser-selector-diagnostics.ts` | 选择失败原因 |
| 定位元素 | `element-map-manager.ts` | 当前快照的 `ref` 映射 |
| 处理输入漂移 | `browser-ref-rebind.ts` | 回填后的 `backendNodeId` |
| 执行操作 | `browser-query.ts` 及上游动作层 | 成功结果或恢复指导 |

**图表来源**
- [browser-query.ts:1-810](file://packages/browser-core/src/browser-query.ts#L1-L810)
- [browser-semantic-tree.ts:190-443](file://packages/browser-core/src/browser-semantic-tree.ts#L190-L443)
- [browser-semantic-serializer.ts:37-161](file://packages/browser-core/src/browser-semantic-serializer.ts#L37-L161)
- [browser-selector-candidates.ts:1-200](file://packages/browser-core/src/browser-selector-candidates.ts#L1-L200)
- [browser-unique-selector.ts:1-70](file://packages/browser-core/src/browser-unique-selector.ts#L1-L70)
- [browser-selector-diagnostics.ts:1-252](file://packages/browser-core/src/browser-selector-diagnostics.ts#L1-L252)
- [element-map-manager.ts:200-590](file://packages/browser-core/src/element-map-manager.ts#L200-L590)
- [browser-ref-rebind.ts:1-233](file://packages/browser-core/src/browser-ref-rebind.ts#L1-L233)

## 常见问题与修复方案

### 选择器漂移

页面局部刷新会使 DOM 顺序、class、文案甚至标签发生变化。此时静态选择器容易失败。

**推荐处理顺序：**

1. 使用语义树定位，而不是直接拼写 DOM class。
2. 通过 `allowedRefs` 配合 `SemanticTargetRef` 锁定上次 inspect 得到的稳定引用。
3. 让 `UNIQUE_SELECTOR_SOURCE` 生成能唯一匹配的目标选择器。
4. 若失败，启用 `diagnoseSelectorMiss` 拿到 tail、控制数量和候选元素。
5. 对输入框启用 `findReplacementNode` 的位置与身份回填。

### 动态 ID

`#` 选择器只有在 ID 符合标识符格式且仍稳定时才优先返回。如果页面每次刷新都生成随机 ID，应改为依赖 `data-testid`、`aria-label`、`name` 或 `role`。

当这些属性在不同元素间重复时，系统会用 `nth-of-type` 与父级锚点拼接路径。若仍然不唯一，最好为控件添加唯一测试标识。

### Shadow DOM

语义树在构建 DOM 树时同步遍历 `shadowRoots`，因此 Shadow DOM 内的可交互节点仍可形成语义子树。选择器生成仅在 `element.getRootNode().querySelectorAll` 下匹配，Shadow Root 与普通文档分开搜索。因此：

1. 不要假设一个普通选择器能穿透所有 Shadow DOM。
2. 让界面暴露 `role`、`aria-label` 或测试标识，减少对 Shadow DOM 内部结构的依赖。
3. 若查询不到结果，优先使用诊断中的候选元素 ref，而不是自己猜测影子节点路径。

### React ref 或框架重新渲染

React、Vue 或其他框架可能把原来 DOM 节点替换成全新节点，即使文案和 class 完全一致，旧 ref 也会失效。

**处理策略：**

1. 在填写或粘贴时调用 `findReplacementNode`。
2. 要求控件保留稳定的 identity 属性，尤其是 `id` 或 `data-testid`。
3. 若只能依赖 `name` 或 `aria-label`，必须保证全局唯一。
4. 若命中多个候选且不能确定，不应静默替换，应报告 `STALE_ELEMENT_REF` 并提供新 inspect 建议。
5. 不要在多次 action 之间长期复用同一 ref；应在每次操作前重新建立快照上下文。

### 输入写入落到其他字段

当页面把多个可编辑字段重叠绘制，或在 focus 时切换到另一个输入框时，`diagnoseUnfocusedInput` 可指出：

- 真正接收输入的中心字段。
- 焦点移动到哪个字段。

恢复建议会根据 `fill` 与 `type` 的区别决定是先读取字段文本、直接重试，还是改用新的 ref。

**本节来源**
- [browser-selector-diagnostics.ts:1-252](file://packages/browser-core/src/browser-selector-diagnostics.ts#L1-L252)
- [browser-selector-candidates.ts:1-200](file://packages/browser-core/src/browser-selector-candidates.ts#L1-L200)
- [browser-unique-selector.ts:1-70](file://packages/browser-core/src/browser-unique-selector.ts#L1-L70)
- [browser-input-diagnosis.ts:1-160](file://packages/browser-core/src/browser-input-diagnosis.ts#L1-L160)
- [browser-ref-rebind.ts:1-233](file://packages/browser-core/src/browser-ref-rebind.ts#L1-L233)
- [browser-ref-selector.ts:1-54](file://packages/browser-core/src/browser-ref-selector.ts#L1-L54)

## 性能与维护建议

| 关注点 | 建议 |
|---|---|
| 语义树大小 | 依赖 `maxNodes`、`maxBytes` 和 `SEMANTIC_TREE_MAX_LEVELS`，不要让长表格或深层导航成为唯一内容 |
| 选择器诊断 | 它是 best-effort 能力，失败时应继续走候选和回退，不要把诊断结果当成确定性定位 |
| 选择器语言 | 优先稳定的 `data-testid`、`aria-label`、`name`；避免工具类、动态 class 和深层 DOM 路径 |
| 元素快照缓存 | 合理设置 `maxCacheSize`，使用 `needsUpdate` 避免无变化时的全量扫描 |
| 不透明 ref | 只在单次快照生命周期内解析；切换 URL 或快照后必须重建 |
| 大表格读取 | 使用 `query kind: rows`，它限定行数、字段数、单元格长度和 spill 文件大小，避免 CDP 传输巨大 HTML |
| 重复失败 | 利用 `consecutiveMisses` 和 `selectorNotFound` 提示，降低模型重复盲目猜测的概率 |
| Shadow DOM | 通过可访问层或测试标识暴露语义，而不是强依赖 Shadow DOM 层级 |

`rowsExpression` 提供了对行式数据的受控读取方式。它限制了默认 100 行、最大 200 行、单格最多 1,000 字符、最多 50 个字段，溢出后可 spilled 到临时目录。表单中的凭据输入会被标记为屏蔽值，非 `liveFormState` 下的 data URL 也会转为占位说明。

**本节来源**
- [browser-semantic-serializer.ts:1-161](file://packages/browser-core/src/browser-semantic-serializer.ts#L1-L161)
- [browser-query-rows.ts:1-371](file://packages/browser-core/src/browser-query-rows.ts#L1-L371)
- [element-map-manager.ts:200-590](file://packages/browser-core/src/element-map-manager.ts#L200-L590)

## 结论

这套机制的价值在于把“DOM 结构”“可访问性”“布局快照”和“可交互元素”统一到一份可追踪的稳定结构中。语义树负责让机器理解页面意图；序列化器负责把昂贵信息压缩成人和模型都能消费的形式；选择器链路负责在目标改变后尽可能恢复正确定位；输入诊断与 ref 回填负责处理常见的动态渲染问题。

面对现代前端的高动态性，最佳实践不是编写更长的 CSS 路径，而是：

1. 给可交互元素提供稳定语义标识。
2. 使用语义树进行意图检索。
3. 用选择器作为辅助定位手段。
4. 在输入操作中使用 ref 回填与聚焦诊断。
5. 在失败时优先查看诊断和候选元素，再进行下一轮操作。