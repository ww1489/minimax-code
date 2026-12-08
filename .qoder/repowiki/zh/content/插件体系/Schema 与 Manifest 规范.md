# Schema 与 Manifest 规范

<cite>
**本文档引用的文件**   
- [plugin-v1.schema.json](file://schemas/plugins/plugin-v1.schema.json)
- [app-v1.schema.json](file://schemas/plugins/app-v1.schema.json)
- [host-binding-v1.schema.json](file://schemas/plugins/host-binding-v1.schema.json)
- [marketplace-v1.schema.json](file://schemas/plugins/marketplace-v1.schema.json)
- [mcp-v1.schema.json](file://schemas/plugins/mcp-v1.schema.json)
- [package-format-v1.md](file://docs/plugins/package-format-v1.md)
- [validate-plugin.mjs](file://tools/plugins/validate-plugin.mjs)
</cite>

## 目录
1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全考量](#性能与安全考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：示例包结构](#附录示例包结构)

## 介绍
本文面向插件作者、包发布者以及需要理解 MiniMax Plugin V1 包结构的设计者，集中说明 `schemas/plugins` 下的 JSON Schema 和 `docs/plugins/package-format-v1.md` 中的发布契约。重点包括：

- plugin.json 的必填字段、数组边界、正则模式与 `anyOf` 互斥要求。
- App、MCP Server、Host Binding、Marketplace 子清单各自的强制约束。
- `darkIcon` 在生产环境暂禁的原因与失败码。
- V1 Universal path contract、ZIP 安全上限、`content_digest` 输入范围及确定性质。
- 常见格式错误与其对应的失败语义。

这些规则共同保证：同一插件在任何平台上得到相同文件树；digest 只取决于被校验后的 regular file bytes；归档内容、路径和元数据都受固定上限保护；运行时能够按 schema 精确重建并验证能力集合。

## 项目结构
Plugin manifest、子 manifest 与市场清单位于仓库的 schemas 目录，正式行为说明由文档约定并由官方 validator 实现。工具层通过映射加载对应 schema，再对插件包的完整文件树执行结构化、语义与 digest 检查。

```mermaid
graph TB
    Marketplace["Marketplace 仓库根<br/>marketplace.json"] --> PackageRoot["plugins/<name>/"]
    PackageRoot --> PluginManifest[".minimax-plugin/plugin.json"]
    PackageRoot --> Apps["*.app.json"]
    PackageRoot --> McpFiles["*.mcp.json"]
    PackageRoot --> SkillsDir["skills/<skill-name>/SKILL.md"]
    PackageRoot --> HooksJson["hooks/hooks.json"]
    PackageRoot --> BindingsDir["bindings/<binding>.binding.json"]
    PluginManifest --> Schema["plugin-v1.schema.json"]
    Apps --> AppSchema["app-v1.schema.json"]
    McpFiles --> McpSchema["mcp-v1.schema.json"]
    BindingsDir --> BindingSchema["host-binding-v1.schema.json"]
    Marketplace --> MarketSchema["marketplace-v1.schema.json"]
    Validator["validate-plugin.mjs"] --> Schema
    Validator --> AppSchema
    Validator --> McpSchema
    Validator --> BindingSchema
```

**图表来源** 
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [app-v1.schema.json:1-25](file://schemas/plugins/app-v1.schema.json#L1-L25)
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)
- [validate-plugin.mjs:427-439](file://tools/plugins/validate-plugin.mjs#L427-L439)

本小节是对项目目录布局的整体介绍，未直接分析具体代码行，因此不附加章节来源。

## 核心组件
V1 使用以下五类 schema 控制插件包的结构：

| Schema | 顶层必需字段 | 主要职责 |
|---|---|---|
| [plugin-v1.schema.json](file://schemas/plugins/plugin-v1.schema.json) | `schemaVersion`、`name`、`version`、`description`、`author`、`icon`、`category`、`exampleQueries`，以及 `apps`、`mcpServers`、`skills` | 声明插件身份、图标、分类、示例查询，以及指向 App、MCP Server、Skill、Hook 和 Host Binding 引用数组 |
| [app-v1.schema.json](file://schemas/plugins/app-v1.schema.json) | `schemaVersion`、`provider` | 声明一个 Connector provider 名称 |
| [mcp-v1.schema.json](file://schemas/plugins/mcp-v1.schema.json) | `schemaVersion`、`mcpServers` | 按 server name 定义 stdio 或流式 HTTP/SSE server |
| [host-binding-v1.schema.json](file://schemas/plugins/host-binding-v1.schema.json) | `schemaVersion`、`bindingId`、`logicalToolName`、`hostCapability`、`requiredSkills`、`allowedSurfaces` | 声明宿主绑定、平台能力版本、所需 Skill 与展示面 |
| [marketplace-v1.schema.json](file://schemas/plugins/marketplace-v1.schema.json) | `schemaVersion`、`plugins` | 声明插件池条目及其分发目标与安装策略 |

其中 schema 级别均启用 `additionalProperties: false`；任何未在 properties 中声明的字段都会拒绝。JSON 必须为 UTF-8 无 BOM；空白与 key 顺序属于普通文件字节，会改变 `content_digest`。

**章节来源**
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [app-v1.schema.json:1-25](file://schemas/plugins/app-v1.schema.json#L1-L25)
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)
- [package-format-v1.md:1-42](file://docs/plugins/package-format-v1.md#L1-L42)

## 架构总览
插件发布流程以 schema 为基础，再由 Marketplace validator 执行跨文件的关闭式校验，最终由 Publisher 构建确定性 ZIP、计算两个 digest，并注册 catalog。

```mermaid
sequenceDiagram
    participant Author as "插件作者"
    participant Schema as "JSON Schema"
    participant Validator as "Marketplace validator"
    participant Archive as "确定性 ZIP"
    participant Catalog as "Marketplace catalog"
    participant Client as "Desktop / cloud-runtime"

    Author->>Validator: 提交 .minimax-plugin/ 包
    Validator->>Schema: 解析 plugin.json、App、MCP、Binding
    Schema-->>Validator: 字段类型、长度、正则通过
    Validator->>Validator: 路径、重复项、UTF-8、BOM 检查
    Validator->>Archive: 构建只含 STORE entry 的 ZIP
    Archive-->>Validator: 确定性与大小上限
    Validator->>Catalog: 输出投影并注册 content digest
    Client->>Catalog: 下载 package 与 icons
    Client->>Client: 重新验证 archive、content digest 与 manifest
```

**图表来源** 
- [package-format-v1.md:48-42](file://docs/plugins/package-format-v1.md#L42-L48)
- [package-format-v1.md:195-226](file://docs/plugins/package-format-v1.md#L195-L226)
- [package-format-v1.md:300-323](file://docs/plugins/package-format-v1.md#L300-L323)

## 详细组件分析

### plugin.json：插件清单
`plugin-v1.schema.json` 定义插件级契约。除基础身份字段外，它同时承担“至少提供一种能力”的选择判断。

#### 必填字段

| 字段 | 类型 | 限制或模式 | 说明 |
|---|---|---|---|
| `schemaVersion` | `number` | `const: 1` | 当前只接受 V1 |
| `name` | `string` | 长度 1～80；`^[a-z][a-z0-9]*(?:[._-][a-z0-9]+)*(?![\s\S])` | 全小写起始，允许后续数字、下划线、点或短横线；结尾断言防止匹配尾随换行 |
| `version` | `string` | 最长 128；完整 SemVer 正则 + 结束断言 | 主.次.patch 后支持可选 pre-release 与 build metadata |
| `description` | `string` | 最小长度 1 | 插件用途说明 |
| `author` | `string` | 长度 1～1024 | trim 后仍需非空 |
| `icon` | `string` | 最长 512；图片文件名正则 + 结束断言 | 浅色 Logo 资源名 |
| `category` | `enum` | 限定展示分类字符串 | 如 Office、Studio、Design & Sites、Code、Business、Sales、Productivity、Science & Healthcare、Education、Other |
| `exampleQueries` | `array` | 最多 3 项；每项 1～4096；`.*\S.*` | 每个元素 trim 后不得为空 |
| `apps` | `array` | 最多 256；值最长 512；引用 `.app.json` | 任意之之一 |
| `mcpServers` | `array` | 值最长 512；引用 `.mcp.json` | 任意之之一 |
| `skills` | `array` | 值最长 512；引用 `skills/<name>/SKILL.md` | 任意之之一 |

`darkIcon` 虽然存在于 schema，但生产 validator 显式禁止 manifest 携带该字段，包括空值。失败码为 `DARK_ICON_TEMPORARILY_DISABLED`。原因是当前 Desktop 客户端尚未完全升级，统一回退到 `icon`；待大部分用户升级到支持字段后再独立解除限制。

#### `anyOf` 能力选择
schema 末尾的 `anyOf` 要求下列四个条件至少满足一项：

1. `apps` 存在且长度 ≥ 1
2. `mcpServers` 存在且长度 ≥ 1
3. `skills` 存在且长度 ≥ 1
4. `hooks` 存在且长度 ≥ 1

因此即使插件没有 app、MCP 或 skill，也可以通过至少一个 hook 成为有效插件；相反，如果三者都省略，则必然失败。

```mermaid
flowchart TD
    Start["开始读取 plugin.json"] --> Base["检查 schemaVersion、name、version 等必填字段"]
    Base --> AnyOfCheck{"是否满足任一任意之"}
    AnyOfCheck -->|"apps ≥ 1"| Pass["通过能力检查"]
    AnyOfCheck -->|"mcpServers ≥ 1"| Pass
    AnyOfCheck -->|"skills ≥ 1"| Pass
    AnyOfCheck -->|"hooks ≥ 1"| Pass
    AnyOfCheck -->|"全部为空"| Fail["缺少必要能力"]
    Pass --> IconCheck["检查 icon 与 darkIcon 限制"]
    IconCheck --> End["返回校验结果"]
    Fail --> End
```

**图表来源** 
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [package-format-v1.md:42-48](file://docs/plugins/package-format-v1.md#L42-L48)

#### 扩展数组字段

| 字段 | 最大值 | 唯一性 | 取值模式 |
|---|---|---|---|
| `apps` | 256 | 是 | `(?:[A-Za-z0-9._-]+/)*[A-Za-z0-9._-]+\.app\.json` |
| `mcpServers` | — | 是 | `(?:[A-Za-z0-9._-]+/)*[A-Za-z0-9._-]+\.mcp\.json` |
| `skills` | — | 是 | `skills/[A-Za-z0-9._-]+/SKILL\.md` |
| `hostBindings` | 64 | 是 | `bindings/[A-Za-z0-9._-]+\.binding\.json` |
| `hooks` | 64 | 是 | `(?:[A-Za-z0-9._-]+/)*[A-Za-z0-9._-]+\.json` |

注意：`mcpServers` 与 `skills` 在 schema 中没有 `maxItems`，但有 `uniqueItems: true` 与字符串长度上限；其余三个数组带明确最大值。

**章节来源**
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [package-format-v1.md:48-42](file://docs/plugins/package-format-v1.md#L42-L48)

### app-v1.schema.json：App 引用
`app-v1.schema.json` 非常精简，仅保留：

- `schemaVersion`：`const: 1`
- `provider`：长度为 1～64，符合 `^[a-z0-9_-]+(?![\s\S])`

文档明确指出，provider 命名复用了 Connector catalog 的 `[a-z0-9_-]{1,64}` 完整字符串规则，并要求完整匹配，不允许尾随换行或控制字符。App 的名称与图标不会进入插件包，改由 BFF 从 Connector catalog 权威元数据填充，因此 App schema 只需声明 provider 身份。

**章节来源**
- [app-v1.schema.json:1-25](file://schemas/plugins/app-v1.schema.json#L1-L25)
- [package-format-v1.md:54-62](file://docs/plugins/package-format-v1.md#L54-L62)

### host-binding-v1.schema.json：宿主绑定
Binding 描述插件如何把本地或远端能力暴露为逻辑工具，并声明其运行前提。

| 字段 | 类型 | 限制 | 含义 |
|---|---|---|---|
| `schemaVersion` | `number` | `const: 1` | 契约版本 |
| `bindingId` | `string` | 1～128；`^[a-z][a-z0-9]*(?:[._-][a-z0-9]+)*(?![\s\S])` | 绑定标识 |
| `logicalToolName` | `string` | 1～128；同上命名规则 | 对外显示的逻辑工具名 |
| `hostCapability.id` | `string` | 1～128；同命名规则 | 宿主能力标识 |
| `hostCapability.version` | `integer` | 最小 1 | 宿主能力版本号 |
| `requiredSkills` | `array` | 1～64；唯一；每项同 `bindingId` 的小写桌面标识规则 | 必须存在的 Skill 完整名称 |
| `allowedSurfaces` | `array` | 正好 1；值为 `"interactive"` | 可绑定的宿主展示面 |

Binding V1 保留了 Desktop reader 的较小写字面量 Skill 名称限制，而普通 Skill 目录允许更宽的可移植路径字符集。`requiredSkills` 的小写约束不能忽略，否则 binding 无法正确映射到包内已声明 Skill。

```mermaid
classDiagram
    class Binding {
        +number schemaVersion
        +string bindingId
        +string logicalToolName
        +Capability hostCapability
        +string[] requiredSkills
        +string[] allowedSurfaces
    }

    class Capability {
        +string id
        +integer version
    }

    Binding --> Capability : "包含"
```

**图表来源** 
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)

**章节来源**
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)

### marketplace-v1.schema.json：市场清单
Marketplace 条目用于声明插件池快照、端分发范围和安装策略。

| 字段 | 类型 | 限制 | 默认值 |
|---|---|---|---|
| `schemaVersion` | `number` | `const: 1` | — |
| `plugins` | `array` | 每项均为对象 | — |
| `plugins[].name` | `string` | 1～80；小写 kebab/camel 风格命名 | — |
| `plugins[].path` | `string` | 最长 512；必须匹配 `^plugins/<name>$` | — |
| `plugins[].deliveryTargets` | `array` | 1～2；枚举 `desktop`、`cloud`；唯一 | — |
| `plugins[].installationPolicy` | `enum` | `USER_MANAGED` 或 `DEFAULT_INSTALLED_UNREMOVABLE` | `USER_MANAGED` |

`deliveryTargets` 是必填项；省略会导致整条 marketplace 条目不符合 schema。`installationPolicy` 只在市场清单上下文中有效，决定该 entry 的全部 `deliveryTargets` 是否默认为不可卸载的安装；但它不参与 `content_digest`。Marketplace 校验与发布仍原样保留 `plugins` 数组顺序，以维持幂等契约；实际展示或上下架以后台管理为准。

**章节来源**
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)
- [package-format-v1.md:1-42](file://docs/plugins/package-format-v1.md#L1-L42)

### mcp-v1.schema.json：MCP Server 定义
MCP 清单是一个以 server name 为键的对象，而不是数组。

| 属性 | 约束 | 说明 |
|---|---|---|
| `schemaVersion` | `const: 1` | 契约版本 |
| `mcpServers` | `object`；`minProperties: 1` | 键名必须为 `^[a-z][a-z0-9]*(?:[._-][a-z0-9]+)*(?![\s\S])` 且 ≤ 80 |
| `type` | `stdio` 或 `streamable-http` 或 `sse` | 两种 server 形式互斥 |
| `command` | `string`；非空 | 仅在 `type=stdio` 时必填 |
| `url` | `uri`；至少 `http://` 或 `https://` | 仅在 `type=streamable-http` 或 `type=sse` 时必填 |
| `args` | 字符串数组 | 仅限 stdio |
| `env` | 字符串到字符串映射 | 仅限 stdio |
| `headers` | 字符串到字符串映射 | 仅限 HTTP/SSE |
| `description` | 最小长度 1 | 可选 |
| `timeout` | `integer` ≥ 1 | 可选 |
| `tools` | 对象数组 | 可选；每项必须有 `name` |
| `tool.name` | 1～80；`^[A-Za-z0-9_.-]+(?![\s\S])` | MCP tool 名称 |
| `tool.inputSchema` | `object` | 可选 |
| `tool.description` | 最小长度 1 | 可选 |

官方 V1 不接受 `type: "http"` alias，也不接受 `auth`、OAuth 或 refresh 字段。HTTP/SSE server 使用 `streamable-http`；SSE server 使用 `sse`。两者都可以提供静态 `tools`，动态 tool 仍由运行时分配名称。

```mermaid
flowchart TD
    Start["解析 mcpServers"] --> TypeChoice{"server.type"}
    TypeChoice -->|"stdio"| Stdio["检查 command 必填"]
    Stdio --> OptionalStdio{"args / env / tools"}
    OptionalStdio --> Done["生成 server config"]
    TypeChoice -->|"streamable-http"| Http["检查 url 必填"]
    Http --> OptionalHttp{"headers / timeout / tools"}
    OptionalHttp --> Done
    TypeChoice -->|"sse"| Sse["检查 url 必填"]
    Sse --> Done
    TypeChoice -->|"其他或为空"| Reject["失败：不支持的类型或缺少命令"]
```

**图表来源** 
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [package-format-v1.md:160-188](file://docs/plugins/package-format-v1.md#L160-L188)

**章节来源**
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [package-format-v1.md:54-62](file://docs/plugins/package-format-v1.md#L54-L62)
- [package-format-v1.md:160-188](file://docs/plugins/package-format-v1.md#L160-L188)

## 依赖关系分析
各 schema 并非孤立存在：validator 将 plugin manifest 中的字符串引用进一步解出具体文件，再用对应 schema 再次校验；marketplace 条目、目录名和 manifest `name` 还必须形成闭合。

```mermaid
graph LR
    Manifest["plugin.json"] --> Apps["apps[] → *.app.json"]
    Manifest --> McpRefs["mcpServers[] → *.mcp.json"]
    Manifest --> Skills["skills[] → skills/*/SKILL.md"]
    Manifest --> Bindings["hostBindings[] → bindings/*.binding.json"]
    Manifest --> Hooks["hooks[] → hooks/*.json"]
    Marketplace["marketplace.json"] --> Plugins["plugins[].path → plugins/<name>/"]
    Validate["validate-plugin.mjs"] --> Manifest
    Validate --> Apps
    Validate --> McpRefs
    Validate --> Bindings
```

**图表来源** 
- [validate-plugin.mjs:427-439](file://tools/plugins/validate-plugin.mjs#L427-L439)
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)

依赖强度上，schema 负责语法与字符级约束；validator 负责跨文件闭环、去重、UTF-8 无 BOM、archive 安全和 digest。若某个 schema 收紧，validator 可能同步增加语义检查，因此二者应视为互补而非替代。

**章节来源**
- [validate-plugin.mjs:427-439](file://tools/plugins/validate-plugin.mjs#L427-L439)
- [package-format-v1.md:300-323](file://docs/plugins/package-format-v1.md#L300-L323)

## 性能与安全考量
V1 的安全上限集中在入口处 fail closed：

| 项目 | 上限 |
|---|---|
| archive 原始字节 | 64 MiB |
| archive entries | 2,048 |
| regular files | 1,024 |
| 单文件解包后字节 | 16 MiB |
| 所有 regular files 累计字节 | 64 MiB |
| path 总字节 | 512 |
| segment 字节 | 128 |
| path segments | 16 |
| ZIP compression method | 固定 `STORE`，不允许 ZIP64、encryption、comment 或 extra field |

`STORE` 使 declared compressed size 等于 uncompressed size，从格式层面消除压缩炸弹；reader 不得只信任 central directory，必须同时统计原始与解压字节。`content_digest` 输入为已通过的 regular file bytes，按 ASCII 相对路径排序后参与 SHA-256；directory、mode、mtime、uid/gid、entry order 都不影响结果。

此外，catalog 元数据不在 `content_digest` 中：`marketplace.json`、`installationPolicy`、`deliveryTargets` 和市场展示顺序不属于包 digest。`archive_sha256` 是整个 ZIP 原始字节的 SHA-256，也不能替代 `content_digest` 与 entry 安全检查。

**章节来源**
- [package-format-v1.md:195-226](file://docs/plugins/package-format-v1.md#L195-L226)
- [package-format-v1.md:1-42](file://docs/plugins/package-format-v1.md#L1-L42)

## 故障排查指南

| 错误场景 | 相关约束 | 典型失败原因 |
|---|---|---|
| `name` 与目录名不一致 | Marketplace 目录、manifest name 三者必须闭合 | 校验失败；市场条目与真实包找不到一致 identity |
| `category` 拼写错误 | `enum` 列表 | 直接不满足 plugin-v1 schema |
| 使用 `type: "http"` | mcp-v1 只接受 `stdio`、`streamable-http`、`sse` | 字段值不在 oneOf 内 |
| MCP 使用 `auth`、OAuth 或 refresh | mcp-v1 额外属性被关闭 | `additionalProperties: false` 导致失败 |
| Skill frontmatter 缺少 `description` | frontmatter 必须 `name` 与目录一致且 `description` 非空 | YAML frontmatter 校验失败 |
| 路径包含反斜杠或绝对路径 | Universal path contract 只允许 POSIX 段 | ZIP、reader 与 validator 均拒绝 |
| Windows 保留 basename | `CON`、`PRN`、`AUX`、`NUL`、`COM1`…`COM9`、`LPT1`…`LPT9` 及其扩展名形式 | entry 或 manifest reference 被拒 |
| 文件不是 UTF-8 或包含 BOM | 所有 JSON/YAML/Markdown 都必须 UTF-8 无 BOM | 写入 digest 前即失败 |
| `exampleQueries` 为空或包含空白行 | 最多 3 项；每个元素 trim 后必须匹配 `.*\S.*` | 单个元素校验失败 |
| `apps`、`mcpServers`、`skills` 全部为空 | `anyOf` | 至少需要一项 apps、mcpServers、skills 或 hooks |
| 携带 `darkIcon` | 生产 validator 明确禁止 | 失败码 `DARK_ICON_TEMPORARILY_DISABLED` |
| `hostBinding.requiredSkills` 大小写不符 | Binding V1 采用小写桌面标识规则 | 无法匹配已声明 Skill |
| `marketplace.plugins[].deliveryTargets` 缺失 | marketplace-v1 必填 | 整个 plugins 项不符合 schema |
| 更改 JSON 空白或 key 顺序 | 空白与 key 顺序是普通文件字节 | `content_digest` 变化，可能导致缓存或 checksum 不匹配 |
| 包目录名与 manifest `name` 不匹配 | Universal path contract 与 Marketplace closure | 包 root 无法定位 |

推荐调试方式：

1. 先验证 JSON/YAML/Markdown 是否为 UTF-8 无 BOM，并打开“显示结尾空格与制表符”，确认没有隐藏字符破坏 pattern。
2. 单独复制 name、version、icon、darkIcon、category、provider、bindingId 和 logicalToolName，放入正则测试器核对末尾断言。
3. 检查 `anyOf` 是否真正提供了 apps、mcpServers、skills 或 hooks。
4. 用 Marketplace validator 的失败信息确认问题发生在哪一步：schema 校验、路径闭合、duplicate 还是 digest 不一致。
5. 若出现 `DARK_ICON_TEMPORARILY_DISABLED`，应从 manifest 和包中移除 `darkIcon` 及其相关文件。

**章节来源**
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [app-v1.schema.json:1-25](file://schemas/plugins/app-v1.schema.json#L1-L25)
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)
- [package-format-v1.md:42-48](file://docs/plugins/package-format-v1.md#L42-L48)
- [package-format-v1.md:140-226](file://docs/plugins/package-format-v1.md#L140-L226)

## 结论
MiniMax Plugin V1 的核心设计是把“路径、字符集、长度、digest 和 schema”收敛成一套可在多个平台上复现的契约：

- JSON Schema 处理类型、长度、pattern 与 `anyOf`；
- `package-format-v1.md` 补充 UTF-8、Universal path、ZIP 安全上限与 digest 算法；
- official validator 负责跨文件闭环、去重、符号链接与普通文件过滤；
- publisher 和 runtime 各自重新构建或验证 ZIP 与 digest，不信任对方结果。

编写插件时应优先对齐 schema 的正则与枚举，再遵循 universal path 和 UTF-8 要求，最后让官方 validator 与 `validate-plugin.mjs` 一次性暴露剩余问题。新增能力时不应修改既有 V1 digest/path 契约，而应创建新版本。

## 附录：示例包结构

### 最小有效 plugin.json 要点
最小可用包至少满足：

1. `schemaVersion` 为 `1`。
2. `name`、`version`、`description`、`author`、`icon`、`category`、`exampleQueries` 齐全。
3. `apps`、`mcpServers`、`skills` 中至少有一个数组包含一项，或者 `hooks` 数组包含一项。
4. 包根目录的 `.minimax-plugin/plugin.json` 直接放在 package root 下，不嵌套第二层 plugin 目录。
5. 不写 `darkIcon`，避免生产阶段 `DARK_ICON_TEMPORARILY_DISABLED`。
6. 所有 JSON 为 UTF-8 无 BOM；`category` 严格来自 enum 列表。

路径与元数据必须保持：

- `plugins/<name>` 目录名与 manifest `name`、marketplace entry 一致；
- 应用或 MCP 文件引用为 package-relative；
- 未引用的普通文件也会被统计进 digest 和安全上限。

### 包含 App、MCP、Skill、Hook 与 Binding 的完整示例
一个完整 V1 包应包含：

| 位置 | 作用 | 关联 schema |
|---|---|---|
| `.minimax-plugin/plugin.json` | 插件身份、图标、分类、能力引用 | [plugin-v1.schema.json](file://schemas/plugins/plugin-v1.schema.json) |
| `.minimax-plugin/apps/example.app.json` | Connector provider 引用 | [app-v1.schema.json](file://schemas/plugins/app-v1.schema.json) |
| `.minimax-plugin/mcp_servers/example.mcp.json` | stdio 或 HTTP/SSE MCP server | [mcp-v1.schema.json](file://schemas/plugins/mcp-v1.schema.json) |
| `.minimax-plugin/skills/my-skill/SKILL.md` | 技能 frontmatter 与正文 | 规范 frontmatter 约束 |
| `.minimax-plugin/hooks/hooks.json` | command hook matcher 与 handler | [plugin-v1.schema.json](file://schemas/plugins/plugin-v1.schema.json) 中的 `hooks` 模式 |
| `.minimax-plugin/bindings/desktop.binding.json` | 宿主绑定与 requiredSkills | [host-binding-v1.schema.json](file://schemas/plugins/host-binding-v1.schema.json) |
| `marketplace.json` | `plugins` 项、`deliveryTargets`、`installationPolicy` | [marketplace-v1.schema.json](file://schemas/plugins/marketplace-v1.schema.json) |

此示例只是结构指引，不应直接粘贴到源码；正式发布前应让 Marketplace validator 和 `validate-plugin.mjs` 同时通过，并确保 `content_digest` 与 `archive_sha256` 都可稳定重建。

**章节来源**
- [plugin-v1.schema.json:1-172](file://schemas/plugins/plugin-v1.schema.json#L1-L172)
- [app-v1.schema.json:1-25](file://schemas/plugins/app-v1.schema.json#L1-L25)
- [mcp-v1.schema.json:1-148](file://schemas/plugins/mcp-v1.schema.json#L1-L148)
- [host-binding-v1.schema.json:1-74](file://schemas/plugins/host-binding-v1.schema.json#L1-L74)
- [marketplace-v1.schema.json:1-64](file://schemas/plugins/marketplace-v1.schema.json#L1-L64)
- [package-format-v1.md:1-42](file://docs/plugins/package-format-v1.md#L1-L42)