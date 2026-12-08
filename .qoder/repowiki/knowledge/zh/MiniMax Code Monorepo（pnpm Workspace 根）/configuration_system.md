## 体系概述

本仓库以 `packages/config`（`@mavis/config`）为核心，为整个 Mavis 产品族（CLI、TUI、本地运行时、Agent 宿主）提供统一的运行时配置加载与解析。所有模块通过该包的 TypeScrip 入口消费强类型配置视图，而不直接读写磁盘或环境变量。

## 核心组件与文件

- `packages/config/src/index.ts`：聚合导出全部领域配置子模块（advisor / ptc-default-config / browser-beta-flags / conversation-config / goal-config / model-availability / credential-reference / sandbox-config / skills-config / tui-config / telemetry-policy / source-provenance …），以及顶层 API `getConfig()`、`getProfile()`、`resolvePromptConfig()`、`resetConfig()`、`getDataDir()`、`getConfigPath()`、`setManagedPresetBaseUrlSyncEnabled()`、`betaResolutionContextFor()` 等。
- `packages/config/src/config.ts`：主解析入口。读取原始 YAML → 调用 `prepareConfigFileForRead()` → `resolveConfigFromRaw()` → 拼装 `Config` 视图并汇总 `configIssues`。同时承担迁移（如 `migrateLegacyByokProvidersOnDisk`）、默认值注入、Beta 能力判定、Provider 覆盖策略计算等。
- `packages/config/src/file-loader.ts`：对 `--config` / `--data-dir` 等显式路径使用的轻量封装 `loadConfigFromFile()`，错误码 `CONFIG_READ_FAILED | CONFIG_PARSE_FAILED | CONFIG_ROOT_INVALID | CONFIG_SECTION_INVALID`，并通过选项控制 invalid section 是 fallback 还是 reject。
- `packages/config/src/config-file-state.ts`：配置文件生命周期与“用户设置是否丢失”的判定。保存 `sha256`、`hadUserSettings`、`acknowledgedReset` 到 `CONFIG_STATE_FILE`；实现 `withWholeFileFallback()` —— 当整文件不可用（未读、YAML 非法、根非对象）时，把 `plugins.forbidden`/`onlyOfficial` 置回 fail-closed 默认，保证插件只允许官方。
- `packages/config/src/private-config-file.ts`：凭据段单独落盘的私钥文件，使用 `PRIVATE_CONFIG_FILE_MODE` 及原子写入 `writePrivateConfigFileSync()`，并对文件名做哈希化避免泄露真实 provider 名。
- `packages/config/src/data-dir.ts`：数据目录决策——`getPrimaryDataDirPath()` / `getLegacyDataDirPath()` / `migrateDefaultDataDir()` / `migrateProfileDataDir()`，以及 profile/worktree 分支逻辑（含 `NEW_DATA_DIR_BASENAME` 常量）。
- `packages/config/src/env-builder.ts`：按 `RUNTIME_ENV_PREFIX` 前缀从进程 env 构建运行时代入变量。
- `packages/config/src/provider-auth-mode.ts`、`byok-config.ts`：区分托管（managed）vs BYOK 认证模式、Minimax API 自定义 Provider 与模型路由（`MINIMAX_API_PROVIDER_ID` / `CUSTOM_PROVIDER_ID_PREFIX`）。*rules.md* 要求 Provider ID 必须以 `CUSTOM_PROVIDER_ID_` 开头。
- `packages/config/src/beta-resolution-context.ts`、`browser-beta-flags.ts`：Beta 功能开关（浏览器截图、read-v2 等）按 build tag (`isInternalBuild`)、region、profile 三路解析。
- `packages/config/src/comment-preserving-config-write.ts`：带注释保留的 YAML 重写器 `parseConfigText()` / `inspectConfigText()`，使重写不会破坏用户注释。
- `packages/config/src/config-section-parsers.ts`：通用 section 解析入口（`parsePluginsConfig`、`parseNotificationsConfig`、`parseStartupRecoveryFault`），集中校验 plugins 段结构。
- `packages/config/src/config-state-lock.ts`、`config-state-paths.ts`：状态文件的跨进程锁（`config-state-lock` + `LOCK_GUARD_FILE`）与持久化文件路径常量。
- `packages/config/src/credential-reference.ts`：凭证引用协议 —— `credentialEnvReferenceName()` / `probeProviderCredential()` / `resolveProviderCredential()`，配合 `ProviderCredentialProbe` 由宿主在读取阶段注入。**规则**：不允许直接把明文 API Key 放在 YAML；必须使用凭证引用机制。
- `packages/config/src/model-availability.ts`：模型可用性判断与路由选择 `resolveModelCallRoute()` / `resolveModelReplacement()`。

## 分层与约定

1. **文件格式**：用户主配置是 YAML（`config.yaml`），私钥段拆成独立私有文件（权限更严格）。
2. **加载链路**：
   - 常规流：`prepareConfigFileForRead(configPath)` → 若不存在则生成首次安装默认 YAML → 读取 → `resolveConfigFromRaw(raw, dataDir)` → 各 `parseXxxConfig` 分段校验 → 合并为 `Config` 视图。
   - 外部显式文件流：`file-loader.loadConfigFromFile(path, { invalidSections })`，抛结构化 `ConfigFileError`。
3. **优先级（从高到低）**：
   - 命令行参数 / 调用方传入的显式值
   - `config.yaml` 中当前 profile 对应的段
   - 每个领域的 `parseXxxConfig` 内联 `DEFAULT_X` 默认值
   - Beta / region / build-tag 产生的覆盖（`betaResolutionContextFor`）
   - 托管环境下发的 Preset 覆盖（`setManagedPresetBaseUrlSyncEnabled`）
4. **问题报告**：每段解析的失败统一收敛进 `Config.configIssues`（`kind` = `invalid_section` / `unreadable` / `invalid_root` / `invalid_yaml` / `missing` / `empty`），并由 `describeConfigIssue` / `reportConfigIssues` 展示给用户。消息经 `redactSecretText` 脱敏。
5. **敏感信息处理**：字段被拒绝时的报错里，仅对白名单 `SHOWN_VALUE_FIELDS`（`sandbox.filesystem.policy.mode`、`sandbox.network.policy.mode`、`sandbox.localAccess`）且匹配 `^[A-Za-z-]{1,40}$` 的值原样显示，其他被 `"…"` 遮蔽；整体再经 `redactSecretText` 匹配 `api_key=…`、`Bearer …`、`sk-…` 等模式去隐。
6. **默认值判定**：`holdsOnlyDefaults()` 比较 SHA-256 判断当前 YAML 是否等于应用生成的默认内容——这决定了“删除/清空 config.yaml 后是否需要通知用户丢失设置”。
7. **互斥与一致性约束**：`validateByOkAndApiKeysConflict`、`validateCredentialsConsistency`、`validateRunwayGuardSettings`、`validateToolResultCompactionSettings` 等在最终组装时进行段间交叉检查。
8. **写入与回写**：除只读流程外，所有修改通过 `comment-preserving-config-write.ts` 的写入函数完成，保持 YAML 注释、缩进风格不被破坏。
9. **跨层边界**：上层（TUI、local runtime）通过 `@mavis/shared/runtime-boundary-env` 注入 `RUNTIME_ENV_PREFIX` 下的 env 变量，config 侧再用 `env-builder` 读回。

## 强制/文档化的规则

- `rules.md` 规定：**Provider ID 必须以 `CUSTOM_PROVIDER_ID_` 前缀开头**，用于标识自定义 Provider，禁止与内置 Minimax Provider 冲突。
- `rules.md` 规定：**不得将明文 API Key 写入 YAML 配置，须使用 `credential-reference` 凭证引用机制**。
- `readConfigFileForRead` 的实现语义：YAML 非法、根非 Mapping、整文件不可读均为 `failClosed: true`，并通过 `withWholeFileFallback` 把 `plugins` 切到 `forbidden: []` / `onlyOfficial: true`，即插件加载始终 fail-closed。
- `config-file-state.ts` 规定：只有当已记录 `hadUserSettings: true` 或存在未确认的 `acknowledgedReset` 令牌时才报告“设置丢失”，否则视为全新安装。
- `file-loader.ts` 的 `invalidSections` 选项：显式指定 `reject` 时，任何 `invalid_section` issue 都会升级为 `ConfigFileError(CONFIG_SECTION_INVALID)`，而非 fallback。

## 适用性结论

该类别对本仓库高度适用：存在专门的 `packages/config` 子包承载完整的 YAML + env + 私钥三段式配置系统，包含解析、校验、默认值、问题报告、生命周期追踪、凭据引用、Beta 覆盖等全部关键子面，且上层多个包通过 workspace 协议消费其公开 API。