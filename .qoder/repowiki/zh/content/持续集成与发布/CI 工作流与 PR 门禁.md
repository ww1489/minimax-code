# CI 工作流与 PR 门禁

<cite>
**本文引用的文件**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [.github/workflows/performance.yml](file://.github/workflows/performance.yml)
- [.github/workflows/source-candidate.yml](file://.github/workflows/source-candidate.yml)
- [.github/branch-protection.json](file://.github/branch-protection.json)
- [.github/PULL_REQUEST_TEMPLATE.md](file://.github/PULL_REQUEST_TEMPLATE.md)
- [.github/actions/setup-gitleaks/action.yml](file://.github/actions/setup-gitleaks/action.yml)
- [scripts/verify.mjs](file://scripts/verify.mjs)
- [scripts/run-vitest-suite.mjs](file://scripts/run-vitest-suite.mjs)
- [scripts/lib/vitest-suites.mjs](file://scripts/lib/vitest-suites.mjs)
- [test/vitest-suites.json](file://test/vitest-suites.json)
- [package.json](file://package.json)
</cite>

## 目录

1. [简介](#简介)
2. [CI 工作流总览](#ci-工作流总览)
3. [源候选与发布流水线](#源候选与发布流水线)
4. [可复用 Action 的职责边界](#可复用-action-的职责边界)
5. [分支保护规则](#分支保护规则)
6. [Pull Request 模板约定](#pull-request-模板约定)
7. [常见问题与排查方法](#常见问题与排查方法)
8. [维护者检查清单](#维护者检查清单)

## 简介

本仓库的持续集成体系由 `pnpm verify` 门控矩阵、PR 性能比较和源码归档审计三类流程构成。所有 CI 作业最终汇聚为两个受保护的 GitHub Status Check：

| Status Check | 用途 |
| --- | --- |
| `verification` | 编译、类型检查、测试与跨平台验证的门控汇总 |
| `source-history-artifact` | 从当前提交导出不可变源码包，并在独立环境中重新安装和验证 |

日常开发中最常用的入口是 `pnpm verify`；它把仓库根目录中的全部验证步骤定义为一个有序门控列表，使本地复现与 CI 执行保持一致。

## CI 工作流总览

`.github/workflows/ci.yml` 是 PR 合并的主要门禁。它的结构可以拆分为四个逻辑层：变更范围判断、文档专用流水线、平台矩阵验证、以及最终的 `verification` 聚合状态。

### 触发条件

| 触发方式 | 行为 |
| --- | --- |
| `push` | 仅对 `main` 分支触发 |
| `pull_request` | 打开、更新、重开均会执行 |
| `workflow_dispatch` | 支持手动运行一次完整验证 |

所有任务都启用了 `concurrency.cancel-in-progress: true`，同一分支上的重复推送到新提交时会自动取消旧结果。

### 变更范围筛选

`changes` job 首先安装 Node.js，再以 `fetch-depth: 0` 拉取完整历史后执行 `scripts/ci-changes.mjs`。该脚本返回 `docs_only` 输出，决定后续是否走精简文档验证路径。这是整个工作流的分支决策点。

### 文档专用验证

当 `docs_only` 为 `true` 时，`docs` job 只运行 `pnpm verify --profile docs`，并使用 `MCODE_VERIFY_REPORT_DIR` 收集报告到临时目录。该 job 通过 `actions/upload-artifact` 在任意情况下上传 `documentation-verification-*` 产物。

### 平台矩阵验证

`verify` job 以 `fail-fast: false` 并行执行三套系统：

| 系统 | Node | 配置文件 | 说明 |
| --- | --- | --- | --- |
| `ubuntu-latest` | 24 | `full` | 执行完整能力矩阵 |
| `macos-latest` | 24 | `platform` | 执行平台契约 |
| `windows-latest` | 24 | `windows` | 仅执行 Windows 受约范围 |

每个节点都会 `pnpm install --frozen-lockfile`，并以各自的 profile 调用 `pnpm verify`。报告包含 `verification.json`、`verification.md` 与 `export.json`。

### verification 聚合状态

名为 `verification` 的收尾 job 仅在 `if: ${{ always() }}` 条件下执行，并校验以下不变式：

```mermaid
flowchart TD
    Start(["变更分类"]) --> DocsOnly{"仅文档变更?"}
    DocsOnly -->|"是"| RunDocs["运行文档验证"]
    DocsOnly -->|"否"| RunMatrix["运行平台矩阵验证"]
    RunDocs --> ExpectedDocs{"docs 成功且矩阵跳过?"}
    ExpectedDocs -->|"是"| Pass["聚合为成功"]
    ExpectedDocs -->|"否"| Fail["聚合为失败"]
    RunMatrix --> ExpectedMatrix{"矩阵成功且文档跳过?"}
    ExpectedMatrix -->|"是"| Pass
    ExpectedMatrix -->|"否"| Fail
```

**图表来源**
- [.github/workflows/ci.yml:90-121](file://.github/workflows/ci.yml#L90-L121)

这意味着 `verification` 不是简单地“任一失败即失败”，而是要求计划内的检查集合与实际结果完全匹配。如果 CI 新增了一个未声明的检查，或遗漏了预期 job，该步骤也会显式失败。

### 各阶段职责划分

| 阶段 | 负责位置 | 主要责任 |
| --- | --- | --- |
| install | `.github/workflows/ci.yml` | 固定 pnpm 与 Node 版本、使用 `--frozen-lockfile` |
| build | `scripts/verify.mjs` | `typecheck`、`build`、`check:standalone` |
| test | `scripts/verify.mjs` | `test:capabilities`、`test:code-sdk`、`test:windows`、`test:smoke` 等 |
| verify | `scripts/verify.mjs` + 聚合 job | 按 profile 裁剪门控并生成 `verification.json` |
| release | 由发布工作流单独管理 | 不在通用 CI 中执行 |

### 关键结论

- 修改任何被 `pnpm verify` 调用的 npm script，都可能影响 PR 门控；不要仅在 `package.json` 中添加命令就假设它已在 CI 中生效。
- 若希望某个测试只在全量验证中运行，应通过 `scripts/verify.mjs` 中的 `fullOnly`、`platforms` 或 `windows` 标记控制，而不是只依赖工作流 `if:` 表达式。
- `verification` job 要求每个计划的 gate 都被正确规划，否则会主动失败。因此增加新的构建或校验目标后，必须确认其落在当前 profile 的预期集合内。

**章节来源**
- [.github/workflows/ci.yml:1-121](file://.github/workflows/ci.yml#L1-L121)
- [scripts/verify.mjs:1-85](file://scripts/verify.mjs#L1-L85)
- [scripts/verify.mjs:180-259](file://scripts/verify.mjs#L180-L259)
- [package.json:7-40](file://package.json#L7-L40)

## 源候选与发布流水线

`.github/workflows/source-candidate.yml` 面向发布审计，不接受普通 push 触发，只能通过 `workflow_dispatch` 或 `workflow_call` 输入 `revision` 参数运行。

### 工作流程

```mermaid
sequenceDiagram
    participant Operator as "发布操作者"
    participant Candidate as "源候选工作流"
    participant Export as "导出未验证源码"
    participant Audit as "安全扫描与重新验证"
    participant Report as "验证报告聚合"

    Operator->>Candidate: 传入 revision 并触发
    Candidate->>Export: 解压并提交源码压缩包
    Export-->>Audit: artifact unverified-source-{revision}
    Audit->>Audit: gitleaks 扫描 Git 历史
    Audit->>Audit: gitleaks 扫描导出源码目录
    Audit->>Audit: 在干净目录中重新 pnpm install
    Audit->>Audit: 运行 pnpm verify --profile archive
    Audit->>Report: 上传 candidate-validation-{os}
    Report-->>Operator: source-candidate-{revision}
```

**图表来源**
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)
- [.github/actions/setup-gitleaks/action.yml:1-15](file://.github/actions/setup-gitleaks/action.yml#L1-L15)

### export job

`export` job 以完整历史检出指定 revision，调用 `scripts/export-source-preview.mjs` 生成 `minimax-code-source.tar.gz`，再用 `scripts/source-candidate.mjs unpack` 解包到审计目录。之后通过共享 action 安装经 SHA-256 校验的 gitleaks，分别扫描 Git 历史和导出后的源码目录。

### validate job

`validate` job 在 `ubuntu-latest` 和 `macos-latest` 上并行执行：

1. 下载 `unverified-source-*` artifact。
2. 将源码解压到全新目录。
3. 通过 `--store-dir "$RUNNER_TEMP/candidate-store"` 隔离依赖存储。
4. 使用官方 npm 注册表执行 `pnpm install --frozen-lockfile`。
5. 运行 `pnpm verify --profile archive`，并通过 `MCODE_VERIFY_REVISION` 记录待验证的提交。
6. Linux 环境额外扫描 `dist` 目录。

需要注意的是，Windows 校验在注释中被明确标记为“暂时暂停”，直到其校验逻辑可靠为止。

### publish job

`publish` job 下载导出包和两个平台的验证报告，然后调用 `scripts/source-candidate.mjs finalize`。只有 Linux 与 macOS 的报告都齐全时才会生成最终的 `source-candidate-{revision}` artifact。

### 与通用 CI 的关系

通用 `ci.yml` 不直接创建 `source-history-artifact` 状态；该状态由外部发布者通过 `workflow_call` 组合此工作流并上报。因此对 `source-candidate.yml` 的任何改动都应同时确认：

- 导出的 tar 包内容是否与 git 仓库同步。
- `archive` 配置是否能在无 `.git` 的目录中生成正确的 revision。
- gitleaks 版本是否与 `.gitleaks.toml` 策略兼容。
- Windows 被跳过校验的行为是否符合当前发布授权要求。

**章节来源**
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)
- [.github/actions/setup-gitleaks/action.yml:1-15](file://.github/actions/setup-gitleaks/action.yml#L1-L15)

## 可复用 Action 的职责边界

当前仓库只在 `.github/actions/setup-gitleaks/action.yml` 中封装了一个 composite action。它的设计意图很清晰：**只负责任务所需二进制文件的确定性下载与路径注入**。

### 行为说明

| 约束 | 实现 |
| --- | --- |
| 固定版本 | 指向 `v8.24.3` 的预构建 Linux x64 发布包 |
| 完整性校验 | 下载后再用固定 SHA-256 校验 |
| 幂等路径 | 写入 `$RUNNER_TEMP/gitleaks` 并追加到 `$GITHUB_PATH` |
| 网络健壮性 | 启用重试、连接超时和总时长限制 |
| 平台局限 | 当前只针对 Linux x64 |

### 边界原则

1. **不要在此 action 中放置业务校验逻辑。** gitleaks 的配置位于 `.gitleaks.toml`，action 只做安装。
2. **不要缓存长期路径下的工具。** 它把工具放在 runner 临时目录，从而避免不同 workflow 之间互相污染。
3. **不要扩展为多平台分发。** 由于没有校验非 Linux 二进制，也不应在本次变更中引入 Windows 预构建包。
4. **不要绕过 `--strict` 校验。** SHA-256 校验是发布审计信任链的一部分。

### 与其他工作流的协作关系

```mermaid
graph LR
    SourceCandidate["源候选工作流"] --> SetupGitleaks["setup-gitleaks"]
    Validate["独立验证 job"] --> SetupGitleaks
    ExportJob["源码导出 job"] --> Scan["Git 历史与源码扫描"]
    Scan --> SetupGitleaks
```

**图表来源**
- [.github/workflows/source-candidate.yml:28-100](file://.github/workflows/source-candidate.yml#L28-L100)
- [.github/actions/setup-gitleaks/action.yml:1-15](file://.github/actions/setup-gitleaks/action.yml#L1-L15)

**章节来源**
- [.github/actions/setup-gitleaks/action.yml:1-15](file://.github/actions/setup-gitleaks/action.yml#L1-L15)
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)

## 分支保护规则

`.github/branch-protection.json` 定义了 `main` 分支的保护策略。它由自动化系统读取并转换为 GitHub 分支保护设置。

### 受保护项

| 约束 | 值 | 含义 |
| --- | --- | --- |
| `required_status_checks.strict` | `true` | 分支必须是最新提交；否则强制检查不会通过 |
| `required_status_checks.checks` | `verification`、`source-history-artifact` | 合并前这两个 status check 必须成功 |
| `required_pull_request_reviews.required_approving_review_count` | `1` | 至少需要一次批准 |
| `required_pull_request_reviews.require_last_push_approval` | `true` | 获得批准后如有推送，仍需重新批准 |
| `required_pull_request_reviews.dismiss_stale_reviews` | `true` | 新提交后撤销已失效的评审 |
| `required_pull_request_reviews.require_code_owner_reviews` | `false` | 不强制 code owner 审批 |
| `required_conversation_resolution` | `true` | 必须解决所有评审意见才能合并 |
| `enforce_admins` | `true` | 管理员也必须遵守同样规则 |
| `allow_force_pushes` | `false` | 禁止强制推送到受保护分支 |
| `allow_deletions` | `false` | 禁止删除受保护分支 |

### 对日常开发的影响

1. **每次评审通过后都要重新请求批准。** `require_last_push_approval` 意味着即使代码已经有人 approving，只要又提交了补丁，仍需再次过审。这能防止他人批准的内容被静默替换。
2. **不要依赖 `--force` 覆盖 `main`。** 分支既不允许强制推送，也不允许删除。
3. **管理员也不能绕过检查。** `enforce_admins` 表明项目把质量门槛视为团队协议而非权限开关。
4. **合并前必须清理评审对话。** `required_conversation_resolution` 阻止把未回复的评论带入主分支。
5. **必须保持头部提交稳定。** 因为 `strict: true`，push 之后如果基础分支变化，合并前的最后一段 push 会被拒绝。

### 规则与 CI 的配合关系

```mermaid
stateDiagram-v2
    [*] --> 已打开
    已打开 --> 通过验证 : "verification 成功"
    通过验证 --> 等待审阅 : "需要至少一次批准"
    等待审阅 --> 已通过审阅 : "获得批准"
    已通过审阅 --> 等待修订 : "有新提交"
    等待修订 --> 等待审阅 : "重新请求批准"
    等待审阅 --> 合并 : "通过 conversation resolution"
    合并 --> [*]
```

**图表来源**
- [.github/branch-protection.json:1-26](file://.github/branch-protection.json#L1-L26)

### 注意事项

- `verification` 是当前唯一的通用构建状态检查。其他如 `performance`、`compatibility`、`security`、`cli-release`、`python-sdk` 等工作流属于增强或领域检查，不在此强制列表中。
- `source-history-artifact` 是发布审计通道状态。普通开发者在没有触发源候选流程时看到该状态为 pending 属正常现象，不应据此认为 PR 失败。
- 如需调整受检 job，应优先修改 `.github/branch-protection.json`，而非直接依赖前端按钮设置。

**章节来源**
- [.github/branch-protection.json:1-26](file://.github/branch-protection.json#L1-L26)

## Pull Request 模板约定

`.github/PULL_REQUEST_TEMPLATE.md` 不仅是一份表单，也是对 CI 门控结果的承诺说明。

### 必填内容域

| 字段 | 要求 |
| --- | --- |
| `Change` | 描述用户可见问题与结果行为；能关联公开 issue 时应给出链接 |
| `Validation` | 列出实际执行的检查、提交号或基准版本，以及不适用原因 |
| `Performance` | 填写基本检查或 `perf:full` 的结果；完整覆盖率场景需附上 head 与 base 的对比链接 |
| `NOT RUN` | 说明平台限制或服务边界导致的跳过原因 |
| Publication and contribution checks | 勾选许可、凭证清理、源码清单与测试声明 |
| Maintainer handoff | 记录发布范围或许可证变更及 shared-source 端口状态 |

### 为何这些约定会影响开发流程

1. **性能结果不能默认当作通过。** 模板明确区分“基本 / perf:full”和“未完成”，这与性能检查返回 exit code `2`（不确定）且不等同通过的语义一致。
2. **服务边界需要显式声明。** 离线模拟结果不能替代线上验收，这有助于避免把 mock 数据误读为真实回归。
3. **测试声明必须落到 `test/vitest-suites.json`。** 这与 `scripts/lib/vitest-suites.mjs` 中的 inventory violation 检查对应；新增测试如果不登记，会在覆盖范围校验中被标记为缺失。
4. **源代码与二进制发布物分离。** “新增或删除源文件后需重新生成 `release/public-source.json`”是一条明确的可审计要求，也是 `source-candidate` 工作流能重新验证的前提。
5. **中英文文档需同步维护。** 模板中的双向语言要求与仓库根部的中英文 README 风格一致。

### PR 标签与产品范围

模板引用了维护者指南中的 label 约定，建议标注：

- 变更类型：`bug`、`enhancement`、`documentation`、`dependencies`
- 受影响产品：`cli`、`tui`、`desktop`

性能相关变更应添加 `perf:full`，才能让 `performance.yml` 中忽略 label 事件的逻辑放行全量 suite。

**章节来源**
- [.github/PULL_REQUEST_TEMPLATE.md:1-26](file://.github/PULL_REQUEST_TEMPLATE.md#L1-L26)
- [scripts/lib/vitest-suites.mjs:1-53](file://scripts/lib/vitest-suites.mjs#L1-L53)
- [test/vitest-suites.json:1-10](file://test/vitest-suites.json#L1-L10)

## 常见问题与排查方法

### CI 失败的定位顺序

```mermaid
flowchart TD
    Start(["CI 失败"]) --> FindCheck["确认失败的是 verification 还是 source-history-artifact"]
    FindCheck -->|"verification"| OpenSummary["查看 verification 聚合状态"]
    FindCheck -->|"source-history-artifact"| CheckWorkflow["检查源候选 workflow 调用和 revision"]
    OpenSummary --> Artifacts["下载对应 platform-node run_attempt 的 verification artifact"]
    Artifacts --> GateTable["定位 FAIL 行对应的 gate"]
    GateTable --> RetryGate["在本地运行 scripts/verify.mjs 对应 profile"]
    RetryGate --> FixAndRedeploy["修复后重新 push 或触发 workflow_dispatch"]
```

**图表来源**
- [.github/workflows/ci.yml:62-121](file://.github/workflows/ci.yml#L62-L121)
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)

#### 第一步：看聚合状态

`verification` job 的输出并不只显示最后一个失败步骤，而是要求每个 plan 中的 gate 都已存在。如果某次提交让某个 job 从未计划却仍然处于 pending，应先检查工作流 `needs` 和 `if:` 是否覆盖了该状态。

#### 第二步：使用 verification report

`pnpm verify` 会把每步门控写入 `verification.json`。关键字段包括：

| 字段 | 含义 |
| --- | --- |
| `status` | `PASS`、`FAIL`、`SKIP`、`RUNNING`、`NOT_RUN` |
| `reason` | 跳过原因或终止原因 |
| `durationMs` | 单次门控耗时 |
| `exitCode` | 退出码 |
| `signal` | 进程信号 |
| `errorCode` | spawn 错误码 |
| `revision` | 被验证提交的 commit ID |
| `profile` | `full`、`platform`、`windows`、`docs`、`archive`、`package` |

#### 第三步：对照具体门控

`scripts/verify.mjs` 中的 `steps` 数组是唯一权威来源。常见 gate 如下：

| gate | 典型失败原因 |
| --- | --- |
| `check:source` | `release/public-source.json` 与实际源码不一致 |
| `check:tsconfig` | TypeScript 路径映射与生成产物不一致 |
| `typecheck` | 只在全量 profile 中运行 |
| `test:code-sdk` | 只在 darwin、linux 执行，无法在 Windows 复现 |
| `test:sandbox` | 仅 macOS 提供原生 helper |
| `test:policy` | 依赖 POSIX 权限语义 |
| `test:artifact` | 公开产物完整性或快照差异 |
| `test:smoke` | CLI 启动或退出码契约失败 |

### 如何理解 `skipReason`

门控跳过不是失败，但会导致 `planned` 集合发生变化，从而影响聚合 job 的判断。例如：

- `profile === "windows"` 会跳过未标记 `windows` 的步骤。
- `profile === "docs"` 会跳过未标记 `docs` 的步骤。
- `profile === "archive"` 会跳过 `requiresGit` 步骤。
- `profile !== "package"` 时会跳过带 `packageOnly` 的门控。

### 如何复现 CI 门控矩阵

推荐顺序：

1. 先运行 `node scripts/verify.mjs --list`，查看当前平台的 planned gates。
2. 再运行 `pnpm verify`，等价于 `scripts/verify.mjs`，使用默认 `full` profile。
3. 若只想复现某个子系统，使用 `pnpm verify --profile <name>`。
4. Windows 合约可用 `--profile windows`，但脚本会校验必须在 `win32` 上运行。
5. 文档变更可用 `--profile docs`，归档验证可用 `--profile archive`，发布包验证可用 `--profile package`。
6. Vitest 套件实际通过 `scripts/run-vitest-suite.mjs <suite>` 执行，并由 `test/vitest-suites.json` 枚举。

### `run-vitest-suite.mjs` 的重要行为

该脚本会固定 `LANG`、`LANGUAGE`、`LC_ALL`、`LC_MESSAGES` 为 `C`，使本地与 CI 的国际化行为一致。它在 Windows 上还会把 `TEMP`/`TMP` 解析为短路径，以避免 libuv 对 8.3 长路径监视产生干扰。此外，Windows 用例会通过 `--maxWorkers 1` 串行执行，以降低 SQLite 和文件系统竞争带来的 I/O 抖动。

### 如何临时跳过某项检查

不建议用 `--no-verify` 或类似机制绕过门禁。更稳妥的方式是：

1. **修正根本问题。** 大多数 `FAIL` 来自真实契约破坏。
2. **调整 profile 范围。** 某些测试本就只应在 `full` 模式运行；若只是临时缩小验证面，应修改 `scripts/verify.mjs` 中的标志，而不是提交绕过分支。
3. **确认 skip 符合预期。** 如果某 gate 被跳过导致聚合失败，应解释其 `skipReason`，并尽量补全目标平台的 coverage。
4. **性能检查不能用 label 轻易关闭。** `performance.yml` 已显式过滤掉非 `perf:full` 的 `labeled`/`unlabeled` 事件，label 本身不会代替一次完整的性能运行。
5. **Source History Artifact 不可由普通 PR 自行消除。** 该状态来自 `source-candidate.yml` 的 `workflow_call` 产出，不属于可随意删改的常规检查。

### 为什么需要保留 `scripts/verify.mjs` 与 `scripts/run-vitest-suite.mjs` 同步

`scripts/verify.mjs` 是门控顺序的唯一定义处；`scripts/run-vitest-suite.mjs` 是 Vitest 套件的实际执行器；`test/vitest-suites.json` 是套件清单。三者共同决定一个 `.test.*` 文件是否会进入 CI。若只更新配置文件而未更新执行脚本，可能出现本地通过但 CI 遗漏的情况；反之则可能引入未在清单中登记的第三方测试，触发生命周期覆盖校验。

`scripts/lib/vitest-suites.mjs` 会比对 `Object.values(suites).flat()` 与实际扫描到的测试文件，并把 `packages/` 下未注册的测试报告为 violation。这个设计让“新增测试但未登记”成为显式错误，而不是静默遗漏。

**章节来源**
- [.github/workflows/ci.yml:1-121](file://.github/workflows/ci.yml#L1-L121)
- [.github/workflows/performance.yml:1-100](file://.github/workflows/performance.yml#L1-L100)
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)
- [scripts/verify.mjs:1-85](file://scripts/verify.mjs#L1-L85)
- [scripts/verify.mjs:180-259](file://scripts/verify.mjs#L180-L259)
- [scripts/run-vitest-suite.mjs:1-46](file://scripts/run-vitest-suite.mjs#L1-L46)
- [scripts/lib/vitest-suites.mjs:1-53](file://scripts/lib/vitest-suites.mjs#L1-L53)
- [test/vitest-suites.json:1-10](file://test/vitest-suites.json#L1-L10)

## 维护者检查清单

每当新增或修改流程时，请逐项核对。

### 新增 npm script

- [ ] 是否在 `package.json` 中声明。
- [ ] 是否已被 `scripts/verify.mjs` 的 `steps` 引用。
- [ ] 是否标注 `windows`、`platforms`、`fullOnly`、`docs` 或 `packageOnly`。
- [ ] 其行为是否与 CI 中使用的 node、pnpm、lockfile 一致。

### 新增 Vitest 套件

- [ ] 是否在 `test/vitest-suites.json` 的合适 group 中声明。
- [ ] 是否可通过 `scripts/run-vitest-suite.mjs <suite>` 单独执行。
- [ ] 是否经过 `scripts/lib/vitest-suites.mjs` 的覆盖校验。
- [ ] 若涉及 native 依赖、SQLite 或并发，是否评估了 `--maxWorkers` 与超时。

### 新增工作流

- [ ] 是否在 `on` 中明确了所有触发条件。
- [ ] 是否有 `concurrency` 防止同 ref 重复累积。
- [ ] 是否为长时间 job 设置 `timeout-minutes`。
- [ ] 是否使用固定 action tag 而非浮动的 main 分支名。
- [ ] 是否考虑 `fail-fast` 与 `needs` 的聚合语义。
- [ ] 是否向 `.github/branch-protection.json` 申请加入必要 status check。
- [ ] 是否需要为报告上传 artifact，并注明 retention 时间。
- [ ] 是否更新 `PULL_REQUEST_TEMPLATE.md` 中相关的验证说明。

### 修改分支保护规则

- [ ] 是否只修改 JSON 而非仅在前端设置。
- [ ] 是否需要把新 state check 加入 `required_status_checks.checks`。
- [ ] 是否确认 `enforce_admins`、`require_last_push_approval`、`dismiss_stale_reviews` 的行为符合期望。
- [ ] 是否确认 `strict: true` 会要求最后 push 仍通过全部检查。

### 修改源候选或发布流程

- [ ] 是否能在无 `.git` 环境下通过 `MCODE_VERIFY_REVISION` 确定 revision。
- [ ] 是否保证 tar 内容与 git 仓库一致。
- [ ] 是否验证 `archive` profile 仍能生成可审计报告。
- [ ] 是否确认 gitleaks 的 sha256 与二进制版本保持稳定。
- [ ] 是否评估 Linux、macOS、Windows 验证范围的兼容性。

**章节来源**
- [.github/workflows/ci.yml:1-121](file://.github/workflows/ci.yml#L1-L121)
- [.github/workflows/source-candidate.yml:1-137](file://.github/workflows/source-candidate.yml#L1-L137)
- [.github/branch-protection.json:1-26](file://.github/branch-protection.json#L1-L26)
- [.github/PULL_REQUEST_TEMPLATE.md:1-26](file://.github/PULL_REQUEST_TEMPLATE.md#L1-L26)
- [scripts/verify.mjs:1-85](file://scripts/verify.mjs#L1-L85)
- [scripts/lib/vitest-suites.mjs:1-53](file://scripts/lib/vitest-suites.mjs#L1-L53)