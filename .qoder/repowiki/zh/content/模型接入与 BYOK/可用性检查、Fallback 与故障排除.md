# 可用性检查、Fallback 与故障排除

<cite>
**本文引用的文件**
- [model-availability.ts](file://packages/config/src/model-availability.ts)
- [llm-error-classifier.ts](file://packages/shared/src/llm-error-classifier.ts)
- [llm-retry-event.ts](file://packages/shared/src/llm-retry-event.ts)
- [conversation-config.ts](file://packages/config/src/conversation-config.ts)
- [byok-error-attribution.ts](file://packages/shared/src/byok-error-attribution.ts)
- [platform-error-codes.ts](file://packages/shared/src/platform-error-codes.ts)
- [builtin-model-fallback.test.ts](file://packages/config/test/builtin-model-fallback.test.ts)
- [remote-token-counter-fallback.test.ts](file://packages/local-runtime/test/unit/remote-token-counter-fallback.test.ts)
- [llm-retry-event-normalizer.ts](file://packages/tui/src/runtime/llm-retry-event.ts)
- [services.ts](file://packages/local-runtime-v2/src/services.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键组件详解](#关键组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可用性权衡](#性能与可用性权衡)
8. [故障排除指南](#故障排除指南)
9. [最小修复清单](#最小修复清单)
10. [结论](#结论)

## 引言

当用户请求一个模型时，系统需要先回答三个问题：这个模型在当前配置和运行环境中是否真的可用；它应该走哪条调用路线；如果不可用，是否能找到可回退的替代。之后，真正的网络调用可能因为认证失败、配额耗尽、网络中断或上游服务过载而失败，分类器需要把“原始错误”转成稳定的业务原因，并决定“这次能不能自动重试”。

本文件面向使用者、排障人员和维护者，聚焦这条链路中的三类边界情况：

| 阶段 | 判断对象 | 关键输出 | 典型失败表现 |
|---|---|---|---|
| 可用性检查 | `providerId` + `modelId` | 可用、不可用及错误码 | 启动时报模型不存在，或 Turn 执行前被拒绝 |
| Fallback | 官方模型被下架或自定义提供者失效 | 回退候选、交付默认值、透传 | 提示“已自动切换到另一个模型”，或直接交给上游处理 |
| 错误分类与重试 | HTTP 状态、上游代码、消息文本 | `retryable`、稳定原因、最大重试次数 | 401 永久失败、429 指数退避、5xx 短时重试、未知错误直接报告 |

## 项目结构

本节关注与模型可用性、回退和 LLM 错误处理直接相关的模块。

```mermaid
graph TB
    ConfigAvailability["配置层<br/>model-availability.ts"]
    ConversationConfig["会话控制配置<br/>conversation-config.ts"]
    Classifier["共享错误分类器<br/>llm-error-classifier.ts"]
    RetryEvent["重试事件结构<br/>llm-retry-event.ts"]
    BYOKAttribution["BYOK 错误归属解析<br/>byok-error-attribution.ts"]
    PlatformCodes["平台错误码<br/>platform-error-codes.ts"]
    LocalRetryParser["TUI 重试事件校验<br/>llm-retry-event.ts"]
    RuntimeServices["本地运行时服务装配<br/>local-runtime-v2 services.ts"]
    TUIRuntime["TUI 运行时刻适配器"]

    TUIRuntime --> RuntimeServices
    RuntimeServices --> RetryEvent
    RuntimeServices --> Classifier
    Classifier --> BYOKAttribution
    Classifier --> PlatformCodes
    RuntimeServices --> ConfigAvailability
    TUIRuntime --> LocalRetryParser
    TUIRuntime --> ConversationConfig
```

**图源**
- [model-availability.ts:1-200](file://packages/config/src/model-availability.ts#L1-L200)
- [llm-error-classifier.ts:1-200](file://packages/shared/src/llm-error-classifier.ts#L1-L200)
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)
- [byok-error-attribution.ts:1-50](file://packages/shared/src/byok-error-attribution.ts#L1-L50)

**章节来源**
- [model-availability.ts:1-315](file://packages/config/src/model-availability.ts#L1-L315)
- [conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)
- [llm-error-classifier.ts:1-1581](file://packages/shared/src/llm-error-classifier.ts#L1-L1581)
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)
- [byok-error-attribution.ts:1-157](file://packages/shared/src/byok-error-attribution.ts#L1-L157)
- [platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)

## 核心组件

### 模型可用性判定

`model-availability.ts` 是整个“这条模型能不能调”的唯一答案来源。它的输入包括配置视图、提供者标识、模型标识、预设和来源。

```mermaid
flowchart TD
    Start(["传入 providerId、modelId、preset、source"]) --> ResolveRoute["根据 providerId 和 authMode 确定调用路线"]
    ResolveRoute --> OfficialRoute{"是否为官方目录路由？"}
    OfficialRoute -->|"是"| UseCatalog["使用内置 MiniMax 目录"]
    OfficialRoute -->|"否"| CustomOrConfig["读取自定义或第三方提供者模型列表"]
    UseCatalog --> BuildIds["过滤未启用模型并应用 model_order"]
    CustomOrConfig --> BuildIds
    BuildIds --> Match{"trim 后的 modelId 是否在列表中？"}
    Match -->|"是"| Available["返回 available = true"]
    Match -->|"否"| ErrorCode{"source 是否为 config_default？"}
    ErrorCode -->|"是"| DefaultError["DEFAULT_MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    ErrorCode -->|"否"| ModelError["MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    DefaultError --> NotAvailable["返回 available = false 与路线、错误码"]
    ModelError --> NotAvailable
```

**图源**
- [model-availability.ts:100-165](file://packages/config/src/model-availability.ts#L100-L165)
- [model-availability.ts:118-140](file://packages/config/src/model-availability.ts#L118-L140)

关键设计点如下：

| 概念 | 规则 | 对使用者的影响 |
|---|---|---|
| 调用路线 | `minimax_api` 固定映射到 Minimax API Key 路线；`custom_provider:` 前缀进入自定义提供者；默认 `minimax` 在 `managed-login` 下映射为托管 Token Plan 路线，否则为第三方配置路线 | `provider.minimax` 的具体行为取决于 `authMode` 和 `minimaxModelSource` |
| 官方目录 | 托管路线与 API Key 路线共享统一的最小集 | 删除或禁用模型会立刻影响两条正式路线 |
| 自定义提供者 | 关闭或 `withdrawn` 后该提供者不暴露任何模型 | 模型引用不会继续透传给上游，而是进入回退流程 |
| 默认模型失败 | 仅当来源为配置文件默认值时，返回特定默认模型缺失错误码 | 用户显式写的模型错误与系统默认模型错误可以区分 |
| 纯函数约束 | 不接受文件系统、进程状态或运行时类型 | 同一份有效配置可以被保存入口、列表页和 Turn 门控共同信任 |

### Fallback 策略

可用性只回答“当前引用是否仍被接受”。真正需要兜底时，`resolveModelReplacement` 应用替换规则：

1. 模型已在当前路线列出 → 直接使用。
2. 官方目录中不再存在该模型 → 先按优先级查找上层提供的回退候选。
3. 没有可用回退候选 → 使用当前提供者的交付默认模型。
4. 自定义提供者整体失效 → 同样尝试候选回退，否则回到内置 MiniMax 提供者的交付默认模型。
5. 非官方目录路线或官方目录完全为空 → 将引用原样交给上游决定。

```mermaid
flowchart TD
    Ref(["收到 provider/model 引用"]) --> CheckListed["引用仍在当前路线模型列表中？"]
    CheckListed -->|"是"| UseDirect["保留原引用，标记为可用"]
    CheckListed -->|"否"| IsWithdrawn{"自定义提供者是否已被撤回？"}
    IsWithdrawn -->|"否且为非官方路线"| Passthrough["保持透传，由上游决定"]
    IsWithdrawn -->|"是或非官方路线外的官方失效"| ReplaceCause["记录 retired 或 unavailable"]
    ReplaceCause --> FindCandidate["扫描 fallbacks 中第一个仍在列表中的候选"]
    FindCandidate --> HasCandidate{"是否存在候选？"}
    HasCandidate -->|"是"| UseCandidate["返回 replaced，tier 为 fallback"]
    HasCandidate -->|"否"| DeliveredDefault["计算同一路线的交付默认模型"]
    DeliveredDefault --> HasDefault{"交付默认值是否存在？"}
    HasDefault -->|"是"| UseDefault["返回 replaced，tier 为 delivered_default"]
    HasDefault -->|"否"| PassthroughNoOfficial["passthrough，原因是 no_official_model"]
```

**图源**
- [model-availability.ts:219-275](file://packages/config/src/model-availability.ts#L219-L275)
- [model-availability.ts:286-315](file://packages/config/src/model-availability.ts#L286-L315)
- [builtin-model-fallback.test.ts:52-63](file://packages/config/test/builtin-model-fallback.test.ts#L52-L63)

需要注意，fallback 不是无限降级链：如果没有任何候选也没有官方默认值，系统选择让上游最终判定，而不是抛出异常。这样第三方提供商仍可按其自有目录决定是否报错。

**章节来源**
- [model-availability.ts:201-315](file://packages/config/src/model-availability.ts#L201-L315)
- [builtin-model-fallback.test.ts:1-100](file://packages/config/test/builtin-model-fallback.test.ts#L1-L100)

### 轻量模式与能力边界

`conversation-config.ts` 负责加载 `conversation` 段配置，尤其是停止主会话时需要一起停止的后台任务开关。当前仓库中与“lightweight”语义紧密相关的模型与工具限制信息不在 `conversation-config.ts` 内部，而是在运行时、宿主能力声明和 Agent 配置中随 capability profile 控制。这里说明它与可用性检查、回退之间的职责划分。

| 维度 | 责任位置 | 说明 |
|---|---|---|
| 模型列表与路线 | `model-availability.ts` | 依据 `provider`、`custom_provider`、`minimax_api`、`model_order` 判断可用性 |
| 会话停止范围 | `conversation-config.ts` | `stopSubAgent` 与 `stopAsyncBash` 只影响停止级联，不修改模型列表 |
| 主机能力与工具集 | local runtime host / agent configuration | lightweight profile 通常缩小工具、远程交互和本地文件相关能力 |
| 默认模型 | 内置 MiniMax 目录与 `deliveredDefaultModelId` | 无法解析或下架的引用优先使用 delivered default |

轻量模式最容易被误解为“只是换个模型名”。实际上更准确的解释是：

- 若主机能力受限，部分本地文件或高级桌面工具不会被暴露。
- 工具子集会缩小，下游模型更少需要处理复杂参数。
- 模型回退路径不变；如果指定模型不可用，仍然会按回退规则选择下一候选。
- `conversation` 配置只能决定“停止会话后还要不要停止它启动的后台任务”，不能开启超出宿主能力范围的本地文件访问。

因此，遇到“文件读不到”“某些工具看不到”的情况时，应优先确认当前运行模式的 capability profile 与工具注册，而不只看 `model-order`。

**章节来源**
- [conversation-config.ts:1-195](file://packages/config/src/conversation-config.ts#L1-L195)

### LLM 错误分类与重试决策

`llm-error-classifier.ts` 是所有 LLM 错误报告的单一权威分类器。它会同时吞纳 SDK 规范化后的三字段形状（状态码、错误消息、finish reason）以及 daemon 侧抛出的原始对象，归约为统一的信号集合。

#### 主要错误分类规则

| 输入特征 | 分类结果 | 是否允许重试 |
|---|---|---|
| 401 或 403 | `auth` | 否 |
| 429 | `rate_limited` 或 `tpm_rate_limited` | 是 |
| 408 等明确临时超时 | `timeout` | 是 |
| 400 且消息明确命名 `invalid_request_error` | 确定性请求拒绝 | 一般否；若同时存在 timeout、网络或高 5xx，则以更强信号为准 |
| 明确的过大请求、上下文溢出、图片数量超限、安全拒绝 | `request_too_large` / `context_overflow` / `image_limit` / `refusal` 等 | 否 |
| 连接重置、DNS 不可解析、socket 关闭、fetch 失败等 | `network` | 是 |
| 500 及以上（无更高确定性信号） | `server_error` | 按策略回落到最后一条通用分支 |
| 明确的用户额度、积分耗尽、内容拦截 | `usage_limit` / `credits_exhausted` / `content_filter` | 否 |
| 空响应或未完成的流断点 | `empty_response` / `incomplete_stream` | 由更严格的恢复条件决定 |

分类流程可概括为：

```mermaid
flowchart TD
    Raw(["提供者错误数据"]) --> Normalize["抽取 httpStatus、upstreamStatusCode、providerMessageCode、message、finishReason"]
    Normalize --> ProviderRefusal{"是否命中 provider 安全拒绝？"}
    ProviderRefusal -->|"是"| Safety["添加 refusal 与 content_filter 信号"]
    ProviderRefusal -->|"否"| IncompleteStream{"是否属于未带 stop_reason 的截断？"}
    IncompleteStream -->|"是"| AddIncomplete["添加 incomplete_stream 信号"]
    IncompleteStream -->|"否"| MessageSignals["按消息文本匹配请求过大、上下文溢出、媒体限制等"]
    MessageSignals --> NumericSignals["根据上游状态码与应用信号补齐"]
    NumericSignals --> Decision{"是否必须非重试？"}
    Decision -->|"是"| Terminal["返回 retryable = false"]
    Decision -->|"否"| Retryable["返回 retryable = true 及具体原因"]
```

**图源**
- [llm-error-classifier.ts:689-741](file://packages/shared/src/llm-error-classifier.ts#L689-L741)
- [llm-error-classifier.ts:985-1025](file://packages/shared/src/llm-error-classifier.ts#L985-L1025)
- [llm-error-classifier.ts:1312-1324](file://packages/shared/src/llm-error-classifier.ts#L1312-L1324)

#### 重试决策的重要例外

`toLLMRetryDecision` 采用严格允许名单而非“所有 5xx 都可重试”。这意味着：

- 认证失败、用户配额、积分耗尽、内容拦截和用户主动中止一律不重试。
- 429 是重试，但会根据是否出现 tpm 限制信号选择 `rate_limited` 或 `tpm_rate_limited`。
- 529 作为过载被标记为可重试。
- 明确的请求参数拒绝会被当作确定性失败，避免反复重发相同错误请求。
- 未归类错误默认 fail closed，上报为度量原因而不是自动重试。

#### 重试事件结构

`llm-retry-event.ts` 定义的是跨宿主和 UI 的公共事件契约，包含会话 id、轮次 id、调用 id、范围、状态、重试次数、最大重试次数、延迟时间、下次重试时间及错误原因。TUI 侧的解析器会对 schema version、枚举值和数字字段做严格校验，从而保证日志、遥测和界面看到的是结构化数据而不是畸形报文。

**章节来源**
- [llm-error-classifier.ts:1-200](file://packages/shared/src/llm-error-classifier.ts#L1-L200)
- [llm-error-classifier.ts:537-741](file://packages/shared/src/llm-error-classifier.ts#L537-L741)
- [llm-error-classifier.ts:985-1025](file://packages/shared/src/llm-error-classifier.ts#L985-L1025)
- [llm-error-classifier.ts:1312-1324](file://packages/shared/src/llm-error-classifier.ts#L1312-L1324)
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)

### BYOK 上游错误的归属格式

BYOK 上游失败会通过一个固定的错误信封传播：外层携带 `errorDetail`、`errorProviderId`、`errorCode` 和来源标记，内层 message 还会保留旧版本可直接识别的句子结构。分类器和界面都使用同一个解析入口，避免因多个实现差异导致遥测标签不一致。

| BYOK 症状 | 诊断字段 | 常见处理方式 |
|---|---|---|
| API key 无效 | `errorCode`、`errorDetail`、`errorProviderId` | 不重试，提示检查凭据或切换 provider-auth-mode |
| baseUrl 不可达 | 传输错误信号 | 走 network / timeout 分类，允许上限内的指数退避 |
| 证书或代理问题 | 连接错误码 | 通过代理环境变量、TLS 根证书、baseUrl 格式排查 |
| 上游限流 | 429、Retry-After 或 tpm 限制信号 | 使用最大重试次数与间隔控制重试节奏 |
| 自定义提供者整体失效 | `withdrawn` + 模型不可用 | 进入 fallback，不再向该自定义提供方发送调用 |

**章节来源**
- [byok-error-attribution.ts:1-157](file://packages/shared/src/byok-error-attribution.ts#L1-L157)
- [remote-token-counter-fallback.test.ts:1-200](file://packages/local-runtime/test/unit/remote-token-counter-fallback.test.ts#L1-L200)

## 架构总览

下图展示一次模型调用从配置检查到上游响应的完整生命周期，以及各类失败如何回流到分类层与重试事件。

```mermaid
sequenceDiagram
    participant User as "用户或 TUI"
    participant Availability as "模型可用性检查"
    participant Runner as "Turn 与运行时服务"
    participant Provider as "Minimax 或第三方网关"
    participant Classifier as "LLM 错误分类器"
    participant Retry as "重试事件"

    User->>Availability: "提交 providerId、modelId、preset、source"
    Availability-->>Runner: "available 或具体错误码"
    Runner->>Provider: "发起模型调用"
    Provider-->>Runner: "成功响应或上游错误"
    Runner->>Classifier: "raw、statusCode、errorMessage、finishReason"
    Classifier-->>Runner: "事实、原因与是否重试"
    alt "可重试"
        Runner->>Retry: "waiting、delayMs、maxRetries"
        Runner->>Provider: "等待后重新发送"
        Provider-->>Runner: "最终结果"
    else "确定性失败"
        Runner-->>User: "说明原因、是否需要人工干预"
    end
```

**图源**
- [model-availability.ts:143-160](file://packages/config/src/model-availability.ts#L143-L160)
- [llm-error-classifier.ts:689-741](file://packages/shared/src/llm-error-classifier.ts#L689-L741)
- [services.ts:1020-1035](file://packages/local-runtime-v2/src/services.ts#L1020-L1035)

## 关键组件详解

### 模型可用性判定逻辑详解

可用性判断并非简单比较 `provider/model` 字符串。它至少完成四件事：

1. 解析提供者身份与调用路线。
2. 针对托管、API Key 与第三方不同来源分别获取模型 ID。
3. 过滤 `enabled === false` 的模型。
4. 对官方目录路线应用 `model_order`，使显式列出的顺序优先，剩余项再追加。

```mermaid
classDiagram
    class ModelAvailabilityInput {
        +config
        +providerId
        +modelId
        +preset
        +source
    }

    class ModelAvailabilityProviderView {
        +options
        +models
        +model_order
    }

    class ModelAvailabilityCustomProviderView {
        +enabled
        +withdrawn
        +options
        +models
        +model_order
    }

    class ModelAvailability {
        +available
        +route
        +code
        +message
    }

    class ModelReplacement {
        +kind
        +route
        +model
        +tier
        +cause
    }

    ModelAvailabilityInput --> ModelAvailabilityProviderView : "消费有效配置视图"
    ModelAvailabilityInput --> ModelAvailability : "输出可用性"
    ModelAvailability ..> ModelAvailabilityProviderView : "基于 route 取值"
    ModelReplacement --> ModelAvailabilityProviderView : "查找 delivery default"
```

**图源**
- [model-availability.ts:56-100](file://packages/config/src/model-availability.ts#L56-L100)
- [model-availability.ts:100-165](file://packages/config/src/model-availability.ts#L100-L165)
- [model-availability.ts:201-218](file://packages/config/src/model-availability.ts#L201-L218)

#### 回退候选选择顺序

| 场景 | 首选回退 | 次选回退 | 无回退时行为 |
|---|---|---|---|
| 官方模型被下架 | 上层提供的第一个可用候选 | 同路线提供的 delivered default | 若无官方模型则透传 |
| 自定义提供者被撤回 | 上层候选 | 内置 MiniMax 提供者的 delivered default | 透传 |
| 非官方模型引用不生效 | 不适用 | 不适用 | 以 `unmanaged_route` 透传 |
| 配置默认值不可用 | 同上回退逻辑 | — | 错误码标注为默认模型缺失 |

测试用例还验证了默认模型在不同 managed preset 中都应为可用，且已存在的远程快照不应被额外回退模型覆盖。这对维护既有配置非常重要：新增内置模型不会悄悄改写用户的远端模型快照。

**章节来源**
- [model-availability.ts:201-315](file://packages/config/src/model-availability.ts#L201-L315)
- [builtin-model-fallback.test.ts:52-98](file://packages/config/test/builtin-model-fallback.test.ts#L52-L98)

### 错误分类与重试的详细路径

分类器首先提取稳定字段，然后依次检查更高确定性的拒绝：安全拒绝、不完整的流、超大请求、上下文溢出、图片限额、无效请求、无效参数。最后才会使用数字状态进行通用归类。这种顺序保证了“明确不能重试”的信号不被普通 5xx 覆盖。

```mermaid
flowchart TD
    Input(["LLM 输入"]) --> Extract["提取 httpStatus、upstreamStatusCode、providerMessageCode、message"]
    Extract --> Deterministic{"确定性拒绝信号？"}
    Deterministic -->|"安全拒绝、图片限制、请求过大、上下文溢出"| SignalSet["加入对应信号，不视为瞬时错误"]
    Deterministic -->|"否"| StatusCheck["检查 401/403/408/429/5xx"]
    StatusCheck --> NetworkCheck{"是否有网络或超时信号？"}
    NetworkCheck -->|"有"| Transient["标记为 network 或 timeout"]
    NetworkCheck -->|"否"| RateLimitCheck{"429 或协议限速码？"}
    RateLimitCheck -->|"是"| RateLimited["rate_limited 或 tpm_rate_limited"]
    RateLimitCheck -->|"否"| ServerError["未分类的 server_error 或 unknown"]
    SignalSet --> Decision{"是否允许重试？"}
    Transient --> Decision
    RateLimited --> Decision
    ServerError --> Decision
```

**图源**
- [llm-error-classifier.ts:537-564](file://packages/shared/src/llm-error-classifier.ts#L537-L564)
- [llm-error-classifier.ts:689-741](file://packages/shared/src/llm-error-classifier.ts#L689-L741)
- [llm-error-classifier.ts:896-910](file://packages/shared/src/llm-error-classifier.ts#L896-L910)

#### 重试策略要点

| 状态码 | 分类原因 | 行为 |
|---|---|---|
| 401 | `auth` | 立即失败，不重试 |
| 403 | `auth` | 立即失败，不重试 |
| 402 | `credits_exhausted` | 立即失败，需调整账号或配额 |
| 408 | `timeout` | 允许重试 |
| 429 | `rate_limited` / `tpm_rate_limited` | 允许重试，结合最大重试次数与延时 |
| 500–599 | 普通 `server_error` | 由最终通用分支决定；若被确定性信号覆盖，则不重试 |
| 529 | `overloaded` | 允许重试 |

`classifyFinishStepError` 提供了兼容旧版 finishStep 形状的稳定分支：`401` 与 `403` 为鉴权，`404` 为找不到，其余 4xx 归为 `bad_request`，5xx 归为 `server_error`。daemon 侧原始错误最终也会回落到这套约定，避免新旧路径出现两个指标时序。

**章节来源**
- [llm-error-classifier.ts:537-741](file://packages/shared/src/llm-error-classifier.ts#L537-L741)
- [llm-error-classifier.ts:985-1025](file://packages/shared/src/llm-error-classifier.ts#L985-L1025)

### 重试事件与指数退避

重试事件本身只是一个契约，真正的幂等性、指数退避与最大重试计数由调用侧控制器实现。可观察的结构已经足够诊断：

| 字段 | 含义 | 排障用途 |
|---|---|---|
| `sessionId` | 所属会话 | 定位是哪次对话失败 |
| `turnId` | 本次轮次 | 绑定到 turn 级别的调用链 |
| `callId` | 单次 LLM 调用 | 区分多次重试 |
| `scope` | `agent`、`compaction`、`title`、`archive-title` | 判断是否发生在标题生成或压缩过程 |
| `status` | `waiting`、`recovered`、`exhausted`、`cancelled` | 确认重试是在等待、已恢复还是已经耗尽 |
| `retryAttempt` | 当前重试序号 | 查看是否接近上限 |
| `maxRetries` | 系统允许的最大重试数 | 确认上限是否符合预期 |
| `delayMs` | 当前退避间隔 | 检查指数增长是否符合计划 |
| `nextRetryAtMs` | 下次尝试时间 | 判断是定时重试还是网络恢复后恢复 |
| `error.reason` | 来自分类器的稳定原因 | 用于统一度量与 UI 文案 |

TUI 解析器还会要求 `retryAttempt`、`maxRetries` 是非负整数，`requestAttempt` 是正整数，并对 `delayMs`、`nextRetryAtMs` 做非负数字校验；`waitingFor` 目前只接受 `network`，非法值会被丢弃而不是静默传播错误。这减少了遥测噪声。

**章节来源**
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)
- [llm-retry-event-normalizer.ts:1-48](file://packages/tui/src/runtime/llm-retry-event.ts#L1-L48)

### 本地资源与备用计数器的关联行为

虽然 `local-resource-errors.ts` 的资源耗尽类别不作为 LLM retry 原因，但它会影响失败的错误 kind。此外，远程 token 计数器失败会从远端探测回退到本地估算，并遵守 `Retry-After` 与最长冷却期。这一行为说明系统的失败隔离是按“调用上下文”隔离的：一个运行时的计数器失败不会影响其他运行时的健康探测。

**章节来源**
- [remote-token-counter-fallback.test.ts:1-200](file://packages/local-runtime/test/unit/remote-token-counter-fallback.test.ts#L1-L200)
- [llm-error-classifier.ts:683-687](file://packages/shared/src/llm-error-classifier.ts#L683-L687)

## 依赖关系分析

```mermaid
graph LR
    ModelAvail["model-availability.ts"]
    ProviderAuth["provider-auth-mode.ts"]
    Catalog["minimax-model-catalog.ts"]
    Classifier["llm-error-classifier.ts"]
    Byok["byok-error-attribution.ts"]
    Platform["platform-error-codes.ts"]
    RetryDef["llm-retry-event.ts"]
    Services["local-runtime-v2 services.ts"]

    ModelAvail --> ProviderAuth
    ModelAvail --> Catalog
    Classifier --> Byok
    Classifier --> Platform
    Services --> RetryDef
    Services --> Classifier
    Services --> ModelAvail
```

**图源**
- [model-availability.ts:1-30](file://packages/config/src/model-availability.ts#L1-L30)
- [llm-error-classifier.ts:1-25](file://packages/shared/src/llm-error-classifier.ts#L1-L25)
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)
- [services.ts:1020-1045](file://packages/local-runtime-v2/src/services.ts#L1020-L1045)

耦合特点总结：

- 模型可用性模块不触碰文件系统，仅依赖提供者认证模式与内置目录。这让“保存模型选择”的路径可以与“真正调用”的路径保持一致。
- 错误分类器是唯一集中维护度量标签和重试规则的位置，新增错误桶需要同步 classifier 与测试。
- BYOK 错误解析被分类器和客户端共同消费，避免了上游包装变化后出现双份解析逻辑。
- 重试事件是一个跨进程契约，具体退避算法由宿主实现，UI 只做强类型解析。

## 性能与可用性权衡

| 权衡点 | 设计选择 | 收益 | 代价 |
|---|---|---|---|
| 默认模型回退 | 从候选回退到 delivered default | 官方模型下线后仍可继续工作 | 需要维护 delivered default 一致性 |
| 错误分类 | 确定性拒绝优先于通用 5xx | 防止反复重发无效请求 | 新错误必须先写稳定正则才能被准确打标 |
| 重试 | 允许名单 + 指数退避 + 最大次数 | 降低网络抖动和瞬态限流的失败率 | 超时、认证、容量类错误必须显式放行 |
| BYOK 归属 | JSON 信封保留旧版本句子 | 兼容老运行时无破坏升级 | 必须小心截断信封和 `[Error]` 前缀 |
| 轻量模式 | 能力裁剪代替硬编码模型名 | 工具和行为与主机能力一致 | 文件读取等问题容易误判为模型问题 |

## 故障排除指南

### 第一步：判断是配置问题还是上游问题

| 现象 | 优先检查 | 下一步 |
|---|---|---|
| 启动或首次对话就报模型不存在 | `provider.*.models`、`custom_provider.*`、`model_order`、`enabled` | 使用可用性检查的输出中的 `route`、`code` 与 `message` 定位缺失位置 |
| 只有指定模型失败，其它正常 | `listRouteModelIds` 返回值、`resolved route`、`fallbacks` | 把引用改为候选回退或 delivered default |
| 401 / 403 | provider 密钥、账户权限、provider-auth-mode | 检查凭据与账号状态；不要盲目重试 |
| 402 / 1400010161 | 账号余额、套餐额度、计费路由 | 检查配额与计费账号，必要时切换 provider 或套餐 |
| 429 | 全局限流、token per minute 限流 | 等待 `Retry-After`，缩短高频小请求频率，增大批间隔 |
| 证书、代理、域名解析失败 | 网络栈错误码、系统代理设置、TLS 根证书 | 先在本机对 `baseURL` 做独立可达性检查 |
| 上游 5xx | 服务提供商健康状态 | 短期重试；持续失败时收集错误原因、`errorCode` 与 `errorProviderId` |

### 第二步：逐项诊断 BYOK 连接失败

| 故障症状 | 配置线索 | 建议动作 |
|---|---|---|
| API key 无效 | `errorProviderId` 指向自定义 provider，`errorCode` 表示鉴权失败 | 刷新或替换 API key；确认 `baseURL` 与该 key 所在区域一致 |
| baseUrl 不可达 | DNS、防火墙、代理、端口 | 用命令行独立访问 `baseURL`；确认环境变量中的代理地址 |
| 证书或代理问题 | `ERR_PROXY_CONNECTION_FAILED`、证书错误码 | 检查操作系统证书存储、浏览器型进程的证书继承方式、代理认证 |
| 跨域 | 浏览器环境下的网络错误或 CDP 诊断 | 若由本地开发服务器返回，先在服务端解决 CORS；若走本地运行时，确认外部请求未绕过代理 |
| 上游限流 | `rate_limited`、`tpm_rate_limited`、`Retry-After` | 减小并发请求、合并短消息、延长重试间隔；不要循环快速重试 |

### 第三步：验证环境变量与模型选择

1. 检查 `provider.minimax.options.authMode`、`baseURL`、`apiKey`、`minimaxModelSource`。
2. 检查 `custom_provider.<id>.enabled`、`baseURL`、`models` 是否与提供者实际支持列表一致。
3. 检查 `provider.<id>.model_order` 中的模型是否确实在 `models` 中启用。
4. 对托管路线确认登录账户与 region 能解析出官方模型。
5. 如果使用了 fallback 候选，确认候选模型的 provider、`model_id` 和参数在当前 preset 下均被接受。
6. 如果是轻量化宿主，确认工具与文件能力是否符合预期，不要把工具缺失当成模型不可用。

### 第四步：查看日志与遥测的关键字段

| 字段 | 来源 | 诊断价值 |
|---|---|---|
| `errorSource` | BYOK 错误信封 | 是否为第三方上游失败 |
| `errorProviderId` | BYOK 错误信封 | 哪个用户定义的 provider 失败 |
| `errorDetail` | BYOK 错误信封 | 上游真实诊断文本 |
| `errorCode` | BYOK 信封或平台错误码 | 是否鉴权失败、额度耗尽或其他业务拒绝 |
| `reason` | LLM 重试事件 | 是否与 `auth`、`quota`、`timeout`、`server_error` 等稳定指标对齐 |
| `maxRetries`、`retryAttempt` | 重试事件 | 是否达到最大重试阈值 |
| `delayMs`、`nextRetryAtMs` | 重试事件 | 是否发生过长退避 |
| `route` | 可用性检查 | 托管、API Key、自定义还是第三方配置路由 |

### 第五步：临时切换 provider-auth-mode 的合理用法

如果确认当前 provider 的凭据或接入环境短期内不可用，可暂时把 `minimax` 的认证模式从托管迁移到 API Key，或反向操作，以此判断问题位于“账号/管理平面”还是“密钥和网络出口”。切换后仍需重新确认 `baseURL` 和 `model_order`，并尽快恢复到受管理的策略。

## 最小修复清单

请按以下顺序排查，避免在不确定原因时盲目重试。

### 配置错误类

- [ ] `provider.minimax.options.authMode` 与预期的托管或密钥模式一致。
- [ ] `provider.minimax.baseURL` 能够被本机解析且不返回 404/403。
- [ ] `minimaxModelSource` 与所选认证模式匹配。
- [ ] `custom_provider` 已启用，未被 `withdrawn`。
- [ ] 模型 ID 在 `models` 中，且没有被设置为 `enabled: false`。
- [ ] `model_order` 中的所有条目确实存在于启用的模型列表中。
- [ ] 如果使用的是 fallback 候选，候选模型的 provider 和名称在当前 preset 下仍存在。
- [ ] 轻量模式下工具缺失与文件读取失败不误判为模型问题。

### 凭据与接入错误类

- [ ] API key 未过期、未撤销，且属于 baseURL 指定的区域。
- [ ] 用户名被限制发送消息时会显示平台错误码，不应作为通用模型错误重试。
- [ ] 401 / 403 不自动重试。
- [ ] 402 / 额度相关代码不自动重试。
- [ ] 429 使用最大重试次数与指数退避，尊重 `Retry-After`。
- [ ] TLS、DNS、代理、跨域在模型调用之外可独立验证。
- [ ] BYOK 错误中包含 `errorProviderId`，以便把责任指向用户配置的第三方 provider。
- [ ] 连续失败已进入 `session.llm_retry.exhausted`，不会再继续浪费请求。

### 运维建议

1. 先确认“调用路线”是否正确，再确认“模型是否在路线模型列表中”。
2. 把认证失败、额度耗尽和安全拒绝与网络超时分开处理。
3. 不要把 400 invalid request 当作可自动重试的上游波动。
4. 对高频小请求增加退避，减少 429 和 tpm 限流。
5. 对持久性 5xx，先采集 `errorCode`、`errorProviderId`、`errorDetail`，再联系上游。
6. 变更 `model_order` 前，确保每个 ID 都已启用且可解析。
7. 备份当前的配置副本后再修改 provider 认证模式或 baseURL。

## 结论

可用性检查、回退、错误分类和重试组成了四道相互独立的防线：

- 模型可用性检查负责“现在能不能叫这个名字的模型”，并在官方模型下架时给出明确的 replacement 语义。
- 回退流程在候选失败时退回到 delivered default，但对非官方路由保持透传。
- 错误分类器把所有形态的上游失败收敛为稳定的 `retryable` 与原因，避免旧插件与新守护进程产生两套指标。
- 重试事件提供结构化重试观测，使 UI、日志和遥测都能看到 `maxRetries`、退避间隔与最终状态。

大多数“模型不可用”或“接入失败”最终可以归为两类：

1. **配置写错**：模型不在列表中、`enabled` 为 `false`、`model_order` 引用了禁用的模型、`authMode` 或 `baseURL` 不匹配，或轻量模式不具备期望的文件与工具能力。
2. **上游服务问题**：密钥无效、配额耗尽、跨域或代理不通、DNS 解析失败、证书不完整，以及 429 与 5xx 导致的短暂不可用。

按照最小修复清单逐项排查后，绝大部分连接问题都可以在不重启服务的情况下定位。对于持续性上游故障，应尽量收集错误原因、提供者标识和重试事件，再与服务提供方一起比对限流曲线、认证区域和 gateway 健康状态。