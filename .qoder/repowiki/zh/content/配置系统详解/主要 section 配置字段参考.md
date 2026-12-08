# 主要 section 配置字段参考

<cite>
**本文档引用的文件**
- [conversation-config.ts](file://packages/config/src/conversation-config.ts)
- [context-management-config.ts](file://packages/config/src/context-management-config.ts)
- [request-media-config.ts](file://packages/config/src/request-media-config.ts)
- [review-config.ts](file://packages/config/src/review-config.ts)
- [diagnostics-config.ts](file://packages/config/src/diagnostics-config.ts)
- [permission-config.ts](file://packages/config/src/permission-config.ts)
- [runaway-guard-config.ts](file://packages/config/src/runaway-guard-config.ts)
- [sandbox-config.ts](file://packages/config/src/sandbox-config.ts)
- [sandbox-settings.ts](file://packages/config/src/sandbox-settings.ts)
- [storage-retention-config.ts](file://packages/config/src/storage-retention-config.ts)
- [byok-config.ts](file://packages/config/src/byok-config.ts)
- [provider-auth-mode.ts](file://packages/config/src/provider-auth-mode.ts)
- [effective-ptc.ts](file://packages/config/src/effective-ptc.ts)
- [advisor-config.ts](file://packages/config/src/advisor-config.ts)
- [advisor-switch.ts](file://packages/config/src/advisor-switch.ts)
- [browser-config.ts](file://packages/config/src/browser-config.ts)
- [browser-beta-flags.ts](file://packages/config/src/browser-beta-flags.ts)
- [mcp-tool-search-config.ts](file://packages/config/src/mcp-tool-search-config.ts)
- [skill-evolve-config.ts](file://packages/config/src/skill-evolve-config.ts)
- [goal-config.ts](file://packages/config/src/goal-config.ts)
- [config.ts](file://packages/config/src/config.ts)
</cite>

## 目录

1. [文档用途与读取方式](#文档用途与读取方式)
2. [配置解析总览](#配置解析总览)
3. [对话与会话相关 section](#对话与会话相关-section)
4. [权限与安全相关 section](#权限与安全相关-section)
5. [模型与提供商相关 section](#模型与提供商相关-section)
6. [工具与工作区相关 section](#工具与工作区相关-section)
7. [UI 与 CLI 相关 section](#ui-与-cli-相关-section)
8. [能力与集成相关 section](#能力与集成相关-section)
9. [配置项与环境变量覆盖矩阵](#配置项与环境变量覆盖矩阵)
10. [安全、性能与故障排查建议](#安全性能与故障排查建议)

## 文档用途与读取方式

本手册聚焦 MiniMax Code `config.yaml` 中按业务域划分的配置 section，围绕可用字段、数据类型、默认行为、是否必填、取值范围以及如何消费到实际运行时来编写。每个 section 都来自 `packages/config/src` 下的独立解析器，因此字段定义、类型校验和回退策略集中在此处，而非散布在主 `Config` 接口里。

阅读时建议先关注本节右侧的“消费关系”说明：一个 section 通常不会直接暴露给 TUI 设置页，而是由 `local-runtime-v2`、`agent-core`、`tui`、`tool` 或某个 agent extension 通过解析器读出后使用。

| Section | 主解析模块 | 典型消费者 | 是否写入白名单 |
|---|---|---|---|
| `conversation`（轻量模式停止） | [conversation-config.ts](file://packages/config/src/conversation-config.ts) | `local-runtime-v2` 停止路径、TUI 根 Run 中止分支 | 否 |
| `contextManagement` | [context-management-config.ts](file://packages/config/src/context-management-config.ts) | `@mavis/context-manager` | 取决于 schema |
| `requestMedia` | [request-media-config.ts](file://packages/config/src/request-media-config.ts) | 会话媒体入站处理 | 取决于 schema |
| `review` | [review-config.ts](file://packages/config/src/review-config.ts) | 代码评审路由 | 取决于 schema |
| `diagnostics` | [diagnostics-config.ts](file://packages/config/src/diagnostics-config.ts) | verification-only side-message 与 Turn fault 注入 | 仅限 verification |
| `permission` | [permission-config.ts](file://packages/config/src/permission-config.ts) | permission plugin、本地 runtime permission host | 取决于 schema |
| `runawayGuard` | [runaway-guard-config.ts](file://packages/config/src/runaway-guard-config.ts) | runaway guard extension | 取决于 schema |
| `sandbox` / `sandbox-settings` | [sandbox-config.ts](file://packages/config/src/sandbox-config.ts)、[sandbox-settings.ts](file://packages/config/src/sandbox-settings.ts) | sandbox 执行层、沙箱渲染视图 | 取决于 schema |
| `storageRetention` | [storage-retention-config.ts](file://packages/config/src/storage-retention-config.ts) | local storage cleanup | 取决于 schema |
| `byok` | [byok-config.ts](file://packages/config/src/byok-config.ts) | custom provider、managed preset、MINIMAX model catalog | 取决于 schema |
| `provider.authMode` | [provider-auth-mode.ts](file://packages/config/src/provider-auth-mode.ts) | 提供方鉴权与 URL 信任判定 | 取决于 schema |
| `effectivePtc` | [effective-ptc.ts](file://packages/config/src/effective-ptc.ts) | new Session 的工具调用模式 | 取决于 schema |
| `advisor` / `advisorSwitch` | [advisor-config.ts](file://packages/config/src/advisor-config.ts)、[advisor-switch.ts](file://packages/config/src/advisor-switch.ts) | advisor 开关、全局 advisor API | 取决于 schema |
| `browser` | [browser-config.ts](file://packages/config/src/browser-config.ts) | Browser tools、local provider | 取决于 schema |
| `mcpToolSearch` | [mcp-tool-search-config.ts](file://packages/config/src/mcp-tool-search-config.ts) | MCP progressive tool search | 取决于 schema |
| `skillEvolve` | [skill-evolve-config.ts](file://packages/config/src/skill-evolve-config.ts) | skill 信号采集、扫描与夜间调度 | 取决于 schema |
| `goal` | [goal-config.ts](file://packages/config/src/goal-config.ts) | goal subagent / verifier 生命周期 | 取决于 schema |
| `tui`、`tui-status-line-write` | [tui-config.ts](file://packages/config/src/tui-config.ts)、[tui-status-line-write.ts](file://packages/config/src/tui-status-line-write.ts) | TUI 应用与状态栏写入流程 | 是 TUI 配置域 |

**Section sources**
- [conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)
- [context-management-config.ts:1-38](file://packages/config/src/context-management-config.ts#L1-L38)
- [request-media-config.ts:1-56](file://packages/config/src/request-media-config.ts#L1-L56)
- [review-config.ts:1-13](file://packages/config/src/review-config.ts#L1-L13)
- [diagnostics-config.ts:1-26](file://packages/config/src/diagnostics-config.ts#L1-L26)
- [permission-config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)
- [sandbox-config.ts:1-206](file://packages/config/src/sandbox-config.ts#L1-L206)
- [sandbox-settings.ts:1-25](file://packages/config/src/sandbox-settings.ts#L1-L25)
- [storage-retention-config.ts:1-36](file://packages/config/src/storage-retention-config.ts#L1-L36)
- [byok-config.ts:1-595](file://packages/config/src/byok-config.ts#L1-L595)
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [effective-ptc.ts:1-32](file://packages/config/src/effective-ptc.ts#L1-L32)
- [advisor-config.ts:1-129](file://packages/config/src/advisor-config.ts#L1-L129)
- [advisor-switch.ts:1-35](file://packages/config/src/advisor-switch.ts#L1-L35)
- [browser-config.ts:1-64](file://packages/config/src/browser-config.ts#L1-L64)
- [browser-beta-flags.ts:1-44](file://packages/config/src/browser-beta-flags.ts#L1-L44)
- [mcp-tool-search-config.ts:1-94](file://packages/config/src/mcp-tool-search-config.ts#L1-L94)
- [skill-evolve-config.ts:1-362](file://packages/config/src/skill-evolve-config.ts#L1-L362)
- [goal-config.ts:1-365](file://packages/config/src/goal-config.ts#L1-L365)

## 配置解析总览

配置解析采用“弱模式 + 明确类型校验”的统一思路：缺失 section、非 mapping、非法数组、缺少 key 或非预期类型都会回退到模块级 `DEFAULTS`，而不是让进程启动失败。只有少量入口会抛错，例如 `sandbox` 中不允许的 `filesystem.policy.mode`、`network.policy.mode` 与 `localAccess`，以及 `strictRecord` 发现的未知键。

多数解析器遵循如下结构：

```mermaid
flowchart TD
    Raw["原始 config.yaml 片段"] --> Shape{"是否为对象且非数组"}
    Shape -->|否| ReturnDefaults["返回 defaults 或未定义"]
    Shape -->|是| Extract["提取各字段"]
    Extract --> Validate["对布尔、数字、枚举做严格校验"]
    Validate --> Known{"已知 key 集合内？"}
    Known -->|否| WarnOrThrow{"由解析器决定"}
    Known -->|是| Merge["合并为稳定输出对象"]
    WarnOrThrow --> Merge
    Merge --> Output["解析结果供运行时消费"]
    ReturnDefaults --> Output
```

**Diagram sources**
- [context-management-config.ts:6-38](file://packages/config/src/context-management-config.ts#L6-L38)
- [permission-config.ts:59-98](file://packages/config/src/permission-config.ts#L59-L98)
- [sandbox-config.ts:61-146](file://packages/config/src/sandbox-config.ts#L61-L146)
- [mcp-tool-search-config.ts:56-94](file://packages/config/src/mcp-tool-search-config.ts#L56-L94)

这种设计的直接影响有三点：

1. **用户输入容错优先**：`goal`、`mcpToolSearch`、`contextManagement` 等解析器只把真正能确定意义的值写进结果，其余保持 undefined，再交由上层路由逻辑推导。
2. **可观测性优先**：很多解析器返回额外元信息，例如 `conversation.stop` 的 `policySource`、`ignoredKeys`、`failure`；`goal` 返回 `warnings`；`provider.authMode` 返回 `source` 与 `warnings`。
3. **环境变量可作为第二优先级**：`browser.compactInspect`、MCP tool search、部分 beta 开关都允许 `ARCHON_*` 或同族变量覆盖 YAML，并且“未识别的环境值不改变 YAML 选择”。

**Section sources**
- [context-management-config.ts:6-38](file://packages/config/src/context-management-config.ts#L6-L38)
- [permission-config.ts:59-98](file://packages/config/src/permission-config.ts#L59-L98)
- [sandbox-config.ts:61-146](file://packages/config/src/sandbox-config.ts#L61-L146)
- [mcp-tool-search-config.ts:1-94](file://packages/config/src/mcp-tool-search-config.ts#L1-L94)
- [goal-config.ts:1-365](file://packages/config/src/goal-config.ts#L1-L365)

## 对话与会话相关 section

### conversation：轻量模式停止语义

`conversation` section 在本仓库中被刻意移出通用 `Config` 对象，也不写入 GET `/config` 的白名单。这样设计的原因是轻量模式下的 stop 控制不是产品 GUI 功能；它需要在每次停止请求时重新读取，以避免进程内缓存导致的手动编辑或另一个客户端改写不被发现。

| 字段 | 类型 | 是否必填 | 默认值 | 取值说明 |
|---|---|---|---|---|
| `stopSubAgent` | `boolean` | 否 | `true` | 停止主对话时也停止它创建的后台子 agent 及会话树 |
| `stopAsyncBash` | `boolean` | 否 | `true` | 停止主对话时也停止它自己启用的后台 bash |
| 其他任意 key | 任意 | — | 忽略 | 非 boolean 或不在白名单中的 key 被保留在 `ignoredKeys` 上 |

该解析结果类型为 `ConversationStopConfigRead`，其中：

| 输出字段 | 含义 |
|---|---|
| `stopSubAgent` | 最终采用的停止策略 |
| `stopAsyncBash` | 最终采用的停止策略 |
| `policySource` | 每个 key 来自 `explicit`、`default` 还是 `read_failed` |
| `ignoredKeys` | YAML 中存在但不是 boolean 的 key |
| `failure.reason` | `path_error`、`read_error`、`yaml_error`、`not_a_mapping` |
| `failure.errorCode` | 系统错误码，例如 `EACCES` |
| `failure.line` | YAML 语法错误行号 |
| `configPath` | 实际读到的配置文件路径 |

```mermaid
flowchart TD
    Start["readConversationStopConfig()"] --> Path["解析配置文件路径"]
    Path --> PathOk{"路径可用？"}
    PathOk -->|否| PathError["返回 read_failed path_error"]
    PathOk -->|是| ReadFile["fs.readFileSync(configPath)"]
    ReadFile --> FileOk{"文件可读？"}
    FileOk -->|否| ReadErr["返回 read_failed，携带 errno code"]
    FileOk -->|是| ParseYaml["js-yaml.load"]
    ParseYaml --> YamlOk{"解析成功？"}
    YamlOk -->|否| YamlErr["返回 yaml_error，携带 line"]
    YamlOk -->|是| IsMapping{"是普通映射？"}
    IsMapping -->|否| NotMap["返回 not_a_mapping"]
    IsMapping -->|是| ParseBoolean["只接受 stopSubAgent / stopAsyncBash 的 boolean"]
    ParseBoolean --> Result["合并默认值与 policySource"]
    ReadErr --> Result
    YamlErr --> Result
    NotMap --> Result
    PathError --> Result
```

**Diagram sources**
- [conversation-config.ts:112-195](file://packages/config/src/conversation-config.ts#L112-L195)

典型 YAML 片段形式如下：

```yaml
conversation:
  stopSubAgent: true
  stopAsyncBash: false
```

设置后行为影响：

- `stopSubAgent = false`：停止主对话不会中断其创建的后台任务，这些任务完成时可能唤醒原对话。
- `stopAsyncBash = false`：主对话停止后仍在运行的 bash 会话继续执行。
- 由于每次停止调用都会重读文件，切换后无需重启进程即可生效。
- 若配置文件权限不可读、为空或语法错误，解析器不会抛出进程级异常，而是返回默认策略并携带诊断字段。

**Section sources**
- [conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)

### contextManagement：上下文管理

`contextManagement` section 用于控制进入 LLM 上下文的截图数量、系统提示词相关模型排除以及压缩触发点。

| 字段 | 类型 | 是否必填 | 默认来源 | 取值范围 |
|---|---|---|---|---|
| `disableSystemReminderModels` | `string[]` | 否 | 上游 `defaults.disableSystemReminderModels` | 必须是非空字符串组成的数组 |
| `cuMaxScreenshotsInContext` | `number` | 否 | 上游 `defaults.cuMaxScreenshotsInContext` | ≥ 0 的有限数，解析器执行 `Math.floor` |
| `compactionTriggerAt` | `number` | 否 | 仅在提供时写入 | 解析器不校验比值语义，仅保存数值 |

注意 `compactionTriggerAt` 没有在本文件中做语义约束。注释指出比率与 token 计数的合法性判断放在 `@mavis/context-manager` 的 trigger 处，这里只做数值保留以便运行时发出警告。这是典型的“解析层负责类型，触发层负责语义”的分层约定。

```mermaid
flowchart TD
    Raw["raw.contextManagement"] --> NullCheck{"是对象且非数组？"}
    NullCheck -->|否| Defaults["返回 defaults.disableSystemReminderModels 与 cuMaxScreenshotsInContext"]
    NullCheck -->|是| Extract["取出 disableSystemReminderModels 与 cuMaxScreenshotsInContext"]
    Extract --> ModelsArray{"disableSystemReminderModels 是全量 string 数组？"}
    ModelsArray -->|否| UseDefaults["使用 upstream defaults 的副本"]
    ModelsArray -->|是| KeepList["使用用户提供的模型名列表"]
    Extract --> CuValue{"cuMaxScreenshotsInContext 是有限非负数？"}
    CuValue -->|否| UseCuDefault["使用默认截图上限"]
    CuValue -->|是| Floor["floor 后作为最终上限"]
    Extract --> Compaction{"compactionTriggerAt 存在且为 number？"}
    Compaction -->|是| Save["放入结果"]
    Compaction -->|否| Skip["省略该 key"]
    UseDefaults --> Merge["合并为 ContextManagementConfig"]
    KeepList --> Merge
    UseCuDefault --> Merge
    Floor --> Merge
    Save --> Merge
    Skip --> Merge
    Defaults --> Merge
```

**Diagram sources**
- [context-management-config.ts:6-38](file://packages/config/src/context-management-config.ts#L6-L38)

典型 YAML 片段形式如下：

```yaml
contextManagement:
  disableSystemReminderModels:
    - "example-model-a"
  cuMaxScreenshotsInContext: 3
  compactionTriggerAt: 15000
```

设置后行为影响：

- `cuMaxScreenshotsInContext` 越大，单条消息携带的历史截图越多，token 用量和上下文窗口压力上升。
- `disableSystemReminderModels` 应使用模型标识；不满足类型检查时会静默回到 upstream 默认，容易掩盖拼写错误。
- `compactionTriggerAt` 是调试/调优字段，生产配置应配合 context-manager 的日志共同观察。

**Section sources**
- [context-management-config.ts:1-38](file://packages/config/src/context-management-config.ts#L1-L38)

### requestMedia：请求媒体

`requestMedia` 是对所有进入对话的图片做统一限制与失败恢复的配置。

| 字段 | 类型 | 是否必填 | 默认值 | 取值范围与限制 |
|---|---|---|---|---|
| `recoveryDivisor` | `number` | 否 | `2` | 必须大于 1；用于缩小图片后重试 |
| `image.max_width` | `number` | 否 | `2000` | 正整数像素，等比缩放 |
| `image.max_height` | `number` | 否 | `2000` | 正整数像素，等比缩放 |
| `image.max_base64_bytes` | `number` | 否 | `4.5 × 1024 × 1024` | 正整数，且不大于 `5 × 1024 × 1024` |

解析器的一个重要约束是：即使用户把 `max_base64_bytes` 设为超过底层已知的 `MAX_IMAGE_BASE64_BYTES`，也会被压制到该最大值。这表示 `requestMedia.image.max_base64_bytes` 只是用户可见限制的上限，不是“可以无限传大图”的放行开关。

典型 YAML 片段形式如下：

```yaml
requestMedia:
  recoveryDivisor: 2
  image:
    max_width: 2000
    max_height: 2000
    max_base64_bytes: 4600000
```

设置后行为影响：

- 当 provider 因图片体积拒绝请求时，会按 `recoveryDivisor` 进一步缩小图片并重试。
- `recoveryDivisor` 过小会产生多次重复请求；过大则可能直接放弃有效图片。
- `max_width` 或 `max_height` 为非正数时会回退默认，不会产生零尺寸图像。
- 调整该 section 主要影响的是**入站图片的内存占用、编码时间与网络载荷**。

**Section sources**
- [request-media-config.ts:1-56](file://packages/config/src/request-media-config.ts#L1-L56)

### review：代码评审

`review` section 目前只暴露评审模式及其选择来源。

| 字段 | 类型 | 是否必填 | 默认来源 | 合法取值 |
|---|---|---|---|---|
| `mode` | `string` | 否 | 上游 `ReviewConfig.mode` | `inline` 或 `subagent` |
| 输出中的 `modeSource` | `string` | — | 由解析器填充 | `explicit` 或 `default` |

注意：当 `mode` 既不是 `inline` 也不是 `subagent` 时，解析器仍然会在输出中保留 `modeSource: 'default'`，这是一种有意的设计——上层可以看到“用户没有明确选择”，而不只是得到一个模糊值。

典型 YAML 片段形式如下：

```yaml
review:
  mode: inline
```

设置后行为影响：

- `inline`：评审结果以内联形式插入响应流。
- `subagent`：评审委派给子 agent 执行。
- 其他值会被视为用户配置无效，回退到默认评审路由。

**Section sources**
- [review-config.ts:1-13](file://packages/config/src/review-config.ts#L1-L13)

### diagnostics：验证专用诊断

`diagnostics` section 不是产品开发功能，而是 verification 实例使用的运行期注入开关。

| 字段 | 类型 | 是否必填 | 默认 | 取值约束 |
|---|---|---|---|---|
| `steerFaultFile` | `string` | 否 | 无 | 必须是绝对路径 |
| `turnFaultFile` | `string` | 否 | 无 | 必须是绝对路径 |

任何非映射、数组、非字符串或相对路径都会被整段忽略。也就是说，配置中出现这两个字段的相对路径不会启用诊断，也不会抛出显式错误。

典型 YAML 片段形式如下：

```yaml
diagnostics:
  steerFaultFile: "/absolute/path/to/steer-fault.json"
  turnFaultFile: "/absolute/path/to/turn-fault.json"
```

设置后行为影响：

- `steerFaultFile`：侧边 message steer delivery 时读取一次，用测试规则替换 race outcome。
- `turnFaultFile`：Turn 开始前读取，在任何历史写入前注入故障。
- 该 section 不适合在产品环境中使用，因为它会改变正常运行时序的行为。
- 如果路径不合法，解析器不会报错，也不会启用相应能力，排查时应查看完整的 `config.yaml` 是否包含绝对路径。

**Section sources**
- [diagnostics-config.ts:1-26](file://packages/config/src/diagnostics-config.ts#L1-L26)

## 权限与安全相关 section

### permission：权限规则

`permission` section 控制 permission classifier 的决策者、磁盘格式、自动模式超时、是否需要用户确认以及对删除操作的行为。

| 字段 | 类型 | 是否必填 | 默认值 | 取值范围与影响 |
|---|---|---|---|---|
| `policyOwner` | `string` | 否 | `core` | `core` 或 `engine` |
| `storageWriteVersion` | `number` | 否 | `2` | 只接受 `1` 或 `2` |
| `classifierTimeoutMs` | `number` | 否 | `60000` | ≥ 5000，否则静默回落；向下取整 |
| `userConfirmationEnabled` | `boolean` | 否 | `true` | 控制是否可能产生 ASK 确认 |
| `nativeDelete` | `boolean` | 否 | `false` | 为 `true` 时使用 shell 原生删除 |

`policyOwner` 的非合法值会被解析成 `'engine'`，这一点与其他“回退到默认”的字段不同，属于有意的回退路径保护。`classifierTimeoutMs` 是唯一需要特别强调的数值下限：低于 5000 毫秒的值不会使分类器更快，而是直接改用 60 秒默认值。

典型 YAML 片段形式如下：

```yaml
permission:
  policyOwner: core
  storageWriteVersion: 2
  classifierTimeoutMs: 60000
  userConfirmationEnabled: true
  nativeDelete: false
```

`policyOwner` 与 `classifierTimeoutMs` 的共同语义是：三者组合要维持“plugin fetch > daemon outer race ≥ daemon LLM SDK”的超时不变式。这意味着把 `classifierTimeoutMs` 改成极小值不仅无法加速插件权限抓取，还可能让外部 race 与内部 LLM SDK 超时比例失控。

```mermaid
stateDiagram-v2
    [*] --> Unset
    Unset --> Core : "policyOwner = core"
    Unset --> Engine : "policyOwner = engine"
    Unset --> Engine : "policyOwner 为其他字符串"
    Core --> StorageV2 : "storageWriteVersion = 2"
    Engine --> StorageV1 : "storageWriteVersion = 1"
    StorageV1 --> StorageV2 : "new or explicit modified files follow write version"
```

**Diagram sources**
- [permission-config.ts:15-47](file://packages/config/src/permission-config.ts#L15-L47)
- [permission-config.ts:59-98](file://packages/config/src/permission-config.ts#L59-L98)

设置后行为影响：

| 字段 | 安全影响 | 性能影响 |
|---|---|---|
| `policyOwner` | 决定最终确定性策略归属 | 影响权限判定数据加载位置 |
| `storageWriteVersion` | 影响新写入或显式修改过的权限文件格式 | 旧 reader 仍可读取 v1 与 v2 |
| `classifierTimeoutMs` | 过低会导致权限判定快速回退 | 过高会增加自动模式下的等待时间 |
| `userConfirmationEnabled` | 关闭后可避免无头环境永远等待用户确认 | 可降低确认交互延迟 |
| `nativeDelete` | 关闭 recoverable deletion 保证，直接交给 shell 删除 | 删除速度更接近系统原生速度 |

**Section sources**
- [permission-config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)

### runawayGuard：超时与输出限额保护

`runawayGuard` section 是一个精简的运行时策略；extension 自身不会直接读取文件或 Apollo，因此它的配置入口主要是 `enabled`，并且支持本地与远端配置的优先级合并。

| 字段 | 类型 | 是否必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `enabled` | `boolean` | 否 | `true` | 远端不存在时不回退为 `true`；本地不存在时也不强制开启 |

解析顺序是：**远端 override → 本地 override → 默认 `true`**。但远端字段本身若非对象或缺失，会解析成 `{}`，即“不提供 override”，这避免了远端损坏导致 runaway guard 被意外打开或关闭。

典型 YAML 片段形式如下：

```yaml
runawayGuard:
  enabled: true
```

典型远端覆盖形式如下：

```json
{
  "enabled": false
}
```

设置后行为影响：

- 关闭后会削弱输出限额、超时等逃逸保护，仅应在隔离环境或受控调试中使用。
- 因为最终值可能来自远端，排查时不应只看 `config.yaml`。

**Section sources**
- [runaway-guard-config.ts:1-22](file://packages/config/src/runaway-guard-config.ts#L1-L22)

### sandbox 与 sandbox-settings：沙箱执行

`sandbox` 是最严格的 section 之一，它在解析阶段允许严格拒绝非法键与非法值，同时把历史兼容行为显式化为常量集。

| 字段 | 类型 | 是否必填 | 默认值 | 取值范围 |
|---|---|---|---|---|
| `enabled` | `boolean` | 否 | 由 `getDefaultSandboxSettings(platform)` 返回 | 仅接受布尔值 |
| `filesystem.policy.mode` | `string` | 否 | 由 setting snapshot 得到 | `read_only`、`workspace_write`、`delete_guard`、`full_access` |
| `filesystem.denyRead` | `string[]` | 否 | `[]` | 字符串数组 |
| `filesystem.denyWrite` | `string[]` | 否 | `[]` | 字符串数组 |
| `network.policy.mode` | `string` | 否 | `allow_all` | `deny`、`allow_all` |
| `network.deniedDomains` | `string[]` | 否 | `[]` | 域名白名单，详见下文 |
| `localAccess` | `string` | 否 | `open` | `open`、`restricted` |

`localAccess` 与 `filesystem.policy.mode`、`network.policy.mode` 之外的任意值都会立即抛出错误。这说明 `sandbox` 的“失败快于静默降级”原则适用于它的主边界。

`normalizeSandboxSettings` 还有一个重要语义：**`enabled = false` 或 `filesystemMode = full_access` 都会被归一化为“不使用沙箱”**。因此 `enabled: true` 而文件系统为全访问时，沙箱仍不生效。

`network` 当前只支持读取历史字段；无论配置如何，最终都被归一化为 `policy: allow_all` 且 `deniedDomains: []`。桌面 Sandbox 不再主动限制网络。这是一个“向后兼容只读”的区域，不是未来网络黑名单的实现位置。

典型 YAML 片段形式如下：

```yaml
sandbox:
  enabled: true
  filesystem:
    policy:
      mode: delete_guard
    denyRead:
      - ".gitconfig"
    denyWrite:
      - "/etc/passwd"
  network:
    policy:
      mode: deny
  localAccess: restricted
```

`deniedDomains` 允许以下模式：

| 模式示例 | 是否合法 | 说明 |
|---|---|---|
| `*` | 是 | 匹配全部主机 |
| `localhost` | 是 | 单独允许的 localhost 写法 |
| `*.minimax.io` | 是 | `*.` 前缀要求至少两段有效域名 |
| `api.minimax.cn` | 是 | 普通带点号的域名 |
| `*:8080` | 否 | 不带方括号的 IPv4+端口 |
| `[::1]:443` | 是 | IPv6 必须用方括号包裹 |
| `a*b.example.com` | 否 | 中间通配符不被支持 |
| `http://host` | 否 | 不能含协议符 |

```mermaid
flowchart TD
    Config["sandbox 完整配置"] --> ParseRoot["校验 enabled / filesystem / network / localAccess"]
    ParseRoot --> FsPolicy{"filesystem.policy.mode 是否在允许集合？"}
    FsPolicy -->|否| ThrowFs["抛出 Invalid sandbox.filesystem.policy.mode"]
    FsPolicy -->|是| NetPolicy{"network.policy.mode 是否在允许集合？"}
    NetPolicy -->|否| ThrowNet["抛出 Invalid sandbox.network.policy.mode"]
    NetPolicy -->|是| DenyPatterns{"deniedDomains 每项是否符合域名规范？"}
    DenyPatterns -->|否| ThrowDomain["抛出 Invalid sandbox.network.deniedDomains entry"]
    DenyPatterns -->|是| Normalize["normalizeSandboxSettings"]
    Normalize --> Normalized{"enabled 且 filesystemMode 不是 full_access？"}
    Normalized -->|是| Active["启用沙箱"]
    Normalized -->|否| Inactive["禁用沙箱"]
    ThrowFs --> End(["解析终止"])
    ThrowNet --> End
    ThrowDomain --> End
    Active --> End
    Inactive --> End
```

**Diagram sources**
- [sandbox-config.ts:61-206](file://packages/config/src/sandbox-config.ts#L61-L206)
- [sandbox-settings.ts:1-25](file://packages/config/src/sandbox-settings.ts#L1-L25)

设置后行为影响：

| 选项 | 安全风险 | 性能与可用性影响 |
|---|---|---|
| `read_only` | 最高 | 工作区写操作可能被阻断，需评估 build 与工具链 |
| `workspace_write` | 中等 | 允许工作区内部修改 |
| `delete_guard` | 较高 | 启用删除保护并由宿主拒绝不支持平台上的受限模式 |
| `full_access` | 最低 | 等效关闭沙箱 |
| `denyRead` / `denyWrite` | 精细路径保护 | 多匹配规则可能带来额外扫描成本 |
| `deniedDomains` | 仅保留向后兼容读取 | 已被归一化清空，不能作为生产网络防火墙 |

**Section sources**
- [sandbox-config.ts:1-206](file://packages/config/src/sandbox-config.ts#L1-L206)
- [sandbox-settings.ts:1-25](file://packages/config/src/sandbox-settings.ts#L1-L25)

### storageRetention：存储清理与生命周期

`storageRetention` section 控制本地运行态开始后的历史数据清理窗口。

| 字段 | 类型 | 是否必填 | 默认行为 | 单位 |
|---|---|---|---|---|
| `logsDays` | `number` | 否 | 不存在时不改变内置默认；非数字保留 NaN | 天 |
| `turnDiffsDays` | `number` | 否 | 同上 | 天 |
| `backgroundTasksDays` | `number` | 否 | 同上 | 天 |
| `historyMutationReceiptsHours` | `number` | 否 | 同上 | 小时 |
| `legacyHistoryDays` | `number` | 否 | 同上 | 天 |

关键语义是：**缺失 key 使用内置默认，但“present + 非 number”会变为 `NaN`，runtime 跳过对应清理**，而不是回退到某个安全默认。这意味着写成 `"30"` 这类 YAML 字符串不会影响清理；写成真实数字才影响清理。

此外，整个 `storageRetention` 如果是非映射值或数组，则整段被视为 malformed，随后该 section 中每一个清理项都以 `NaN` 传入，相当于**不做该轮清理**。

典型 YAML 片段形式如下：

```yaml
storageRetention:
  logsDays: 30
  turnDiffsDays: 14
  backgroundTasksDays: 7
  historyMutationReceiptsHours: 168
  legacyHistoryDays: 90
```

设置后行为影响：

- 天数越小，磁盘回收越快，但可回溯的历史越少。
- `historyMutationReceiptsHours` 以小时为单位，与其余天的单位不一致，容易被误认为相同含义。
- 若设置为 0，应按实际 cleanup 实现确认：许多实现会把 0 视为“立即失效”的边界。
- 清理失败不会被这个解析器捕获，应结合 storage cleanup 日志进行验证。

**Section sources**
- [storage-retention-config.ts:1-36](file://packages/config/src/storage-retention-config.ts#L1-L36)

## 模型与提供商相关 section

### byok：自定义 OpenAI 与 Anthropic 后端

`byok-config.ts` 除了处理 `custom_provider`，还维护 MiniMax API、模型上下文窗口限制、managed provider 迁移、thinking effort 归一化与 required provider override 依赖。

| 概念 | 类型 | 默认行为 | 说明 |
|---|---|---|---|
| `apiKey` | `string` | 可选 | `parseMinimaxApiConfig` 只在它是字符串时保留 |
| `baseURL` | `string` | 可选 | 同样要求字符串类型 |
| `modelContextLimits` | `Record<string, number>` | 可选 | key 非空、值是安全整数且大于 0 |
| `models` | object map | 由 catalog 或 provider 提供 | 只启用 `enabled !== false` 的模型 |
| `catalogModels` | object map | 优先于 `models` | 用于 managed-only 的用户 context 限制 |
| `minimax_api.modelContextLimits` | object map | 可选 | 仅覆盖 shared catalog 上下文选择 |

`modelContextLimits` 的一个重要规则是：用户选择的 context limit 必须位于模型自身的 `contextWindowOptions` 中，否则会被忽略。这样可以防止用户把 `limit.context` 指向模型不存在的窗口。

`MINIMAX_MODELS` 中的模型按 `enabled !== false` 过滤后，再由 `applyManagedMinimaxContextLimits` 套上一层 managed-only 的 context 限制。这意味着 BYOK 用户的自定义 selection 不会破坏官方 catalog 的结构。

```mermaid
sequenceDiagram
    participant User as "用户 config"
    participant Byok as "byok-config.ts"
    participant Catalog as "MINIMAX_MODELS"
    participant Provider as "ModelsConfig"
    participant View as "最小配置视图"

    User->>Byok: "parseCustomProvidersConfig"
    Byok->>Catalog: "读取共享 catalog"
    Byok->>Provider: "applyManagedMinimaxContextLimits"
    Provider-->>Byok: "catalogModels + models"
    Byok->>Byok: "normalizeLegacyThinkingEfforts"
    Byok->>View: "暴露最小必要字段"
```

**Diagram sources**
- [byok-config.ts:20-160](file://packages/config/src/byok-config.ts#L20-L160)
- [byok-config.ts:161-230](file://packages/config/src/byok-config.ts#L161-L230)

thinking effort 的历史迁移也是一个容易踩坑的点。旧的 `thinking.effort`、`thinking.defaultEffort` 会被收集并去重排序，最后生成新的 `thinking.effortOptions`；只有在 `effort` 或 `defaultEffort` 之间存在有效选择时才添加 thinking 结构。这使得同一 provider 下多个模型的 thinking 配置可以被归一化处理，而不会因为遗留字段污染后续视图。

典型 YAML 片段形式如下：

```yaml
provider:
  custom_provider_example:
    baseUrl: "https://custom.openai.example/v1"
    apiKey: "${VAULT:CUSTOM_OPENAI_API_KEY}"
    models:
      gpt-4o:
        thinking:
          defaultEffort: "medium"
```

设置后行为影响：

| 字段 | 安全影响 | 性能影响 |
|---|---|---|
| `apiKey` | 应走凭据引用，不要硬编码明文 | 无直接推理性能影响 |
| `baseURL` | 托管 baseURL 会被 `isManagedProviderBaseUrl` 检测；含 username/password 的 URL 不算托管 | 决定调用路由 |
| `modelContextLimits` | 仅允许模型支持的窗口 | 超出窗口可能导致请求被拒 |
| `thinking.effortOptions` | 由 `sortThinkingEffortOptions` 排序 | effort 越高往往越慢 |
| legacy `effort` / `defaultEffort` | 迁移后仅保留标准化字段 | 一次启动期转换 |

**Section sources**
- [byok-config.ts:1-595](file://packages/config/src/byok-config.ts#L1-L595)

### provider-auth-mode：授权模式切换

`provider-auth-mode` 负责从 `authMode`、`baseURL` 与构建上下文推断最终的鉴权方式，并把推断来源记录下来。

| 字段 | 类型 | 是否必填 | 默认 | 说明 |
|---|---|---|---|---|
| `authMode` | `string` | 否 | 由 baseURL 或 api-key 推断 | 合法值为 `managed-login`、`api-key`、`oauth` |
| `baseURL` | `string` | 否 | 空 | 去除首尾空白后参与托管判定 |
| `allowManagedBaseURLOverride` | `boolean` | 否 | `false` | 仅抑制 trusted-host 警告，不改变“未托管”标记 |

解析结果是 `ResolvedProviderAuthMode`，包含：

| 输出字段 | 含义 |
|---|---|
| `authMode` | 最终鉴权模式 |
| `source` | `explicit`、`inferred-managed-base-url`、`default-api-key` |
| `managedBaseURL` | baseURL 是否命中托管 origin |
| `warnings` | 包含未知 `authMode`、未托管托管登录、建议显式声明等信息 |

托管域名集合包括 `agent.minimax.io`、`agent.minimax.cn` 与历史 China origin `agent.minimaxi.com`。若 `authMode=managed-login` 但 baseURL 不是受管主机，且未允许 override，则会返回一条警告。

典型 YAML 片段形式如下：

```yaml
provider:
  minimax:
    baseUrl: "https://agent.minimax.io/v1"
    authMode: managed-login
```

典型远端覆盖形式如下：

```json
{
  "authMode": "api-key",
  "baseURL": "https://selfhosted.provider.example/v1"
}
```

典型命令行构造形式如下：

```text
resolveProviderAuthMode({ authMode, baseURL, allowManagedBaseURLOverride })
```

```mermaid
flowchart TD
    Input["ResolveProviderAuthModeInput"] --> Trim["trim baseURL"]
    Trim --> Managed{"baseURL 是否命中托管 origin？"}
    Managed -->|是| Mark["managedBaseURL = true"]
    Managed -->|否| CheckExplicit{"authMode 是否为三选一？"}
    Managed -->|是| CheckExplicit
    CheckExplicit -->|是| ExplicitReturn["source = explicit"]
    CheckExplicit -->|否| Warning["记录 Unknown authMode"]
    Warning --> Inferred{"是否托管 baseURL？"}
    ExplicitReturn --> ReturnFinal["返回 ResolvedProviderAuthMode"]
    Inferred -->|是| InferredReturn["source = inferred-managed-base-url"]
    Inferred -->|否| DefaultReturn["source = default-api-key"]
```

**Diagram sources**
- [provider-auth-mode.ts:19-105](file://packages/config/src/provider-auth-mode.ts#L19-L105)

设置后行为影响：

| 场景 | 行为 |
|---|---|
| `managed-login` + 托管 baseURL | 显式托管鉴权 |
| `managed-login` + 非托管 baseURL | 返回警告，但仍使用该 authMode |
| 未指定 `authMode` + 托管 baseURL | 隐式推断为 `managed-login` |
| 未指定 `authMode` + 非托管 baseURL | 回退为 `api-key` |
| `authMode` 是未知字符串 | 记录警告并按兼容性逻辑处理 |
| baseURL 含用户名或密码 | 不算托管，因为凭证会改变信任目标 |

**Section sources**
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)

### effectivePtc：计划到代码转换生效条件

`effectivePtc` 不是普通的 bool 开关，而是一个基于构建默认、配置值与 `beta.ptc` 的组合结果。

| 输入 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `beta.ptc` | `boolean` | 由 `resolveBetaFeature('ptc')` 得到 | 构建默认，除非被显式设定 |
| `explicitPtc` | `boolean` | 可由 `undefined` 表示“用户未选择” | 由 TUI `--ptc` 等运行时重写 |
| `productionParity` | `boolean` | 生产构建沿用生产默认 | 源中标注为 `build` |

核心算法是：

```mermaid
flowchart TD
    BuildDefault["resolveBetaFeature('ptc')"] --> Compare{"configured === buildDefault？"}
    Compare -->|是| UndefinedExplicit["explicit = undefined"]
    Compare -->|否| KeepConfig["explicit = configured"]
    UndefinedExplicit --> Mode["resolvePtcToolCallMode"]
    KeepConfig --> Mode
    Mode --> ToolMode["返回 ptc 工具调用模式"]
```

**Diagram sources**
- [effective-ptc.ts:15-32](file://packages/config/src/effective-ptc.ts#L15-L32)

这段实现的含义是：只有当用户在配置中写的值和构建默认不一致时，才会被视为“用户真的做了选择”。如果两者相等，就把它当作“用户没有特意选择”。这让 TUI `--ptc`、Apollo 落库值与裸进程读之间保持一致，不会把“恰好等于默认值”误判为用户偏好。

典型 YAML 片段形式如下：

```yaml
beta:
  ptc: true
```

典型调用形式如下：

```text
resolveEffectivePtc({ beta, explicitPtc, productionParity })
```

设置后行为影响：

- 关闭 PTC 会降低 plan-to-code 的工作能力，但可能减少不必要的模型调用。
- 显式 `--ptc` 可在同一进程的不同调用间覆盖静态配置，而不会污染持久化文件。
- 因为新 Session、post-compaction refresh、`/config` 与进程内读取共用该解析函数，它们不会产出不一致的 PTC 视图。

**Section sources**
- [effective-ptc.ts:1-32](file://packages/config/src/effective-ptc.ts#L1-L32)

### advisor 与 advisor-switch：顾问调用开关

Advisor 的开关分两层：`advisor-switch` 负责“这个构建是否发布 advisor 能力”，`advisor-config` 负责“用户是否选择了 advisor、默认 advisor 是什么”。

| 输入 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `beta.advisor` | `boolean` | `resolveBetaFeature('advisor')` | 每通道默认打开；显式 `false` 关闭 |
| `advisor.enabled` | `boolean` | 由 catalog 推导 | 用户显式选择时优先 |
| `defaultAdvisor.enabled` | `boolean` | 必填 | 用于 advisor API 默认值 |
| `defaultAdvisor.model` | `string` | 可选 | `providerId/modelId` 格式 |
| `defaultAdvisor.thinking.effort` | `string` | 可选 | 非空 trimmed string |
| `defaultAdvisor.contextWindow` | `number` | 可选 | 正 i32 范围内的安全整数 |
| `provider.*.models[].advisorRecommended` | `boolean` | 可选 | 官方 catalog 中驱动默认值 |

`resolveAdvisorDefaultEnabled` 的关键判断是：只要用户有任何 own provider（不包括 `MANAGED_MINIMAX_PROVIDER_ID` 与 `MINIMAX_API_PROVIDER_ID`），且该 provider 在当前 preset 下可列出路由模型，或者官方 catalog 中有 `advisorRecommended === true` 的模型，就认为默认的 advisor 可用。

`withEffectiveAdvisor` 会把计算结果回填到配置快照的 `advisor.enabled`，确保 TUI settings 页面与运行时的读取结果一致，而不是各自重新推导。

典型 YAML 片段形式如下：

```yaml
advisor:
  enabled: true
defaultAdvisor:
  enabled: true
  model: "minimax-m2"
  thinking:
    effort: "medium"
```

典型查询形式如下：

```text
resolveAdvisorSwitch(config)
isAdvisorReleasedInConfig(config)
resolveAdvisorEnabled(config, preset)
resolveAdvisorDefaultEnabled(config, preset)
```

```mermaid
flowchart TD
    Release["beta.advisor 是否在构建发布范围？"]
    Release -->|否| Off["advisor 全局关闭"]
    Release -->|是| UserChoice{"advisor.enabled 是否为布尔值？"}
    UserChoice -->|是| UserOff{"值为 false？"}
    UserChoice -->|否| CatalogDefault["从 catalog 推导默认值"]
    CatalogDefault --> OwnProvider{"own provider 是否有可路由模型？"}
    OwnProvider -->|是| On["默认开启"]
    OwnProvider -->|否| OfficialReco{"官方 catalog 有 advisorRecommended？"}
    OfficialReco -->|是| On
    OfficialReco -->|否| Off
    UserOff -->|是| Off
    UserOff -->|否| On
```

**Diagram sources**
- [advisor-config.ts:35-129](file://packages/config/src/advisor-config.ts#L35-L129)
- [advisor-switch.ts:1-35](file://packages/config/src/advisor-switch.ts#L1-L35)

设置后行为影响：

| 设置 | 行为影响 |
|---|---|
| `beta.advisor = false` | 全局关闭 advisor，无论用户选择 |
| `advisor.enabled = false` | 不发起 advisor 调用，但可能保留已存储的模型 |
| `advisor.enabled = true` | 在构建支持时启用 advisor |
| `defaultAdvisor.model` 不合法 | 字段被丢弃，不影响其他默认 advisor 配置 |
| `defaultAdvisor.contextWindow` 超 i32 | 字段被丢弃 |

**Section sources**
- [advisor-config.ts:1-129](file://packages/config/src/advisor-config.ts#L1-L129)
- [advisor-switch.ts:1-35](file://packages/config/src/advisor-switch.ts#L1-L35)

## 工具与工作区相关 section

### browser 与 browser-beta-flags：浏览器配置

`browser` section 决定 Chrome 可执行路径、headless 行为、PTC 自动截图以及 inspect 输出紧凑度。

| 字段 | 类型 | 是否必填 | 默认 | 说明 |
|---|---|---|---|---|
| `chromePath` | `string` | 否 | 空 | 非空 trim 后被使用；省略则使用 Chrome for Testing |
| `headless` | `boolean` | 否 | 由默认对象给出 | `false` 显示 Chrome 窗口 |
| `screenshot.ptcAuto` | `boolean` | 否 | `true` | `run_code` 程序中的 action 结束后自动截图 |
| `compactInspect` | `boolean` | 否 | `true` | compact `inspect`、semantic `query` 与 short description |

`HEADLESS` 语义与一般 boolean 相反：`false` 才显示 UI，其余情况保持 headless。这点很容易误以为 `headless: false` 表示“启用 headless”，实际恰恰相反。

| 环境变量 | 作用 | 识别值 |
|---|---|---|
| `ARCHON_BROWSER_COMPACT_INSPECT` | 覆盖 `browser.compactInspect` | `1`、`true`、`on` 启用；`0`、`false`、`off` 禁用；其他值沿用 YAML |
| `ARCHON_BETA_BROWSER_READ_V2` | DOM、rows、inspect、editable 读取携带 live form-control 状态 | 同上 |

```mermaid
flowchart TD
    Conf["browser.compactInspect"] --> Env{"ARCHON_BROWSER_COMPACT_INSPECT 已设置？"}
    Env -->|是| EnvParse["trim 后转小写"]
    EnvParse --> EnvRecognized{"是 1/true/on、0/false/off？"}
    EnvRecognized -->|是| EnvValue["采用环境变量值"]
    EnvRecognized -->|否| ConfValue["保持 config.yaml 值"]
    Env -->|否| ConfValue
    ConfValue --> Final{"是否是 false？"}
    Final -->|是| CompactFalse["compactInspect = false"]
    Final -->|否| CompactTrue["compactInspect = true"]
```

**Diagram sources**
- [browser-config.ts:39-64](file://packages/config/src/browser-config.ts#L39-L64)
- [browser-beta-flags.ts:1-44](file://packages/config/src/browser-beta-flags.ts#L1-L44)

典型 YAML 片段形式如下：

```yaml
browser:
  chromePath: "/usr/local/bin/chrome"
  headless: true
  screenshot:
    ptcAuto: true
  compactInspect: true
```

设置后行为影响：

- `chromePath` 会影响 Electron/本地 provider 找到的浏览器实现。
- `headless: false` 会增加桌面 GUI 资源开销。
- `screenshot.ptcAuto` 会使每次 `run_code` 动作后产生额外截图，显著增加上下文与 token。
- `compactInspect: false` 会让 model 接收到更完整的元素文本，适合调试 DOM 选择问题。

**Section sources**
- [browser-config.ts:1-64](file://packages/config/src/browser-config.ts#L1-L64)
- [browser-beta-flags.ts:1-44](file://packages/config/src/browser-beta-flags.ts#L1-L44)

### mcp-tool-search：渐进式工具搜索

`mcpToolSearch` 控制 MCP tool search 的自动 deferral、catalog、精确选择、direct call 和跨 compaction 保留。

| 字段 | 类型 | 是否必填 | 默认 | 取值范围 |
|---|---|---|---|---|
| `enabled` | `boolean` | 否 | 关闭 | 布尔 |
| `modelWhitelist` | `string[]` | 否 | 无 | 字符串数组；解析器会过滤非字符串 |
| `thresholdPct` | `number` | 否 | 由 disclosure resolver 决定 | 有限数 |
| `minDeferCount` | `number` | 否 | 由 disclosure resolver 决定 | 有限数 |
| `topKDefault` | `number` | 否 | 由 disclosure resolver 决定 | 有限数 |
| `topKMax` | `number` | 否 | 由 disclosure resolver 决定 | 有限数 |
| `systemHint` | `boolean` | 否 | 关闭 | 控制 per-turn hint |
| `maxSchemaTextLen` | `number` | 否 | 由 disclosure resolver 决定 | 有限数 |
| `catalog` | `boolean` | 否 | 关闭 | 开启后移除通用 catalog 行为 |
| `catalogBudgetTokens` | `number` | 否 | 2000 | 有限数；0 表示只保留服务名与计数 |
| `exactSelect` | `boolean` | 否 | 关闭 | 允许 `tool_search` 接受 `select:` |
| `directCall` | `boolean` | 否 | 关闭 | 非 PTC Turn 可直接调用已 defer 的工具 |
| `deferBudgetTokens` | `number` | 否 | 非 PTC 默认 27500 | 有限数；非正值关闭 |
| `carryAcrossCompaction` | `boolean` | 否 | 关闭 | 复用 compaction 前发现的工具定义 |

这里有一个非常重要的语义差异：

- `enabled: false` 或 `modelWhitelist: []`：只停止**自动** MCP deferral。
- `systemHint: false`：只删除通用 per-turn hint。
- `catalog: false`：仅移除通用 catalog；`catalog: true` 才会去掉 catalog 并以预算化的工具清单通告。
- `exactSelect: true`：让用户可以通过 `select:` 精确选中某工具。

此外，`parseMcpToolSearchConfig` 接受了字符串形式的布尔值和数字，因此 TUI `config.mcpToolSearch.*` 的动态 override 写出的 YAML 也能正确解析。

典型 YAML 片段形式如下：

```yaml
mcpToolSearch:
  enabled: true
  catalog: true
  exactSelect: true
  directCall: true
  catalogBudgetTokens: 2000
  deferBudgetTokens: 27500
  carryAcrossCompaction: true
```

典型环境变量形式如下：

```text
MAVIS_MCP_TOOL_SEARCH_THRESHOLD_PCT=30
```

设置后行为影响：

| 选项 | 安全性 | 性能影响 |
|---|---|---|
| `enabled` | 控制是否参与自动工具选择 | 关闭可降低 MCP 发现成本 |
| `modelWhitelist` | 限制适用范围 | 缩小 model 扫描面 |
| `thresholdPct` | 影响自动 defer 阈值 | 过高会引入过多 defer |
| `catalog` | 展示 deferred 工具清单 | 增大 prompt token |
| `directCall` | 允许非 PTC Turn 直接调用 defer 工具 | 降低交互步数 |
| `carryAcrossCompaction` | 提高历史延续性 | 可能保留过期工具定义 |

**Section sources**
- [mcp-tool-search-config.ts:1-94](file://packages/config/src/mcp-tool-search-config.ts#L1-L94)

### skill-evolve：技能演化

`skill-evolve` 包含 session 内扫描节流、信号冷却、扫描模型、排除 agent、模型前缀禁用、内置 skill MR、源码仓库路径、proposal 流水线与生命周期。

| 字段 | 类型 | 是否必填 | 默认值 | 取值范围 |
|---|---|---|---|---|
| `enabled` | `boolean` | 是 | 由配置推导 | `true` 或 `false` |
| `inSession.N` | `number` | 是 | `20` | agent turn 间隔 |
| `inSession.minIntervalSeconds` | `number` | 是 | `30` | 同 session 两次扫描的最小间隔 |
| `inSession.maxPendingPerSession` | `number` | 是 | `1` | 单次 session 最多挂起的扫描 |
| `signalCooldownHours` | `number` | 是 | `24` | 相同 skill 相同 fingerprint 的冷却时长 |
| `minConfidence` | `number` | 是 | `0.7` | 低置信度会自动降级或丢弃 |
| `scannerModel` | `string` | 否 | 无 | 被动扫描 LLM 模型 |
| `excludeAgents` | `string[]` | 是 | `['skill-editor']` | 不参与信号生成的 agent 名 |
| `disableModelPrefixes` | `string[]` | 是 | `['MiniMax-M2']` | 大小写不敏感的前缀匹配 |
| `builtinMrEnabled` | `boolean` | 是 | `false` | 需与 `sourceRepo` 一起启用 |
| `sourceRepo` | `string` | 否 | 无 | 构建内置 skill MR 的源码仓库绝对路径 |
| `proposal.enabled` | `boolean` | 是 | `false` | 双 gate：parent `enabled` 与 `beta.skillProposal` |
| `proposal.eligibleAgents` | `string[]` | 是 | `['mavis']` | `["*"]` 表示全部 agent |
| `proposal.minMessageCount` | `number` | 是 | `40` | 会话结束前的最短消息数 |
| `proposal.skipPassiveSessionEnd` | `boolean` | 是 | `true` | v3 默认关闭 passive scanner |
| `lifecycle.staleThresholdDays` | `number` | 是 | `15` | idle 达到后标记 stale |
| `lifecycle.archiveThresholdDays` | `number` | 是 | `30` | idle 达到后移动到 `.archive/` |

`enabled` 的自动推导规则非常关键：**当所有已配置的模型 ID 都以 `disableModelPrefixes` 中任一前缀开头，或完全没有配置模型时，`enabled` 自动为 `false`**；否则为 `true`。显式写在 YAML 中的 `enabled` 始终优先。

`proposal.enabled` 是双门：父级 `enabled` 为 false 时，proposal 的所有子能力都会被强制关闭。

典型 YAML 片段形式如下：

```yaml
skillEvolve:
  enabled: true
  inSession:
    N: 20
    minIntervalSeconds: 30
    maxPendingPerSession: 1
  signalCooldownHours: 24
  minConfidence: 0.7
  builtinMrEnabled: true
  sourceRepo: "/home/user/workspace"
  lifecycle:
    staleThresholdDays: 15
    archiveThresholdDays: 30
```

典型调用形式如下：

```text
SKILL_EVOLVE_CONFIG_DEFAULTS
isProposalEligibleAgent(agentName, eligibleAgents)
```

```mermaid
flowchart TD
    Collect["遍历 provider.models 收集所有模型 ID"] --> AllDisabled{"全部匹配 disableModelPrefixes？"}
    AllDisabled -->|是| Disabled["enabled = false"]
    AllDisabled -->|否| HasModels{"至少存在模型？"}
    HasModels -->|是| Enabled["enabled = true"]
    HasModels -->|否| Disabled
    Enabled --> ProposalGate{"beta.skillProposal？"}
    ProposalGate -->|否| ProposalOff["proposal.enabled = false"]
    ProposalGate -->|是| ParentGate{"skillEvolve.enabled？"}
    ParentGate -->|否| ProposalOff
    ParentGate -->|是| ProposalOn["proposal.enabled = true"]
```

**Diagram sources**
- [skill-evolve-config.ts:140-220](file://packages/config/src/skill-evolve-config.ts#L140-L220)
- [skill-evolve-config.ts:221-260](file://packages/config/src/skill-evolve-config.ts#L221-L260)

设置后行为影响：

| 选项 | 安全风险 | 性能影响 |
|---|---|---|
| `enabled` | 关闭后阻止 signal 收集、扫描、路由与 editor 启动 | 关闭后不再有后台扫描负担 |
| `minConfidence` | 过低可能接受质量差的 skill | 高置信度可能减少无用 signal |
| `builtinMrEnabled` | 对外部源码仓库发 MR，具备外部副作用 | 夜间 MR 流程耗时更长 |
| `sourceRepo` | 必须存在且可被内部调度器验证 | 影响 MR 生成时的路径解析 |
| `proposal.eligibleAgents` | 控制哪些 agent 触发 skill 反思 | `["*"]` 可能放大事件量 |
| `skipPassiveSessionEnd` | 改为 false 会产生重复 signal | v2 路径会订阅更多 event bus 事件 |
| `lifecycle.archiveThresholdDays` | 过长会让垃圾技能长期驻留 | 缩短可提高磁盘清理频率 |

**Section sources**
- [skill-evolve-config.ts:1-362](file://packages/config/src/skill-evolve-config.ts#L1-L362)

### goal：目标分解与验证

`goal` section 的目标是控制 Goal worker 的 token/turn/时间预算、重复回复熔断、验证证据模式、评估器参数以及 subagent 子任务限制。

| 字段 | 类型 | 是否必填 | 默认值 | 取值范围 |
|---|---|---|---|---|
| `objectiveMaxChars` | `number` | 否 | 无 | ≥ 1；无表示不限长 |
| `verification` | `string` | 否 | 由模型路由推导 | `none`、`evaluator`、`subagent` |
| `budget.defaultTokens` | `number` | 否 | 无 | ≥ 1 |
| `budget.defaultMainTurns` | `number` | 否 | 无 | ≥ 1 |
| `budget.defaultActiveSeconds` | `number` | 否 | 无 | ≥ 1 |
| `budget.graceSteps` | `number` | 是 | `1` | ≤ 3 |
| `breaker.repeatedReplyLimit` | `number` | 是 | `3` | 连续相同回复后暂停 |
| `verifier.repeatedNotMetLimit` | `number` | 是 | `5` | 未满足次数阈值 |
| `verifier.evidence` | `string` | 是 | `brief` | `brief`、`transcript` |
| `evaluator.modelPolicy` | `string` | 是 | `same-route-small-fast` | 固定策略值 |
| `evaluator.maxTokens` | `number` | 是 | `32000` | 评估器 token 上限 |
| `evaluator.timeoutSeconds` | `number` | 是 | `60` | 评估超时 |
| `evaluator.maxRetries` | `number` | 是 | `1` | ≤ 1 |
| `subagent.profile` | `string` | 否 | 无 | `goal-verifier-readonly` |
| `subagent.maxTurns` | `number` | 否 | 无 | ≥ 1 |
| `subagent.maxTokens` | `number` | 否 | 无 | ≥ 1 |
| `subagent.timeoutSeconds` | `number` | 否 | 无 | ≥ 1 |

值得注意的是，`verification`、`objectiveMaxChars`、`defaultTokens`、`defaultMainTurns`、`defaultActiveSeconds` 等字段都没有初始化默认值。它们要么来自用户 YAML，要么留给运行时按模型路由推导。这是一种“缺省不干扰下游选择”的设计。

此外，`GOAL_CONFIG_LIMITS` 对 `budget.graceSteps` 和 `evaluator.maxRetries` 做上限钳制，因此即使用户写入更大值，也会被限制到最大允许范围。

典型 YAML 片段形式如下：

```yaml
goal:
  objectiveMaxChars: 2000
  verification: subagent
  budget:
    defaultTokens: 10000
    defaultMainTurns: 10
    defaultActiveSeconds: 300
    graceSteps: 1
  breaker:
    repeatedReplyLimit: 3
  verifier:
    repeatedNotMetLimit: 5
    evidence: brief
  evaluator:
    modelPolicy: same-route-small-fast
    maxTokens: 32000
    timeoutSeconds: 60
    maxRetries: 1
  subagent:
    profile: goal-verifier-readonly
    maxTurns: 3
    maxTokens: 5000
    timeoutSeconds: 30
```

典型调用形式如下：

```text
parseGoalConfig(raw)
GOAL_VERIFICATION_MODES
GOAL_VERIFICATION_EVIDENCE_MODES
GOAL_EVALUATOR_MODEL_POLICIES
GOAL_SUBAGENT_PROFILES
GOAL_CONFIG_DEFAULTS
GOAL_CONFIG_LIMITS
```

```mermaid
flowchart TD
    Raw["goal 原始对象"] --> RootWarn["warnUnknownKeys root"]
    RootWarn --> BudgetObj["解析 budget 并 warnUnknownKeys"]
    BudgetObj --> BreakerObj["解析 breaker 并 warnUnknownKeys"]
    BreakerObj --> VerifierObj["解析 verifier 并 warnUnknownKeys"]
    VerifierObj --> EvaluatorObj["解析 evaluator 并 warnUnknownKeys"]
    EvaluatorObj --> SubagentObj["解析 subagent 并 warnUnknownKeys"]
    SubagentObj --> Optional["optional enum 与 integer 解析"]
    Optional --> Clamp["graceSteps、maxRetries 等做上限钳制"]
    Clamp --> Warnings["聚合为 warnings"]
    Warnings --> Result["返回 config + warnings"]
```

**Diagram sources**
- [goal-config.ts:63-210](file://packages/config/src/goal-config.ts#L63-L210)
- [goal-config.ts:211-320](file://packages/config/src/goal-config.ts#L211-L320)

设置后行为影响：

| 选项 | 安全影响 | 性能影响 |
|---|---|---|
| `objectiveMaxChars` | 限制目标描述长度 | 超长目标会截断 |
| `verification=subagent` | verifier 作为子 agent 执行 | 增加子代理调用次数 |
| `verification=evaluator` | 使用评估器校验目标 | 消耗一次评估模型调用 |
| `budget.defaultActiveSeconds` | 活跃时间封顶 | 长时间卡死 task 会被打断 |
| `evaluator.maxRetries` | 超限会被钳制为 1 | 高值会增加重试时间 |
| `verifier.evidence=transcript` | 可能传输更多内容 | transcript 明显大于 brief |
| `subagent.timeoutSeconds` | 子任务超时控制 | 过长会延长 goal 总体时长 |

**Section sources**
- [goal-config.ts:1-365](file://packages/config/src/goal-config.ts#L1-L365)

## UI 与 CLI 相关 section

### tui

`tui` section 由 `tui-config.ts` 解析，主要用于 TUI 应用的启动行为、显示选项与运行时能力协商。它不属于对话、权限、模型或工具域，而是 TUI 层自己的配置空间。

该 section 的典型使用者是 TUI application、CLI 启动流程、headless 模式与服务连接建立逻辑。它并不参与 `config.yaml` 的 schema 守护区之外的一般运行时解析，因此常见行为是：TUI 专属字段由 TUI 自己的 `Config` 与 resolve 路径消费，而不是由 local-runtime 核心消费。

典型 YAML 片段形式如下：

```yaml
tui:
  theme: minimal
```

典型用法形式如下：

```text
tui/config.ts 中定义的 TUI 配置结构
```

设置后行为影响：

- TUI 配置变更通常需要 TUI 重新加载后才能完全生效。
- CLI 与 TUI 在 headless 模式下可能使用不同的默认值。
- 由于它与 runtime config 分开管理，误把 TUI 字段放进运行时 schema 的位置不会被 TUI 使用。

**Section sources**
- [tui-config.ts](file://packages/config/src/tui-config.ts)

### tui-status-line-write

`tui-status-line-write` section 专门控制 TUI 状态栏写入路径，由 [tui-status-line-write.ts](file://packages/config/src/tui-status-line-write.ts) 解析。

它的作用是区分“写入 TUI 状态栏”的数据来源，避免把普通运行状态错误地混入状态栏显示序列。该 section 与 `tui` 的关系是：后者控制整体 TUI 外观与行为，前者控制状态栏写入契约。

典型 YAML 片段形式如下：

```yaml
tuiStatusLineWrite:
  enabled: true
```

典型调用形式如下：

```text
tui-status-line-write 中的解析器
```

设置后行为影响：

- 禁用该写入后，某些进度信息不会更新状态栏。
- 它不影响核心运行逻辑，只影响 TUI 表现层。

**Section sources**
- [tui-status-line-write.ts](file://packages/config/src/tui-status-line-write.ts)

## 能力与集成相关 section

### asr

`asr` 相关能力由 [asr.ts](file://packages/config/src/asr.ts) 提供解析与可用性视图。它通常服务于语音转文本的能力协商，而不是对话的文本输入流程本身。

典型读取形式如下：

```text
AsrConfig 或 asr 可用的能力视图
```

设置后行为影响：

- ASR 开启会增加语音处理的模型调用。
- 未显式配置时，能力协商应返回“当前构建/环境未启用 ASR”。
- 如果服务端返回 ASR capability，但本地未正确解析配置，不应假设语音输入可用。

**Section sources**
- [asr.ts](file://packages/config/src/asr.ts)

### ask-user

`ask-user` 由 [ask-user-config.ts](file://packages/config/src/ask-user-config.ts) 解析。它负责“询问用户”类能力的配置视图，常见消费者是 `agent-tools` 中的 `ask-user` tool 以及权限确认路径。

| 维度 | 说明 |
|---|---|
| 目的 | 告诉调用方当前是否可以使用 ask-user 能力 |
| 典型消费 | TUI 交互确认、permission confirmation、headless 回退策略 |
| 返回值 | 能力视图，而不是原始配置 |

典型调用形式如下：

```text
ask-user-config 的解析结果
```

设置后行为影响：

- 在 headless 构建中，`ask-user` 可能默认关闭，从而让 ASK 决策 fail closed，而不是永久等待用户确认。
- 若 enable 视图为 false，tool 不应发起人机交互。
- 该配置不应与 `permission.userConfirmationEnabled` 等同看待：前者是能力视图，后者是权限分类器的 ASK 创建策略。

**Section sources**
- [ask-user-config.ts](file://packages/config/src/ask-user-config.ts)

## 配置项与环境变量覆盖矩阵

下表汇总了本手册中涉及的主要 section、关键字段以及可通过环境变量覆盖的方式。

| Section | 关键字段 | 环境变量 | 覆盖优先级 | 注意事项 |
|---|---|---|---|---|
| `conversation` | `stopSubAgent`、`stopAsyncBash` | 无 | 每次停止重读 | 非 boolean 会被记入 `ignoredKeys` |
| `contextManagement` | `cuMaxScreenshotsInContext` | 无 | YAML | `compactionTriggerAt` 的语义校验在 context-manager |
| `requestMedia` | `image.*`、`recoveryDivisor` | 无 | YAML | `max_base64_bytes` 被 `5MB` 硬性压制 |
| `review` | `mode` | 无 | YAML | 非 `inline`/`subagent` 回退默认 |
| `diagnostics` | `steerFaultFile`、`turnFaultFile` | 无 | YAML | 必须是绝对路径 |
| `permission` | `classifierTimeoutMs` | 无 | YAML | `< 5000` 会静默回退 |
| `runawayGuard` | `enabled` | 无 | 远端 > 本地 > `true` | 远端不存在 ≠ `enabled=true` |
| `sandbox` | `enabled`、`filesystem.policy.mode` | 无 | YAML | 非法值立即抛错 |
| `sandbox` | `network.deniedDomains` | 无 | 只读兼容 | 运行时被归一化为 `allow_all` |
| `storageRetention` | 5 个清理窗口 | 无 | YAML | 非 number 会保留 NaN 并跳过清理 |
| `browser` | `compactInspect` | `ARCHON_BROWSER_COMPACT_INSPECT` | 环境变量 > YAML | 未识别值沿用 YAML |
| `browser` | `headless` | 无 | YAML | `false` 才是显示窗口 |
| `browser` | — | `ARCHON_BETA_BROWSER_READ_V2` | 环境变量 > YAML | 仅开关，不扩展字段 |
| `mcpToolSearch` | 全部布尔与数字 | `MAVIS_MCP_TOOL_SEARCH_*` | 环境变量 > YAML | 字符串值也会被尝试解析 |
| `advisor` | `enabled` | 无 | `beta.advisor` → `advisor.enabled` → catalog | 解析结果不落地 |
| `effectivePtc` | `beta.ptc`、`explicitPtc` | 无 | 构建默认与显式值 | 等于构建默认时被视作未选择 |
| `byok` | 各种 provider 字段 | 通常为 `VAULT:*` 或通过环境变量注入密钥 | 由凭证注入层处理 | 明文 API Key 不安全 |

**Section sources**
- [conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)
- [context-management-config.ts:1-38](file://packages/config/src/context-management-config.ts#L1-L38)
- [request-media-config.ts:1-56](file://packages/config/src/request-media-config.ts#L1-L56)
- [permission-config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)
- [browser-config.ts:1-64](file://packages/config/src/browser-config.ts#L1-L64)
- [browser-beta-flags.ts:1-44](file://packages/config/src/browser-beta-flags.ts#L1-L44)
- [mcp-tool-search-config.ts:1-94](file://packages/config/src/mcp-tool-search-config.ts#L1-L94)
- [advisor-config.ts:1-129](file://packages/config/src/advisor-config.ts#L1-L129)
- [advisor-switch.ts:1-35](file://packages/config/src/advisor-switch.ts#L1-L35)
- [effective-ptc.ts:1-32](file://packages/config/src/effective-ptc.ts#L1-L32)
- [storage-retention-config.ts:1-36](file://packages/config/src/storage-retention-config.ts#L1-L36)
- [sandbox-config.ts:1-206](file://packages/config/src/sandbox-config.ts#L1-L206)

## 安全、性能与故障排查建议

### 安全优先级

以下字段在生产环境中具有最高风险等级：

| 风险区域 | 高风险字段 | 建议 |
|---|---|---|
| 权限判定 | `permission.classifierTimeoutMs` | 不要为了“优化响应”压到接近 5000ms |
| 删除行为 | `permission.nativeDelete` | 关闭 recoverable deletion 会降低可恢复性 |
| 会话逃逸 | `runawayGuard.enabled` | 默认应为 `true`，远端覆盖需审计 |
| 文件读写 | `sandbox.filesystem.policy.mode` | 尽量使用 `read_only`、`workspace_write` 或 `delete_guard` |
| 浏览器执行 | `browser.chromePath` | 路径应指向可信安装，不应指向临时下载目录 |
| MCP 工具 | `mcpToolSearch.directCall` | 仅在信任 MCP 工具注册表时启用 |
| 外部副作用 | `skillEvolve.builtinMrEnabled`、`sourceRepo` | MR 会对外部源码仓库造成可见写入 |
| 凭据 | `byok` 下的 `apiKey`、`baseURL` | 使用凭证引用，不提交明文 |

### 性能优先级

以下字段最容易直接改变 token 用量、上下文负载或模型调用次数：

| 性能瓶颈 | 受影响配置 | 优化方向 |
|---|---|---|
| 图片载荷 | `requestMedia.image.max_width`、`max_base64_bytes` | 适当调低可减少请求失败的重试次数 |
| 历史截图 | `contextManagement.cuMaxScreenshotsInContext` | 截图过多会放大上下文 |
| PTC 截图 | `browser.screenshot.ptcAuto` | 关闭后可减少每次 action 后的截图 |
| MCP catalog | `mcpToolSearch.catalog`、`catalogBudgetTokens` | catalog 越大，prompt token 越高 |
| Goal 验证 | `goal.verifier.evidence` | `transcript` 比 `brief` 大得多 |
| Skill 扫描 | `skillEvolve.signalCooldownHours`、`proposal.eligibleAgents` | 高频 scan 会增加 LLM 调用 |
| 权限分类 | `permission.classifierTimeoutMs` | 过高会增加自动模式等待时间 |

### 常见故障排查路径

| 现象 | 可能原因 | 排查位置 |
|---|---|---|
| `conversation` 开关看似无效 | 进程缓存了通用 `getConfig()` 结果 | 停止路径每次都重读，应查看 `policySource` 与 `failure` |
| `storageRetention` 不生效 | 写成了 YAML 字符串而不是 number | 解析器保留 NaN 并跳过清理 |
| `sandbox` 启动时报错 | `localAccess` 或 `filesystem.policy.mode` 非法 | 错误中包含实际值 |
| `sandbox.network.deniedDomains` 不生效 | 网络策略被归一化为 `allow_all` | 这是只读兼容行为 |
| `permission.classifierTimeoutMs` 小于 5000 | 静默回退默认值 | 排查时不要把它当成“更快” |
| `permission.policyOwner` 写了乱码 | 会被变成 `engine` | 显式写成 `core` 或 `engine` |
| `runawayGuard.enabled` 未生效 | 远端未提供该 key | 检查远端 override 结构 |
| `advisor.enabled` 不符合预期 | 可能被 `beta.advisor` 或 catalog 默认覆盖 | 查看 `source` 与 catalog 事实 |
| `effectivePtc` 无法分辨用户选择 | configured 等于 buildDefault | `explicitPtc` 才是用户选择标志 |
| `goal` 配置部分无效 | 单个 leaf 无效会被忽略并写入 warning | 检查 startup diagnostic |
| `browser.compactInspect` 被忽略 | 环境变量未识别 | 只接受 1、true、on、0、false、off |
| `mcpToolSearch` 写了字符串数字 | 解析器接受字符串 | 确认最终值是有限 number |
| `contextManagement.compactionTriggerAt` 不生效 | 比值语义不在这里校验 | 查看 context-manager 的 trigger 日志 |

### 建议的最佳实践

1. **对破坏性配置做显式声明**：`sandbox.filesystem.policy.mode`、`runawayGuard.enabled`、`permission.nativeDelete` 都应写明具体值，不要用“缺失即安全”的假设。
2. **保留解析器输出的元信息**：`policySource`、`failure`、`warnings`、`source` 能帮助区分“用户设置了”“默认生效”“远端覆盖”“配置损坏”。
3. **不把 `storageRetention` 里的值写成 YAML 字符串**：非 number 会被保留为 NaN 并跳过清理。
4. **不要把 `requestMedia.image.max_base64_bytes` 提升到 5MB 以上**：解析层已经做了硬压制。
5. **不要把 `classifierTimeoutMs` 调到 5000 以下**：它会静默回到 60 秒。
6. **不要把 `skillEvolve.builtinMrEnabled` 单独打开**：它还要求 `sourceRepo` 与 beta gate。
7. **不要把 `mcpToolSearch.directCall` 与开放 MCP server 组合使用**：允许直接调用已 defer 的工具会增加调用面。
8. **不要把 `permission.policyOwner` 写成拼写错误的字符串**：它会退化为 `engine`，这不是你想要的默认路径。
9. **在排查 `advisor` 与 `effectivePtc` 时，把构建默认与用户配置分别看**：两者的相等关系决定了是否被视为“用户选择”。
10. **所有远端配置都要作为一级排查对象**：`runawayGuard`、`provider.authMode` 与 `advisor` 都可能被远端 override，只看 `config.yaml` 是不够的。

[本节为综合指导内容，不直接分析单一源码文件，因此不附加 Section sources]