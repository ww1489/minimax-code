# 安全与治理：permission、runaway-guard、system-reminder

<cite>
**本文档引用的文件**
- [engine.ts](file://packages/agent-modules/permission/src/engine.ts)
- [effective-input.ts](file://packages/agent-modules/permission/src/effective-input.ts)
- [path-resolver.ts](file://packages/agent-modules/permission/src/path-resolver.ts)
- [execution-plan.ts](file://packages/agent-modules/permission/src/execution-plan.ts)
- [ask-policy.ts](file://packages/agent-modules/permission/src/ask-policy.ts)
- [content-ask-rule.ts](file://packages/agent-modules/permission/src/content-ask-rule.ts)
- [reason-format.ts](file://packages/agent-modules/permission/src/reason-format.ts)
- [locale-detect.ts](file://packages/agent-modules/permission/src/locale-detect.ts)
- [conversation-renderer.ts](file://packages/agent-modules/permission/src/conversation-renderer.ts)
- [plugin-hook-permission-port.ts](file://packages/agent-modules/permission/src/plugin-hook-permission-port.ts)
- [legacy-permission-adapter.ts](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts)
- [tools/bash-ast.ts](file://packages/agent-modules/permission/src/tools/bash-ast.ts)
- [tools/bash-checker.ts](file://packages/agent-modules/permission/src/tools/bash-checker.ts)
- [tools/bash-split.ts](file://packages/agent-modules/permission/src/tools/bash-split.ts)
- [tools/bash-wrapper-unwrap.ts](file://packages/agent-modules/permission/src/tools/bash-wrapper-unwrap.ts)
- [tools/bash-write-target.ts](file://packages/agent-modules/permission/src/tools/bash-write-target.ts)
- [tools/fs-checker.ts](file://packages/agent-modules/permission/src/tools/fs-checker.ts)
- [tools/fs-input.ts](file://packages/agent-modules/permission/src/tools/fs-input.ts)
- [tools/path-capability.ts](file://packages/agent-modules/permission/src/tools/path-capability.ts)
- [tools/path-identity.ts](file://packages/agent-modules/permission/src/tools/path-identity.ts)
- [tools/shell-tokenize.ts](file://packages/agent-modules/permission/src/tools/shell-tokenize.ts)
- [tools/safe-command.ts](file://packages/agent-modules/permission/src/tools/safe-command.ts)
- [tools/slow-command-scan.ts](file://packages/agent-modules/permission/src/tools/slow-command-scan.ts)
- [tools/windows-native-delete.ts](file://packages/agent-modules/permission/src/tools/windows-native-delete.ts)
- [tools/powershell-copy-move.ts](file://packages/agent-modules/permission/src/tools/powershell-copy-move.ts)
- [tools/powershell-read-only.ts](file://packages/agent-modules/permission/src/tools/powershell-read-only.ts)
- [tools/rm-shell-rewrite.ts](file://packages/agent-modules/permission/src/tools/rm-shell-rewrite.ts)
- [cloud-gateway.ts](file://packages/agent-modules/permission/src/cloud-gateway.ts)
- [http-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts)
- [in-memory-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts)
- [classifier/dangerous-patterns.ts](file://packages/agent-modules/permission/src/classifier/dangerous-patterns.ts)
- [guard.ts](file://packages/agent-modules/runaway-guard/src/guard.ts)
- [state.ts](file://packages/agent-modules/runaway-guard/src/state.ts)
- [fingerprint.ts](file://packages/agent-modules/runaway-guard/src/fingerprint.ts)
- [signals.ts](file://packages/agent-modules/runaway-guard/src/signals.ts)
- [reminder.ts](file://packages/agent-modules/runaway-guard/src/reminder.ts)
- [replay.ts](file://packages/agent-modules/runaway-guard/src/replay.ts)
- [step-view.ts](file://packages/agent-modules/runaway-guard/src/step-view.ts)
- [service.ts](file://packages/agent-modules/system-reminder/src/service.ts)
- [registry.ts](file://packages/agent-modules/system-reminder/src/registry.ts)
- [envelope.ts](file://packages/agent-modules/system-reminder/src/envelope.ts)
- [todo-state.ts](file://packages/agent-modules/system-reminder/src/todo-state.ts)
- [evolution.ts](file://packages/agent-modules/system-reminder/src/evolution.ts)
- [providers.ts](file://packages/agent-modules/system-reminder/src/providers.ts)
- [dependencies.ts](file://packages/agent-modules/system-reminder/src/dependencies.ts)
- [blocks.ts](file://packages/agent-modules/system-reminder/src/blocks.ts)
- [mcode-tools-master-reminder.ts](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts)
- [plugin-reference.ts](file://packages/agent-modules/system-reminder/src/plugin-reference.ts)
- [permission.ts](file://packages/agent-extension/src/permission.ts)
- [runaway-guard.ts](file://packages/agent-extension/src/runaway-guard.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详细分析](#组件详细分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

本文档系统性梳理仓库中三个安全与治理子系统：**permission（权限审批）**、**runaway-guard（失控守护）** 与 **system-reminder（系统提醒）**。三者分别解决以下问题：

- **permission**：在工具调用执行前，基于规则、内容匹配与云端分类决定允许、询问或拒绝，并把决策原因渲染为多语言用户可读文案。
- **runaway-guard**：按 step 跟踪 Agent 的调用行为，通过指纹与模式检测发现“重复动作 / 轮询 / 错误族 / ABAB 循环”等异常，达到阈值后插入提醒或重放轨迹。
- **system-reminder**：以责任链模式装配多个 Provider，在每个消息发送前组装 `<system-reminder>` 块，支持版本演进、会话级开关与诊断输出。

最后说明这三者如何被 `agent-extension` 注入到执行管道，并给出权限误拒绝、失控过早截断、提醒重复触发三类典型问题的定位思路与日志排查建议。

## 项目结构

三个子系统各自位于独立的 packages 目录下，采用“纯模块 + 宿主适配器”的分层：模块只负责决策与数据编排，运行时耦合全部通过参数传入。

```mermaid
graph TB
    subgraph "permission 子系统"
        PE["PermissionEngine<br/>engine.ts"]
        ER["effective-input.ts"]
        PR["path-resolver.ts"]
        EP["execution-plan.ts"]
        APR["ask-policy.ts"]
        CAR["content-ask-rule.ts"]
        RF["reason-format.ts"]
        LD["locale-detect.ts"]
        CR["conversation-renderer.ts"]
        PHP["plugin-hook-permission-port.ts"]
        LPA["legacy-permission-adapter.ts"]
        CG["cloud-gateway.ts"]
        HCGC["http-cloud-gateway-client.ts"]
        IMCGC["in-memory-cloud-gateway-client.ts"]
        DP["classifier/dangerous-patterns.ts"]
        TOOLS["tools/ 校验集合"]
    end

    subgraph "runaway-guard 子系统"
        RG["guard.ts"]
        ST["state.ts"]
        FP["fingerprint.ts"]
        SIG["signals.ts"]
        RM["reminder.ts"]
        RP["replay.ts"]
        SV["step-view.ts"]
    end

    subgraph "system-reminder 子系统"
        SRSV["service.ts"]
        REG["registry.ts"]
        ENV["envelope.ts"]
        TDS["todo-state.ts"]
        EVL["evolution.ts"]
        PRV["providers.ts"]
        DEP["dependencies.ts"]
        BLK["blocks.ts"]
        MTR["mcode-tools-master-reminder.ts"]
        PRL["plugin-reference.ts"]
    end

    subgraph "agent-extension 注入层"
        AEP["permission.ts"]
        AERG["runaway-guard.ts"]
    end

    AEP --> PE
    AERG --> RG
    PE --> ER
    PE --> PR
    PE --> EP
    PE --> CAR
    PE --> APR
    PE --> CR
    PE --> PHP
    PE --> LPA
    PE --> CG
    CG --> HCGC
    CG --> IMCGC
    CG --> DP
    PE --> TOOLS
    RG --> ST
    RG --> FP
    RG --> SIG
    RG --> RM
    RG --> SV
    RP --> SV
    SRSV --> REG
    SRSV --> ENV
    SRSV --> TDS
    SRSV --> EVL
    SRSV --> PRV
    SRSV --> DEP
    SRSV --> BLK
    SRSV --> MTR
    SRSV --> PRL
```

**图源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)
- [permission.ts:1-80](file://packages/agent-extension/src/permission.ts#L1-L80)
- [runaway-guard.ts:1-60](file://packages/agent-extension/src/runaway-guard.ts#L1-L60)

**节来源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)

## 核心组件

### PermissionEngine：三步审批流程

`PermissionEngine.checkPermission` 是权限子系统的入口。它接收工具名、解析后的输入、上下文以及可选策略，返回一个 `PermissionDecision`。其核心是一个明确的三步决策流：

1. **Step 1 — Reject check（硬拦截，不受 bypass 模式影响）**：先查整工具 deny 规则，再查 MCP 服务端 deny；随后调用注册的 checker；若 checker 返回 deny 则直接拒绝。接着检查整工具 ask 规则、MCP ask 规则；若存在 checker 报错则以 `safetyCheck` 方式询问；交互式工具强制询问；内容级 ask 规则命中即询问；普通安全检查在非 bypass 模式下也询问；checker 的非安全 ask 在非 bypass 下保留。
2. **Step 2 — Allow check（快路径）**：bypass 模式放行；整工具或 MCP 身份 allow 规则放行；checker 返回 allow 直接使用。
3. **Step 3 — Fallback（兜底）**：未注册 checker 时默认放行；已注册但返回 passthrough 时回退为询问，且原因类型为 `noMatchingPermissionRule`。

引擎内部还维护了 `toolName -> ToolPermissionChecker` 的注册表，通过 `registerToolPermissionChecker` / `unregisterToolPermissionChecker` 管理，并在决策前通过 `notifyCheckerDecision` 上报观测指标（是否命中 checker、行为类型、是否应用改写、匹配规则数、是否跳过自动分类），该副作用被包裹在 try/catch 中，确保可观察性不影响最终判定。

此外，引擎提供两条策略路径：`policyOwner === 'core'` 走 `checkPermissionWithCore`（单测一次 checker 后委托 `reducePermissionDecision`），`'engine'` 走显式的三步分支。二者都支持 `mcpRuleSubject` 用于 MCP 服务器级别的规则匹配。

**节来源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [engine.ts:200-559](file://packages/agent-modules/permission/src/engine.ts#L200-L559)

### AskPolicy、ContentAskRule、ReasonFormat、LocaleDetect：询问时机与文案

- **ask-policy.ts**：定义 `AskForApproval` 类型（`on-request` / `on-request-llm` / `never` / `deny`）以及 `modeToAskPolicy`，把 UI/配置侧的 `PermissionMode`（如 `default`、`acceptEdits`、`auto`、`dontAsk`、`bypassPermissions`、`off`）映射为内部策略。同时暴露 `ProposedRule` 接口，携带 `toolName`、`ruleContent`、`defaultScope`、`source`（`engine` 或 `cloud-gateway`），用于 UI 预填“始终允许”或承载云端 LLM 允许的推荐规则。
- **content-ask-rule.ts**：提供 `matchesContentAskRule` 与 `extractToolInputContent`。对于 fs 工具，会提取路径、验证工作目录/家目录、通过 `resolvePathIdentities` 展开符号链接目标，再用 `matchPathRule` 做精确路径匹配而非子串匹配；其他工具回退到命令/URL 的子串匹配。
- **reason-format.ts**：按 `'en'` / `'zh'` 双模板输出用户可见的 `reason` 字符串。模板覆盖行级别拒绝、工作区边界、内部托管路径、会话自有产物、精确写入、临时目录、危险删除、rm 改写、空命令、子命令摘要、规则命中与安全类提示等。`formatSafetyDecisionReason` 会对特定前缀进行直通，避免重复加前缀。
- **locale-detect.ts**：提供粗粒度的语言猜测 `detectTextLocale` / `detectMessagesLocale`，统计 CJK Han 字符占比，>=20% 判为 `zh`，否则至少含拉丁字母则为 `en`，其余 `unknown`。`detectMessagesLocale` 从最新消息往前扫描，最新指令权重最高。`localeOrDefault` 将猜测结果归一化为 `Lang`。

**节来源**
- [ask-policy.ts:1-87](file://packages/agent-modules/permission/src/ask-policy.ts#L1-L87)
- [content-ask-rule.ts:1-60](file://packages/agent-modules/permission/src/content-ask-rule.ts#L1-L60)
- [reason-format.ts:1-200](file://packages/agent-modules/permission/src/reason-format.ts#L1-L200)
- [locale-detect.ts:1-103](file://packages/agent-modules/permission/src/locale-detect.ts#L1-L103)

### ConversationRenderer：云端对话上下文渲染

`conversation-renderer.ts` 实现 `renderConversationContext`，其输出必须与云侧 prompt 期望的字节序列一致。渲染分两段：

- **Recent User Instructions**：最近 N 条用户消息，超过 500 字符的用户消息前后各取 250 字符并用 `...[truncated]...` 拼接；消息间以 `\n---\n` 分隔。
- **Recent Conversation**：混合角色消息，按原顺序输出 `[role] content`。用户消息若在“用户指令”段已出现则去重。工具调用扁平化为 `tool:<name> args=<trunc> result=<trunc>`，非用户消息内容截断至 200 字符并追加 `...`。

该函数是纯函数、无 I/O，DB 读取由调用方完成，便于测试。

**节来源**
- [conversation-renderer.ts:1-152](file://packages/agent-modules/permission/src/conversation-renderer.ts#L1-L152)

### EffectiveInput 与 PathResolver：审批后输入与路径语义

- **effective-input.ts**：`snapshotPermissionEffectiveInput` 把 `originalInput` 与 `rewrittenInput` 合并，并通过 `cloneAndFreeze` 深拷贝后 `Object.freeze`，禁止循环引用、非 JSON-like 原型、访问器属性，保证审批等待期间 executor 拿到的输入不会漂移。`snapshotPermissionInput` 是无改写的完整快照，供 `ExecutionPlan` 一致性校验使用。
- **path-resolver.ts**：`resolvePermissionPath` 在无平台化的前提下解析字面量路径。对 `$` / `` ` `` 判定为环境变量动态路径；对 `?`、`*`、`[` 判定为 glob；处理 MSYS `/cygdrive/x:/...` 与 `/usr`、`/etc` 等挂载差异；识别 Windows 绝对路径与 `~/` 展开，失败时回退为 `dynamic: true, resolution: home`。`context.pathSyntax` 可由受信的 lexer 提供事实，严禁由工具输入填充。

**节来源**
- [effective-input.ts:1-80](file://packages/agent-modules/permission/src/effective-input.ts#L1-L80)
- [path-resolver.ts:1-60](file://packages/agent-modules/permission/src/path-resolver.ts#L1-L60)

### ExecutionPlan：不可变执行计划

`execution-plan.ts` 的 `createPermissionExecutionPlan` 产出不可变的 `ExecutionPlan`，包含 `originalInput`、`effectiveInput`、`intents`、`transforms` 与可选的 `nativeDelete`。关键逻辑：

- 若重写输入带有 recoverable delete marker，则把原始命令作为单条 `opaque` intent 延迟到执行期展开；否则 `inferPermissionCommandIntents` 推断意图。
- `inferPermissionCommandIntents`：对 bash 工具用 `splitCommand` 拆分后逐段推断，支持前置 inert assignment/control-flow；对路径候选生成 filesystem 意图（edit/write/append → write，delete → delete，其他 → read）。
- `validatePermissionExecutionPlan` 严格校验：`intents` 每项为 `isCommandIntent`，`transforms` 每项为 `isExecutionTransform`；`originalInput` 必须等于快照；`effectiveInput` 字段必须完整；`validateTransformConsistency` 保证 transforms 与 intents 一致。校验失败立即抛错，杜绝非法计划进入生产门闸。

**节来源**
- [execution-plan.ts:1-200](file://packages/agent-modules/permission/src/execution-plan.ts#L1-L200)

### tools/ 下校验语义与绕过风险

| 文件 | 校验语义 | 绕过风险 |
| --- | --- | --- |
| `bash-ast.ts` | 对 bash 命令做 AST 解析，用于识别子命令、变量替换与作用域。 | 若 AST 解析失败回退到词法分词，可能丢失深层嵌套语义；需配合 `bash-checker` 的降级逻辑使用。 |
| `bash-checker.ts` | 组合 AST、tokenize、慢命令扫描，输出 `ToolCheckResult`。 | 单一 checker 抛出异常会被引擎捕获转为 ASK，需记录到 checkerError 而非静默放行。 |
| `bash-split.ts` | 将 bash 命令行拆分为语义分段（管道、&&、;、subshell）。 | 仅词法拆分无法处理注释与引号边界，`effective-input` 合并时需确认 `rewrittenInput` 未破坏分段。 |
| `bash-wrapper-unwrap.ts` | 剥离 mavis 包装器外壳，恢复真实命令。 | 包装器层级嵌套过深时可能无法完全还原，导致白名单失效。 |
| `bash-write-target.ts` | 识别 bash 中的写目标路径（重定向、tee、>>、cat > 等）。 | 间接写法（如变量赋值后再重定向）需要上游 token 元数据支持，否则回退为保守问讯。 |
| `fs-checker.ts` | 文件系统中读/写/删操作的权限判断主体。 | 路径 identity 解析失败时退回模糊匹配，可能放宽或收紧。 |
| `fs-input.ts` | 从 edit/write/append/delete 等工具的 input 中提取文件路径。 | 若工具契约变更，输入形状不兼容会导致 `extractFilePath` 返回 undefined。 |
| `path-capability.ts` | 未知工具的通用路径能力推断，作为注册缺省回退。 | 只能做粗略启发，不应作为唯一防线；引擎仍会在 Step 3 回退到 ask。 |
| `path-identity.ts` | 把绝对/相对路径与符号链接目标展开为稳定身份列表。 | 涉及磁盘 IO，跨进程环境需保证 `workingDirectory` 可信；symlink 指向外部的路径需谨慎对待。 |
| `shell-tokenize.ts` | 带元数据的 shell 词法分析（引号、转义、变量）。 | 元数据可能被上层传入的不完整值污染，需在 context 中明确区分受信事实与输入。 |
| `safe-command.ts` | 常用安全命令白名单快速放行路径。 | 白名单本身可被扩写，需随上游依赖同步审计。 |
| `slow-command-scan.ts` | 扫描可能长时间运行的命令模式，标记安全风险。 | 正则匹配可能误报，需结合 `reason-format` 给用户提供清晰说明。 |
| `windows-native-delete.ts` | 识别 Windows 原生删除命令（`del`、`Remove-Item` 等），生成目标列表。 | Shell 别名或包装脚本可绕过字面匹配，应配合 wrapper 展开层一起判断。 |
| `powershell-copy-move.ts` | PowerShell copy/move 的目标与源收集。 | 参数重组（`-Destination` vs `-TargetPath`）需覆盖完整签名，遗漏则退回 ask。 |
| `powershell-read-only.ts` | 判断 PowerShell 调用是否为只读操作。 | 只读判定不完整时不会触发写意图，可能导致敏感写被放行。 |
| `rm-shell-rewrite.ts` | 将 rm 命令改写为可恢复删除（`mavis-trash`），并提供 `readPosixTrashExecution`。 | 改写只在 plan 构建期生效；若上游未携带 rewrittenInput marker，恢复能力缺失。 |

**节来源**
- [execution-plan.ts:1-200](file://packages/agent-modules/permission/src/execution-plan.ts#L1-L200)
- [effective-input.ts:1-80](file://packages/agent-modules/permission/src/effective-input.ts#L1-L80)

### Cloud Gateway 与 Legacy Adapter

- **cloud-gateway.ts**：云端权限网关抽象，统一 `check` 入口与 classify / suggestRule 的出站协议，供 `http-cloud-gateway-client.ts`（HTTP 客户端）与 `in-memory-cloud-gateway-client.ts`（测试/离线内存实现）对接。
- **classifier/dangerous-patterns.ts**：云端分类用的危险模式匹配表，用于对输入内容打标签（例如危险删除、外部写入等）。
- **legacy-permission-adapter.ts**：`evaluateLegacyPermission` 与 `adaptLegacyPermissionResult` 构成 v1/v2 对齐 seam，把旧的 decision 与 checkerResult 转换为新版的 evidence、intents、executionPlan，再交给 `reducePermissionEvaluation`，使存量宿主无需改动即可迁移。

**节来源**
- [legacy-permission-adapter.ts:1-50](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts#L1-L50)
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)

## 架构总览

### 权限审批时序

```mermaid
sequenceDiagram
    participant Host as "宿主 (Host)"
    participant Ext as "PermissionExtension<br/>permission.ts"
    participant Engine as "PermissionEngine<br/>engine.ts"
    participant Checker as "ToolPermissionChecker<br/>tools/"
    participant Plan as "ExecutionPlan<br/>execution-plan.ts"
    participant Core as "Permission Core<br/>permission-core.ts"
    participant Renderer as "ReasonFormat / LocaleDetect"
    participant Cloud as "Cloud Gateway"

    Host->>Ext: before_tool_call(ctx)
    Ext->>Engine: checkPermission(toolName, input, ctx, options)
    Engine->>Engine: Step 1 reject check (deny/ask/safety)
    Engine->>Checker: checkPermissions(...)
    alt checker 正常返回
        Checker-->>Engine: ToolCheckResult
        Engine->>Plan: 如需构建 plan
        Plan-->>Engine: ExecutionPlan
        Engine->>Core: reducePermissionDecision(...)
    else checker 抛错
        Checker-->>Engine: error
        Engine->>Renderer: formatDecisionReason(safetyCheck)
    end
    Engine-->>Ext: PermissionDecision
    alt behavior=allow
        Ext->>Host: 写回 rewrittenInput 并放行
    else behavior=deny
        Ext->>Renderer: formatDecisionReason(deny)
        Ext-->>Host: { block: true, reason }
    else behavior=ask
        Ext->>Host: onAsk(decision, summary)
        Host-->>Ext: PermissionDecision
        Ext-->>Host: 根据回答 map 为 allow/deny/block
    end
    Note over Cloud,Engine: 云端分类在 cloud-gateway 内发生
```

**图源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [engine.ts:200-559](file://packages/agent-modules/permission/src/engine.ts#L200-L559)
- [permission.ts:1-80](file://packages/agent-extension/src/permission.ts#L1-L80)

### 失控守护工作流

```mermaid
flowchart TD
    Start([turn 开始]) --> Observe["guard.observe(ctx, step, shouldRemind)"]
    Observe --> State["stateFor(states, ctx)<br/>stepIndex += 1"]
    State --> Project["projectStep(message, toolResults, state, policies, maxBytes, verifiedProgress, trustedProvenance, blocked)"]
    Project --> View["得到 StepView<br/>detectActionKeys / pollingActionKeys / detectResultKeys / errorFamilyKeys"]
    View --> Threshold{"threshold = shouldRemind ? afterOccurrences : undefined"}
    Threshold --> Decide["observeStep(view, sinks, threshold)"]
    Decide --> Candidates["收集 ReminderCandidates"]
    Candidates --> Preferred{"shouldRemind 为真?"}
    Preferred -->|否| Done([返回 undefined])
    Preferred -->|是| Take["takePreferredReminder(candidates, ctx, state, threshold)"]
    Take --> Remind([返回 Reminder])
    Done --> Finish["finishTurn(ctx) → snapshotTurnSummary"]
    Finish --> Summary([返回 TurnSummary])
```

**图源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [signals.ts:1-60](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L60)

### System Reminder 装配流程

```mermaid
classDiagram
    class SystemReminderService {
        +buildReminder(session, msg, options)
        +getTurnCount(sessionId)
        +onSessionRemoved(sessionId)
        -incrementTurn(sessionId)
        -collector
        -registry
        -logger
        -logCtx
        -config
        -disableSrModels
        -modelSelectionService
    }

    class SystemReminderRegistry {
        +append(name, provider)
        +appendCritical(name, provider)
        +appendFor(frameworkType, name, provider)
        +appendCriticalFor(frameworkType, name, provider)
        +resolve(frameworkType)
        +resolveCritical(frameworkType)
        #defaults
        #perFramework
    }

    class DataCollector {
        +collect(session, msg, turnCount)
        +onSessionRemoved(sessionId)
    }

    class Logger {
        +warn(ctx, msg)
        +info(ctx, msg)
        +error(ctx, msg)
    }

    class ReminderConfig {
        +disableModelPrefixes
    }

    class ModelSelector {
        +resolveForSend(input)
    }

    SystemReminderService --> SystemReminderRegistry : "按 frameworkType 解析 Provider"
    SystemReminderService --> DataCollector : "收集 IO 数据"
    SystemReminderService --> Logger : "日志注入"
    SystemReminderService --> ReminderConfig : "配置接入"
    SystemReminderService --> ModelSelector : "模型预览干跑"
    SystemReminderRegistry ..> Provider : "责任链"
```

**图源**
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)
- [registry.ts:1-60](file://packages/agent-modules/system-reminder/src/registry.ts#L1-L60)
- [dependencies.ts:1-169](file://packages/agent-modules/system-reminder/src/dependencies.ts#L1-L169)

## 组件详细分析

### 组件 A：PermissionEngine 的三步决策与规则落地

`PermissionEngine` 是权限子系统的调度中枢。它把“谁做了检查”（checker）、“规则说了什么”（whole-tool / MCP / content-specific）与“模式是什么”（bypass/allow/deny/ask）解耦开来。

```mermaid
flowchart TD
    S0["checkPermission(toolName, input, context, options)"] --> Owner{"policyOwner?"}
    Owner -->|core| CorePath["checkPermissionWithCore(...)"]
    Owner -->|engine| EnginePath["checkPermissionWithEngine(...)"]
    CorePath --> SingleCall["单次 checker.checkPermissions(...)"]
    SingleCall --> Reduce["reducePermissionDecision(...)"]
    EnginePath --> Step1["Step 1 reject check"]
    Step1 --> S1a["1a 整工具 deny 或 MCP deny?"]
    S1a -->|是| Deny["{behavior:'deny', reason}"]
    S1a -->|否| CheckerTry["try checker.checkPermissions(...)"]
    CheckerTry --> S1d{"checker 返回 deny?"}
    S1d -->|是| Deny
    S1d -->|否| S1b["1b 整工具 ask 或 MCP ask?"]
    S1b -->|是| BashSandbox{"bash 且 sandbox 且 autoAllowBashIfSandboxed?"}
    BashSandbox -->|是| Continue["继续向下"]
    BashSandbox -->|否| Ask1["{behavior:'ask', reason}"]
    Continue --> S1err{"checkerError?"}
    S1err -->|是| AskSafety["{behavior:'ask', type:'safetyCheck'}"]
    S1err -->|否| S1e["1e isInteractiveTool?"]
    S1e -->|是| AskInteractive["{behavior:'ask', type:'safetyCheck'}"]
    S1e -->|否| S1f["1f content-specific ask 或 bypass-immune ask?"]
    S1f -->|命中| AskContent["{behavior:'ask', ...bypassImmune}"]
    S1f -->|否| S1g["1g safetyCheck 且不在 bypass?"]
    S1g -->|是| AskSafetyCheck["{behavior:'ask', type:'safetyCheck'}"]
    S1g -->|否| S1h["1h non-safety ask 且不在 bypass?"]
    S1h -->|是| AskNonSafety["{behavior:'ask', ...}"]
    S1h -->|否| Step2["Step 2 allow check"]
    Step2 --> S2a["2a bypassPermissions?"]
    S2a -->|是| Allow["{behavior:'allow', reason}"]
    S2a -->|否| S2b["2b decideMcpAllow 或 whole-tool/MCP allow?"]
    S2b -->|允许| Allow
    S2b -->|否| S2c{"checker 返回 allow?"}
    S2c -->|是| Allow
    S2c -->|否| Step3["Step 3 fallback"]
    Step3 --> NoChecker{"checker 存在?"}
    NoChecker -->|否| DefaultAllow["默认 allow，原因：未注册 checker"]
    NoChecker -->|是| DefaultAsk["默认 ask，原因：noMatchingPermissionRule"]
```

**图源**
- [engine.ts:200-559](file://packages/agent-modules/permission/src/engine.ts#L200-L559)

**节来源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [engine.ts:200-559](file://packages/agent-modules/permission/src/engine.ts#L200-L559)

### 组件 B：RunawayGuard 的状态机与信号

`createRunawayGuard` 构造的是 turn-local 的检测器与提醒策略，**不持有 Agent、生命周期、宿主 IO、Memory 或持久化**。其对外暴露四个方法：

| 方法 | 作用 |
| --- | --- |
| `observe(ctx, step, shouldRemind)` | 递增 `stepIndex`，提取工具调用 ID，投影为 `StepView`，计算 `threshold`，调用 `observeStep` 收集候选信号，必要时 `takePreferredReminder` 返回首选提醒。 |
| `clearDetectionStreaks(ctx)` | 清空该 run 的检测 streaks。 |
| `markReminderInjected(ctx)` | 标记本轮提醒已注入。 |
| `finishTurn(ctx)` | 通过 `snapshotTurnSummary` 固化本 turn 快照并从 states 移除。 |

`ShadowState`（state.ts）保存了 step 索引、指纹跳过计数、儿童步骤投影计数、提醒标记、每种信号类型的 `MutableSignalStats`（episodeCount、maxOccurrences、first/last stepIndex），以及 action、polling、result、error family、progress 各类 streak 映射与近期动作批次。`newShadowState` 用 `randomBytes(32)` 生成 secret，用于 fingerprint HMAC 密钥隔离。

`fingerprint.ts` 提供 `fingerprintWithinBudget`，使用 `stableSerializeWithinBudget` 做受预算限制的序列化（最大 32 层深度，字符串长度上限），再经 `createHmac('sha256', secret).update(value).digest('base64url')` 生成指纹。这保证了同一条内容在不同运行实例间也能稳定比较，而 secret 隔离防止跨 session 碰撞。

`step-view.ts` 的 `projectStep` 把 message / toolResults 投影为 `StepView`，其中包含 `detectActionKeys`、`pollingActionKeys`、`detectResultKeys`、`errorFamilyKeys`、`remindableErrorFamilyKeys`、`progress` 数组与 `detectActionBatchKey`。`ProgressView` 有三种形态：`observation`（记录 loopKey / progressKey / verifiedProgress / continuousPolling / reminderEligible）、`reset`、`interrupt`。

`signals.ts` 的 `observeStep` 依次更新五类 streak：`exact_action_repeat`（连续检测动作键）、`polling_repeat`（轮询动作键）、`exact_result_repeat`（结果键）、`same_error_family`（错误族，仅对 `remindableErrorFamilyKeys` 计入）、`abab_action_cycle` 与 `unchanged_progress_repeat`。每类更新都通过 `observeRepeatedKeys` 管理 streak，并根据 `remindAfterOccurrences` 是否到达阈值向 `reminderCandidates` 添加信号。`recordMaxOccurrences` 记录历史最大出现次数，用于诊断。

`reminder.ts` 的 `takePreferredReminder` 从候选集中选出优先级最高的提醒（如 exact_action_repeat 优先于 unchanged_progress_repeat），并与 `ctx`、`state`、threshold 一起构造 `Reminder`。

`replay.ts` 的 `replayRunawayGuardTrajectory` 支持把历史轨迹按相同策略重放，输出 `ReplayResult`，用于离线复现与回归测试。

**节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [state.ts:1-136](file://packages/agent-modules/runaway-guard/src/state.ts#L1-L136)
- [fingerprint.ts:1-60](file://packages/agent-modules/runaway-guard/src/fingerprint.ts#L1-L60)
- [signals.ts:1-60](file://packages/agent-modules/runaway-guard/src/signals.ts#L1-L60)
- [step-view.ts:1-60](file://packages/agent-modules/runaway-guard/src/step-view.ts#L1-L60)
- [index.ts:1-26](file://packages/agent-modules/runaway-guard/src/index.ts#L1-L26)

### 组件 C：SystemReminderService 的生命周期与组合装配

`SystemReminderService` 实现了 `EvolutionState`，承担两个职责：一是 turn 计数（`turnCounts`），二是 evolution 状态（`memorySnapshots`、`lastSkillReminderAt`、`nextMemoryReminderAt`、`memoryReminderGap`、`nextSkillReminderAt`、`skillReminderGap`）。

`buildReminder` 的完整链路：

1. 开启耗时统计（当 `withDiagnostic` 为真）。
2. 模型预览：当存在 `disableSrModels` 或 `disableModelPrefixes` 且提供了 `modelSelectionService` 时，先 `resolveForSend({ dryRun: true })` 拿到真正要提交的模型，若命中禁用则设置 `criticalOnly = true`。
3. `incrementTurn` 自增。
4. `collector.collect(session, msg, turnCount)` 收集数据。
5. 若 `data.skillEvolveEnabled` 且命中模型前缀，级联关闭 `skillProposalEnabled`。
6. 若有 activeTodoState，则 `touchTodoStateTurn` 并更新 `lastUpdatedTurn`。
7. 通过 `getEvolutionReminder` 计算 evolution 提醒。
8. 选择 Provider 集合：`criticalOnly` 时走 `resolveCritical`，否则走 `resolve`；再按 `data.systemReminders` 白名单与 `session.reminderAllowlist` 过滤；critical provider 不被 bypass。
9. 逐个执行 Provider，累积 blocks 与 provider 诊断。
10. 用 `wrapSystemReminderBlocks(blocks)` 包成 `<system-reminder>`；`blocks` 为空则返回 `null`。
11. 返回 `{ text, diagnostic }`。

`onSessionRemoved` 清理所有 per-session 状态并委托 `collector.onSessionRemoved`。

**节来源**
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)
- [service.ts:201-261](file://packages/agent-modules/system-reminder/src/service.ts#L201-L261)

### system-reminder 的其他组成

- **registry.ts**：`SystemReminderRegistry` 维护 `defaults` 与 `perFramework` 两张表，提供 `append`、`appendCritical`（即使全量 SR 禁用也运行）、`appendFor`、`appendCriticalFor`，以及 `resolve(frameworkType)`、`resolveCritical(frameworkType)` 两路解析。Provider 按注册顺序执行。
- **envelope.ts**：`wrapSystemReminderBlocks` 把 blocks 用 `<system-reminder>` 与 `</system-reminder>` 包裹，inner blocks 以空行分隔；`unwrapSystemReminder` 做对称裁剪。
- **todo-state.ts**：`summarizeTodoStatuses` 按 status 归类 total/active/completed/cancelled；`updateTodoState` 维护 per-session 的 `lastReminderTurn` 并在 total 为 0 或 active 为 0 时清理记录。
- **evolution.ts**：`getEvolutionReminder` 根据 memory/skill 快照与间隔表决定是否产出 evolution 提醒，由 service 通过 `this` 上的 evolution 状态读写。
- **providers.ts / dependencies.ts / blocks.ts**：`dependencies.ts` 声明 `DataCollector`、`NudgeRegistry`、`Logger`、`LogContext`、`ReminderConfig`、`DateFormatter`、`ModelSelector` 等宿主注入接口；`providers.ts` 导出按框架装配 Provider 的工厂；`blocks.ts` 定义基础块拼装。
- **mcode-tools-master-reminder.ts**：提供 `buildMcodeToolsMasterReminderBlock(enabled)` 与 `withMcodeToolsMasterReminder(...)`，根据 skill 可用性输出完整引导或“不可用”提示，并与既有 envelope 无缝合并。
- **plugin-reference.ts**：`detectPluginReferencesForMessages` 基于 `@Plugin` 引用与能力清单做解析，要求引用必须以空白分隔，避免邮箱与前缀被误判；返回 `EffectivePluginCapabilityInventory` 与 `EffectivePluginToolGroup` 供提醒使用。

**节来源**
- [registry.ts:1-60](file://packages/agent-modules/system-reminder/src/registry.ts#L1-L60)
- [envelope.ts:1-21](file://packages/agent-modules/system-reminder/src/envelope.ts#L1-L21)
- [todo-state.ts:1-40](file://packages/agent-modules/system-reminder/src/todo-state.ts#L1-L40)
- [mcode-tools-master-reminder.ts:1-32](file://packages/agent-modules/system-reminder/src/mcode-tools-master-reminder.ts#L1-L32)
- [plugin-reference.ts:1-40](file://packages/agent-modules/system-reminder/src/plugin-reference.ts#L1-L40)
- [dependencies.ts:1-169](file://packages/agent-modules/system-reminder/src/dependencies.ts#L1-L169)

## 依赖关系分析

```mermaid
graph LR
    subgraph "被 agent-runtime 消费"
        EXT1["agent-extension permission.ts"]
        EXT2["agent-extension runaway-guard.ts"]
    end

    subgraph "permission 内聚依赖"
        E["engine.ts"]
        F["effective-input.ts"]
        R["path-resolver.ts"]
        P["execution-plan.ts"]
        Q["ask-policy.ts"]
        CQ["content-ask-rule.ts"]
        RF["reason-format.ts"]
        LD["locale-detect.ts"]
        CR["conversation-renderer.ts"]
        PH["plugin-hook-permission-port.ts"]
        LA["legacy-permission-adapter.ts"]
        CLG["cloud-gateway.ts"]
    end

    subgraph "runaway-guard 内聚依赖"
        G["guard.ts"]
        S["state.ts"]
        FP["fingerprint.ts"]
        SG["signals.ts"]
        RV["step-view.ts"]
        RL["replay.ts"]
        RD["reminder.ts"]
    end

    subgraph "system-reminder 内聚依赖"
        SV["service.ts"]
        REG["registry.ts"]
        ENV["envelope.ts"]
        TS["todo-state.ts"]
        EV["evolution.ts"]
        PV["providers.ts"]
        DE["dependencies.ts"]
        BL["blocks.ts"]
        MT["mcode-tools-master-reminder.ts"]
        PL["plugin-reference.ts"]
    end

    EXT1 --> E
    E --> F
    E --> R
    E --> P
    E --> CQ
    E --> Q
    EXT2 --> G
    G --> S
    G --> FP
    G --> SG
    G --> RV
    G --> RD
    RL --> RV
    SV --> REG
    SV --> ENV
    SV --> TS
    SV --> EV
    SV --> PV
    SV --> DE
    SV --> BL
    SV --> MT
    SV --> PL
```

**图源**
- [permission.ts:1-80](file://packages/agent-extension/src/permission.ts#L1-L80)
- [runaway-guard.ts:1-60](file://packages/agent-extension/src/runaway-guard.ts#L1-L60)
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)

**节来源**
- [engine.ts:1-200](file://packages/agent-modules/permission/src/engine.ts#L1-L200)
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)

## 性能考虑

- **permission**：`PermissionEngine` 在每一步都有 `logger.debug`，在生产环境下应避免高频打印；`effective-input.ts` 的深拷贝冻结在每次审批都会执行，输入过大时应关注拷贝成本；`conversation-renderer` 只做纯字符串切分，开销极低，瓶颈通常在调用方的消息检索。
- **runaway-guard**：`fingerprintWithinBudget` 受 `maxFingerprintBytes` 限制（默认 16 KiB），序列化深度上限为 32，避免大对象无限膨胀；`state.ts` 中的 Map 会在 `finishTurn` 后释放。`signals.ts` 的 streak 更新是常数时间的增量维护。
- **system-reminder**：`service.ts` 仅在 `withDiagnostic` 时才采集性能；`collectDurationMs` 与 `totalDurationMs` 可用于评估 IO 占比。`modelSelectionService.resolveForSend({ dryRun: true })` 是一次额外调用，应在 `disableSrModels` 非空时才启用。

## 故障排查指南

### 权限误拒绝（本该放行却被拒绝/询问）

**排查思路**

1. 检查是否命中了 `hasWholeToolRule(context, toolName, 'deny')`（Step 1a）或 MCP server deny 规则。
2. 检查 tool checker 自身是否返回 deny；若 checker 抛错，引擎会走 `checkerError` 分支并以 `type: 'safetyCheck'` 询问。
3. 检查 `requiresUserInteraction`（Step 1e）或 `bypassImmune`（Step 1f）是否被意外触发。
4. 检查 `isBypassMode(context)`——只有处于 bypass 模式才会进入 Step 2，其它模式不会。
5. 若最终落入 Step 3，原因是“未注册 checker”或“checker 返回 passthrough”。此时默认 allow（未注册）或 default ask（已注册但未命中规则）。

**日志线索**

- `Checking permission: toolName=... mode=...`（engine.ts 入口 debug）
- `Step 1a/1b/1d/1e/1f/1g/1h`、`Step 2a/2b`、`Step 3`（engine.ts 每一步 debug）
- `Tool permission checker threw an error: toolName=... error=...`（engine.ts）
- `SR injection limited to critical providers`（system-reminder service.ts 中的诊断日志，用于确认 critical-only 是否生效）

**节来源**
- [engine.ts:200-559](file://packages/agent-modules/permission/src/engine.ts#L200-L559)
- [service.ts:201-261](file://packages/agent-modules/system-reminder/src/service.ts#L201-L261)

### Runaway Guard 过早截断（提醒或阻断早于预期）

**排查思路**

1. 检查 `remindAfterOccurrences` 的传值是否小于最小值 3，构造函数会抛错 `must be an integer >= 3`。
2. 查看 `state.signalStats` 中各信号的 `maxOccurrences`，确认是哪个信号最早达到阈值（`exact_action_repeat`、`exact_result_repeat`、`same_error_family`、`abab_action_cycle`、`polling_repeat`、`unchanged_progress_repeat`）。
3. 检查 `shouldRemind` 回调在哪些 turn 返回真——只有返回真的 turn 才使用 `afterOccurrences` 阈值，否则会一直积累但不触发。
4. 检查 `verifiedProgress` 与 `trustedToolProvenance` 是否正确传递；未正确传递时 `verifyMapBestEffort` 会回退，可能导致 progress 维度误判。
5. 使用 `replayRunawayGuardTrajectory` 离线重放轨迹，核对每一步的 `StepView` 键是否与预期一致。

**日志线索**

- `runawayGuardExtension: ${field} must be an integer >= ${minimum}`（guard.ts）
- `Failed to build system reminder sessionId=... err=...`（system-reminder，用于排除 SR 注入失败的干扰）

**节来源**
- [guard.ts:1-80](file://packages/agent-modules/runaway-guard/src/guard.ts#L1-L80)
- [state.ts:1-136](file://packages/agent-modules/runaway-guard/src/state.ts#L1-L136)

### System Reminder 重复触发

**排查思路**

1. 确认 `registry.append` / `appendFor` 是否被重复注册同名 Provider。
2. 检查 `data.systemReminders` 白名单是否包含同一 provider 名多次，或服务端按名字累加输出。
3. 检查 `session.reminderAllowlist` 是否让同一 provider 被重复加入。
4. 查看 `providerDiagnostics[].fired` 与 `output`（通过 `withDiagnostic` 打开），确认每个 provider 是否产生非空 trimmed 输出。
5. 若模型被加入禁用，服务会走 `criticalOnly` 分支并记录 `SR injection limited to critical providers`，此时非 critical provider 的输出将被丢弃。

**日志线索**

- `SR injection limited to critical providers sessionId=... modelKey=... providers=... blocks=...`
- `Failed to build system reminder sessionId=... err=...`

**节来源**
- [service.ts:1-200](file://packages/agent-modules/system-reminder/src/service.ts#L1-L200)
- [service.ts:201-261](file://packages/agent-modules/system-reminder/src/service.ts#L201-L261)

## 结论

三个子系统共同构成了 Agent 执行管道的“守门—监控—提醒”三层防御：

- **permission** 以 `PermissionEngine` 为中心，按 “reject → allow → fallback” 三步确定决策，通过 `effective-input.ts` 冻结审批后输入、`path-resolver.ts` 标准化路径语义、`execution-plan.ts` 产出不可变计划，再通过 `content-ask-rule.ts` / `ask-policy.ts` / `reason-format.ts` / `locale-detect.ts` / `conversation-renderer.ts` 决定何时询问与如何呈现答案，最终经 `plugin-hook-permission-port.ts` 接入扩展、经 `legacy-permission-adapter.ts` 向下兼容、经 `cloud-gateway.ts` 向上送云端分类。
- **runaway-guard** 以 `createRunawayGuard` 构造 turn-local 检测器，用 `state.ts` 的 `ShadowState` 跟踪 step 与 streak，`fingerprint.ts` 生成稳定指纹，`step-view.ts` 提供统一的步骤投影，`signals.ts` 维护六类信号，`reminder.ts` 挑选首选提醒，`replay.ts` 提供离线重放。
- **system-reminder** 以 `SystemReminderRegistry` 的责任链装配多个 provider，`SystemReminderService` 负责 turn 计数、数据收集、模型预览、Provider 过滤与 `<system-reminder>` 包封，`envelope.ts`、`todo-state.ts`、`evolution.ts`、`dependencies.ts`、`providers.ts`、`blocks.ts`、`mcode-tools-master-reminder.ts`、`plugin-reference.ts` 协同完成从数据到文本的全链路。

三者在 `agent-extension` 中通过 `pi.before_tool_call`（权限）、`pi.step_end`（失控守护）与 `SessionBridge.sendMessage` 前钩子（系统提醒）接入执行管道，形成从调用前审批、执行中监控到消息层提醒的闭环。排查问题时应优先依据上述各处的 debug 与诊断日志定位到具体阶段，再对照对应的守卫逻辑收敛原因。