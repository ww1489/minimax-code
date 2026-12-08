# 本地 CLI RPC 接口参考

<cite>
**本文引用的文件**
- [packages/protocol/src/local.ts](file://packages/protocol/src/local.ts)
- [packages/protocol/package.json](file://packages/protocol/package.json)
- [packages/protocol/src/index.ts](file://packages/protocol/src/index.ts)
- [packages/local-runtime-v2/src/application/session/process-local-application-contract.ts](file://packages/local-runtime-v2/src/application/session/process-local-application-contract.ts)
</cite>

## 目录

1. [文档范围与术语](#文档范围与术语)
2. [连接与调用模型](#连接与调用模型)
3. [方法总览与使用流程](#方法总览与使用流程)
4. [按功能分组的 RPC 输入输出规范](#按功能分组的-rpc-输入输出规范)
5. [幂等性、工作区状态影响与错误约定](#幂等性工作区状态影响与错误约定)
6. [参数 JSON Schema 与枚举值完整引用](#参数-json-schema-与枚举值完整引用)
7. [常见故障与调试建议](#常见故障与调试建议)

---

### 文档范围与术语

本文以 `packages/protocol/src/local.ts` 中声明的接口为权威定义，描述本地 CLI（`mcode exec`）与其内部本地运行时之间使用的本地进程协议。该模块本身只导出数据结构，不暴露 HTTP 路由或客户端；实际路径由调用方通过本地 RPC 封装转发到运行时报错。

协议中的关键字面量语义如下：

| 术语 | 含义 |
| --- | --- |
| 会话 ID | 运行时的会话唯一标识符，通常由创建会话返回并用于后续所有会话级操作 |
| 根会话 | 某个 Agent 的主会话，可通过名称查询或替换 |
| 队列项 | 尚未进入轮次的用户消息，可列表、读取、更新、重排和删除 |
| 变更集 | 一轮 AI 助手处理产生的文件变更记录编号，可用于获取 diff 或回滚 |
| 时间戳 | 除非另有说明，时间字段均为 Unix 毫秒整数 |

**本节来源**
- [packages/protocol/src/local.ts:1-20](file://packages/protocol/src/local.ts#L1-L20)

---

### 连接与调用模型

#### 进程启动流程

```mermaid
flowchart TD
    Start["执行 mcode exec"] --> Resolve["解析本地代码包与进程入口"]
    Resolve --> LaunchRuntime["在本地进程中启动运行时服务"]
    LaunchRuntime --> BindPort["绑定临时端口"]
    BindPort --> Discover{"探测可用端口"}
    Discover -->|找到可用端点| Connect["建立本地 RPC 通道"]
    Discover -->|超时或未就绪| Retry["等待并重试"]
    Retry --> Discover
    Connect --> Ready["进入方法调用阶段"]
    Connect --> Timeout["超出连接超时时间"]
    Timeout --> ReportError["报告运行时未就绪错误"]
```

**图表来源**
- [packages/protocol/src/local.ts:1-20](file://packages/protocol/src/local.ts#L1-L20)
- [packages/protocol/package.json:1-18](file://packages/protocol/package.json#L1-L18)

`mcode exec` 作为 CLI 调用入口，会启动本地运行时进程，并通过 TCP 或命名管道连接到运行时内部服务。协议模块的职责是统一请求与响应结构，而不是实现网络细节。连接失败、端口不可用或握手超时时，调用方应向上抛出非业务错误；业务层错误则由响应的 `error` 与 `code` 字段表达。

#### 通用调用约定

| 层面 | 约定 |
| --- | --- |
| 方法名 | 对应本仓库中的 `Input` / `Result` 接口对，例如 `CreateSessionInput` 与 `CreateSessionResult` |
| 会话作用域 | 需要指定 `id`、`name`、`sessionId` 等方法优先使用该显式标识 |
| 返回值 | 成功时返回结果对象；可选结果字段可能为 `undefined` |
| 错误形式 | 上层封装抛出的传输层错误包含 `body` 和 `error`；部分接口还在结果对象内提供 `error` 与 `code` |
| 幂等策略 | 对重复写入请求使用客户端请求 ID 或服务端去重策略进行防重 |

#### 调用方错误处理推荐

```mermaid
flowchart TD
    Call["发起本地 RPC 请求"] --> NetworkOK{"网络连接成功？"}
    NetworkOK -->|否| HandleTransport["捕获传输错误<br/>重试或上报诊断信息"]
    NetworkOK -->|是| Parse["解析响应体"]
    Parse --> HasBody{"存在 body？"}
    HasBody -->|否| ReturnSuccess["按结果类型消费数据"]
    HasBody -->|是| CheckError{"error 是否为空？"}
    CheckError -->|否| Classify["根据 code 分类重试、升级或终止"]
    CheckError -->|是| ReturnData["消费 data 字段"]
```

这种分层处理方式可以区分“找不到本地运行时”“JSON 解析失败”和“服务端拒绝请求”三类情况，避免把网络中断误判为具体的会话逻辑错误。

---

### 方法总览与使用流程

#### 查询 → 控制 → 管理流程

对于新用户，建议按“先读后改”的顺序学习。

```mermaid
flowchart TD
    QueryGroup["查询阶段"] --> GetRoot["GetRootSession"]
    QueryGroup --> GetMessages["GetMessages"]
    QueryGroup --> Peek["GetPeekContext"]
    QueryGroup --> Diff["GetSessionDiff"]
    QueryGroup --> Usage["GetSessionUsage"]
    QueryGroup --> History["GetSessionSourceHistory"]
    QueryGroup --> Detail["GetSessionSourceDetail"]
    QueryGroup --> Summaries["ListSessionInputSummaries"]
    ControlGroup["控制阶段"] --> Create["CreateSession"]
    ControlGroup --> Update["UpdateSession"]
    ControlGroup --> Send["EnqueueMessage"]
    ControlGroup --> Resume["ResumeSession"]
    ControlGroup --> Inspect["InspectTurnContinuation"]
    ControlGroup --> Continue["ContinueTurn"]
    ControlGroup --> Abort["AbortSession"]
    ControlGroup --> Steer["SteerSession"]
    ManagementGroup["管理阶段"] --> Archive["ArchiveSession"]
    ManagementGroup --> Compress["CompressSession"]
    ManagementGroup --> Delete["DeleteSession"]
    ManagementGroup --> Replace["ReplaceRootSession"]
    ManagementGroup --> Agents["ListAgents"]
    ManagementGroup --> Plugins["listPlugins"]
```

[此图为概念性流程图，不对应单一代码文件，因此不附加图表来源]

#### 方法分组速查

| 分组 | 主要方法 |
| --- | --- |
| 会话生命周期 | `CreateSession`、`UpdateSession`、`DeleteSession`、`ArchiveSession`、`CompressSession` |
| 根会话访问 | `GetRootSession`、`ReplaceRootSession` |
| 会话内容 | `GetMessages`、`GetSessionDiff`、`GetSessionUsage`、`GetPeekContext` |
| 历史溯源 | `ListSessionInputSummaries`、`GetSessionSourceHistory`、`GetSessionSourceDetail` |
| 轮次调度 | `SendMessage`、`ResumeSession`、`InspectTurnContinuation`、`ContinueTurn`、`AbortSession` |
| 队列协作 | `ListQueueMessages`、`GetQueueItem`、`EnqueueMessage`、`UpdateQueueItem`、`SteerSession` |
| 分支与上下文 | `ForkSession`、`GetSessionForkOptions` |
| Agent 与插件 | `ListAgents`、`listPlugins` |

**本节来源**
- [packages/protocol/src/local.ts:915-1000](file://packages/protocol/src/local.ts#L915-L1000)
- [packages/protocol/src/local.ts:1000-1100](file://packages/protocol/src/local.ts#L1000-L1100)
- [packages/protocol/src/local.ts:1430-1470](file://packages/protocol/src/local.ts#L1430-L1470)

---

### 按功能分组的 RPC 输入输出规范

#### 会话创建

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions` 或等效本地方法命名 |
| 方法名 | `CreateSession` |
| 幂等性 | 非幂等 |
| 工作区影响 | 可能在工作区目录创建新会话数据与日志 |
| 必填参数 | `name`：字符串，会话标题或任务名 |
| 可选参数 | `workspaceDir`、`parentSessionId`、`title`、`visibility`、`purpose`、`teamModeOff`、`model`、`runLocation`、`appMode`、`projectId`、`sessionKind`、`expectedAgentInstanceId` |
| 关键参数类型与作用域 | `parentSessionId` 作用于父子分支结构；`model` 由 `ModelSelectionInput` 定义；`sessionKind` 使用 `SessionKind` 枚举 |
| 成功返回值 | `agentName`、`sessionId`、`session` |
| 失败返回 | 上层传输错误包含 `error` 与 `body`；结果对象中的字段可能仅部分返回 |

```mermaid
flowchart TD
    Input["接收 CreateSessionInput"] --> Validate["校验 name 与会话配置"]
    Validate --> Workspace{"是否指定 workspaceDir？"}
    Workspace -->|是| UseCustom["使用指定工作区目录"]
    Workspace -->|否| UseDefault["沿用默认工作区"]
    UseCustom --> Create["持久化会话元数据"]
    UseDefault --> Create
    Create --> Return["返回 agentName、sessionId 与 session"]
```

**图表来源**
- [packages/protocol/src/local.ts:899-915](file://packages/protocol/src/local.ts#L899-L915)

#### 会话更新

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions` 资源级更新 |
| 方法名 | `UpdateSession` |
| 幂等性 | 对相同字段同版本写入可设计为幂等，但协议本身不强制 |
| 工作区影响 | 更新会话元数据，不会直接修改源文件内容 |
| 必填参数 | `id`：目标会话标识 |
| 可选参数 | `title`、`memoryPolicy`、`projectId` |
| 关键参数类型与作用域 | `memoryPolicy` 来自 `SessionMemoryPolicyInput` |
| 成功返回值 | `session` |
| 失败返回 | 错误信息出现在上层 `error` 与 `body` 中 |

#### 会话删除

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions` 删除 |
| 方法名 | `DeleteSession` |
| 幂等性 | 幂等风险较高，应结合调用侧重试保护；若已不存在则可视为安全完成 |
| 工作区影响 | 清理会话相关存储 |
| 必填参数 | `id` |
| 成功返回值 | `success` |
| 失败返回 | `error`、`body` |

#### 会话归档

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions` 归档 |
| 方法名 | `ArchiveSession` |
| 幂等性 | 对同一 `id` 的相同归档状态写入可视为幂等 |
| 工作区影响 | 变更会话归档标记，属于长期元数据变更 |
| 必填参数 | `id` |
| 可选参数 | `archived`：布尔值，控制归档状态 |
| 成功返回值 | `success` |
| 失败返回 | `error`、`body` |

#### 会话压缩

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions` 压缩 |
| 方法名 | `CompressSession` |
| 幂等性 | 不是纯查询；多次调用仍触发一次压缩语义 |
| 工作区影响 | 可能对会话的历史内容进行压缩或清理 |
| 必填参数 | `id` |
| 可选参数 | `archived` |
| 成功返回值 | `success` |
| 失败返回 | `error`、`body` |

#### 根会话查询

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/root` 类路径 |
| 方法名 | `GetRootSession` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `name` |
| 成功返回值 | `session` |
| 失败返回 | `error`、`body` |

#### 根会话替换

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/root` 或等效写入路径 |
| 方法名 | `ReplaceRootSession` |
| 幂等性 | 非幂等，会改变 Agent 的根会话指向 |
| 工作区影响 | 影响 Agent 层面的主会话关系 |
| 必填参数 | `name`、`sessionId` |
| 成功返回值 | `ok` |
| 失败返回 | `error`、`body` |

#### 会话分支

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/fork` 或等价本地方法 |
| 方法名 | `ForkSession` |
| 幂等性 | 非幂等 |
| 工作区影响 | 基于现有会话快照创建子会话 |
| 必填参数 | 来自 `ForkSessionInput`，典型作用域参数包括源会话标识与目标配置 |
| 成功返回值 | `ForkSessionResult` |
| 失败返回 | `error`、`body` |

`ForkSessionResult` 与 `GetSessionForkOptionsResult` 用于表达分支能力与最终分支结果。分支能力查询适合在 UI 展示“能否从当前会话分支”，而创建分支则真正产生新的会话实体。

#### 分支选项查询

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/fork/options` 或等价查询路径 |
| 方法名 | `GetSessionForkOptions` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | 源会话标识 |
| 成功返回值 | `GetSessionForkOptionsResult` |
| 失败返回 | `error`、`body` |

#### 会话差异

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/diff` |
| 方法名 | `GetSessionDiff` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取文件差异，不写入 |
| 必填参数 | `id` |
| 可选参数 | `messageId` |
| 成功返回值 | `diffs`、`changeSetId` |
| 失败返回 | `error`、`body` |

#### 预览会话上下文

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/peek/context` |
| 方法名 | `GetPeekContext` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id` |
| 成功返回值 | `context` |
| 失败返回 | `error`、`body` |

#### 发送消息

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/messages/send` 或 `sendMessage` |
| 方法名 | `SendMessage` |
| 幂等性 | 非幂等，应结合 `clientRequestId` 做调用侧重试防护 |
| 工作区影响 | 将消息加入会话消息流 |
| 必填参数 | 消息所在会话标识 |
| 成功返回值 | `SessionTurnResultView` 或流式消息 |
| 失败返回 | `error`、`body` |

#### 恢复会话

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/resume` 或 `resumeSession` |
| 方法名 | `ResumeSession` |
| 幂等性 | 非幂等 |
| 工作区影响 | 恢复会话轮次或队列的执行状态 |
| 必填参数 | `ResumeSessionInput` 中的会话标识与必要配置 |
| 成功返回值 | 流式执行帧 |
| 失败返回 | `error`、`body` |

#### 检查轮次延续

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/turn/continuation/inspect` |
| 方法名 | `InspectTurnContinuation` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅查询轮次延续状态 |
| 必填参数 | `sessionId` |
| 成功返回值 | `state` 及延续相关信息 |
| 失败返回 | `error`、`body` |

`InspectTurnContinuation` 常用于暂停态 UI 的刷新场景，不应因重复检查而改变轮次状态。

#### 继续轮次

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/turn/continue` |
| 方法名 | `ContinueTurn` |
| 幂等性 | 非幂等 |
| 工作区影响 | 推进轮次，可能写入消息、文件、权限回答或问卷结果 |
| 必填参数 | `sessionId` 与轮次上下文 |
| 成功返回值 | 本轮结果或后续轮次指示 |
| 失败返回 | `error`、`body` |

#### 中止会话

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/abort` |
| 方法名 | `AbortSession` |
| 幂等性 | 非幂等 |
| 工作区影响 | 停止运行中的轮次并标记中止结果 |
| 必填参数 | `id` |
| 成功返回值 | `AbortSessionResult` |
| 失败返回 | `error`、`body` |

#### 转向队列

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/steer` 或排队转向方法 |
| 方法名 | `SteerSession` |
| 幂等性 | 非幂等 |
| 工作区影响 | 向队列投递或切换待执行意图 |
| 必填参数 | `SteerSessionInput` 中的会话标识与转向指令 |
| 成功返回值 | `SteerSessionResult`，包含投递是否成功等标志 |
| 失败返回 | `error`、`body` |

#### 队列消息列表

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/queue` |
| 方法名 | `ListQueueMessages` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取队列快照 |
| 必填参数 | `id` |
| 成功返回值 | `items`、`paused`、`pendingCount` |
| 失败返回 | `error`、`body` |

#### 获取队列项

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/queue/items/{itemId}` |
| 方法名 | `GetQueueItem` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id`、`itemId` |
| 成功返回值 | `item` |
| 失败返回 | `error`、`body` |

#### 入队消息

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/queue/enqueue` |
| 方法名 | `EnqueueMessage` |
| 幂等性 | 非幂等；调用方应通过 `clientRequestId` 控制重复提交 |
| 工作区影响 | 追加到会话队列 |
| 必填参数 | `id` |
| 可选参数 | `content`、`model`、`attachments`、`clientRequestId`、`expiresAt`、`reviewRequest`、`clientIntent` |
| 成功返回值 | `itemId`、`status`、`position` |
| 失败返回 | `error`、`body` |

#### 更新队列项

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/queue/items/{itemId}` |
| 方法名 | `UpdateQueueItem` |
| 幂等性 | 取决于服务实现；协议不强制幂等 |
| 工作区影响 | 修改队列项内容与到期时间 |
| 必填参数 | `id`、`itemId` |
| 可选参数 | `content`、`model`、`attachments`、`expiresAt` |
| 成功返回值 | `item` |
| 失败返回 | `error`、`body` |

#### 获取会话消息

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/{id}/messages` |
| 方法名 | `GetMessages` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id` |
| 可选参数 | `mode`、`limit`、`after`、`before`、`withToolCalls`、`includeReplies`、`includeSystem`、`toolResultInlineBytes` |
| 成功返回值 | `messages`、`turnResults`、`truncated` |
| 失败返回 | `error`、`body` |

#### 会话输入摘要列表

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/{id}/input-summaries` |
| 方法名 | `ListSessionInputSummaries` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id` |
| 可选参数 | `mode`、`limit`、`after`、`before` |
| 成功返回值 | `summaries` |
| 失败返回 | `error`、`body` |

#### 会话用量

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/usage` |
| 方法名 | `GetSessionUsage` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id` |
| 可选参数 | `fromMs`、`toMs` |
| 成功返回值 | `summary` 与 `rows` |
| 失败返回 | `error`、`body` |

#### 会话源历史

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/source-history` |
| 方法名 | `GetSessionSourceHistory` 对应协议中的源历史列表接口 |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | `id` |
| 可选参数 | `mode`、`limit`、`after`、`before` |
| 成功返回值 | 会话源记录列表 |
| 失败返回 | `error`、`body` |

#### 会话源详情

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/sessions/source-detail` |
| 方法名 | `GetSessionSourceDetail` |
| 幂等性 | 幂等 |
| 工作区影响 | 读取源文件的详细信息，属于源文件读取类能力 |
| 必填参数 | `id` 与源记录标识 |
| 成功返回值 | `source` |
| 失败返回 | `error`、`body` |

#### Agent 列表

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | `/api/agents` |
| 方法名 | `ListAgents` |
| 幂等性 | 幂等 |
| 工作区影响 | 仅读取 |
| 必填参数 | 无 |
| 可选参数 | `limit`、`offset`、`search`、`include`、`excludePrimary` |
| 成功返回值 | `agents` |
| 失败返回 | `error`、`body` |

#### 插件列表

| 属性 | 说明 |
| --- | --- |
| HTTP/RPC 语义 | 由运行时报错提供的插件管理与清单接口族，本地协议中的插件能力扩展自 `local.ts` 导出的枚举与契约 |
| 方法名 | `listPlugins` 对应已安装插件与市场插件列表 |
| 幂等性 | 幂等 |
| 工作区影响 | 查询已安装插件、市场插件与运行时技能；插件安装与启用才会产生持久化写入 |
| 必填参数 | 输入接口中的分页与搜索条件 |
| 成功返回值 | 插件清单、安装策略、能力类型与工作区可见范围 |
| 失败返回 | `error`、`body` |

`pluginCapabilityType`、`installedPluginSource`、`skillScope`、`skillSourceType`、`marketplaceCategory` 等枚举共同定义了插件与服务能力的分类方式。

**本节来源**
- [packages/protocol/src/local.ts:450-470](file://packages/protocol/src/local.ts#L450-L470)
- [packages/protocol/src/local.ts:470-500](file://packages/protocol/src/local.ts#L470-L500)
- [packages/protocol/src/local.ts:544-582](file://packages/protocol/src/local.ts#L544-L582)
- [packages/protocol/src/local.ts:599-635](file://packages/protocol/src/local.ts#L599-L635)
- [packages/protocol/src/local.ts:635-688](file://packages/protocol/src/local.ts#L635-L688)
- [packages/protocol/src/local.ts:688-730](file://packages/protocol/src/local.ts#L688-L730)
- [packages/protocol/src/local.ts:730-786](file://packages/protocol/src/local.ts#L730-L786)
- [packages/protocol/src/local.ts:830-895](file://packages/protocol/src/local.ts#L830-L895)
- [packages/protocol/src/local.ts:895-1100](file://packages/protocol/src/local.ts#L895-L1100)
- [packages/protocol/src/local.ts:1430-1470](file://packages/protocol/src/local.ts#L1430-L1470)

---

### 幂等性、工作区状态影响与错误约定

#### 幂等性矩阵

| 方法 | 幂等性 | 判断依据 |
| --- | --- | --- |
| `GetRootSession` | 是 | 纯查询 |
| `GetPeekContext` | 是 | 纯查询 |
| `GetSessionDiff` | 是 | 纯查询 |
| `GetMessages` | 是 | 纯查询 |
| `ListSessionInputSummaries` | 是 | 纯查询 |
| `GetSessionUsage` | 是 | 纯查询 |
| `GetSessionSourceHistory` | 是 | 纯查询 |
| `GetSessionSourceDetail` | 是 | 纯查询，但可能扫描源文件 |
| `ListQueueMessages` | 是 | 纯查询 |
| `GetQueueItem` | 是 | 纯查询 |
| `InspectTurnContinuation` | 是 | 仅读取延续状态 |
| `CreateSession` | 否 | 每次尝试都会生成新的会话视图 |
| `UpdateSession` | 谨慎 | 同版本同字段可视为幂等，协议不保证 |
| `DeleteSession` | 谨慎 | 重复删除需视为成功完成，否则属于不一致 |
| `ArchiveSession` | 谨慎 | 相同 `archived` 值可视为幂等 |
| `CompressSession` | 否 | 触发压缩过程 |
| `ReplaceRootSession` | 否 | 更改 Agent 根会话 |
| `ForkSession` | 否 | 产生新的会话 |
| `SendMessage` | 谨慎 | 应由调用方使用 `clientRequestId` 防重 |
| `ResumeSession` | 否 | 驱动执行状态变更 |
| `ContinueTurn` | 否 | 推进轮次执行 |
| `AbortSession` | 谨慎 | 重复中止可视为成功完成 |
| `SteerSession` | 否 | 改变队列投递意图 |
| `EnqueueMessage` | 谨慎 | 必须依赖 `clientRequestId` 去重 |
| `UpdateQueueItem` | 谨慎 | 取决于服务端并发处理 |
| `ListAgents` | 是 | 纯查询 |
| `listPlugins` | 是 | 纯查询 |

#### 工作区状态影响矩阵

| 状态变化 | 相关方法 |
| --- | --- |
| 创建会话 | `CreateSession`、`ForkSession` |
| 修改会话元数据 | `UpdateSession`、`ReplaceRootSession` |
| 删除会话 | `DeleteSession` |
| 归档会话 | `ArchiveSession`、`CompressSession` |
| 写入消息与轮次 | `SendMessage`、`ResumeSession`、`ContinueTurn`、`AbortSession`、`SteerSession`、`EnqueueMessage`、`UpdateQueueItem` |
| 读取源文件 | `GetSessionSourceHistory`、`GetSessionSourceDetail` |
| 读取项目配置 | `ListAgents`、`listPlugins` |

#### 错误返回结构

| 场景 | 返回结构 |
| --- | --- |
| 连接层失败 | 抛出异常，错误对象附带 `error` 与 `body` |
| 业务失败 | 响应体携带 `error` 字符串与结构化 `code` |
| 字段级失败 | 具体方法返回对象中的 `error`、`success` 或 `ok` |
| 异步轮次失败 | 流式结果中包含 `SessionStreamErrorBody` |

#### 连接与调用时序

```mermaid
sequenceDiagram
    participant Cli as "CLI 调用方"
    participant Runtime as "本地运行时"
    participant Store as "会话与文件存储"

    Cli->>Runtime: "启动 mcode exec 并发现端口"
    Runtime-->>Cli: "返回本地 RPC 通道"
    Cli->>Runtime: "CreateSession"
    Runtime->>Store: "持久化会话元数据"
    Store-->>Runtime: "成功写入"
    Runtime-->>Cli: "返回 sessionId"
    Cli->>Runtime: "GetMessages"
    Runtime->>Store: "读取消息"
    Store-->>Runtime: "消息与轮次结果"
    Runtime-->>Cli: "返回 message 与 turnResult"
```

**图表来源**
- [packages/protocol/src/local.ts:899-915](file://packages/protocol/src/local.ts#L899-L915)
- [packages/protocol/src/local.ts:450-470](file://packages/protocol/src/local.ts#L450-L470)

**本节来源**
- [packages/protocol/src/local.ts:688-700](file://packages/protocol/src/local.ts#L688-L700)
- [packages/protocol/src/local.ts:854-895](file://packages/protocol/src/local.ts#L854-L895)
- [packages/protocol/src/local.ts:915-1000](file://packages/protocol/src/local.ts#L915-L1000)

---

### 参数 JSON Schema 与枚举值完整引用

#### 核心会话参数对象

| 对象名 | 用途 | 关键字段 |
| --- | --- | --- |
| `CreateSessionInput` | 创建会话 | `name`、`workspaceDir`、`parentSessionId`、`title`、`visibility`、`purpose`、`teamModeOff`、`model`、`runLocation`、`appMode`、`projectId`、`sessionKind`、`expectedAgentInstanceId` |
| `UpdateSessionInput` | 更新会话 | `id`、`title`、`memoryPolicy`、`projectId` |
| `DeleteSessionInput` | 删除会话 | `id` |
| `ArchiveSessionInput` | 归档会话 | `id`、`archived` |
| `CompressSessionInput` | 压缩会话 | `id`、`archived` |
| `GetRootSessionInput` | 读取根会话 | `name` |
| `ReplaceRootSessionInput` | 替换根会话 | `name`、`sessionId` |
| `GetSessionUsageInput` | 查询用量 | `id`、`fromMs`、`toMs` |
| `GetPeekContextInput` | 读取预览上下文 | `id` |
| `GetSessionDiffInput` | 获取差异 | `id`、`messageId` |

**本节来源**
- [packages/protocol/src/local.ts:882-895](file://packages/protocol/src/local.ts#L882-L895)
- [packages/protocol/src/local.ts:899-938](file://packages/protocol/src/local.ts#L899-L938)
- [packages/protocol/src/local.ts:961-983](file://packages/protocol/src/local.ts#L961-L983)

#### 队列与消息参数对象

| 对象名 | 用途 | 关键字段 |
| --- | --- | --- |
| `EnqueueMessageInput` | 入队 | `id`、`content`、`model`、`attachments`、`clientRequestId`、`expiresAt`、`reviewRequest`、`clientIntent` |
| `UpdateQueueItemInput` | 更新队列项 | `id`、`itemId`、`content`、`model`、`attachments`、`expiresAt` |
| `ListQueueMessagesInput` | 列出队列 | `id` |
| `GetQueueItemInput` | 读取队列项 | `id`、`itemId` |
| `ReorderQueueInput` | 重排队列 | `id`、`itemIds` |
| `DeleteQueueItemInput` | 删除队列项 | `id`、`itemId` |
| `SendMessageInput` | 发送消息 | 会话标识与消息内容，支持 `model` 与 `attachments` |
| `ResumeSessionInput` | 恢复会话 | 会话标识与恢复参数 |
| `InspectTurnContinuationInput` | 检查轮次延续 | `sessionId` |
| `ContinueTurnInput` | 继续轮次 | 会话标识与上下文 |
| `AbortSessionInput` | 中止会话 | `id` |
| `SteerSessionInput` | 转向队列 | 会话标识与转向指令 |

**本节来源**
- [packages/protocol/src/local.ts:635-688](file://packages/protocol/src/local.ts#L635-L688)
- [packages/protocol/src/local.ts:983-1055](file://packages/protocol/src/local.ts#L983-L1055)

#### Agent 与插件参数对象

| 对象名 | 用途 | 关键字段 |
| --- | --- | --- |
| `ListAgentsInput` | 查询 Agent 列表 | `limit`、`offset`、`search`、`include`、`excludePrimary` |
| `ListAgentsResult` | Agent 清单 | `agents` |
| `GetSessionForkOptionsInput` | 读取分支选项 | 源会话标识 |
| `ListSessionInputSummariesInput` | 读取输入摘要 | `id`、分页与控制字段 |
| `GetSessionSourceHistoryInput` | 读取源历史 | `id`、分页与控制字段 |
| `GetSessionSourceDetailInput` | 读取源详情 | `id`、源记录标识 |

**本节来源**
- [packages/protocol/src/local.ts:1453-1461](file://packages/protocol/src/local.ts#L1453-L1461)
- [packages/protocol/src/local.ts:568-582](file://packages/protocol/src/local.ts#L568-L582)
- [packages/protocol/src/local.ts:605-631](file://packages/protocol/src/local.ts#L605-L631)
- [packages/protocol/src/local.ts:470-486](file://packages/protocol/src/local.ts#L470-L486)

#### 枚举值完整引用

| 枚举 | 取值 | 用途 |
| --- | --- | --- |
| `SessionStatusView` | `Idle`、`Started`、`Error`、`Abort` | 会话整体状态 |
| `SessionInteractionModeView` | `Default`、`Plan`、`Goal` | 交互模式 |
| `SessionTypeView` | `Branch`、`Root` | 会话视图类型 |
| `SessionActivityState` | `Idle`、`Running`、`WaitingForUser`、`Scheduled` | 活动状态 |
| `SessionActivityKind` | `Turn`、`QueuedMessages`、`BackgroundTask`、`TaskNotification`、`ThreadGoal`、`TeamPlan`、`CronRun`、`CronSchedule`、`Questionnaire`、`Permission`、`PausedQueue` | 活动类别 |
| `SessionKind` | `Unknown`、`Conversation`、`Task`、`Peek`、`Channel`、`Cron` | 会话类型 |
| `SessionResultSyncState` | `Unknown`、`Ready`、`Approved`、`Completed`、`Failed` | 结果同步状态 |
| `TurnContinuationState` | `Unavailable`、`Available`、`Running`、`WaitingForUser` | 轮次延续状态 |
| `PluginInstallationPolicy` | `USER_MANAGED`、`DEFAULT_INSTALLED_UNREMOVABLE` | 插件安装策略 |
| `InstalledPluginSource` | `OFFICIAL`、`LOCAL` | 已安装插件来源 |
| `PluginCapabilityType` | `APP`、`MCP`、`SKILL` | 插件能力类型 |
| `SkillScope` | `AGENT`、`GLOBAL` | 技能作用域 |
| `SkillSourceType` | `MINIMAX_OFFICIAL`、`USER_CONTRIBUTION` | 技能来源 |
| `SkillSortType` | `USE_COUNT`、`CREATE_TIME_ASC`、`CREATE_TIME_DESC` | 技能排序方式 |
| `MarketplaceCategory` | `OTHER`、`OFFICE`、`STUDIO`、`DESIGN_AND_SITES`、`CODE`、`BUSINESS`、`SALES`、`PRODUCTIVITY`、`TOOLS`、`SCIENCE_AND_HEALTHCARE`、`EDUCATION` | 应用商店分类 |
| `AgentCreationSource` | `UnknownCreationSource`、`Manual`、`Auto`、`Builtin` | Agent 创建来源 |
| `DriveNodeType` | `Folder`、`File` | 驱动节点类型 |
| `DriveNodeSource` | `UserUpload`、`AgentDeliverable`、`SystemGenerated` | 驱动数据来源 |

**本节来源**
- [packages/protocol/src/local.ts:7-20](file://packages/protocol/src/local.ts#L7-L20)
- [packages/protocol/src/local.ts:25-100](file://packages/protocol/src/local.ts#L25-L100)
- [packages/protocol/src/local.ts:102-173](file://packages/protocol/src/local.ts#L102-L173)
- [packages/protocol/src/local.ts:173-205](file://packages/protocol/src/local.ts#L173-L205)
- [packages/protocol/src/local.ts:205-220](file://packages/protocol/src/local.ts#L205-L220)

---

### 常见故障与调试建议

| 问题现象 | 可能原因 | 排查建议 |
| --- | --- | --- |
| 无法连接本地运行时 | `mcode exec` 未启动或端口未就绪 | 检查连接超时、重试次数与诊断日志 |
| 会话 ID 无效 | 传入的 `id` 不存在 | 先用 `GetRootSession`、`GetMessages`、`ListSessionInputSummaries` 确认会话存在 |
| 队列写入重复 | 未设置 `clientRequestId` 或服务端未去重 | 为每个写操作添加稳定 `clientRequestId` |
| 轮次持续无响应 | 轮次处于 `WaitingForUser` 或后台任务未完成 | 使用 `InspectTurnContinuation` 检查状态 |
| 源文件读取失败 | 工作区目录缺失或权限不足 | 确认 `workspaceDir` 与实际项目目录一致 |
| 根会话查询为空 | Agent 名称不存在 | 用 `ListAgents` 核对名称与显示名称 |
| 压缩失败 | 会话仍在运行或压缩器被占用 | 先 `AbortSession` 或等待空闲后再压缩 |
| 归档行为不符合预期 | 未显式传入 `archived` | 明确传入 `true` 或 `false` 并观察结果 |

#### 快速定位流程

```mermaid
flowchart TD
    Error["收到 error 与 body"] --> IsTransport{"是否为连接或 JSON 解析错误？"}
    IsTransport -->|是| RestartRuntime["重启 mcode exec 并重新发现端口"]
    IsTransport -->|否| InspectCode["查看 code 与错误信息"]
    InspectCode --> SessionOK{"目标会话是否存在？"}
    SessionOK -->|否| ListSession["列出会话或根会话"]
    SessionOK -->|是| OperationOK{"方法是否允许幂等重试？"}
    OperationOK -->|是| WithClientRequestId["使用 clientRequestId 重试"]
    OperationOK -->|否| WaitAndRetry["等待状态收敛后重试"]
```

**图表来源**
- [packages/protocol/src/local.ts:899-1055](file://packages/protocol/src/local.ts#L899-L1055)

**本节来源**
- [packages/protocol/src/local.ts:450-470](file://packages/protocol/src/local.ts#L450-L470)
- [packages/protocol/src/local.ts:983-1100](file://packages/protocol/src/local.ts#L983-L1100)