# Permission 权限网关与规则引擎

<cite>
**本文档引用的文件**
- [engine.ts](file://packages/agent-modules/permission/src/engine.ts)
- [types.ts](file://packages/agent-modules/permission/src/types.ts)
- [context.ts](file://packages/agent-modules/permission/src/context.ts)
- [effective-input.ts](file://packages/agent-modules/permission/src/effective-input.ts)
- [path-resolver.ts](file://packages/agent-modules/permission/src/path-resolver.ts)
- [permission-core.ts](file://packages/agent-modules/permission/src/permission-core.ts)
- [execution-plan.ts](file://packages/agent-modules/permission/src/execution-plan.ts)
- [ask-policy.ts](file://packages/agent-modules/permission/src/ask-policy.ts)
- [content-ask-rule.ts](file://packages/agent-modules/permission/src/content-ask-rule.ts)
- [reason-format.ts](file://packages/agent-modules/permission/src/reason-format.ts)
- [conversation-renderer.ts](file://packages/agent-modules/permission/src/conversation-renderer.ts)
- [locale-detect.ts](file://packages/agent-modules/permission/src/locale-detect.ts)
- [host-ports.ts](file://packages/agent-modules/permission/src/host-ports.ts)
- [plugin-hook-permission-port.ts](file://packages/agent-modules/permission/src/plugin-hook-permission-port.ts)
- [cloud-gateway.ts](file://packages/agent-modules/permission/src/cloud-gateway.ts)
- [http-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts)
- [in-memory-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts)
- [dangerous-patterns.ts](file://packages/agent-modules/permission/src/classifier/dangerous-patterns.ts)
- [cloud-classify-client.ts](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts)
- [index.ts](file://packages/agent-modules/permission/src/index.ts)
- [legacy-permission-adapter.ts](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts)
- [mcp-rule-subject.ts](file://packages/agent-modules/permission/src/mcp-rule-subject.ts)
- [mcp-runtime-name.ts](file://packages/agent-modules/permission/src/mcp-runtime-name.ts)
</cite>

## 目录

1. [引言：为什么工具调用需要审批](#引言为什么工具调用需要审批)
2. [项目结构](#项目结构)
3. [核心类型与上下文对象](#核心类型与上下文对象)
4. [架构总览](#架构总览)
5. [完整链路：一次 bash 调用的审批流程](#完整链路一次-bash-调用的审批流程)
6. [引擎作为总入口的决策编排](#引擎作为总入口的决策编排)
7. [输入规范化、路径解析与执行计划](#输入规范化路径解析与执行计划)
8. [审批确认策略与消息渲染](#审批确认策略与消息渲染)
9. [自定义权限逻辑注入方式](#自定义权限逻辑注入方式)
10. [云端分类契约与客户端实现](#云端分类契约与客户端实现)
11. [历史兼容性：v1 规则适配层](#历史兼容性v1-规则适配层)
12. [MCP 工具特殊处理](#mcp-工具特殊处理)
13. [依赖关系分析](#依赖关系分析)
14. [性能与可扩展性](#性能与可扩展性)
15. [常见问题与排查指南](#常见问题与排查指南)
16. [结语](#结语)

## 引言：为什么工具调用需要审批

代理在运行时会通过“工具”做很多真正影响用户系统的事情：执行 shell 命令、读写文件、发起网络请求、删除数据、启动其他程序。`permission` 包的核心职责就是在这个环节设置安全闸门，回答一个关键问题：

> 当前这个工具调用是否应该被允许、拒绝，还是必须先向用户展示原因并等待确认？

它并不负责真正执行命令，而是产出结构化决策结果：`allow`（放行）、`deny`（硬阻断）、`ask`（需要用户确认）。这些结果由上层运行时、控制台界面或插件系统消费；`permission` 只关心“怎么判断”。

这个包同时承担三件事：

1. **解释意图**：把模糊的工具参数变成可判定的“文件系统操作”“脚本执行”“网络访问”等语义。
2. **应用规则**：把全局规则、代理规则、会话规则合并后按优先级判断。
3. **面向用户表达**：把内部判定过程翻译成人类可读的原因、可复制的规则建议以及可选的更宽规则范围。

## 项目结构

`permission` 包以“总入口 → 工具检查器 → 决策汇总 → 输出渲染”的方式组织代码：

- `index.ts` 是对外暴露能力的面。
- `engine.ts` 保存已注册的工具检查器，并主持三步式决策流程。
- `types.ts` 定义行为模式、规则形状、决策结果与候选作用域。
- `context.ts` 维护不可变的权限上下文与规则集合。
- `path-resolver.ts`、`effective-input.ts`、`execution-plan.ts` 负责输入归一化、路径解释和执行计划构造。
- `ask-policy.ts`、`content-ask-rule.ts` 决定是否需要问人。
- `reason-format.ts`、`conversation-renderer.ts`、`locale-detect.ts` 负责文案生成。
- `permission-core.ts` 提供 Core 侧的策略约简入口。
- `host-ports.ts`、`plugin-hook-permission-port.ts` 支持宿主侧和插件侧扩展。
- `cloud-gateway.ts`、`http-cloud-gateway-client.ts`、`in-memory-cloud-gateway-client.ts` 约定并实现云端分类接口。
- `dangerous-patterns.ts` 提供危险模式分类配置。
- `legacy-permission-adapter.ts` 承载 v1 到新规则的兼容。
- `mcp-rule-subject.ts`、`mcp-runtime-name.ts` 处理 MCP 服务器级规则匹配。

```mermaid
graph TB
    Call["外部调用方<br/>工具运行时"] --> Engine["PermissionEngine<br/>engine.ts"]
    Engine --> Checkers["工具检查器注册表"]
    Checkers --> BashChecker["bash 检查器"]
    Checkers --> FsChecker["文件系统检查器"]
    Checkers --> OtherChecker["其他工具检查器"]
    Engine --> EffectiveInput["effective-input.ts<br/>规范化工具输入"]
    Engine --> PathResolver["path-resolver.ts<br/>路径解析"]
    Engine --> ExecutionPlan["execution-plan.ts<br/>执行计划"]
    Engine --> Core["reducePermissionDecision<br/>permission-core.ts"]
    Core --> ContentAsk["content-ask-rule.ts"]
    Core --> McpRule["mcp-rule-subject.ts"]
    Core --> AskPolicy["ask-policy.ts"]
    AskPolicy --> Renderer["conversation-renderer.ts"]
    Core --> Decision["PermissionDecision<br/>types.ts"]
    Engine --> Decision
```

**图表来源**
- [engine.ts:88-180](file://packages/agent-modules/permission/src/engine.ts#L88-L180)
- [permission-core.ts:1-45](file://packages/agent-modules/permission/src/permission-core.ts#L1-L45)
- [types.ts:85-170](file://packages/agent-modules/permission/src/types.ts#L85-L170)

**本节来源**
- [engine.ts:1-100](file://packages/agent-modules/permission/src/engine.ts#L1-L100)
- [index.ts](file://packages/agent-modules/permission/src/index.ts)
- [types.ts:1-60](file://packages/agent-modules/permission/src/types.ts#L1-L60)

## 核心类型与上下文对象

理解 permission 包之前，先理解四个核心概念。

### 三种行为与五种模式

| 名称 | 含义 |
|---|---|
| `allow` | 不需要询问，直接放行 |
| `deny` | 必须阻止该调用 |
| `ask` | 不能自动放行，需要用户确认 |

`PermissionMode` 控制整个系统的严格程度：

| 模式 | 典型含义 |
|---|---|
| `default` | 普通模式，规则与安全检查共同生效 |
| `acceptEdits` | 接受编辑相关变更的模式 |
| `bypassPermissions` | 绕过显式权限检查的快速模式 |
| `auto` | 自动模式，可能交给分类器或自动化策略补充判断 |
| `dontAsk` | 不主动询问，但保留其他安全检查 |
| `off` | 关闭权限机制 |

### 规则、匹配器与作用域

一条规则由三部分构成：来源、行为和值。

- **来源**可以是 `global`、`agent` 或 `session`。
- **行为**是 `allow`、`deny`、`ask`。
- **值**描述匹配目标：
  - `toolName`：整工具匹配，例如对整个 `bash` 或某个 edit 工具生效。
  - `ruleContent`：内容匹配，例如 `bash(curl http://...)*`。
  - `matcher`：结构化匹配，包括 `tool`、带正则或动作列表的 `command`、带动作列表的 `path`。

对于持久化规则，`PermissionFileConfig` 对应磁盘上 `permission.json` 中 `allow`、`deny`、`ask`、`defaultMode` 的形状。

### 决策结果

`PermissionDecision` 不是简单布尔值，而是能解释自身的结果：

| 字段 | 用途 |
|---|---|
| `behavior` | 最终决定 |
| `reason` | 内部分类原因，例如来自某条规则、安全检查、工作目录、路径验证、危险移除或模式 |
| `ruleContents` | 用户可见的请求内容项，可用于显示和后续创建规则 |
| `ruleMatchers` | 与 `ruleContents` 一一对应的结构化匹配候选 |
| `candidateScopes` | “这条规则应该写多宽？”的可选项 |
| `rewrittenInput` | 安全改写后的输入，例如从危险删除改写为可恢复删除 |
| `bypassImmune` | 即使处于 bypass 模式也不自动放行 |
| `skipAutoClassifier` | 自动模式下跳过 LLM 分类器，直接提示用户 |

### 工具检查结果

`ToolCheckResult` 是单个工具检查器的局部意见：它可以返回 `allow`、`deny`、`ask`，也可以返回 `passthrough` 表示“我没有意见，请交由上游决定”。它还可以附加 `bypassImmune`、`skipAutoClassifier`、`ruleContents`、`ruleMatchers`、`candidateScopes` 和 `rewrittenInput`，从而让具体工具既能表达语义，又能引导 UI 如何展示。

### 上下文对象

`ToolPermissionContext` 是查询时的只读快照，包含模式、平台、Shell 家族、工作目录、沙箱状态、数据目录、用户目录、可信写入路径、会话可读取路径、规则集合以及交互式工具列表。

它通过 `createToolPermissionContext` 构造，并通过 `applyPermissionUpdate` 进行不变更新：

- `addRules`：追加规则并去重。
- `replaceRules`：替换某来源和行为的规则集合。
- `removeRules`：删除匹配规则。

`hasWholeToolRule` 用于快速判断某个工具是否在 deny / ask / allow 白名单中；`isBypassMode` 和 `isInteractiveTool` 是 engine 与 core 共享的基础查询。

```mermaid
classDiagram
    class ToolPermissionContext {
        +mode
        +rules
        +sandboxEnabled
        +workingDirectory
        +dataDir
        +homeDir
        +agentName
        +sessionId
        +interactiveTools
    }

    class PermissionDecision {
        +behavior
        +reason
        +ruleContents
        +ruleMatchers
        +candidateScopes
        +rewrittenInput
        +bypassImmune
        +skipAutoClassifier
    }

    class ToolCheckResult {
        +behavior
        +reason
        +ruleContents
        +ruleMatchers
        +candidateScopes
        +rewrittenInput
    }

    class PermissionRule {
        +source
        +ruleBehavior
        +ruleValue
    }

    class PermissionRuleValue {
        +toolName
        +ruleContent
        +matcher
    }

    ToolPermissionContext --> PermissionRule : "拥有"
    PermissionRule --> PermissionRuleValue : "包含"
    ToolCheckResult --> PermissionDecision : "贡献内容与字段"
```

**图表来源**
- [types.ts:85-200](file://packages/agent-modules/permission/src/types.ts#L85-L200)
- [context.ts:40-120](file://packages/agent-modules/permission/src/context.ts#L40-L120)

**本节来源**
- [types.ts:1-200](file://packages/agent-modules/permission/src/types.ts#L1-L200)
- [context.ts:1-120](file://packages/agent-modules/permission/src/context.ts#L1-L120)

## 架构总览

可以把 permission 包的决策分成四层：

1. **外部输入层**：工具名、原始输入、上下文。
2. **检查器层**：`bash`、文件系统、路径能力等检查器给出局部结果。
3. **编排层**：`PermissionEngine.checkPermission` 或 `reducePermissionDecision` 统一排序。
4. **输出层**：决策结果、候选作用域、规则内容、改写输入，最终由 host 渲染为提示消息。

```mermaid
flowchart TD
    Input["工具调用<br/>toolName + input + context"] --> Normalize["有效输入规范化<br/>effective-input.ts"]
    Normalize --> Checkers["工具检查器"]
    Checkers --> LocalDecision["局部 ToolCheckResult"]
    LocalDecision --> Policy["Policy 约简<br/>engine 或 core"]
    Policy --> Plan["执行计划<br/>execution-plan.ts"]
    Policy --> Result["PermissionDecision"]
    Result --> Renderer["用户消息渲染<br/>reason-format / conversation-renderer"]
    Policy --> Classifier["云端或本地分类"]
    Classifier --> Result
```

[本图为概念流程示意，不映射具体函数调用栈，因此不附加图表来源]

## 完整链路：一次 bash 调用的审批流程

下面用一条 bash 调用串起整个包的关键环节。假设 Agent 要执行 `git status`，而用户对 bash 没有明确授权。

```mermaid
sequenceDiagram
    participant Runner as "工具运行时"
    participant Engine as "PermissionEngine<br/>engine.ts"
    participant Checker as "bash 检查器"
    participant PathResolver as "path-resolver.ts"
    participant Plan as "execution-plan.ts"
    participant Core as "reducePermissionDecision<br/>permission-core.ts"
    participant Host as "宿主界面或审核层"

    Runner->>Engine: checkPermission("bash", 输入, 上下文)
    Engine->>Engine: 检查是否存在 deny 全工具规则
    Engine->>Checker: checkPermissions("bash", 输入, 上下文)
    Checker->>PathResolver: 解析命令、路径与安全语义
    PathResolver-->>Checker: 规范化输入、路径与动作
    Checker->>Plan: 生成执行计划与潜在危险点
    Plan-->>Checker: intents、transforms、有效输入
    Checker-->>Engine: ToolCheckResult
    Engine->>Core: reducePermissionDecision(...)
    Core-->>Engine: PermissionDecision
    Engine->>Host: 呈现 allow / deny / ask 结果
```

**图表来源**
- [engine.ts:132-180](file://packages/agent-modules/permission/src/engine.ts#L132-L180)
- [permission-core.ts:100-210](file://packages/agent-modules/permission/src/permission-core.ts#L100-L210)
- [types.ts:85-170](file://packages/agent-modules/permission/src/types.ts#L85-L170)

链路要点如下：

1. 工具运行时调用 `checkPermission`。
2. engine 优先查找 deny 全工具规则。如果没有，则查找 ask 全工具规则，并考虑沙箱豁免情况。
3. 调用已注册的 bash 检查器；如果没有注册，回退到未知工具的默认路径能力判断。
4. 检查器解析命令、提取文件路径、识别删除风险与网络风险，生成执行计划。
5. engine 或 core 根据规则、交互工具标记、安全检查、bypass 模式决定最终行为。
6. 若为 `ask`，宿主使用 `ruleContents` 和 `candidateScopes` 展示可复用的规则建议。

**本节来源**
- [engine.ts:132-475](file://packages/agent-modules/permission/src/engine.ts#L132-L475)
- [permission-core.ts:100-400](file://packages/agent-modules/permission/src/permission-core.ts#L100-L400)

## 引擎作为总入口的决策编排

`PermissionEngine` 是一个“检查器注册表 + 决策编排器”。它通过 `registerToolPermissionChecker` 登记 bash、edit、write 等工具的检查器，再通过 `checkPermission` 分派。

### 两种策略所有者

`checkPermission` 接收 `options.policyOwner`：

- `core`：走 `checkPermissionWithCore`，把一次 checker 结果交给 `reducePermissionDecision` 集中约简。
- `engine`：走三步式 `checkPermissionWithEngine`，逻辑更接近既有设计文档中的 step-by-step 流程。

此外，所有 checker 的错误都会被捕获，转换为 `ask` 的安全检查原因，并且通过 `onCheckerDecision` 暴露给宿主观测，而不会改变实际审批结果。

### 三步式流程

**第一步：拒绝检查（绕过模式也无效）**

1a. 整工具 deny 规则命中 → `deny`。<br/>
1a. 同时考虑 MCP 服务器级 deny 和 MCP subject-level deny。<br/>
1c. 执行工具检查器；如果检查器抛出异常，记录错误。<br/>
1d. 检查器返回 `deny` → `deny`。<br/>
1e. 工具被标记为需要交互 → `ask`。<br/>
1f. 内容级 ask 规则命中 → `ask`。<br/>
1g. 安全检查触发且不在 bypass 模式 → `ask`。

**第二步：允许检查（快速路径）**

2a. 处于 bypass 模式 → `allow`。<br/>
2b. 存在 allow 全工具或 MCP allow 规则 → `allow`；预览场景下 may degrade to `ask`。

**第三步：回退**

- 未注册任何检查器：默认放行，原因是无权限检查器。
- 检查器返回 passthrough 或未返回明确结果：回退为 `ask`，并说明没有匹配规则。

```mermaid
flowchart TD
    Start(["开始"]) --> DenyCheck["查找 deny 全工具或 MCP deny 规则"]
    DenyCheck --> HasDeny{"找到 deny?"}
    HasDeny -->|是| Deny["返回 deny"]
    HasDeny -->|否| RunChecker["执行工具检查器"]
    RunChecker --> CheckerDeny{"checker 返回 deny?"}
    CheckerDeny -->|是| Deny
    CheckerDeny -->|否| AskCheck["查找 ask 全工具、MCP ask、交互工具、内容规则"]
    AskCheck --> HasAsk{"找到 ask 或安全检查"}
    HasAsk -->|是| Ask["返回 ask"]
    HasAsk -->|否| BypassCheck{"处于 bypass 模式?"}
    BypassCheck -->|是| Allow1["返回 allow"]
    BypassCheck -->|否| AllowRule{"找到 allow 规则或 checker 允许?"}
    AllowRule -->|是| Allow2["返回 allow"]
    AllowRule -->|否| Fallback{"有检查器?"}
    Fallback -->|无| DefaultAllow["默认放行"]
    Fallback -->|有| FinalAsk["回退为 ask"]
```

**图表来源**
- [engine.ts:175-475](file://packages/agent-modules/permission/src/engine.ts#L175-L475)

**本节来源**
- [engine.ts:88-475](file://packages/agent-modules/permission/src/engine.ts#L88-L475)

## 输入规范化、路径解析与执行计划

permission 包不会只看字符串，而是要尽可能理解“这条命令要干什么”。这条职责由三个文件协同完成。

### effective-input.ts：从原始输入中提取可解释内容

工具调用前的输入可能是任意形状。`effective-input.ts` 的任务是把不同工具的原生输入整理成统一的“有效内容”，并尽量提取：

- 命令行文本
- 文件路径
- 子命令或参数前缀
- 可能与规则匹配的可复用片段

它是 `resolveRuleContents` 的重要后备来源：当工具检查器没有提供 `ruleContents` 时，engine 与 core 都会尝试从工具输入中推导显示给用户的内容。

### path-resolver.ts：相对路径、绝对路径与目录安全

路径解析不是简单的字符串替换，它需要考虑：

- 相对路径相对于工作目录。
- `~` 展开为用户目录。
- 环境变量展开。
- glob 等动态语义。
- 是否位于工作目录、数据目录、会话专属目录或沙箱允许的目录。
- 符号链接与外部域风险。

只有当路径能够被可靠定位在已知信任边界内时，`read`、`write`、`delete` 等动作才可能从 `ask` 退化为 `allow`。否则通常继续请求用户确认。

### execution-plan.ts：把抽象意图转成可解释计划

`ExecutionPlan` 保存以下信息：

| 字段 | 含义 |
|---|---|
| `originalInput` | 调用方提供的原始输入 |
| `effectiveInput` | 经安全检查或改写后的输入 |
| `intents` | 一组 CommandIntent，例如文件系统、执行、网络、脚本或模糊操作 |
| `transforms` | 执行转换，如可恢复删除、可恢复 Shell 删除 |
| `nativeDelete` | 决策时捕获的 native delete 开关 |

这种设计的价值在于：同一个 bash 命令可能被解释为多个意图，其中一部分是安全的 read，另一部分是危险的 delete。执行计划能让上层知道“到底哪些目标被请求”，也能在不破坏审计线索的前提下应用安全改写。

```mermaid
flowchart LR
    Raw["原始工具输入"] --> Effective["effective-input.ts<br/>规范化"]
    Effective --> Path["path-resolver.ts<br/>解析路径"]
    Path --> Intent["意图抽取"]
    Intent --> Plan["execution-plan.ts<br/>ExecutionPlan"]
    Plan --> Decision["规则判断"]
    Decision --> Outcome["allow / deny / ask"]
```

[此图为通用流程示意，不直接绑定源码行号，故不附加图表来源]

**本节来源**
- [engine.ts:480-559](file://packages/agent-modules/permission/src/engine.ts#L480-L559)
- [permission-core.ts:45-120](file://packages/agent-modules/permission/src/permission-core.ts#L45-L120)
- [types.ts:200-230](file://packages/agent-modules/permission/src/types.ts#L200-L230)

## 审批确认策略与消息渲染

当决策是 `ask` 时，用户看到的不是 `permission: false`，而是一段能说清楚“哪个工具、想做什么、为什么风险、可以怎样放行”的消息。

| 文件 | 职责 |
|---|---|
| `content-ask-rule.ts` | 从工具输入中提取展示内容，并判断内容级 ask 规则 |
| `ask-policy.ts` | 决定是否应向用户发起确认 |
| `reason-format.ts` | 把 `DecisionReason` 格式化为人类可读原因 |
| `conversation-renderer.ts` | 组合原因、规则建议和候选作用域，生成对话端展示 |
| `locale-detect.ts` | 根据语言环境选择翻译键或本地化文案 |

### 内容级 ask 规则

规则不仅可以作用于整个工具，还可以作用于具体内容。例如对 `bash` 整体放行，但对某个具体命令单独要求确认。`content-ask-rule.ts` 负责匹配这类细粒度规则，并把匹配到的规则及其上下文传给 decision。

### 确认策略

`ask-policy.ts` 不是简单地说“需要问人”，它结合上下文模式和宿主能力决定确认的最终形态：

- headless 环境下可能采用 fail-closed 策略。
- 某些高风险请求应跳过 LLM 分类器，直接呈现用户确认。
- 低风险且配置允许时，可以由分类或自动策略进一步收敛。

### 渲染顺序

渲染链路遵循一个稳定原则：**先有 reason，再展示 ruleContents，再展示 candidateScopes**。这样用户可以理解当前请求的具体内容，还能选择是否把这个规则推广到更宽的范围。

```mermaid
flowchart TD
    Ask["ask 决策"] --> Content["extractToolInputContent"]
    Content --> RuleMatch["matchesContentAskRule"]
    RuleMatch --> Reason["reason-format.ts"]
    Reason --> Locale["locale-detect.ts"]
    Locale --> Render["conversation-renderer.ts"]
    Render --> UserMessage["用户可见提示消息"]
```

[此图为概念展示链路，不直接映射源码函数签名，故不附加图表来源]

**本节来源**
- [content-ask-rule.ts](file://packages/agent-modules/permission/src/content-ask-rule.ts)
- [ask-policy.ts](file://packages/agent-modules/permission/src/ask-policy.ts)
- [reason-format.ts](file://packages/agent-modules/permission/src/reason-format.ts)
- [conversation-renderer.ts](file://packages/agent-modules/permission/src/conversation-renderer.ts)
- [locale-detect.ts](file://packages/agent-modules/permission/src/locale-detect.ts)

## 自定义权限逻辑注入方式

### host-ports.ts

`host-ports.ts` 定义宿主与 permission 模块之间的通信边界。它的意义是：permission 不应该硬编码具体 IDE、CLI 界面或服务进程的行为，而是声明“这里有一个端口可以用于跨组件通知”，由宿主在具体环境中接入。

### plugin-hook-permission-port.ts

插件可以通过 hook port 把自定义权限逻辑接入到统一决策流中。这种方式适合以下场景：

- 企业环境希望把某种命令加入黑名单。
- 插件需要拦截特定工具调用并增加业务审批。
- 宿主希望在不改动 permission 包内部的情况下插入钩子。

由于 hook port 是独立模块，permission 包本身保持对宿主实现的弱耦合，从而避免循环依赖。

```mermaid
graph TB
    Plugin["自定义插件"] --> HookPort["plugin-hook-permission-port.ts"]
    HookPort --> HostPort["host-ports.ts"]
    HostPort --> Permission["permission 包"]
    Permission --> Output["决策结果"]
```

**图表来源**
- [host-ports.ts](file://packages/agent-modules/permission/src/host-ports.ts)
- [plugin-hook-permission-port.ts](file://packages/agent-modules/permission/src/plugin-hook-permission-port.ts)

**本节来源**
- [host-ports.ts](file://packages/agent-modules/permission/src/host-ports.ts)
- [plugin-hook-permission-port.ts](file://packages/agent-modules/permission/src/plugin-hook-permission-port.ts)

## 云端分类契约与客户端实现

某些调用无法仅凭本地规则确定是否安全。例如动态 URL、远程构建、不确定脚本等行为，可能需要上传上下文给分类器。

### cloud-gateway.ts 契约

`CloudGateway` 是一组异步方法的类型契约，包括：

- 提交分类请求。
- 获取分类结果。
- 上报失败。
- 关闭资源。

契约的存在使 HTTP 实现、内存测试实现与 future 的其他传输实现共享同一种调用方式。

### http-cloud-gateway-client.ts

HTTP 客户端负责把本地上下文包装成网络请求。其典型职责包括：

1. 组装请求体。
2. 设置超时与重试。
3. 处理非 2xx 响应。
4. 将网络错误降级为“未完成分类”或保守拒绝。

### in-memory-cloud-gateway-client.ts

内存实现主要用于测试和离线调试。它可以在不联网情况下模拟分类返回值，便于验证：

- 分类返回 allow 是否最终变为 `allow`。
- 分类返回 deny 是否能覆盖原本可能放行的分支。
- 超时和失败是否不会导致误放行。

### 重试与超时

云端调用具有不确定性，因此不能把它当作同步本地逻辑。合理策略通常是：

- 设置明确的超时阈值。
- 对可重试的网络错误有限度地重试。
- 在分类失败时回到本地策略，而不是静默放行。
- 保留分类请求证据，便于日志定位。

```mermaid
sequenceDiagram
    participant Caller as "permission 决策流程"
    participant Client as "http-cloud-gateway-client.ts"
    participant Gateway as "cloud-gateway.ts 契约"
    participant Cloud as "云端分类服务"

    Caller->>Client: 发送分类请求
    Client->>Gateway: 按契约构造请求
    Gateway-->>Client: 返回 Promise
    Client->>Cloud: 网络请求
    Cloud-->>Client: 分类结果或错误
    Client-->>Caller: allow / deny / 未完成
    alt 网络错误或超时
        Client-->>Caller: 降级处理
    end
```

**图表来源**
- [cloud-gateway.ts](file://packages/agent-modules/permission/src/cloud-gateway.ts)
- [http-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts)
- [in-memory-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts)

**本节来源**
- [cloud-gateway.ts](file://packages/agent-modules/permission/src/cloud-gateway.ts)
- [http-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/http-cloud-gateway-client.ts)
- [in-memory-cloud-gateway-client.ts](file://packages/agent-modules/permission/src/in-memory-cloud-gateway-client.ts)
- [cloud-classify-client.ts](file://packages/agent-modules/permission/src/classifier/cloud-classify-client.ts)

## 历史兼容性：v1 规则适配层

随着规则引擎演进，旧版规则和新版规则并存是现实。`legacy-permission-adapter.ts` 的作用是把 v1 规则转换为新版引擎可以理解的中间形式。

这样做的好处是：

- 已经存在的 `permission.json` 不会因版本升级而突然失效。
- 新老规则可以在同一上下文中评估。
- 未来可以继续迁移，而不必强制立即重写所有配置。

适配层的常见任务是：

1. 解析旧版字符串或结构。
2. 映射到 `PermissionRule` 或新的匹配形式。
3. 保留可审计证据，使旧行为仍然可观察。
4. 对新规则优先，避免新增强安全边界被旧规则意外弱化。

**本节来源**
- [legacy-permission-adapter.ts](file://packages/agent-modules/permission/src/legacy-permission-adapter.ts)

## MCP 工具特殊处理

MCP 工具的名字形如 `mcp__服务器名__工具名`，而 MCP 服务器的权限经常要以“服务器级别”统一管理。permission 包为此提供了专门的支持。

### mcp-runtime-name.ts

`matchesMcpServerRuntimeName` 负责判断某个 MCP 工具名是否属于指定 MCP 服务器。它解决的是“如何从长命名空间中提取出服务器身份”的问题。

### mcp-rule-subject.ts

`mcp-rule-subject.ts` 提供更丰富的 subject 判断，不仅看工具名字符串，还要结合插件、服务器、工具三元信息。它还参与 decideMcpAllow，使得 MCP 服务器的 allow 或 deny 规则能够正确参与三步式决策。

### engine 与 core 中的 MCP 支持

engine 会针对以 `mcp__` 开头的工具名查找服务器级规则；core 中也实现了同样的 MCP 服务端点查找逻辑。两者保持一致是为了让两种策略所有者都能正确处理 MCP 规则。

```mermaid
flowchart TD
    ToolName["mcp__server__tool"] --> MatchRuntime["mcp-runtime-name.ts"]
    MatchRuntime --> Subject["mcp-rule-subject.ts"]
    Subject --> Engine["engine.ts"]
    Subject --> Core["permission-core.ts"]
    Engine --> Decision["最终决策"]
    Core --> Decision
```

**图表来源**
- [mcp-runtime-name.ts](file://packages/agent-modules/permission/src/mcp-runtime-name.ts)
- [mcp-rule-subject.ts](file://packages/agent-modules/permission/src/mcp-rule-subject.ts)
- [engine.ts:330-370](file://packages/agent-modules/permission/src/engine.ts#L330-L370)
- [permission-core.ts:330-360](file://packages/agent-modules/permission/src/permission-core.ts#L330-L360)

**本节来源**
- [mcp-runtime-name.ts](file://packages/agent-modules/permission/src/mcp-runtime-name.ts)
- [mcp-rule-subject.ts](file://packages/agent-modules/permission/src/mcp-rule-subject.ts)
- [engine.ts:310-370](file://packages/agent-modules/permission/src/engine.ts#L310-L370)
- [permission-core.ts:315-370](file://packages/agent-modules/permission/src/permission-core.ts#L315-L370)

## 依赖关系分析

```mermaid
graph TB
    Index["index.ts"] --> Engine["engine.ts"]
    Index --> Types["types.ts"]
    Index --> Context["context.ts"]
    Index --> Core["permission-core.ts"]
    Index --> Cloud["cloud-gateway.ts"]
    Engine --> Types
    Engine --> Context
    Engine --> ContentAsk["content-ask-rule.ts"]
    Engine --> McpRule["mcp-rule-subject.ts"]
    Engine --> PathCap["tools/path-capability.ts"]
    Engine --> Core
    ContentAsk --> Effective["effective-input.ts"]
    Core --> ContentAsk
    Core --> McpRule
    Core --> Context
    PathCap --> PathResolver["path-resolver.ts"]
    Engine --> Effective
    Engine --> PathResolver
    Engine --> ExecutionPlan["execution-plan.ts"]
    Renderer["conversation-renderer.ts"] --> ReasonFormat["reason-format.ts"]
    Renderer --> Locale["locale-detect.ts"]
    Adapter["legacy-permission-adapter.ts"] --> Types
    Adapter --> Context
    LegacyCore["legacy-permission-adapter.ts"] --> McpRule
```

**图表来源**
- [engine.ts:1-40](file://packages/agent-modules/permission/src/engine.ts#L1-L40)
- [permission-core.ts:1-25](file://packages/agent-modules/permission/src/permission-core.ts#L1-L25)
- [context.ts:1-20](file://packages/agent-modules/permission/src/context.ts#L1-L20)
- [types.ts:1-10](file://packages/agent-modules/permission/src/types.ts#L1-L10)

从依赖方向可以看出清晰的分层：

- `types.ts` 是最底层数据结构，几乎不被其他领域模块反向依赖。
- `context.ts` 基于 `types.ts` 维护上下文。
- `engine.ts` 和 `permission-core.ts` 组合类型、上下文、检查器和 MCP 规则。
- 云端分类、宿主端口、适配层、渲染层分别处于两侧扩展位置。

目前没有明显的强循环依赖；hook port 与宿主解耦、云端契约与实现分离，都是有意维持的松耦合边界。

**本节来源**
- [engine.ts:1-60](file://packages/agent-modules/permission/src/engine.ts#L1-L60)
- [permission-core.ts:1-45](file://packages/agent-modules/permission/src/permission-core.ts#L1-L45)
- [context.ts:1-30](file://packages/agent-modules/permission/src/context.ts#L1-L30)

## 性能与可扩展性

permission 包在每个工具调用都会被执行一次，因此效率很重要。现有设计中有几处值得注意的性能特性：

1. **全局规则快速路径**：`hasWholeToolRule` 只做线性查找，但全工具规则数量通常很少。
2. **检查器失败不阻塞**：检查器抛错会被捕获，转为 `ask` 的安全检查原因，避免整个权限子系统崩溃。
3. **规则内容延迟填充**：`resolveRuleContents` 只在 ask 决策或确实需要展示时才从输入推导内容。
4. **规则去重**：`addRules` 会跳过语义相同规则，减少规则集合膨胀。
5. **云端请求可并发受限**：云端分类应避免每次调用都无限制发网路请求，最好结合请求去重、缓存和超时控制。

如果要扩展新功能，推荐做法是：

- 新增工具检查器，而不是修改 engine 的条件分支。
- 新增渲染文案时优先考虑新增 i18n 键，而非拼接硬编码字符串。
- 新增云端分类行为时实现 `cloud-gateway.ts` 契约，保持已有客户端无需改动。
- 新增主机扩展时使用 host port 或 plugin hook port，避免直接在 permission 中 import 宿主实现。

## 常见问题与排查指南

### 权限误拒绝

**现象**：明明应该是安全操作，却被阻止。

**可能原因**

- deny 全工具规则覆盖了预期场景。
- MCP 服务器级 deny 规则匹配到了当前工具。
- 路径解析失败，路径被解释为外部文件或不可信目录。
- 安全检查触发了 ask，但用户选择了拒绝。

**排查步骤**

1. 查看决策的 `reason.type`，区分 `rule`、`safetyCheck`、`mode`、`pathValidation`。
2. 确认 context 中 `mode` 是否符合预期。
3. 确认 `worktree`、`dataDir`、`sessionOwnedReadablePaths` 是否正确传入。
4. 检查是否有 deny 全工具规则命中。
5. 若是 MCP 工具，检查 `mcp__` 前缀和服务器匹配规则。

### 路径被错误解析为外部域

**现象**：相对路径没有落在工作目录下，反而被视为外部路径。

**原因与对策**

- 相对路径解析依赖工作目录，如果工作目录传入错误，所有相对路径都会偏移。
- 符号链接、shell 变量、glob、路径遍历操作会增加不确定性。
- 排查时应优先打印原始路径、解析路径和目标目录，并核对 `path-resolver.ts` 的处理分支。

### 云端网关不可用时的降级行为

**现象**：分类请求超时或返回错误，系统行为不符合预期。

**正确理解**

- 云端分类不应成为安全性的唯一依据。
- 网络失败应降级为本地判断或保守拒绝。
- 超时时间必须可配置并可观测。
- 失败路径应记录足够诊断信息，但不要泄露敏感命令。

### 用户看到“没有匹配规则”却仍然 ask

**原因**：这是默认回退行为。没有注册检查器或缺少规则时，engine 和 core 都会把未决调用降级为 ask，以避免静默放行。

**对策**

- 为常用工具添加 allow 或 ask 规则。
- 检查是否误用了 `bypassPermissions` 模式。
- 确认规则来源是 global、agent 还是 session。

### 如何定位日志

permission 包在不同阶段都会输出日志，包括：

- 工具检查器注册与注销。
- 检查器调用成功、失败和行为。
- 规则增删改。
- MCP 规则匹配。
- 云端分类请求。

建议排查时依次确认：

1. 工具检查器是否已注册。
2. 是否有 checker error。
3. 规则集合中是否存在预期的 allow / deny / ask。
4. 工作目录和数据目录是否与预期一致。
5. 云端网关是否返回分类结果还是超时。

**本节来源**
- [engine.ts:100-132](file://packages/agent-modules/permission/src/engine.ts#L100-L132)
- [engine.ts:475-559](file://packages/agent-modules/permission/src/engine.ts#L475-L559)
- [context.ts:240-340](file://packages/agent-modules/permission/src/context.ts#L240-L340)
- [permission-core.ts:100-400](file://packages/agent-modules/permission/src/permission-core.ts#L100-L400)

## 结语

permission 包的权威角色可以用一句话概括：**它在真正执行危险操作前，把模糊的调用参数变成清晰的意图、可解释的规则结果和用户可操作的确认选项。**

对初学者而言，可以把它看作“工具调用的安检口”：

- 规则是通行证。
- 路径解析是安检扫描。
- 执行计划是安检报告。
- ask 是人工核验。
- allow 和 deny 是最终通行结论。

对工程师而言，最重要的是记住几条边界：

1. 工具检查器只能给出局部意见，final verdict 由 engine 或 core 统一决定。
2. deny 具有更高优先级，且不能被 bypass 模式轻易绕过。
3. 输入必须先规范化、再解析路径，才能生成可靠的执行计划。
4. 云端分类是辅助手段，网络失败不得导致静默放行。
5. MCP 工具需要服务器级规则匹配，不要只用普通工具名判断。
6. 任何扩展都应通过检查器注册、host port 或 plugin hook 注入，以保持包内部稳定。