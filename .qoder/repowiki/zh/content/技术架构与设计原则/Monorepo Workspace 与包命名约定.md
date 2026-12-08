# Monorepo Workspace 与包命名约定

<cite>
**本文引用的文件**
- [pnpm-workspace.yaml](file://pnpm-workspace.yaml)
- [package.json](file://package.json)
- [tsconfig.standalone.json](file://tsconfig.standalone.json)
- [tsconfig.node.json](file://tsconfig.node.json)
- [scripts/gen-tsconfig-paths.mjs](file://scripts/gen-tsconfig-paths.mjs)
- [scripts/lib/package-exports.mjs](file://scripts/lib/package-exports.mjs)
- [scripts/lib/release-metadata.mjs](file://scripts/lib/release-metadata.mjs)
- [scripts/build.mjs](file://scripts/build.mjs)
- [release/extraction.json](file://release/extraction.json)
- [.npmrc](file://.npmrc)
- [packages/agent-core/package.json](file://packages/agent-core/package.json)
- [third_party/pi-mono/packages/ai/package.json](file://third_party/pi-mono/packages/ai/package.json)
- [third_party/sandbox-runtime/package.json](file://third_party/sandbox-runtime/package.json)
- [.github/workflows/ci.yml](file:.github/workflows/ci.yml)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言

这是一个以 `pnpm` 工作空间为中心的 Monorepo：所有业务代码、工具包和第三方 vendored 包都被组织为工作空间包，由根包的脚本统一安装、类型检查、构建和发布。本文面向希望理解以下问题的开发者：

- `pnpm install`、`pnpm build` 和 `tsc -p tsconfig.standalone.json` 如何受 `pnpm-workspace.yaml`、`release/extraction.json` 以及各包 `package.json` 的 `exports` 控制。
- 为什么 `third_party/pi-mono/packages/*` 和 `third_party/sandbox-runtime` 也属于工作空间包。
- `@mavis/*` 命名空间代表“仓库内的私有 workspace 包”，并且这些包不应被当作独立的 npm API 发布。
- TypeScript path mapping 是如何根据 `packageRoots` 和包的 `exports` 自动生成的。
- 新增包或新增导出子路径时为什么必须运行 `pnpm gen:tsconfig`。
- `--write` 模式与默认校验模式的输出差异，以及重复 specifier 的错误语义。
- Node 引擎约束和 `pnpm onlyBuiltDependencies`、`pnpm overrides` 的影响。

本文不复制源码内容，而通过文件路径和行号定位实现位置；非技术读者可以只看“架构总览”和“工作流程”类图示。

## 项目结构

整个仓库围绕四个层次组织：

| 层次 | 内容 | 主要配置文件 |
|---|---|---|
| 工作空间契约 | 声明哪些目录是 pnpm 工作空间包 | [pnpm-workspace.yaml](file://pnpm-workspace.yaml) |
| 机器可读元数据 | 声明当前构建包含哪些包 | [release/extraction.json](file://release/extraction.json) |
| TypeScript 路径映射 | 将包导出子路径指向工作空间中的真实源文件 | [tsconfig.standalone.json](file://tsconfig.standalone.json) |
| 生成器 | 从元数据和 `package.json` 自动生成路径映射 | [scripts/gen-tsconfig-paths.mjs](file://scripts/gen-tsconfig-paths.mjs)、[scripts/lib/package-exports.mjs](file://scripts/lib/package-exports.mjs) |

```mermaid
graph TB
  Workspace["pnpm-workspace.yaml<br/>声明工作空间包清单"]
  Extraction["release/extraction.json<br/>声明 packageRoots 与源码基线"]
  Gen["scripts/gen-tsconfig-paths.mjs"]
  Exports["scripts/lib/package-exports.mjs"]
  PackageJson["包 package.json<br/>name、exports、types"]
  Standalone["tsconfig.standalone.json<br/>compilerOptions.paths"]
  Build["scripts/build.mjs<br/>esbuild 打包入口"]

  Workspace --> Extraction
  Extraction --> Gen
  Gen --> Exports
  Exports --> PackageJson
  Gen --> Standalone
  Extraction --> Build
  Standalone --> Build
```

**图表来源**
- [pnpm-workspace.yaml:1-33](file://pnpm-workspace.yaml#L1-L33)
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)
- [scripts/gen-tsconfig-paths.mjs:1-56](file://scripts/gen-tsconfig-paths.mjs#L1-L56)
- [scripts/lib/package-exports.mjs:1-41](file://scripts/lib/package-exports.mjs#L1-L41)
- [tsconfig.standalone.json:1-10](file://tsconfig.standalone.json#L1-L10)
- [scripts/build.mjs:1-60](file://scripts/build.mjs#L1-L60)

**章节来源**
- [pnpm-workspace.yaml:1-33](file://pnpm-workspace.yaml#L1-L33)
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)

## 核心组件

### pnpm 工作空间清单

[pnpm-workspace.yaml](file://pnpm-workspace.yaml) 的 `packages` 数组是当前仓库唯一的工作空间清单。它共维护 30 多个条目，其中：

| 分类 | 作用 | 示例 |
|---|---|---|
| 主仓库业务包 | `packages/*` 下的核心模块 | `packages/config`、`packages/shared` |
| Agent 模块集合 | `packages/agent-modules/*` | `background-task`、`permission`、`skill` |
| 运行时 | `local-runtime`、`local-runtime-v2` | 本地会话与服务层 |
| 第三方 vendored 包 | `third_party/pi-mono/packages/*` | `pi-agent-core`、`pi-ai` |
| 沙箱运行时 | `third_party/sandbox-runtime` | `@minimax/mcode-sandbox-runtime` |
| OAuth 与工具宿主 | 认证协议和外部工具宿主 | `oauth-core`、`mcode-tools-host` |
| 对外 SDK 原型 | 跨语言客户端 SDK | `code-sdk` |

由于 `.npmrc` 使用 `node-linker=hoisted`，包之间按平铺方式解析，但工作空间语义仍由 `pnpm-workspace.yaml` 决定——只有出现在该清单中的目录才会被 `pnpm` 识别为可解析、可构建、可测试的工作空间单元。

**章节来源**
- [pnpm-workspace.yaml:1-33](file://pnpm-workspace.yaml#L1-L33)
- [.npmrc:1-2](file://.npmrc#L1-L2)

### 机器可读的包范围

[release/extraction.json](file://release/extraction.json) 的 `packageRoots` 数组定义了当前构建所承认的源码包范围。与 `pnpm-workspace.yaml` 相比，这份清单更偏向“构建与验证输入”：它不仅列出 `packages/*` 下每个带 `package.json` 的目录，还显式列出了 `third_party/pi-mono/packages/agent`、`ai`、`coding-agent`、`tui`，以及 `third_party/sandbox-runtime`。

[scripts/lib/release-metadata.mjs](file://scripts/lib/release-metadata.mjs) 提供 `readExtraction`、`extractionPath`、`inventoryPath` 等常量读取接口，避免其他脚本硬编码 `release/extraction.json`。这使包范围变更集中在单一数据源中。

**章节来源**
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)
- [scripts/lib/release-metadata.mjs:1-23](file://scripts/lib/release-metadata.mjs#L1-L23)

### @mavis/* 命名空间的含义

`@mavis/*` 用于标识 MiniMax Code 仓库内的私有 workspace 包。这类包的典型特征是：

| 特征 | 含义 |
|---|---|
| 命名空间前缀 | `@mavis/<package>` |
| 版本约束 | 其他包通常使用 `workspace:^` 引用 |
| 目标平台 | 仓库内消费方直接从源码解析，不需要进入内部 registry |
| 发布意图 | 通常带有 `private: true`，不作为独立 npm API 发布 |

例如，[packages/agent-core/package.json](file://packages/agent-core/package.json) 把自身注册为 `@mavis/agent-core`，并在 `dependencies` 中使用 `workspace:^` 直接依赖同仓库的其他 `@mavis/*` 包。这意味着构建系统应当将其视为内部实现细节，而不是对外的稳定 npm 接口。

与之对应，`third_party/pi-mono/packages/*` 中的包虽然不属于 `@mavis/*`，但它们同样通过 `workspace:*` 引用进入工作空间图，并在 `release/extraction.json` 中被显式列入 `packageRoots`，从而获得相同的 TypeScript path 和源码解析支持。

**章节来源**
- [packages/agent-core/package.json:1-90](file://packages/agent-core/package.json#L1-L90)
- [release/extraction.json:5-38](file://release/extraction.json#L5-L38)

## 架构总览

下图展示 `install`、`build` 和 `typecheck` 三条主干流程之间的关系。三者共享同一个基础事实：工作空间包、包名、包根目录和导出子路径来自同一套源码元数据。

```mermaid
flowchart LR
  PNPM["pnpm install"]
  TSConfigGen["pnpm gen:tsconfig"]
  Typecheck["pnpm typecheck"]
  Build["pnpm build"]

  WorkspaceYaml["pnpm-workspace.yaml"]
  Extraction["release/extraction.json"]
  PackageExports["各包 package.json.exports"]
  PathsFile["tsconfig.standalone.json"]

  PNPM --> WorkspaceYml2["pnpm 工作空间图"]
  WorkspaceYml2 --> Resolved["@mavis/*、@earendil-works/*、第三方包"]

  TSConfigGen --> PathMap["compilerOptions.paths"]
  PathMap --> Typecheck

  Extraction --> TSConfigGen
  PackageExports --> TSConfigGen

  Extraction --> Build
  PathsFile --> Build
```

**图表来源**
- [pnpm-workspace.yaml:1-33](file://pnpm-workspace.yaml#L1-L33)
- [release/extraction.json:5-38](file://release/extraction.json#L5-L38)
- [scripts/gen-tsconfig-paths.mjs:1-56](file://scripts/gen-tsconfig-paths.mjs#L1-L56)
- [scripts/lib/package-exports.mjs:1-41](file://scripts/lib/package-exports.mjs#L1-L41)
- [scripts/build.mjs:20-60](file://scripts/build.mjs#L20-L60)
- [tsconfig.standalone.json:1-10](file://tsconfig.standalone.json#L1-L10)

### 三类命令的约束差异

| 命令 | 主要输入 | 主要职责 | 失败策略 |
|---|---|---|---|
| `pnpm install --frozen-lockfile` | [pnpm-workspace.yaml](file://pnpm-workspace.yaml) 与锁文件 | 创建工作空间图并安装依赖 | 锁定不一致时失败 |
| `pnpm check:tsconfig` | [release/extraction.json](file://release/extraction.json)、各包 `exports`、[tsconfig.standalone.json](file://tsconfig.standalone.json) | 校验已提交的路径映射是否漂移 | 有差异时抛出错误 |
| `pnpm gen:tsconfig` | 同上 | 覆盖写入 `tsconfig.standalone.json` 的 `paths` | 成功记录新路径数量 |
| `pnpm build` | [release/extraction.json](file://release/extraction.json)、`tsconfig.standalone.json`、[scripts/build.mjs](file://scripts/build.mjs) | esbuild 打包 TUI 和相关入口 | 找不到工作空间导出或源码时报错 |
| `pnpm typecheck` | [tsconfig.standalone.json](file://tsconfig.standalone.json) 和 [tsconfig.node.json](file://tsconfig.node.json) | 基于源码 TypeScript 类型检查 | 类型不匹配时失败 |

**章节来源**
- [package.json:12-32](file://package.json#L12-L32)
- [scripts/gen-tsconfig-paths.mjs:1-56](file://scripts/gen-tsconfig-paths.mjs#L1-L56)
- [scripts/build.mjs:20-120](file://scripts/build.mjs#L20-L120)

## 详细组件分析

### TypeScript 路径映射的生成机制

TypeScript path mapping的核心问题是：发布的包指向 `dist`，而开发期需要解析 `src`。`scripts/gen-tsconfig-paths.mjs` 通过三步完成这个桥接。

第一步读取生成器需要的包范围。[scripts/lib/release-metadata.mjs](file://scripts/lib/release-metadata.mjs) 暴露 `extractionPath` 和 `readExtraction`，让 `gen-tsconfig-paths.mjs` 可以从 [release/extraction.json](file://release/extraction.json) 取得 `packageRoots`。

第二步枚举所有包的 `exports`。[scripts/lib/package-exports.mjs](file://scripts/lib/package-exports.mjs) 的 `packageExportEntries` 遍历每个包的 `package.json`，然后对其 `exports` 逐项取值。当 `exports` 值是字符串时直接使用；当它是对象时取 `types`、`import`、`default` 中最先出现的值。如果某个包的 `package.json` 没有 `exports`，函数回退到 `manifest.types`。

第三步把包导出子路径转换成本地源码相对路径。`sourceOf` 函数执行三个替换：

| 输入片段 | 替换结果 |
|---|---|
| `./dist/...` | 变为 `./src/...` |
| `.d.ts` | 变为 `.ts` |
| `.js` | 变为 `.ts` |

最终的 map key 是 `manifest.name + subpath`，即包名拼接导出子路径；map value 是仓库相对源码路径。生成的结构最终写入 [tsconfig.standalone.json](file://tsconfig.standalone.json) 的 `compilerOptions.paths`。

```mermaid
flowchart TD
  Start(["开始"]) --> ReadExtraction["读取 release/extraction.json<br/>获取 packageRoots"]
  ReadExtraction --> LoopPackages["遍历每个 packageRoot"]
  LoopPackages --> ReadManifest["读取包 package.json"]
  ReadManifest --> IterateExports["遍历 exports 键"]
  IterateExports --> ResolveTarget["取值 types / import / default"]
  ResolveTarget --> NormalizeSource["dist 转 src<br/>.d.ts 转 .ts<br/>.js 转 .ts"]
  NormalizeSource --> CollectEntry["收集 specifier 和文件路径"]
  CollectEntry --> CheckDuplicate{"specifier 重复？"}
  CheckDuplicate -->|是| ThrowDuplicate["抛出重复导出错误"]
  CheckDuplicate -->|否| NextPackage{"还有下一个包？"}
  NextPackage -->|是| LoopPackages
  NextPackage -->|否| WriteOrCheck{"是否传入 --write？"}
  WriteOrCheck -->|是| WritePaths["覆盖写入 tsconfig.standalone.json paths"]
  WriteOrCheck -->|否| CompareWithCommitted["对比已提交 paths"]
  CompareWithCommitted --> DriftFound{"是否存在漂移？"}
  DriftFound -->|是| ThrowDrift["提示运行 pnpm gen:tsconfig"]
  DriftFound -->|否| ExitSuccess["报告路径数量一致"]
```

**图表来源**
- [scripts/gen-tsconfig-paths.mjs:1-56](file://scripts/gen-tsconfig-paths.mjs#L1-L56)
- [scripts/lib/package-exports.mjs:1-41](file://scripts/lib/package-exports.mjs#L1-L41)
- [release/extraction.json:5-38](file://release/extraction.json#L5-L38)

**章节来源**
- [scripts/gen-tsconfig-paths.mjs:1-56](file://scripts/gen-tsconfig-paths.mjs#L1-L56)
- [scripts/lib/package-exports.mjs:1-41](file://scripts/lib/package-exports.mjs#L1-L41)
- [scripts/lib/release-metadata.mjs:1-23](file://scripts/lib/release-metadata.mjs#L1-L23)

### --write 与校验模式的输出差异

默认模式下，脚本不会修改任何文件，而是比较期望的 map 与实际提交的文件内容：

| 情况 | 行为 |
|---|---|
| 某个 specifier 的实际值与期望值不同 | 报告该行 specifier 的期望值和实际值 |
| 存在已提交 specifier，但没有被任何包声明 | 报告该 specifier 未被 `release/extraction.json` 中的包声明 |
| 完全一致 | 打印路径总数并正常退出 |
| 出现异常 | 抛出错误消息，提示运行 `pnpm gen:tsconfig`，并把差异逐行列出 |

`--write` 模式则直接计算 `expected`，覆盖写入 `compilerOptions.paths`，随后打印“记录了 N 个包路径”。这两种模式的分工清晰：默认模式保证 committed 配置不会被手工静默破坏，`--write` 模式承担生成任务。

**章节来源**
- [scripts/gen-tsconfig-paths.mjs:26-55](file://scripts/gen-tsconfig-paths.mjs#L26-L55)

### 重复 specifier 的错误语义

`scripts/gen-tsconfig-paths.mjs` 在写入前检查 `paths[specifier]` 是否已存在。如果发现重复 specifier，会立即抛出错误，消息包含第一次出现的路径和新计算出的文件路径。

这一设计带来两个明确语义：

1. 重复 specifier 不是警告，而是构建失败信号。
2. 错误消息同时给出两条可能原因的位置：第一个冲突发生点和当前候选点。

因此，当你在不同包或不同导出层级中写出相同 specifier 时，TypeScript 路径映射不会静默采用其中一条，而是强制你做出选择：要么拆分导出命名，要么确认哪个包拥有该 specifier。

```mermaid
flowchart TD
  Entry(["处理某条导出"]) --> KeyExists{"paths 中已有 specifier？"}
  KeyExists -->|否| Store["写入 paths[specifier] = [file]"]
  KeyExists -->|是| ReportError["抛出 Duplicate export specifier 错误"]
  Store --> Continue(["继续处理"])
  ReportError --> Fail(["终止生成"])
```

**图表来源**
- [scripts/gen-tsconfig-paths.mjs:19-27](file://scripts/gen-tsconfig-paths.mjs#L19-L27)

**章节来源**
- [scripts/gen-tsconfig-paths.mjs:19-27](file://scripts/gen-tsconfig-paths.mjs#L19-L27)

### 第三方 vendored 包与工作空间包的兼容策略

`third_party/pi-mono/packages/ai` 虽然来自外部上游仓库，但它在此仓库中表现出工作空间包的行为。它的 `package.json` 定义 name、`exports` 和 `private: true`，并通过 `engines` 声明 Node 版本。[release/extraction.json](file://release/extraction.json) 把 `third_party/pi-mono/packages/agent`、`ai`、`coding-agent`、`tui` 加入 `packageRoots`，于是 `gen-tsconfig-paths.mjs` 会为它们生成类似 `@earendil-works/pi-ai/anthropic` 的路径映射。

值得注意的是，该类包通常把 `exports` 的值指向 `./dist/...`。此时 `sourceOf` 会把 `./dist/providers/anthropic.js` 转为 `./src/providers/anthropic.ts`。如果上游包尚未同步更新其 `src`，则 typecheck 阶段会在解析后暴露类型缺失，但这正是生成器的设计意图：把 vendored 包纳入统一源码解析通道，而不是让它逃逸为普通 node_modules 二进制产物。

```mermaid
classDiagram
    class 工作空间包 {
        +string name
        +Object exports
        +string types
        +string private
        +resolve() 源码路径
    }

    class Mavis包 {
        +string name "@mavis/*"
        +string deps "workspace:^"
        +boolean internalApi
    }

    class Vendored包 {
        +string name "@earendil-works/*"
        +string exportsTarget "./dist/*"
        +boolean private
    }

    class SandboxRuntime {
        +string name "@minimax/mcode-sandbox-runtime"
        +string exports "."
        +string exports "package.json"
    }

    工作空间包 <|-- Mavis包
    工作空间包 <|-- Vendored包
    工作空间包 <|-- SandboxRuntime
```

**图表来源**
- [packages/agent-core/package.json:1-20](file://packages/agent-core/package.json#L1-L20)
- [third_party/pi-mono/packages/ai/package.json:1-25](file://third_party/pi-mono/packages/ai/package.json#L1-L25)
- [third_party/sandbox-runtime/package.json:1-20](file://third_party/sandbox-runtime/package.json#L1-L20)

**章节来源**
- [third_party/pi-mono/packages/ai/package.json:1-97](file://third_party/pi-mono/packages/ai/package.json#L1-L97)
- [third_party/sandbox-runtime/package.json:1-34](file://third_party/sandbox-runtime/package.json#L1-L34)
- [release/extraction.json:5-38](file://release/extraction.json#L5-L38)

### 构建系统中的工作空间解析

[scripts/build.mjs](file://scripts/build.mjs) 是独立于 TypeScript 的类型检查之外的另一个消费者。它首先用 `readExtraction` 读取 `packageRoots`，再构造一个从 `package.name` 到包目录和 manifest 的 Map。接着通过自定义 esbuild 插件处理形如 `@mavis/...` 或 `@earendil-works/...` 的 specifier：

1. 取出包名前缀。
2. 若命中工作空间包，则尝试根据 `exports[subpath]` 确定导出目标。
3. 若导出目标是 `./dist/...`，则转换为 `./src/...`。
4. 若找不到导出或导出的不是字符串，抛出 `Unmapped workspace export`。
5. 若转换后的源码不存在或跳转到包目录之外，抛出 `Missing workspace source`。

这条链路说明：工作空间导出不仅是 TypeScript 类型系统的概念，也是构建期 bundling 的概念。如果导出只存在于 `exports` 但没有对应的源文件，构建期就会报错，而不是等到运行期才发现引用错误。

```mermaid
sequenceDiagram
  participant Dev as "开发者"
  participant Build as "scripts/build.mjs"
  participant Meta as "release/extraction.json"
  participant Esbuild as "esbuild 插件"
  participant Pkg as "包 package.json"
  participant FS as "文件系统"

  Dev->>Build: 运行 pnpm build
  Build->>Meta: 读取 packageRoots
  Meta-->>Build: 包根列表
  Build->>Esbuild: 注册工作空间源码插件
  Dev->>Esbuild: 导入 @mavis/* 或 @earendil-works/*
  Esbuild->>Pkg: 查找 package.name 与 exports
  Pkg-->>Esbuild: 返回导出目标
  Esbuild->>FS: 将 dist 转为 src 并验证存在性
  alt 导出未映射或源文件缺失
    Esbuild-->>Dev: 抛出 Unmapped workspace export 或 Missing workspace source
  else 正确映射
    Esbuild-->>Dev: 返回源码路径供编译
  end
```

**图表来源**
- [scripts/build.mjs:20-120](file://scripts/build.mjs#L20-L120)
- [release/extraction.json:5-38](file://release/extraction.json#L5-L38)
- [scripts/lib/release-metadata.mjs:14-23](file://scripts/lib/release-metadata.mjs#L14-L23)

**章节来源**
- [scripts/build.mjs:20-120](file://scripts/build.mjs#L20-L120)

### 类型检查的配置继承

[Tsconfig.standalone.json](file://tsconfig.standalone.json) 只声明 noEmit、baseUrl 以及大量 `paths`，真正的基础编译器选项来自 [tsconfig.node.json](file://tsconfig.node.json)。后者指定 ES2022、NodeNext 模块解析、严格模式、verbatimModuleSyntax、skipLibCheck 等。

这造成一个重要约定：新增导出路径不会改变类型检查策略，只会增加 `paths` 条目。因此，维护 TypeScript 一致性主要依赖 `gen-tsconfig-paths.mjs`，而不是手动编辑 `tsconfig.standalone.json`。

**章节来源**
- [tsconfig.standalone.json:1-10](file://tsconfig.standalone.json#L1-L10)
- [tsconfig.node.json:1-18](file://tsconfig.node.json#L1-L18)

## 依赖关系分析

### pnpm install 的行为

`pnpm install` 首先解析 [pnpm-workspace.yaml](file://pnpm-workspace.yaml)，建立工作空间图。所有被列出的包都参与依赖图和生命周期脚本解析。`.npmrc` 中的 `node-linker=hoisted` 决定了包依赖的安装形态，但不替代工作空间语义。

对于 `third_party/sandbox-runtime` 这类具有自己 `package.json`、`exports`、`scripts` 和依赖图的 vendored 包，它也成为 pnpm 节点图中的一个节点。CI 中的 `pnpm install --frozen-lockfile` 会拒绝锁文件和工作空间图不一致的情况。

### Node 引擎约束

[package.json](file://package.json) 在 `engines.node` 中声明：

| 允许区间 | 目的 |
|---|---|
| `>=22.19 <23` | 覆盖 22 系列最新补丁版本 |
| `>=24.2 <27` | 覆盖 24 及以上短期支持区间，但不包含未来不兼容主版本 |

CI 固定使用 Node 24。这种写法的好处是：新 Node LTS 上线后，可以在不升级 CI Node 的前提下等待引擎上限放宽，而不是随 Node 每次升版就改规则。

**章节来源**
- [package.json:1-12](file://package.json#L1-L12)
- [.github/workflows/ci.yml:70-84](file:.github/workflows/ci.yml#L70-L84)

### onlyBuiltDependencies 的影响

[package.json](file://package.json) 中配置了 `pnpm.onlyBuiltDependencies`：

| 包 | 影响 |
|---|---|
| `better-sqlite3` | 允许本地原生扩展在 pnpm hoisted 布局下重新构建，而不是阻止构建 |
| `esbuild` | 允许 `@esbuild/win32-x64` 等平台包按需重建原生二进制 |
| `node-pty` | 允许终端子系统所需的原生扩展在本地重建 |

这三位都属于“安装时需要原生构建”的包。通过白名单，pnpm 只对这些包放行 `postinstall`/native rebuild，其余包不再执行不必要的构建钩子，从而提升依赖安装速度并减少意外系统调用。注意这个白名单应保持稳定：若后续引入新的 native addon，建议显式评估是否加入白名单，而不是扩大全局安装策略。

**章节来源**
- [package.json:56-66](file://package.json#L56-L66)

### overrides 收敛关键依赖的原因

`pnpm.overrides` 用于在工作空间范围内收敛版本，避免出现多个库各自拉入不同的 `react`、`hono` 或 `vitest`。仓库中的收敛项包括：

| 被收敛的包 | 收敛目标 | 合理原因 |
|---|---|---|
| `react`、`react-dom` | `18.3.1` | 防止 UI 相关生态产生 React 多实例 |
| `hono` | `4.13.5` | 保持服务端路由、请求响应模型的版本一致 |
| `vitest` 及相关包 | `4.1.11` | 确保测试框架、coverage 和 Vite 互斥 |
| `vite` | `7.3.6` | 与 `@vitest/coverage-v8` 和 `hono` 的间接依赖保持一致 |
| `@modelcontextprotocol/sdk>@hono/node-server` | `2.0.12` | 精准收敛特定传递依赖 |
| `ajv>fast-uri`、`express-rate-limit>ip-address` | 具体小版本 | 收窄已知链路的二级依赖 |
| `minimatch@>=10.2.5>brace-expansion` | `5.0.9` | 控制 glob 展开实现 |

overrides 并不应该被视为修复上游漏洞的长期手段。它在这里的作用是降低依赖图复杂度，提高安装和类型检查的确定性。若上游版本升级后不再产生冲突，应逐步移除无意义的 override。

**章节来源**
- [package.json:67-78](file://package.json#L67-L78)

### 工作空间依赖引用约定

仓库内部依赖优先使用 `workspace:` 协议，尤其是 `workspace:^`，表示接受工作空间内的版本范围，但不承诺像 npm registry 那样精确绑定。例如，`@mavis/agent-core` 用 `workspace:^` 依赖 `@mavis/protocol`、`@mavis/shared`、`@earendil-works/pi-agent-core` 等。

这样做的语义是：

1. 同一仓库内的消费方始终解析到开发路径，而不是缓存中的旧发布包。
2. 包间解耦仍然通过 `exports` 表达，而不是裸依赖 `dist`。
3. 私有实现可以被安全地重构，而不必担心某个未发布的内部包版本冻结。

**章节来源**
- [packages/agent-core/package.json:57-89](file://packages/agent-core/package.json#L57-L89)

## 性能注意事项

以下建议适用于日常开发和 CI 场景，不依赖于单条源码。

| 操作 | 性能关注点 | 建议 |
|---|---|---|
| `pnpm install` | 工作空间包较多时，依赖图和 lock 验证耗时较高 | 提交前先运行一次 install，避免 CI 因锁文件冲突延迟 |
| `pnpm gen:tsconfig` | 每次都会重新扫描全部 `packageRoots` 和 `exports` | 仅在新增导出、重命名包或调整 `release/extraction.json` 后运行 |
| `pnpm typecheck` | `tsconfig.standalone.json` 路径越多，路径解析开销越大 | 不要让路径中存在废弃或手写残留 |
| `pnpm build` | esbuild 需逐个 resolve 工作空间导出 | 尽量保持 `exports` 最小且明确 |
| `onlyBuiltDependencies` | 白名单越窄，postinstall 越少 | 定期审查是否仍有未列入的原生依赖 |
| CI 构建 | 矩阵任务会并行执行 | 保持 profile 划分，避免 Windows 任务做全量 capability 扫描 |

此外，CI 已经使用 `pnpm install --frozen-lockfile` 配合固定锁版本和固定 Node 版本，这样可以避免网络解析差异导致的间歇性失败。

[本节为通用指导，不直接分析特定源码文件]

## 故障排查指南

### 报错：TypeScript paths 陈旧

常见触发方式是修改了包名、导出子路径、`exports`，或者新增了包，却没有重新生成路径映射。

错误消息形式为“paths are stale; run `pnpm gen:tsconfig`”，其后每行列出一条差异：要么是指定路径期望值与实际不符，要么是已提交的 specifier 没有被任何包声明。解决方式是运行 `pnpm gen:tsconfig`，再由 CI 用默认模式复验。

**章节来源**
- [scripts/gen-tsconfig-paths.mjs:38-55](file://scripts/gen-tsconfig-paths.mjs#L38-L55)

### 报错：Duplicate export specifier

当你为新功能添加导出，而该 specifier 已被另一个包、旧映射或重复导出使用时，生成器会直接抛出错误。错误信息同时显示冲突来源的两个位置，便于快速定位是哪两条 `exports` 产生了别名冲突。

**章节来源**
- [scripts/gen-tsconfig-paths.mjs:20-27](file://scripts/gen-tsconfig-paths.mjs#L20-L27)

### 构建失败：Unmapped workspace export

这说明 esbuild 收到了 `@mavis/*` 或 `@earendil-works/*` 形式的导入，但在 [release/extraction.json](file://release/extraction.json) 的 `packageRoots` 中没有对应包，或者该包的 `exports` 没有包含对应子路径。常见原因是：

- 引入了新包但未加入 `packageRoots`。
- 新增导入指向了未出现在 `exports` 的内部文件。
- `exports` 子路径命名与实际路径不一致。

**章节来源**
- [scripts/build.mjs:30-95](file://scripts/build.mjs#L30-L95)

### 构建失败：Missing workspace source

这通常说明 `exports` 或 TypeScript path 映射转换到了某个并不存在的源文件。`sourceOf` 会把 `dist/xxx.d.ts` 或 `dist/xxx.js` 转成 `src/xxx.ts`，但如果源码不存在，esbuild 会认为工作空间边界不完整。

**章节来源**
- [scripts/build.mjs:90-115](file://scripts/build.mjs#L90-L115)
- [scripts/lib/package-exports.mjs:8-13](file://scripts/lib/package-exports.mjs#L8-L13)

### Node 版本不符合要求

如果 Node 不在 `>=22.19 <23 || >=24.2 <27` 范围内，包管理器或某些平台特性可能不符合预期。CI 固定为 Node 24，建议在本地也切换到受支持的版本，避免因 Node minor 差异导致 native binding 问题。

**章节来源**
- [package.json:5-8](file://package.json#L5-L8)

### 测试或构建中出现 react/hono/vitest 版本不一致

如果项目下游或上游依赖引入了另一份 `react`、`hono` 或 `vitest`，可能出现运行时组件不共享、插件行为不一致或测试覆盖率统计异常。此时应先检查 `pnpm.overrides` 是否覆盖了相应层级；如果需要新增收敛，请记录原因并评审，而不是只在本地临时 patch。

**章节来源**
- [package.json:67-78](file://package.json#L67-L78)

### third_party 包变更后 typecheck 失败

vendored 包的 `exports` 可能指向 `dist`，而生成器假定其对应 `src`。如果上游迁移文件却未同步 `src`，则会暴露类型缺失。处理顺序应该是：

1. 确认该包仍在 `release/extraction.json` 的 `packageRoots` 中。
2. 确认 `exports` 子路径仍然有效。
3. 重新运行 `pnpm gen:tsconfig`。
4. 运行 `pnpm typecheck`。
5. 必要时补齐 `src` 文件或协商上游变更。

**章节来源**
- [third_party/pi-mono/packages/ai/package.json:1-97](file://third_party/pi-mono/packages/ai/package.json#L1-L97)
- [scripts/lib/package-exports.mjs:14-41](file://scripts/lib/package-exports.mjs#L14-L41)

## 结论

本仓库的工作空间模型有三个相互咬合的关键契约：

1. **工作空间契约**：[pnpm-workspace.yaml](file://pnpm-workspace.yaml) 决定哪些目录成为 pnpm 包，进而影响 install、build、typecheck 的范围。
2. **构建契约**：[release/extraction.json](file://release/extraction.json) 是 `gen-tsconfig-paths.mjs` 和 `scripts/build.mjs` 共同读取的真实包清单，其中明确包含 `third_party/pi-mono/packages/*` 与 `third_party/sandbox-runtime`。
3. **导出契约**：每个包的 `package.json.exports` 是 TypeScript path mapping 的唯一权威来源；[tsconfig.standalone.json](file://tsconfig.standalone.json) 只是生成结果。

`@mavis/*` 命名空间标识的是内部私有 workspace 包。它代表“从源码解析”，不代表“可从 npm 公开消费”。构建系统从 `release/extraction.json` 和 `package.json` 推导源码路径，因此在新增包或导出时，必须运行 `pnpm gen:tsconfig`，否则默认校验模式会把路径漂移当作构建失败。

工程实践上建议保持以下习惯：

- 不要手工维护 `tsconfig.standalone.json` 中的 `paths`。
- 不要把 `@mavis/*` 视作稳定的公共 npm API。
- 把 vendored 包视同工作空间包处理，尤其要关注 `exports` 与 `src` 的对应关系。
- 谨慎扩展 `onlyBuiltDependencies` 和 `overrides`，并为每次变更补充必要说明。
- 在 CI 环境中始终使用 `pnpm install --frozen-lockfile` 和受支持的 Node 主版本。