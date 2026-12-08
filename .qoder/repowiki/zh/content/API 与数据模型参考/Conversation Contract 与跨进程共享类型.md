# Conversation Contract 与跨进程共享类型

<cite>
**本文引用的文件**   
- [packages/agent-modules/conversation-contract/src/index.ts](file://packages/agent-modules/conversation-contract/src/index.ts)
- [packages/agent-modules/conversation-contract/src/process-local.ts](file://packages/agent-modules/conversation-contract/src/process-local.ts)
- [packages/shared/src/platform-error-codes.ts](file://packages/shared/src/platform-error-codes.ts)
- [packages/shared/src/global-events.ts](file://packages/shared/src/global-events.ts)
- [packages/shared/src/turn-identity.ts](file://packages/shared/src/turn-identity.ts)
- [packages/shared/src/turn-message-kind.ts](file://packages/shared/src/turn-message-kind.ts)
- [packages/shared/src/next-step.ts](file://packages/shared/src/next-step.ts)
- [packages/shared/test/unit/next-step.test.ts](file://packages/shared/test/unit/next-step.test.ts)
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts)
- [packages/local-runtime-v2/src/application/session/process-local-host-contract.ts](file://packages/local-runtime-v2/src/application/session/process-local-host-contract.ts)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts)
</cite>

## 目录

1. [文档目标与契约分层定位](#文档目标与契约分层定位)
2. [conversation-contract：持久层与查询 API 之间的契约](#conversation-contract持久层与查询-api-之间的契约)
3. [ProcessLocalContext 与 ProcessLocalStreamResult](#processlocalcontext-与-processlocalstreamresult)
4. [shared 层全局事件、错误码与会话消息身份](#shared-层全局事件错误码与会话消息身份)
5. [NextStep 卡片与 turn 步骤收敛契约](#nextstep-卡片与-turn-步骤收敛契约)
6. [依赖关系与消费者路径](#依赖关系与消费者路径)
7. [故障排查与向后兼容边界](#故障排查与向后兼容边界)
8. [结论](#结论)

## 文档目标与契约分层定位

Conversation Contract 与 shared 层的这些类型共同构成了运行时中“会话数据模型—跨进程流式结果—全局产品事件—轮次元数据—收尾卡片”的横向契约面。

从责任上看，需要区分三类边界：

| 契约位置 | 主要读者 | 约束重点 |
|---|---|---|
| `conversation-contract` | 会话持久层、查询接口、TUI、local-runtime-v2 | Session 属性来源、分页参数语义、Turn 提交与中断流程、流式结果的结构 |
| process-local | TUI 主进程、local-runtime-v2 application | 取消上下文如何传递、迭代对象的生命周期终止责任归属 |
| shared | TUI、本地运行时、Agent 扩展、SDK 相关模块 | 产品事件类型白名单、平台业务拒绝含义、turn 标识所有权、消息生命周期标记、NextStep 卡片稳定格式 |

最关键的设计差异是：`conversation-contract` 不是跨网络编码协议，而是同一仓库内持久层实现与其外部查询接口之间使用的 TypeScript 契约；真正跨越进程或渲染进程的抽象则由 local-runtime-v2 的 process-local application contract 承担。

```mermaid
flowchart TB
    Persistence["会话持久层"] --> Contract["conversation-contract<br/>Session、Task 模型选择、轮次输入"]
    Contract --> QueryApi["查询 API 与持久层实现"]
    QueryApi --> LocalRuntimeV2["local-runtime-v2"]
    LocalRuntimeV2 --> Tui["TUI 主进程"]
    SharedEvents["shared 事件与元数据契约"] --> LocalRuntimeV2
    SharedEvents --> Tui
    NextStepContract["shared next-step 卡片契约"] --> AgentExtension["Agent wrap-up 生产者"]
    NextStepContract --> Tui
    NextStepContract --> LocalRuntimeV2
```

**图表来源**
- [packages/agent-modules/conversation-contract/src/index.ts:1-30](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L30)
- [packages/shared/src/global-events.ts:1-48](file://packages/shared/src/global-events.ts#L1-L48)
- [packages/shared/src/next-step.ts:1-40](file://packages/shared/src/next-step.ts#L1-L40)
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts:1-25](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts#L1-L25)

## conversation-contract：持久层与查询 API 之间的契约

### ConversationSource：会话来源区分

`ConversationSource` 是一个完全限定的字符串字面量联合类型，用于回答“这条会话是由哪条业务入口创建的”。它同时覆盖直接用户交互和系统自动化：

| 枚举值 | 业务含义 | 典型使用方式 |
|---|---|---|
| `api` | 外部 API 调用产生 | 外部调用者通过查询/提交入口进入 |
| `cron` | 定时任务创建 | 定期运行任务 |
| `task` | Task 子系统发起 | 子任务会话 |
| `background-task` | 后台任务 | 后台工作树或异步任务 |
| `team` | 团队功能 | Team 相关工作 |
| `thread-goal` | 线程目标驱动 | Thread Goal 生命周期 |
| `questionnaire` | 问卷 | 问卷暂停与恢复 |
| `communication` | 通信通道 | Channel 类外部消息 |
| `code_review` | 代码评审 | Review 相关会话 |
| `greeting` | 首次问候 | 冷启动引导 |
| `channel:wechat` | 企业微信 | Channel 入口 |
| `channel:feishu` | 飞书 | Channel 入口 |
| `channel:telegram` | Telegram | Channel 入口 |
| `miniapp` | 小程序 | MiniApp 入口 |

`role`、`sessionType` 与 `source` 共同区分会话形态：

- `role` 决定消息在对话中的展示角色；
- `sessionType: 'root' | 'branch'` 决定该记录是项目根会话还是分支会话；
- `source` 记录原始接入点，Channel 以 `channel:` 前缀区分渠道，而 Task、Thread Goal 等系统机制则使用独立值；
- `sessionKind` 描述更高层的业务分类，例如 `'conversation'`、`'task'`、`'peek'`、`'channel'`、`'cron'` 以及防御性占位 `'unknown'`。

因此，“根会话 vs 分支会话”由 `sessionType` 表达，“Channel/Tasks/Thread Goal 等系统来源”由 `source` 表达，二者不能互相替代。

```mermaid
flowchart TD
    Source["ConversationSource"] --> Root["普通对话或 API 主动创建"]
    Source --> Channel["channel:wechat / channel:feishu / channel:telegram"]
    Source --> System["cron / background-task / thread-goal / questionnaire / code_review"]
    Kind["ConversationSessionKind"] --> Live["conversation"]
    Kind --> TaskValue["task"]
    Kind --> Peek["peek"]
    Kind --> ChannelKind["channel"]
    Kind --> CronKind["cron"]
    Kind --> Unknown["unknown"]
    Type["sessionType"] --> BranchRoot["root"]
    Type --> BranchChild["branch"]
```

**图表来源**
- [packages/agent-modules/conversation-contract/src/index.ts:1-19](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L19)

### 会话标题与安全长度限制

`SESSION_TITLE_MAX_UNICODE_LENGTH = 50` 是标题长度的统一边界。`normalizeConversationSessionTitle` 会先把连续空白规范化为单个空格并去尾随空白，然后按 Unicode 字符数组长度判断是否保留：

- 非字符串输入返回 `undefined`；
- 空标题返回 `undefined`；
- Unicode 码点数量不超过 50 的标题原样返回；
- 超出限制的标题不静默截断，而是整体视为无效，避免生成标题与用户输入采取不同策略。

由于会话创建与更新都可以提供标题，且生成的标题也使用相同长度边界，所有输入都应经由此函数归一，而不是各自重复字符串处理逻辑。

### TRUSTED_LEGACY_IM_ROOT_PURCHASE_MARKER

常量用于标记一条已通过 IM 凭据校验的可信历史 Agent 根会话。它的目的是让 Project 查询能够识别唯一的可信旧版 IM 根，而不把每个 Agent 根都当作普通项目 Task。这是查询侧的过滤依据，不是认证决策。

### 模型思考配置与预算

| 类型 | 可选字段 | 类型 | 说明 |
|---|---|---|---|
| `ConversationModelThinkingSelection` | `effort` | `string` | 用户选择的思考强度 |
| `ConversationModelThinkingSelection` | `off_behavior` | `string` | 思考关闭时的行为约定 |
| `ConversationModelThinkingSelection` | `budgets` | `ConversationModelThinkingBudgets` | 各级别的 token 预算 |
| `ConversationModelThinkingBudgets` | `minimal` | `number \| string` | 最低预算 |
| `ConversationModelThinkingBudgets` | `low` | `number \| string` | 低预算 |
| `ConversationModelThinkingBudgets` | `medium` | `number \| string` | 中等预算 |
| `ConversationModelThinkingBudgets` | `high` | `number \| string` | 高预算 |

预算允许数字或字符串是为了兼顾已持久化数据和当前配置；调用方应接受二者，但不应将它们视为等价数值。

### Task 模型选择与 hasConversationTaskModelSelection

`ConversationTaskModelSelection` 只携带两个稀疏覆盖字段：

- `model`
- `effort`

`hasConversationTaskModelSelection` 的判断条件是任一字段存在。这个函数很重要：当 Runtime 默认选择已经满足任务需求时，空的 Task 覆盖不应改变语义；只有显式指定时才覆盖父级选择。

最小 JSON 示例结构如下（省略未填写字段）：

```json
{
  "model": "example-model"
}
```

```json
{
  "effort": "high"
}
```

```json
{}
```

第三种情况会被 `hasConversationTaskModelSelection` 判定为无 Task 覆盖。

### runLocationRequest：新建工作树与附加已有工作树

`ConversationRunLocationRequest` 是一个模式联合类型：

| 模式 | 必填字段 | 可选字段 | 语义 |
|---|---|---|---|
| `new-worktree` | `mode` | `newWorktreeBranch`、`newWorktreeBase` | 创建新工作树或关联到即将创建的工作树 |
| `existing-worktree` | `mode`、`worktreeDir` | 无 | 附加已有工作树目录 |

它与 `ConversationSessionCreateInput.runLocation` 互斥：前者表示“尚未解析的工作树请求”，后者表示会话创建后已被解析的稳定位置。设计意图是让创建方不需要在第二次命名仓库。

### ConversationSession：会话实体

会话记录的核心字段包括：

| 字段 | 类型 | 是否可选 | 业务含义 |
|---|---|---|---|
| `sessionId` | `string` | 必选 | 会话唯一标识 |
| `agentName` | `string` | 必选 | 所属 Agent |
| `workspaceDir` | `string` | 必选 | 工作区目录 |
| `runtime` | `"pi-agent" \| "opencode"` | 必选 | 运行时代码路径 |
| `sessionType` | `'root' \| 'branch'` | 必选 | 根会话或分支 |
| `sessionKind` | `ConversationSessionKind` | 必选 | 高层会话类别 |
| `archived` | `boolean` | 必选 | 归档状态 |
| `status` | `ConversationSessionStatus` | 必选 | 会话运行状态 |
| `title` | `string \| null` | 可选 | 会话标题 |
| `parentSessionId` | `string \| null` | 可选 | 父会话 |
| `visibility` | `'visible' \| 'hidden'` | 可选 | 可见性 |
| `purpose` | `string` | 可选 | 会话用途，常带前缀供查询筛选 |
| `originCronId` | `string` | 可选 | 定时任务来源 |
| `runLocation` | `ConversationRunLocation` | 可选 | 最终工作树位置 |
| `appMode` | `'coding' \| 'work'` | 可选 | 应用模式 |
| `errorMessage` | `string` | 可选 | 错误信息 |
| `errorCode` | `number` | 可选 | 错误码 |
| `errorSource` | `string` | 可选 | 错误来源 |
| `errorDetail` | `string` | 可选 | 错误详情 |
| `errorProviderId` | `string` | 可选 | 提供方标识 |
| `effectiveModel` | `string \| null` | 可选 | 实际生效模型 |
| `effectiveModelVariant` | `string \| null` | 可选 | 实际模型变体 |
| `effectiveModelThinking` | `ConversationModelThinkingSelection \| null` | 可选 | 实际思考配置 |
| `scratchpadPath` | `string` | 可选 | 草稿路径 |
| `sideChat` | `{ mainSessionId }` | 可选 | 仅 Active SideChat 存在 |
| `createdBySessionId` | `string` | 可选 | 仅 session_create 路径写入 |
| `createdAtMs` | `number` | 必选 | 创建时间 |
| `updatedAtMs` | `number` | 必选 | 更新时间 |

`status` 的取值为：

| 值 | 含义 |
|---|---|
| `idle` | 空闲 |
| `started` | 已开始 |
| `error` | 出错 |
| `aborted` | 被中止 |
| `interrupted` | 被中断 |

```mermaid
classDiagram
    class ConversationSession {
        +string sessionId
        +string agentName
        +string workspaceDir
        +runtime
        +sessionType
        +sessionKind
        +boolean archived
        +ConversationSessionStatus status
        +string title
        +string parentSessionId
        +visibility
        +string purpose
        +string originCronId
        +ConversationRunLocation runLocation
        +appMode
        +effectiveModel
        +effectiveModelThinking
        +sideChat
        +createdBySessionId
        +number createdAtMs
        +number updatedAtMs
    }

    class ConversationSessionKind {
        <<enumeration>>
        conversation
        task
        peek
        channel
        cron
        unknown
    }

    class ConversationSessionStatus {
        <<enumeration>>
        idle
        started
        error
        aborted
        interrupted
    }

    class ConversationRunLocation {
        +mode
        +resolvedDir
        +resolvedBranch
        +parentRepoDir
        +number createdAt
    }

    ConversationSession --> ConversationSessionKind : "拥有"
    ConversationSession --> ConversationSessionStatus : "拥有"
    ConversationSession --> ConversationRunLocation : "可选持有"
```

**图表来源**
- [packages/agent-modules/conversation-contract/src/index.ts:58-114](file://packages/agent-modules/conversation-contract/src/index.ts#L58-L114)

### ConversationSessionListOptions：查询与分页

| 字段 | 类型 | 是否可选 | 语义 |
|---|---|---|---|
| `agentName` | `string` | 可选 | 按 Agent 过滤 |
| `originCronId` | `string` | 可选 | 按定时任务来源过滤 |
| `parentSessionId` | `string \| null` | 可选 | 按父会话过滤 |
| `archived` | `boolean` | 可选 | 仅归档或未归档 |
| `includeHidden` | `boolean` | 可选 | 是否包含隐藏会话 |
| `includeSessionKinds` | `readonly ConversationSessionKind[]` | 可选 | 包含的会话类型 |
| `excludeSessionKinds` | `readonly ConversationSessionKind[]` | 可选 | 排除的会话类型 |
| `includePurposePrefix` | `string` | 可选 | 用途前缀包含 |
| `excludePurposePrefix` | `string` | 可选 | 用途前缀排除 |
| `sessionType` | `'root' \| 'branch'` | 可选 | 根会话或分支 |
| `search` | `string` | 可选 | 全文搜索 |
| `cursor` | `string` | 可选 | 游标分页 |
| `offset` | `number` | 可选 | 位移分页 |
| `limit` | `number` | 可选 | 每页上限 |
| `scanLimit` | `number` | 可选 | 扫描上限，防止全表扫描 |

需要注意 `cursor`、`offset`、`limit`、`scanLimit` 的组合语义：游标适合稳定顺序遍历，offset/limit 适合 UI 翻页，而 `scanLimit` 是保护后端免受过大范围查询的边界。实现可以在两种方案中选择其一，但查询方不能同时假设全部生效。

### ConversationPluginAgentDefinition：插件子 Agent 冻结描述

这是一个在一次 Turn 能力生成中被冻结的描述，不是运行时可随意替换的对象。字段包含：

| 字段 | 类型 | 可选性 | 含义 |
|---|---|---|---|
| `scopedName` | `string` | 必选 | `<plugin>:<agent>` 形式标识 |
| `pluginName` | `string` | 必选 | 插件名 |
| `agentName` | `string` | 必选 | 子 Agent 名 |
| `sourceFormat` | `'minimax' \| 'cloudcode'` | 必选 | 自定义 Agent 编码来源 |
| `origin` | `'official' \| 'local'` | 可选 | 包来源；早于官方 Plugin 子 Agent 的实现可能缺失 |
| `packageDigest` | `string` | 必选 | 包摘要 |
| `pluginRoot` | `string` | 必选 | 插件根目录 |
| `description` | `string` | 必选 | 描述 |
| `displayName` | `string` | 可选 | 展示名 |
| `systemPrompt` | `string` | 必选 | 展开插件路径前的 Markdown |
| `model` | `string` | 可选 | 模型 |
| `tools` | `readonly string[]` | 可选 | 工具清单 |
| `disallowedTools` | `readonly string[]` | 可选 | 禁止工具 |
| `mcpServers` | `readonly string[]` | 可选 | MCP 服务器 |
| `skills` | `readonly string[]` | 可选 | 技能 |
| `extensionSkills` | `readonly string[]` | 可选 | 扩展技能 |
| `declaredMcpServers` | `readonly string[]` | 可选 | 声明的 MCP 服务 |
| `contextWindow` | `number` | 可选 | 上下文窗口 |
| `maxOutputTokens` | `number` | 可选 | 最大输出 Token |

### 轮次与提交契约要点

除了 Session 数据模型，该模块还定义了轮次提交、重新定向、队列项、中断、显示来源与回退语义：

- `ConversationSubmitInput` 通过 `sessionId`、`source`、`message`、`allowQueue` 确定一次基本提交，并可携带客户端去重键、过期时间与队列前置位置；
- `ConversationSteerInput` 面向精确 Turn 投递，增加 `producerId`、`idempotencyKey`、`activationDisplayContent`、`preDelivery`、`receiptAliases` 和 `raceFallback`；
- `ConversationSteerResult` 的四种分支分别表示“加入已有 Turn”“激活新 Turn”“排队”“重复投递”；
- `ConversationInterruptInput` 把停止原因与 `initiator` 分离：`initiator` 仅用于诊断，不会改变停止副作用；
- `ConversationTurnRejectionReason` 明确列出无效会话、已有活跃 Turn、压缩进行中、删除/修改冲突、优先级阻塞、入站冲突、投递关闭等拒绝原因，并支持 `policy:${string}` 形式的策略拒绝。

这部分属于持久层与调用方的执行契约；它同样不是 HTTP 响应形状，因此新增字段时应保持向后兼容。

**本节来源**
- [packages/agent-modules/conversation-contract/src/index.ts:1-114](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L114)
- [packages/agent-modules/conversation-contract/src/index.ts:115-199](file://packages/agent-modules/conversation-contract/src/index.ts#L115-L199)
- [packages/agent-modules/conversation-contract/src/index.ts:201-380](file://packages/agent-modules/conversation-contract/src/index.ts#L201-L380)
- [packages/agent-modules/conversation-contract/src/index.ts:381-600](file://packages/agent-modules/conversation-contract/src/index.ts#L381-L600)

## ProcessLocalContext 与 ProcessLocalStreamResult

process-local 抽象面向同一进程内的会话流消费。它故意非常窄：不包含任何网络地址、HTTP header、路由或跨进程序列化格式。

### ProcessLocalContext

| 字段 | 类型 | 是否可选 | 含义 |
|---|---|---|---|
| `signal` | `AbortSignal` | 可选 | 调用方控制的取消信号 |

这个类型的职责只是表达“调用方何时可以结束读”。它不接受网络身份，也不隐含任何远端超时。真正的底层连接资源清理责任属于实现方，但迭代对象的迭代终止必须由消费者负责。

### ProcessLocalStreamResult

结果是一个联合：

| 分支 | 关键字段 | 含义 |
|---|---|---|
| 成功 | `ok: true`、`source` | 可为 `AsyncIterable` 或普通 `Iterable` |
| 失败 | `ok: false`、`status`、`body` | 同步可获得的传输或协议错误 |

```mermaid
flowchart TD
    Call["调用方构造 ProcessLocalContext"] --> Api["会话 API"]
    Api --> Result{"结果 ok 吗"}
    Result -->|否| Error["读取 status 与 body"]
    Result -->|是| Iterate["遍历 source"]
    Iterate --> Early{"调用方是否需要提前停止"}
    Early -->|是| Dispose["关闭迭代并释放下游"]
    Early -->|否| Consume["消费直到完成"]
    Consume --> Complete["完成"]
    Dispose --> Complete
```

**图表来源**
- [packages/agent-modules/conversation-contract/src/process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)

### 取消信号与迭代终止责任

消费约定有三点：

1. 如果 `source` 是 `AsyncIterable`，调用方应使用 `for await…of` 或显式 `return()`；如果忽略 `return()`，可能使上游 frame 缓冲、数据库查询或网络管道无法及时关闭。
2. 即使出现业务异常，也应保证 `finally` 中结束迭代。
3. `AbortSignal` 由调用方管理；上游可以根据取消停止生产，但这不解除调用方结束已打开迭代的责任。

local-runtime-v2 将具体流帧映射成 `SessionStreamFrameView`，并把会话状态、转轮终端信号、运行时事件等内容统一到统一序列中，最后再包装为 `ProcessLocalStreamResult`。调用方不应自己维护 `type` 字段，而应依赖该映射；否则可能与 TUI 或 SDK 视图不一致。

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Api as "会话 API"
    participant Mapper as "流帧映射"
    participant Upstream as "上游帧源"

    Caller->>Api: "创建带有 AbortSignal 的流"
    Api-->>Caller: "ProcessLocalStreamResult"
    Caller->>Mapper: "开始迭代"
    Mapper->>Upstream: "拉取帧"
    Upstream-->>Mapper: "SessionFrame"
    Mapper-->>Caller: "SessionStreamFrameView"
    Caller->>Mapper: "提前调用 return()"
    Mapper->>Upstream: "关闭上游迭代器"
```

**图表来源**
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:20-120](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L20-L120)
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts:110-140](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts#L110-L140)

**本节来源**
- [packages/agent-modules/conversation-contract/src/process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:20-120](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L20-L120)

## shared 层全局事件、错误码与会话消息身份

### USER_SEND_RESTRICTED_ERROR_CODE = 40320

这个常量表示用户被后端限制发送消息。它属于“业务拒绝”，不是 LLM 错误：

- 只限制发消息，不代表账号被完全封禁；
- 界面根据错误码做展示文案与操作禁用；
- 因为它被直接写进响应的 `errorCode`，上游不应把它放入 `LLM_ERROR_CODES`；
- 文档语义明确其为“不可重试”。

消费端应当把该码视为一次性用户体验问题，而不是反复重放请求的理由。

### GLOBAL_EVENT_TYPES 与完全限定事件类型

`GLOBAL_EVENT_TYPES` 是一个完全限定常量数组，并通过 `as const satisfies readonly (keyof GlobalEventPayloadMap)[]` 约束为 payload map 的键。这意味着：

- 新增事件必须先在 `GlobalEventPayloadMap` 定义；
- 不能在数组之外添加未定义的事件；
- `GlobalEventType` 由 payload map 的 key 推导；
- `GlobalEventInput<Type>` 以 type/payload 双字段结构输出联合对象；
- 内部还维护一个基于该数组的 `ReadonlySet`，便于快速校验事件名称是否为受管类型。

事件的完整契约由以下部分组成：

| 概念 | 类型或值 | 作用 |
|---|---|---|
| 事件名称集合 | `GLOBAL_EVENT_TYPES` | 产品事件白名单 |
| 事件键 | `GlobalEventType` | 由 payload map 推导的受限字符串 |
| 输入对象 | `GlobalEventInput<Type>` | `{ type, payload }` |
| Payload 映射 | `GlobalEventPayloadMap` | 每个事件对应的负载类型 |
| 压缩 Token 用量 | `CompactionTokenUsage` | input/output/cache/total tokens 与是否未完成 |
| MCP 认证目标 | `GlobalMcpAuthTarget` | user/project/plugin server 标识 |
| MCP 认证状态 | `GlobalMcpAuthState` | 从 unknown 到 authorized/failed 的全状态集 |
| MCP 认证尝试结果 | `GlobalMcpAuthAttemptOutcome` | authorized/failed/cancelled/expired |
| 会话终端负载 | `SessionTerminalPayload` | 会话结束所需的最小事实 |
| 线程目标状态原因 | `GlobalThreadGoalStatusReason` | 目标完成、暂停、阻塞与预算/用量限制原因 |
| 线程目标等待原因 | `GlobalThreadGoalWaitReason` | 处于 active 但未开始下一轮的原因 |

#### CompactionTokenUsage

| 字段 | 类型 | 含义 |
|---|---|---|
| `inputTokens` | `number` | 输入 Token |
| `outputTokens` | `number` | 输出 Token |
| `cacheReadTokens` | `number` | 缓存读 Token |
| `cacheWriteTokens` | `number` | 缓存写 Token |
| `totalTokens` | `number` | 汇总 Token |
| `incomplete` | `boolean` | 压缩是否未完成 |

#### GlobalMcpAuthState

| 取值 | 含义 |
|---|---|
| `unknown` | 状态尚不清楚 |
| `not_required` | 无需认证 |
| `static` | 静态配置可用 |
| `needs_auth` | 需要用户介入认证 |
| `authorizing` | 正在认证 |
| `authorized` | 认证成功 |
| `needs_reauth` | 需要重新认证 |
| `failed` | 认证失败 |

#### GlobalMcpAuthTarget

| 字段 | 类型 | 可选性 | 含义 |
|---|---|---|---|
| `kind` | `'user' \| 'project' \| 'plugin'` | 必选 | 目标范围 |
| `serverName` | `string` | 必选 | MCP 服务器名 |
| `pluginName` | `string` | 可选 | 插件名 |
| `pluginMarketplace` | `string` | 可选 | 市场来源 |
| `pluginSource` | `string` | 可选 | 插件来源 |
| `sessionId` | `string` | 可选 | 会话范围 |
| `workspaceRoot` | `string` | 可选 | 工作区根 |

#### SessionTerminalPayload

| 字段 | 类型 | 可选性 | 含义 |
|---|---|---|---|
| `sessionId` | `string` | 必选 | 会话 ID |
| `agentName` | `string` | 必选 | 所属 Agent |
| `turnId` | `string` | 必选 | 轮次 ID |
| `status` | `"finished" \| "error" \| "aborted" \| "interrupted"` | 必选 | 终端状态 |
| `goalId` | `string` | 可选 | 线程目标 ID |
| `waitingForUser` | `boolean` | 可选 | 是否仍在等待用户 |
| `hasNextStepCard` | `true` | 可选 | 存在 NextStep 卡片 |
| `taskId` | `string` | 可选 | Task 标识 |
| `source` | 内部源 | 可选 | 来源 |
| `date` | `string` | 可选 | 时间戳 |
| `error` | `string` | 可选 | 错误消息 |
| `errorCode` | `number` | 可选 | 错误码 |
| `errorSource` | `string` | 可选 | 错误来源 |
| `errorDetail` | `string` | 可选 | 错误详情 |
| `errorProviderId` | `string` | 可选 | 错误提供方 |

#### GlobalThreadGoalStatusReason

状态原因分四类：

1. 完成原因：worker proposal、verifier met、user requested。
2. 暂停原因：用户手动暂停、撤回、消息投递失败、基础设施可重试、会计不可用、问卷失败、验证器不可用或协议/运行时/预算/能力问题、路由不可用、长时间无进展等。
3. 阻塞原因：worker 报告、安全策略、验证器认为不可能。
4. 预算或用量限制：token、主轮次、active time、provider quota、rate limit。

这些原因比单纯的成功/失败更重要：UI 和产品逻辑应根据 `paused` 与 `blocked` 决定是否可以重试，以及应向用户展示什么提示。

#### GlobalThreadGoalWaitReason

它表示 active 目标为何没有开始下一个 turn，与 `status` 正交：

| 值 | 含义 |
|---|---|
| `questionnaire` | 等待问卷 |
| `permission` | 等待权限 |
| `plan` | 等待计划 |
| `required_background` | 等待后台任务 |
| `automation_owner_conflict` | 自动化所有者冲突 |
| `dependency_unavailable` | 依赖不可用 |
| `verification` | 等待验证 |
| `unknown` | 原因未知 |

#### type/payload 双字段结构

`GlobalEventInput<Type>` 以 `type` 和 `payload` 组成事件：

```json
{
  "type": "session.start",
  "payload": {
    "sessionId": "example-session-id",
    "agentName": "example-agent",
    "turnId": "example-turn-id",
    "status": "finished"
  }
}
```

消费者应按 `event.type` 分发，再读取对应 payload 的字段；不要假设所有事件都包含相同字段。`GLOBAL_EVENT_TYPES` 是类型层面的白名单，但若某个实现缺少事件枚举成员，运行期仍可能发生未分发分支；因此健壮实现应至少处理已知类型之外的未知事件，而不是抛错。

### INTERNAL_TURN_ID_PREFIX 与 isServerOwnedTurnId

| 内容 | 值或规则 |
|---|---|
| 内部标识前缀 | `mavis-internal:` |
| 生成函数 | `createInternalTurnId(scope, id)` |
| 服务端 owned 前缀 | `mavis-internal:` 以及 `plan-enter:`、`plan-review:`、`plan-review-feedback:` |
| 校验函数 | `isServerOwnedTurnId(value)` |

生成方式是拼接前缀、scope 和 id，形成 `<prefix><scope>:<id>`。校验函数判断任意传入值是否应由运行时工作流持有，而不是由公共调用方构造。若公共调用方伪造服务端标识，会破坏轮次所有权语义；因此该校验是生产者和消费者之间的安全边界。

### TURN_LIFECYCLE_MESSAGE_KINDS

消息生命周期标记包括：

| 值 | 说明 |
|---|---|
| `compaction_start` | 压缩开始 |
| `compaction` | 压缩片段 |
| `compaction_failed` | 压缩失败 |
| `review_start` | 审查开始 |
| `review_failed` | 审查失败 |
| `review_aborted` | 审查中止 |
| `review_interrupted` | 审查被中断 |

这些标记的模型角色为 `assistant`，以便它们与对话一起持久化和渲染；但它们本质是运行时记账：

- 不属于模型回复；
- 不消耗 turn step；
- 不承载 turn answer；
- 不提供 `review_result`，因为审查运行时把审查结果改写回模型自身的最终回复类型。

`isTurnLifecycleMessageKind` 在 `kind` 为空时也返回 `false`，避免把 undefined 误判为生命周期消息。

### turn-identity 与 turn-message-kind 的消费示意

```mermaid
flowchart TD
    Value["外部 turnId 或 message.kind"] --> IdentityCheck{"是否内部或服务端拥有"}
    IdentityCheck -->|是| Reject["拒绝公共调用方创建或改写"]
    IdentityCheck -->|否| UseValue["允许作为普通轮次标识"]

    KindValue["消息 kind"] --> LifecycleCheck{"是否生命周期消息"}
    LifecycleCheck -->|是| AssistantRole["使用 assistant 角色记录"]
    LifecycleCheck -->|是| NoTurnStep["不消耗 turn step"]
    LifecycleCheck -->|否| NormalFlow["正常模型消息或工具消息"]
```

**图表来源**
- [packages/shared/src/turn-identity.ts:1-19](file://packages/shared/src/turn-identity.ts#L1-L19)
- [packages/shared/src/turn-message-kind.ts:1-30](file://packages/shared/src/turn-message-kind.ts#L1-L30)

**本节来源**
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)
- [packages/shared/src/global-events.ts:1-48](file://packages/shared/src/global-events.ts#L1-L48)
- [packages/shared/src/global-events.ts:57-200](file://packages/shared/src/global-events.ts#L57-L200)
- [packages/shared/src/turn-identity.ts:1-19](file://packages/shared/src/turn-identity.ts#L1-L19)
- [packages/shared/src/turn-message-kind.ts:1-30](file://packages/shared/src/turn-message-kind.ts#L1-L30)

## NextStep 卡片与 turn 步骤收敛契约

### 常量与标签长度

| 常量 | 值 | 约束点 |
|---|---|---|
| `NEXT_STEP_APP_ACTIONS` | `commit`、`review_changes`、`new_session`、`archive_session` | 允许的应用动作白名单 |
| `NEXT_STEP_ASK_TARGET` | 50 | 要求模型保持的问题长度 |
| `NEXT_STEP_ASK_MAX` | 200 | 卡片可显示的最大问题长度 |
| `NEXT_STEP_RECAP_MAX` | 96 | 生产者可展示的回顾长度；旧历史可达 150 |
| `NEXT_STEP_MAX_ACTIONS` | 4 | 动作总数上限 |
| `NEXT_STEP_LABEL_MIN` | 2 | reply label 最少字符数 |
| `NEXT_STEP_LABEL_MAX` | 40 | reply label 最多字符数 |

其中 150 来自历史兼容性：旧历史可能保留最长约 150 的回顾，而新的长期回顾超过 96 就不会保留，因此 reader 对 `recap` 采用 150 的上限进行兼容判断。

### NextStepAction

| 字段 | 类型 | 可选性 | 说明 |
|---|---|---|---|
| `kind` | `'reply' \| 'app_action'` | 必选 | 动作种类 |
| `label` | `string` | reply 必选 | 原文转发为用户消息 |
| `recommended` | `boolean` | 可选 | 显式推荐状态 |
| `action` | `NextStepAppAction` | app_action 必选 | 应用动作 |
| `payload` | `string` | app_action 可选 | 动作载荷，最多 500 个 Unicode 码点 |

### NextStepCardData 的 schema_version: 1 稳定契约

| 字段 | 类型 | 可选性 | 含义 |
|---|---|---|---|
| `kind` | `'wrap_up'` | 必选 | 卡片种类 |
| `schema_version` | `1` | 必选 | 稳定版本；旧历史不存在即拒绝 |
| `recap` | `string` | 可选 | 回顾；过长时不存在 |
| `ask` | `string` | 可选 | 用户问题 |
| `actions` | `NextStepAction[]` | 可选 | 动作 |
| `selectionMode` | `'single' \| 'multiple'` | 可选 | 选择模式 |
| `allowOther` | `boolean` | 可选 | 是否允许其他输入 |
| `blocked` | `boolean` | 必选 | 是否阻塞 |
| `waiting_for_user` | `boolean` | 必选 | 是否等待用户 |
| `turn_id` | `string` | 必选 | 轮次标识 |

最小合法 JSON 有两种常见形态：

**问答型卡片**

```json
{
  "kind": "wrap_up",
  "schema_version": 1,
  "turn_id": "example-turn-id",
  "blocked": false,
  "waiting_for_user": false,
  "ask": "继续吗？",
  "actions": [
    { "kind": "reply", "label": "继续" },
    { "kind": "app_action", "action": "commit", "recommended": true }
  ]
}
```

**纯回顾型卡片**

```json
{
  "kind": "wrap_up",
  "schema_version": 1,
  "recap": "已完成修改，待验证。",
  "turn_id": "example-turn-id",
  "blocked": false,
  "waiting_for_user": false
}
```

### readNextStepCard：废弃字段兼容逻辑

`readNextStepCard` 接受对象或字符串化 result，并以 `{ details }` 包裹解析。其核心兼容策略为：

1. 字符串先 `JSON.parse`；解析失败返回 `undefined`。
2. 外层必须是对象，且 `isError` 不为 `true`。
3. `details` 必须是对象，`kind` 必须是 `wrap_up`，`schema_version` 必须等于 1。
4. `suppressed === true` 直接拒绝。
5. `recap` 若是字符串，必须非空、非纯空白，且 Unicode 码点长度不超过 150。
6. `turn_id` 必须是有效字符串。
7. `blocked` 与 `waiting_for_user` 必须是布尔值。
8. 若有 `ask`，必须是有效字符串且不大于 `NEXT_STEP_ASK_MAX`。
9. `actions` 若有，必须是数组且长度不超过 `NEXT_STEP_MAX_ACTIONS`。
10. `waiting_for_user` 必须与 `blocked` 一致。
11. 若存在旧的 `items` 或 `questions` 字段，不还原决定或等待状态，只回退为可读的回顾；若无回顾则拒绝。
12. 若既无 `recap` 又无 `ask`，卡片没有可展示内容，返回 `undefined`。
13. 若存在 actions 但没有 ask，且 blocked 也为真，则拒绝。
14. 通过 `validSelection` 校验 selectionMode、allowOther 与 app action 限制。
15. 最终只输出当前 schema 能理解且安全的字段。

测试用例覆盖了字符串反序列化、超长 ask、recap-only、legacy items/questions、host marker 丢弃、未知 future action 保留其余 actions、recommend 非布尔拒绝等边界。

### breaksAppActionLimits：生产者/消费者共同边界

对于含 `app_action` 的卡片，限制条件为：

- 任一 action 的 `kind` 是 `app_action`；
- 并且出现以下之一：`selectionMode === 'multiple'`、`allowOther === true`、action 数量大于 2。

该函数同时被 producer（模型修正输入）和 reader（无效卡片检查）使用，从而保证双方对“app action 必须单一按钮且不允许自由输入”的规则一致。

### isNextStepAction 与 trimNextStepActions

`isNextStepAction` 先排除非法 `recommended`，再按 `kind` 分支：

- `reply`：必须有非空 label，长度介于 2 到 40 之间；
- `app_action`：`action` 必须在 `NEXT_STEP_APP_ACTIONS` 中，`payload` 若有则最多 500 个 Unicode 码点。

`trimNextStepActions` 的作用是移除当前环境不支持的 app action，但保留 `ask`。这模拟了 TUI 收到后端返回的历史卡片、但本地已禁用某些功能的场景。若所有 app action 都被移除，仍保留问题，让用户在 composer 中回复；若连问题也没有，最终只返回不含 `actions` 的卡片。

```mermaid
flowchart TD
    Input["原始 card 或字符串"] --> Parse["解析 details"]
    Parse --> Version{"schema_version 为 1"}
    Version -->|否| Reject["返回 undefined"]
    Version -->|是| Required["校验 recap / turn_id / blocked / waiting_for_user"]
    Required --> Legacy{"存在 items 或 questions"}
    Legacy -->|是| Fallback["退回仅可读回顾"]
    Legacy -->|否| ShowContent{"有 recap 或 ask"}
    ShowContent -->|否| Reject
    ShowContent -->|是| Actions["校验 actions 数量"]
    Actions --> Selection{"selectionMode / allowOther 合法"}
    Selection -->|否| Reject
    Selection -->|是| AppLimits{"breaksAppActionLimits"}
    AppLimits -->|是| Reject
    AppLimits -->|否| Output["输出规范化卡片"]
```

**图表来源**
- [packages/shared/src/next-step.ts:49-120](file://packages/shared/src/next-step.ts#L49-L120)
- [packages/shared/src/next-step.ts:120-191](file://packages/shared/src/next-step.ts#L120-L191)

### 生产者与消费者边界总览

| 组件 | 职责 |
|---|---|
| wrap-up 生产者 | 生成 `schema_version: 1` 的 `wrap_up` 卡片 |
| agent-extension | 消费结果、丢弃未来 action、必要时调用 `trimNextStepActions` |
| agent-runtime | 导出 `readNextStepCard`、`isNextStepAction`、`trimNextStepActions`、`breaksAppActionLimits` |
| agent-core | 向上层暴露相同的 shared 契约工具 |
| TUI | 渲染回顾、问题与可用按钮 |
| local-runtime-v2 | 使用产物进入会话结果与历史恢复 |

测试用例明确表明：未来的 action 不会被路由成 reply，未知 action 被过滤而剩余合法动作保留，多选项配合 app action 被视为非法，且推荐状态只能由 `recommended` 字段表达，不应从数组位置推断。

**本节来源**
- [packages/shared/src/next-step.ts:1-191](file://packages/shared/src/next-step.ts#L1-L191)
- [packages/shared/test/unit/next-step.test.ts:1-94](file://packages/shared/test/unit/next-step.test.ts#L1-L94)

## 依赖关系与消费者路径

这些契约不是孤立类型，而是被 TUI、local-runtime-v2、Agent 扩展和 SDK 相关模块共同消费：

```mermaid
graph TB
    subgraph "conversation-contract"
      CcIndex["index.ts<br/>Session、Task 模型选择、轮次输入"]
      CcLocal["process-local.ts<br/>ProcessLocalContext 与流结果"]
    end

    subgraph "shared"
      Errors["platform-error-codes.ts"]
      Events["global-events.ts"]
      Identity["turn-identity.ts"]
      MessageKind["turn-message-kind.ts"]
      NextStep["next-step.ts"]
    end

    subgraph "local-runtime-v2"
      ProcApp["process-local-application-contract.ts"]
      ProcHost["process-local-host-contract.ts"]
      StreamDel["session-stream-delivery.ts"]
    end

    subgraph "上层消费者"
      Tui["TUI"]
      AgentExt["Agent extension"]
      AgentCore["agent-core"]
      AgentRuntime["agent-runtime"]
    end

    CcIndex --> ProcHost
    CcLocal --> ProcApp
    CcLocal --> StreamDel
    Events --> ProcApp
    Events --> ProcHost
    Identity --> AgentExt
    MessageKind --> AgentExt
    NextStep --> AgentExt
    NextStep --> AgentCore
    NextStep --> AgentRuntime
    ProcApp --> Tui
    StreamDel --> Tui
    Events --> AgentExt
```

**图表来源**
- [packages/agent-modules/conversation-contract/src/index.ts:1-30](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L30)
- [packages/agent-modules/conversation-contract/src/process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)
- [packages/shared/src/next-step.ts:1-40](file://packages/shared/src/next-step.ts#L1-L40)
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts:1-25](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts#L1-L25)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-30](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L30)

### 各消费者路径

**TUI**

TUI 通过 local-runtime-v2 的 process-local 接口获得会话流与全局事件。它消费：

- `ProcessLocalStreamResult` 的 `ok.source`；
- `session-stream-delivery.ts` 映射出的 `SessionStreamFrameView`；
- `GLOBAL_EVENT_TYPES` 所描述的产品事件；
- `NextStep` 卡片的回顾、问题与动作；
- `ConversationSource`、`ConversationSessionKind`、会话状态等。

TUI 不应自行构建 `process-local.context` 的网络相关信息，因为该上下文只承载 `signal`。

**local-runtime-v2**

local-runtime-v2 是这些契约的重要装配者：

- host contract 使用 `GlobalEventInput`、`ConversationPluginAgentDefinition`、`ConversationSessionKind`、`ConversationTaskModelSelection`；
- application contract 定义 `events.watch(signal)`，其返回值为 AsyncGenerator 风格的订阅，同样强调取消上下文；
- stream delivery 把运行时 frame 转为 process-local stream result，并将 `[DONE]`、会话状态、转轮终端等信息合并。

**Agent 扩展与 core/runtime**

`agent-extension/src/wrap-up.ts` 直接使用 `readNextStepCard`、`trimNextStepActions` 与 `isNextStepAction`，并在 available actions 受限的情况下裁剪卡片。`agent-core` 和 `agent-runtime` 把 next-step 的四个关键函数作为公开契约的一部分对外再导出。

**SDK**

SDK 相关模块通过 shared 层的通用类型获取平台错误、turn 标识、消息生命周期类别和 next-step 数据结构；它们的稳定性优先于具体 transport 细节。

**本节来源**
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts:1-200](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts#L1-L200)
- [packages/local-runtime-v2/src/application/session/process-local-host-contract.ts:1-120](file://packages/local-runtime-v2/src/application/session/process-local-host-contract.ts#L1-L120)
- [packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts:1-60](file://packages/local-runtime-v2/src/application/conversation/session-stream-delivery.ts#L1-L60)

## 故障排查与向后兼容边界

### conversation-contract

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 列表查询过慢 | 缺少 cursor/limit/scanLimit | 增加游标或限制扫描范围 |
| 标题未显示 | 输入含过多空白或超出 50 个 Unicode 码点 | 使用 `normalizeConversationSessionTitle`，不要手动截断 |
| Task 模型被意外覆盖 | 传入了空对象而非 undefined | 使用 `hasConversationTaskModelSelection` 判断 |
| 工作树路径不一致 | 同时设置 `runLocation` 与 `runLocationRequest` | 保持互斥 |
| Turn 提交被拒绝 | 已有活跃 Turn、压缩进行中或队列冲突 | 根据 `ConversationTurnRejectionReason` 分支 |
| 插入失败 | `idempotencyKey` 或 `dedupeKey` 不一致 | 保持幂等键在同一重试范围内不变 |

### process-local

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 内存或句柄未释放 | 未在 `finally` 中结束迭代 | 始终调用 `return()` |
| 流在取消后继续推进 | 仅设置了 `signal`，未消费 `return` | 由调用方负责提前退出迭代 |
| 并发读取抛出错误 | 同一个映射迭代器被多个 `next` 路径同时使用 | 每次只启用一个消费者 |
| 前端拿到未识别 `type` | 绕过了 stream delivery 的映射 | 使用 `openV2SessionStream` 或统一的映射结果 |

### global-events

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 新增事件编译失败 | `GLOBAL_EVENT_TYPES` 未存在于 payload map | 先在 `GlobalEventPayloadMap` 定义 |
| 事件类型未分发 | 运行期事件不在当前白名单 | 按 `type` 分发，并对未知事件给出兜底行为 |
| MCP 认证状态卡住 | 卡在 `needs_auth` 或 `needs_reauth` | 按目标 kind/serverName 引导重新认证 |
| 目标等待原因未知 | goal 状态与 wait reason 未同步 | 按 `executionWait.reason` 展示，并在不可恢复时降级 |

### next-step

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 卡片整体消失 | `schema_version !== 1` 或 `suppressed` | 视为不支持或隐去 |
| 只有回顾，没有问答题 | review_only 合法 | 仅展示回顾 |
| `waiting_for_user` 与 `blocked` 不一致 | 旧数据或非法卡片 | 整个卡片拒绝 |
| App action 导致多选 | `selectionMode=multiple` 或 `allowOther=true` | 整体拒绝 |
| 某个 action 不被认识 | action 为 future 或不合法 | 过滤掉该 action，保留卡片其余部分 |
| 按钮被全部裁剪 | 环境 unavailable 且无 question | 最终去除 `actions` |
| `recommended` 丢失或异常 | 非 boolean 或历史 format | 仅保留合法字段，不推测位置 |

### platform-error-codes

| 现象 | 可能原因 | 建议处理方式 |
|---|---|---|
| 用户仍可看到重试按钮 | 把 40320 当作普通网络错误 | 直接按 `USER_SEND_RESTRICTED_ERROR_CODE` 处理，不进行自动重试 |
| 错误码被误报给 LLM | 混入 LLM 错误通道 | 不要放入 `LLM_ERROR_CODES` |
| 用户仍然被封号 | 把限制理解为封禁 | 40320 仅代表发送受限，需另查账号状态 |

**本节来源**
- [packages/shared/test/unit/next-step.test.ts:1-94](file://packages/shared/test/unit/next-step.test.ts#L1-L94)
- [packages/shared/src/next-step.ts:49-191](file://packages/shared/src/next-step.ts#L49-L191)
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)

## 结论

conversation-contract 的核心作用是定义会话实体、Task 模型覆盖、工作树申请、轮次提交与队列行为的查询层契约；它关注“应该存什么、应该怎么查”，而不是一份跨网络传输格式。ProcessLocalContext 与 ProcessLocalStreamResult 则是进程内流消费的极简边界：调用方拥有取消权，也必须承担迭代终止责任。

shared 层把这些契约进一步拆成四组相对独立的数据主题：

1. 平台业务错误码：40320 代表发送受限，不是模型错误，也不应重试。
2. 全局事件：以 `GLOBAL_EVENT_TYPES` 和 `GlobalEventPayloadMap` 形成类型强约束，事件一律以 `type`+`payload` 分发。
3. 轮次标识与消息生命周期：`INTERNAL_TURN_ID_PREFIX` 与 `TURN_LIFECYCLE_MESSAGE_KINDS` 把 runtime 内部记账和普通模型回复分开。
4. NextStep 卡片：以 `schema_version: 1` 作为稳定契约起点，`readNextStepCard`、`isNextStepAction`、`trimNextStepActions`、`breaksAppActionLimits` 分别承担兼容解析、动作校验、可用动作裁剪与单按钮规则校验。

在实际工程中，最容易出现漂移的地方有三处：新增事件忘记同步 payload map、在 query options 中遗漏 scanLimit 或 cursor、以及在 next-step 卡片中假定动作顺序或位置可以表达推荐。按照现有类型的边界实现校验与降级，可以让 TUI、local-runtime-v2、Agent 扩展与 SDK 继续使用同一份真实语义。