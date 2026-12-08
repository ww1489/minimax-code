# CLI 发布流程步骤

<cite>
**本文引用的文件**
- [scripts/source-candidate.mjs](file://scripts/source-candidate.mjs)
- [scripts/source-inventory.mjs](file://scripts/source-inventory.mjs)
- [scripts/export-source-preview.mjs](file://scripts/export-source-preview.mjs)
- [scripts/package-cli-release.mjs](file://scripts/package-cli-release.mjs)
- [scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs)
- [scripts/verify-cli-release.mjs](file://scripts/verify-cli-release.mjs)
- [scripts/publish-cli-release.mjs](file://scripts/publish-cli-release.mjs)
- [scripts/check-standalone-boundary.mjs](file://scripts/check-standalone-boundary.mjs)
- [scripts/lib/source-archive.mjs](file://scripts/lib/source-archive.mjs)
- [release/extraction.json](file://release/extraction.json)
- [release/public-source.json](file://release/public-source.json)
- [release/dependency-licenses.json](file://release/dependency-licenses.json)
- [third_party/sandbox-runtime/native-integrity.json](file://third_party/sandbox-runtime/native-integrity.json)
- [packages/tui/package.json](file://packages/tui/package.json)
- [package.json](file://package.json)
- [docs/releasing.md](file://docs/releasing.md)
- [.github/workflows/cli-release.yml](file:.github/workflows/cli-release.yml)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与产物特征](#性能与产物特征)
8. [故障排查](#故障排查)
9. [完整维护者演练命令序列](#完整维护者演练命令序列)
10. [结论](#结论)

## 引言

本章记录一次 MiniMax Code CLI 发布的完整时间线。发布不是单条命令，而是「可审计源码导出 → 打包 → 安装验证 → 草稿发布 → 人工回读」的流水线。仓库把源码清单、构建元信息、许可清单和发布目标放在 `release/` 与工作区清单中，把脚本入口放在 `scripts/`，并把最终动作交给 GitHub Actions 在隔离机器上完成。

维护者需要同时理解三条线：

- 公共源码线：`source-candidate`、`source-inventory`、`export-source-preview` 负责从提交生成不可被再次编辑的仅源码快照。
- CLI 产物线：`release-cli` 处理版本分支与标签；`package-cli-release` 读取已有 `dist`、写入 `release.json` 并压缩 tar.gz。
- 校验与发布线：`verify-cli-release` 用全新 npm 安装执行二进制、原生 SQLite、ripgrep 和 smoke/BYOK 测试；`publish-cli-release` 只接受已通过全部安装矩阵的归档。

文档中的每一步都对应仓库中可运行的脚本或工作流阶段，而不是概念性流程。

## 项目结构

CLI 发布涉及根工作区、`packages/tui`、`release`、`third_party`、`scripts` 以及 `.github/workflows/cli-release.yml`。下图将主要文件映射到一次发布中的职责。

```mermaid
graph TB
    ReleaseDocs["docs/releasing.md"]
    Extraction["release/extraction.json"]
    PublicSource["release/public-source.json"]
    DependencyLicenses["release/dependency-licenses.json"]
    NativeIntegrity["third_party/sandbox-runtime/native-integrity.json"]
    RootPackage["package.json"]
    Tuipackage["packages/tui/package.json"]
    Candidate["scripts/source-candidate.mjs"]
    Inventory["scripts/source-inventory.mjs"]
    Preview["scripts/export-source-preview.mjs"]
    CliRelease["scripts/release-cli.mjs"]
    PackageCli["scripts/package-cli-release.mjs"]
    LibRelease["scripts/lib/cli-release.mjs"]
    VerifyCli["scripts/verify-cli-release.mjs"]
    PublishCli["scripts/publish-cli-release.mjs"]
    Workflow[".github/workflows/cli-release.yml"]

    Workflow --> Candidate
    Workflow --> Preview
    Workflow --> CliRelease
    Workflow --> PackageCli
    Workflow --> VerifyCli
    Workflow --> PublishCli

    Candidate --> Extraction
    Preview --> Inventory
    Preview --> Extractor["scripts/lib/source-archive.mjs"]
    Inventory --> RootPackage
    Inventory --> Tuipackage
    Inventory --> NativeIntegrity
    Inventory --> PublicSource
    Inventory --> DependencyLicenses

    PackageCli --> RootPackage
    PackageCli --> Tuipackage
    PackageCli --> DependencyLicenses
    PackageCli --> CliRelease
    VerifyCli --> CliRelease
    PublishCli --> LibRelease
```

**图表来源**
- [scripts/source-candidate.mjs:1-95](file://scripts/source-candidate.mjs#L1-L95)
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)

**小节来源**
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)
- [release/public-source.json:1-10](file://release/public-source.json#L1-L10)
- [release/dependency-licenses.json:1-30](file://release/dependency-licenses.json#L1-L30)
- [scripts/source-candidate.mjs:1-95](file://scripts/source-candidate.mjs#L1-L95)
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)

## 核心组件

| 组件 | 作用 | 关键输入 | 关键输出 |
| --- | --- | --- | --- |
| 源候选人脚本 | 校验并提交后源码归档的可信度 | 源码归档、SHA-256、提交修订号 | `candidate.json`、归档摘要文件 |
| 源码清单脚本 | 校验公开源码树是否包含受限文件或异常依赖 | 根目录文件树、`release/extraction.json`、第三方完整性清单 | 变更失败或更新后的 inventory 快照 |
| 源码预览脚本 | 生成仓库外可审计的仅源码包与回执 | Git HEAD、目标 tar.gz 路径 | `.tar.gz`、`.json` 回执与耗时报告 |
| CLI 发布脚本 | 创建 release 分支、双版本 manifest、标签和远端引用 | 版本号、已认证提交 | 本地计划或推送后的发布 PR 信息 |
| CLI 打包脚本 | 复用已编译产物、写入包元信息与许可、生成 tar.gz | `dist`、发行 tag、提交修订号 | `minimax-code-X.Y.Z.tar.gz` 及 `.sha256` |
| CLI 安装校验脚本 | 全新环境中安装并验证 CLI、原生依赖与 smoke/BYOK 用例 | 归档路径、发布标签 | `package-install.json` 与验证报告 |
| 发布脚本 | 校验全部安装矩阵后创建 GitHub Draft Release | 归档目录、安装报告、GitHub Token | 草稿 Release、归档与校验和 |

所有关键行为都由 Node 模块导出或 `node <script>` 入口驱动，不依赖浏览器、IDE 或交互式会话。

**小节来源**
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [package.json:1-80](file://package.json#L1-L80)

## 架构总览

下图按时间顺序展示一次由标签触发的发布主路径。实际构建发生在 CI 的 `ubuntu-latest`，安装矩阵覆盖 Linux 与 macOS 四个 Node 版本，最后才进入只写 GitHub Release 的阶段。

```mermaid
flowchart TD
    StartNode["准备干净的 origin/main 检查点"] --> SourceCandidate["运行源候选工作流<br/>生成无历史源码归档"]
    SourceCandidate --> CheckBoundary["校验构建边界与受限制源码"]
    CheckBoundary --> Preview["本地生成可审计源码预览<br/>并在提取目录执行源码清单校验"]
    Preview --> Build["CI 构建 dist 并使用打包脚本创建 tar.gz"]
    Build --> InstallMatrix["Linux 与 macOS 多 Node 版本安装矩阵"]
    InstallMatrix --> VerifyArchive["verify-cli-release 断言安装产物"]
    VerifyArchive --> PublishDraft["publish-cli-release 创建草稿 Release"]
    PublishDraft --> ReadBack["人工回读标签、提交、摘要与说明"]
    ReadBack --> EndNode["完成当前发布"]
```

**图表来源**
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)
- [scripts/source-candidate.mjs:1-95](file://scripts/source-candidate.mjs#L1-L95)
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [docs/releasing.md:1-112](file://docs/releasing.md#L1-L112)

## 详细组件分析

### 第一步：源候选人导出与边界校验

#### 收集源码清单的方式

`scripts/source-inventory.mjs` 扫描根目录时跳过 `.git`、`node_modules`、`dist`、缓存目录和 TypeScript 构建产物。它把符号链接视为显式审核项；任何符号链接都会直接失败，避免发布者意外提交外部软链。

源码清单并不只统计文件数量，还执行以下检查：

| 检查项 | 规则 | 失败影响 |
| --- | --- | --- |
| 仓库许可证 | `LICENSE` SHA-256 必须等于固定值 | 标记为违反清单规范 |
| 环境文件 | 匹配 `.env` 且不是示例文件时报错 | 立即中断 |
| 内部源码引用 | 命中内部文本策略时报错 | 立即中断 |
| 嵌入式凭据 | 命中凭据正则时报错 | 立即中断 |
| 已退休源码根 | 以退役根前缀开头的路径报错 | 立即中断 |
| 包根来源 | 使用 `release/extraction.json` 中的 `packageRoots` | 未声明包根不参与后续导出契约检查 |
| open source 许可证 | 缺少 `license` 或为 `UNLICENSED` 时报错 | 违反清单规范 |
| 未知 workspace 依赖 | `workspace:` 版本对应的包不在清单中时报错 | 阻断发布 |
| exports 映射 | `exports` 目标的 `.ts` / `.d.ts` / `./src/` 还原后不存在时报错 | 阻断发布 |
| 原生辅助文件 | 对照 `third_party/sandbox-runtime/native-integrity.json` 计算 SHA-256 | 阻断发布 |
| 插件契约 | 调用 `tools/plugins/validate-plugin.mjs` | 阻断发布 |

当启用 `--write` 时，脚本生成带 schema 与文件列表的 inventory；不启用时则比对 `release/public-source.json`。新增、删除或排序变化都会抛出明确差异，要求维护者在审查后更新清单。

这一步与 `release/extraction.json` 的关系是：`packageRoots` 决定哪些子包被视为源码范围，从而参与 export 契约、workspace 依赖和导出目标检查。

#### check:standalone-boundary 的角色

`scripts/check-standalone-boundary.mjs` 不负责源码文件白名单，它检查的是 **已构建产物对私有实现与退役输入的访问**。该脚本读取构建期 `dist/metafile.json`，判断两类问题：

1. 构建产物是否包含退役源码前缀；
2. 一组必需的 TUI 能力是否确实出现在最终输出中。

若私有 host 实现泄漏进 CLI 构建，或必需能力缺失，命令失败。这个检查属于发布前置质量门禁，而 `scripts/source-inventory.mjs` 更关注源代码树的合规性和可见性。

#### 如何拒绝第三方受限制源码

源码边界校验不直接逐行扫描 `third_party`，而是通过三个层面保护发布物：

| 层面 | 依据 | 判定方式 |
| --- | --- | --- |
| 源码可见性 | `release/public-source.json` | `source-inventory` 强制比对已评审文件集 |
| 原生可执行件 | `third_party/sandbox-runtime/native-integrity.json` | 对每个 `files.sha256` 做字节级校验 |
| 构建依赖图 | `dist/metafile.json` 与退役构建输入 | `check:standalone-boundary` 阻止私有实现进入 CLI |

因此，真正的“发布物不得包含第三方受限制源码”约束由三处共同表达：文件清单、原生完整性、以及构建产物边界。

```mermaid
flowchart TD
    InputFiles["仓库文件树"] --> Inventory["source-inventory 遍历"]
    Inventory --> SymlinkCheck{"是否存在符号链接？"}
    SymlinkCheck -->|"是"| FailSymlink["中止并发布符号链接路径"]
    SymlinkCheck -->|"否"| PolicyCheck["检查许可证、环境变量、凭据与内部引用"]
    PolicyCheck --> MetadataCheck["核对 packageRoots、exports、workspace 与插件契约"]
    MetadataCheck --> NativeHash["计算 sandbox-runtime 原生文件 SHA-256"]
    NativeHash --> PassOrFail{"是否全部通过？"}
    PassOrFail -->|"否"| FailList["汇总违规项"]
    PassOrFail -->|"是"| WriteInventory["--write 写入清单或校验 public-source"]

    MetaFile["构建产物 metafile.json"] --> BoundaryCheck["check:standalone-boundary"]
    BoundaryCheck --> RequiredCapabilities["检查必需 TUI 能力"]
    BoundaryCheck --> RetiredInputs["检查退役源码输入"]
```

**图表来源**
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)
- [release/public-source.json:1-10](file://release/public-source.json#L1-L10)
- [third_party/sandbox-runtime/native-integrity.json:1-36](file://third_party/sandbox-runtime/native-integrity.json#L1-L36)

**小节来源**
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)
- [release/extraction.json:1-40](file://release/extraction.json#L1-L40)
- [release/public-source.json:1-30](file://release/public-source.json#L1-L30)
- [third_party/sandbox-runtime/native-integrity.json:1-36](file://third_party/sandbox-runtime/native-integrity.json#L1-L36)

### 第二步：本地预览与人工核验

`scripts/export-source-preview.mjs` 不接受仓库内部的输出目录。它会解析目标父目录相对仓库根的路径，如果落在仓库内则拒绝。这是为了防止维护者在未清理的环境中重复导出并覆盖已提交的归档回执。

预览流程分为五个阶段，每阶段都记录耗时：

```mermaid
sequenceDiagram
    participant Maintainer as "维护者"
    participant Exporter as "export-source-preview"
    participant Git as "Git 仓库"
    participant Snapshot as "临时源码快照"
    participant Inventory as "source-inventory"

    Maintainer->>Exporter: 指定 --out 外部 tar.gz 路径
    Exporter->>Git: git status --porcelain
    Git-->>Exporter: 提交状态
    Exporter->>Exporter: 拒绝脏工作树
    Exporter->>Git: git rev-parse HEAD
    Git-->>Exporter: 提交修订号
    Exporter->>Git: git archive --format=tar.gz
    Git-->>Exporter: 不含 Git 历史的 tar.gz
    Exporter->>Snapshot: extractSourceArchive 解压
    Exporter->>Inventory: 在快照根执行清单检查
    Inventory-->>Exporter: 成功或失败
    Exporter->>Exporter: 计算归档 SHA-256
    Exporter->>Maintainer: 生成 .json 回执与导出阶段耗时
```

**图表来源**
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/lib/source-archive.mjs](file://scripts/lib/source-archive.mjs)

回执中包含 schema、提交修订号、归档 SHA-256、格式、发布时间标志等信息；其中 `publicationPerformed` 为 `false`，明确表示预览包未被发布。

人工核验时应确认：

| 核验项 | 为什么重要 |
| --- | --- |
| `--out` 路径位于仓库之外 | 防止误覆盖历史评审归档 |
| 工作树干净 | 确保产出对应一个已评审提交 |
| `.tar.gz` 与 `.json` 一起保留 | 回执提供提交号和哈希，便于事后追溯 |
| 提取目录再次执行源码清单 | 确保提交到代码库之外的源码快照也通过同一校验 |
| 耗时阶段报告 | 用于评估导出器、库存检查和打包环节的性能变化 |

**小节来源**
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/lib/source-archive.mjs](file://scripts/lib/source-archive.mjs)

### 第三步：CLI tar.gz 构建、打包元信息与其他约束

需要特别说明：发布流程中的 `scripts/release-cli.mjs` 主要负责 **版本控制、引用保护与发布计划**，真实的前端编译与资源组装由工作区构建脚本完成。`scripts/package-cli-release.mjs` 在打包阶段对已存在的 `dist` 做进一步校验，并写入发布所需的包元数据、许可证与 `release.json`。

#### release-cli 的行为

`scripts/release-cli.mjs` 在开启 `--dry-run` 时不会修改文件系统；正式模式则要求：

1. 工作树包括未跟踪文件必须干净；
2. 新版本严格大于当前 root 与 TUI 版本；
3. 起始提交必须是拉取后的 `origin/main` 最新提交；
4. 本地和远端都不存在同名 tag 或 `release/vX.Y.Z` 分支；
5. 随后创建 release 分支、更新 root `package.json` 与 `packages/tui/package.json`；
6. 提交变更后重新锁定构建版本号，再创建轻量标注；
7. 原子推送 release 分支与 tag，但不推送 main；
8. 打开回合入 main 的版本 PR。

该函数还定义了 CLI 的外部依赖集合，这些模块不得嵌入 JS bundle，必须随安装获取。

#### esbuild 打包路径映射与构建边界

esbuild 的完整构建逻辑位于 `scripts/build.mjs`，而 `check:standalone-boundary.mjs` 读取其输出的 `dist/metafile.json`，据此判断：

- 哪些输入来自 `node_modules`；
- 最终输出是否包含退役源码；
- 一组必需入口是否真正进入 CLI 产物。

这意味着路径映射、打包范围与第三方代码接入点由构建器维护，而边界检查在发布前端就进行拦截。

#### onlyBuiltDependencies、engines 与安装约束

| 配置位置 | 字段 | 含义 |
| --- | --- | --- |
| 根 `package.json` | `engines.node` | 要求 Node 22.19+ 到 22.x、24.2+ 到 26.x |
| 根 `package.json` | `pnpm.onlyBuiltDependencies` | pnpm 仅编译 `better-sqlite3`、`esbuild`、`node-pty` 等原生依赖 |
| `packages/tui/package.json` | `engines.node` | CLI 包继承相同 Node 区间 |
| `packages/tui/package.json` | `bin.mcode` | 安装后通过 `mcode` 启动 CLI |
| 构建产物 `release.json` | `version`、`tag`、`revision` | 供验证脚本比对归档与安装结果 |
| 打包生成的 `package.json` | `dependencies`、`optionalDependencies` | 仅声明 CLI 外部运行时模块 |

值得注意的是，`packaging` 脚本会复制 `engines` 到打包后的包中，但当前 CLI 打包代码读取的是根 `package.json.engines`。维护者若在任一包的 engines 做差异化调整，应同时确认 `lib/cli-release.mjs` 与打包逻辑读取的是预期文件。

#### release.json 与许可文件

`scripts/package-cli-release.mjs` 在生成归档前完成如下写入：

| 文件 | 内容来源 | 用途 |
| --- | --- | --- |
| `package.json` | 导出 `releaseManifest` | 声明 CLI 名称、mcode bin、engines、依赖 |
| `release.json` | 版本、tag、提交修订、Node 版本 | 安装包验证的核心回执 |
| `README.md` | 发布脚本生成 | 用户安装指引与归档定位 |
| `LICENSE`、`NOTICE`、`LICENSE-STATUS.md`、`THIRD_PARTY_NOTICES.md` | 根仓库 | 发布授权文本 |
| `licenses/dependency-licenses.json` | `release/dependency-licenses.json` | 依赖许可清单 |
| `licenses/third_party/*/LICENSE` | `third_party/pi-mono` 与 `third_party/sandbox-runtime` | 第三方许可证 |
| 动态生成的三方许可目录 | `dist/metafile.json` 中的 node_modules 包根 | 按 `name@version` 收集许可名匹配文件 |

归档本身会排除构建期 `metafile.json`，以避免暴露中间构建元数据。归档文件名形如 `minimax-code-<version>.tar.gz`，并同步生成独占模式的 `.sha256`。

```mermaid
flowchart TD
    DistMeta["dist/package.json 与 dist/gitHead"] --> VersionCheck["版本号与提交必须匹配 tag"]
    VersionCheck --> StageCopy["复制 dist 但排除 metafile.json"]
    StageCopy --> Manifest["生成 @minimax-ai/code package.json"]
    Manifest --> Licenses["复制仓库许可与依赖许可清单"]
    Licenses --> ThirdPartyLicenses["收集 third_party 与 node_modules 许可"]
    ThirdPartyLicenses --> ReleaseJson["写入 release.json"]
    ReleaseJson --> Tarball["创建 portable tar.gz 并写入 sha256"]
```

**图表来源**
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [release/dependency-licenses.json:1-20](file://release/dependency-licenses.json#L1-L20)

**小节来源**
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [package.json:1-80](file://package.json#L1-L80)
- [packages/tui/package.json:1-61](file://packages/tui/package.json#L1-L61)
- [scripts/check-standalone-boundary.mjs:1-33](file://scripts/check-standalone-boundary.mjs#L1-L33)

### 第四步：产物校验断言点

`scripts/verify-cli-release.mjs` 是安装通道最重要的质量门。它在 CI 中以全新临时目录执行，不会污染全局 npm 状态和用户配置。

#### 前置断言

| 断言 | 错误语义 |
| --- | --- |
| 设置 `MCODE_RELEASE_TAG` | 没有标签则退出 |
| `MCODE_RELEASE_ARCHIVE` 存在 | 没有归档路径则退出 |
| 平台 | 仅在 Linux 与 macOS 支持 |
| 归档 `.sha256` | 与实际计算的 SHA-256 不符则失败 |
| 本地提交修订号 | 与安装产物中的 `revision` 对齐 |

#### 安装与二进制断言

脚本创建一个独立 home 目录和数据目录，清除 `npm_config_*`、`NODE_PATH`、`NODE_OPTIONS` 等可能干扰的结果复用，再通过 npm 全局安装。随后它验证以下内容：

| 验证项 | 断言行为 |
| --- | --- |
| `release.json.version` | 必须等于解析后的 SemVer |
| `release.json.tag` | 必须等于环境变量中的发布标签 |
| `release.json.revision` | 必须等于 `git rev-parse HEAD` |
| `mcode --version` | 返回命令行输出的字符串应与版本一致 |
| better-sqlite3 | 在内存数据库中执行简单查询 |
| ripgrep | 使用 `require('@vscode/ripgrep').rgPath` 打印版本并匹配 ri grep |
| smoke 与 BYOK 测试 | 通过新的 `node --test` 执行 |
| 安装报告 | 条件写入 `package-install.json`，记录 platform、arch、node、version、revision 和 sha256 |

#### 未实现的阈值类型说明

脚本**没有**对 tar.gz 包大小、source map 存在性或 source map 哈希做通用数值阈值断言。发布侧的安全保障主要来自：

- 归档原始 SHA-256；
- `release.json` 中的 version、tag、revision；
- 安装后 CLI 版本命令；
- 原生依赖的实际可用；
- smoke 与 BYOK 用例；
- CI 阶段的 gitleaks 扫描与 `pnpm verify`。

维护者不应假设该脚本已经实现了文件大小阈值。如需引入包大小警戒，应在独立的校验脚本或 CI job 中增加具体预算和失败消息。

```mermaid
flowchart TD
    Env["检查 MCODE_RELEASE_TAG 与 MCODE_RELEASE_ARCHIVE"] --> Platform{"platform 是否为 linux 或 darwin？"}
    Platform -->|"否"| AbortPlatform["中止"]
    Platform -->|"是"| ShaCheck["校验归档 .sha256"]
    ShaCheck --> Revision["读取本地 HEAD 修订号"]
    Revision --> NpmInstall["临时 prefix 与 home 下安装归档"]
    NpmInstall --> ReleaseMeta["断言 release.json 三元组"]
    ReleaseMeta --> Command["运行 mcode --version"]
    Command --> Native["初始化 better-sqlite3 并查询"]
    Native --> Ripgrep["探测 @vscode/ripgrep 二进制"]
    Ripgrep --> Smoke["执行 smoke 与 BYOK 测试"]
    Smoke --> Report{"是否需要验证报告？"}
    Report -->|"是"| WriteReport["写入 package-install.json"]
    Report -->|"否"| Done["打印验证摘要"]
```

**图表来源**
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)

**小节来源**
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)

### 第五步：发布到 GitHub Release 与上游发布

#### publish-cli-release 的职责

`scripts/publish-cli-release.mjs` 的关键设计原则是：**只有所有安装节点验证通过后才能生成 Release 描述，并且不会上传新归档。**

它接收以下环境变量：

| 环境变量 | 用途 |
| --- | --- |
| `MCODE_RELEASE_TAG` | 解析为发布版本 |
| `MCODE_RELEASE_DIRECTORY` | 查找归档和发布说明的位置 |
| `MCODE_RELEASE_REPORTS` | 读取各 `cli-install-<os>-<node>` 安装目录 |
| `GH_TOKEN` | GitHub Actions 中使用，用于 `gh release create/upload/edit` |
| `GH_REPO` | 指明目标仓库 |

校验顺序为：

```mermaid
flowchart TD
    Archive["minimax-code-version.tar.gz"] --> HashCheck["比较归档与 .sha256"]
    HashCheck --> MatrixLoop{"遍历 cliReleaseTargets"}
    MatrixLoop --> Reads["读取 package-install.json 与 verification.json"]
    Reads --> Status{"verification.status === PASS？"}
    Status -->|"否"| FailMatrix["断言失败"]
    Status -->|"是"| ProfileCheck{"profile 为 package？"}
    ProfileCheck -->|"否"| FailProfile["断言失败"]
    ProfileCheck --> Gates{"test:release-package gate 为 PASS？"}
    Gates -->|"否"| FailGate["断言失败"]
    Gates --> InstallCheck{"installation.status 为 PASS？"}
    InstallCheck -->|"否"| FailInstall["断言失败"]
    InstallCheck --> VersionAlign{"version、revision、sha256 对齐？"}
    VersionAlign -->|"否"| FailVersion["断言失败"]
    VersionAlign --> PlatformAlign{"platform 与 node 版本符合目标？"}
    PlatformAlign -->|"否"| FailPlatform["断言失败"]
    PlatformAlign --> Draft["创建草稿 Release 并上传资产"]
    Draft --> MarkPublic["把草稿转为公开 Release"]
```

**图表来源**
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)

#### 关于 npm 发布与 installer 的真实边界

仓库当前的 CLI 发布脚本面向 **GitHub Release 中的 tar.gz 归档**。`docs/releasing.md` 明确指出，本流程不发布到 npm registry，也不修改官方 installer；归档安装需要使用 npm global install 形式。

`.github/workflows/cli-release.yml` 中存在一个可选的 `publish-acp` job，它等待 `@minimax-ai/code` 出现在 npm 上后再发布 `@minimax-ai/code-acp`。但该 job 依赖于仓库变量 `MCODE_ACP_PUBLISH=true` 与 `secrets.NPM_TOKEN`。

因此，对普通 CLI 维护者而言，“发布到 npm”通常由官方 npm 渠道负责；本仓库的 `publish-cli-release.mjs` 只做 GitHub Release 草稿的最终化。若维护者希望扩展出 npm publish，应先确定：

1. npm 令牌来源；
2. 目标 registry；
3. 版本源是否与 `MCODE_RELEASE_TAG` 保持一致；
4. 是否有重复发布幂等保护；
5. 是否会在未验证安装的矩阵完成前发出警告；
6. ACP 与 CLI 的并发依赖如何保证。

当前发布脚本并不执行 npm token 验证，也没有检查版本已被他人抢先发布。

**小节来源**
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)
- [docs/releasing.md:1-112](file://docs/releasing.md#L1-L112)

### 第六步：版本管理、CHANGELOG 风格与回滚注意事项

#### 版本约定

`scripts/lib/cli-release.mjs` 中的 `versionFromTag` 只接受规范 SemVer 标签格式：

- 形式为 `vX.Y.Z`；
- 允许 prerelease 段；
- 不允许构建元数据；
- 数字部分不得使用前导零；
- 标签必须在去除前后空格后精确匹配。

正式发布脚本还会要求 root 与 TUI 包的 `version` 相等；若传入 tag，则 tag 解析结果必须与 manifest 版本一致。这形成“manifest + tag + 命令行”三道防线。

#### CHANGELOG 与变更集

仓库在发布说明中把“发布标签、公共源码、CLI tar.gz、npm 安装档、installer、Python SDK 分发”区分成多个工件。源码预浏览、归档安装和官方 npm 版本具有不同可重现性意义。

当前仓库并未定义统一的 `CHANGESET_DIR` 或内置变更集 JSON schema；`docs/releasing.md` 强调的是：

- 选择已审核的 main 提交；
- 核对 `release/public-source.json`、package `license`、`LICENSE`、`NOTICE` 与第三方通知；
- 跑通源码候选与兼容性矩阵；
- 记录源码提交、归档 SHA、inventory 摘要、验证结果、reviewer 和已知局限；
- 将扫描报告和私密评审材料保存在仓库之外。

因此，CHANGELOG 应以本次发布为目标，记录版本差异、受支持 Node 版本、已知 Windows 与 live-service 限制、原生依赖构建需求，以及与上一版相比的安装行为变化。

#### 回滚注意事项

| 风险 | 表现 | 建议措施 |
| --- | --- | --- |
| `gh release create` 的现有 tag | 旧标签会被拒绝 | 先查看本地与远端 ref |
| npm unpublish 限制 | `npm unpublish` 通常不能撤销 24 小时后的发布 | 改用版本弃用、安全公告和下游 pin；必要时联系 registry 管理员 |
| Installer 覆盖 | 官方 installer 下载路径可能与本仓库 CLI 归档分离 | 回退时需同时恢复 installer 与客户端更新通道 |
| GitHub Release 草稿 | 发布脚本会先用 `--draft`，上传资产后再设为非草稿 | 草稿期间可以安全复查；一旦公开，应优先打补丁版本 |
| 已分发的标签 | 禁止移动或删除已分发标签 | 通过新版本发布修复 |
| 标签推送到远端后 PR 创建失败 | 分支与 tag 已存在 | 手动打开版本 PR，不要重建 tag |

`docs/releasing.md` 明确要求：从未被重用的标签必须保持不可变；PR 更改发布工具时必须走常规评审；手工 dispatch 只能构建和验证 Actions artifact，即使请求的 tag 已存在也不会覆盖发布。

**小节来源**
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [docs/releasing.md:1-112](file://docs/releasing.md#L1-L112)

## 依赖关系分析

发布脚本之间是单向依赖，避免循环导入：

```mermaid
graph LR
    ReleaseCli["scripts/release-cli.mjs"] --> LibRelease["scripts/lib/cli-release.mjs"]
    PackageCli["scripts/package-cli-release.mjs"] --> LibRelease
    PackageCli --> Extraction["release/extraction.json"]
    PackageCli --> Licenses["release/dependency-licenses.json"]
    VerifyCli["scripts/verify-cli-release.mjs"] --> LibRelease
    PublishCli["scripts/publish-cli-release.mjs"] --> LibRelease
    VerifyCli --> Install["全新 npm 全局安装"]
    PublishCli --> Gha["gh release create/upload/edit"]
```

**图表来源**
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)

### 外部依赖

| 外部依赖 | 调用方 | 使用目的 |
| --- | --- | --- |
| `npm` | verify-cli-release | 在全新 prefix 下安装归档，触发 optional native 安装 |
| `better-sqlite3` | 安装产物与验证 | 运行时必需的原生数据库绑定 |
| `@vscode/ripgrep` | 安装产物与验证 | 提供 `rgPath` 并进行版本匹配 |
| `gh` / `GH_TOKEN` | release-cli、publish-cli-release | 打开版本 PR、创建/编辑 Draft Release |
| public npm registry | 打包验证阶段 | 下载 CLI 运行时依赖 |
| gitleaks | CI | 扫描源码历史与 `dist` |
| `tar` | package-cli-release | 生成便携归档 |

**小节来源**
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)

## 性能与产物特征

| 维度 | 现状 | 观察建议 |
| --- | --- | --- |
| 归档内容 | 编译产物 + 运行时依赖声明 + 许可 + release.json | 不依赖源码构建，但仍需在目标平台下载运行时依赖 |
| 原生依赖安装 | 由 npm 在安装时按需构建或下载 prebuild | 首次安装耗时取决于 C/C++ 与 Python 环境 |
| 安装验证矩阵 | 四个 Node 版本 × 两个平台 | 长任务应由 CI 承担 |
| 导出预览耗时 | 拆分为 archive、extract、inventory、hash、cleanup | 可通过 `MCODE_VERIFY_REPORT_DIR` 的导出报告对比优化 |
| 包大小阈值 | 当前安装脚本未统一限制 | 如有增长回归，建议新增独立阈值检查 |
| Source Map | 无通用数值阈值 | 如需审计，应增加 source map 存在性与覆盖率检查，而不是只在文档中声明 |

安装验证脚本会清理 `npm_config_cache` 以外的额外 cache 路径，并通过 `--include=optional --ignore-scripts=false --allow-scripts=better-sqlite3` 确保原生依赖被实际安装。因此，`verify:package` 不仅验证 JavaScript 层，还验证 native binding 和离线 smoke/BYOK 套件在目标 Node 版本上的真实行为。

## 故障排查

### 常见错误与处理方法

| 错误信息线索 | 可能原因 | 处理方法 |
| --- | --- | --- |
| 期望 unpack/finalize、archive 和完整 revision | `source-candidate` 参数不足 | 使用正确命令、归档和 40 位 hex 修订号 |
| candidate 与 receipt 不匹配 | 修订号、schema、sha256、format 或 publication 标志不一致 | 重新导出或重新生成 receipt |
| 源码归档必须在仓库外 | 输出目录位于仓库内部 | 改为 `$HOME`、`/tmp` 或挂载卷 |
| 提交前有未跟踪或未暂存变化 | 预览保护 | 提交或清理后重试 |
| 源码清单发生变化 | 文件增删排序不一致 | 审查差异后运行 `--write` |
| 找不到 exports 的目标文件 | ts / dist / js 路径映射失效 | 先构建并确保 `exports` 指向可用源码 |
| 原生日志或文件 hash 不匹配 | `native-integrity.json` 与 `third_party` 内容不一致 | 重新生成可信二进制并更新哈希 |
| `mcode --version` 与版本不一致 | `release.json`、tag 或构建输出不对齐 | 使用与 tag 一致的 clean commit 重建 |
| RI grep 或 better-sqlite3 失败 | 原生依赖无法在当前平台安装 | 补充编译器、Python 和 C/C++ 工具链 |
| `gh release create` 报 tag 已存在 | 远端 tag 未被删除或重建 | 不要删除已分发标签，改为恢复草稿或创建新版本 |
| npm 安装报错禁用脚本 | script 审批策略阻止 native 安装 | 使用 `--allow-scripts=better-sqlite3`，但不要泛化为放行所有脚本 |

### 验证失败时的取证步骤

1. 固定 `MCODE_RELEASE_TAG` 与 `MCODE_RELEASE_ARCHIVE`；
2. 查看归档 `.sha256` 与二进制一致性；
3. 检查 `release.json` 的 version、tag、revision；
4. 查看临时目录下的 `package-install.json`；
5. 复现相同的 Node、平台和 npm 缓存情况；
6. 分别验证 `mcode --version`、SQLite 查询与 ri grep；
7. 在 isolation 环境中单独执行 smoke 和 BYOK；
8. 若失败停留在安装阶段，重点检查原生依赖日志而非只改 test。

**小节来源**
- [scripts/source-candidate.mjs:1-95](file://scripts/source-candidate.mjs#L1-L95)
- [scripts/export-source-preview.mjs:1-121](file://scripts/export-source-preview.mjs#L1-L121)
- [scripts/source-inventory.mjs:1-150](file://scripts/source-inventory.mjs#L1-L150)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [docs/installation.md:1-147](file://docs/installation.md#L1-L147)

## 完整维护者演练命令序列

下面的命令序列描述一次完整的本地演练。所有高风险操作都应先在 dry run 或临时目录中执行。

### 前置条件

| 项目 | 必须满足 |
| --- | --- |
| Git | 可访问 `origin/main` 并支持 `gh` 或 `gh-axi` |
| pnpm | 与工作区锁定的 pnpm 兼容 |
| Node.js | 不低于当前根 `engines` 规定的最低版本 |
| npm | 能访问 public npm registry |
| gh | 登录且具备仓库 write 权限 |
| 工作树 | 干净且已拉取最新 reviewed main |
| 本地构建缓存 | 根据上一次构建决定是否清理 `dist` 与 `.cache/artifacts` |

### 演练步骤

```bash
git fetch origin main
git checkout main
git reset --hard origin/main
git clean -fd
corepack enable
pnpm install --frozen-lockfile
pnpm verify
```

**风险点：**
- `reset --hard` 会丢弃本地本地修改；
- `pnpm verify` 可能调用源码扫描、源码候选、安装验证和 policy 检查，耗时较长；
- 若本地 Node 版本不在 `engines` 范围内，某些安装或类型检查可能得到与 CI 不同的结果。

### 执行发布计划

```bash
pnpm release:cli --version 0.8.1 --dry-run
```

此时只输出计划，不创建分支、标签、提交或推送。

**必须确认：**

- 输出中的版本高于当前 root 与 TUI；
- base 是最新 `origin/main`；
- 远端不存在同名 tag 与 release 分支；
- 版本 PR 头分支名合理；
- 尚未开始真实分发。

### 执行真实发布

```bash
pnpm release:cli --version 0.8.1
```

该命令会：

1. 基于已选提交创建 release 分支；
2. 更新 root 与 TUI 的 `package.json`；
3. 锁定构建版本号；
4. 创建带信息的 annotated tag；
5. 原子推送 branch 与 tag；
6. 尝试打开版本 PR；
7. 由 CI 的 `push:v*` 触发完整安装矩阵和打包。

**必须确认：**

- 本地不再有任何新增未提交变更；
- GitHub token 已配置；
- 没有远程分支或 tag 冲突；
- CI 完成后查看 draft release 是否存在。

### 本地复用包装与安装验证

若要绕过自动化流程、仅在本机重复安装检查：

```bash
pnpm build
export MCODE_RELEASE_TAG="v$(node -p 'require("./package.json").version')"
node scripts/package-cli-release.mjs "$MCODE_RELEASE_TAG" /tmp/mcode-release
export MCODE_RELEASE_ARCHIVE="/tmp/mcode-release/minimax-code-${MCODE_RELEASE_TAG#v}.tar.gz"
pnpm verify --profile package
```

**必须确认：**

- `/tmp/mcode-release` 不存在同名归档与摘要；
- `dist` 由对应 tag 构建；
- npm 能够完成 optional native 安装；
- `mcode --version` 返回预期版本；
- smoke 与 BYOK 测试通过。

### 发布归档到 GitHub Release

```bash
export GH_TOKEN="<仓库 Token>"
export GH_REPO="<owner>/<repo>"
export MCODE_RELEASE_DIRECTORY="/tmp/mcode-release"
export MCODE_RELEASE_REPORTS="<install reports directory>"
node scripts/publish-cli-release.mjs
```

发布后建议立即：

- 重新下载归档；
- 比对 `.sha256`；
- 在不同 Node 版本上执行 `npm install --global`；
- 运行 `mcode --version`；
- 检查 release notes 中的源码地址、限制和依赖说明。

### 回退与清理

| 场景 | 建议动作 |
| --- | --- |
| Draft Release 资产不完整 | 不取消 publish，先修复并重新 upload |
| Tag 已推送但 PR 失败 | 手动打开版本 PR，不要重建 tag |
| 已公开 Release 发现缺陷 | 修补并提交新版本；不要在已分发标签上覆盖 |
| npm 版本无法直接 unpublish | 发布公告、停用新版本并引导用户使用稳定版本 |
| Installer 需覆盖 | 由 installer 渠道单独回滚，避免只修改 npm |
| GitHub Release 损坏 | 可删除未完成草稿；已公开资产应按补丁版本处理 |

**注意：** 当前 `publish-cli-release.mjs` 会先将 Draft 设为非草稿，但没有在执行 npm publish 时加入额外的二次确认。对于 npm 发布，如果需要更强的安全门，应该在调用方增加人类批准环节、版本存在性检查和本地 token 有效性检查。

### 验证安装结果的推荐命令

```bash
sha256sum -c minimax-code-0.8.1.tar.gz.sha256
npm install --global ./minimax-code-0.8.1.tar.gz \
  --registry=https://registry.npmjs.org/ \
  --include=optional \
  --ignore-scripts=false \
  --allow-scripts=better-sqlite3
mcode --version
```

**必须确认：**

- SHA-256 完全匹配；
- 安装过程成功触发 optional 依赖；
- 原生 SQLite 和 ripgrep 可用；
- `mcode --version` 返回与 tag 一致的版本；
- 没有污染用户的默认数据目录。

**小节来源**
- [package.json:1-80](file://package.json#L1-L80)
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [scripts/publish-cli-release.mjs:1-57](file://scripts/publish-cli-release.mjs#L1-L57)
- [.github/workflows/cli-release.yml:1-189](file:.github/workflows/cli-release.yml#L1-L189)
- [docs/releasing.md:1-112](file://docs/releasing.md#L1-L112)
- [docs/installation.md:1-147](file://docs/installation.md#L1-L147)

## 结论

MiniMax Code CLI 的发布流程把“可信源码”和“可信安装”作为两条独立证据链：

- 源码链依靠 `extraction.json`、`public-source.json`、`native-integrity.json`、`source-inventory`、`source-candidate` 和 `export-source-preview` 建立不可变的提交回溯证据。
- 产物链依靠 `release-cli` 的版本治理、`package-cli-release` 的 `release.json` 写入与许可收集、`verify-cli-release` 的全新 npm 安装验证，以及 `publish-cli-release` 的多平台矩阵门槛。

当前脚本的重点不是自动打开所有发布入口，而是避免在未经验证的归档上创建 Release 或继续传播。发布成功后仍必须由人回读标签、提交、归档摘要、文档与已知限制。对于 npm 发布或 installer 覆盖这类长期影响更大的动作，应始终遵循“先验证、再草稿、最后公开、永不覆盖已分发标签”的原则。