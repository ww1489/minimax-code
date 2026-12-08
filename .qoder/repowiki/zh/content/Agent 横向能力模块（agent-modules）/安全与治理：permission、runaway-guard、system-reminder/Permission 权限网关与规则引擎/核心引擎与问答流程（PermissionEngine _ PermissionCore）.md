# 核心引擎与问答流程（PermissionEngine / PermissionCore）

<cite>
**本文引用的文件**   
- [engine.ts](file://packages/agent-modules/permission/src/engine.ts)
- [permission-core.ts](file://packages/agent-modules/permission/src/permission-core.ts)
- [types.ts](file://packages/agent-modules/permission/src/types.ts)
- [context.ts](file://packages/agent-modules/permission/src/context.ts)
- [effective-input.ts](file://packages/agent-modules/permission/src/effective-input.ts)
- [execution-plan.ts](file://packages/agent-modules/permission/src/execution-plan.ts)
- [ask-policy.ts](file://packages/agent-modules/permission/src/ask-policy.ts)
- [content-ask-rule.ts](file://packages/agent-modules/permission/src/content-ask-rule.ts)
- [conversation-renderer.ts](file://packages/agent-modules/permission/src/conversation-renderer.ts)
- [reason-format.ts](file://packages/agent-modules/permission/src/reason-format.ts)
- [locale-detect.ts](file://packages/agent-modules/permission/src/locale-detect.ts)
- [path-resolver.ts](file://packages/agent-modules/permission/src/path-resolver.ts)
- [fs-input.ts](file://packages/agent-modules/permission/src/tools/fs-input.ts)
- [index.ts](file://packages/agent-modules/permission/src/index.ts)
- [permission-config.ts](file://packages/config/src/permission-config.ts)
</cite>

## 目录

1. [引言：为什么需要工具调用前的审批决策](#引言为什么需要工具调用前的审批决策)
2. [三层模型概览](#三层模型概览)
3. [项目结构与包职责划分](#项目结构与包职责划分)
4. [类型契约：types.ts、context.ts 与 execution-plan.ts 的数据骨架](#类型契约typescontextts-与-execution-plants-data骨架)
5. [PermissionEngine：三步决策流与两条 policyOwner 路径](#permissionengine三步决策流与两条-policyowner-路径)
6. [PermissionCore：reducePermissionDecision 最终归约](#permissioncorereducepermissiondecision-最终归约)
7. [有效输入规范化：effective-input.ts 与 path-resolver.ts](#有效输入规范化effective-inputts-与-path-resolverts)
8. [执行计划：Intent 分类与 recoverable-delete 校验](#执行计划intent-分类-with-recoverable-delete-校验)
9. [是否需要发起用户确认：ask-policy.ts 与 content-ask-rule.ts](#是否需要发起用户确认ask-policysts-与-content-ask-rules)
10. [多语言渲染链：reason-format.ts、conversation-renderer.ts 与 locale-detect.ts](#多语言渲染链reason-formatsconversation-renderers-与-locale-detects)
11. [典型 bash 调用链路示例](#典型-bash-调用链路示例)
12. [配置来源与行为开关](#配置来源与行为开关)
13. [常见问题排查建议](#常见问题排查建议)
14. [结论](#结论)

---

## 引言：为什么需要工具调用前的审批决策

权限子系统负责在 Agent 真正执行 `bash`、`edit`、`write`、`delete` 等工具之前，把一段结构化工具参数翻译成人类可读的决策说明，并在必要时向用户发起“允许 / 拒绝 / 总是允许”的确认。它不直接执行命令或修改文件；真正的执行发生在批准之后的下游阶段，由 `effectiveInput` 和 `ExecutionPlan` 决定最终执行什么。

理解这条主流程时，最关键的三条线是：

1. **决策线**：工具 → 注册检查器 → 规则匹配 → 安全检查 → 回退 → 输出 `PermissionDecision`。
2. **数据线**：原始工具输入被规范化为 `originalInput` 与 `effectiveInput`，并生成意图集合 `intents` 与变换列表 `transforms`。
3. **交互线**：`PermissionBehavior` 中的 `ask` 进入 ask 策略、会话上下文渲染和本地化提示，最终由宿主决定是否真正打断用户。

本文面向初次接触该模块的读者：先给出整体概念图，再逐步落到函数签名、字段含义与分支条件。

**本节未直接分析具体源代码文件。**

---

## 三层模型概览

可以把权限主流程拆成三个层次：

| 层级 | 核心对象 | 主要责任 | 关键输出 |
|---|---|---|---|
| 工具注册表层 | `ToolPermissionChecker` | 实现某个工具的本地审批意见 | `ToolCheckResult` |
| 分发与回退层 | `PermissionEngine` | 选择 owner、注册表查找、三步决策、MCP 规则 | `PermissionDecision` |
| 最终归约层 | `reducePermissionDecision` | Core 路径的最终判定、模式、证据聚合 | `PermissionEvaluation` 相关类型 |

```mermaid
flowchart TD
    ToolCall["工具调用"] --> Engine["PermissionEngine.checkPermission()"]
    Engine --> Owner{"policyOwner"}
    Owner -->|"engine"| StepFlow["三步决策流<br/>Reject → Allow → Fallback"]
    Owner -->|"core"| CoreFlow["先查 checker<br/>再委托 reducePermissionDecision"]
    StepFlow --> Decision["PermissionDecision"]
    CoreFlow --> Decision
    Decision --> AskOrAllow{"behavior"}
    AskOrAllow -->|"allow"| EffectiveInput["effectiveInput + ExecutionPlan"]
    AskOrAllow -->|"deny"| Deny["拒绝执行"]
    AskOrAllow -->|"ask"| Render["渲染消息<br/>ask-policy → conversation → locale"]
    Render --> UserApproval["用户审批"]
```

**图示来源**
- [engine.ts:85-189](file://packages/agent-modules/permission/src/engine.ts#L85-L189)
- [engine.ts:201-500](file://packages/agent-modules/permission/src/engine.ts#L201-L500)
- [permission-core.ts:167-200](file://packages/agent-modules/permission/src/permission-core.ts#L167-L200)

### 两条 policyOwner 路径的历史含义

`policyOwner` 目前只接受 `'engine'` 与 `'core'` 两个值；非法值会立即抛出错误。

- `'core'` 是默认产物路径。它把一次检查封装成一次 `reducePermissionDecision()` 调用，checker 失败、MCP 主体元数据和 rewritten input 都通过 `PermissionCoreDecisionInput` 透明传入。
- `'engine'` 是显式保留的旧回退路径，对应设计文档中 §4.1 的三步决策流程，注释明确它是可预期的降级/回退选项。

将两者区分出来的实际价值是：新代码优先依赖 `core`，而需要保持既有行为边界、逐步验证差异时，再通过 `policyOwner='engine'` 走更透明的老分支。这样不会让历史行为成为无法解释的黑盒。

**本节涉及的文件后续各节均有对应小节说明。**

---

## 项目结构与包职责划分

`permission` 包位于 `packages/agent-modules/permission/src`，通过公共入口统一导出对外契约。

```mermaid
graph TB
    Index["public index.ts"] --> EngineModule["engine.ts"]
    Index --> CoreModule["permission-core.ts"]
    Index --> ContextModule["context.ts"]
    Index --> ExecutionModule["execution-plan.ts"]
    Index --> InputModule["effective-input.ts"]
    Index --> AskModule["ask-policy.ts"]
    Index --> ContentRule["content-ask-rule.ts"]
    Index --> Renderer["conversation-renderer.ts"]
    Index --> ReasonModule["reason-format.ts"]
    Index --> LocaleModule["locale-detect.ts"]
    Index --> ToolsIndex["tools/index.ts"]
    ToolsIndex --> FsInput["tools/fs-input.ts"]
    Index --> ConfigModule["config permission-config.ts"]
```

**图示来源**
- [index.ts:1-216](file://packages/agent-modules/permission/src/index.ts#L1-L216)
- [engine.ts:1-25](file://packages/agent-modules/permission/src/engine.ts#L1-L25)
- [permission-core.ts:1-40](file://packages/agent-modules/permission/src/permission-core.ts#L1-L40)

对外导出的重要能力包括：

- 类型层面：`PermissionDecision`、`DecisionReason`、`ToolCheckResult`、`CandidateScope`、`PathValue`、`CommandIntent`、`ExecutionPlan`。
- 执行层面：`createPermissionExecutionPlan`、`validatePermissionExecutionPlan`。
- 上下文层面：`createToolPermissionContext`。
- 规划层面：`reducePermissionDecision`、`reducePermissionClassifierDecision`、`reducePermissionEvaluation`。
- 交互层面：`modeToAskPolicy`、`renderConversationContext`、`formatDecisionReason`、`detectMessagesLocale`。

**本节重点在包组织关系，不涉及单一函数细节。**

**章节来源**
- [index.ts:1-216](file://packages/agent-modules/permission/src/index.ts#L1-L216)

---

## 类型契约：types.ts、context.ts 与 execution-plan.ts 的数据骨架

### 关键类型语义

| 类型 | 语义 | 使用位置 |
|---|---|---|
| `PermissionBehavior` | 三种行为：`allow`、`deny`、`ask` | 所有决策返回值 |
| `PermissionMode` | `default`、`acceptEdits`、`bypassPermissions`、`auto`、`dontAsk`、`off` | 上下文与工作模式 |
| `PermissionRule` | 一条持久化权限规则，包含来源、行为和匹配值 | 上下文规则数组 |
| `DecisionReason` | 决策原因 discriminated union | 每个 `PermissionDecision` |
| `CandidateScope` / `CandidateScopeGroup` | 用户点击“总是允许”时，从窄到宽的可扩展作用域候选 | `ruleContents` 的配套宽度建议 |
| `PathValue` | 一个文件路径的原始形式、解析结果、是否动态及解析方式 | 文件系统意图 |
| `ToolCheckResult` | 单个工具检查器返回的局部结论 | 注册检查器 |
| `CommandIntent` | 对“要做什么”的结构化描述 | `ExecutionPlan.intents` |
| `ExecutionPlan` | 原始输入、生效输入、意图、转换、nativeDelete 快照 | 最终执行边界 |
| `PermissionModeProfile` | Core 评估时的四件套：interaction、classifier、enforcement、bypass | `PermissionEvaluationInput.mode` |

`PermissionModeProfile` 尤其值得初学者留意：它把“能不能问人”“能不能交给 LLM/classifier”“结果是不是硬门禁”“是否能走 bypass evaluator”这四个正交维度从字符串模式解耦出来，因此 headless 场景可以用 `headless-fail-closed` 替代永远等待用户的交互模式。

**章节来源**
- [types.ts:1-120](file://packages/agent-modules/permission/src/types.ts#L1-L120)
- [permission-core.ts:115-166](file://packages/agent-modules/permission/src/permission-core.ts#L115-L166)

### ToolPermissionContext：上下文字段的完整清单

上下文是一个不可变对象：构造后所有状态必须通过 `applyPermissionUpdate` 产生新的冻结对象。

| 字段 | 含义 | 常见填充方 |
|---|---|---|
| `mode` | 当前权限模式 | 全局配置 |
| `nativeDelete` | 关闭权限层的可恢复删除强制，但仍受普通规则约束 | 配置 |
| `rules` | global + agent + session 合并后的规则 | 规则存储层 |
| `sandboxEnabled` | 沙箱环境是否可用 | 运行时 |
| `autoAllowBashIfSandboxed` | 若开启且沙箱启用，bash 会跳过部分 tool 级 ask 规则 | 运行时 |
| `platform` | 主机平台 | 运行时 |
| `shellFamily` | posix、cmd、powershell 或 unknown | 宿主 |
| `workingDirectory` | 代理会话的工作目录 | 会话 |
| `allowedWorkingPaths` | 除工作目录外额外允许的根路径 | 运行时 |
| `sandboxAllowPaths` | 沙箱允许写入的路径 | 运行时 |
| `trustedExactWritePaths` | 当前 turn 内精确授权写入的路径 | 可信执行所有者 |
| `sessionOwnedReadablePaths` | 当前 Session 拥有的可读目录 | 宿主 |
| `dataDir`、`homeDir` | 运行时数据目录和用户家目录 | 运行时 |
| `isFile` | 保守脚本检查使用的文件探测函数 | 宿主 |
| `agentName`、`sessionId` | 用于 agent 与 session 作用域规则 | 会话 |
| `allowManagedPermissionRulesOnly` | 只显示托管权限规则 | 宿主 |
| `interactiveTools` | 始终视为需要用户交互的工具集合 | 默认包含 `question`，可由宿主扩展 |

**章节来源**
- [context.ts:71-180](file://packages/agent-modules/permission/src/context.ts#L71-L180)
- [context.ts:196-240](file://packages/agent-modules/permission/src/context.ts#L196-L240)
- [context.ts:326-377](file://packages/agent-modules/permission/src/context.ts#L326-L377)

### PathValue 的 resolution 与 dynamic 字段

`PathValue` 不是“已经解析好的绝对路径”，而是一个带有语意的路径声明：

| 字段 | 语义 |
|---|---|
| `raw` | 命令里出现的原始片段 |
| `resolved` | 已解析的结果，可能是 undefined |
| `dynamic` | 变量、反引号、glob 或其他动态语义仍存在时标记为 true |
| `resolution` | 判断为 absolute、relative、home、environment、glob 或 unknown |

当输入形如环境变量展开、glob 表达式或未携带 home 上下文的家目录引用时，`dynamic: true` 就是“这个路径今天不能安全固定为一个静态值”的信号，而不是报错。这一点在写死测试或调试路径问题时很关键。

**章节来源**
- [permission-core.ts:41-60](file://packages/agent-modules/permission/src/permission-core.ts#L41-L60)
- [path-resolver.ts:10-95](file://packages/agent-modules/permission/src/path-resolver.ts#L10-L95)

---

## PermissionEngine：三步决策流与两条 policyOwner 路径

`PermissionEngine` 承担三个基础职责：

1. 维护 `toolName → ToolPermissionChecker` 的注册表。
2. 接收 `checkPermission(toolName, input, context, options)` 并发出 `PermissionDecision`。
3. 通过 `policyOwner` 切换三条老步骤路径与一条 Core 委托路径。

### registerToolPermissionChecker 与 unregisterToolPermissionChecker

注册接口是开放扩展点：任何工具都可以实现 `ToolPermissionChecker.checkPermissions(toolName, input, context)`。返回 `undefined` 表示“我没有意见”；返回含 `passthrough`、`allow`、`deny`、`ask` 的 `ToolCheckResult`，则把相应结论连同 reason、rewrittenInput 一起参与后续决策。

**章节来源**
- [engine.ts:44-90](file://packages/agent-modules/permission/src/engine.ts#L44-L90)

### checkPermission：分发入口

```mermaid
flowchart TD
    Enter["checkPermission(toolName, input, context, options)"] --> ValidateOwner{"policyOwner 合法？"}
    ValidateOwner -->|"否"| ThrowError["抛出 Unknown permission policy owner"]
    ValidateOwner -->|"core"| CorePath["checkPermissionWithCore"]
    ValidateOwner -->|"engine"| EnginePath["checkPermissionWithEngine"]
    CorePath --> DispatchChecker["查询注册 checker"]
    DispatchChecker --> CheckOrFallback{"有 checker？"}
    CheckOrFallback -->|"有"| CallChecker["调用 checker.checkPermissions()"]
    CheckOrFallback -->|"无"| UnknownCapability["decideUnknownToolPathCapabilities"]
    CallChecker --> ReportTrace["notifyCheckerDecision"]
    UnknownCapability --> ReportTrace
    ReportTrace --> Reduce["reducePermissionDecision"]
    EnginePath --> ThreeStep["三步决策流"]
    ThreeStep --> Result["PermissionDecision"]
    Reduce --> Result
```

**图示来源**
- [engine.ts:85-189](file://packages/agent-modules/permission/src/engine.ts#L85-L189)

#### checkPermissionWithCore 的调用顺序

Core 路径的实现非常精简：取出 checker → 捕获异常 → 上报观测结果 → 调用 `reducePermissionDecision()`。它不重复实现三步分支，而是把 checker 的确定性输出当作 `core` 归约器的输入。这意味着 `core` 路径下，工具检查器仍然可以返回 `rewrite`、`bypassImmune`、`skipAutoClassifier`、`candidateScopes` 等结构化信息，并交由 `core` 归约器统一管理。

**章节来源**
- [engine.ts:134-189](file://packages/agent-modules/permission/src/engine.ts#L134-L189)

#### checkPermissionWithEngine：三步决策流的逐行含义

老路径的核心在于“拒绝优先、允许快速、最后才 fallback”。

**Step 1：Reject 检查**

| 子步 | 行为 | 是否可能被 bypass 覆盖 |
|---|---|---|
| 1a | 整个工具命中 deny 规则，或 MCP 服务器 deny 规则 | 否 |
| 1c | 调用注册的 checker，未知工具走 `decideUnknownToolPathCapabilities` | — |
| 1d | checker 返回 `deny` | 否 |
| 1b | 整个工具命中 ask 规则 | 是，但会被 1f/1g 等更严格分支压制 |
| 1e | 工具被标记为需要用户交互 | 否 |
| 1f | checker 返回 `bypassImmune` 的 ask，或内容级 ask 规则命中 | 否 |
| 1g | safetyCheck 触发且不在 bypass 模式 | 是 |
| 1h | checker 返回非 safety 原因的 ask 且不在 bypass 模式 | 否 |

值得注意的是 1c 的错误处理：即使 checker 抛错，也记录日志并把问题转成 `safetyCheck` 类型的 ASK，而不是让权限管线崩溃。这符合“外部检查器失败不应掩盖用户可见风险”的原则。

**Step 2：Allow 快速路径**

1. 处于 `bypassPermissions` 模式且没有更严格的 bypass-immune ask 时放行。
2. MCP allow 或 whole-tool allow 命中。
3. checker 直接返回 `allow`。

**Step 3：Fallback**

这是最容易误判的一步：

- 如果**没有注册**任何 checker，并且没有通用路径能力规则匹配，则**默认允许**。
- 如果**有** checker 但未返回确定结论，则回到 ASK，原因是“没有匹配到权限规则”。

这意味着“忘记注册 checker”不等于“自动拒绝”。对于首次接入的新工具，这是一个有意设计的兼容性行为：系统宁可提醒用户，也不因缺少插件逻辑而意外阻断。

**章节来源**
- [engine.ts:201-500](file://packages/agent-modules/permission/src/engine.ts#L201-L500)

### engine 与 core 的差异小结

| 对比维度 | `policyOwner = 'engine'` | `policyOwner = 'core'` |
|---|---|---|
| 决策实现 | `checkPermissionWithEngine` 内联三步 | `checkPermissionWithCore` 委托 `reducePermissionDecision` |
| 行为透明度 | 每一步都有独立 logger 和分支编号 | 集中归约，规则优先级在 reducer 内定义 |
| checker 失败 | 记录 error 并产出 safetyCheck 的 ASK | 通过 `checkerError` 字段交给 reducer |
| 历史兼容 | 明确保留为显式回退路径 | 作为产品默认路径 |
| 扩展性 | 更适合逐步拆分老分支 | 更容易统一 evidence 和 mode profile |

**章节来源**
- [engine.ts:85-189](file://packages/agent-modules/permission/src/engine.ts#L85-L189)
- [engine.ts:201-500](file://packages/agent-modules/permission/src/engine.ts#L201-L500)

---

## PermissionCore：reducePermissionDecision 最终归约

`reducePermissionDecision` 是 Core 路径的最终归约函数。它接收 `toolName`、`input`、`context`、checker 注册状态、可选 checker 结果以及可选 checker 错误。

它的判定顺序与 engine 的 Step 1 保持一致，但可以理解为同一规则的另一种实现形态：

1. deny 优先：whole-tool deny → MCP deny → subject deny。
2. checker 显式 deny 覆盖 broader ask 规则。
3. 检查 whole-tool ask 规则，支持 sandbox 对 bash 的特殊豁免。
4. MCP/subject ask 规则。
5. 其余规则、mode、交互式工具和安全检查结果由后续 reducer 或调用方继续完成。

`core` 路径把“谁说了算”收敛到一个函数，这对跨进程调用和云端 classifier 很有帮助：只要输入契约稳定，host、daemon 和云端可以复用同样的归约期望。

**章节来源**
- [permission-core.ts:1-40](file://packages/agent-modules/permission/src/permission-core.ts#L1-L40)
- [permission-core.ts:167-200](file://packages/agent-modules/permission/src/permission-core.ts#L167-L200)

### DecisionReason 的语义家族

`DecisionReason` 不是单数字符串，而是带 type 的结构体。常见变体包括：

| type | 典型含义 |
|---|---|
| `rule` | 由 `PermissionRule` 直接决定 |
| `safetyCheck` | 安全检查、checker 错误、无规则匹配、交互式工具等 |
| `workingDirectory` | 文件在工作区内被允许或请求确认 |
| `internalWhitelist` | 内部托管路径 |
| `sessionOwnedReadablePath` | Session 自有运行产物 |
| `trustedExactWritePath` | 可信精确写入 |
| `tempDirectory` | 临时目录 |
| `sandbox` | 沙箱白名单路径 |
| `mode` | 被模式放行，例如 off 或 bypassPermissions |
| `pathValidation` | 文件路径非法 |
| `dangerousRemoval` | 危险删除目标 |
| `subcommandResults` | bash 子命令分组结果 |
| `rmRewrite` | rm 被改写为可恢复删除 |
| `recoverableDeleteRewrite` | 可恢复删除重写 |

这种结构使上层既能渲染自然语言，也能程序化筛选“这条拒绝到底是因为路径越界还是因为 dangerous removal”。

**章节来源**
- [types.ts:52-88](file://packages/agent-modules/permission/src/types.ts#L52-L88)

---

## 有效输入规范化：effective-input.ts 与 path-resolver.ts

### effective-input.ts 只做一件事：安全隔离输入

这个模块的名字容易被误解。它并不识别 `bash` 还是 `grep`，它的真实职责是：

1. 把原始输入与 checker 返回的 `rewrittenInput` 做浅层枚举属性合并。
2. 禁止访问器 getter/setter。
3. 禁止循环引用。
4. 禁止带原型链的非纯数据对象。
5. 深拷贝后立即 `Object.freeze`。

这样做的原因是：审批可能在提交后才真正被执行；如果没有 snapshot，上游或下游可能在审批期间继续修改同一个对象，导致“批准的输入”和“真正执行的输入”不一致。`snapshotPermissionEffectiveInput(originalInput, rewrittenInput)` 是这段语义的唯一出口。

**章节来源**
- [effective-input.ts:1-91](file://packages/agent-modules/permission/src/effective-input.ts#L1-L91)

### extractToolInputContent：按工具形状提取展示内容

content-ask-rule 暴露的 `extractToolInputContent(toolName, input)` 才是“识别不同工具结构”的位置：

| 工具类别 | 提取策略 |
|---|---|
| 文件系统类 | 用 `extractFilePath`，优先 `filePath`/`file_path`/`path` |
| `bash` | 取字符串 `command` |
| 其他带 url 的工具 | 取 `url` |
| 其它 | 返回 undefined，由上游 fallback 为 JSON 摘要 |

注意一个容易踩坑的细节：FS 工具会先排除 `pattern`/`paths` 这类“描述匹配内容”的字段，因为它们不是实际执行路径。

**章节来源**
- [content-ask-rule.ts:41-60](file://packages/agent-modules/permission/src/content-ask-rule.ts#L41-L60)
- [fs-input.ts:1-50](file://packages/agent-modules/permission/src/tools/fs-input.ts#L1-L50)

### path-resolver.ts 的解析顺序

`resolvePermissionPath(raw, context, shell)` 按如下顺序判断：

1. 存在 `$`、反引号 → `dynamic: true，resolution: 'environment'`。
2. 存在 `?`、`*`、`[` → `dynamic: true，resolution: 'glob'`。
3. Windows + POSIX shell 下的 MSYS 驱动挂载，转为 `win32:` 前缀绝对路径；裸 `/usr` 等形式仍保持 `unknown`。
4. Windows 绝对路径，`resolution: 'absolute'`。
5. `~` 或 `~/`，结合 `homeDir` 解析，否则保留 `dynamic: true`。
6. 原生绝对路径。
7. cmd/powershell 或工作目录本身是 Windows 风格时的相对路径解析。
8. 普通相对路径。

**章节来源**
- [path-resolver.ts:10-95](file://packages/agent-modules/permission/src/path-resolver.ts#L10-L95)

---

## 执行计划：Intent 分类与 recoverable-delete 校验

### createPermissionExecutionPlan 的四个产出品

| 字段 | 含义 |
|---|---|
| `originalInput` | 决策时刻的原始工具输入快照 |
| `effectiveInput` | 最终可能执行的输入，可能含可恢复删除标记 |
| `intents` | 一组 CommandIntent |
| `transforms` | 需要落地的执行期变换 |
| `nativeDelete` | 决策时 captured 的 nativeDelete 标志 |

如果 `rewrittenInput` 中包含 posix trash marker，计划会把原本的多命令 bash 拆成一个 `opaque` intent，理由是“shell 在真正执行时才展开可恢复删除参数”。这是一种防御性设计：防止在权限阶段过早把未展开的命令当成固定指令进行路径匹配。

**章节来源**
- [execution-plan.ts:46-95](file://packages/agent-modules/permission/src/execution-plan.ts#L46-L95)

### Intent 的四种 main branch

`inferPermissionCommandIntents` 按以下顺序判断：

```mermaid
flowchart TD
    Start(["inferPermissionCommandIntents"]) --> IsBash{"toolName === 'bash'？"}
    IsBash -->|"是"| SplitCommand["splitCommand(command)"]
    SplitCommand --> BashSegment["逐段 inferBashSegmentIntent"]
    BashSegment --> ResolveRm{"是否为 rm？"}
    ResolveRm -->|"是"| FilesystemDelete["filesystem delete 意图"]
    ResolveRm -->|"否"| Tokenize["shellTokenize"]
    Tokenize --> ScriptIntent{"解释器是否在已知列表中？"}
    ScriptIntent -->|"是"| Script["script 意图"]
    ScriptIntent -->|"否"| NetworkIntent{"curl/wget？"}
    NetworkIntent -->|"是"| Network["network 意图"]
    NetworkIntent -->|"否"| Execute["execute 意图"]
    IsBash -->|"否"| PathCandidates["提取 filePath / file_path / path / pattern / paths"]
    PathCandidates --> HasPath{"有候选路径？"}
    HasPath -->|"是"| FileSystem["filesystem read/write/delete"]
    HasPath -->|"否"| Opaque["opaque 意图"]
```

**图示来源**
- [execution-plan.ts:96-155](file://packages/agent-modules/permission/src/execution-plan.ts#L96-L155)
- [execution-plan.ts:186-235](file://packages/agent-modules/permission/src/execution-plan.ts#L186-L235)

四种意图的具体含义：

| kind | action/字段 | 语义 |
|---|---|---|
| `filesystem` | `action`、`paths`、可选 `recursive`、`force` | 读、写或删除一组路径 |
| `execute` | `argv`、`dynamic` | 不确定能力，按 shell 命令行执行 |
| `network` | `targets`、可选 `method` | curl 或 wget 的目标地址 |
| `script` | `interpreter`、`path`、`dynamic` | 已知的解释器脚本调用 |
| `opaque` | `raw`、`reason` | 无法识别能力时使用 |

`dynamic` 在这里有两重用途：一是 execute/network/script 命令中若命令本身包含变量或 glob，整体被视为动态；二是 `PathValue.dynamic` 表示该具体路径仍可能随环境变化。两层 dynamic 共同构成了“静态批处理 + 动态分支”的权限评估基础。

### transform 与一致性校验

`validateTransformConsistency` 是保护执行侧不被偷换输入的关键守卫：

- 如果是 `recoverable-shell-delete`，则要求 launcher 指向 mavis-trash、marker 存在、命令结构被正确改写，且非 mavis-trash 字段与原输入一致。
- 如果是 `recoverable-delete`，则要求 effective input 确实包含待删文件目标、transform target 集与 delete intent 路径集合相同。
- 任何 “original 到 effective 变了但没有 declare transform” 的情况都会直接抛错。

这种“变更必须显式声明”的设计，使 recoverable-delete 不再只是业务逻辑，而是一条可审计的执行契约。

**章节来源**
- [execution-plan.ts:156-410](file://packages/agent-modules/permission/src/execution-plan.ts#L156-L410)
- [execution-plan.ts:410-573](file://packages/agent-modules/permission/src/execution-plan.ts#L410-L573)

---

## 是否需要发起用户确认：ask-policy.ts 与 content-ask-rule.ts

### modeToAskPolicy：把配置模式翻译为内部审批策略

`PermissionMode` 是给 UI 和配置文件用的 wire string；`AskForApproval` 是引擎内部分支使用的策略：

| PermissionMode | AskForApproval |
|---|---|
| `bypassPermissions`、`off` | `never` |
| `auto` | `on-request-llm` |
| `dontAsk` | `deny` |
| `default`、`acceptEdits` | `on-request` |

`acceptEdits` 是“默认 + 预置编辑/写入 allow 规则”的配置别名，运行时仍把它当成 default 处理。这个分离保证了 UI 的按钮文案和后端的行为判断可以独立演进。

`ProposedRule` 则是“允许时附带的一条建议规则”结构，包含工具名、ruleContent、默认持久化范围和来源。它可以来自 engine，也可以来自 cloud-gateway 的 allow verdict。

**章节来源**
- [ask-policy.ts:1-87](file://packages/agent-modules/permission/src/ask-policy.ts#L1-L87)

### matchesContentAskRule：内容级 ask 规则如何匹配

这个函数的职责与 host 的 ASK/mode 门控完全分开：它只判断 `context.rules` 中是否存在针对当前输入的 ask 内容规则。

其分支逻辑为：

1. 先用 `extractToolInputContent` 取得内容片段；取不到就直接返回 undefined。
2. 若是 FS 工具：
   - 用 `toolActionForFsTool` 得出 read 或 write；
   - 过滤 `ruleBehavior === 'ask'` 且 ruleTool 等于工具名或 umbrella 工具名的规则；
   - 用 `validatePath` 校验 workdir/home；
   - 用 `resolvePathIdentities` 同时考虑符号链接与实际绝对路径；
   - 用 `matchPathRule` 对每个 target 做路径匹配。
3. 若不是 FS 工具：
   - 走已有的命令/URL 匹配，即检查 `inputContent.includes(rule.ruleValue.ruleContent)`。

FS 分支特别强调“不使用子串匹配”，因为路径级别的误匹配代价远高于命令关键字匹配。

**章节来源**
- [content-ask-rule.ts:12-60](file://packages/agent-modules/permission/src/content-ask-rule.ts#L12-L60)

### 两种 classification 语义

`PermissionEvidence` 中定义了 classifier 相关的三类事件：

| kind | 含义 |
|---|---|
| `classifier-eligible` | 满足送到 classifier 的条件 |
| `classifier-ineligible` | 明确不送 classifier |
| `classifier-result` | classifier 返回了行为结论 |

这一组枚举使得 permission 层不仅能回答“要不要问人”，还能解释“为什么这次不问 LLM 而直接走本地规则，或为什么决定交给 LLM 补充判断”。

**章节来源**
- [permission-core.ts:93-114](file://packages/agent-modules/permission/src/permission-core.ts#L93-L114)

---

## 多语言渲染链：reason-format.ts、conversation-renderer.ts 与 locale-detect.ts

这条渲染链解决的是同一个问题：**如何让一个机器生成的决策变成用户愿意读的提示。**

```mermaid
flowchart LR
    Decision["DecisionReason"] --> Format["reason-format.formatDecisionReason"]
    Format --> Lang{"localeOrDefault"}
    Lang -->|"zh"| ZhTemplate["中文模板"]
    Lang -->|"en"| EnTemplate["英文模板"]
    Messages["最近用户消息"] --> Detect["locale-detect.detectMessagesLocale"]
    Detect --> Lang
    Decision --> Conversation["conversation-renderer.renderConversationContext"]
    Conversation --> TextBlock["文本段落"]
    TextBlock --> CloudApi["云网关 conversation_context"]
```

**图示来源**
- [reason-format.ts:12-160](file://packages/agent-modules/permission/src/reason-format.ts#L12-L160)
- [conversation-renderer.ts:55-152](file://packages/agent-modules/permission/src/conversation-renderer.ts#L55-L152)
- [locale-detect.ts:18-103](file://packages/agent-modules/permission/src/locale-detect.ts#L18-L103)

### reason-format.ts

它维护了一组以语言为键的模板表，包括：

- `ACTION_LABEL`：已允许、需要确认、已拒绝。
- `SOURCE_LABEL`：global/agent/session 的中英文标签。
- `MODE_OFF_REASON`、`MODE_BYPASS_REASON`：模式放行原因。
- `SANDBOX_REASON`、`EMPTY_BASH_REASON`、`UNKNOWN_REASON` 等。

它还实现了 `formatSafetyDecisionReason` 的幂等保护：如果 description 本身已经是以这些模板开头的安全提示，就不会再叠加一层前缀，从而避免重复的“已允许：已允许：...”现象。

### conversation-renderer.ts

这个模块的输入不是数据库，而是两批消息数组：

1. `latestUserMessages`：最新用户指令，渲染为“Recent User Instructions”，用户消息超过 500 字符时截取头尾并用 `...[truncated]...` 连接。
2. `recentMessages`：混合 role 对话，渲染为“Recent Conversation”，并去重已经在“指令”段出现的 user 消息 id。

tool call 被展平为 `tool:<name> args=... result=...` 的扁平字符串，assistant/system/tool 正文最多保留 200 字符。这是云网关 API 约定的字节级格式，不能随意美化。

### locale-detect.ts

它不是一个完整的语言检测器，而是一个粗粒度的二进制信号：

- 统计最新用户消息中的 CJK Han 字符比例。
- 若非空白字符中 Han 比例 ≥ 20%，返回 `zh`。
- 否则出现拉丁字母就返回 `en`。
- 空消息或只有标点数字返回 `unknown`。

设计者特意选择了较低的阈值，因为“最新的用户指令比历史长尾更能反映本次任务的语言偏好”。同时明确声明：遇到其他语言一律视为 `unknown`，调用方默认英文以保持向后兼容。

**章节来源**
- [reason-format.ts:1-160](file://packages/agent-modules/permission/src/reason-format.ts#L1-L160)
- [conversation-renderer.ts:1-152](file://packages/agent-modules/permission/src/conversation-renderer.ts#L1-L152)
- [locale-detect.ts:1-103](file://packages/agent-modules/permission/src/locale-detect.ts#L1-L103)

---

## 典型 bash 调用链路示例

下面这条链路展示了从一次 `bash` 工具调用走到用户确认的完整过程。

```mermaid
sequenceDiagram
    participant Caller as "工具调用方"
    participant Engine as "PermissionEngine"
    participant Checker as "bash 检查器"
    participant Plan as "execution-plan"
    participant Rules as "content-ask-rule"
    participant Core as "reducePermissionDecision"
    participant Policy as "ask-policy"
    participant Render as "reason/format + conversation"
    participant User as "用户界面"

    Caller->>Engine: checkPermission("bash", { command }, ctx, options)
    Engine->>Engine: 判断 policyOwner
    alt policyOwner === 'core'
        Engine->>Checker: checkPermissions(...)
        Checker-->>Engine: ToolCheckResult 或 undefined
        Engine->>Core: reducePermissionDecision(...)
    else policyOwner === 'engine'
        Engine->>Engine: Step 1 reject
        Engine->>Checker: checkPermissions(...)
        Engine->>Rules: matchesContentAskRule(...)
        Engine->>Engine: Step 2 allow / Step 3 fallback
    end
    Engine->>Plan: createPermissionExecutionPlan(input)
    Plan->>Plan: inferPermissionCommandIntents(bash)
    Plan-->>Engine: ExecutionPlan
    Engine-->>Caller: PermissionDecision
    alt behavior === 'ask'
        Caller->>Policy: modeToAskPolicy(ctx.mode)
        Policy-->>Caller: on-request / never / deny / on-request-llm
        Caller->>Render: formatDecisionReason + renderConversationContext
        Render-->>User: 多语言审批提示
        User-->>Caller: 用户审批结果
    else behavior === 'allow'
        Caller->>Plan: validatePermissionExecutionPlan
        Plan-->>Caller: effectiveInput + transforms
    else behavior === 'deny'
        Caller-->>User: 显示拒绝原因
    end
```

**图示来源**
- [engine.ts:85-189](file://packages/agent-modules/permission/src/engine.ts#L85-L189)
- [engine.ts:201-500](file://packages/agent-modules/permission/src/engine.ts#L201-L500)
- [execution-plan.ts:46-155](file://packages/agent-modules/permission/src/execution-plan.ts#L46-L155)
- [content-ask-rule.ts:12-60](file://packages/agent-modules/permission/src/content-ask-rule.ts#L12-L60)
- [ask-policy.ts:30-60](file://packages/agent-modules/permission/src/ask-policy.ts#L30-L60)

### 逐步说明

1. **工具调用**：调用方传入 tool name、原始 input 和 `ToolPermissionContext`。
2. **owner 选择**：若 `policyOwner` 不合法，`checkPermission()` 直接报错，不会进入任何模糊分支。
3. **checker 调用**：Core 路径中，`checkPermissionWithCore` 先拿 checker，找不到就用 `decideUnknownToolPathCapabilities`；错误被捕获后上报并传入 reducer。
4. **规则拒绝优先**：deny 规则在所有 allow/fallback 之前短路返回。
5. **内容 ask 规则**：`matchesContentAskRule` 对 bash/command/url 提取内容并对 FS 路径做 identity 展开。
6. **执行计划**：`createPermissionExecutionPlan` 判断是否为 bash，解析命令段，推断 filesystem、execute、network、script 或 opaque 意图。
7. **ask 策略**：`modeToAskPolicy` 把 default/auto/dontAsk/off/bypassPermissions 转换成 ask 行为的控制词。
8. **渲染**：`formatDecisionReason` 根据 `DecisionReason.type` 挑模板，`renderConversationContext` 拼近期指令块，`detectMessagesLocale` 决定 zh/en。
9. **用户审批**：宿主拿到 `PermissionDecision` 后，对 ask 展示审批界面；批准后下游再注入 `effectiveInput` 并执行。

**章节来源**
- [engine.ts:85-500](file://packages/agent-modules/permission/src/engine.ts#L85-L500)
- [execution-plan.ts:46-235](file://packages/agent-modules/permission/src/execution-plan.ts#L46-L235)

---

## 配置来源与行为开关

### config 包的 permission-config.ts

配置入口位于 `packages/config/src/permission-config.ts`，暴露 `parsePermissionConfig`、`PermissionConfig` 和默认值。

| 配置项 | 默认值 | 语义 |
|---|---|---|
| `policyOwner` | `'core'` | 最终确定的策略拥有者，`engine` 是显式回退 |
| `storageWriteVersion` | `2` | 磁盘权限文件格式，阅读器兼容 v1/v2 |
| `classifierTimeoutMs` | `60_000` | auto 模式 classifier 基线超时，低于 5000 静默回退默认值 |
| `userConfirmationEnabled` | `true` | 标准构建允许创建用户确认；headless 可禁用以避免无限等待 |
| `nativeDelete` | `false` | 是否改用所选 shell 的原生删除而不强制可恢复删除 |

值得注意的是 `policyOwner` 的回退策略：非 `'engine'` 也非 `'core'` 的值会被静默改为 `'engine'`，而不是原样透传。这是一种容错设计，避免坏配置直接导致 runtime 抛错。

**章节来源**
- [permission-config.ts:1-98](file://packages/config/src/permission-config.ts#L1-L98)

### 模式与 Profile 的关系

`PermissionModeProfile` 是 `core` 评估阶段的四件套，虽然定义在 `permission-core.ts` 而非 config 包，但它正是配置模式落到实际执行边界的桥梁：

| 字段 | 取值 | 副作用 |
|---|---|---|
| `interaction` | `ask` / `neverAsk` / `headless-fail-closed` | headless 无审批通道时应 fail-closed |
| `classifier` | `allowed` / `forbidden` | 能否交给 LLM/classifier 补充判断 |
| `enforcement` | `strict` / `off` | off 时权限层不阻断执行 |
| `bypass` | `allowed` / `forbidden` | 允许走 bypass evaluator，不等于跳过 host safety |

这里最值得记住一句话：`interaction` 和 `classifier` 是“询问人和问 AI 的门”，`enforcement` 是“结果是否真能拦住执行”，`bypass` 是“是否允许 bypass 评估器介入”。它们不是并列的三个开关，而是四层组合。

**章节来源**
- [permission-core.ts:115-166](file://packages/agent-modules/permission/src/permission-core.ts#L115-L166)

### 交互层与 Host Port

`index.ts` 把 host-port 面单独导出，包括 `configurePermissionHost`、`resetPermissionForTesting`、`getPermissionPrompt`、`MessageStorePort`、`PermissionRequestStore` 等。这说明 permission 包自身不做 UI 渲染、也不直接连数据库，它只输出清晰的契约：

- 我要一个 prompt；
- 我想提交一条 `PermissionUpdate`；
- 我想知道是否有已存在的审批请求；
- 我要最新用户消息来做语言检测和云网关上下文渲染。

**章节来源**
- [index.ts:160-216](file://packages/agent-modules/permission/src/index.ts#L160-L216)

---

## 常见问题排查建议

### 权限被误拒绝

排查顺序建议：

1. 看 `PermissionDecision.reason.type`。如果是 `rule`，说明整条 deny 规则命中；如果是 `pathValidation`，说明路径解析失败。
2. 检查 `context.rules` 中是否存在整个工具级别的 deny 规则，因为它在 Step 1a 和 Core deny 分支最先短路。
3. 检查 MCP server 级别 deny 规则。toolName 以 `mcp__` 开头时会触发 server 级匹配。
4. 若原因来自 `safetyCheck`，再看它是否由 checker 抛错引起——这类错误会在 engine 路径中被包装成 ASK，而不是直接 block。

**章节来源**
- [engine.ts:201-260](file://packages/agent-modules/permission/src/engine.ts#L201-L260)
- [types.ts:52-88](file://packages/agent-modules/permission/src/types.ts#L52-L88)

### bypass 模式误生效

如果某些操作“看起来不应该被绕过，却放行了”，重点关注以下几点：

1. `context.mode` 是否为 `bypassPermissions`。
2. 该 decision 是否设置了 `bypassImmune: true`。bypass-immune 的规则只在 Step 1 分支中生效，之后才被 Step 2 的 bypass 短路所限制。
3. 如果 checker 没有设置 `bypassImmune`，而它返回的是非 safety 的 ask，则在普通模式下会被保留；一旦进入 `bypassPermissions`，非 immune 的 ask 会被允许。
4. 检查 `nativeDelete` 是否开启。它关闭的是“可恢复删除”强制机制，并不意味着全部权限检查失效。

**章节来源**
- [engine.ts:295-380](file://packages/agent-modules/permission/src/engine.ts#L295-L380)
- [types.ts:121-166](file://packages/agent-modules/permission/src/types.ts#L121-L166)
- [context.ts:365-377](file://packages/agent-modules/permission/src/context.ts#L365-L377)

### headless 下的 fail-closed 与永远等待

Headless 环境没有即时用户界面，若 `userConfirmationEnabled` 被关闭，ASK 请求通常不应进入阻塞等待；正确的做法是使用 `Interaction: headless-fail-closed`，配合 `enforcement: strict` 或直接 deny。

排查时还应确认：

1. 云网关 classifier 是否可用，或者 `shouldUseCloudClassify` 是否返回 false。
2. `classifierTimeoutMs` 是否被设置成远低于 5000，此时会静默退回默认值而不是报错。
3. `modeToAskPolicy` 返回的是 `never` 还是 `on-request-llm`；前者不会发审批请求，后者仍可能产生网络调用。

**章节来源**
- [permission-config.ts:31-50](file://packages/config/src/permission-config.ts#L31-L50)
- [ask-policy.ts:20-60](file://packages/agent-modules/permission/src/ask-policy.ts#L20-L60)

### effectiveInput 与原 input 不一致

如果发现“批准的命令和真正执行的命令不同”，应先检查是否有 `rewrittenInput`。可恢复删除、Windows 原生删除、POSIX trash marker 都可能改命令；但这些改动必须经过 `validatePermissionExecutionPlan` 的一致性校验。若看到 `Permission execution plan changed input without a declared transform`，说明有效输入改了却没有声明 transform，属于实现或上游装配问题，而不是正常的审批放行。

**章节来源**
- [execution-plan.ts:156-260](file://packages/agent-modules/permission/src/execution-plan.ts#L156-L260)
- [effective-input.ts:1-91](file://packages/agent-modules/permission/src/effective-input.ts#L1-L91)

### 国际化提示不符合预期

若中文提示没出现：

1. 检查传给渲染层的用户消息是否真的包含足够汉字符号，因为 Han 比例必须 ≥ 20%。
2. 确认没有先一步把 description 改成英文。
3. 检查 `formatSafetyDecisionReason` 是否在描述上已经加了前缀，导致模板再次拼接。
4. 检查 `recentMessages` 中是否混入 assistant/tool 消息——locale detector 假设传入的是 USER 消息或至少由调用方提前过滤。

**章节来源**
- [locale-detect.ts:36-103](file://packages/agent-modules/permission/src/locale-detect.ts#L36-L103)
- [reason-format.ts:116-160](file://packages/agent-modules/permission/src/reason-format.ts#L116-L160)
- [conversation-renderer.ts:55-152](file://packages/agent-modules/permission/src/conversation-renderer.ts#L55-L152)

### 新增 DecisionReason 却编译不过

`reason-format.ts` 的模板表是按语言 × 原因类型组织的。新增 `DecisionReason` 变体后，若没有在模板表中提供对应条目，TypeScript 会在模板访问处报错。这是有意设置的完整性护栏：遗漏即编译失败，不可能悄悄输出占位文本。

**章节来源**
- [reason-format.ts:1-30](file://packages/agent-modules/permission/src/reason-format.ts#L1-L30)

---

## 结论

`PermissionEngine` 与 `PermissionCore` 共同构成了一次工具调用前审批决策的主干：

- `ToolPermissionChecker` 只回答自己最擅长的工具“我怎么看这条调用”。
- `PermissionEngine` 把注册表查询、deny 短路、ask 规则、安全检查、bypass 模式和 fallback 整理成可追踪的三步决策，并通过 `policyOwner` 保留清晰的历史回退路径。
- `reducePermissionDecision` 把同一套规则语义收敛到 Core 归约器，使 host、local daemon 和 cloud-gateway 可以共用稳定的输入契约。
- `effective-input.ts` 和 `path-resolver.ts` 保证“批准的输入”不会被下游偷偷替换，并为 FS 路径提供 raw/resolved/dynamic/resolution 四类语义。
- `execution-plan.ts` 把命令解释成 filesystem / execute / network / script / opaque 意图，并用一致性校验守护 recoverable-delete 的执行契约。
- `ask-policy.ts` 和 `content-ask-rule.ts` 把配置中的 PermissionMode 翻译成是否提问、何时提问、以及内容规则是否命中。
- `reason-format.ts`、`conversation-renderer.ts`、`locale-detect.ts` 形成一条从结构化决策到用户可读多语言提示的端到端链路。
- `permission-config.ts` 与 `PermissionModeProfile` 把顶层开关拆成 `policyOwner`、`userConfirmationEnabled`、`classifierTimeoutMs`、`nativeDelete`、`interaction`、`classifier`、`enforcement`、`bypass`，让初学者可以从一个维度开始理解，而不是同时面对一屏布尔开关。

对于第一次阅读这段代码的人，建议按以下顺序深入：

1. 先看 `checkPermission` 的两个 owner 分支，记住“deny 最快、allow 次之、fallback 最慢”的主节奏。
2. 再看 `createPermissionExecutionPlan`，理解 original → effective、intents、transforms 三者的边界。
3. 接着看 `matchesContentAskRule`，理解 FS 工具和命令工具的不同匹配策略。
4. 最后看渲染链，确认 DecisionReason 如何变成最终显示给用户的句子。

**本节为总结性内容，不直接分析具体源代码文件。**