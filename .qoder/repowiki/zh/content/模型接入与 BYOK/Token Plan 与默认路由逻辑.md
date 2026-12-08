# Token Plan 与默认路由逻辑

<cite>
**本文引用的文件 **
- [packages/config/src/provider-auth-mode.ts](file://packages/config/src/provider-auth-mode.ts)
- [packages/config/src/model-availability.ts](file://packages/config/src/model-availability.ts)
- [packages/config/src/minimax-model-catalog.ts](file://packages/config/src/minimax-model-catalog.ts)
- [packages/config/src/byok-config.ts](file://packages/config/src/byok-config.ts)
- [packages/local-runtime/src/runtime/model-resolver.ts](file://packages/local-runtime/src/runtime/model-resolver.ts)
- [packages/local-runtime/src/runtime/model-resolver-byok.ts](file://packages/local-runtime/src/runtime/model-resolver-byok.ts)
- [packages/local-runtime-v2/src/service/model-system/catalog/agent-model-selection.ts](file://packages/local-runtime-v2/src/service/model-system/catalog/agent-model-selection.ts)
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts)
- [packages/local-runtime-v2/src/service/model-system/catalog/list-models.ts](file://packages/local-runtime-v2/src/service/model-system/catalog/list-models.ts)
- [packages/config/test/builtin-model-fallback.test.ts](file://packages/config/test/builtin-model-fallback.test.ts)
</cite>

## 目录

1. [为什么未配置 BYOK 时会自动选择 MiniMax 官方模型](#为什么未配置-byok-时会自动选择-minimax-官方模型)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与路由成本](#性能与路由成本)
8. [常见误配排查](#常见误配排查)
9. [结论](#结论)

## 为什么未配置 BYOK 时会自动选择 MiniMax 官方模型

对于刚接触该系统的用户，可以把这次“自动选模型”的过程理解成一个带优先级的过滤器：系统每次需要调用语言模型时，都会依次检查三个入口，直到找到一条可用的模型。

第一条是显式指定的模型引用；第二条是会话或运行时默认值；第三条是构建中内置的 MiniMax 默认模型。只有前两条被明确写入配置、且当前认证模式允许这条路由时，系统才真正使用它们。如果都没有提供，或者提供的模型在当前路由下不可用，则最终落到内置目录中的第一个可用模型，也就是 `MiniMax-M3.1-Flash`。

这个结果来自三层配合：

| 层级 | 职责 | 关键实现位置 |
|---|---|---|
| 认证模式解析 | 决定 `minimax` 提供者应走托管令牌计划还是普通 BYOK 提供者 | `provider-auth-mode.ts` |
| 模型路由决策 | 把 `providerId` 和 `minimaxModelSource` 转成四种调用路由之一 | `model-availability.ts` |
| 可用性与回退 | 判断模型是否在目标路由中列出，否则生成替换结果并给出错误信息 | `model-availability.ts` 与 `model-selection.ts` |

因此，即使完全不调用任何 BYOK 相关字段，只要进程启动并解析了有效配置，系统也会基于内置的 `MINIMAX_FIRST_RUN_DEFAULT_MODEL_ID` 确定 `minimax/MiniMax-M3.1-Flash`，并通过托管令牌计划路由完成首次请求。

**本节说明：** 本节是概念性解释，用于建立整体直觉；具体校验细节进入下一节展开。

## 项目结构定位

本次关注的路由能力集中在配置包的最小稳定契约中，运行时再按 v1 和 v2 两套本地运行时接入同一组函数。

```mermaid
graph TB
    Config["配置层<br/>packages/config"]
    Catalog["模型目录<br/>minimax-model-catalog.ts"]
    Availability["可用性判断<br/>model-availability.ts"]
    AuthMode["认证模式<br/>provider-auth-mode.ts"]
    V2Runtime["v2 运行时选型<br/>local-runtime-v2"]
    V1Runtime["v1 运行时求解器<br/>local-runtime"]
    UserConfig["用户配置<br/>YAML / 环境变量"]

    UserConfig --> Config
    Config --> Catalog
    Config --> AuthMode
    Config --> Availability
    Availability --> Catalog
    Availability --> AuthMode
    Availability --> V2Runtime
    Availability --> V1Runtime
```

**图表来源 **
- [packages/config/src/model-availability.ts:1-120](file://packages/config/src/model-availability.ts#L1-L120)
- [packages/config/src/provider-auth-mode.ts:1-60](file://packages/config/src/provider-auth-mode.ts#L1-L60)
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:120-215](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L120-L215)
- [packages/local-runtime/src/runtime/model-resolver.ts:220-270](file://packages/local-runtime/src/runtime/model-resolver.ts#L220-L270)

**章节来源**
- [packages/config/src/model-availability.ts:1-120](file://packages/config/src/model-availability.ts#L1-L120)
- [packages/config/src/provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [packages/local-runtime/src/runtime/model-resolver.ts:200-280](file://packages/local-runtime/src/runtime/model-resolver.ts#L200-L280)

## 核心组件

### 认证模式：token-plan、byok 与显式 baseUrl

`provider-auth-mode.ts` 只负责一件很清晰的事情：把配置中的认证模式标准化为三种受管登录、API Key 或 OAuth，同时记录该值来自显式配置、从已知的托管 MiniMax baseUrl 推断，还是最终使用的默认 API Key。

关键设计点包括：

| 输入字段 | 行为 |
|---|---|
| `authMode` | 仅接受 `managed-login`、`api-key`、`oauth` 之一；其他字符串不会抛错，而是生成警告并按兼容路径继续 |
| `baseURL` | 若以 `https://agent.minimax.io`、`https://agent.minimax.cn` 或保留的历史别名开头，且不包含用户名和密码，则视为托管(baseUrl) |
| `allowManagedBaseURLOverride` | 仅关闭“非已知托管主机也声明 `managed-login`”的警告，不改变托管判定本身 |

当没有显式 `authMode` 时，解析顺序如下：

1. 存在已知托管 baseURL → 推断为 `managed-login`。
2. 否则默认使用 `api-key`。

这正是“未配置 BYOK 时也能为 MiniMax 提供者生成一个有效路由”的原因：即使完全没有用户凭据，只要 provider 被当作 managed 或 api-key 提供者解析出来，`resolveModelCallRoute` 仍能把它归入正式目录路由，而不是停留在自定义提供者分支。

不过，这并不等于“一定成功”。认证模式只是路由第一步；后续还要通过 `resolveModelAvailability` 确认模型是否出现在目标路由的模型列表中。

**章节来源**
- [packages/config/src/provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [packages/config/src/model-availability.ts:90-115](file://packages/config/src/model-availability.ts#L90-L115)

### 模型路由与默认回退

`model-availability.ts` 是当前系统关于“某个提供者能否调用某个模型”的唯一答案。它对外暴露三个最重要概念：

| 概念 | 含义 |
|---|---|
| 路由 | `managed_token_plan`、`minimax_api_key`、`custom_provider`、`configured_provider` |
| 可用性 | 返回 `{ available: true, route }` 或包含错误码与人类可读消息的失败对象 |
| 替换规则 | 对不再列出的官方模型应用 fallbacks，然后降级到 delivered default |

`resolveModelCallRoute` 的决策顺序如下：

```mermaid
flowchart TD
    Start(["开始"]) --> ApiProvider{"providerId 是否为 minimax_api"}
    ApiProvider -->|是| ApiKeyRoute["返回 minimax_api_key"]
    ApiProvider -->|否| CustomPrefix{"是否以 custom_provider: 开头"}
    CustomPrefix -->|是| CustomRoute["返回 custom_provider"]
    CustomPrefix -->|否| MinimaxProvider{"是否为用户内置 minimax"}
    MinimaxProvider -->|否| ConfiguredRoute["返回 configured_provider"]
    MinimaxProvider -->|是| SourceCheck{"minimaxModelSource 是否为 minimax_api_key"}
    SourceCheck -->|是| ApiKeyRoute2["返回 minimax_api_key"]
    SourceCheck -->|否| ManagedAuthMode{"resolved authMode 是否为 managed-login"}
    ManagedAuthMode -->|是| TokenPlanRoute["返回 managed_token_plan"]
    ManagedAuthMode -->|否| ConfiguredRoute2["返回 configured_provider"]
```

**图表来源 **
- [packages/config/src/model-availability.ts:90-115](file://packages/config/src/model-availability.ts#L90-L115)
- [packages/config/src/provider-auth-mode.ts:60-105](file://packages/config/src/provider-auth-mode.ts#L60-L105)

### 模型目录结构

`minimax-model-catalog.ts` 目前只维护构建内建的两个条目，但它是整个“默认选型”的关键种子：

| 字段语义 | 作用 |
|---|---|
| `name` | 面向用户展示的名称，例如 M3.1-Flash |
| `attachment`、`reasoning`、`tool_call`、`temperature` | 描述该模型的基础能力 |
| `modalities.input`、`modalities.output` | 输入输出模态 |
| `limit.context`、`limit.output` | 上下文窗口与最大输出长度 |
| `contextWindowOptions` | 可选上下文窗口值 |
| `contextWindowOptionHints` | 可选值的用户提示，例如标记更高用量 |
| `options.reasoningSummary` | 推理摘要策略 |
| `thinking.effortOptions`、`thinking.defaultEffort` | 思考强度选项及默认值 |
| `thinking_config.mode` | 开关行为，例如可切换、强制开启 |
| `variants.none-thinking`、`variants.thinking` | 思考模式的变体 |
| `capabilities.support_files_api` | 附件上传等高级能力 |
| `isDefault` | 当前构建并未在内置目录中使用该字段来声明“默认值”；实际默认值是独立常量 |

注意文档目标中提到的 `isDefault`：在当前源码中，内置模型的默认身份不是由模型记录自身标注的，而是由以下两个位置共同表达：

- 运行时的初始默认值常量 `MINIMAX_FIRST_RUN_DEFAULT_MODEL_ID`；
- 配置文件初始化阶段生成的 `defaultModel`，其值为 `minimax/MiniMax-M3.1-Flash`。

这意味着判断“默认模型”应当读取配置默认值与目录排序组合后的 delivered default，而不是去模型目录里找布尔标记。

**章节来源**
- [packages/config/src/minimax-model-catalog.ts:1-62](file://packages/config/src/minimax-model-catalog.ts#L1-L62)
- [packages/config/src/model-availability.ts:180-215](file://packages/config/src/model-availability.ts#L180-L215)

### 可用性检查函数如何结合 model-availability 配置

`resolveModelAvailability` 接收四个重要字段：

| 字段 | 用途 |
|---|---|
| `config.provider` | 各提供者下的 `models` 与 `model_order` |
| `providerId` | 模型所属提供者 |
| `modelId` | 去掉空白后的候选模型标识 |
| `source` | 区分“显式请求”、“会话覆盖”与“配置默认” |

可用性判定流程如下：

```mermaid
flowchart TD
    Input(["接收提供方、模型标识与 source"]) --> Route["计算目标路由"]
    Route --> Trim["对模型标识执行 trim"]
    Trim --> Listed{"模型是否在 listRouteModelIds 的结果中"}
    Listed -->|是| Available["返回可用与目标路由"]
    Listed -->|否| DecideCode{"source 是否为 config_default"}
    DecideCode -->|是| DefaultCode["错误代码 DEFAULT_MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    DecideCode -->|否| ModelCode["错误代码 MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    DefaultCode --> Message["构造 providerId/modelId/route/preset 错误信息"]
    ModelCode --> Message
```

**图表来源 **
- [packages/config/src/model-availability.ts:140-170](file://packages/config/src/model-availability.ts#L140-L170)

其中 `listRouteModelIds` 进一步按路由分别处理：

- 托管令牌计划路由：使用该 provider 下已启用的模型列表。
- 最小化 API key 路由：以 `minimax` provider 视图为基础，并合并内置 `MINIMAX_MODELS`。
- 自定义提供者：若提供者 `enabled === false` 或 runtime 投影的 `withdrawn === true`，则返回空列表，即该提供者在此构建中不可用。
- 通用提供者：使用用户自行配置的 models。

`model_order` 的作用是把用户显式排在前面的模型提到列表前端；`deliveredDefaultModelId` 会先查找仍在目录中的排序首项，其次查找第一运行默认模型，最后回退到首个可用模型。

**章节来源**
- [packages/config/src/model-availability.ts:120-215](file://packages/config/src/model-availability.ts#L120-L215)

### conversation-config 中与模型相关的字段

需要注意，文件名虽然叫 `conversation-config.ts`，但它实际上维护的是对话停止行为（`stopSubAgent`、`stopAsyncBash`），而**不是**模型字段。真正的模型相关字段位于更上层配置契约及其写入逻辑中。

对路由最终产生影响的主要字段包括：

| 字段 | 所在位置 | 影响 |
|---|---|---|
| `provider` | 配置顶层 | 定义 `minimax`、`minimax_api`、`custom_provider` 的 options、models、model_order |
| `provider.options.authMode` | provider 级 | 决定 isManagedProviderBaseUrl、是否推定为托管登录 |
| `provider.models` | provider 级 | 定义当前提供者可用的模型集合与 enabled 状态 |
| `provider.model_order` | provider 级 | 控制 delivered default 的优先级 |
| `minimaxModelSource` | 顶层 | 在 `token_plan` 与 `minimax_api_key` 之间切换同一个 `minimax` 提供者的调用方式 |
| `minimax_api.apiKey` | 顶层 | 切换到用户自有密钥时需要具备的凭据 |
| `defaultModel` | 顶层 | 运行时缺省模型标识，格式通常为 `minimax/<modelId>` |
| `defaultModelThinking` | 顶层 | 新会话继承的思考强度，仅在创建输入未显式指定时使用 |
| `defaultModelVariant` | 顶层 | 新会话的模型变体 |
| `defaultModelContextWindow` | 顶层 | 新会话的上下文窗口上限 |

此外，对话层面的 `model`、`thinkingEffort`、`lightweight` 更多体现在 Agent 捕获或会话选择过程中：

- 模型标识由 Agent 文件或 Session 源传入。
- `variant` 与 `reasoning` 会被冻结为队列选择参数。
- `thinking.effort` 会在 M3 类模型上转换为统一强度。
- 当选择源只提供模型标识而未提供 effort，并且仍使用 Runtime 默认模型时，才会继承全局 `defaultModelThinking`。
- `lightweight` 属于辅助任务模型选择范畴，主推理任务仍以 `defaultModel` 与 `minimaxModelSource` 为主。

**章节来源**
- [packages/config/src/conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)
- [packages/config/src/config.ts:1043-1051](file://packages/config/src/config.ts#L1043-L1051)
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:120-215](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L120-L215)
- [packages/local-runtime-v2/src/service/model-system/catalog/agent-model-selection.ts:1-160](file://packages/local-runtime-v2/src/service/model-system/catalog/agent-model-selection.ts#L1-L160)

### 通过环境变量或 YAML/JSON 切换模型的具体片段

可以通过三类配置入口完成选择。所有示例只描述字段与语义，不提供可直接粘贴的完整文件内容。

#### 1）保持默认托管 Token Plan

最简情况可以不写任何 BYOK 块。此时 `minimaxModelSource` 缺失，`resolveModelCallRoute` 会继续依据 provider options 推导认证模式；如果没有已知托管 baseUrl，则以 `api-key` 作为默认模式，并落入受管理的内置模型列表。运行时会使用 `defaultModel` 指向 `minimax/MiniMax-M3.1-Flash`。

#### 2）切换到用户密钥

在顶层配置中新增 `minimaxModelSource: "minimax_api_key"`，并在 `minimax_api.apiKey` 中提供密钥。此时 `minimax` 的同样模型键会通过用户 API key 路由，但仍然使用官方目录判断可用性，这样既保留了内置模型清单，又改变了实际调用通道。

#### 3）显式设置默认模型

在顶层写入新的 `defaultModel`，例如一个有效的 `minimax/<modelId>` 或自定义提供者中的模型。保存后，`updateLocalByokConfig` 会同步持久化该默认模型，并在值发生变化时删除旧的 effort、上下文与变体缓存，保证下次会话重新解析。

```mermaid
sequenceDiagram
    participant User as "用户配置"
    participant Config as "配置解析"
    participant Resolver as "模型选择器"
    participant Availability as "可用性检查"
    participant Catalog as "内置目录"
    participant Runtime as "运行时路由"

    User->>Config: "读取 YAML / 环境变量"
    Config->>Resolver: "提供 provider、minimaxModelSource、defaultModel"
    Resolver->>Availability: "检查所选模型是否在当前路由中"
    Availability->>Catalog: "查询模型目录与 model_order"
    Catalog-->>Availability: "返回可用模型列表"
    Availability-->>Resolver: "返回可用性或替换结果"
    Resolver->>Runtime: "提交 providerId、modelId 与变体参数"
    Note over Resolver,Runtime: "若 source 为 config_default 且不可用，抛出包含 providerId/modelId/route 的错误"
```

**图表来源 **
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:150-215](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L150-L215)
- [packages/config/src/model-availability.ts:140-170](file://packages/config/src/model-availability.ts#L140-L170)

**章节来源**
- [packages/local-runtime/src/runtime/model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [packages/config/src/local-model-provider-write.ts:80-165](file://packages/config/src/local-model-provider-write.ts#L80-L165)

## 架构总览

下面这张图描述了从用户配置到最终调用通道的整体链路，并标明每个步骤对应的真实文件。

```mermaid
graph LR
    YAML["YAML 或 JSON 配置"] --> Parse["配置解析"]
    Parse --> Byok["BYOK 与 minimaxModelSource 投影"]
    Parse --> ProviderAuth["认证模式解析"]
    ProviderAuth --> Route["resolveModelCallRoute"]
    Byok --> Route
    Route --> ListModels["listRouteModelIds"]
    ListModels --> Catalog["MINIMAX_MODELS 与 provider.models"]
    Route --> Availability["resolveModelAvailability"]
    Availability --> Error["错误或替换结果"]
    Route --> Selection["会话选择与思考参数冻结"]
    Selection --> Execution["Turn 执行或会话持久化"]
```

**图表来源 **
- [packages/config/src/model-availability.ts:1-170](file://packages/config/src/model-availability.ts#L1-L170)
- [packages/config/src/minimax-model-catalog.ts:1-62](file://packages/config/src/minimax-model-catalog.ts#L1-L62)
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:150-230](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L150-L230)

## 组件详解

### 组件一：认证模式如何影响路由决策

`ResolveProviderAuthModeInput` 允许调用方只传 `authMode`、`baseURL` 与 override 警告开关。解析过程遵循以下顺序：

1. 裁剪掉 `baseURL` 的首尾空白。
2. 用 URL 解析器判断是否为已知托管 origin，同时忽略携带用户名密码的情况。
3. 若传入非合法枚举的 `authMode` 字符串，追加兼容警告。
4. 显式模式优先。
5. 已识别托管 baseUrl 推断为 `managed-login`。
6. 最终退回 `api-key`。

这种“无显式模式就保底使用 API Key”的策略，让未启用 BYOK 的系统也能拥有一个确定的 routing view；但最终能否成功还取决于对应路由是否有模型，以及上游是否能获得有效 token。

**章节来源**
- [packages/config/src/provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)

### 组件二：默认模型的回退链

默认选择不是“单一常量”，而是四层优先级的最终结果：

1. 显式传入的 `model`。
2. 会话历史中继承的 effective model。
3. 运行时的 `defaultModel`。
4. 内置第一运行默认模型 `MiniMax-M3.1-Flash`。

当第 1 到第 3 层都无效或不再存在于当前路由目录中时，`resolveModelReplacement` 会尝试 `fallbacks`；若仍无可用替换，就取官方快照的 delivered default。只有当官方目录为空时才转为 passthrough，把标识原样交给上游决定。

`builtin-model-fallback.test.ts` 验证了两个关键行为：

- 初始数据目录中没有远程快照时，M3.1 Flash 会被写入，并作为 `defaultModel` 生效。
- 任意 managed preset 下，`MiniMax-M3.1-Flash` 都应通过 `resolveModelAvailability`。

**章节来源**
- [packages/config/test/builtin-model-fallback.test.ts:1-100](file://packages/config/test/builtin-model-fallback.test.ts#L1-L100)
- [packages/config/src/model-availability.ts:180-315](file://packages/config/src/model-availability.ts#L180-L315)

### 组件三：会话创建时的 thinking、lightweight 与 variant 如何影响最终请求

在 v2 会话创建流程中，`resolveRequestedSessionModel` 会先做 availability 检查，再进行参数冻结。思考参数的继承条件是：

- 提供方是 `minimax`；
- `minimaxModelSource` 不是 `minimax_api_key`；
- 请求的就是 Runtime 默认 provider 与默认模型；
- 创建输入没有提供 thinking；
- reasoning 没有被置为 false；
- variant 为空或非 `none-thinking`。

这些条件保证了：只有“默认会话 + 默认模型”才会继承全局 thinking effort，其他场景尊重显式输入或上游协议。

`freezeManagedQueueModel` 进一步将 provider、modelId、variant、reasoning、contextLimit 与 thinking 冻结为队列选择。对于未在 listed managed queue 中列出的模型，不会立即拒绝，而是留待 Turn 准备阶段做替换并修复 Session；这体现了“创建可宽松、执行严格”的设计取舍。

**章节来源**
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:150-285](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L150-L285)

### 组件四：旧版 v1 运行时的路由差异

v1 的运行时会先从 `byok.minimaxModelSource` 出发，再做 provider 分流。当 provider 为 `minimax` 且 source 是 `minimax_api_key` 时，会通过 `planMinimaxApiResolution` 组装 API Key 路由；而当 `minimaxModelSource` 未设置时，会记录日志并退回内置 provider。

若解析出来的 BYOK 引用没有匹配的凭证或禁用模型，则会抛出形如“model configuration unavailable or disabled”的信息。

```mermaid
sequenceDiagram
    participant Runner as "Turn 发起方"
    participant V1 as "v1 模型求解器"
    participant Byok as "BYOK 规划器"
    participant Avail as "可用性检查"
    participant Upstream as "上游提供方"

    Runner->>V1: "请求 provider/minimmax 下的 modelId"
    V1->>V1: "读取 minimaxModelSource 与 BYOK 配置"
    alt "设置为 minimax_api_key"
        V1->>Byok: "规划 minimax_api 调用"
        Byok-->>V1: "返回 apiKey、baseUrl、上下文限制"
    else "未设置或未匹配"
        V1->>Avail: "检查内置或 provider 路由可用性"
        Avail-->>V1: "可用或错误"
    end
    V1->>Upstream: "发送模型调用"
```

**图表来源 **
- [packages/local-runtime/src/runtime/model-resolver.ts:220-270](file://packages/local-runtime/src/runtime/model-resolver.ts#L220-L270)
- [packages/local-runtime/src/runtime/model-resolver-byok.ts:55-105](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L55-L105)

**章节来源**
- [packages/local-runtime/src/runtime/model-resolver.ts:200-280](file://packages/local-runtime/src/runtime/model-resolver.ts#L200-L280)
- [packages/local-runtime/src/runtime/model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)

## 依赖关系分析

模块之间存在单向清晰的依赖：运行时消费配置层，配置层的可用性模块不反向导入运行时类型。

```mermaid
classDiagram
    class ProviderAuthMode {
        +ResolveProviderAuthModeInput
        +ResolvedProviderAuthMode
        +resolveProviderAuthMode(input) ResolvedProviderAuthMode
        +isManagedProviderBaseUrl(baseURL) boolean
    }

    class ModelAvailability {
        +ModelAvailabilityInput
        +resolveModelCallRoute(config, providerId) ModelCallRoute
        +listRouteModelIds(config, providerId, preset) string[]
        +resolveModelAvailability(input) ModelAvailability
        +deliveredDefaultModelId(provider) string
        +resolveModelReplacement(input) ModelReplacement
    }

    class MinimaxCatalog {
        +MINIMAX_FIRST_RUN_DEFAULT_MODEL_ID string
        +MINIMAX_MODELS Record
    }

    class LocalModelSelection {
        +resolveRequestedSessionModel(config, input) ConversationModelSelection
        +freezeManagedQueueModel(config, session, requested, frozenModel) QueueSelection
    }

    ModelAvailability --> MinimaxCatalog : "读取内置目录"
    ModelAvailability --> ProviderAuthMode : "推导 authMode"
    LocalModelSelection --> ModelAvailability : "调用可用性检查"
```

**图表来源 **
- [packages/config/src/provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [packages/config/src/model-availability.ts:1-215](file://packages/config/src/model-availability.ts#L1-L215)
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:150-230](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L150-L230)

从耦合角度观察：

- `minimax-model-catalog.ts` 是最低层常量，没有外部运行时依赖。
- `provider-auth-mode.ts` 也不读文件系统，可被测试和安全边界直接复用。
- `model-availability.ts` 通过纯配置视图解耦 fs 和进程状态，这使默认回退逻辑可以被配置测试与运行时共享。
- `local-model-provider-write.ts` 是唯一可以直接修改 BYOK 根的配置写入入口。

**章节来源**
- [packages/config/src/model-availability.ts:1-120](file://packages/config/src/model-availability.ts#L1-L120)
- [packages/config/src/local-model-provider-write.ts:1-165](file://packages/config/src/local-model-provider-write.ts#L1-L165)

## 性能与路由成本

- 模型目录查找是一次哈希表查找加上一次数组成员检测，时间复杂度相对于模型数量接近线性过滤与常数集查找的组合；当前内置目录只有两项，性能瓶颈通常不在这里。
- 真正可能引入延迟的是：
  - 远程快照同步；
  - BYOK OAuth 凭据获取；
  - 上游 HTTP 调用。
- `readConversationStopConfig` 每次停止操作都会同步读取本地小文件，设计上认为读写开销低于毫秒级；该路径不缓存，以保证另一客户端进程编辑的文件能立即生效。
- `updateLocalByokConfig` 使用锁保护 secret-bearing 节点，避免并发写入导致 BYOK 凭据损坏。

[本节提供一般性指导，不直接分析具体文件行]

## 常见误配排查

### 问题一：明明写了 byok，却仍然回到 MiniMax 官方 Token Plan

可能的原因有三类：

| 症状 | 可能原因 | 排查位置 |
|---|---|---|
| `minimax_model_source` 没生效 | 值拼写不符合枚举 | [config.ts](file://packages/config/src/config.ts#L2135-L2139) |
| 使用了 `minimax` 但没有 `apiKey` | 路由变为 minimax_api_key 后无法取得凭证 | [model-resolver-byok.ts:70-90](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L70-L90) |
| `options.baseURL` 不是托管主机 | 认证模式被推断为非托管，从而不再走到托管令牌计划 | [provider-auth-mode.ts:60-105](file://packages/config/src/provider-auth-mode.ts#L60-L105) |

#### 排查步骤

1. 打开错误信息中包含的 `route`、`preset` 和 `providerId/modelId`，确认实际走了哪条路由。
2. 若显示 `minimax_api_key`，检查 `minimax_api.apiKey` 是否填写。
3. 若希望继续使用 Token Plan，应保留 `minimaxModelSource` 缺失，或设为 `token_plan`。
4. 若确实要改用用户密钥，确保 `minimaxModelSource` 显式为 `minimax_api_key`。
5. 若仍提示模型不可用，查看 `model-order` 或 `provider.models.enabled` 是否把目标模型移出列表。

**章节来源**
- [packages/local-runtime/src/runtime/model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [packages/local-runtime/src/runtime/model-resolver.ts:220-270](file://packages/local-runtime/src/runtime/model-resolver.ts#L220-L270)

### 问题二：模型名拼写错误，导致“不是目标路由可用模型”

当 `source` 是显式请求时，错误代码为 `MODEL_NOT_AVAILABLE_FOR_ROUTE`；当它来自配置默认，则为 `DEFAULT_MODEL_NOT_AVAILABLE_FOR_ROUTE`。无论哪种，消息中都会打印：

- `providerId`；
- `modelId`；
- `route`；
- `preset`。

因此，错误文本本身就是最佳诊断起点：先看 route，再看 modelId 是否存在于 `listRouteModelIds` 返回的目录中。

**章节来源**
- [packages/config/src/model-availability.ts:140-170](file://packages/config/src/model-availability.ts#L140-L170)

### 问题三：自定义提供者 enabled 为 false 或已被 withdrawn

`listRouteModelIds` 对自定义提供者在两种情况下返回空列表：

- 配置中 `enabled === false`；
- runtime 投影中标记 `withdrawn === true`。

此时即使是已经保存的模型引用也会被视作不可用。如果目标路由是官方目录路由，替换逻辑会尝试 fallback 或 delivered default；如果是 unmanaged 路由，则直接把原始标识透传给上游决定。

**章节来源**
- [packages/config/src/model-availability.ts:120-170](file://packages/config/src/model-availability.ts#L120-L170)
- [packages/config/src/model-availability.ts:290-315](file://packages/config/src/model-availability.ts#L290-L315)

### 问题四：thinking 被自动继承

如果用户发现新会话的 thinking 强度超出预期，应该检查是否满足以下全部条件：

- 提供方是 `minimax`；
- 使用的是 Runtime 默认模型；
- `minimaxModelSource` 不是 `minimax_api_key`；
- 创建输入中没有提供 thinking；
- reasoning 没有被关闭；
- 变体不是 `none-thinking`。

只有同时成立时，全局 `defaultModelThinking` 才会被继承。

**章节来源**
- [packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts:160-195](file://packages/local-runtime-v2/src/service/model-system/catalog/model-selection.ts#L160-L195)

## 结论

MiniMax Code 在未显式配置 BYOK 时会自动选择官方模型，并不是因为某处硬编码了一个魔法值，而是因为三条机制共同作用：

1. 认证模式解析在没有显式配置时仍会产出一个可消费的默认模式。
2. 路由解析把 `minimax` 映射到内置目录所支持的调用通道。
3. 默认值链会从显式输入、会话、运行时默认一直回退到内置第一运行模型 `MiniMax-M3.1-Flash`。

对于进阶用户，覆盖默认选择的路径可以归纳为：

- 想保持官方目录但仍用自己的密钥 → 设置 `minimaxModelSource: "minimax_api_key"` 并提供 `minimax_api.apiKey`。
- 只想改默认会话模型 → 更新 `defaultModel`，并必要时附带 `defaultModelThinking`、`defaultModelVariant` 或 `defaultModelContextWindow`。
- 必须绕过官方目录 → 使用 `custom_provider`，但需同时提供 base URL、模型配置和凭据，否则不会被列入可用列表。

当回退失败时，应以 `resolveModelAvailability` 的错误信息为准，优先阅读其中的 `route`、`providerId` 与 `modelId`，再把问题缩小到认证模式、`minimaxModelSource` 或 `model_order` 中的一处。