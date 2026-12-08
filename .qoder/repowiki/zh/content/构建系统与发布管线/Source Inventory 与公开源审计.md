# 公开源审计与发布边界校验

<cite>
**本文档引用的文件**
- [scripts/source-inventory.mjs](file://scripts/source-inventory.mjs)
- [scripts/check-standalone-boundary.mjs](file://scripts/check-standalone-boundary.mjs)
- [.gitleaks.toml](file://.gitleaks.toml)
- [package.json](file://package.json)
- [third_party/sandbox-runtime/native-integrity.json](file://third_party/sandbox-runtime/native-integrity.json)
- [release/public-source.json](file://release/public-source.json)
- [scripts/lib/retired-sources.mjs](file://scripts/lib/retired-sources.mjs)
- [scripts/lib/public-text-policy.mjs](file://scripts/lib/public-text-policy.mjs)
- [.github/workflows/source-candidate.yml](file://.github/workflows/source-candidate.yml)
- [.github/workflows/security.yml](file://.github/workflows/security.yml)
- [.agents/skills/testing-workflow/SKILL.md](file://.agents/skills/testing-workflow/SKILL.md)
- [AGENTS.md](file://AGENTS.md)
</cite>

## 目录

1. [文档目标与设计原则](#文档目标与设计原则)
2. [仓库根脚本总览](#仓库根脚本总览)
3. [Source Inventory 扫描模型](#source-inventory-扫描模型)
4. [清单写入模式与校验模式](#清单写入模式与校验模式)
5. [Retired Source 检查体系](#retired-source-检查体系)
6. [.env、内部源码引用与嵌入凭据扫描](#env内部源码引用与嵌入凭据扫描)
7. [包导出契约校验](#包导出契约校验)
8. [原生助手完整性校验](#原生助手完整性校验)
9. [独立构建发布物边界校验](#独立构建发布物边界校验)
10. [.gitleaks 密钥扫描策略](#gitleaks-密钥扫描策略)
11. [CI 与本地验证调用方式](#ci-与本地验证调用方式)
12. [执行示例与常见失败处理](#执行示例与常见失败处理)
13. [架构关系总图](#架构关系总图)

## 文档目标与设计原则

该仓库的 `packages/` 是内部 Monorepo 的受审投影。每个最终进入发布包或公开源存档的文件，都必须能被机器读取并人工审查。因此项目使用两条互补但职责清晰的防线：

| 防线 | 检查对象 | 核心目的 |
| --- | --- | --- |
| `check:source` | 工作区中的真实源文件和包声明 | 确认哪些文件被发布、许可证是否一致、是否存在退役模块、`.env`、内部地址、凭据模式、导出目标和原生依赖。 |
| `check:standalone` | 产物 `dist/metafile.json` 的实际输入/输出图 | 确保退役代码没有进入可执行 CLI，并确保必须暴露的 TUI 能力确实被打包进独立构建。 |

两者共同回答一个发布问题：**“这次提交里的公开内容与实际运行产物是否都与已知的安全、版权和公开范围契约一致。”**

关键设计约束包括：

- 源检查负责仓库中存在的文件；构建边界检查负责已经产生的构建图。二者不得合并为单一列表。
- `--write` 只是生成快照，不会自动把未审查内容标记为公开。
- 清单路径不等同于公开许可，新增文件仍需明确评审后再生成清单。
- 测试套件、Vitest 分组与 retired sources 也属于公开的共享事实来源，由 `scripts/lib/` 下的模块统一管理，避免硬编码路径再次散落。

**本节来源**
- [AGENTS.md:1-33](file://AGENTS.md#L1-L33)
- [scripts/lib/retired-sources.mjs:1-38](file://scripts/lib/retired-sources.mjs#L1-L38)

## 仓库根脚本总览

根入口通过 `package.json` 的 scripts 暴露稳定命令。开发者不应直接记住长脚本路径；生产 CI 也应通过 npm script 或上游验证器调用，以保持脚本行为与 workflow 同步。

| 命令 | 对应脚本 | 主要职责 |
| --- | --- | --- |
| `pnpm check:source` | `node scripts/source-inventory.mjs` | 递归扫描仓库，比较 `release/public-source.json`，执行多项发布边界检查。 |
| `pnpm check:source --write` | `node scripts/source-inventory.mjs --write` | 重新写出 `release/public-source.json`，并额外完成发布前置扫描。 |
| `pnpm check:standalone` | `node scripts/check-standalone-boundary.mjs` | 校验 `dist/metafile.json` 的输入与输出。 |

```mermaid
graph TB
    Dev["开发者终端"]
    Scripts["仓库 scripts"]
    Inventory["scripts/source-inventory.mjs"]
    Boundary["scripts/check-standalone-boundary.mjs"]
    SharedLib["scripts/lib 共享校验常量"]
    Metadata["release/extraction.json"]
    PublicList["release/public-source.json"]
    Metafile["dist/metafile.json"]
    Integrity["third_party/sandbox-runtime/native-integrity.json"]
    PackageExports["各 package 的 exports"]
    PluginContract["tools/plugins/validate-plugin.mjs"]

    Dev --> Scripts
    Scripts --> Inventory
    Scripts --> Boundary

    Inventory --> SharedLib
    Inventory --> Metadata
    Inventory --> PublicList
    Inventory --> PackageExports
    Inventory --> Integrity
    Inventory --> PluginContract

    Boundary --> SharedLib
    Boundary --> Metafile
```

**图表来源**
- [package.json:15-35](file://package.json#L15-L35)
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)

**本节来源**
- [package.json:15-35](file://package.json#L15-L35)

## Source Inventory 扫描模型

`scripts/source-inventory.mjs` 以仓库根为起点递归枚举文件。它不是简单 `ls -R`，而是维护一份跳过集合、显式拒绝符号链接、忽略 TypeScript 增量缓存，并返回排序后的相对路径数组。

### 跳过规则

| 路径或后缀 | 处理方式 | 理由 |
| --- | --- | --- |
| `.git` | 跳过整个目录 | Git 元数据不属于公开发布源。 |
| `node_modules` | 跳过整个目录 | 外部依赖不在此清单中建模。 |
| `dist` | 跳过整个目录 | 构建产物由 `check:standalone` 单独审查。 |
| `.cache` | 跳过整个目录 | 工具层本地缓存。 |
| `.pnpm-store` | 跳过整个目录 | pnpm 依赖存储。 |
| `.turbo` | 跳过整个目录 | 任务缓存。 |
| `.DS_Store` | 跳过单个文件 | Finder 系统缓存。 |
| `.venv` | 跳过整个目录 | Python 虚拟环境。 |
| `__pycache__` | 跳过整个目录 | Python 字节码缓存。 |
| `.pytest_cache` | 跳过整个目录 | pytest 缓存。 |
| `.mypy_cache` | 跳过整个目录 | mypy 类型检查缓存。 |
| `.ruff_cache` | 跳过整个目录 | ruff 缓存。 |
| 以 `.tsbuildinfo` 结尾的文件 | 跳过 | TypeScript build info。 |
| 符号链接 | 抛出错误 | 要求显式审查其指向的真实路径。 |
| 其他目录 | 继续递归 | 成为公共投影的一部分。 |

若出现符号链接，脚本会抛出不含调试堆栈的信息性错误，例如提示具体相对路径需要审查。这避免了发布流程在隐式解析链接时泄漏目标位置细节。

### 扫描控制流

```mermaid
flowchart TD
    Start(["启动 source-inventory"]) --> ResolveRoot["解析仓库根目录"]
    ResolveRoot --> Recurse["递归枚举工作区文件"]
    Recurse --> SkipCheck{"应跳过?"}
    SkipCheck -->|是| Recurse
    SkipCheck -->|否| SymLink{"是否为符号链接"}
    SymLink -->|是| FailSymlink["抛出需显式审查的错误"]
    SymLink -->|否| Sort["收集并按字典序排序"]
    Sort --> SuiteViolations["读取 Vitest 套件清单并检测差异"]
    SuiteViolations --> License["校验 LICENSE 哈希"]
    License --> IterateFiles["遍历每个公开文件"]
    IterateFiles --> Retired{"命中退役前缀?"}
    Retired -->|是| RecordRetired["记录退役源违规"]
    Retired -->|否| EnvCheck{"是否为 .env 且非示例"}
    EnvCheck -->|是| RecordEnv["记录环境变量文件违规"]
    EnvCheck -->|否| ReadContent["读取并解码文件内容"]
    ReadContent --> InternalText{"匹配内部源码引用"}
    InternalText -->|是| RecordInternal["记录内部源码引用违规"]
    InternalText -->|否| Credential{"匹配嵌入凭据"}
    Credential -->|是| RecordCredential["记录可能嵌入凭据"]
    Credential -->|否| NextFile["处理下一个文件"]
    RecordRetired --> NextFile
    RecordEnv --> NextFile
    RecordInternal --> NextPackage
    RecordCredential --> NextPackage
    NextPackage["校验包声明与导出"] --> NativeIntegrity["校验原生助手摘要"]
    NativeIntegrity --> PluginContract["验证公共 Plugin 契约"]
    PluginContract --> ModeCheck{"是否传入 --write"}
    ModeCheck -->|是| WriteList["写出 release/public-source.json"]
    ModeCheck -->|否| CompareList["比较已有清单并报告 diff"]
```

**图表来源**
- [scripts/source-inventory.mjs:20-150](file://scripts/source-inventory.mjs#L20-L150)

**本节来源**
- [scripts/source-inventory.mjs:20-150](file://scripts/source-inventory.mjs#L20-L150)

## 清单写入模式与校验模式

脚本根据是否传入 `--write` 选择两种完全不同的执行语义。

### `--write` 生成 `release/public-source.json`

当指定该选项时，脚本会：

1. 先完成完整的发布源扫描。
2. 合并所有扫描出的文件与清单自身的路径。
3. 去重后再按字典序排列。
4. 输出包含 `schemaVersion: 1` 和 `files` 字段的结构化 JSON 到 `release/public-source.json`。

生成的文件包含固定 schema 字段以及当前工作区中所有未被跳过的文件路径。该文件是发布范围的权威快照，不是纯注释。

### 默认只比对 diff 的校验模式

未传入 `--write` 时，脚本不会修改任何文件，而是执行严格对等检查：

1. 读取 `release/public-source.json` 中的 `files` 期望集合。
2. 将当前扫描结果转为 Set。
3. 计算 missing：期望存在但当前缺失的路径。
4. 计算 added：当前存在但期望未列出的路径。
5. 任一差异都会抛出结构化错误，列出缺失项和新增项。

这种设计强制贡献者在新增或删除文件时显式提交清单变更，而不是依赖隐式的 glob 扫描或运行时发现。

```mermaid
flowchart LR
    Arg["命令行参数"] --> HasWrite{"是否包含 --write"}
    HasWrite -->|是| Generate["生成 release/public-source.json"]
    HasWrite -->|否| Load["读取现有清单"]
    Load --> Diff["计算缺失与新增路径"]
    Diff --> Equal{"清单是否完全一致"}
    Equal -->|是| Pass["打印通过信息"]
    Equal -->|否| Fail["抛出源清单变更错误"]
    Generate --> Done(["结束"])
    Pass --> Done
    Fail --> Abort(["中断持续集成"])
```

**图表来源**
- [scripts/source-inventory.mjs:116-150](file://scripts/source-inventory.mjs#L116-L150)

**本节来源**
- [scripts/source-inventory.mjs:116-150](file://scripts/source-inventory.mjs#L116-L150)
- [AGENTS.md:20-33](file://AGENTS.md#L20-L33)

## Retired Source 检查体系

退役源检查由两个不同领域组成，二者由同一份 `scripts/lib/retired-sources.mjs` 中的集中列表驱动，但作用域不能相互替代。

| 列表 | 适用阶段 | 错误含义 |
| --- | --- | --- |
| `retiredSourceRoots` | 源清单检查 | 这些路径不应作为公开源代码存在于仓库中。 |
| `nonBundledSources` | 独立构建边界检查 | 路径可以在仓库中出现，但不得进入 standalone 构建输入。 |
| `retiredBuildInputs` | 构建边界检查 | 上述两者的并集，用于防止未来添加的路径漏掉构建侧约束。 |

`retiredSourceRoots` 覆盖团队模块、权限确认网关、认证身份实现、消息队列序列化、工作区索引、对话快照门控、桌面语义搜索、thrift 生成代码及其客户端、http 子树协议路径、session handoff、以及 protocol 下已生成的 IDL。

`check:standalone` 进一步使用 `retiredBuildInputs` 过滤 `dist/metafile.json` 中的 `inputs` 键名，从而防止二进制构建阶段仍从退役输入编译出 CLI。

```mermaid
flowchart TD
    SourceTree["仓库源码树"] --> CheckSource["check:source<br/>retiredSourceRoots"]
    BuildMeta["dist/metafile.json"] --> CheckStandalone["check:standalone<br/>retiredBuildInputs"]
    Shared["scripts/lib/retired-sources.mjs"] --> CheckSource
    Shared --> CheckStandalone
    CheckSource --> Forbidden["禁止出现在公开源码"]
    CheckStandalone --> BundledBoundary["禁止进入独立构建"]
```

**图表来源**
- [scripts/lib/retired-sources.mjs:1-38](file://scripts/lib/retired-sources.mjs#L1-L38)
- [scripts/source-inventory.mjs:76-80](file://scripts/source-inventory.mjs#L76-L80)
- [scripts/check-standalone-boundary.mjs:8-13](file://scripts/check-standalone-boundary.mjs#L8-L13)

**本节来源**
- [scripts/lib/retired-sources.mjs:1-38](file://scripts/lib/retired-sources.mjs#L1-L38)
- [scripts/source-inventory.mjs:76-80](file://scripts/source-inventory.mjs#L76-L80)
- [scripts/check-standalone-boundary.mjs:8-13](file://scripts/check-standalone-boundary.mjs#L8-L13)

## .env、内部源码引用与嵌入凭据扫描

对每个文件，脚本以 UTF-8 文本形式读取原始内容。若文件以 `.gz` 结尾，则先用 `gunzipSync` 解压后再做文本匹配。这使压缩包内的源码也能接受同样发布策略校验。

### 环境变量文件拦截

正则匹配以下结构：

- 文件名以 `.env` 开头或结尾；
- 匹配位置允许前面有任意目录前缀；
- 以 `.env.example` 结尾的文件被明确排除。

这意味着真实环境变量配置会被拒绝，而示例模板可以进入公开源码。

### 内部源码引用

公共文本策略导出针对发布源码的规则：

| 模式类别 | 匹配范围 |
| --- | --- |
| 内部域名 | 项目内部主机名。 |
| IDL 前缀 | 内部接口描述符命名空间。 |
| 用户名路径 | 包含特定开发用户主目录的绝对路径。 |
| 内部 API 路径 | 仅适用于内部部署的服务接口。 |

一旦文本命中任一模式，就会记录“内部源码引用”违规。这样即使内部地址只出现在字符串或注释中，也不会因忽略注释而被绕过。

### 嵌入凭据

凭据正则会检测三类高敏感输入：

| 模式 | 意图 |
| --- | --- |
| RSA / EC / OPENSSH 私有密钥块 | PEM 格式私钥头部及后续足够长度的 Base64 正文。 |
| GitHub token 前缀 | `ghp_` 或 `github_pat_` 后跟较长 token。 |
| 标准密钥标识 | `sk-` 后跟足够长的安全令牌字符。 |

```mermaid
flowchart TD
    File["待检文件"] --> Extension{"是否 .gz"}
    Extension -->|是| Uncompress["gzip 解压"]
    Extension -->|否| Keep["保留原始字节"]
    Uncompress --> Decode["转 UTF-8 文本"]
    Keep --> Decode
    Decode --> EnvMatch{".env 且非示例模板"}
    EnvMatch -->|是| ViolationEnv["记录环境变量违规"]
    EnvMatch -->|否| InternalText{"命中内部源码引用"}
    InternalText -->|是| ViolationInternal["记录内部源码引用"]
    InternalText -->|否| Credential{"命中嵌入凭据"}
    Credential -->|是| ViolationKey["记录可能嵌入凭据"]
    Credential -->|否| Clean["文件通过内容检查"]
```

**图表来源**
- [scripts/source-inventory.mjs:81-97](file://scripts/source-inventory.mjs#L81-L97)
- [scripts/lib/public-text-policy.mjs:1-6](file://scripts/lib/public-text-policy.mjs#L1-L6)

**本节来源**
- [scripts/source-inventory.mjs:81-97](file://scripts/source-inventory.mjs#L81-L97)
- [scripts/lib/public-text-policy.mjs:1-6](file://scripts/lib/public-text-policy.mjs#L1-L6)

## 包导出契约校验

脚本首先从提取元数据取得 `packageRoots`，然后读取每个包的 `package.json`，建立包名集合，再依次执行三项校验。

### license 必填检查

缺少 `license` 字段或显式声明为 `UNLICENSED` 时，会在包目录上记录“missing open-source license”。这对发布合规至关重要：开源发布物必须有可识别的许可声明。

### 未知 workspace 依赖检查

对 `dependencies`、`devDependencies`、`optionalDependencies` 三个字段逐个检查：

- 若版本值以 `workspace:` 开头；
- 且对应包名不存在于 `packageRoots`；
- 则记录 unknown workspace 错误。

这能避免某个包在声明内部工作区依赖时，遗漏将其加入 `release/extraction.json`，从而让构建系统与发布边界对内部包视图不一致。

### exports target → 源文件检查

对于 `manifest.exports` 中的每一项：

1. 若 entry 是字符串，直接使用。
2. 否则取其 `types`、`import` 或 `default` 值。
3. 无 target 时跳过该项。
4. 规范化目标路径：
   - `./dist/` 前缀替换为 `./src/`；
   - `.d.ts` 后缀替换为 `.ts`；
  . `.js` 后缀替换为 `.ts`。
5. 若规范化后的源文件在包目录下不存在，则记录 missing export。

```mermaid
flowchart TD
    Package["包 manifest"] --> HasLicense{"是否有有效 license"}
    HasLicense -->|否| ReportNoLicense["记录缺失许可证"]
    HasLicense -->|是| Sections["遍历依赖章节"]
    Sections --> WorkspaceCheck{"版本号以 workspace: 开头"}
    WorkspaceCheck -->|是且不在包清单中| UnknownWorkspace["记录未知 workspace 依赖"]
    WorkspaceCheck -->|其他| ExportsSection["处理 exports"]
    ExportsSection --> TargetResolve{"解析 type/import/default 目标"}
    TargetResolve --> Normalize["dist→src 并标准化后缀"]
    Normalize --> Exists{"源文件是否存在"}
    Exists -->|否| MissingExport["记录缺失导出目标"]
    Exists -->|是| Done["包级检查通过"]
```

**图表来源**
- [scripts/source-inventory.mjs:99-115](file://scripts/source-inventory.mjs#L99-L115)

**本节来源**
- [scripts/source-inventory.mjs:99-115](file://scripts/source-inventory.mjs#L99-L115)

## 原生助手完整性校验

sandbox runtime 的辅助程序位于 `third_party/sandbox-runtime`，其中 `native-integrity.json` 声明了每个二进制或脚本的路径与其 SHA-256 摘要。

`source-inventory.mjs` 在读入该 JSON 后逐条读取对应路径的原始字节，计算 sha256 并与预期值比较。不一致时，输出带有具体文件路径的“native helper integrity mismatch”错误。

该校验保证：

- 发布物中附带的 Java、seccomp、Windows 原生助手与签发的完整性表保持原子一致。
- 任何人无法在不修改完整性清单的前提下替换二进制品。
- 上游更新 sandbox runtime 时必须同时校验并提交新摘要，防止第三方依赖漂移带来不可复现构建。

目前清单覆盖 proxy agent 构建脚本、Java 代理包、Linux arm64 与 x64 seccomp 应用脚本，以及 Windows arm64 与 x64 可执行程序。

```mermaid
flowchart TD
    Introspect["读取 native-integrity.json"] --> Loop["遍历 files 条目"]
    Loop --> ReadFile["以二进制读第三方可交付文件"]
    ReadFile --> Hash["计算 sha256"]
    Hash --> Match{"与声明摘要相等"}
    Match -->|是| NextEntry["继续下一个条目"]
    Match -->|否| IntegrityFailure["抛出原生辅助程序完整性不匹配"]
    IntegrityFailure --> Stop["终止校验流程"]
    NextEntry --> Loop
```

**图表来源**
- [scripts/source-inventory.mjs:116-126](file://scripts/source-inventory.mjs#L116-L126)
- [third_party/sandbox-runtime/native-integrity.json:1-36](file://third_party/sandbox-runtime/native-integrity.json#L1-L36)

**本节来源**
- [scripts/source-inventory.mjs:116-126](file://scripts/source-inventory.mjs#L116-L126)
- [third_party/sandbox-runtime/native-integrity.json:1-36](file://third_party/sandbox-runtime/native-integrity.json#L1-L36)

## 独立构建发布物边界校验

`scripts/check-standalone-boundary.mjs` 的职责与 `check:source` 完全不同：前者检查真实构建产物依赖图，后者检查仓库中的源码文件。

### 检查步骤

| 步骤 | 数据源 | 断言 |
| --- | --- | --- |
| 读取元数据 | `dist/metafile.json` | 构建已完成并可被独立分析。 |
| 检查退役输入 | `metafile.inputs` 与 `retiredBuildInputs` | 退役源码不得进入 CLI 构建图。 |
| 收集已 emit 输入 | `metafile.outputs` 中 `bytesInOutput > 0` 的 input key | 确定真正进入 bundle 的路径。 |
| 检查必需能力 | 预定义 required array | 全部 TUI 必需能力必须被 emit。 |
| 失败分支 | violations 或 missing capabilities | 抛出具有可读列表的错误。 |
| 成功分支 | 无 violations 且 missing 为空 | 打印独立构建依赖边界已通过。 |

### 必需的 TUI 能力

required 列表要求以下内容最终出现在构建输出的活跃输入中：

| 能力域 | 文件定位 |
| --- | --- |
| 认证会话 | `packages/tui/src/auth/application.ts` |
| 认证会话管理 | `packages/tui/src/runtime/auth-session.ts` |
| 工具链集成 | `packages/tui/src/runtime/mcode-tools-integration.ts` |
| Matrix 账号客户端 | `packages/tui/src/account/matrix-account-client.ts` |
| 签到网关 | `packages/tui/src/checkin/http-gateway.ts` |
| 反馈服务 | `packages/tui/src/runtime/feedback/service.ts` |
| 版本更新客户端 | `packages/tui/src/update/application.ts` |
| 插件注册客户端 | `packages/local-runtime-v2/src/service/plugin-system/plugin/runtime/registry-client.ts` |
| 云端插件客户端 | `packages/local-runtime-v2/src/service/plugin-system/app/cloud-client.ts` |
| 模型目录 provider presets 客户端 | `packages/local-runtime-v2/src/service/model-system/catalog/provider-presets/provider-presets.client.ts` |
| 网络搜索客户端 | `packages/local-runtime/src/web-search/local-web-search-client.ts` |
| 权限 HTTP 云端网关客户端 | `packages/agent-modules/permission/src/http-cloud-gateway-client.ts` |

如果这些文件都没有被 emit 为非零体积构建输入，`check:standalone` 会报告“Required TUI capabilities are absent from the built code”，并按行列出缺失项。

如果退役实现进入了构建，脚本会以“Private host implementation reached the CLI build”失败，并按行列出冲突的输入键。

```mermaid
sequenceDiagram
    participant CI as "CI 或开发者"
    participant Script as "check-standalone-boundary.mjs"
    participant Meta as "dist/metafile.json"
    participant Retired as "retiredBuildInputs"
    participant Required as "required TUI capability list"

    CI->>Script: 运行 pnpm check:standalone
    Script->>Meta: 读取 inputs 与 outputs
    Meta-->>Script: 构建输入输出映射
    Script->>Retired: 检查 inputs 前缀
    Retired-->>Script: 退役输入列表
    Script->>Required: 筛选 bytesInOutput > 0
    Required-->>Script: 已 emit 活跃输入
    Script->>Script: 对比 required 与 emitted
    alt 存在退役输入
        Script-->>CI: 报错：私人主机实现已进入 CLI 构建
    else 缺失必需能力
        Script-->>CI: 报错：所需 TUI 能力不在独立构建中
    else 全部通过
        Script-->>CI: 构建边界校验通过
    end
```

**图表来源**
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)

**本节来源**
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)

## .gitleaks 密钥扫描策略

`.gitleaks.toml` 定义了仓库级与历史提交的凭据扫描基线。它继承默认规则，并通过 allowlist 精确收窄误报。整体规则包含：

- 标题表明这是 MiniMax Code 源与历史的扫描配置。
- `[extend] useDefault = true` 启用 gitleaks 内置密钥特征集。
- `[[rules]]` 注册 `generic-api-key` 作为基础规则。
- `[[rules.allowlists]]` 分别定义合法上下文、匹配路径和正则目标。

当前 allowlist 覆盖了以下低风险场景：

| 白名单上下文 | 条件 |
| --- | --- |
| 权限翻译键 | 指定 bash checker 文件与精确 label key。 |
| 桌面快捷键说明 | 技能 SKILL.md 中的键盘组合示例。 |
| 分页占位符 | Lark IM 参考资料中以明确 `xxxx` 结尾的页 token。 |
| PDF 表单字段 | 样例意大利签证案例中的 form field key。 |
| TUI next-prompt 快捷键 | TUI 引擎绑定文件中的组合键常量。 |
| 已打包 TUI 快捷键与权限键 | `dist/chunks` 内 chunk 与 launcher JavaScript。 |
| node-forge PKCS12 算法名 | 打包产物中的算法名称常量。 |
| IM 绑定迁移守卫 | 打包 chunk 中的属性判空逻辑片段。 |
| node-forge PKCS12 函数别名 | 打包 chunk 中的 `generateKey` 赋值片段。 |
| 隐私回归占位标记 | 错误上报隐私测试中的合成 SECRET。 |

所有 allowlist 均要求满足 AND 条件中的路径与 regexes 同时匹配，避免宽泛路径带来的误放行。

**本节来源**
- [.gitleaks.toml:1-76](file://.gitleaks.toml#L1-L76)

## CI 与本地验证调用方式

项目的公开源与构建边界不是孤立脚本，而是 CI Pipeline 的第一类检查。

### Source Candidate 流水线

`source-candidate.yml` 至少完成以下步骤：

1. 以指定 ref 拉取完整历史。
2. 安装依赖并准备 Node 环境。
3. 导出提交源为 tar.gz。
4. 将候选源解压到审计目录。
5. 使用 setup-gitleaks action。
6. 对整个 Git 历史执行 `gitleaks git --redact --config .gitleaks.toml --log-opts=--all`。
7. 对导出源目录执行 `gitleaks dir <audit-dir> --redact --config .gitleaks.toml`。
8. 下载产物并在 Linux/macOS 上冷安装、验证。
9. 在 Linux 上将候选 dist 目录再次交给 gitleaks。
10. 上传候选验证报告和未验证源。

这个流程的关键点是：它不仅扫描提交历史，也扫描被还原出来的发布候选源本身；不仅扫描源代码目录，也扫描 `dist` 目录。

### 安全检查流水线

`security.yml` 使用同样的 gitleaks 命令族，对整库历史、归档源与 dist 执行带 redact 的扫描。redact 的作用是在输出日志时对命中内容脱敏，而不会影响校验结果是否失败。

### 本地验证入口

本地推荐入口包括：

| 操作 | 建议命令 |
| --- | --- |
| 生成源清单 | `pnpm check:source --write` |
| 校验清单一致性 | `pnpm check:source` |
| 校验独立构建边界 | `pnpm check:standalone` |
| 运行与 CI 一致的 gates | `pnpm verify` |
| 查看 gates 列表 | `pnpm verify --list` |
| 文档相关最小验证 | `pnpm verify --profile docs` |
| 测试工作区技能参考 | 参见 testing-workflow SKILL.md |

**本节来源**
- [.github/workflows/source-candidate.yml:35-105](file://.github/workflows/source-candidate.yml#L35-L105)
- [.github/workflows/security.yml:26-45](file://.github/workflows/security.yml#L26-L45)
- [.agents/skills/testing-workflow/SKILL.md:38-39](file://.agents/skills/testing-workflow/SKILL.md#L38-L39)

## 执行示例与常见失败处理

### `pnpm check:source --write`

典型场景：新增了文件、删除了文件、移动了文件布局，或需要刷新 `release/public-source.json`。

执行过程为：

1. 递归扫描仓库。
2. 跳过已知构建缓存和生成目录。
3. 若遇到符号链接立即失败。
4. 检查 LICENSE sha256。
5. 逐项检查退役源、`.env`、内部源码引用、凭据模式。
6. 校验包的 license、workspace 依赖与 exports 目标。
7. 校验 third-party sandbox runtime 原生文件摘要。
8. 调用公共 Plugin 契约校验。
9. 若通过，写出 `release/public-source.json`。
10. 控制台输出记录的 reviewed source path 数量。

常见失败原因及处理：

| 错误信息要点 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 需要显式审查 | 新建或移动了符号链接 | 在 PR 中注明真实目标路径，改为普通文件或经过审批。 |
| LICENSE | 仓库根 LICENSE 已被修改 | 恢复受审 MIT 文本。 |
| retired source | 新增或恢复了退役模块路径 | 从公开源移除，或正式推进其可公开发布流程。 |
| environment file | 提交了真实 `.env` | 改用 `.env.example`，并将真实变量移出仓库。 |
| internal source reference | 代码中包含内部域名、IDLS 或本地绝对路径 | 改用公开可发布的抽象或占位配置。 |
| possible embedded credential | 出现了私钥、GitHub token 或 API key | 移到密钥管理系统，测试使用占位值。 |
| missing open-source license | 包缺少 `license` 或 `UNLICENSED` | 补充有效开源许可证。 |
| unknown workspace | 使用了 `workspace:` 但未在提取元数据中声明包 | 将包加入 `packageRoots`。 |
| missing export | `exports` target 经规范转换后找不到源文件 | 修正导出路径或删除无效 target。 |
| native helper integrity mismatch | 原生日志文件变化或未同步新 sha256 | 同步 `native-integrity.json`。 |

### `pnpm check:source`

典型场景：PR 提交后验证本次更改是否破坏公开源清单。

默认行为如下：

1. 重新扫描工作区。
2. 与 `release/public-source.json` 中的 files 数组做集合比较。
3. 列出 missing 与 added。
4. 任一差异即抛出“Source inventory changed; review before updating.”。
5. 无差异时打印通过统计。

| 常见错误 | 含义 | 解决方向 |
| --- | --- | --- |
| Source inventory changed | 当前目录结构与已提交清单不一致 | 人工审查变更文件后执行 `pnpm check:source --write`。 |
| Missing 与 Added 列表 | 清单与实际文件系统不符 | 不要跳过检查，应提交更新后的清单。 |
| Public source check failed | 扫描中发现内容级别违规 | 修复许可证、退役路径、`.env`、内部地址或凭据。 |

### `pnpm check:standalone`

典型场景：构建完成后确认 CLI 边界没有被私自扩展。

| 常见失败 | 触发条件 | 处理建议 |
| --- | --- | --- |
| Private host implementation reached the CLI build | 某输入前缀匹配 `retiredBuildInputs` | 从构建输入图剥离私人宿主实现，而非降低约束。 |
| Required TUI capabilities are absent from the built code | 预定义的能力文件没有进入产出 | 确认构建 entrypoint、依赖传递与 tui-capability 契约没有被重构破坏。 |
| 构建元数据不存在 | `dist/metafile.json` 未生成 | 先运行构建流程。 |

#### 典型失败顺序

```mermaid
flowchart TD
    Start(["pnpm check:standalone"]) --> BuildCheck{"dist/metafile.json 是否存在"}
    BuildCheck -->|否| FailureBuild["先执行独立构建"]
    BuildCheck -->|是| RetiredInput{"输入匹配退役路径"}
    RetiredInput -->|是| FailureHost["失败：私人主机实现进入 CLI"]
    RetiredInput -->|否| Emits["收集 bytesInOutput > 0 的输入"]
    Emits --> Required{"required TUI capability 是否全部存在"}
    Required -->|否| FailureCapability["失败：TUI 能力缺失"]
    Required -->|是| Success["打印构建依赖边界通过"]
```

**图表来源**
- [scripts/check-standalone-boundary.mjs:8-33](file://scripts/check-standalone-boundary.mjs#L8-L33)

**本节来源**
- [scripts/source-inventory.mjs:20-150](file://scripts/source-inventory.mjs#L20-L150)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)
- [AGENTS.md:20-65](file://AGENTS.md#L20-L65)

## 架构关系总图

下图汇总了公开源审计的两个核心脚本、共享常量、清单、构建产物和 CI 之间的依赖关系。它体现了“源码检查 + 构建边界检查 + 历史凭据扫描 + 第三方完整性校验”四层防线。

```mermaid
graph TB
    subgraph "本地与 CI"
      Developer["开发者与 GitHub Actions"]
    end

    subgraph "公开源审计"
      Inventory["scripts/source-inventory.mjs"]
      Boundary["scripts/check-standalone-boundary.mjs"]
      Gitleaks[".gitleaks.toml"]
    end

    subgraph "共享约定"
      Retired["scripts/lib/retired-sources.mjs"]
      Policy["scripts/lib/public-text-policy.mjs"]
      Extraction["release/extraction.json"]
      PluginContract["tools/plugins/validate-plugin.mjs"]
    end

    subgraph "发布契约"
      PublicSource["release/public-source.json"]
      Metafile["dist/metafile.json"]
      Integrity["third_party/sandbox-runtime/native-integrity.json"]
      PackageManifests["packages/*/package.json"]
    end

    subgraph "扫描结果"
      ListChanged["清单差异"]
      ContentFail["内容违规"]
      BuildFail["构建边界失败"]
      KeyWarning["gitleaks 告警"]
    end

    Developer --> Inventory
    Developer --> Boundary
    Developer --> Gitleaks

    Inventory --> PublicSource
    Inventory --> Extraction
    Inventory --> Policy
    Inventory --> Retired
    Inventory --> PackageManifests
    Inventory --> Integrity
    Inventory --> PluginContract

    Boundary --> Metafile
    Boundary --> Retired

    Gitleaks --> Developer
    Inventory --> ListChanged
    Inventory --> ContentFail
    Boundary --> BuildFail
    Gitleaks --> KeyWarning
```

**图表来源**
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)
- [scripts/lib/retired-sources.mjs:1-38](file://scripts/lib/retired-sources.mjs#L1-L38)
- [scripts/lib/public-text-policy.mjs:1-6](file://scripts/lib/public-text-policy.mjs#L1-L6)
- [.gitleaks.toml:1-76](file://.gitleaks.toml#L1-L76)
- [third_party/sandbox-runtime/native-integrity.json:1-36](file://third_party/sandbox-runtime/native-integrity.json#L1-L36)

## 实践建议

1. 优先调整文件内容，其次才调整文件布局；layout change 会影响同步流程、清单和审查成本。
2. 新增公开文件后始终使用 `pnpm check:source --write`，并由 `pnpm check:source` 重新确认 diff 为零。
3. 不要通过放宽 `--write` 的行为绕过 `pnpm check:source` 的内容校验。
4. 退役路径既不能在源码中出现，也不得进入构建图；新增路径应判断自己属于哪一类边界。
5. 修改 `exports`、`packageRoots` 或废弃/启用代码路径后，应联动运行类型检查、导出生成、清单和构建边界校验。
6. 原生助手升级时，先重建或拉取新版本文件，再用 `pnpm check:source` 验证摘要，最后统一提交二进制和 `native-integrity.json`。
7. 依赖 gitleaks 作为密钥门禁时，优先通过精确 allowlist 消除误报，而不是全局关闭规则。
8. 打开 PR 前应运行 `pnpm verify`，因为它是 CI 顺序的本地镜像。

**本节来源**
- [AGENTS.md:1-65](file://AGENTS.md#L1-L65)
- [package.json:15-35](file://package.json#L15-L35)