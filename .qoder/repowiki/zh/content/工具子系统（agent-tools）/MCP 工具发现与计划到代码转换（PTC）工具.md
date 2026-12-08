# MCP 工具发现与计划到代码转换（PTC）工具

<cite>
**本文档引用的文件**   
- [mcp-disclosure.ts](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts)
- [catalog.ts](file://packages/agent-tools/src/mcp-disclosure/catalog.ts)
- [tool-search.ts](file://packages/agent-tools/src/mcp-disclosure/tool-search.ts)
- [bounded-tool-search.ts](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts)
- [search-index.ts](file://packages/agent-tools/src/mcp-disclosure/search-index.ts)
- [turn-wiring.ts](file://packages/agent-tools/src/mcp-disclosure/turn-wiring.ts)
- [turn-facts.ts](file://packages/agent-tools/src/mcp-disclosure/turn-facts.ts)
- [session-state.ts](file://packages/agent-tools/src/mcp-disclosure/session-state.ts)
- [window.ts](file://packages/agent-tools/src/mcp-disclosure/window.ts)
- [window-notice.ts](file://packages/agent-tools/src/mcp-disclosure/window-notice.ts)
- [plan.ts](file://packages/agent-tools/src/mcp-disclosure/plan.ts)
- [compaction-summary.ts](file://packages/agent-tools/src/mcp-disclosure/compaction-summary.ts)
- [tokenize.ts](file://packages/agent-tools/src/mcp-disclosure/tokenize.ts)
- [request-context.ts](file://packages/agent-tools/src/mcp-disclosure/request-context.ts)
- [loading.ts](file://packages/agent-tools/src/mcp-disclosure/loading.ts)
- [options.ts](file://packages/agent-tools/src/mcp-disclosure/options.ts)
- [mcp-invoke.ts](file://packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts)
- [hint.ts](file://packages/agent-tools/src/mcp-disclosure/hint.ts)
- [types.ts](file://packages/agent-tools/src/mcp-disclosure/types.ts)
- [mcp-v1.schema.json](file://schemas/plugins/mcp-v1.schema.json)
- [ptc/index.ts](file://packages/agent-tools/src/ptc/index.ts)
- [ptc-script/index.ts](file://packages/agent-tools/src/ptc-script/index.ts)
- [local-mavis-ptc.ts](file://packages/agent-tools/src/desktop/local-mavis-ptc.ts)
- [saved-ptc-scripts.ts](file://packages/agent-tools/src/desktop/saved-ptc-scripts.ts)
- [ptc-script-catalog.ts](file://packages/agent-tools/src/desktop/ptc-script-catalog.ts)
- [ptc-script-roots.ts](file://packages/agent-tools/src/desktop/ptc-script-roots.ts)
- [ptc-script-save.ts](file://packages/agent-tools/src/desktop/ptc-script-save.ts)
- [ptc-script-text.ts](file://packages/agent-tools/src/desktop/ptc-script-text.ts)
- [ptc-result-projection.ts](file://packages/agent-tools/src/desktop/ptc-result-projection.ts)
- [subagent-roles.ts](file://packages/agent-tools/src/desktop/subagent-roles.ts)
- [managed-routing.ts](file://packages/agent-tools/src/desktop/managed-routing.ts)
- [validation.ts](file://packages/local-runtime-v2/src/service/agent/domain/validation.ts)
</cite>

## 目录

1. 引言
2. 项目结构
3. MCP 工具发现总览
4. MCP 工具声明与启用配置
5. 核心组件解析
6. 架构与调用流程
7. 依赖关系分析
8. 性能与搜索优化
9. 故障排查
10. 结论

## 引言

MCP（Model Context Protocol）是 MiniMax 外部服务与 Agent 之间的标准化工具桥接协议。本仓库中，`packages/agent-tools/src/mcp-disclosure/` 实现了一整套“服务端工具发现 → 索引与模糊匹配 → 按需延迟暴露 → 安全执行”的工具链路；而 `packages/agent-tools/src/ptc/`、`packages/agent-tools/src/ptc-script/` 以及 desktop 侧相关模块实现了程序化工具调用（Programmatic Tool Calling, PTC）下的脚本保存、目录浏览与结果投影能力。

本文的目标是：

- 说明 MCP 入口如何枚举服务端工具并构建可检索的索引。
- 解释 `tool_search` 的 BM25 文本索引、正则过滤与有界分页检索。
- 说明工具在 turn 生命周期中的窗口化冻结、可用性通知和会话状态维护。
- 给出 `schemas/plugins/mcp-v1.schema.json` 的配置方式与环境变量调试手段。
- 说明 PTC 模式下“计划到代码转换”的职责划分与脚本边界。
- 讨论 MCP 发现的延迟、大量工具的性能取舍，以及 PTC 脚本的安全执行边界。

[无具体文件引用]

## 项目结构

从文档目标出发，涉及的核心模块可分为两大板块：

| 板块 | 路径 | 职责 |
|---|---|---|
| MCP 工具发现 | `packages/agent-tools/src/mcp-disclosure/` | 枚举、索引、搜索、计划、注册、执行、窗口化、会话状态、上下文注入 |
| 计划到代码转换 | `packages/agent-tools/src/ptc/`、`packages/agent-tools/src/ptc-script/`、desktop 下多个子模块 | 生成 PTC 工具集、维护脚本目录、保存脚本、投影执行结果并与角色校验协作 |

```mermaid
graph TB
    subgraph "MCP 工具发现"
        Entry["mcp-disclosure 统一导出"]
        Index["search-index<br/>BM25 文本索引"]
        Search["tool-search<br/>bounded-tool-search"]
        Catalog["catalog<br/>延迟工具清单"]
        Plan["plan"]
        Invoke["mcp-invoke"]
        Window["window / window-notice"]
        Session["session-state"]
        TurnWiring["turn-wiring"]
        Facts["turn-facts"]
        Context["request-context"]
        Options["options"]
    end

    subgraph "PTC"
        PtcIndex["ptc/index"]
        PtcScriptIndex["ptc-script/index"]
        LocalMavis["local-mavis-ptc"]
        ScriptCatalog["ptc-script-catalog"]
        ScriptRoots["ptc-script-roots"]
        ScriptSave["ptc-script-save"]
        ScriptText["ptc-script-text"]
        Projection["ptc-result-projection"]
    end

    Entry --> Index
    Entry --> Search
    Entry --> Catalog
    Entry --> Plan
    Entry --> Invoke
    Entry --> Window
    Entry --> Session
    Entry --> TurnWiring
    Entry --> Facts
    Entry --> Context
    Entry --> Options

    PtcIndex --> LocalMavis
    PtcIndex --> Projection
    PtcScriptIndex --> ScriptRoots
    ScriptCatalog --> ScriptRoots
    ScriptCatalog --> ScriptText
    ScriptSave --> ScriptText
    ScriptSave --> Projection
```

**图表来源**

- [mcp-disclosure.ts:1-69](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts#L1-L69)
- [ptc/index.ts:1-34](file://packages/agent-tools/src/ptc/index.ts#L1-L34)
- [ptc-script/index.ts:1-7](file://packages/agent-tools/src/ptc-script/index.ts#L1-L7)

### mcp-disclosure 包内模块职责

| 文件 | 职责要点 |
|---|---|
| `mcp-disclosure.ts` | 对外统一 `export *`，屏蔽内部实现，保持公共契约稳定 |
| `types.ts` | 定义 `McpToolEntry`、`McpDisclosureOptions`、`McpDisclosurePlan`、`McpToolSearchObservation` 等契约 |
| `search-index.ts` | BM25 文本索引、签名计算、名称增强、`TextSearchIndex` 抽象 |
| `tokenize.ts` | 支持中文单字、中英混合标识符的分词 |
| `tool-search.ts` | 描述文案、top_k 解析与基础 `tool_search` 工具创建 |
| `bounded-tool-search.ts` | 带参数校验、分页、选择匹配、字节预算限制的 `tool_search` 实现 |
| `catalog.ts` | 按 server/namespace/builtin 分组生成延迟工具清单并做 token 预算控制 |
| `plan.ts` | 根据选项与模型上下文自动决策 inline 或 deferred |
| `loading.ts` | 合并 `mcp_invoke`、`tool_search`，构建最终 loading catalog |
| `window.ts` | 前缀窗口的冻结声明、差异（deviation）计算与 `ToolAvailabilityNotice` |
| `window-notice.ts` | 通知时机、最新通知判定与请求消息抽取 |
| `session-state.ts` | 进程级 LRU 会话状态、未发送窗口、已告知偏差、跨压缩携带 |
| `turn-wiring.ts` | 把 tool search 事实写入 turn，并在 settle 时提交窗口 |
| `turn-facts.ts` | 通过 `symbol` 附加在 `tool_search` 上的一 turn 事实载体 |
| `request-context.ts` | 在每个 provider 请求后追加目录、携带定义与可用性通知 |
| `compaction-summary.ts` | 在 history 中定位 compaction summary，并生成唯一 key |
| `mcp-invoke.ts` | 延迟工具路由、`tool_ref` 授权校验、参数快照与 JSON 输入限制 |
| `hint.ts` | 非目录模式下的通用提示块 |
| `options.ts` | 环境变量优先级、默认值与模型白名单解析 |

**章节来源**

- [mcp-disclosure.ts:1-69](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts#L1-L69)
- [types.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/types.ts#L1-L200)

## MCP 工具发现总览

MCP 工具链的路径可以概括为以下阶段：

1. **声明与服务端枚举**：由插件 schema 声明 `mcpServers`，host 负责连接服务端并收集 `tools` 列表。
2. **构建索引**：将候选条目转换成 `McpToolEntry`，用 `buildOrReuseIndex` 生成稳定的 BM25 索引。
3. **制定披露计划**：`planMcpDisclosure` 依据模型上下文、阈值、最小延迟数量、目录开关与已有窗口决定哪些工具 inline，哪些 deferred。
4. **构建加载目录**：`buildToolLoadingCatalog` 整合已有的 `mcp_invoke`、`tool_search`，注入事实、注册表与搜索工具。
5. **Turn 级接入**：`toolSearchTurnWiring` 将窗口、诊断、记录观察交给 turn runner；`turn-facts.ts` 让事实随 tool 对象传播。
6. **请求级注入**：`request-context.ts` 在每个 provider 请求里插入目录、携带定义与通知，并确认上一条通知。
7. **用户搜索与调用**：`tool_search` 返回 definition，`mcp_invoke` 以 `tool_name` 或 `tool_ref` 执行真实实现。

```mermaid
flowchart TD
    Declare["插件配置<br/>mcpServers"] --> Enum["服务端工具枚举"]
    Enum --> Entries["McpToolEntry[]"]
    Entries --> BuildIndex["buildOrReuseIndex<br/>BM25 索引"]
    BuildIndex --> Plan["planMcpDisclosure"]
    Plan --> Decide{"inline 还是 deferred"}
    Decide -->|inline| InlineTools["加入当前工具列表"]
    Decide -->|deferred| Registry["deferredRegistry + index"]
    Registry --> Loading["buildToolLoadingCatalog"]
    InlineTools --> Loading
    Loading --> SearchTool["createBoundedToolSearchTool"]
    Loading --> InvokeTool["createMcpInvokeTool"]
    Loading --> TurnFacts["attachToolSearchTurnFacts"]
    TurnFacts --> TurnWiring["toolSearchTurnWiring"]
    TurnWiring --> RequestContext["createToolSearchContextHook"]
    RequestContext --> Provider["provider 请求"]
    Provider --> ModelSearch["模型调用 tool_search"]
    ModelSearch --> ModelInvoke["模型调用 mcp_invoke"]
```

**图表来源**

- [loading.ts:1-124](file://packages/agent-tools/src/mcp-disclosure/loading.ts#L1-L124)
- [turn-wiring.ts:1-217](file://packages/agent-tools/src/mcp-disclosure/turn-wiring.ts#L1-L217)
- [request-context.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/request-context.ts#L1-L200)
- [mcp-invoke.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts#L1-L200)

## MCP 工具声明与启用配置

### 插件 schema 结构

`schemas/plugins/mcp-v1.schema.json` 定义了 MCP v1 插件声明的基本规则：

| 顶层字段 | 类型 | 含义 |
|---|---|---|
| `schemaVersion` | `const 1` | 固定为 1 |
| `mcpServers` | object | 必须以字母开头的小驼峰或服务名形式命名，最多 80 字符 |
| `$id` | `urn:minimax:plugin:mcp:v1` | 用于 schema 引用 |

每个 `mcpServers` 项可以是 `type: "stdio"` 本地命令，也可以是 `type: "streamable-http"` 或 `"sse"` 远程服务。两类 server 都支持 `command`/`args`/`env`、`url`/`headers`、`description`、`timeout`，以及可选的 `tools` 列表。`tools` 至少需要 `name`，且支持 `description` 与 `inputSchema`。

其中 `tools` 使用 `uniqueItems`，重复条目会被 schema 层拒绝。server 名前缀的正则要求只包含小写字母、数字、点、横线，且不能有尾随空白。

### 启用方式

启用 MCP 工具链通常由 host 读取插件声明后驱动；与运行时行为直接相关的选项集中在 `resolveMcpDisclosureOptions` 中。这些选项既可从配置对象传入，也可被 `MAVIS_MCP_TOOL_SEARCH_*` 环境变量覆盖。

| 环境变量 | 对应选项 | 默认值或取值方向 |
|---|---|---|
| `MAVIS_MCP_TOOL_SEARCH_ENABLED` | `enabled` | 默认开启 |
| `MAVIS_MCP_TOOL_SEARCH_THRESHOLD_PCT` | `thresholdPct` | 0.15 |
| `MAVIS_MCP_TOOL_SEARCH_MIN_DEFER_COUNT` | `minDeferCount` | 1 |
| `MAVIS_MCP_TOOL_SEARCH_TOP_K_DEFAULT` | `topKDefault` | 5 |
| `MAVIS_MCP_TOOL_SEARCH_TOP_K_MAX` | `topKMax` | 20 |
| `MAVIS_MCP_TOOL_SEARCH_SYSTEM_HINT` | `systemHint` | 打开 |
| `MAVIS_MCP_TOOL_SEARCH_MAX_SCHEMA_TEXT_LEN` | `maxSchemaTextLen` | 4096 |
| `MAVIS_MCP_TOOL_SEARCH_CATALOG` | `catalog` | 默认开启 |
| `MAVIS_MCP_TOOL_SEARCH_EXACT_SELECT` | `exactSelect` | 关闭 |
| `MAVIS_MCP_TOOL_SEARCH_DIRECT_CALL` | `directCall` | 关闭 |
| `MAVIS_MCP_TOOL_SEARCH_CARRY_ACROSS_COMPACTION` | `carryAcrossCompaction` | 关闭 |
| `MAVIS_MCP_TOOL_SEARCH_WHITELIST` | `modelWhitelist` | 未配置时为 `["*"]` |
| `MAVIS_MCP_TOOL_SEARCH_DEFER_BUDGET_TOKENS` | `deferBudgetTokens` | 仅在未配置 ratio 时回退到约 27500 |
| `MAVIS_MCP_TOOL_SEARCH_CATALOG_BUDGET_TOKENS` | `catalogBudgetTokens` | 仅当非负数时生效 |

对于非 PTC turn，`deferBudgetTokens` 有一个基于实验回退的默认值：大约 27500 估计 token 的池更适合 30k–44k 规模的工具集合，同时被 `thresholdPct × contextWindow` 上限约束。如果显式设置 `thresholdPct`，则不再使用这个默认 budget。

```mermaid
flowchart TD
    Raw["McpToolSearchSettings"] --> Env["MAVIS_MCP_TOOL_SEARCH_*"]
    Env --> Parse["布尔、数字、字符串数组解析"]
    Raw --> Override["覆盖 raw 中的字段"]
    Parse --> Resolve["resolveMcpDisclosureOptions"]
    Override --> Resolve
    Resolve --> Effective["McpDisclosureOptions"]
    Effective --> Plan["planMcpDisclosure"]
    Effective --> Catalog["renderDeferredToolCatalog"]
    Effective --> Bounded["createBoundedToolSearchTool"]
```

**图表来源**

- [options.ts:1-152](file://packages/agent-tools/src/mcp-disclosure/options.ts#L1-L152)

### 调试建议

- 如果搜索不到任何 MCP 工具，先确认 `mcpServers` 的 `type`、`command` 或 `url` 能通过 schema 校验，再检查服务是否可连接。
- 如果搜索结果是空的，检查 `topKMax`、`query`/`regex`/`namespace` 三者是否至少提供一个，并注意只有全部为空时才返回 no-filter 错误。
- 如果模型反复报错 `not found` 或提示名称不合法，优先使用上一轮 `tool_search` 返回的确切 `name`，因为 `tool_search` 的结果比延迟清单更贴近当前 turn。
- 如果希望模型可以直接按真实名字调用工具而不是走 `mcp_invoke`，可以在开启 `exactSelect` 的同时尝试开启 `directCall`，但注意它对 PTC turn 的行为与非 PTC turn 不同。
- 如果要观察一次搜索实际返回了哪些工具名，可在 `onToolSearch` 回调中读取 `McpToolSearchObservation.returnedNames`，不要依赖日志输出替代观测。

**章节来源**

- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [options.ts:1-152](file://packages/agent-tools/src/mcp-disclosure/options.ts#L1-L152)
- [types.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/types.ts#L1-L200)

## 核心组件解析

### 入口与类型契约

`mcp-disclosure.ts` 并不承载业务逻辑，而是把 `types.ts`、`tokenize.ts`、`search-index.ts`、`plan.ts`、`tool-search.ts`、`bounded-tool-search.ts`、`mcp-invoke.ts`、`hint.ts`、`catalog.ts`、`loading.ts`、`turn-facts.ts`、`turn-wiring.ts`、`session-state.ts`、`window.ts`、`request-context.ts`、`compaction-summary.ts` 和 `options.ts` 一起暴露给上层 host。这样，新增模块只在单一入口集中可见变更，其他包仍然依赖稳定的 `export`。

`types.ts` 是这一组模块的类型中枢：

- `McpToolEntry` 把 `RuntimeTool`、`source` 和可选的 `serverName` 绑定在一起。
- `McpDisclosureOptions` 决定是否启用、如何自动延迟、目录大小、top_k、名称直调、跨压缩携带等行为。
- `McpDisclosurePlan` 是一个联合类型：`deferred: false` 表示没有延迟工具，`deferred: true` 才携带 `deferredRegistry`、`index`、`stats`、`deferredEntries` 以及可选的窗口与可用性通知。
- `McpToolIndex` 契约规定了 `search`、`lookup`、`withPrefix`、`names`、`size`、`signature`、`namespaces`。
- `McpToolSearchObservation` 只保留模式、返回名、总数与未找到计数，不会暴露模型的搜索参数。

**章节来源**

- [mcp-disclosure.ts:1-69](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts#L1-L69)
- [types.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/types.ts#L1-L200)

### 分词与文本索引

`tokenize.ts` 处理三类片段：

1. 纯中文区块按字符和相邻双字符拆出分词，以便“历史→史→历”这类短串参与匹配。
2. 英文部分先把驼峰、大写缩略、数字交界处拆开。
3. 所有英文分词统一转小写，保证搜索语义稳定。

`search-index.ts` 在此基础上构建 BM25 索引：

- `flattenSchema` 递归取出 schema 的描述、enum、required 和属性名，截断到 `maxSchemaTextLen`。
- `computeIndexSignature` 对 `name:namespace:fnv1a(schema):fnv1a(description)` 元组排序后拼接哈希。它刻意不依赖截断长度，所以同一批候选即使不同截断也可以命中同一个签名缓存。
- `buildTextSearchIndex` 维护 term frequency、倒排文档频率、平均文档长度、精确名称集合和 name token set。
- `search` 先按 namespace 硬过滤，再用正则硬过滤，最后用 BM25 打分。若 query 产生零结果但有 regex 或 namespace 过滤器，返回池内的扁平结果以保证筛选语义不是“静默无结果”。
- 名称提升使用 IDF 归一后的 boost：独占名称获得完整 boost，常见动词类 token 的权重更低，避免“get/show/history”这类泛词压过具体 description 匹配。

```mermaid
flowchart LR
    Text["原始文本"] --> RunRe["匹配运行段"]
    RunRe --> HanCheck{"是否含中文？"}
    HanCheck -->|是| CharTokens["拆单字与二字词"]
    HanCheck -->|否| SplitId["拆标识符"]
    SplitId --> Lower["转小写"]
    CharTokens --> Out["统一分词序列"]
    Lower --> Out
    Out --> Index["TF + DF + 平均长度"]
    Index --> Query["namespace → regex → BM25"]
    Query --> Rank["score > 0 或过滤池"]
```

**图表来源**

- [tokenize.ts:1-26](file://packages/agent-tools/src/mcp-disclosure/tokenize.ts#L1-L26)
- [search-index.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/search-index.ts#L1-L200)

**章节来源**

- [tokenize.ts:1-26](file://packages/agent-tools/src/mcp-disclosure/tokenize.ts#L1-L26)
- [search-index.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/search-index.ts#L1-L200)

### tool_search：基础描述与有界实现

`tool-search.ts` 主要承担两件事：

1. 描述模板生成：PTC turn 要说明如何在 `run_code` 中调用工具；普通 turn 要说明通过 `mcp_invoke` 调用；开启 namespace 时要列出可用 namespace。
2. `resolveToolSearchTopK`：仅传 `namespace` 时走 max 分支，其它情况使用 `top_k ?? default`，并钳制到 `[1, max]`。

`bounded-tool-search.ts` 是生产可用的实现，额外做了：

- `query` 最大 512 字符、`regex` 最大 256 字符、`namespace` 最大 128 字符。
- `top_k` 必须是整数，范围经 `topKMax` 钳制到 1–20。
- `offset` 必须是非负整数。
- `namespace` 单独查询时视为整个 group 的展开，默认到 `maxResults`。
- 三种解析路径：`select:` 精确名称、`mcp__<server>` 服务器列表、关键词路径。
- `TOOL_SEARCH_MAX_RESULT_BYTES` 作为单次结果预算，超过单个工具定义预算的内容标记为 oversized，而不是无限返回。

```mermaid
flowchart TD
    Input["query / regex / namespace / top_k / offset"] --> Validate["长度、类型、区间、正则合法性"]
    Validate --> Valid{"全部合法？"}
    Valid -->|否| Error["返回 isError 工具结果"]
    Valid -->|是| NamespaceFilter{"是否传 namespace？"}
    NamespaceFilter -->|是| KeywordOnly["keywordMatches 并以 namespace 过滤"]
    NamespaceFilter -->|否| Exact{"是否 exact select？"}
    Exact -->|是| ExactResolve["select:name[,name...]"]
    Exact -->|否| NameResolve{"是否有 mcp__ 名称？"}
    NameResolve -->|是| ServerList["列出一台 server 的工具"]
    NameResolve -->|否| Keyword["BM25 keyword 搜索"]
    KeywordOnly --> Page["按 pageSize 和 offset 分页"]
    ExactResolve --> Page
    ServerList --> Page
    Keyword --> Page
    Page --> Budget["字节预算与 total/count"]
    Budget --> Result["search hits 与 observation"]
```

**图表来源**

- [tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/tool-search.ts#L1-L200)
- [bounded-tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts#L1-L200)

**章节来源**

- [tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/tool-search.ts#L1-L200)
- [bounded-tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts#L1-L200)

### 延迟工具目录与 token 预算

`catalog.ts` 把索引项划分为三组：

1. builtin 剩余工具。
2. builtin namespace。
3. provider server。

分组排序时 builtin 优先，其次 namespace，最后是 external server。每组的 header 行一定输出，该组的工具行要么全加，要么整组跳过；这避免了目录中出现看似只有少数工具的 server，误导模型选择空目录后再失败。

当某个 namespace 绑定 Skill 时，它不占独立分组；所有绑定 Skill 的 namespace 共用一段 section，因为真正需要的定义由 Skill 加载结果提供，提前列举只会重复占用第三方 MCP 行的配额。

`DEFAULT_CATALOG_BUDGET_TOKENS` 默认 2000，`budgetedGroups` 与 `unavailableLines` 都用 `estimateTokens` 累计剩余空间，超出的名称会汇总为“更多工具（名称省略）”，而不是突然截断在某个名字中间。

**章节来源**

- [catalog.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/catalog.ts#L1-L200)

### 自动披露计划

`plan.ts` 对外暴露 `planMcpDisclosure` 和 `modelInWhitelist`。其输入包括候选条目、可选模型身份、`McpDisclosureOptions`、历史延迟工具集合、inline 白名单、窗口信息与是否在 PTC turn。

返回值中的 `McpDisclosurePlan` 是关键判断面：

- `deferred: false` 时，只有 `inlineTools`、可选的 `autoDecision`、`thresholdTokens` 及窗口信息。
- `deferred: true` 时，还持有 `deferredRegistry`、`index`、`stats`、`deferredEntries`、系统提示块、可选窗口和可用性通知。

`modelInWhitelist` 用于向诊断报告标记某模型是否属于白名单，不影响功能，只帮助运维定位“某个模型没有用到延迟机制”。

**章节来源**

- [mcp-disclosure.ts:1-69](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts#L1-L69)
- [types.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/types.ts#L1-L200)

### Tool Search 工具接入 turn 的生命周期

`turn-wiring.ts` 的输出是 `mergeInput` 与 `settle`：

- `mergeInput.window` 取的是 `toolSearchWindowOf(sessionId)`，供本次 catalog build 读窗口。
- `mergeInput.onToolSearch` 在 `carryAcrossCompaction` 打开时记录 `returnedNames`，并把每次成功搜索发到 `emitDiagnostic` 与 logger。
- `settle` 在 turn 完成时提交窗口；如果本次 turn 的计划没有开启 window 功能，就不冻结新窗口。它还构造 `mcp.tools_deferred` diagnostic，包含 deferred 标志、白名单标志、模型名称与统计。
- `logWindowEvents` 记录 reset、availability notice 的工具名与状态变化；工具参数从不进入日志。
- `logToolsDeferred` 打印自动决策模式、目录开关、exact_select、direct_call、defer budget、threshold、carryAcrossCompaction 和 catalog 状态。

`turn-facts.ts` 用 `Symbol` 把 `ToolSearchTurnFacts` 附着在 `tool_search` 上。`readToolSearchTurnFacts` 只在装配完成后的 tools 列表中查找 `tool_search`，其余 runtime 不必感知 `symbols`。

**章节来源**

- [turn-wiring.ts:1-217](file://packages/agent-tools/src/mcp-disclosure/turn-wiring.ts#L1-L217)
- [turn-facts.ts:1-61](file://packages/agent-tools/src/mcp-disclosure/turn-facts.ts#L1-L61)

### 窗口与可用性通知

`window.ts` 定义了前缀窗口 `ToolSearchWindow`：

- `fingerprint` 来自 `toolSearchWindowFingerprint`，封装了 options、provider、id、ptc。由于 `estimateTokens` 是函数会掉出序列化结果，相同 fingerprint 不会因为估算函数改变而重置。
- `inlineOrder` 保存声明顺序，保证 prompt 前缀稳定。
- `inline` 和 `deferred` 分别冻结当时有效的 entry，并附带 `signature = JSON.stringify([description, schema, loading])`。
- 任一 inline 工具的 schema、description 或 loading 变化都会结束当前窗口，避免模型按旧 schema 组装参数。

`toolDefinitionSignature` 是判断“定义变了”的最小单位；一旦变化，已经告诉模型的参数定义就失效。

`window-notice.ts` 提供了三种基础设施：

- `sameDeviations` 比较 status 与 signature 两个维度。
- `noticeDue`：上次已知且不一致就需通知；上次未知但有 deviation 或曾经告知过，也需通知。
- `isNewestNotice`：只在请求的 user messages 范围内寻找 tag 的最新出现，并且这次请求中必须重新包含了完整的 notice 文本。
- `isAnsweredResponse`：error 或首次 token 之前的 aborted 都不能被视为有效响应。

**章节来源**

- [window.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/window.ts#L1-L200)
- [window-notice.ts:1-85](file://packages/agent-tools/src/mcp-disclosure/window-notice.ts#L1-L85)

### 会话级状态

`session-state.ts` 维护一份进程级 LRU 映射，`MAX_SESSIONS` 为 512。LRU 的实现方式是访问时删除再放回末尾。

`ToolSearchSessionState` 跟踪：

- `window`：已提交的窗口。
- `unsentWindow`：本次 turn 规划但尚未被回答确认的窗口。
- `told`：上一次 sent notice 所述的 deviation。
- `toldText`：最近一次 sent notice 的文本。
- `everTold`：只要历史上出现过一条有效 notice，就视为曾告知。
- `addedInWindow` / `changedInWindow`：本轮窗口新增与变化的工具。
- `pending` / `latestTurnCarriedNotice`：当前 turn 的用户 message 可能携带的未确认 notice。
- `historyChecked` / `lastSummaryKey`：上一次处理过的压缩摘要 key。
- `discovered` / `carried`：跨压缩保留的发现工具名。

`commitToolSearchWindow` 不会立即覆盖旧窗口，只有当 `unsentWindow` 不存在或窗口内容变化时才替换。`retirePendingNotice` 会把未确认的 pending notice 转为“曾经告知过但未知具体偏差”。

**章节来源**

- [session-state.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/session-state.ts#L1-L200)

### request-context：请求级注入

`request-context.ts` 在每次 provider 调用前执行三项工作：

1. **渲染目录**：若开启了 `catalog` 且有目录 entry，就渲染 `renderDeferredToolCatalog`。
2. **携带跨压缩定义**：当 `carryAcrossCompaction` 打开且存在 compaction summary 时，把 `state.carried` 中仍在目录或 deferred entries 中的定义重新渲染出来。文本按最后一次 summary key 缓存，避免同一次 turn 的多请求重复渲染。
3. **恢复未送达的通知**：如果最近一条 notice 不在请求中，就把 availability notice 补回去，直到 model 收到最新版本。

插入位置紧接 compaction summary 之后，并受 `canAppend` 容量保护。capacity 变化时会重新评估 dropped markers，从而避免 capacity 增大后仍保留之前“插不进去”的状态。

**章节来源**

- [request-context.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/request-context.ts#L1-L200)
- [compaction-summary.ts:1-27](file://packages/agent-tools/src/mcp-disclosure/compaction-summary.ts#L1-L27)

### mcp_invoke 的执行与安全边界

`mcp-invoke.ts` 是最接近“真实执行”的环节，它承担三层保护：

| 保护措施 | 实现要点 |
|---|---|
| 单一选择器 | 同时传 `tool_name` 与 `tool_ref` 无法绕过校验；`tool_ref` 必须由 host policy 授权 |
| Host-bound 授权 | `authorizeMcpInvokeReference` 消费 `pendingResolutions`，克隆参数并通过两次 schema mismatch 检查，然后把一次性的授权记录写入 input object |
| JSON 输入防御 | `arguments_json` 有字节、深度与节点数上限，`UNSAFE_JSON_KEYS` 拒绝原型链危险键，`repairRuntimeToolInput` 负责把 host 传递的对象修复回 `execute` 预期形态 |
| 撤销机制 | `revokeMcpInvokeReferenceAuthorization` 清理由执行通路未能到达时的挂起决议和授权记录 |

此外，`TOOL_SEARCH_MAX_RESULT_BYTES` 从 `bounded-tool-search.ts` 导入，使 invoke 路径能够沿用搜索结果预算理念；`MAX_ARGUMENTS_JSON_BYTES`、`MAX_ARGUMENTS_JSON_DEPTH`、`MAX_ARGUMENTS_JSON_NODES` 与 `MAX_RECEIVED_PREVIEW_LENGTH` 则是防止恶意参数膨胀的硬裁剪。

**章节来源**

- [mcp-invoke.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts#L1-L200)

### 加载目录与网关融合

`loading.ts` 暴露 `buildToolLoadingCatalog` 和向后兼容的 `applyToolLoading`。它的验证规则值得注意：

- 至多一个 `mcp_invoke` gateway；若已有但未登记 registry，抛错。
- `tool_search` 只能有一个，而且如果存在就必须已经有 managed `mcp_invoke`。
- 普通 inventory 中不能出现 `tool_search` 或 `mcp_invoke`。
- existing registry 的值被拉入最终 inventory。
- 非 PTC 且 `directCall` 打开时，call form 变成 `direct`；PTC turn 永远是 `ptc`；否则是 `mcp_invoke`。
- 如果 plan 是 `deferred: false` 且没有 alwaysExpose 也没有已有 gateway，就直接返回 inline 工具，不再创建 registry。

**章节来源**

- [loading.ts:1-124](file://packages/agent-tools/src/mcp-disclosure/loading.ts#L1-L124)

### 提示与窗口通知

`hint.ts` 的 `renderMcpToolSearchHintBlock` 适合在禁用目录模式时使用。它会列出 PTC turn 所需的 `run_code` 调用方式，并在提供 builtin 工具名时提醒“逐个搜索再调用”，而不是盲目猜测名称。

`catalog.ts` 的 `renderToolAvailabilityNotice` 把 added、unavailable、changed、availableAgain、reverted 整理成一个 `<tool-availability-update>` block。它明确区分“不可用 server 的全部工具”与“个别工具名”，并对未显示的名称输出 `N more tools (names omitted; they are unavailable too...)`。这样模型不会因为列表太长而认为未列出的工具可用。

**章节来源**

- [hint.ts:1-40](file://packages/agent-tools/src/mcp-disclosure/hint.ts#L1-L40)
- [catalog.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/catalog.ts#L1-L200)

## 架构与调用流程

下面两张图分别刻画“搜索—调用”的主流程和“通知—注入”的控制流。

### tool_search 与 mcp_invoke 主流程

```mermaid
sequenceDiagram
    participant Model as "模型"
    participant Turn as "Pi Turn Runner"
    participant Search as "bounded tool_search"
    participant Index as "BM25 index"
    participant Invoke as "mcp_invoke"
    participant Target as "真实工具 impl"

    Model->>Turn: 发起 tool_search
    Turn->>Search: execute(query, regex, namespace, top_k, offset)
    Search->>Index: search(namespace 过滤, regex 过滤, BM25)
    Index-->>Search: ranked hits
    Search-->>Turn: hits 与 McpToolSearchObservation
    Turn-->>Model: 工具定义页面

    Model->>Turn: mcp_invoke(tool_name / tool_ref, arguments)
    Turn->>Invoke: resolveTarget(input)
    Invoke->>Invoke: authorizedInputs 授权校验与 schema mismatch
    Invoke->>Target: impl.execute(ctx, arguments, signal, onUpdate)
    Target-->>Invoke: ToolResult
    Invoke-->>Model: 工具结果
```

**图表来源**

- [bounded-tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts#L1-L200)
- [mcp-invoke.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts#L1-L200)
- [search-index.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/search-index.ts#L1-L200)

### 通知与窗口提交流程

```mermaid
sequenceDiagram
    participant Build as "ToolLoadingCatalog 构建"
    participant Plan as "planMcpDisclosure"
    participant Window as "toolSearchWindowOf"
    participant State as "session-state.commitToolSearchWindow"
    participant Hook as "createToolSearchContextHook"
    participant Notice as "window-notice.isNewestNotice"

    Build->>Plan: plan(entries, model, options, window)
    Plan-->>Build: McpDisclosurePlan + window update
    Build->>Window: read current told / added / changed
    Build-->>State: commit(window, notice, nowMs, onEffective)
    Hook->>State: plannedToolSearchWindow / pendingToolSearchNotice
    Hook->>Notice: 判断 request 中最近 notice 是否为最新版
    alt notice 不在请求中
        Hook->>Hook: 再次插入 availabilityNotice
    end
    Hook-->>State: noteCompaction / confirm announcement
```

**图表来源**

- [loading.ts:1-124](file://packages/agent-tools/src/mcp-disclosure/loading.ts#L1-L124)
- [session-state.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/session-state.ts#L1-L200)
- [request-context.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/request-context.ts#L1-L200)
- [window-notice.ts:1-85](file://packages/agent-tools/src/mcp-disclosure/window-notice.ts#L1-L85)

## 依赖关系分析

MCP 模块呈明显的层级依赖：底层实现纯文本与结构数据，中层负责索引与窗口，顶层负责 turn 接入、宿主集成和执行路由。

```mermaid
graph LR
    Types["types.ts"]
    Tokenize["tokenize.ts"]
    SearchIndex["search-index.ts"]
    ToolSearch["tool-search.ts"]
    BoundedSearch["bounded-tool-search.ts"]
    Catalog["catalog.ts"]
    Plan["plan.ts"]
    Loading["loading.ts"]
    WindowNotice["window-notice.ts"]
    Window["window.ts"]
    SessionState["session-state.ts"]
    TurnFacts["turn-facts.ts"]
    TurnWiring["turn-wiring.ts"]
    RequestContext["request-context.ts"]
    Invoke["mcp-invoke.ts"]
    Hint["hint.ts"]
    Options["options.ts"]

    Tokenize --> SearchIndex
    Types --> SearchIndex
    Types --> BoundedSearch
    ToolSearch --> BoundedSearch
    SearchIndex --> Catalog
    SearchIndex --> BoundedSearch
    Catalog --> Window
    Window --> WindowNotice
    Window --> SessionState
    Planning["plan.js"] --> Loading
    Options --> Loading
    Loading --> TurnFacts
    LoadWithBounded["loading.ts 使用 createBoundedToolSearchTool"] --> BoundedSearch
    Loading --> Invoke
    TurnFacts --> RequestContext
    SessionState --> RequestContext
    WindowNotice --> RequestContext
    Window --> TurnWiring
    TurnWiring --> SessionState
    Plan --> TurnWiring
    BoundedSearch --> Invoke
    Hint --> RequestContext
```

**图表来源**

- [mcp-disclosure.ts:1-69](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts#L1-L69)
- [loading.ts:1-124](file://packages/agent-tools/src/mcp-disclosure/loading.ts#L1-L124)
- [request-context.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/request-context.ts#L1-L200)
- [turn-wiring.ts:1-217](file://packages/agent-tools/src/mcp-disclosure/turn-wiring.ts#L1-L217)

几个值得强调的耦合点：

1. **search-index 被 catalog、bounded-tool-search 与 loading 共同使用**，因此其 `search` 签名一旦改变会影响多处。
2. **bounded-tool-search 向 loading 返回的 observe 与 toplevel options 共同塑造 behavior**，二者必须在同一份 option pipeline 中合成。
3. **window 与 session-state 解耦**：window 计算不变量，session-state 负责进程级 LRU、pending 确认和 cross-compaction 携带；这样测试时可以替换 one 而不影响另一个。
4. **mcp-invoke 通过 WeakMap 与 symbol 持有 metadata**，避免把 registry 暴露进 JSON 或工具定义。
5. **turn-facts 借助 `tool_search` 的 Symbol 属性传播**，避免在整个 tools 数组上做 widening type change。

## 性能与搜索优化

### MCP 发现的延迟

MCP 工具的启动和网络连接不具备同步完成保证：stdio 服务可能启动失败、http/sse 端点可能超时、网络可能中断。系统采取的策略是：

- 允许工具处于 `deferred` 状态，把真实定义推迟到 `tool_search` 之后，降低初始 prompt 体积。
- 用 `deferBudgetTokens` 或 `thresholdPct × contextWindow` 控制延迟池大小，避免把所有 MCP 工具直接打入上下文。
- 对已在 turn 中被模型发现的工具，打开 `carryAcrossCompaction` 后可在其定义变更后继续通过携带定义恢复可调用性。
- 通过 `modelWhitelist` 与 `mcp.tools_deferred` diagnostic，区分“模型没有被授权使用延迟机制”的情况。

### 大量工具时的搜索性能

BM25 索引的时间复杂度大致为：

- 建索引：对候选条目做分词、倒排与 IDF 预处理，是一次性成本。
- 单次搜索：遍历 namespace 过滤后的文档集合，对每个文档计算 query token BM25 分数；随后按 score 和 name 排序，再切片 `topK`。
- 内存：每个文档保留 `raw`、`len`、`tf`、`nameTokens` 和 `exactNames`。对于大型 MCP 工具集合，建议提高 `maxSchemaTextLen` 前的截断程度，或使用 `computeIndexSignature` 复用索引实例。

优化建议：

| 场景 | 推荐做法 |
|---|---|
| 工具数量大但用户只关心某一组 | 使用 `namespace` 查询，减少 BM25 评分范围 |
| 只想定位某一 server 的可用工具 | 使用 `mcp__<server>`，让 bounded 搜索按服务器名展开 |
| 希望减少误召回 | 使用 `regex` 作为 hard filter，而不是只依赖 `query` |
| 搜索耗时过高 | 调低 `topKMax`，避免大规模排序 |
| 模型频繁重新搜索 | 启用 `exactSelect`，允许模型以 `select:<name>` 直接装载确知名称 |
| 结果仍过大 | 依靠 `TOOL_SEARCH_MAX_RESULT_BYTES` 与 `budgetTokens` 控制，不要让模型自行推测超长 schema |
| 结果不稳定 | 关注 `computeIndexSignature` 使用的 tuple，不要改变 `fnv1a` 依赖的稳定字段 |

### 目录预算

目录并非简单平铺所有 MCP 工具。它按 group 决定是否整体列出，并使用 estimated token 预算进行裁剪。对于超大插件生态，应优先考虑 `catalogBudgetTokens`，宁可只展示 server 名与 count，再让模型通过 `tool_search` 定位具体工具。

**章节来源**

- [options.ts:1-152](file://packages/agent-tools/src/mcp-disclosure/options.ts#L1-L152)
- [search-index.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/search-index.ts#L1-L200)
- [bounded-tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts#L1-L200)
- [catalog.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/catalog.ts#L1-L200)

## 故障排查

### tool_search 返回 no-filter 错误

当 `query`、`regex` 和 `namespace` 都为空或缺失时，实现返回 `Provide at least one of query or regex.` 或含 namespace 的版本。排查时应检查：

- 模型是否确实输出了 `query` 或 `regex`。
- PTC turn 的 tool_search 描述是否与 PTC off 版本保持 byte 一致。
- `namespaces` 是否随 turn 变化而改变了错误文案。

**章节来源**

- [tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/tool-search.ts#L1-L200)

### 搜索结果为空

可能出现的原因包括：

- query 过于宽泛，BM25 分数为零，但没有 regex 或 namespace 过滤。
- regex 语法非法，实现捕获异常并返回 `Invalid regex`。
- `top_k` 超出 1–`topKMax` 的范围。
- `query`/`regex`/`namespace` 超限。
- 搜索到的工具在当前 turn 内因窗口定义与 schema signature 不一致而被视为已变更。

排查路径：先用 `query` 返回较小 top_k 看匹配；再看 `regex` 是否真的命中；最后用 `namespace` 收敛 pool。

**章节来源**

- [bounded-tool-search.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/bounded-tool-search.ts#L1-L200)
- [search-index.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/search-index.ts#L1-L200)

### mcp_invoke 报 Host 未授权

如果 `tool_ref` 没有经过 host policy 管道，`mcp_invoke` 会拒绝执行。排查步骤：

1. 检查 `tool_ref` 是否来自已安装的 Plugin Skill。
2. 确认 host 在调用前先调用了 `resolveMcpInvokeTarget` 或等效解析。
3. 确认授权通过后 `authorizedInputs` 中有该 input object 的一次性记录。
4. 如果执行中途失败，`revokeMcpInvokeReferenceAuthorization` 应被调用以清理挂起状态。

**章节来源**

- [mcp-invoke.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts#L1-L200)

### 目录或 availability notice 未更新

常见问题包括：

- `told` 是 `undefined`，表示上一次 notice 可能已被重写或删除，于是 next turn 必须重发完整 deviation。
- `isNewestNotice` 要求最新的 tag 出现在 user messages 范围内，assistant 消息之后的副本才算作新版本。
- 请求中的 notice 是复制体，只有确认过的 notice 才能终结 `pending`。
- 如果窗口没有 `gateways`，且没有任何需要 defer 的工具，`request-context` 的 hook 也可能不插入任何 marker。

**章节来源**

- [window-notice.ts:1-85](file://packages/agent-tools/src/mcp-disclosure/window-notice.ts#L1-L85)
- [session-state.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/session-state.ts#L1-L200)
- [request-context.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/request-context.ts#L1-L200)

### 日志与诊断字段不含敏感信息

实现刻意只记录以下维度：

- `sessionId`、`deferred`、`whitelisted`、`model`。
- 工具名、count、状态、tool ref 类别。
- 自动决策模式、catalog、exact_select、direct_call、defer budget、threshold、carryAcrossCompaction。
- 窗口 reset reason 与工具名列表。

不会记录搜索 query、工具 arguments、arguments_json 或 server env。如果需要更多信息，应使用 `onToolSearch.observation.returnedNames`、`total` 与 `notFoundCount`。

**章节来源**

- [turn-wiring.ts:1-217](file://packages/agent-tools/src/mcp-disclosure/turn-wiring.ts#L1-L217)
- [types.ts:1-200](file://packages/agent-tools/src/mcp-disclosure/types.ts#L1-L200)

## PTC：计划到代码转换

PTC 把原本“模型自然语言思考 → 工具调用”的形式转为程序化的 run_code 执行。Agent 的工具定义、mavis 拆分、脚本目录与结果投影被拆成互相独立的职责。

### 公开接口职责

`ptc/index.ts` 提供 host-neutral 的 PTC surface：

- `classifyDesktopPtcTruncation`
- `projectDesktopPtcToolResult`
- `sanitizePtcChildExecutionDetailsForSafety`
- `sanitizePtcExecutionDetailsForSafety`
- `createPtcMavisTools`
- `PTC_MAVIS_RUN_CODE_NOTE`
- `readPtcMavisChildTarget`
- `isPtcMavisChildToolName`
- `isPtcMavisDirectCommand`
- `ptcMavisChildToolName`
- `ptcMavisRunCodeCall`
- `createPtcMavisChildTool`

这些导出来自 desktop 下的实现，但约定入口本身不做 Node IO，以便通过闭包测试保持稳定语义。

`ptc-script/index.ts` 只做类型导出：

- `PtcScriptHost`
- `PtcScriptRoots`
- `PtcScriptSaveEnvironment`

这意味着脚本的保存环境由工厂拥有文件系统权限，而合约本身不引入 host 副作用。

**章节来源**

- [ptc/index.ts:1-34](file://packages/agent-tools/src/ptc/index.ts#L1-L34)
- [ptc-script/index.ts:1-7](file://packages/agent-tools/src/ptc-script/index.ts#L1-L7)

### Desktop 侧 mavis 拆分

`local-mavis-ptc.ts` 的职责是把一次 PTC turn 的 mavis 工具拆成：

- `direct`：仅保留 agent create、session send 以及 agent/session help，并使用精简 schema。
- `children`：为每个 `PTC_MAVIS_CHILD_TOOLS` 命令生成一个 `mavis_*` 工具。

每个 child 的 `impl.execute` 直接返回 PTC Mavis run code only 错误；真正的执行路由到 turn 的原始 mavis 工具。child target 通过 `WeakMap<ToolDefinition, PtcMavisChildTarget>` 保存 `command` 与原始工具，由 `readPtcMavisChildTarget` 取出。这样权限规则、history 和 display 看到的始终是 `mavis` 工具与其 command。

`PTC_MAVIS_RUN_CODE_NOTE` 向模型说明：mavis_* 工具在 run_code 中永不截断输出，`r.output` 是完整 JSON，`r.data` 是其同一对象的完整拷贝。

**章节来源**

- [local-mavis-ptc.ts:1-200](file://packages/agent-tools/src/desktop/local-mavis-ptc.ts#L1-L200)

### 脚本目录与浏览

`ptc-script-catalog.ts` 负责读取 project 与 user 两级脚本目录：

| 字段 | 含义 |
|---|---|
| `entries` | 最多 30 条可见脚本，每条带 `display`、可选 `description` 和 `modifiedAtMs` |
| `hidden` | 超过目录数量的脚本个数 |
| `renderPtcScriptCatalog` | 渲染 `<run-code-scripts>` block，或 undefined |

安全细节包括：

- 只接受符合 `LISTABLE_NAME` 的文件名，防止任意文件名污染 system reminder。
- `lstatSync` 跳过符号链接条目。
- 只读取文件头 4096 字节寻找 `// @description`。
- 描述行不超过 120 字符，并使用 XML 转义。
- `relative` 落在 `..` 或绝对路径时退回绝对路径，避免 Windows 盘符情况下出现 `~/D:/…`。
- skill 根目录不纳入 listing，因为 SKILL.md 已经声明了所附脚本。

**章节来源**

- [ptc-script-catalog.ts:1-171](file://packages/agent-tools/src/desktop/ptc-script-catalog.ts#L1-L171)
- [ptc-script-text.ts:1-59](file://packages/agent-tools/src/desktop/ptc-script-text.ts#L1-L59)

### 脚本目录解析

`ptc-script-roots.ts` 确定哪些目录可以被 `import()` 读取：

- `project` 在默认 workspace 下缺失，与项目 hooks 保持一致。
- 当 workspace/.minimax 与 dataDir 共享目录时，不暴露 `project` 目录，避免同一脚本被重复标注为不同 scope。
- `PTC_SCRIPT_DIR_NAME` 统一为 `ptc`。
- `assertNoSymlinkBelow` 逐级检查 `boundary` 到 `path` 上的每个组件，阻止通过 repository 内符号链接写出工作区外。
- `ptcScriptCatalogDirectories` 保证项目目录在前、user 在后。

`PtcScriptHost` 还提供 `importable`：从 loader 与 catalog 使用的 roots 中剔除项目级目录和通过符号链接可达的 workspace-contributed skill root；而保存工具走 `resolve`，因为它需要先拿到真实目录才能写出明确拒绝消息。

**章节来源**

- [ptc-script-roots.ts:1-200](file://packages/agent-tools/src/desktop/ptc-script-roots.ts#L1-L200)

### 脚本保存

`ptc-script-save.ts` 创建 `save_run_code_script` 工具。它的执行顺序体现了明确的安全边界：

1. 校验 `name` 匹配 `[A-Za-z0-9._-]{1,64}`。
2. 用 `withDescriptionHeader` 加上 `// @description` 首行。
3. 调用 `refusedImport(content)`，如果脚本含有 Loader 一定会拒绝的 import 语句，提前拒绝而不是等到后续 Session 才失败。
4. 计算目标目录与 `.mjs` 路径。
5. 对目录和目标路径做 `assertNoSymlink`。
6. 已有文件且未开启 overwrite 时报 `PTC_SCRIPT_SAVE_EXISTS`。
7. 非普通文件时报错。
8. 用随机 UUID 临时文件原子写入，再 rename 发布。
9. 再次检查 realpath 仍在 boundary 内，否则删除残留。
10. 计算 sha256，把它写入 tool details，便于 Loader sources 一致性校验。

`PtcScriptSaveExistsCode` 是唯一被其他 package 硬编码匹配的常量，保证 orchestration core 在没有 value-import 的情况下仍能把指标标为 `exists`。

**章节来源**

- [ptc-script-save.ts:1-200](file://packages/agent-tools/src/desktop/ptc-script-save.ts#L1-L200)

### 结果投影与安全

`ptc-result-projection.ts` 负责把 PTC child 执行结果投影为 durable 证据，同时抑制敏感字段。

`projectDesktopPtcEvidenceInput` 只接受 `source: 'builtin'` 的记录，并挑选特定工具的指定参数：

- `todowrite` 的 `todos` 被转换为 `{ content, status, priority }` 快照。
- `read`、`write`、`edit` 只看 path 字段。
- `bash` 只看 `command`。
- `task_query`、`task_output`、`task_stop` 只看 `task_id`。

Todo 快照有两条硬边界：

- `TODO_EVIDENCE_MAX_ITEMS` = 100。
- 每项字段文本最长 `TODO_EVIDENCE_MAX_TEXT_LENGTH` = 500。
- 缺少 content 或 status 的项被丢弃，而不是半持久化。

`sanitizePtcExecutionDetailsForSafety` 与 `sanitizePtcChildExecutionDetailsForSafety` 递归清理 `child_calls` 与 `retained_facts`，并把 previously redacted 字段合并为新记录，使二次投影不会丢失掩码记录。

```mermaid
flowchart TD
    Record["PtcToolCallRecord"] --> Project["projectDesktopPtcEvidenceInput"]
    Project --> TodoCheck{"toolName 是 todowrite？"}
    TodoCheck -->|是| TodoProj["项目级证据快照"]
    TodoCheck -->|否| FieldPick["按工具名挑选 path / command / task_id"]
    TodoProj --> Redact["safeEvidenceText + 长度上限"]
    FieldPick --> Redact
    Redact --> Merge["合并 previouslyRedacted"]
    Merge --> SafeRecord["safe PtcToolCallRecord"]
```

**图表来源**

- [ptc-result-projection.ts:1-200](file://packages/agent-tools/src/desktop/ptc-result-projection.ts#L1-L200)

**章节来源**

- [ptc-result-projection.ts:1-200](file://packages/agent-tools/src/desktop/ptc-result-projection.ts#L1-L200)

### 任务结果中的保存脚本报告

`sav