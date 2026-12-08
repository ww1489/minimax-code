# CLI Release 管线

<cite>
**本文档引用的文件**   
- [scripts/release-cli.mjs](file://scripts/release-cli.mjs)
- [scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs)
- [scripts/package-cli-release.mjs](file://scripts/package-cli-release.mjs)
- [scripts/verify-cli-release.mjs](file://scripts/verify-cli-release.mjs)
- [.github/workflows/cli-release.yml](file://.github/workflows/cli-release.yml)
- [scripts/verify.mjs](file://scripts/verify.mjs)
- [docs/releasing.md](file://docs/releasing.md)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构与职责边界](#项目结构与职责边界)
3. [发布入口：脚本与校验](#发布入口脚本与校验)
4. [版本解析、外部模块与构建目标矩阵](#版本解析外部模块与构建目标矩阵)
5. [标签触发的工作流生命周期](#标签触发的工作流生命周期)
6. [归档打包流程](#归档打包流程)
7. [安装验证流程](#安装验证流程)
8. [依赖关系分析](#依赖关系分析)
9. [本地复现命令](#本地复现命令)
10. [常见问题排查](#常见问题排查)
11. [结论](#结论)

## 引言

MiniMax Code 的 CLI release 是一套“源码 → 带签名信息的 npm 安装归档 → 多平台安装验证 → Draft GitHub Release”的端到端流程。它的核心约定是：**标签即发布对象，归档即发布产物**。仓库根 `package.json` 与 `packages/tui/package.json` 必须保持一致的版本；CLI 中的少数原生或特殊运行时模块不进入 JS 包体，而是随 npm 安装过程获取，并由归档元数据记录其版本约束。

这个生命周期的关键分界如下：

| 阶段 | 主要责任 | 产出或约束 |
|---|---|---|
| 发布启动 | 校验工作树、主分支基线、版本号递增、远端冲突 | 可选的 `release/<tag>` 分支、仅含两个清单的版本提交、注解 tag、原子推送 |
| 打包 | 复制已构建产物、写入受控 `package.json`、收集许可证、生成 `release.json`、输出 portable tar.gz | `minimax-code-X.Y.Z.tar.gz` 与 `.sha256`，不覆盖已有文件 |
| 验证 | 全新 home/prefix/npm-cache 环境安装归档，测试启动器、SQLite、ripgrep、离线 smoke 与 BYOK | 通过后才允许发布；失败时保留可上传报告 |
| 发布 | 工作流 `publish` 任务调用专用发布脚本 | 创建或追加到 Draft Release，不覆盖已有资产 |

## 项目结构与职责边界

CLI release 由四个相互隔离但共享少量语义模块的脚本组成：一个只负责启动与写 git 引用，一个集中管理版本与外部模块语义，另外两个分别负责打包与安装验证。GitHub Actions 将它们串成三步——构建打包、跨 Node 版本安装验证、条件性发布。

```mermaid
flowchart TD
    Release["pnpm release:cli"] --> Validator["清理、版本与引用校验"]
    Validator --> Plan{"dry-run ?"}
    Plan -->|"是"| PrintPlan["输出版本计划"]
    Plan -->|"否"| Branch["创建 release/vX.Y.Z"]
    Branch --> Manifest["同步 package.json 与 packages/tui/package.json"]
    Manifest --> Commit["提交仅包含这两个清单"]
    Commit --> Tag["打上 vX.Y.Z 注解标签"]
    Tag --> Push["原子推送分支与标签"]
    Push --> PullRequest["创建回 main 的版本 PR"]

    Workflow["推送 vX.Y.Z 标签"] --> Build["工作流 build：全量验证 + 打包"]
    Build --> Artifact["上传 cli-package 工件"]
    Artifact --> Install["install：多 Node 矩阵安装验证"]
    Install --> Publish{"push 事件且全部通过？"}
    Publish -->|"是"| ReleaseJob["创建或更新 Draft Release"]
```

**图来源**  
- [scripts/release-cli.mjs:48-90](file://scripts/release-cli.mjs#L48-L90)
- [.github/workflows/cli-release.yml:24-189](file://.github/workflows/cli-release.yml#L24-L189)

各模块的职责如下：

| 文件 | 职责 | 是否修改工作树 |
|---|---|---:|
| [scripts/release-cli.mjs](file://scripts/release-cli.mjs) | 解析参数、执行安全校验、创建版本分支与提交、打注解 tag、原子推送、打开版本 PR | 非 dry-run 时修改 git refs |
| [scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs) | 提供 SemVer 标签正则、双 manifest 一致性检查、外部模块名单与构建目标矩阵 | 否 |
| [scripts/package-cli-release.mjs](file://scripts/package-cli-release.mjs) | 校验 dist、生成受控 `package.json`、收集许可证、写入 `release.json` 和 README、输出 tar.gz | 否，写入指定 out 目录 |
| [scripts/verify-cli-release.mjs](file://scripts/verify-cli-release.mjs) | 从隔离环境安装归档并做启动、原生模块、套件回归验证 | 否，使用临时目录 |
| [.github/workflows/cli-release.yml](file://.github/workflows/cli-release.yml) | 组合校验、扫描、打包、矩阵安装、条件发布 | 否 |
| [scripts/verify.mjs](file://scripts/verify.mjs) | 统一编排 full/platform/archive/package 等验证 profile | 否 |

**章节来源**  
- [scripts/release-cli.mjs:1-99](file://scripts/release-cli.mjs#L1-L99)
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)
- [.github/workflows/cli-release.yml:1-189](file://.github/workflows/cli-release.yml#L1-L189)
- [scripts/verify.mjs:1-80](file://scripts/verify.mjs#L1-L80)

## 发布入口：脚本与校验

`scripts/release-cli.mjs` 是发布的唯一交互式入口。它接收 `--version X.Y.Z`，并在任何可能改变工作树之前完成防御性检查。

### 参数解析与 dry-run

脚本使用标准库的 `parseArgs`，仅接受 `version`（字符串）和 `dry-run`（布尔值）。若缺少版本号，会直接终止并提示用法。dry-run 的作用是**只做检查、打印 JSON 计划、不产生本地变更、不打 tag、不推送**。

当处于 dry-run 模式时，函数会在完整校验后提前返回 `{ version, tag, branch, base }` 等计划字段；非 dry-run 则继续尝试创建 PR，并在最后返回实际 revision。

### 校验顺序与含义

| 步骤 | 实现方式 | 失败含义 |
|---|---|---|
| 校验标签格式 | 调用 `versionFromTag(tag)` | 标签不符合 `vX.Y.Z` 或 `vX.Y.Z-prerelease` 的规范形式 |
| 干净 working tree | 执行 `git status --porcelain` | 存在提交、untracked 文件或其他索引状态 |
| 版本严格递增 | 比较传入版本与当前 `package.json` 版本 | 新版本不大于当前已标注或已提交的版本 |
| 拉取远端 main | `git fetch --no-tags origin main` | 无法从 origin 获得最新主分支 |
| 基线必须是最新 origin/main | 比较本地 HEAD 与 `refs/remotes/origin/main` | 发布起点不是 reviewed 的主分支头 |
| 本地不存在同名 tag 与 release 分支 | 使用 `show-ref --verify` | 防止重复 tag 与重复 release 分支 |
| 远端不存在同名 tag 与分支 | 使用 `ls-remote origin` | 禁止覆盖远端已有对象 |
| 预检 `gh` 或 `gh-axi` | 非 dry-run 时尝试调用 API 查询登录用户 | 未配置可用的 GitHub CLI，无法打开版本 PR |

值得注意的是，“本地与远端均不存在同名 tag 与 `release/<tag>` 分支”是分两步校验的：先用 `show-ref` 检查本地 ref，再用 `ls-remote` 检查远端。这样即使本地已被手工重置，也不会误删远端资源。

```mermaid
flowchart TD
    Entry["解析 --version 与 --dry-run"] --> ParseOk{"有版本号 ?"}
    ParseOk -->|"否"| Usage["抛出用法错误"]
    ParseOk -->|"是"| TagOk["用 versionFromTag 校验 vX.Y.Z"]
    TagOk --> CleanTree["检查 git status"]
    CleanTree --> VersionUp{"新版本 > 当前版本 ?"}
    VersionUp -->|"否"| Higher["拒绝发布"]
    VersionUp -->|"是"| FetchMain["fetch --no-tags origin main"]
    FetchMain --> HeadCheck{"HEAD = refs/remotes/origin/main ?"}
    HeadCheck -->|"否"| WrongBase["必须从最新 origin/main 开始"]
    HeadCheck --> RefCheck["检查本地 refs/tags 与 refs/heads/release"]
    RefCheck --> RemoteCheck["ls-remote 检查远端 tag 与分支"]
    RemoteCheck --> Dry{"dry-run ?"}
    Dry -->|"是"| Plan["打印计划并返回"]
    Dry -->|"否"| GHAlias["检查 gh 或 gh-axi"]
    GHAlias --> Create["创建分支、同步版本、提交、打 tag、原子推送、开 PR"]
```

**图来源**  
- [scripts/release-cli.mjs:14-90](file://scripts/release-cli.mjs#L14-L90)

### 版本号比较规则

`compareVersions` 把主版本号拆为三位 `BigInt`，再处理 prerelease。规则如下：

1. 先按三段点分主版本依次比较，数值更大者更高。
2. 只有双方都有 prerelease 段时才比较后续标识符。
3. 没有 prerelease 的版本高于带 prerelease 的版本。
4. prerelease 数字前缀使用 `BigInt` 做数值比较；纯数字优先于无数字标识；纯字母按字典序比较。

因此 `0.4.14 > 0.4.13`，而 `0.4.13-rc.1 < 0.4.13`。该比较用于防止低版本覆盖高版本提交。

### 分支命名、提交内容与标签

版本分支为 `release/vX.Y.Z`；commit message 固定为 `chore: release MiniMax Code X.Y.Z`。版本 commit 必须满足两项二次校验：提交后不得再有未提交改动，且 `base` 到 `HEAD` 的改名结果排序后必须正好是 `package.json` 与 `packages/tui/package.json`。这是防止发布分支污染的关键设计。

随后脚本用同一个 tag 再次刷新构建版本，创建注解标签，并用 `git push --atomic` 一次性推送分支与 tag。原子推送保证两个引用要么同时成功，要么都不出现在远端。

PR 正文明确说明版本已更新、tag 指向哪个版本提交，以及合并 PR 会把发布源版本带回 main。PR 标题为 `chore: release MiniMax Code X.Y.Z`，基准为 `main`。

```mermaid
sequenceDiagram
    participant User as "维护者"
    participant Script as "release-cli"
    participant Git as "git"
    participant Gh as "gh / gh-axi"
    participant Origin as "GitHub 远端"

    User->>Script: pnpm release:cli --version X.Y.Z [--dry-run]
    Script->>Git: status --porcelain
    Git-->>Script: 空白或报错
    Script->>Git: fetch --no-tags origin main
    Git-->>Script: refs/remotes/origin/main
    Script->>Gh: 非 dry-run 时查询 API 用户
    Gh-->>Script: 登录用户名
    Script->>Git: switch -c release/vX.Y.Z
    Script->>Git: add + commit 仅两个清单
    Script->>Git: tag -a vX.Y.Z
    Script->>Origin: push --atomic 分支与标签
    Origin-->>Script: 成功或失败
    Script->>Gh: pr create --base main
    Gh-->>User: 在 GitHub 显示版本 PR
```

**图来源**  
- [scripts/release-cli.mjs:48-90](file://scripts/release-cli.mjs#L48-L90)
- [scripts/release-cli.mjs:67-78](file://scripts/release-cli.mjs#L67-L78)

**章节来源**  
- [scripts/release-cli.mjs:14-99](file://scripts/release-cli.mjs#L14-L99)

## 版本解析、外部模块与构建目标矩阵

[scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs) 是多个脚本共享的语义层。

### canonical SemVer 标签正则

`versionFromTag` 要求标签是：

- 以 `v` 开头；
- 由最多三个无前导零的数字分段组成主版本；
- prerelease 段可为空；
- 每个 prerelease 标识符要么是纯数字，要么以字母或 `-` 开头；
- 不允许前后空白，且整体必须完全匹配；
- 返回值去除首字符 `v`，供后续直接使用 `X.Y.Z` 形式。

任何非法输入都会抛出错误，从而避免把不规范标签作为归档名、Release 标题或构建上下文。

### 双 manifest 一致性

`cliBuildVersion` 读取根 `package.json` 与 `packages/tui/package.json` 的 `version`：

| 场景 | 行为 |
|---|---|
| 两个版本不一致 | 立即报错，阻止后续打包 |
| 传入 tag 且不等于当前 package 版本 | 报错，提示必须先运行发布命令再打标 |
| 正常情况 | 返回一致版本 |

这保证了 CLI、TUI、发布 tag、`release.json` 中的 revision 四者不会漂移。

### 外部模块

`cliExternalModules` 列出四类不能简单随 JS bundle 传播的依赖：

| 模块 | 典型用途 | 打包位置 |
|---|---|---|
| `better-sqlite3` | 内存/文件 SQLite | optionalDependencies |
| `@mariozechner/clipboard` | 剪贴板原生桥接 | optionalDependencies |
| `@vscode/ripgrep` | ripgrep 二进制查找路径 | dependencies |
| `@larksuiteoapi/node-sdk` | 飞书 SDK 客户端 | dependencies |

其中除了 `@mariozechner/clipboard` 外都放在 `dependencies` 中；剪贴板模块被放入 `optionalDependencies`，因为某些平台或缺少 GUI 的环境可能不需要剪贴板功能。打包时会对每个模块收集所有 importers 的安装版本，并要求这些安装位置解析出的版本完全相同；否则抛出“期望单一安装版本”的错误。

### 多平台构建目标矩阵

`cliReleaseTargets` 通过两维笛卡尔积生成：

| os | node 版本 |
|---|---|
| ubuntu-latest | 22.19.0 |
| ubuntu-latest | 24.2.0 |
| ubuntu-latest | 25 |
| ubuntu-latest | 26 |
| macos-latest | 22.19.0 |
| macos-latest | 24.2.0 |
| macos-latest | 25 |
| macos-latest | 26 |

注意这里描述的是**验证矩阵**，而非构建出八份二进制：归档本身是在单台 Ubuntu 上打包，然后在多 Node 版本上重新进行 `npm install` 并运行验证套件。Node 的 major 范围是 22 至 26，minor 精度锁定在 22.19.0 与 24.2.0。

**章节来源**  
- [scripts/lib/cli-release.mjs:1-31](file://scripts/lib/cli-release.mjs#L1-L31)

## 标签触发的工作流生命周期

`.github/workflows/cli-release.yml` 在三种情况下被触发：推送到 `v*` 标签、对发布相关路径的 pull request、手动 dispatch。workflow 使用 concurrency group，同一 label 或 tag 并发执行时会取消正在进行的实例，从而避免对同一版本反复打 tag。

### 触发条件

| 触发类型 | 条件 | 典型用途 |
|---|---|---|
| push | `tags: ['v*']` | 正式发布流水线 |
| pull_request | 影响 workflows、scripts、test 与包清单 | 在不打标时验证 release 工具链 |
| workflow_dispatch | 可选 `tag` 输入 | dry run 式完整验证 |

### build 任务

build 任务在所有情况下首先解析 `REQUESTED_TAG` 或直接取 tag 或当前 `package.json` 版本。它把解析后的 version、tag 以及 `cliReleaseTargets` 写入 `github_output`，并把 `MCODE_RELEASE_TAG` 写入 `github_env`。若事件类型为 push，它会确认 `refs/tags/$REQUESTED_TAG^{commit}` 确实指向本次运行 HEAD，从而防止“打错 tag 却假装对应源码”。

随后依次执行：

1. `pnpm install --frozen-lockfile`。
2. 安装 gitleaks 动作。
3. 对整个 git 历史执行扫描。
4. 执行 `pnpm verify`，并把报告写入 `MCODE_VERIFY_REPORT_DIR`。
5. 对 `dist` 目录执行分布区扫描。
6. 调用 `scripts/package-cli-release.mjs` 生成归档工件。
7. 上传 `cli-package` 与 `cli-build-report`，保留 14 天。

### install 任务

install 任务依赖 build，并使用 build 输出的矩阵。它在每个 runner 上再次 `pnpm install --frozen-lockfile`，下载 `cli-package` 工件，然后运行：

```bash
pnpm verify --profile package
```

同时将 `MCODE_RELEASE_ARCHIVE` 设为待验证归档的绝对路径。这意味着安装验证并不重新打包，而是验证 build 产出的 tar.gz。

### publish 任务

publish 任务仅在 push 事件中出现。它需要 build 与 install 全部通过，下载归档工件与各平台的 `cli-install-*` 报告，然后调用 `scripts/publish-cli-release.mjs`。发布所需环境变量包括 `GH_TOKEN`、`GH_REPO`、`MCODE_RELEASE_DIRECTORY` 与 `MCODE_RELEASE_REPORTS`。

`publish-acp` 是可选的伴随发布任务，由变量 `MCODE_ACP_PUBLISH=true` 与 secret `NPM_TOKEN` 控制。它等待同版本 `@minimax-ai/code` 出现在 npm，再把 `@minimax-ai/code-acp` 发布到 latest 或 next tag，并启用 provenance。

### 草稿 Release 与已有发布保护

根据文档与工作流策略，标签触发后会生成 `minimax-code-X.Y.Z.tar.gz`，并在全矩阵验证通过后创建 GitHub Release。文档明确指出：

- 发布开始时是 draft；
- 先上传资产，再对外公开；
- 不覆盖已有 release；
- 带 `-rc.*` 等 prerelease 形式的 tag 会产生相应预发布；
- 若在 draft 创建之后失败，应检查草稿和工作流工件，而不删除已经分发的 tag。

```mermaid
stateDiagram-v2
    [*] --> 等待标签或调度
    等待标签或调度 --> build : "push v* / PR / dispatch"
    build --> buildScan : "gitleaks 全历史"
    buildScan --> verify : "pnpm verify"
    verify --> package : "生成归档"
    package --> artifact : "上传工件"
    artifact --> install : "Ubuntu 与 macOS 多 Node"
    install --> installPass : "安装 + smoke + byok 成功"
    install --> installFail : "任一节点失败"
    installPass --> publish : "push 事件"
    publish --> draft : "创建或追加 Draft Release"
    draft --> public : "上传资产后公开"
    installFail --> [*]
```

**图来源**  
- [.github/workflows/cli-release.yml:24-189](file://.github/workflows/cli-release.yml#L24-L189)

**章节来源**  
- [.github/workflows/cli-release.yml:1-189](file://.github/workflows/cli-release.yml#L1-L189)
- [docs/releasing.md:1-75](file://docs/releasing.md#L1-L75)

## 归档打包流程

`scripts/package-cli-release.mjs` 的输出是**只读安装归档**，而不是完整离线安装包。它不包含 Node.js，也不替换官方 npm registry 上的包；归档内的包名、命令行名称 `mcode` 和用户数据布局与官方 CLI 保持一致。

### 前置校验

| 校验项 | 依据 | 失败信息 |
|---|---|---|
| 构建版号匹配 | `dist/package.json.version` | 未使用正确的 `MCODE_RELEASE_TAG` 构建 |
| 提交版本 | `git rev-parse HEAD` | — |
| 已提交工作树干净 | `git status --porcelain --untracked-files=no` | 需要干净提交工作树 |
| 构建 revision 匹配 HEAD | `dist/package.json.gitHead` | 需要带正确 tag 重新构建 |
| 输出已存在 | 检查 `minimax-code-X.Y.Z.tar.gz` 与其 `.sha256` | 拒绝覆盖 |

### dist 复制策略

打包时使用递归复制，并显式排除 `metafile.json`。这是因为该 metafile 包含内部构建映射，不应成为对外发布产物的一部分。其余 `dist` 内容原样进入归档。

### 受控 release manifest

`releaseManifest` 生成的 `package.json` 关键字段如下：

| 字段 | 取值策略 |
|---|---|
| name | `@minimax-ai/code` |
| version | 传入 tag 对应的 `X.Y.Z` |
| private | `true` |
| type | `"module"` |
| license | `MIT` |
| description | 表明从已标记公共源码构建 |
| bin | `{ mcode: "cli.js" }` |
| engines | 复用仓库根 `engines` |
| repository | 固定指向 MiniMax-AI/minimax-code 仓库地址 |
| dependencies | 固定 `@vscode/ripgrep`、`@larksuiteoapi/node-sdk`、`better-sqlite3` 的具体版本 |
| optionalDependencies | 固定 `@mariozechner/clipboard` 的具体版本 |

版本锁定来自打包机上的实际解析结果。由于脚本会遍历 importers 收集的 `node_modules`，并对每个模块收集解析到的版本集合，一旦不同 importer 解析出不一致版本就抛出错误。这避免了“机器 A 能装、机器 B 装错”的分发问题。

### 许可证与第三方声明

`copyLicenses` 负责把合规材料复制到归档的 `licenses` 目录：

- 根目录的 `LICENSE`、`NOTICE`、`LICENSE-STATUS.md`、`THIRD_PARTY_NOTICES.md`；
- 从 `lib/release-metadata.mjs` 导出的 `dependency-licensesPath` 生成的 `dependency-licenses.json`；
- `third_party/pi-mono/LICENSE` 与 `third_party/sandbox-runtime/LICENSE`，分别命名为子目录基础名加 `-LICENSE`；
- 从 `metafile.inputs` 中筛选出含 `node_modules/` 的条目，向上查找最近包含有效 package 的目录，并按 `${name}@${version}` 建立目录，再复制名称以 `license`、`licence`、`copying`、`notice` 开头的文件和目录。

这一步的目的是让归档在安装后能够自解释版权来源，而不是只依赖 npm registry。

### release.json 与 README

`release.json` 至少包含：

| 键 | 含义 |
|---|---|
| version | 与 tag 一致的 `X.Y.Z` |
| tag | 原始 tag，例如 `vX.Y.Z` |
| revision | 归档构建时的 commit SHA |
| buildNode | 打包器使用的 `process.version` |

README 会写出构建来源仓库 URL、`${revision}` 分支链接、`engines` 要求、`mcode` 命令、更新方式、与官方 CLI 兼容性以及安装文档链接。

### 归档与 checksum

归档文件名由 `out/minimax-code-${version}.tar.gz` 决定。压缩器开启 `portable: true`，working directory 是临时 staging 目录中的 `package` 子目录。生成 sha256 时：

- 先用 `createHash('sha256')` 计算压缩包字节；
- 写入形如 `<hex>  minimax-code-X.Y.Z.tar.gz\n` 的内容；
- 使用 `'wx'` flag 打开写入，确保不会覆盖已有 `.sha256`。

如果压缩包或其 `.sha256` 已经存在，会提前抛出 `Output already exists`，从而保证幂等性。

```mermaid
flowchart TD
    Start["读取 MCODE_RELEASE_TAG"] --> CheckDist["校验 dist/package.json 版本"]
    CheckDist --> CleanTree["校验提交工作树"]
    CleanTree --> HeadMatch["校验 dist.gitHead 与 HEAD"]
    HeadMatch --> Stage["复制 dist，排除 metafile.json"]
    Stage --> Manifest["生成 release manifest"]
    Manifest --> ManifestOk{"所有外部模块仅一种版本 ?"}
    ManifestOk -->|"否"| VersionConflict["抛出版本冲突"]
    ManifestOk -->|"是"| Licenses["复制 LICENSE / NOTICE / LICENSE-STATUS / THIRD_PARTY_NOTICES"]
    Licenses --> ThirdParty["复制 third_party LICENSE"]
    ThirdParty --> Meta["解析 metafile.inputs 提取包 License"]
    Meta --> WriteMeta["写入 release.json 与 README"]
    WriteMeta --> Exists{"输出 tar.gz 或 .sha256 已存在 ?"}
    Exists -->|"是"| Fail["拒绝覆盖输出"]
    Exists -->|"否"| Tar["生成 portable 压缩归档"]
    Tar --> Sha256["生成不可覆盖 .sha256"]
    Sha256 --> Done["返回目录路径"]
```

**图来源**  
- [scripts/package-cli-release.mjs:31-114](file://scripts/package-cli-release.mjs#L31-L114)

**章节来源**  
- [scripts/package-cli-release.mjs:1-114](file://scripts/package-cli-release.mjs#L1-L114)

## 安装验证流程

`scripts/verify-cli-release.mjs` 是归档验收的权威脚本。它的设计目标是**尽可能接近普通用户首次安装的效果**，不污染真实用户 profile，也不依赖全局 npm。

### 环境隔离

脚本首先从 `MCODE_RELEASE_TAG` 解析标签，然后强制要求 `MCODE_RELEASE_ARCHIVE` 为已解析路径，并限制当前平台为 Linux 或 macOS。接着计算归档的 sha256 并与同目录 `.sha256` 比较，不一致则立即失败。

随后脚本创建临时目录，构造如下隔离变量：

| 变量 | 作用 |
|---|---|
| `HOME` / `USERPROFILE` | 指向临时 home |
| `MINIMAX_DATA_DIR` | CLI 数据目录 |
| `MAVIS_DATA_DIR` | Mavis 数据目录 |
| `MCODE_DISABLE_TELEMETRY` | 关闭遥测 |
| `npm_config_cache` | 临时 npm cache |
| `npm_config_userconfig` | 临时 `~/.npmrc` |

同时删除 `NODE_PATH`、`NODE_OPTIONS` 以及任何 `npm_config_` 前缀的原生变量，以避免 CI 或开发机的缓存干扰真实安装过程。

### 安装命令语义

安装命令是：

- 使用 `npm install --global`；
- `--prefix` 指向独立 prefix；
- 指定 `https://registry.npmjs.org/`；
- `--include=optional`，保证原生模块参与安装；
- `--ignore-scripts=false`，允许 native 模块安装脚本运行；
- `--allow-scripts=better-sqlite3`，显式授权 SQLite 原生构建；
- `--no-audit` 与 `--no-fund`；
- 安装目标既是 `archive`，也代表待验收归档。

超时设置为 300 秒，以便原生编译不会过早中断。

### 安装后断言

| 断言 | 目的 |
|---|---|
| 读取 `release.json.version === MCODE_RELEASE_TAG` 解析版本 | 验证归档版本 |
| `release.json.tag === MCODE_RELEASE_TAG` | 验证原始 tag |
| `release.json.revision === HEAD` | 验证归档与当前代码提交一致 |
| 调用 `bin/mcode --version` 输出版本 | 验证 `mcode` launcher 能解析并返回版本 |
| 使用 `createRequire` 加载 `better-sqlite3` 并创建 `:memory:` 数据库 | 验证 native 模块加载和 SQLite |
| `@vscode/ripgrep` 的 `rgPath --version` 输出包含 `ripgrep` | 验证 ripgrep 可达 |
| 以新环境运行 `smoke.test.mjs` 与 `byok.test.mjs` | 验证离线能力、BYOK 路径与命令行入口 |
| 可选地输出 `package-install.json` | 将 status、版本、revision、sha256、平台、arch、node 写入报告 |

SMOKE 与 BYOK 套件是通过 `process.execPath --test` 在当前仓库目录运行的，并通过 `MCODE_TEST_CLI` 传入归档中的 `cli.js`，从而形成“归档安装的 mcode 驱动源码侧测试套件”的组合模型。

### 报告输出

如果设置了 `MCODE_VERIFY_REPORT_DIR`，脚本会创建该目录并将 `package-install.json` 写入其中，包含：

| 字段 | 内容 |
|---|---|
| status | `PASS` 或失败的错误信息 |
| version | 归档版本 |
| revision | HEAD commit |
| sha256 | 归档摘要 |
| platform | 当前系统 |
| arch | 架构 |
| node | Node 版本 |

此外，上层 verify 编排还会输出 `verification.json`，包含 gate 级别的状态、退出码、信号及耗时。

```mermaid
flowchart TD
    Env["设置 HOME、npm cache、禁用 telemetry"] --> CheckChecksum["比对 .sha256"]
    CheckChecksum --> NewPrefix["创建临时 home / prefix / npm-cache"]
    NewPrefix --> NpmInstall["npm install --global --include=optional --allow-scripts=better-sqlite3"]
    NpmInstall --> ReadMeta["读取 release.json"]
    ReadMeta --> AssertMeta["验证 version / tag / revision"]
    AssertMeta --> Launcher["调用 bin/mcode --version"]
    Launcher --> Sqlite["加载 better-sqlite3 并查询内存数据库"]
    Sqlite --> Ripgrep["用 @vscode/ripgrep rgPath 执行 --version"]
    Ripgrep --> Suite["运行 smoke 与 byok 测试"]
    Suite --> Report{"设置 MCODE_VERIFY_REPORT_DIR ?"}
    Report -->|"是"| Json["写入 package-install.json"]
    Report -->|"否"| Success["输出已安装归档摘要"]
    Json --> Success
```

**图来源**  
- [scripts/verify-cli-release.mjs:20-68](file://scripts/verify-cli-release.mjs#L20-L68)

**章节来源**  
- [scripts/verify-cli-release.mjs:1-68](file://scripts/verify-cli-release.mjs#L1-L68)

## 依赖关系分析

CLI release 的内部依赖呈现清晰的一层工具、一层脚本、一层工作流的层级结构。

```mermaid
graph TB
    Lib["lib/cli-release.mjs"] --> Release["scripts/release-cli.mjs"]
    Lib --> Package["scripts/package-cli-release.mjs"]
    Lib --> Verify["scripts/verify-cli-release.mjs"]
    Metadata["scripts/lib/release-metadata.mjs"] --> Package
    Dist["dist 构建产物"] --> Package
    Package --> Archive["minimax-code-X.Y.Z.tar.gz"]
    Archive --> Verify
    Verify --> Report["MCODE_VERIFY_REPORT_DIR 报告"]
    WorkFlow[".github/workflows/cli-release.yml"] --> Release
    WorkFlow --> Package
    WorkFlow --> Verify
    WorkFlow --> Publish["scripts/publish-cli-release.mjs"]
```

**图来源**  
- [scripts/release-cli.mjs:4-7](file://scripts/release-cli.mjs#L4-L7)
- [scripts/package-cli-release.mjs:7-9](file://scripts/package-cli-release.mjs#L7-L9)
- [scripts/verify-cli-release.mjs:7-8](file://scripts/verify-cli-release.mjs#L7-L8)
- [.github/workflows/cli-release.yml:24-189](file://.github/workflows/cli-release.yml#L24-L189)

耦合关系如下：

| 组件 | 被依赖方 | 耦合性质 |
|---|---|---|
| [scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs) | 无其他 release 脚本 | 中心语义，被三处消费 |
| [scripts/release-cli.mjs](file://scripts/release-cli.mjs) | `cliBuildVersion`、`versionFromTag`、`gh` | 外部 git 与 GitHub CLI 耦合 |
| [scripts/package-cli-release.mjs](file://scripts/package-cli-release.mjs) | `cliBuildVersion`、`cliExternalModules`、`readExtraction`、`tar` | dist 与 metadata、许可证文件耦合 |
| [scripts/verify-cli-release.mjs](file://scripts/verify-cli-release.mjs) | `versionFromTag` | 仅消费标签语义，其余通过 env 与 npm 交互 |
| [.github/workflows/cli-release.yml](file://.github/workflows/cli-release.yml) | 全部 scripts | 外部触发面 |

`package-cli-release.mjs` 与 `verify-cli-release.mjs` 之间的耦合非常弱：它们只在归档路径、tag 语义和 `release.json` 结构上达成一致。这也是“先打包、再安装验证”这种流水线容易复用的原因。

## 本地复现命令

推荐在干净的已 reviewed 提交上执行以下步骤。所有命令均以仓库根为当前目录。

### 第一步：验证主流程

```bash
export MCODE_RELEASE_TAG="v$(node -p 'require("./package.json").version')"
pnpm verify
```

这执行 [scripts/verify.mjs](file://scripts/verify.mjs) 的默认 full profile。对于 release 相关变化，它同样会触发归档包验证 step。

### 第二步：构建归档

```bash
node scripts/package-cli-release.mjs "$MCODE_RELEASE_TAG" /tmp/mcode-release
```

这会：

- 校验 `dist` 版本与 `gitHead`；
- 要求干净提交工作树；
- 复制 `dist`（排除 `metafile.json`）；
- 生成受控 `package.json`；
- 复制许可证与第三方声明；
- 生成 `release.json`；
- 生成 portable tar.gz 与 `.sha256`。

### 第三步：验证归档

```bash
MCODE_RELEASE_ARCHIVE="/tmp/mcode-release/minimax-code-${MCODE_RELEASE_TAG#v}.tar.gz" pnpm verify --profile package
```

`--profile package` 跳过非 archive-only 步骤，并调用 [scripts/verify-cli-release.mjs](file://scripts/verify-cli-release.mjs)。它也会重新做一次源码验证的归档验证 step，形成双重保障。

### 第四步：仅看 dry-run 计划

```bash
pnpm release:cli --version X.Y.Z --dry-run
```

它不会提交文件、不打 tag、不推送、不开 PR，只会打印 JSON 计划。适合在真实发布前先观察分支命名、base commit 与文件清单。

### 注意事项

- `--dry-run` 仍会执行版本、远端 tag/分支、基线与权限预检。
- 归档**不含 Node.js**，也不是真正的 offline bundle，只是可被 `npm install` 的安装归档。
- `package` profile 不能代替完整的源码类型检查、Lint、Windows 合约和全量测试。
- Windows 验证当前暂停，且 `verify-cli-release` 只支持 Linux 与 macOS。

**章节来源**  
- [scripts/release-cli.mjs:91-99](file://scripts/release-cli.mjs#L91-L99)
- [scripts/package-cli-release.mjs:105-114](file://scripts/package-cli-release.mjs#L105-L114)
- [scripts/verify-cli-release.mjs:10-17](file://scripts/verify-cli-release.mjs#L10-L17)
- [scripts/verify.mjs:15-75](file://scripts/verify.mjs#L15-L75)
- [docs/releasing.md:60-75](file://docs/releasing.md#L60-L75)

## 常见问题排查

| 现象 | 可能原因 | 排查步骤 |
|---|---|---|
| `Release tag must be vX.Y.Z or vX.Y.Z-prerelease` | tag 缺失 `v`、含多余空格、build metadata、或 prerelease 标识不符合规则 | 使用 `pnpm release:cli --version X.Y.Z --dry-run` 查看 `tag`，并确保标签形式符合 [scripts/lib/cli-release.mjs](file://scripts/lib/cli-release.mjs) 的正则 |
| `Release version must be newer than ...` | 版本号没有严格大于当前 `package.json` | 检查主干是否已经被更高版本更新过；prerelease 小于最终版 |
| `Start the release from the latest origin/main commit.` | 本地 HEAD 落后于 `refs/remotes/origin/main` | 先执行 `git fetch origin main`，或在最新 review 后提交上操作 |
| `Release ref already exists locally` | 本地存在同名 tag 或 `release/<tag>` | 检查 `git tag` 与 `git branch`；如需恢复，应先确认远端状态再清理 |
| `Release tag or branch already exists on origin.` | 远端已有相同 tag 或分支 | 不要直接覆盖；检查工作流草稿 Release，必要时手工清理未完成 draft |
| `Root and TUI package versions must match.` | 根与 TUI 清单版本不一致 | 重新运行发布命令，使两处同步；不要手工修改其一 |
| `Release tag must match root and TUI package versions.` | 标签与 manifest 不一致 | 先运行 `release:cli` 再打标 |
| `Packaging requires a clean committed working tree.` | 有未跟踪文件或未提交变更 | 提交或删除变更后重试，保持工作树干净 |
| `Build revision does not match HEAD.` | dist 由其他提交构建 | 重新用正确 `MCODE_RELEASE_TAG` 构建 |
| `Expected one installed version for ...` | 多份 importer 解析出不同外部模块版本 | 检查 workspace 或依赖树冲突，让打包环境解析到单一安装位置 |
| `Output already exists` | tar.gz 或 `.sha256` 已存在 | 更换输出目录，或删除旧归档后重建 |
| `Release archive checksum mismatch` | `.sha256` 与实际压缩包不一致 | 不要用旧的 `.sha256` 配新的归档；重新执行打包脚本 |
| `Package validation currently supports Linux and macOS.` | Windows 或 unsupported platform | 在 Linux/macOS runner 或等价主机上运行 |
| `npm install` 失败或原生模块安装超时 | native 编译依赖缺失、registry 不可达、网络超时 | 检查 `--allow-scripts=better-sqlite3`、npm registry、系统编译工具链；增大 `--timeout` 或查看 `MCODE_VERIFY_REPORT_DIR` |
| `mcode --version` 输出不符合预期 | `bin` 映射、CLI 入口或版本元数据异常 | 直接检查安装的 `bin/mcode` 与 `cli.js` |
| `smoke.test.mjs` 或 `byok.test.mjs` 失败 | 离线套件、凭证、Ripgrep 或 SQLite 未就位 | 检查 `ripgrep --version`、SQLite 内存库、`MCODE_TEST_CLI`、BYOK 可用性与网络策略 |
| GitHub Release 未创建或失败 | 尚未通过安装矩阵，或发布阶段失败 | 检查 build 与 install 矩阵报告；draft 可能已存在，不要误删已分发 tag |
| 版本 PR 未创建 | 未配置 `gh`/`gh-axi`，或网络失败 | 确认 `gh api user` 可用；若分支和标签已推送，可手工打开 PR |

关于“checksum mismatch”，最常见的原因是归档与 `.sha256` 不同步生成，或者用打包机外的校验器覆盖了其中之一。脚本在写入 `.sha256` 时使用 `'wx'` 模式，因此**只要两个文件之一已存在就会失败**，这正是有意为之的保护行为。

**章节来源**  
- [scripts/lib/cli-release.mjs:5-10](file://scripts/lib/cli-release.mjs#L5-L10)
- [scripts/package-cli-release.mjs:56-114](file://scripts/package-cli-release.mjs#L56-L114)
- [scripts/verify-cli-release.mjs:10-68](file://scripts/verify-cli-release.mjs#L10-L68)
- [docs/releasing.md:1-75](file://docs/releasing.md#L1-L75)

## 结论

CLI release 管线通过四层分离降低了发布风险：

1. **发布入口**只改变最少内容，且所有危险操作都被提交前校验包围。
2. **共享语义层**把 SemVer 标签、双 manifest 一致性、外部模块名单与构建矩阵收敛到一个文件中。
3. **打包脚本**以 `dist` 和 `release.json` 作为可信来源，严格控制 `package.json`、许可证、归档名与 checksum，并拒绝覆盖既有产出。
4. **安装验证**在干净 home、prefix 与 npm cache 中重装一次归档，再运行启动器、原生依赖、offline smoke 与 BYOK 套件。

GitHub Actions 把这些步骤绑定到一个标签上：先全量验证与扫描，再打包，再以 Node 22.19、24.2、25、26 在 Ubuntu 与 macOS 上验证，最后在 push 事件中创建 Draft Release。整个流程以“不覆盖已有发布、不以网络失败掩盖版本漂移、不把 dist 或用户 profile 作为平台产物”为原则。

对维护者的建议是：

- 始终从最新 reviewed 的 `origin/main` 开始；
- 先跑 `pnpm release:cli --version X.Y.Z --dry-run`；
- 再用 `node scripts/package-cli-release.mjs` 生成归档；
- 用 `MCODE_RELEASE_ARCHIVE=... pnpm verify --profile package` 验证；
- 遇到远程冲突时不要强行重写 tag 或 branch；
- 发布失败时优先检查工作流 artifact、draft Release 与 `MCODE_VERIFY_REPORT_DIR`。