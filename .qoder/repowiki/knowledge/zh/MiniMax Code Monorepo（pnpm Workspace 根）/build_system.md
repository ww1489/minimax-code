## 概述

本仓库是一个 MiniMax Code monorepo，构建与制品管理以 **pnpm workspace** 为根、**esbuild** 为核心打包器、**GitHub Actions** 作为 CI/CD 驱动的统一方式。整个产物最终是一个自包含的 `dist/` 目录 + tar.gz 归档，供 npm/GitHub Releases 分发。

## 关键文件与角色

- 顶层入口：`package.json` 声明了所有脚本入口（`build`、`release:cli`、`verify`、各 `test:*`、`typecheck`），并通过 `.npmrc` + `pnpm-workspace.yaml` 声明 30+ workspace 包以及 `third_party/pi-mono/packages/*`、`third_party/sandbox-runtime` 等外部模块。
- 打包主脚本：`scripts/build.mjs` —— 基于 `esbuild` 把 `packages/tui/src/index.ts`、`mcode-tools`、`matrix-mcp-stdio`、image-preview-worker、quickjs-worker、browser-program-worker 等多个 entry bundle 进 `dist/`。
- TypeScript：`tsconfig.node.json` 是基础（strict、noUncheckedIndexedAccess、verbatimModuleSyntax、declarationMap、skipLibCheck）；`tsconfig.standalone.json` 通过大量 `paths` 映射 workspace 与 third_party 包名到源码路径，供 `tsc -p tsconfig.standalone.json` 做类型检查。
- Vitest：`vitest.oss.config.mjs` 借助 `readExtraction()` 与 `packageExportEntries()` 从 release metadata 动态生成 alias 并扫描 `allSuiteFiles(root)` 决定测试集合。
- 验证器：`scripts/verify.mjs` + `scripts/lib/release-metadata.mjs` 提供 `--profile {docs,platform,windows,full,package}` 多配置验证。
- CI：`.github/workflows/ci.yml`（source verification）、`.github/workflows/cli-release.yml`（tagged CLI release）。此外还有 `performance.yml`、`python-sdk.yml`、`security.yml`、`compatibility.yml`、`source-candidate.yml` 等。
- 依赖补丁：`patches/@google__genai@2.32.0.patch` + `package.json.pnpm.patchedDependencies`。

## 架构与约定

### 1. 单一入口构建（Single-Entrypoint Bundling）
`scripts/build.mjs` 用自定义 plugin `standalone-workspace-sources` 拦截非相对 specifiers，解析 pnpm workspace package 的 `exports` → `src` 源文件，并把 `./dist/` 前缀替换成 `./src/`，从而直接打包源码而非预编译产物。这使 `pnpm build` 成为跨平台的一键构建命令，输出到 `dist/`。

### 2. 环境变量注入产品身份
esbuild `define` 阶段注入：`__CLI_VERSION__`（来自 `scripts/lib/cli-release.mjs::cliBuildVersion`）、`__CLI_CHANNEL__: 'source'`、`__IS_NPM_BUILD__`、`__BUILD_PROFILE__: '"tui"'`、`__TUI_BUILD_ENV__: '"prod"'`、`__TUI_BUILD_VARIANT__: '"standard"'`、`__TUI_NPM_DIST_TAG__: '"latest"'`。同时 banner 与 define 取自 `lib/tui-npm-bundle-profile.mjs::createTuiBundleModuleLocationConfig`。

### 3. 多入口 + Worker + 二进制分发
除 `cli.js` 外还产出 `image-preview-worker.js`、`quickjs-worker.js`、`browser-program-worker.js`、`mcode-tools.js`、`matrix-mcp-stdio.js`；并复制 `packages/tui/configs`、`packages/tui/native`、第三方 `seccomp`/`srt-win`/`java-proxy-agent` 至 `dist/vendor/`，以及 QuickJS/Emscripten wasm、photon_rs wasm 等 runtime 资源。

### 4. 版本来源与 Channel
版本来自 `scripts/lib/cli-release.mjs`，`__CLI_CHANNEL__` 固定为 `source`，`__TUI_NPM_DIST_TAG__` 固定为 `latest`。release tag（如 `vX.Y.Z`）会写入 `MCODE_RELEASE_TAG` 并在生成的 `dist/package.json` 里附带 `gitHead`。

### 5. 验证流程统一化
`pnpm verify`（即 `node scripts/verify.mjs`）是质量门控核心，按 profile 选择文档/平台/windows/full/package 验证集，并通过 `MCODE_VERIFY_REPORT_DIR` 输出结构化报告（verification.json / export.json / verification.md）给 CI artifact。

### 6. CI 矩阵与门禁
`ci.yml` 在 `ubuntu-latest / macos-latest / windows-latest` 上跑 `pnpm verify --profile {full|windows|platform}`，并有一个 `docs` 专用 job（仅当 `scripts/ci-changes.mjs` 判定为 docs_only 时运行）。final `verification` job 汇总结果，要求 `CLASSIFICATION=success` 且 docs/verify 二选一成功。

`cli-release.yml` 在 tag push 触发：校验 tag commit = HEAD → gitleaks 全仓扫描 → `pnpm verify` → `pnpm package-cli-release` 打 tar.gz → upload-artifact → 跨 OS（`needs.build.outputs.matrix` 动态生成）安装验证 → `publish-cli-release.mjs` 推送 releases。额外的 `publish-acp` job 在 `MCODE_ACP_PUBLISH=true` 时将 `packages/code-acp` 同步发布到 npm，需等待同版本 `@minimax-ai/code` 就位。

### 7. 外部/私有代码混编
workspace 显式纳入 `third_party/pi-mono/packages/{agent,ai,coding-agent,tui}` 与 `third_party/sandbox-runtime`，这些不是 npm 发布物而是仓库内嵌代码；构建期通过 `tsconfig.standalone.json` 的 paths 与 build script 的 sourcePlugin 共同感知。

## 约束与规范（可验证项）

- 根 `package.json.engines` 限制 Node `>=22.19 <23 || >=24.2 <27`，CI 统一使用 node 24（`.github/workflows/*.yml`），lockfile 锁定 `pnpm@9.12.0`（`packageManager` 字段 + `pnpm/action-setup@ea17c68...` version 指定）。
- `pnpm install` 必须带 `--frozen-lockfile`（CI 中显式出现），不得修改 `pnpm-lock.yaml` 而不提交。
- 原生依赖由 `pnpm.onlyBuiltDependencies: ["better-sqlite3","esbuild","node-pty"]` 精确白名单管控。
- `patchedDependencies.@google/genai@2.32.0` 必须存在于 `patches/` 目录，否则 pnpm 解析失败。
- `scripts/build.mjs` 在解析 specifier 时若 `exported.target` 非字符串或不以 `./` 开头会 throw `Unmapped workspace export`；导入路径不在 package directory 下则抛出 `Missing workspace source` —— 强制 workspace 包导出需通过 `package.json.exports` 显式声明。
- `ci.yml` 的 `verification` job 使用条件语句强制 `DOCS_ONLY` 场景下 `MATRIX_RESULT=skipped`、非 docs 场景下 `DOCS_RESULT=skipped`，这是流水线级别的排他约束。
- `cli-release.yml` 的 `build` job 在 push 事件下执行 `git rev-parse "refs/tags/$REQUESTED_TAG^{commit}"` 与 `HEAD` 比较相等性，禁止 tag 指向非当前 commit 的 release。
- `onlyBuiltDependencies` 与 `overrides.*`（如 vitest/vite/hono/minimatch/ajv 等版本强转）集中声明在根 `package.json.pnpm` 块，子包不得覆盖。
- 构建目标被固定为 `target: "node22"`（见 `scripts/build.mjs`），意味着产物不可随意降级/升配 Node 版本。