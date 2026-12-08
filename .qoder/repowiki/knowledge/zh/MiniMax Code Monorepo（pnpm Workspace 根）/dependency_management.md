## 系统概览

本仓库是一个以 **pnpm workspace** 为核心的 Node.js/TypeScript Monorepo，同时包含 Python SDK、第三方被 vendor 的代码，通过多种机制统一声明和版本管控依赖。

### 包管理与工作区
- 根 `package.json` 声明 `"packageManager": "pnpm@9.12.0"`，并以 `type: module` 使用 ESM。
- `pnpm-workspace.yaml` 列出全部子包，包括 `packages/*` 下的业务模块以及 `third_party/pi-mono/packages/*` 与 `third_party/sandbox-runtime` 下的 vendored 代码——后者也被纳入同一 workspace，从而由 pnpm 的 `workspace:*` protocol 管理版本。
- `.npmrc` 配置 `registry=https://registry.npmjs.org/`（官方源，未配置私有 registry）与 `node-linker=hoisted`（扁平化 link）。所有 npm 依赖均通过 `pnpm-lock.yaml` 锁定，该文件在 git 中提交。
- `scripts/build.mjs` 等脚本在根级调用 `tsc`、`eslint`、vitest 等工作区命令，作为统一的构建入口。

### 跨包依赖解析
- workspace 内部包之间通过 `workspace:*` 引用（例如 `third_party/pi-mono/packages/agent/package.json` 中引用 `@earendil-works/pi-ai: workspace:*`），因此不需要真实发布即可本地联调。
- 公共协议类型（如 `packages/protocol`、`packages/shared`）在 `pnpm-workspace.yaml` 中声明，供 agent-core、local-runtime、tui 等多包消费。

### 依赖版本强制与覆盖
- 根 `package.json` 的 `pnpm.overrides` 用于统一解决冲突与对齐版本，覆盖的范围包括：
  - `react` / `react-dom` → `18.3.1`
  - `hono` → `4.13.5`
  - `minimatch>brace-expansion` → `5.0.9`
  - `ajv>fast-uri` → `3.1.6`
  - `express-rate-limit>ip-address` → `10.4.0`
  - `@modelcontextprotocol/sdk>@hono/node-server` → `2.0.12`
  - `vitest` / `@vitest/coverage-v8` / `vite` → 固定版本
- `pnpm.onlyBuiltDependencies` 声明仅允许 `better-sqlite3`、`esbuild`、`node-pty` 三个包执行 native 编译，其余原生依赖会被跳过（增强可复现性）。

### Patches 策略
- `patches/@google__genai@2.32.0.patch` 针对 `@google/genai` 2.32.0 的 cjs/mjs/web 产物做针对性修复，并通过根 `package.json` 的 `pnpm.patchedDependencies` 注册映射。patch 会随源码库一同提交并被 pnpm apply。

### Vendoring 与第三方代码
- `third_party/` 下存放上游供应商代码：
  - `third_party/pi-mono/`：pi mono repo 的 agent/ai/coding-agent/tui 子包；每个子包自持 `package.json`，但已加入 workspace，由 pnpm 管理其依赖树。
  - `third_party/sandbox-runtime/`：独立的 sandbox runtime 包，附带 `native-integrity.json`、`upstream.json` 记录上游来源。
- `packages/*/THIRD_PARTY_NOTICES.md` 与各包的 `package.json` 配合，用于输出第三方许可摘要。根还有 `third_party/pi-mono/.minimax-vendor.json` 与 `MINIMAX_CHANGES.md` 标注厂商修改痕迹。
- 根 `release/dependency-licenses.json`、`release/extraction.json` 由发布脚本导出，作为发行制品的一部分。

### Python 依赖（SDK）
- `packages/code-sdk-python/pyproject.toml` 使用 hatchling 构建器 + `uv.lock`，Python 依赖用 `typing_extensions>=4.7` 表示；dev dependencies 通过 `[dependency-groups].dev` 定义（pytest、pytest-asyncio、ruff、mypy）。`pyproject.toml` 中的 `requires-python = ">=3.10"` 约束了运行时范围。

### 依赖更新自动化
- `.github/dependabot.yml` 开启了两个 ecosystem：
  - `github-actions`（root 目录，每周，单 PR 限制 3）
  - `npm`（root 目录，每周，仅对 development 依赖触发 minor/patch 更新，组名为 `tooling-minor-patch`，PR 限制 3）

### TypeScript 引擎约束
- 根 `package.json` 的 `engines.node` 限定 Node 为 `>=22.19 <23 || >=24.2 <27`，与 CI 环境对齐。

## 关键文件
- 根 `package.json`：pnpm workspace root、overrides、onlyBuiltDependencies、patchedDependencies、顶层 devDependencies。
- `pnpm-workspace.yaml`：全部子包列表（含 vendored 代码）。
- `.npmrc`：npm registry + node-linker=hoisted。
- `.github/dependabot.yml`：dependabot 更新规则。
- `patches/@google__genai@2.32.0.patch`：对 @google/genai 的具体 patch。
- `third_party/pi-mono/packages/*/package.json`：vendored 子包的依赖声明（使用 `workspace:*`）。
- `third_party/pi-mono/.minimax-vendor.json` / `MINIMAX_CHANGES.md`：vendor 元数据与变更说明。
- `packages/code-sdk-python/pyproject.toml` / `uv.lock`：Python SDK 依赖与锁定。
- `release/dependency-licenses.json`：发布产物中的依赖许可清单。

## 约定与约束
- **pnpm workspace 是唯一 npm 依赖编排中心**：新增任意 npm 子包需同步列入 `pnpm-workspace.yaml`，以便 workspace 协议生效。
- **lockfile 必须提交**：`pnpm-lock.yaml` 随仓库提交，保证安装可复现。
- **原生依赖白名单**：只有 `pnpm.onlyBuiltDependencies` 列出的包会被编译；新增原生依赖应显式加入该列表而非放宽限制（来源于根 `package.json` 的 pnmp 配置）。
- **transitive 冲突通过 `pnpm.overrides` 收敛**：不鼓励在子包里写死具体大版本以外的细节版本，优先用 overrides 集中治理（根 `package.json` 中已有先例）。
- **vendored 代码纳入 workspace**：`third_party/*` 下的包需要维护自己的 `package.json` 并由 workspace 统一管理，禁止把依赖声明留在 vendored 代码之外。
- **第三方库行为变更走 patches 机制**：对受管依赖的修复应以 `patches/<name>@<version>.patch` + `pnpm.patchedDependencies` 的形式注册。
- **Dependabot 只自动升级开发依赖的 minor/patch**：生产依赖的升级需要人工 review 后手动进行；这是由 `.github/dependabot.yml` 中 `dependency-type: development` + `update-types: [minor, patch]` 限定的。