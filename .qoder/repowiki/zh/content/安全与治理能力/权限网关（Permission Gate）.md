# 权限网关（Permission Gate）

<cite>
**本文档引用的文件**   
- [index.ts](file://packages/agent-modules/permission/src/index.ts)
- [types.ts](file://packages/agent-modules/permission/src/types.ts)
- [engine.ts](file://packages/agent-modules/permission/src/engine.ts)
- [context.ts](file://packages/agent-modules/permission/src/context.ts)
- [permission-core.ts](file://packages/agent-modules/permission/src/permission-core.ts)
- [execution-plan.ts](file://packages/agent-modules/permission/src/execution-plan.ts)
- [effective-input.ts](file://packages/agent-modules/permission/src/effective-input.ts)
- [content-ask-rule.ts](file://packages/agent-modules/permission/src/content-ask-rule.ts)
- [mcp-rule-subject.ts](file://packages/agent-modules/permission/src/mcp-rule-subject.ts)
- [mcp-runtime-name.ts](file://packages/agent-modules/permission/src/mcp-runtime-name.ts)
- [ask-policy.ts](file://packages/agent-modules/permission/src/ask-policy.ts)
- [cloud-gateway.ts](file://packages/agent-modules/permission/src/cloud-gateway.ts)
- [http-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts)
- [in-memory-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts)
- [cloud-classify-client.ts](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts)
- [dangerous-patterns.ts](file://packages/agent-modules/permission/src/classifier/dangerous-patterns.ts)
- [permission-request-store.ts](file://packages/agent-modules/permission/src/permission-request-store.ts)
- [written-files-registry.ts](file://packages/agent-modules/permission/src/written-files-registry.ts)
- [legacy-permission-adapter.ts](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts)
- [host-utils.ts](file://packages/agent-modules/permission/src/host-utils.ts)
- [host-ports.ts](file://packages/agent-modules/permission/src/host-ports.ts)
- [locale-detect.ts](file://packages/agent-modules/permission/src/locale-detect.ts)
- [reason-format.ts](file://packages/agent-modules/permission/src/reason-format.ts)
- [tools/index.ts](file://packages/agent-modules/permission/src/tools/index.ts)
- [bash-checker.ts](file://packages/agent-modules/permission/src/tools/bash-checker.ts)
- [fs-checker.ts](file://packages/agent-modules/permission/src/tools/fs-checker.ts)
- [path-capability.ts](file://packages/agent-modules/permission/src/tools/path-capability.ts)
- [fs-permission.ts](file://packages/agent-modules/permission/src/tools/fs-permission.ts)
- [path-identity.ts](file://packages/agent-modules/permission/src/tools/path-identity.ts)
- [fs-input.ts](file://packages/agent-modules/permission/src/tools/fs-input.ts)
- [bash-expansion.ts](file://packages/agent-modules/permission/src/tools/bash-expansion.ts)
- [bash-safe-first-words.ts](file://packages/agent-modules/permission/src/tools/bash-safe-first-words.ts)
- [bash-safety-scan.ts](file://packages/agent-modules/permission/src/tools/bash-safety-scan.ts)
- [bash-split.ts](file://packages/agent-modules/permission/src/tools/bash-split.ts)
- [rm-shell-rewrite.ts](file://packages/agent-modules/permission/src/tools/rm-shell-rewrite.ts)
- [windows-trash-execution.ts](file://packages/agent-modules/permission/src/windows-trash-execution.ts)
- [config.ts (permission-config)](file://packages/config/src/permission-config.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [排错指南](#排错指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言

`@mavis/permission` 是 MiniMax Code agent 运行时与宿主资源之间的**单一授权边界**。它不直接访问文件系统或运行进程，而是通过注册的“工具权限检查器”和可插拔的宿主端口，把一次 tool 调用归一化为一条确定性决策路径。生产默认策略由 `permission-core.ts` 的 `reducePermissionDecision` 收敛；`PermissionEngine` 负责 checker 注册、错误回退以及 `engine` / `core` 两条策略归属路径的分发。

该模块在包描述中被声明为“工具调用授权判定引擎，宿主集成被注入，包本身从不导入 runtime 包”，因此它可以被 daemon、local-runtime、测试套件甚至未来云端运行时复用。

## 项目结构

```mermaid
graph TB
    Engine["PermissionEngine<br/>checkPermission"] --> Core["permission-core<br/>reducePermissionDecision"]
    Engine --> Checkers["tool/* 检查器注册表"]
    Checkers --> BashChecker["bash-checker<br/>BashToolPermissionChecker"]
    Checkers --> FsChecker["fs-checker<br/>FsToolPermissionChecker"]
    BashChecker --> BashPermission["bash-permission / bash-ast / path-capability"]
    FsChecker --> FsPermission["fs-permission / fs-input / path-capability"]
    PathCapability["path-capability<br/>evaluatePathCapability"] --> DangerousPatterns["classifier/dangerous-patterns"]
    Core --> ContentAskRule["content-ask-rule"]
    Core --> McpSubject["mcp-rule-subsubject"]
    Core --> AskPolicy["ask-policy"]
    Core --> ExecutionPlan["execution-plan"]
    ExecutionPlan --> EffectiveInput["effective-input"]
    CloudClient["CloudGatewayClient"] --> HttpGateway["http-cloud-gateway-client"]
    CloudClient --> InMemoryGateway["in-memory-cloud-gateway-client"]
    HostPorts["host-ports<br/>端口契约"] --> HostUtils["host-utils"]
    Store["permission-request-store"] --> WrittenRegistry["written-files-registry"]
    LegacyAdapter["legacy-permission-adapter"] --> Core
```

**图表来源** 
- [engine.ts:94-205](file://packages/agent-modules/permission/src/engine.ts#L94-L205)
- [permission-core.ts:151-310](file://packages/agent-modules/permission/src/permission-core.ts#L151-L310)
- [tools/index.ts:12-38](file://packages/agent-modules/permission/src/tools/index.ts#L12-L38)
- [cloud-gateway.ts:103-136](file://packages/agent-modules/permission/src/cloud-gateway.ts#L103-L136)

该结构体现了一个清晰的三层划分：

| 层次 | 职责 | 典型文件 |
|---|---|---|
| 调度层 | 工具名分发、checker 注册、最终决策收敛 | `engine.ts`、`tools/index.ts` |
| 策略层 | 规则优先级、模式路由、内容特定 ask 规则、执行计划 | `permission-core.ts`、`content-ask-rule.ts`、`execution-plan.ts` |
| 能力层 | 命令解析、路径能力、危险模式、请求持久化 | `tools/*`、`path-capability.ts`、`permission-request-store.ts` |

**Section sources**
- [index.ts:8-38](file://packages/agent-modules/permission/src/index.ts#L8-L38)
- [package.json:1-23](file://packages/agent-modules/permission/package.json#L1-L23)

## 核心组件

### PermissionEngine

`PermissionEngine` 是一个带注册表的工具权限分发器。外部通过 `registerToolPermissionChecker` 登记 `bash`、`edit`、`write`、`append`、`read`、`glob`、`grep`、`list` 等工具的 checker。`checkPermission` 会根据 `options.policyOwner` 选择两条路径：

1. **`core` 路径**：调用一次 checker，然后把结果交给 `reducePermissionDecision`，由策略层统一决定 allow / ask / deny。
2. **`engine` 路径**：保留 design doc §4.1 的三步回退流程——先做硬性拒绝检查，再做允许快速路径，最后回退到 passthrough → ask。

未注册的 tool 不会静默放行：当 `policyOwner === 'core'` 时，`decideUnknownToolPathCapabilities` 会尝试基于路径能力推断意图，随后仍进入 `reducePermissionDecision`，最终落在“没有 permission rule 匹配则 ASK”。

### ToolPermissionContext

上下文是权限查询期的不可变事实源。`createToolPermissionContext` 用传入配置构造对象并冻结；后续变更必须通过 `applyPermissionUpdate` 生成新上下文。关键字段包括当前 `mode`、`nativeDelete`、合并后的 `rules`、平台、shell family、工作目录、`trustedExactWritePaths`、`sessionOwnedReadablePaths`、`sandboxAllowPaths` 以及 `interactiveTools`。其中 `interactiveTools` 默认包含 `question`，这意味着交互式工具即使没有任何规则也会走到 ASK。

### PermissionCore

`PermissionCoreDecisionInput` 是策略层的输入契约：工具名、原始输入、上下文、是否已注册 checker、checker 结果或错误，以及可选的 MCP 主体元数据。`reducePermissionDecision` 的职责顺序为：

1. 全局 deny 规则、MCP server deny、MCP subject deny 优先。
2. checker 显式 deny 覆盖 broader whole-tool ask 规则。
3. whole-tool ask 规则（沙箱例外）。
4. MCP ask 规则。
5. checker 错误 → ASK。
6. 交互式工具 → ASK。
7. `bypassImmune` 的 checker ask。
8. content-specific ask 规则。
9. 非 bypass 模式的 checker ask。
10. `bypassPermissions` 模式 → allow。
11. MCP subject allow / inherited-allow 分支。
12. checker allow。
13. 未注册 checker → allow（带 safetyCheck 原因）。
14. 默认 → ASK。

分类器只能细化 ASK：`reducePermissionClassifierDecision` 对已经 final 的 allow / deny 原样返回，deny 推荐替换问句行为并携带其 reason。

**Section sources**
- [engine.ts:94-205](file://packages/agent-modules/permission/src/engine.ts#L94-L205)
- [engine.ts:206-559](file://packages/agent-modules/permission/src/engine.ts#L206-L559)
- [context.ts:68-191](file://packages/agent-modules/permission/src/context.ts#L68-L191)
- [permission-core.ts:23-150](file://packages/agent-modules/permission/src/permission-core.ts#L23-L150)
- [permission-core.ts:151-310](file://packages/agent-modules/permission/src/permission-core.ts#L151-L310)

## 架构总览

下面的序列图展示一次工具调用的完整授权链路，对应真实代码中的类与函数调用。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Engine as "PermissionEngine"
    participant Checker as "ToolPermissionChecker"
    participant Core as "reducePermissionDecision"
    participant Plan as "ExecutionPlan"
    participant Classifier as "CloudGatewayClient"
    participant Store as "PermissionRequestStore"
    participant Registry as "written-files-registry"

    Caller->>Engine: checkPermission(toolName, input, context, options)
    Engine->>Engine: validate policyOwner
    Engine->>Checker: checkPermissions()
    Checker-->>Engine: ToolCheckResult | undefined
    Engine->>Core: reducePermissionDecision(...)
    Core->>Core: deny / ask / allow 优先级决策
    Core->>Plan: createPermissionExecutionPlan()
    Plan->>Plan: inferPermissionCommandIntents()
    Plan->>Plan: validatePermissionExecutionPlan()
    alt behavior === "ask"
        Core-->>Engine: Decision with ruleContents
        Engine->>Classifier: classify(auto mode)
        alt classifier allows
            Classifier-->>Engine: verdict allow
            Engine-->>Caller: allow + executionPlan
        else classifier denies or timeout
            Classifier-->>Engine: verdict block or timeout
            Engine->>Store: upsert(permission request record)
            Engine-->>Caller: ask card
        end
    else behavior === "allow"
        Engine->>Registry: maybeRecordWrite()
        Engine-->>Caller: allow + effectiveInput
    else behavior === "deny"
        Engine-->>Caller: deny
    end
```

**图表来源** 
- [engine.ts:170-205](file://packages/agent-modules/permission/src/engine.ts#L170-L205)
- [permission-core.ts:151-310](file://packages/agent-modules/permission/src/permission-core.ts#L151-L310)
- [execution-plan.ts:51-93](file://packages/agent-modules/permission/src/execution-plan.ts#L51-L93)
- [fs-checker.ts:89-106](file://packages/agent-modules/permission/src/tools/fs-checker.ts#L89-L106)

### EffectiveInput 归一化

`effective-input.ts` 解决的是审批等待期间的漂移问题。一个 checker 可能只重写部分字段，而批准过程可能被其它持有者延长；因此引擎在决策后调用 `snapshotPermissionEffectiveInput`，把 originalInput 与 rewrittenInput 的可枚举数据属性浅拷贝到一个普通对象，再递归深拷贝并冻结。实现强制三点约束：

- 只接受 `Object.prototype` 或 null 的原型链。
- 不允许存在访问器（accessor），必须提供 value。
- 不允许循环引用，否则抛出 `TypeError`。

对于只有 original input 的场景，`validatePermissionExecutionPlan` 用 `snapshotPermissionInput` 拿到 detached 副本，并在执行边界校验 effective input 必须包含 original input 的全部键。这样权限门只能看到经过验证的 input，而不是调用方的可变原对象。

**Section sources**
- [effective-input.ts:1-91](file://packages/agent-modules/permission/src/effective-input.ts#L1-L91)
- [execution-plan.ts:94-170](file://packages/agent-modules/permission/src/execution-plan.ts#L94-L170)

## 详细组件分析

### 1. 判定流程：PermissionCore 到 ExecutionPlan 再到用户确认

`ExecutionPlan` 是一个不可变四元组：`originalInput`、`effectiveInput`、`intents`、`transforms`，并在创建时记录当时的 `nativeDelete`。`createPermissionExecutionPlan` 的关键逻辑如下：

- 如果 rewrittenInput 携带 `readPosixTrashExecution` 标记，则计划只做单个 `opaque` intent，因为 shell 会在执行期展开可恢复删除参数。
- 否则使用 `inferPermissionCommandIntents`：
  - `bash` 命令按 `splitCommand` 分片段解析；含赋值与控制流前缀的脚本取首个可执行片段推断。
  - 否则从 input 中抽取路径候选：`delete` → delete，`edit`/`write`/`append` → write，其他 → read。
  - 无法识别的能力 → `opaque`。
- 收集 recoverable delete target，并构造 `recoverable-delete` 或 `recoverable-shell-delete` transform。
- 最后通过 `validatePermissionExecutionPlan` 再次深快照、校验字段完整性、校验 transforms 一致性，然后冻结。

`validatePermissionExecutionPlan` 会对比 `originalSnapshot` 与期望快照，若不一致或 effective input 缺少原 input 字段则抛出类型错误。这种设计使“任何未经过校验的计划”都无法成为执行输入。

用户确认请求由 `PermissionApprovalRequest` 表达，含 `requestId`、`sessionId`、`toolName`、`toolInput`、`reason`、`ruleContents` 以及 `allowAlwaysSupported`。它的载体是 `PermissionRequestRecord`，后者还包含 `rewrittenInput`，从而保证 ASK 卡片流程不会丢失幂等改写结果——框架适配器在检查 `behavior` 之前先看 `rewrittenInput`。

**Section sources**
- [execution-plan.ts:51-170](file://packages/agent-modules/permission/src/execution-plan.ts#L51-L170)
- [permission-core.ts:116-147](file://packages/agent-modules/permission/src/permission-core.ts#L116-L147)
- [permission-request-store.ts:1-48](file://packages/agent-modules/permission/src/permission-request-store.ts#L1-L48)

#### Standard 与 Headless 的差异

`PermissionModeProfile` 明确表达三种交互语义：

| interaction | 含义 |
|---|---|
| `ask` | 可以提示用户确认。Standard 构建默认启用。 |
| `neverAsk` | 不再询问；ASK 应转换为硬阻断或降级策略。 |
| `headless-fail-closed` | Headless 无审批通道时采用 fail-closed。 |

`userConfirmationEnabled` 默认 `true`。Headless 构建将其设为 `false` 后，ASK 决策不应无限等待确认，而应按 fail-closed 处理。这一点与 `PermissionRequestStore.findPendingByFingerprint` 配合：重复请求可按会话、工具名与 `ruleContents` 指纹去重，避免短时间内弹出多个相同 ASK。

**Section sources**
- [permission-core.ts:116-147](file://packages/agent-modules/permission/src/permission-core.ts#L116-L147)
- [permission-request-store.ts:24-48](file://packages/agent-modules/permission/src/permission-request-store.ts#L24-L48)

### 2. PermissionConfig：字段、默认值与解析规则

| 字段 | 类型 | 默认值 | 解析规则 |
|---|---|---|---|
| `policyOwner` | `'engine' \| 'core'` | `'core'` | 仅接受这两个值；非法值静默回退为 `'engine'`。这是显式回退路径，不是静默忽略。 |
| `storageWriteVersion` | `1 \| 2` | `2` | 仅接受 1 或 2；其他值回退到默认值 2。Reader 始终兼容两版写入格式。 |
| `classifierTimeoutMs` | number | `60_000` | 必须是有限数字且 ≥ 5000；否则回退默认值。无上限。 |
| `userConfirmationEnabled` | boolean | `true` | 非 boolean 回退默认值。Standard 为 true，Headless 可为 false。 |
| `nativeDelete` | boolean | `false` | 仅 `=== true` 才开启。 |

`parsePermissionConfig` 的输入可以是任意对象；只要 `raw.permission` 不存在、不是对象或是数组，就直接返回默认配置。这个防御性分支用于兼容空 config、`null` 以及旧版本不包含 `permission:` 块的情形。

`classifierTimeoutMs` 的 5000ms 硬下限是为了防止配置把自动模式 LLM gate 降到不可用程度。配置文件注释明确指出：`classifierTimeoutMs` 是三类耦合超时的基准——daemon Stage 2 LLM SDK 与 outer race 使用基准值，旧 local-runtime plugin permission-check fetch 使用 base + 5000ms。因此不变式为：

> plugin fetch > daemon outer race ≥ daemon LLM SDK

也就是说，下层操作不能比上层 LLM gate 更慢地超时，否则外层会先放弃而让内层继续请求。

最小化 `permission:` 块只需包含需要改变的键。只写 `classifierTimeoutMs` 时，其余字段仍来自 `PERMISSION_CONFIG_DEFAULTS`。

**Section sources**
- [config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)
- [index.ts:99-108](file://packages/agent-modules/permission/src/index.ts#L99-L108)

### 3. Bash 工具链

Bash 工具链是最复杂的一支 checker。它不是单文件实现，而是一个由多个协作组件构成的流水线。

```mermaid
flowchart TD
    Start["bash-checker<br/>checkPermissions"] --> ParseScript["bash-ast<br/>parseScriptPlainCommands"]
    ParseScript --> Split["bash-split<br/>splitCommand / findHeredocBodyRanges"]
    Split --> FastAllow["bash-fast-allow<br/>pureReadFirstWords"]
    FastAllow --> SafetyScan["bash-safety-scan<br/>stripDataHeredocBodies"]
    SafetyScan --> SafeCommand["safe-command<br/>isKnownSafeCommand"]
    SafeCommand --> Expansion["bash-expansion<br/>readBashExpansion / isShellCommentStart"]
    Expansion --> PathIntent["path-capability<br/>extractBashPathIntents"]
    PathIntent --> WriteTarget["bash-write-target<br/>isDiscardSinkTarget"]
    PathIntent --> RuleMatch["bash-rule-match<br/>encodeArgvPrefixRule"]
    PathIntent --> RmRewrite["rm-shell-rewrite<br/>rewritePosixRm"]
    RmRewrite --> WindowsNative["windows-native-delete<br/>parseWindowsNativeDelete"]
    WindowsNative --> PowerShellMove["powershell-copy-move"]
    PowerShellMove --> SlowScan["slow-command-scan"]
    SlowScan --> Result["ToolCheckResult"]
```

各组件职责如下：

| 组件 | 职责 |
|---|---|
| `bash-checker` | 把 `checkBashPermission` 适配为 `ToolPermissionChecker`；处理 HARD_BLOCKED、敏感读取 ASK、可恢复删除改写、shebang heredoc 定位以及 subcommand 白名单。 |
| `bash-permission` | 命令分类、rm target 解析、trash command 构建、home 目标解析、静态评估入口。 |
| `bash-rule-match` | argv prefix 编码，用于生成 `byArgvPrefix2` 这类宽范围规则。 |
| `bash-expansion` | 识别 shebang、shell 注释行边界以及 `$()` / 反引号 / `${...}` / `$VAR` 类展开位置。 |
| `bash-write-target` | 判断重定向目标是否为 `/dev/null`、`/dev/tty`、`/dev/stdout`、`/dev/stderr` 等丢弃 sink。 |
| `bash-fast-allow` | `pureReadFirstWords` 只对真正安全的纯生产者（如 `echo`、`printf`）走快速 allow；`REDIRECT_FAST_ALLOW_COMMANDS` 限定为可完全确定 READ 表面的命令。 |
| `bash-ast` | 把 bash 源码解析为 plain commands 列表；`parseShellLcPlainCommands` 支持 `LC_ALL` 之类的命令前缀。 |
| `shell-tokenize` | 输出 shell token，供路径能力矩阵使用；同时提供带 metadata 的版本供安全扫描消费。 |
| `rm-shell-rewrite` | POSIX `rm` 改写到 trash launcher，并识别还原标记。 |
| `windows-native-delete` | 解析 Windows cmd / powershell 下的 native delete 语义，包括 `rm -r` 及 alias。 |
| `powershell-copy-move` | 决定 powerShell copy / move 是否允许。 |
| `safe-command` | `isKnownSafeCommand`、`isKnownSafePowerShellCommand`、`findGitSubcommand`，用于白名单与安全命令识别。 |
| `slow-command-scan` | 对耗时较长的 shell 安全扫描发出告警。 |
| `bash-wrapper-unwrap` | `unwrapCommandWrappers`、`unwrapBashCommandWrappers`、`readBashInlineScript`，用于剥离外层包装后再做权限判断。 |
| `bash-command` | `readBashCommand`、`gitBashCommandName`，稳定提取命令行首词。 |

需要注意两点实际语义：

1. `remote-execution`（curl | bash、分隔符后接 shell）在本实现中被标记为 SOFT_RISK 而非 HARD，因此它会走正常 ASK，auto mode 把它交给 cloud classifier 判定。这与早期把所有 curl | shell 都归为 catastrophic 的行为不同。
2. fast-allow 的 `REDIRECT_FAST_ALLOW_COMMANDS` 有意不包含 `jq`、`sort`、`base64`、`xxd`、`git diff --no-index` 等命令。这些命令虽然不在 SHELL_EXPANSION_PATTERNS 范围内，但可能读取非建模 file operand，`jq . .env > /tmp/out` 若被误判 fast-allow 会造成 `.env` 读泄漏，所以必须进 ASK。

**Section sources**
- [bash-checker.ts:1-250](file://packages/agent-modules/permission/src/tools/bash-checker.ts#L1-L250)
- [tools/index.ts:12-38](file://packages/agent-modules/permission/src/tools/index.ts#L12-L38)
- [tools/index.ts:40-62](file://packages/agent-modules/permission/src/tools/index.ts#L40-L62)
- [effective-input.ts:1-91](file://packages/agent-modules/permission/src/effective-input.ts#L1-L91)

### 4. 文件系统权限

`fs-checker.ts` 负责 `edit`、`write`、`append`、`read`、`glob`、`grep`、`list` 的统一入口。它有三个前置阶段：

1. `glob` 工具先调用 `validateGlobPattern(pattern)`，无效模式直接 deny。
2. 通过 `extractFilePath` 取出路径；`grep`/`glob`/`list` 若没有显式路径则落到 `workingDirectory`。
3. 调用 `evaluatePathCapability`，并把 `WRITE_TOOLS.has(toolName)` 传给 `allowTempWrite`。

若结果允许，`maybeRecordWrite` 会把路径记入 `written-files-registry`，key 为 `sessionId`。这对 bash 的 SOFT remote-execution 预扫描很重要：刚写出的脚本在执行时不被误判为管道 shell payload。

`fs-permission.ts` 定义路径判定常量与基础规则：

| 常量或函数 | 作用 |
|---|---|
| `DANGEROUS_FILES` | 修改需用户批准的文件，如 SSH 私钥、`.mcp.json`、AWS credentials、`.bash_history` 等。 |
| `DANGEROUS_DIRECTORIES` | `.ssh`、`.aws`、`.azure`、`.gcloud`、`.kube`、`.gnupg` 等凭据目录。 |
| `READ_ONLY_TOOLS` | `read`、`glob`、`grep`、`list`。 |
| `FS_UMBRELLA_TOOL_NAME` | 值为 `fs`，是让单个 `fs <glob>` 同时解锁所有 fs 操作的作用域名称。 |
| `validatePath` | 检查空路径、`\0`、tilde 扩展、UNC 路径、映射驱动伪装、shell 展开语法、`..` 穿越，并返回规范化绝对路径。 |
| `containsVulnerableUncPath` / `containsPathTraversal` | 检测 UNC 形参与父目录穿透。 |
| `matchPathRule` / `ruleSupportsPathAction` | 把持久化规则与具体 action 做路径匹配。 |
| `isPathAllowed` | 工作目录、允许工作路径、内部托管路径、session owned readable path、temp directory、sandbox allow-list 的主判定。 |
| `isDangerousRemovalPath` / `isSensitiveGitFile` | 删除与 Git 敏感度判定。 |

`path-capability.ts` 的 `evaluatePathCapability` 做了两路匹配：

- Windows 风格绝对路径先用原始字符串匹配 HARD 模式，再考虑 `path.resolve`。这避免了在非 Windows daemon 上把 `C:\Users\x\.ssh\id_rsa` 当作相对路径而漏检。
- 非静态 execute 路径失败 safe 到 ASK，因为静态解析不到真实目标，可能是 workspace 外部路径。

当命中 `matchHardBlockedFsRead` 时，行为受“origin tool path rule”影响：精确 per-path 的 DENY 强制 DENY；精确 per-path 的 ALLOW 返回 allow 且 `classifierApprovable: true`；否则返回 `bypassImmune: true` 的 ASK，并附带建议规则。这正是 `bypassImmune` 语义的典型用例。

**Section sources**
- [fs-checker.ts:29-107](file://packages/agent-modules/permission/src/tools/fs-checker.ts#L29-L107)
- [fs-permission.ts:37-130](file://packages/agent-modules/permission/src/tools/fs-permission.ts#L37-L130)
- [fs-permission.ts:148-200](file://packages/agent-modules/permission/src/tools/fs-permission.ts#L148-L200)
- [path-capability.ts:80-180](file://packages/agent-modules/permission/src/tools/path-capability.ts#L80-L180)

#### 路径身份与跨大小写边界

`path-identity.ts` 解决的是“同一个物理文件在不同拼写下如何判定”的问题。`resolveCanonicalPath` 优先用原生 realpath 调用，失败则回退到 JS 版本；遇到 `ENOENT`、`ENOTDIR`、`EACCES`、`EPERM` 时按缺失项处理而不视为隐藏风险。`reachesRootInOtherCase` 处理 macOS 默认 case-insensitive volume 上 `FOLDER-B/x` 落入 `folder-b` 的问题。`resolvePathIdentities` 依次累积符号链接最终分量上的每一个 hop，最多 40 跳，任何一条都无法落回边界就整体拒绝。

`unfoldedAbsolutePath` 保留 `..` 形态，`resolvePhysicalPath` 按物理分段走一遍 symlink chain，模拟 shell 的真实落地路径。这一套机制让 deny、敏感名与工作区边界判定保持一致视图。

**Section sources**
- [path-identity.ts:6-130](file://packages/agent-modules/permission/src/tools/path-identity.ts#L6-L130)

### 5. MCP 权限

`mcp-rule-subject.ts` 暴露 `(plugin, server, tool)` 三元主体：

- `mcpPluginRuleKey(plugin, server, tool)` 按 URI 编码拼接键，`/` 不引起歧义。
- `findMcpSubjectRule` 只在 `rule.ruleValue.toolName` 精确等于键且没有 `ruleContent` 时匹配，避免把普通工具规则误当成 server-level 规则。
- `decideMcpAllow` 区分 preview 目标与正常目标：preview 目标继承 `inheritAllow !== false`。若自身 session 中没有 allow，则回退到其他 session 的 allow；如果存在继承 allow 但当前会话无权继承，则返回 `behavior: 'ask'`，reason 类型为 `safetyCheck`，category 为 `mcpAllowNotInherited`，并设置 `skipAutoClassifier: true`。

`mcp-runtime-name.ts` 提供 `matchesMcpServerRuntimeName`，用于 whole-tool / server-level 规则在运行时名上的匹配。

**Section sources**
- [mcp-rule-subject.ts:1-93](file://packages/agent-modules/permission/src/mcp-rule-subject.ts#L1-L93)
- [mcp-runtime-name.ts](file://packages/agent-modules/permission/src/mcp-runtime-name.ts)

### 6. 云端分类器

云端分类器的职责被拆成三部分，便于离线环境、测试环境与生产端各自实现：

```mermaid
classDiagram
    class CloudGatewayClient {
        <<interface>>
        +classify(request) Promise~CloudClassifyVerdict~
    }

    class CloudClassifyRequest {
        +string toolName
        +string input
        +string platform
        +string homeDir
        +string workspaceRoot
        +string mode
        +string conversationContext
        +string agentId
        +string sessionId
        +string daemonPromptVersion
    }

    class CloudClassifyVerdict {
        +string kind
        +string reasonLocalized
        +CloudClassifyFailureReason failureReason
        +ProposedRule suggestedRule
        +string serverRequestId
        +number durationMs
        +string model
    }

    class HttpCloudGatewayClient {
        -number timeoutMs
        -string endpointOverride
        -ManagedAuthTokenGetter authTokenProvider
        +classify(request) Promise~CloudClassifyVerdict~
    }

    class InMemoryCloudGatewayClient {
        +CloudClassifyRequest[] requests
        -VerdictPicker picker
        -number delayMs
        +classify(request) Promise~CloudClassifyVerdict~
        +clear() void
    }

    class CloudClassifyClient {
        +getPermissionCheckApiUrl() string
        +shouldUseCloudClassify() boolean
    }

    CloudGatewayClient <|.. HttpCloudGatewayClient
    CloudGatewayClient <|.. InMemoryCloudGatewayClient
    CloudClassifyClient ..> HttpCloudGatewayClient : "地址解析"
    HttpCloudGatewayClient ..> CloudClassifyClient : "GET permission/check API URL"
```

**图表来源** 
- [cloud-gateway.ts:14-136](file://packages/agent-modules/permission/src/cloud-gateway.ts#L14-L136)
- [http-cloud-gateway-client.ts:24-150](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts#L24-L150)
- [in-memory-cloud-gateway-client.ts:48-74](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts#L48-L74)
- [cloud-classify-client.ts:1-63](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts#L1-L63)

关键点：

- `CloudGatewayClient` 是唯一可注入 seam。local-runtime 注入 `HttpCloudGatewayClient`，测试使用 `InMemoryCloudGatewayClient`，离线场景可用 always-timeout 的双子接口强制走 ask-user 路径。
- `HttpCloudGatewayClient` 默认超时 60000ms，与 `AUTO_CLASSIFIER_TIMEOUT_MS_DEFAULT` 一致。URL 来自 `getPermissionCheckApiUrl()`，认证头来自 `getPermissionManagedAuthToken`。
- 任何非 2xx、非 JSON、`verdict` 不是 `allow`/`confirm`/`block`、`base_resp.status_code !== 0`、network / abort / timeout 都统一转为 `{ kind: 'timeout', ... }`。这是明确的 fail-closed 语义：云端不可用时绝不静默放行。
- `CloudClassifyFailureReason` 是受控的受限枚举，只用于遥测。当前取值包括 `no_url`、`timeout`、`network`、`http_401`、`http_403`、`http_4xx`、`http_5xx`、`non_json`、`biz_error`、`invalid_verdict`。
- `shouldUseCloudClassify` 当前实现为 `isManagedRuntime()`，即只有 managed desktop / cloud daemon 才走云端。BYO-key 或不联网场景保持本地 ASK 路径。
- `dangerous-patterns.ts` 提供 `HARD` 与 `SOFT` 两类 dangerous pattern。生产工具 checker 通过 `matchHardBlockedFsRead` 消费其中的 `category` 与 `description`，从而在 reason 里向用户说明命中了哪一类危险模式。

**Section sources**
- [cloud-gateway.ts:14-136](file://packages/agent-modules/permission/src/cloud-gateway.ts#L14-L136)
- [http-cloud-gateway-client.ts:24-150](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts#L24-L150)
- [in-memory-cloud-gateway-client.ts:1-74](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts#L1-L74)
- [cloud-classify-client.ts:1-63](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts#L1-L63)

### 7. 会话持久化

`PermissionRequestRecord` 是待批请求的 wire 形状，核心字段包括：

| 字段 | 含义 |
|---|---|
| `requestId` | 唯一键。 |
| `sessionId` | 会话归属。 |
| `msgId` | 承载该请求的消息 id。 |
| `toolName` | 触发工具。 |
| `ruleContents` | 用户点击 “Always Allow” 时写入的规则主体。 |
| `toolInput` | 用户可见的命令、文件或 URL 展示文本。 |
| `toolDescription` | AI 给出的工具用途摘要。 |
| `reason` | 为什么需要确认。 |
| `rewrittenInput` | 权限层产生的改写，如 `rm` → `mavis-trash`。 |
| `createdAt` | 创建时间戳。 |

`PermissionRequestStore` 暴露 `upsert`、`get`、`delete`、`getAll`、`deleteBySession` 和 `findPendingByFingerprint`。`findPendingByFingerprint(sessionId, toolName, ruleContents, agentName)` 是去重的关键：同一会话、同一工具、同一 `ruleContents` 的重复 ASK 可以直接复用已有请求，不会反复弹窗。

session 结束时应调用 `deleteBySession`，否则会一直残留在内存或持久化后端。

**Section sources**
- [permission-request-store.ts:1-48](file://packages/agent-modules/permission/src/permission-request-store.ts#L1-L48)
- [host-ports.ts:48-74](file://packages/agent-modules/permission/src/host-ports.ts#L48-L74)

### 8. written-files-registry 与 legacy-permission-adapter

`written-files-registry.ts` 维护 `Map<sessionId, Set<resolvedAbsPath>>`：

- `recordWrite(sessionId, absPath)` 会先 `path.resolve`，再去重。
- `hasWritten(sessionId, absPath)` 查表，用于 bash SOFT remote-execution 预扫描的 whitelisting。
- `clearSession(sessionId)` 在 SessionEnd 清理，防止永久增长。
- `_resetForTests` 与 `_snapshotForTests` 是测试断言辅助。

安全边界很明确：注册表只在 bash pre-scan 中使用，不覆盖 hard-blocked 操作、不覆盖显式 deny、也不影响子命令安全检查。例如 `rm -rf / && bash /tmp/x.sh` 仍然会被 catastrophic-standalone 拒绝，`curl ... | bash` 仍会命中 pipe-to-shell 硬模式；注册表只为 `<sep> bash <local-script>` 这一个误报减负。

`legacy-permission-adapter.ts` 暴露 `adaptLegacyPermissionResult` 和 `evaluateLegacyPermission`。它们的作用是：把旧的 engine-style evaluator 输出折叠进新的 decision plan 和 evidence 体系，使 legacy parity test 可以继续复用历史行为，而不必一次性重构全部判定路径。

**Section sources**
- [written-files-registry.ts:1-105](file://packages/agent-modules/permission/src/written-files-registry.ts#L1-L105)
- [legacy-permission-adapter.ts](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts)

### 9. 横切辅助

| 模块 | 主要导出 | 用途 |
|---|---|---|
| `host-utils.ts` | `logger`、`backgroundCtx`、`nowMs`、`formatLocalMonthDayTime`、`formatLocalDateTime`、`AppError`、`getMetricsReporter` | 日志、trace context、时间格式化、指标上报、跨进程 AppError 构造。 |
| `host-ports.ts` | `PermissionStorePort`、`SessionResolverPort`、`AgentResolverPort`、`MessageStorePort`、`ConfigWriterPort`、`PermissionPromptProvider`、`ManagedAuthTokenGetter` | host 注入的端口契约。 |
| `locale-detect.ts` | `detectTextLocale`、`detectMessagesLocale` | 统计最近用户消息中 Han 字符比例，≥ 20% 为非空内容时分类为 `zh`，否则有拉丁字母则为 `en`，否则 `unknown`。 |
| `reason-format.ts` | `formatDecisionReason`、`formatAutoClassifierReason`、`formatBlockedToolReason`、`localeOrDefault` | 把 `DecisionReason` 渲染为 `en` 或 `zh` 文案。新增 reason variant 必须加模板，否则会报类型错误。 |

`reason-format.ts` 的一个重要约定是：默认模式 reason 与 auto classifier reason 必须共用同一张表，这样两条 pipeline 的输出不会跑偏。缺少模板会以 TypeScript 编译错误提前暴露。

**Section sources**
- [host-utils.ts:1-160](file://packages/agent-modules/permission/src/host-utils.ts#L1-L160)
- [host-ports.ts:1-74](file://packages/agent-modules/permission/src/host-ports.ts#L1-L74)
- [locale-detect.ts:1-103](file://packages/agent-modules/permission/src/locale-detect.ts#L1-L103)
- [reason-format.ts:1-160](file://packages/agent-modules/permission/src/reason-format.ts#L1-L160)

### 10. 配置示例与 policyOwner 回退

最小化 `permission:` 块只需声明需要的键。以下是文档化的配置形态，不粘贴具体代码块，仅描述结构：

- 最小配置：`permission: {}`。解析结果为 `POLICY_OWNER = core`、`STORAGE_WRITE_VERSION = 2`、`CLASSIFIER_TIMEOUT_MS = 60000`、`USER_CONFIRMATION_ENABLED = true`、`NATIVE_DELETE = false`。
- 仅提高 classifier 预算：设置 `classifierTimeoutMs` 为一个 ≥ 5000 的数字。低于 5000 的值会被静默替换为 60000，这是“配置越界时保持门禁可用”的设计。
- 关闭用户确认（Headless）：`permission: { userConfirmationEnabled: false }`。
- 切换存储写入版本：`permission: { storageWriteVersion: 1 }`，用于显式存储回滚。
- 通过 `policyOwner` 回退 engine：这是显式开关。当配置值为 `'engine'` 时，`checkPermission` 走三条步骤的回退流程；如果配置值既不是 `'engine'` 也不是 `'core'`，解析器把 `policyOwner` 置为 `'engine'`，而不是抛错——因为这是面向用户的配置层，应当给出可预测的最小风险路径。

注意 `policyOwner === 'engine'` 并非“绕过权限”，而是沿用较老的 engine 判定流程；真正的硬门禁仍是 deny 优先原则，只是最终的 merge 方式由 `PermissionEngine.checkPermissionWithEngine` 承担。

**Section sources**
- [config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)
- [engine.ts:170-205](file://packages/agent-modules/permission/src/engine.ts#L170-L205)

### 11. 与 runaway-guard 和 content-safety 的安全层关系

这三者构成纵深防线，但职责不重叠：

```mermaid
graph TB
    Agent["Agent 调用"] --> Runtime["Agent 运行时"]
    Runtime --> PermissionGate["Permission Gate"]
    PermissionGate --> HostResources["Host 资源"]
    Runtime --> RunawayGuard["runaway-guard"]
    Runtime --> ContentSafety["content-safety v2"]
    PermissionGate -.->|"decision reason"| UI["用户确认卡片"]
    ContentSafety -.->|"input/output guard"| Runtime
    RunawayGuard -.->|"turn / loop / budget 限制"| Runtime
```

- **Permission Gate** 回答的问题是：“这次 tool 调用是否应该被允许，是否需要确认。” 它是授权门，不是内容审核门。
- **runaway-guard** 关注 agent 行为异常：轮次耗尽、循环、输出膨胀、后台任务配额等。它的保护点在运行时层面，而不是具体某个文件路径。
- **content-safety** 位于 `packages/local-runtime-v2/src/content-safety`，负责宿主 input / output 的内容安全拦截与 v2 安全 API 路由。它是内容级护栏。

三者共同点是都以“fail-safe”为默认哲学：规则不清 → ask；云端分类器不可用 → timeout → ask；安全 API 不可达 → 走 host safety 策略；权限检查器抛错 → ASK；权限规则没有 matcher → ASK。

**Section sources**
- [engine.ts:130-205](file://packages/agent-modules/permission/src/engine.ts#L130-L205)
- [permission-core.ts:151-310](file://packages/agent-modules/permission/src/permission-core.ts#L151-L310)

## 依赖关系分析

```mermaid
graph LR
    PermissionCore["permission-core"] --> Context["context"]
    PermissionCore --> ContentAskRule["content-ask-rule"]
    PermissionCore --> McpSubject["mcp-rule-subject"]
    PermissionCore --> Types["types"]
    Engine["engine"] --> PermissionCore
    Engine --> HostUtils["host-utils"]
    Engine --> Context
    Engine --> McpRuntime["mcp-runtime-name"]
    Engine --> PathCapability["path-capability"]
    Engine --> ContentAskRule
    BashChecker["bash-checker"] --> BashPermission["bash-permission"]
    BashChecker --> BashAst["bash-ast"]
    BashChecker --> BashSplit["bash-split"]
    BashChecker --> BashExpansion["bash-expansion"]
    BashChecker --> BashFastAllow["bash-fast-allow"]
    BashChecker --> BashSafeFirstWords["bash-safe-first-words"]
    BashChecker --> BashSafetyScan["bash-safety-scan"]
    BashChecker --> BashCommand["bash-command"]
    BashChecker --> PathIdentity["path-identity"]
    BashChecker --> RmShellRewrite["rm-shell-rewrite"]
    BashChecker --> WindowsTrash["windows-trash-execution"]
    FsChecker["fs-checker"] --> FsPermission["fs-permission"]
    FsChecker --> FsInput["fs-input"]
    FsChecker --> PathCapability
    FsChecker --> WrittenRegistry["written-files-registry"]
    PathCapability --> DangerousPatterns["dangerous-patterns"]
    PathCapability --> ShellTokenize["shell-tokenize"]
    PathCapability --> FsPermission
    PathCapability --> PathIdentity
    PathCapability --> BashSplit
    ExecutionPlan["execution-plan"] --> EffectiveInput["effective-input"]
    ExecutionPlan --> BashPermission
    ExecutionPlan --> BashSplit
    ExecutionPlan --> ShellTokenize
    ExecutionPlan --> WindowsTrash
    CloudGateway["cloud-gateway"] --> HttpGateway["http-cloud-gateway-client"]
    CloudGateway --> InMemoryGateway["in-memory-cloud-gateway-client"]
    HttpGateway --> CloudClassifyClient["classifier/cloud-classify-client"]
    HttpGateway --> HostUtils
    Index["index"] --> AllExported["公共导出集合"]
```

**图表来源** 
- [index.ts:40-200](file://packages/agent-modules/permission/src/index.ts#L40-L200)
- [engine.ts:1-26](file://packages/agent-modules/permission/src/engine.ts#L1-L26)
- [tools/index.ts:1-62](file://packages/agent-modules/permission/src/tools/index.ts#L1-L62)

依赖规律值得注意：

- permission package 的运行时依赖只有 `@mavis/agent-core`，用于协议消息类型；业务上没有对 daemon、tui、local-runtime 的直接 import。
- 所有宿主能力都通过 `host-utils` 与 `host-ports` 解析，因此同一个 module 可以在单元测试中注入 no-op 实现。
- `dangerous-patterns.ts` 是路径级 hard/safety pattern 的唯一真值源之一，`path-capability.ts`、`fs-permission.ts` 与其配合但不互相直接依赖。
- `engine.ts` 是唯一既依赖 checker 又依赖 strategy reducer 的中心节点；`permission-core.ts` 则反向依赖 `content-ask-rule`、`mcp-rule-subject` 和 `context`，形成稳定的单向依赖。

**Section sources**
- [index.ts:1-216](file://packages/agent-modules/permission/src/index.ts#L1-L216)
- [engine.ts:1-26](file://packages/agent-modules/permission/src/engine.ts#L1-L26)

## 性能考量

- **checker 异常隔离**：`checkPermissionWithCore` 把整个 checker 调用放在 try/catch 中，并把错误转化为 `checkerError`。这样单个工具的崩溃不会导致一次授权判定中断整个 turn。
- **classifier 预算固定**：HTTP gateway 的默认超时是 60000ms，并通过 `AbortSignal.timeout` 控制网络请求生命周期。长耗时网络请求会主动 abort，而不是悬而未决。
- **effective input 深拷贝成本**：`cloneAndFreeze` 会遍历 entire object tree，因此传入有效输入应尽量使用 JSON-like 平面对象，避免深层嵌套结构与大量循环引用——否则不仅会因循环抛出错误，还会放大序列化成本。
- **path identity 短路**：`resolveCanonicalPath` 的符号链接最多 40 跳，且父目录缺失会沿链向上退回；缺失 entry 的错误码集合限制了不必要的异常路径。
- **written files registry** 是简单 `Map` + `Set`，查找为 O(1)，适合高频的 bash remote-execution 预扫描。

[本节为通用指导，未直接分析具体代码行]

## 排错指南

### classifier 超时导致降级

现象：auto 模式下权限请求没有立即放行，也没有显示明确的云侧 deny。

排查步骤：

1. 检查 `shouldUseCloudClassify()` 是否为 true。未 managed 运行时返回 false，此时永远不会发起 HTTP 请求，所有 ASK 都走本地审批。
2. 查看 `getPermissionCheckApiUrl()` 是否能解析出 URL。如果 region 或 buildEnv 不在 `PERMISSION_API_BASE` 中，构造函数阶段就会抛出错误。
3. 检查 HTTP 响应状态码与 `base_resp.status_code`。`HttpCloudGatewayClient` 对 non-2xx、非 JSON、`status_code !== 0`、无效 verdict 都会合成 `timeout` verdict。
4. 在遥测中观察 `CloudClassifyVerdict.failureReason`，取值可为 `no_url`、`timeout`、`network`、`http_401`、`http_403`、`http_4xx`、`http_5xx`、`non_json`、`biz_error`、`invalid_verdict`。
5. 确认 `classifierTimeoutMs` 不低于 5000。低于阈值的配置会自动回退到 60000，这不是 bug，而是保护配置不会把 gate 降到失效值。

### user confirmation 被静默拒绝

可能的根因：

- `userConfirmationEnabled` 在 headless 构建中被设为 false，ASk 变成 fail-closed。
- `PermissionRequestStore` 的 `findPendingByFingerprint` 返回了既有请求，框架复用旧卡片而不重新弹出。
- MCP preview target 匹配到了其它 session 的 allow，但 `inheritAllow` 未被授予，于是返回 reason type 为 `safetyCheck`、category 为 `mcpAllowNotInherited` 的 ASK。
- 工具被声明在 `interactiveTools` 中，而上下文里没有可用的确认通道。

检查点集中在 `modeToAskPolicy` 的映射结果、`decideMcpAllow` 的继承分支，以及 `PermissionModeProfile.interaction` 是否为 `headless-fail-closed`。

### Windows nativeDelete 行为差异

`nativeDelete` 默认 false。开启后会直接使用所选 shell 的原生删除语义，而不是强制 convert 到 mavis-trash 恢复流程。影响面包括：

- `executePlan.nativeDelete` 记录决策当时的实际值。
- `windows-native-delete` 分别解析 cmd 与 powershell 的 delete 形态，cmd/powershell 分支使用 `parseWindowsNativeDelete`。
- `isNonRecursiveWindowsRm`、`readWindowsTrashExecution`、`withWindowsTrashExecution` 负责可恢复删除标记与执行体。
- `rewritePosixRm` 在 posix 上改写到 trash launcher；POSIX 分支与 Windows 分支不会互相覆盖。
- 如果用户配置为 `nativeDelete: true`，恢复功能将不生效。若希望保留可恢复删除，应禁用此项。

### slow-command-scan 慢命令告警

bash 安全扫描不是零成本。对复杂脚本、多子命令、heredoc 或大段源码，shell tokenize 与安全扫描会产生额外 CPU 开销。出现告警时应：

- 减少单次 bash 工具调用里的命令数，改用多次调用。
- 避免在 permission 判定前做不必要的大文件解析。
- 检查是否误用 wrapper 工具导致重复 unwrap。
- 确认 `slow-command-scan` 是否触发了长时间运行的正则或 AST 分析路径。

### checker 错误导致的 ASK

当 checker 抛异常时，`checkerFailureMessage` 会提取 message。如果没有 message，会使用兜底字符串。`PermissionEngine.checkPermissionWithCore` 会记录 error log，同时 `reducePermissionDecision` 把这种情况统一解释为 safetyCheck ASK，而不是意外放行。排查时应先在 daemon 日志中定位 `Tool permission checker threw an error`。

### 路径判定异常

常见问题包括：

- tilde-user 扩展（`~user`）被 `validatePath` 显式拒绝。
- UNC 路径与映射驱动伪装被阻断。
- shell 展开语法出现在 fs tool input 中，导致 pathValidation 拒绝。
- `C:\...` 形路径在非 Windows 平台上仍应命中 HARD pattern；若未见报错，需检查 `candidatePath` 是否走了 Windows-shaped raw 分支。
- `..` 穿越、符号链接循环、case-insensitive 卷上的大小写前缀均可能被 `path-identity.ts` 判为不安全。

**Section sources**
- [engine.ts:153-205](file://packages/agent-modules/permission/src/engine.ts#L153-L205)
- [http-cloud-gateway-client.ts:24-150](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts#L24-L150)
- [cloud-classify-client.ts:1-63](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts#L1-L63)
- [mcp-rule-subject.ts:52-93](file://packages/agent-modules/permission/src/mcp-rule-subject.ts#L52-L93)
- [fs-permission.ts:148-200](file://packages/agent-modules/permission/src/tools/fs-permission.ts#L148-L200)
- [config.ts:60-98](file://packages/config/src/permission-config.ts#L60-L98)

## 结论

`packages/agent-modules/permission` 把一个高度分布式的授权问题收敛为五个可审计环节：**输入归一化、checker 分发、策略收敛、执行计划校验、用户确认持久化**。

最值得团队理解的设计约定有三条：

1. **ASK 是默认保守态**。无论是否有 matcher、是否存在 checker、是否有 checker 异常、云端是否可达，系统都不会静默 allow 原本不属于显式规则的操作。
2. **`engine` 与 `core` 都是安全路径**。前者是向后兼容回退，后者是当前 product default；二者都不意味着降低安全门槛。
3. **所有不确定性都通过 reason 表达，而不是通过返回值模糊化**。`DecisionReason`、`CloudClassifyFailureReason`、`ToolCheckResult` 的 `skipAutoClassifier` / `bypassImmune` 字段，共同构成了可观测的授权语义层。

扩展该子系统时，优先遵循现有契约：新 checker 实现 `checkPermissions` 并返回 `ToolCheckResult`；新路径判定放入 `fs-permission.ts` 或 `path-capability.ts`；危险模式集中在 `dangerous-patterns.ts`；wire 原因一律通过 `reason-format.ts` 的新模板呈现。

## 附录

### 最小配置清单

| 场景 | 建议配置 |
|---|---|
| 完全默认行为 | 省略 `permission:` 或使用 `permission: {}` |
| 提高自动分类预算 | `classifierTimeoutMs` ≥ 5000 |
| Headless 部署 | `userConfirmationEnabled: false` |
| 存储格式回滚 | `storageWriteVersion: 1` |
| 使用 shell 原生删除 | `nativeDelete: true` |
| 显式使用旧回退策略 | `policyOwner: 'engine'` |
| 最小可验证配置 | 只写上述需要变更的字段即可 |

### 主要公共导出速查

| 名称 | 类别 |
|---|---|
| `PermissionEngine` | 调度器 |
| `createToolPermissionContext` | 上下文工厂 |
| `reducePermissionDecision` / `reducePermissionClassifierDecision` | 策略收敛 |
| `createPermissionExecutionPlan` / `validatePermissionExecutionPlan` | 执行计划 |
| `snapshotPermissionEffectiveInput` / `snapshotPermissionInput` | 输入快照 |
| `matchesContentAskRule` | 内容特定 ask 规则 |
| `mcpPluginRuleKey` / `decideMcpAllow` / `findMcpSubjectRule` | MCP 主体规则 |
| `shouldUseCloudClassify` / `getPermissionCheckApiUrl` | 云端分类器网关 |
| `HttpCloudGatewayClient` / `InMemoryCloudGatewayClient` | 云端实现 |
| `formatDecisionReason` / `formatAutoClassifierReason` | 人类可读原因 |
| `detectTextLocale` / `detectMessagesLocale` | 语言检测 |
| `configurePermissionHost` | 宿主端口注入 |
| `registerDefaultCheckers` | 内置 checker 注册 |

[本节汇总公开契约，未直接分析具体代码行]