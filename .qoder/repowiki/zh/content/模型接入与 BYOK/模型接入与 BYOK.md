# 模型接入与 BYOK

<cite>
**本文引用的文件 **
- [byok-config.ts](file://packages/config/src/byok-config.ts)
- [provider-auth-mode.ts](file://packages/config/src/provider-auth-mode.ts)
- [model-availability.ts](file://packages/config/src/model-availability.ts)
- [minimax-model-catalog.ts](file://packages/config/src/minimax-model-catalog.ts)
- [llm-error-classifier.ts](file://packages/shared/src/llm-error-classifier.ts)
- [byok-error-attribution.ts](file://packages/shared/src/byok-error-attribution.ts)
- [llm-retry-event.ts](file://packages/shared/src/llm-retry-event.ts)
- [credential-reference.ts](file://packages/config/src/credential-reference.ts)
- [config.ts](file://packages/config/src/config.ts)
- [model-resolver-byok.ts](file://packages/local-runtime/src/runtime/model-resolver-byok.ts)
</cite>

## 目录

1. [文档目标与适用范围](#文档目标与适用范围)
2. [路由决策：默认 MiniMax Token Plan 如何生效](#路由决策默认-minimax-token-plan-如何生效)
3. [BYOK 兼容模式、认证与自定义头](#byok-兼容模式认证与自定义头)
4. [认证模式 provider-auth-mode](#认证模式-provider-auth-mode)
5. [凭据引用、环境变量与令牌刷新](#凭据引用环境变量与令牌刷新)
6. [模型目录、可用性检查与 fallback 机制](#模型目录可用性检查与-fallback-机制)
7. [轻量模式的限制](#轻量模式的限制)
8. [错误分类与重试建议](#错误分类与重试建议)
9. [故障排除步骤](#故障排除步骤)
10. [依赖关系总览](#依赖关系总览)
11. [配置字段速查](#配置字段速查)

## 文档目标与适用范围

本文说明本仓库中“模型接入层”的行为，重点包括：

- `provider.minimax` 在默认路径下是否走 MiniMax Token Plan。
- `custom_provider` 的三种 OpenAI / Anthropic 兼容 API。
- `provider.options.authMode`、自定义请求头和自定义中继地址。
- 本地运行时如何使用模型目录、检查可用性、处理过期模型和 withdrawn 提供商。
- `lightweight` 相关字段的用途与回退方式。
- 通过配置文件或环境变量切换提供商。
- BYOK 对接 OpenAI 与 Anthropic 的参考结构、凭证引用格式，以及基于 LLM 错误分类的重试策略。

涉及的核心模块位于配置解析包、共享错误分类包和本地运行时模型解析器。

**章节来源**
- [config.ts:1031-1051](file://packages/config/src/config.ts#L1031-L1051)
- [config.ts:1040-1043](file://packages/config/src/config.ts#L1040-L1043)
- [config.ts:1292-1327](file://packages/config/src/config.ts#L1292-L1327)

## 路由决策：默认 MiniMax Token Plan 如何生效

系统并不固定把 `provider.minimax` 绑定到某个外部 endpoint。它会根据以下信息决定最终调用哪条通道：

| 条件 | 实际路由 |
|---|---|
| 提供商 id 是 `minimax_api` | `minimax_api_key` |
| 提供商 id 以 `custom_provider:` 开头 | `custom_provider` |
| 其他未注册提供商 | `configured_provider` |
| 提供商 id 为 `minimax` 且 `minimaxModelSource` 为 `minimax_api_key` | `minimax_api_key` |
| 使用受管 MiniMax baseURL | `managed_token_plan` |
| 其他显式或非受管 baseURL | `configured_provider` |

默认情况下，如果没有显式的非受管 baseURL，`authMode` 会被推断为 `api-key`；但如果 baseURL 命中受管 MiniMax 主机，则 `authMode` 被标记为从受管 baseURL 推断。受管运行时还会把受管 `baseURL` 与 `authMode: managed-login` 同步进有效配置。

```mermaid
flowchart TD
    Start(["选择提供商"]) --> IsApi{"是 minimax_api ?"}
    IsApi -->|是| ApiRoute["minimax_api_key"]
    IsApi -->|否| IsCustom{"是 custom_provider:<id> ?"}
    IsCustom -->|是| CustomRoute["custom_provider"]
    IsCustom -->|否| IsManagedId{"是内置 minimax ?"}
    IsManagedId -->|否| Configured["configured_provider"]
    IsManagedId -->|是| Source{"minimaxModelSource ?"}
    Source -->|minimax_api_key| ApiRoute
    Source -->|token_plan 或未设置| CheckBaseUrl{"options.baseURL 是否匹配受管主机"}
    CheckBaseUrl -->|是| Managed["managed_token_plan"]
    CheckBaseUrl -->|否| Configured
```

**图表来源**
- [model-availability.ts:65-94](file://packages/config/src/model-availability.ts#L65-L94)
- [byok-config.ts:283-352](file://packages/config/src/byok-config.ts#L283-L352)

`minimaxModelSource` 控制的是“已注册的内置 minimax 提供商应走哪个密钥源”，而不是创建新的第三方提供商。它只影响官方模型目录所属的路由。

| 配置项 | 作用 |
|---|---|
| `minimaxModelSource: token_plan` | 内置 minimax 使用受管登录与托管路由 |
| `minimaxModelSource: minimax_api_key` | 内置 minimax 使用 `minimx_api.apiKey`、同一官方目录与路由 |
| `provider.minimax.api` | 仅对非受管、用户创建的自定义提供商有意义 |
| `minimax_api.apiKey`、`minimax_api.baseURL` | 明确 `minimax_api` 专用端点 |

**章节来源**
- [model-availability.ts:65-94](file://packages/config/src/model-availability.ts#L65-L94)
- [byok-config.ts:283-352](file://packages/config/src/byok-config.ts#L283-L352)
- [config.ts:1040-1043](file://packages/config/src/config.ts#L1040-L1043)

## BYOK 兼容模式、认证与自定义头

### 支持的兼容 API

用户自定义提供商通过 `custom_provider.<key>.api` 指定传输协议：

| API 取值 | 行为 |
|---|---|
| `openai-completions` | OpenAI Chat Completions 兼容路由 |
| `openai-responses` | OpenAI Responses 兼容路由 |
| `openai-codex-responses` | Codex Responses 兼容路由，并移除 `baseUrl` 尾部斜杠 |
| 任意其他值 | 统一归入 Anthropic Messages 兼容路由 |

`minimax_api` 始终使用 Anthropic Messages 兼容路由，并通过 `baseURL` 指向 MiniMax 自有端点。

**章节来源**
- [model-resolver-byok.ts:148-164](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L148-L164)
- [model-resolver-byok.ts:70-94](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L70-L94)

### 认证与 base URL

自定义提供商需要能成功构建一次请求。运行时要求：

- `api_key` 或 OAuth 提供方必须存在；否则在按自定义提供商解析模型时抛出异常。
- `base_url` 必须存在；缺失时抛出异常。
- OAuth 提供方仅在 `kind` 为 `oauth` 或 `options.authMode` 为 `oauth` 时写入 `runtimeProvider`。

这意味着 BYOK 既可以是 apiKey 直连，也可以是经运行时的 OAuth 令牌颁发服务中转。

**章节来源**
- [model-resolver-byok.ts:95-145](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L95-L145)

### 自定义请求头

请求头来自两个层级，后者覆盖前者：

| 层级 | 位置 |
|---|---|
| 提供商级别 | `custom_provider.<key>.options.headers` |
| 模型级别 | `custom_provider.<key>.models.<modelId>.headers` |

两者都必须是字符串键值对象；数组与非字符串值被过滤掉。合并后才进入 BYOK 请求。

**章节来源**
- [model-resolver-byok.ts:118-139](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L118-L139)

### 典型配置片段指引

下面给出真实可用结构的说明，不复制正文。实际编写时应替换占位环境名称、提供商标识和端点。

- `minimax_api`：填写 `apiKey` 与可选 `baseURL`；`modelContextLimits` 可覆盖已发布模型的上下文窗口。
- `custom_provider.openai`：

```yaml
custom_provider:
  openai:
    kind: custom
    api: openai-responses
    enabled: true
    options:
      authMode: api-key
      apiKey: ${OPENAI_API_KEY}
      baseURL: https://your-openai-compatible-endpoint/v1
      headers:
        X-Tenant: your-tenant
    models:
      gpt-custom:
        name: "GPT Compatible Model"
        limit:
          context: 128000
          output: 32768
        thinking_config:
          mode: switchable
```

- `custom_provider.anthropic`：

```yaml
custom_provider:
  anthropic:
    kind: custom
    api: anthropic-messages
    enabled: true
    options:
      apiKey: ${ANTHROPIC_API_KEY}
      baseURL: https://your-anthropic-compatible-endpoint
      headers:
        X-Agent-Project: internal
    models:
      claude-sonnet:
        name: "Claude-Compatible"
        limit:
          context: 200000
          output: 32768
```

这里的 `${...}` 不是普通占位符；它是严格的环境变量引用格式，见下一节。

**章节来源**
- [model-resolver-byok.ts:95-164](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L95-L164)
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)

## 认证模式 provider-auth-mode

`provider.options.authMode` 支持三个值：

| authMode | 含义 | 注意 |
|---|---|---|
| `managed-login` | 使用受管登录流程 | 若 baseURL 不在受管允许列表内，会产生警告 |
| `api-key` | 按明文密钥或环境变量中的密钥直连 | 没有显式 baseURL 时的默认推断结果之一 |
| `oauth` | 通过 OAuth 提供方获取访问令牌 | 主要用于自定义 OAuth 提供商映射 |

推断优先级如下：

1. 如果值是合法枚举，采用显式值。
2. 如果 baseURL 属于受管 MiniMax 来源主机，推断为 `managed-login`，并在调试输出中提示应显式声明。
3. 否则推断为 `api-key`。

未知字符串会保留原值、产生兼容性解析警告，但不会被接受为合法模式。受管运行时保护模式下，受管 `provider.minimax` 会被强制回退到当前预设的 `authMode` 与 baseURL。

```mermaid
flowchart TD
    Input(["读取 authMode 与 baseURL"]) --> Explicit{"是否为受管登录、API 密钥或 OAuth？"}
    Explicit -->|是| UseExplicit["显式模式"]
    Explicit -->|否| WarnUnknown["记录未知 authMode 警告"]
    WarnUnknown --> CheckUrl{"baseURL 是否属于受管域名"}
    CheckUrl -->|是| InfersManaged["推断为 managed-login"]
    CheckUrl -->|否| InferApiKey["推断为 api-key"]
    UseExplicit --> Output(["返回认证模式与来源"])
    InfersManaged --> Output
    InferApiKey --> Output
```

**图表来源**
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [byok-config.ts:283-352](file://packages/config/src/byok-config.ts#L283-L352)

受管主机的判断不包含 URL 中的用户名或密码；带上凭据即使主机名一致也视为不受管。这是为了防止凭据伪装造成信任偏差。

**章节来源**
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [byok-config.ts:283-352](file://packages/config/src/byok-config.ts#L283-L352)

## 凭据引用、环境变量与令牌刷新

### 支持的引用格式

凭证字段只接受两种形式：

| 输入 | 结果 |
|---|---|
| 空值或缺失 | 凭证不存在 |
| 普通字符串 | 作为明文凭证使用 |
| 形如 `${NAME}` 的整串值 | 解析为环境变量 `NAME` 的值 |
| 非字符串类型 | 严格模式下抛出类型错误 |
| 部分插值如 `Bearer ${NAME}` | 不作为安全引用，保持原始文本 |

之所以拒绝部分插值，是因为配置边界无法在不猜测前缀规则的前提下安全判定哪些部分是变量。

### 解析与探测

- 严格解析器在读取凭据时立即查找环境变量；未设置时抛出错误。
- 探针接口用于不需要抛错的场景，例如连接指纹或查看配置是否包含凭证。当环境变量缺失时，探针仍报告“已配置但未解析”。

因此，“更换令牌无需改配置文件”的真实语义是：**将完整环境变量名放入 `${NAME}`，再通过外部环境刷新该变量。** 如果环境变量本身是硬编码字符串，则不具备动态刷新能力。

| 查询方式 | 适合场景 |
|---|---|
| 完整 `${ENV_VAR}` | 配置中留壳，运行前注入或轮转 |
| `probeProviderCredential` | 只显示是否配置及其来源，不阻塞 |
| 直接传明文 | 调试或不可用变量来源的系统，但不建议用于生产 |

### 与令牌刷新流程的关系

系统并未在 BYOK 凭证层内重建令牌；它负责两件事：

1. 确认凭据是可读的环境变量引用或明文字符串。
2. 在发起请求或构造连接指纹时，读取最新的环境变量值。

真正的令牌刷新应由外部进程完成，例如：

- 启动脚本写入 `$OPENAI_API_KEY`、`$ANTHROPIC_API_KEY` 等变量。
- OAuth 提供方管理 `authProvider` 对应的临时令牌，运行时仅复用其 OAuth 提供者标识。
- CI、容器平台或密钥管理系统在执行命令前注入变量。

**章节来源**
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)
- [model-resolver-byok.ts:95-145](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L95-L145)

## 模型目录、可用性检查与 fallback 机制

### 模型目录组成

MiniMax 官方模型目录分为三层：

| 来源 | 内容 | 权重 |
|---|---|---|
| `minimax-model-catalog.ts` | 首次运行的最低保障快照 | 远程同步前兜底 |
| 已同步的受管快照 | 交付侧可下架或调整默认顺序 | 有值时覆盖内置目录 |
| `provider.minimax.models` 的用户覆盖 | 用户自行启用、禁用或扩展模型 | 只在保留的管理表里合并 |

内置目录至少提供 M3 系列及 M3.1 Flash 的能力描述，包括附件、工具调用、温度、模态、上下文窗口、思考开关及变体。

**章节来源**
- [minimax-model-catalog.ts:1-62](file://packages/config/src/minimax-model-catalog.ts#L1-L62)

### 可用性与路由解耦

可用性检查是一个纯函数：它接收静态配置投影、提供商 id、模型 id、预设键和选择来源，回答这个调用是否可能成功。

```mermaid
flowchart TD
    Input(["提供商与模型"]) --> ResolveRoute["解析调用路由"]
    ResolveRoute --> ListModels["列举当前路由可用模型"]
    ListModels --> Match{"模型在列表内？"}
    Match -->|是| Available["可用"]
    Match -->|否| DefaultSource{"选择来源是配置默认？"}
    DefaultSource -->|是| ErrorCodeA["DEFAULT_MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    DefaultSource -->|否| ErrorCodeB["MODEL_NOT_AVAILABLE_FOR_ROUTE"]
    ErrorCodeA --> NotAvailable["不可用"]
    ErrorCodeB --> NotAvailable
```

**图表来源**
- [model-availability.ts:96-186](file://packages/config/src/model-availability.ts#L96-L186)

关键约定：

- 内置 `minimax` 与 `minimax_api` 都走官方目录。
- 自定义提供商保留自己的 `models` 列表。
- `minimax_api_key` 路由也会复用内置目录，因为 MiniMax 自有端点仍使用官方模型语义。
- 只有官方目录中的模型才会在交付过程中“退役”。

### Fallback 与替换规则

| 引用状态 | 处理方式 |
|---|---|
| 当前路由下可用 | 不替换，直接调用 |
| 官方路由的模型已被删除 | 优先使用配置的 `fallbacks` |
| 无 `fallbacks` 但有官方目录 | 回退到交付默认模型 |
| 自定义提供商整体 withdrawn | 使用 `fallbacks`，失败则退回到内置最小化默认模型 |
| 受管路由之外 | 透传给上游自行裁决 |

```mermaid
flowchart TD
    Ref(["模型引用"]) --> Listed{"路由列表包含该模型？"}
    Listed -->|是| Keep["保持不变"]
    Listed -->|否| Withdrawn{"自定义提供商已撤回？"}
    Withdrawn -->|是| CauseUnavailable["原因：unavailable"]
    Withdrawn -->|否| CauseRetired["原因：retired"]
    CauseRetired --> Fallback["尝试 fallbacks"]
    CauseUnavailable --> Fallback
    Fallback --> FoundFallback{"找到可用候选？"}
    FoundFallback -->|是| ReplaceFallback["替换为 fallback"]
    FoundFallback -->|否| OfficialView["计算官方目录交付默认"]
    OfficialView --> HasDefault{"存在默认模型？"}
    HasDefault -->|是| ReplaceDefault["替换为 delivered_default"]
    HasDefault -->|否| Passthrough["透传给上游"]
```

**图表来源**
- [model-availability.ts:201-292](file://packages/config/src/model-availability.ts#L201-L292)

`deliveredDefaultModelId` 的查找顺序是：

1. `model_order` 中第一个仍在目录里的模型。
2. 首次运行默认模型 `MiniMax-M3.1-Flash`。
3. 目录中第一个可用模型。

如果快照中没有任何可用模型，回退结果为 `undefined`，此时引用改为透传。

**章节来源**
- [model-availability.ts:201-315](file://packages/config/src/model-availability.ts#L201-L315)
- [minimax-model-catalog.ts:7-20](file://packages/config/src/minimax-model-catalog.ts#L7-L20)

### 自定义提供商迁移行为

历史版本允许把用户拥有的 providers 写在 `provider.*` 之下；新解析逻辑会把这些条目迁移到 `custom_provider`，并：

- 记录旧 key 到新 key 的映射。
- 改写 `defaultModel` 与 `defaultLightModel` 中的 `provider/id` 形式。
- 更新 `nexus.model.providerID`。
- 生成带时间戳和随机值的备份文件。
- 保留保留名称不被复用。

迁移是“落盘迁移”，不会影响当前运行时已经加载的配置视图；真正落盘发生在写回成功之后。

**章节来源**
- [byok-config.ts:201-352](file://packages/config/src/byok-config.ts#L201-L352)
- [byok-config.ts:400-595](file://packages/config/src/byok-config.ts#L400-L595)

## 轻量模式的限制

`defaultLightModel` 定义辅助任务使用的轻量模型，例如标题生成等。它的类型仍是 `providerID/modelID` 字符串，默认回退到 `defaultModel`。

系统不会独立维护一套完整的轻量模型执行引擎；轻量任务主要降低非核心路径的资源压力。当前可见约束是：

| 字段 | 效果 |
|---|---|
| `defaultLightModel` | 供辅助任务使用的 `providerID/modelID` |
| 缺失时使用 `defaultModel` | 轻量路径不再引入额外必填字段 |
| 可用性校验仍由通用模型层负责 | 轻量任务同样不能调用不可用模型 |
| BYOK 模型层没有针对轻量模式新增独立通信层 | 轻量选择更多是配置入口，而非运行时分支 |

因此，不要假设轻量模型可以完全脱离 BYOK 或 MiniMax 路由。它只是另一个模型引用，最终仍要落到已选定的模型路由上。

**章节来源**
- [config.ts:1051](file://packages/config/src/config.ts#L1051)
- [model-availability.ts:96-186](file://packages/config/src/model-availability.ts#L96-L186)

## 错误分类与重试建议

### 统一错误分类

所有 LLM 调用共享一个分类器。它同时服务守护进程和本地运行时插件，保证遥测指标标签稳定，避免同类故障出现两套时序。

输入来源有两类：

1. 原始抛错对象，常见于守护进程链路。
2. 结构化三元组 `{ statusCode, errorMessage, finishReason }`，常见于已适配 SDK 的插件链路。

分类后产出信号集合和指标原因，再决定是否允许重试。

### 可重试的错误

| 错误信号 | 是否可重试 | 建议 |
|---|---:|---|
| `network` | 是 | 等待网络恢复后可继续；会话重试事件可进入 waiting 状态 |
| `timeout` | 是 | 考虑指数退避，但不要无限重试 |
| `rate_limited` | 是 | 通常带有重试间隔，应按限流响应退避 |
| `tpm_rate_limited` | 是 | 属于更严格的吞吐量限额，退避幅度大于普通限速 |
| `overloaded` | 是 | 集群过载时延迟重投更有效 |
| `usage_limit` | 否 | 不应重试相同请求 |
| `credits_exhausted` | 否 | 应先检查额度与账户状态 |
| `auth` | 否 | 需重新授权或刷新凭据 |
| `content_filter`、`refusal` | 否 | 提示词被安全层拒绝，重试相同内容无效 |
| `bad_request`、`not_found` | 否 | 修正请求或模型引用 |
| `request_too_large`、`context_overflow`、`image_limit` | 否 | 压缩历史、拆分图片或使用更长上下文模型 |
| `empty_response` | 通常视情况处理 | 结合断流信号确定是否需要重投 |
| `abort` | 否 | 用户或上层已取消 |

### 重试决策优先级

可重试判断遵循严格优先级：

1. 用户主动中止、配额耗尽、信用用尽、内容过滤或安全拒绝直接禁止重试。
2. 401 / 403 或已有认证协议码禁止重试。
3. 超时和网络中断允许重试。
4. 已解析的速率限制、TPM 限速和集群过载码允许重试。
5. HTTP 429 会结合 TPM 信号区分两类限速。
6. HTTP 529 归类为集群过载。
7. 其余泛 5xx 与未知错误保持 fail closed，不盲目重试。

```mermaid
flowchart TD
    Err(["LLM 错误"]) --> Fatal{"是否为用户中止、配额、信用、安全或认证？"}
    Fatal -->|是| DenyRetry["禁止重试"]
    Fatal -->|否| StatusCheck{"是否为 401/403？"}
    StatusCheck -->|是| DenyAuth["禁止重试"]
    StatusCheck -->|否| Transient{"是否为超时或网络错误？"}
    Transient -->|是| AllowTransient["允许重试"]
    Transient -->|否| RateLimit{"是否为速率或集群过载？"}
    RateLimit -->|是| AllowRate["允许重试"]
    RateLimit -->|否| Unknown["禁止重试并保持闭源"]
```

**图表来源**
- [llm-error-classifier.ts:696-764](file://packages/shared/src/llm-error-classifier.ts#L696-L764)

### BYOK 上游错误归属

BYOK 失败文本采用信封格式：外层是 `BYOK upstream error: {...}`，内层包含 `errorCode`、`message`、`errorDetail`、`errorProviderId` 和 `errorSource`。兼容旧格式也能解析出提供商 id 与细节。

这样做的好处是：

- 分类器可以从消息中剥离用户选择的提供商 id，避免把业务 id 误判为错误信号。
- UI、重试层、诊断和会话状态都能读取同一份来源。
- 被截断的 JSON 信封仍可尝试读出 provider、detail 和部分 errorCode。

**章节来源**
- [byok-error-attribution.ts:1-157](file://packages/shared/src/byok-error-attribution.ts#L1-L157)
- [llm-error-classifier.ts:1-200](file://packages/shared/src/llm-error-classifier.ts#L1-L200)

### 会话级重试事件

可重试错误会发出 `session.llm_retry` 事件，携带：

| 字段 | 含义 |
|---|---|
| `scope` | agent、compaction、title 或 archive-title |
| `status` | waiting、recovered、exhausted、cancelled |
| `retryAttempt`、`maxRetries`、`requestAttempt` | 当前重试层编号 |
| `delayMs`、`nextRetryAtMs` | 退避节奏 |
| `waitingFor` | 值为 `network` 时暂停计数，直到网络恢复 |
| `error.providerId` | 仅 BYOK 自定义提供商存在，便于客户侧正确归因 |

**章节来源**
- [llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)

## 故障排除步骤

### 无法识别的 authMode

症状：日志中出现 `Unknown provider authMode "xxx"`。

排查：

1. 确认值是 `managed-login`、`api-key` 或 `oauth`。
2. 如果是从 baseURL 推导出的受管模式，显式添加 `options.authMode: managed-login`。
3. 如果使用了非受管 baseURL，不要硬填 `managed-login`，否则会受到警告；改用 `api-key` 或正确设置受管 baseURL。

**章节来源**
- [provider-auth-mode.ts:54-105](file://packages/config/src/provider-auth-mode.ts#L54-L105)

### 自定义提供商缺少基础参数

症状：解析自定义提供商时抛出 `LocalModelResolver` 错误。

排查：

- 是否有 `api_key` 或 OAuth 提供方。
- `base_url` 是否指向可用的兼容网关。
- `enabled` 是否为 `false`，被禁用的提供商永远不会被调用。
- `api` 是否为 OpenAI 或 Anthropic 兼容值；其他值会被归入 Anthropic Messages。

**章节来源**
- [model-resolver-byok.ts:95-145](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L95-L145)

### 环境变量引用未生效

症状：配置中写了 `${KEY}`，但仍报错或报变量缺失。

排查：

1. 检查引用是否恰好匹配 `/^\$\{[A-Za-z_][A-Za-z0-9_]*\}$/`。
2. 不要把 `${KEY}` 写成 `Bearer ${KEY}`；这种写法不会被视为安全引用。
3. 在运行进程中确认变量确实存在且已 trim。
4. 如果只想探测配置是否存在而不想触发抛错，使用凭证探针接口。

**章节来源**
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)

### 模型突然不可用

症状：历史 session 或默认模型引用失效。

排查：

1. 查看该模型在当前路由的 `listRouteModelIds` 中。
2. 如果引用来自官方目录，检查是否被标记为退役。
3. 如果来自 withdrawn 的自定义提供商，看 `fallbacks` 是否覆盖了现有模型。
4. 如果没有 `fallbacks`，回退到 `deliveredDefaultModelId`。
5. 如果官方目录下也没有可用模型，引用将被透传给上游；此时问题可能表现为上游返回 not found。

**章节来源**
- [model-availability.ts:186-315](file://packages/config/src/model-availability.ts#L186-L315)

### 高频 429 或 TPM 限制

症状：调用频繁命中限流。

排查：

1. 查看错误分类中是 `rate_limited` 还是 `tpm_rate_limited`。
2. 若为 TPM 限速，应优先减少并发、拉长请求周期，必要时换用更低吞吐的模型或分批请求。
3. 若是普通速率限制，按后端 Retry-After 退避。
4. 避免在 `usage_limit`、`credits_exhausted`、`auth` 等不可重试信号上重试。

**章节来源**
- [llm-error-classifier.ts:696-846](file://packages/shared/src/llm-error-classifier.ts#L696-L846)

### 内容安全拦截

症状：响应被拒绝但没有明确的状态码，或出现 refusal、content filter。

排查：

1. 分类器会把 `stop_reason: refusal`、`content_policy_violation`、`invalid_prompt`、`content_policy_rejected` 等信号加入安全拒绝集合。
2. 这类错误不应重试，因为上游安全层会再次拒绝相同输入。
3. 如果是网关包装了供应商拒绝，仍需检测 `content_policy_rejected` 等确定性标记。

**章节来源**
- [llm-error-classifier.ts:117-160](file://packages/shared/src/llm-error-classifier.ts#L117-L160)

## 依赖关系总览

```mermaid
graph TB
    ConfigByok["byok-config.ts"]
    ProviderAuth["provider-auth-mode.ts"]
    ModelAvail["model-availability.ts"]
    MinimaxCatalog["minimax-model-catalog.ts"]
    CredentialRef["credential-reference.ts"]
    LocalByokResolver["model-resolver-byok.ts"]
    ErrorClassifier["llm-error-classifier.ts"]
    ByokAttribution["byok-error-attribution.ts"]
    LlmRetryEvent["llm-retry-event.ts"]

    ModelAvail --> ProviderAuth
    ModelAvail --> MinimaxCatalog
    ConfigByok --> MinimaxCatalog
    ConfigByok --> ProviderAuth
    ConfigByok --> MinimaxCatalog
    LocalByokResolver --> CredentialRef
    ErrorClassifier --> ByokAttribution
    LlmRetryEvent --> ErrorClassifier
    LocalByokResolver --> MinimaxCatalog
```

**图表来源**
- [byok-config.ts:1-40](file://packages/config/src/byok-config.ts#L1-L40)
- [model-availability.ts:1-40](file://packages/config/src/model-availability.ts#L1-L40)
- [model-resolver-byok.ts:70-164](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L70-L164)
- [llm-error-classifier.ts:1-40](file://packages/shared/src/llm-error-classifier.ts#L1-L40)

## 配置字段速查

| 字段 | 位置 | 说明 |
|---|---|---|
| `minimaxModelSource` | 根配置 | `token_plan` 或 `minimax_api_key` |
| `provider.minimax` | 根配置 | 内置 MinimMax 提供商；受管运行时受保护重写 |
| `provider.minimax.options.authMode` | 提供商选项 | `managed-login`、`api-key`、`oauth` |
| `provider.minimax.options.baseURL` | 提供商选项 | 受管 baseURL 会影响认证推断和路由 |
| `minimax_api.apiKey` | 根配置 | MiniMax API key 专用密钥 |
| `minimax_api.baseURL` | 根配置 | MiniMax API key 专用端点 |
| `minimax_api.modelContextLimits` | 根配置 | 覆盖官方模型的上下文窗口 |
| `custom_provider.<key>` | 根配置 | 用户自定义 BYOK 提供商 |
| `custom_provider.<key>.api` | 自定义提供商 | `openai-completions`、`openai-responses`、`openai-codex-responses` 或其他 |
| `custom_provider.<key>.options.apiKey` | 自定义提供商 | 明文或 `${ENV_VAR}` |
| `custom_provider.<key>.options.baseURL` | 自定义提供商 | 必填 |
| `custom_provider.<key>.options.headers` | 自定义提供商 | 提供商级别自定义请求头 |
| `custom_provider.<key>.models.<id>.headers` | 自定义模型 | 模型级别请求头，可覆盖提供商级别 |
| `custom_provider.<key>.enabled` | 自定义提供商 | `false` 表示保留配置但不再调用 |
| `custom_provider.<key>.withdrawn` | 运行时视图 | 使引用像退役模型一样被替换 |
| `custom_provider.<key>.fallbacks` | 自定义模型或提供商 | 被退役或撤回后的替换候选 |
| `defaultModel` | 根配置 | 新对话的默认模型 |
| `defaultLightModel` | 根配置 | 轻量辅助任务的默认模型，缺省时回退到 `defaultModel` |
| `model_order` | 提供商视图 | 决定官方目录中的交付默认顺序 |

以上字段均可通过配置文件或运行时生成的配置视图传递；实际运行时以有效的配置投影为准。