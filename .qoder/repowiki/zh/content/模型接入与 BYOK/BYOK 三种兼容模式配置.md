# BYOK 三种兼容模式配置

<cite>
**本文档引用的文件**
- [byok-config.ts](file://packages/config/src/byok-config.ts)
- [provider-auth-mode.ts](file://packages/config/src/provider-auth-mode.ts)
- [credential-reference.ts](file://packages/config/src/credential-reference.ts)
- [local-model-provider-write.ts](file://packages/config/src/local-model-provider-write.ts)
- [env-builder.ts](file://packages/config/src/env-builder.ts)
- [config.ts](file://packages/config/src/config.ts)
- [model-availability.ts](file://packages/config/src/model-availability.ts)
- [model-resolver-byok.ts](file://packages/local-runtime/src/runtime/model-resolver-byok.ts)
- [model-resolver.ts](file://packages/local-runtime/src/runtime/model-resolver.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与稳定性考虑](#性能与稳定性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

BYOK（Bring Your Own Key，自带密钥）允许用户在不受平台 Token 额度管理的条件下，直接调用自己的 OpenAI、Anthropic 或其他兼容服务的端点。当前代码库把 BYOK 拆成两条明确的路径：

| 路径 | 配置文件树 | 典型用途 | 默认协议 |
|---|---|---|---|
| `minimax_api` | `minimax_api.apiKey`、`minimax_api.baseURL`、`minimax_api.modelContextLimits` | MiniMax 官方 API 路由 + 用户自己的 API Key | `anthropic-messages` |
| `custom_provider:<key>` | `custom_provider.<key>.options.apiKey`、`.options.baseURL`、`.api`、`.models` | 第三方或内部网关 | `openai-completions`、`openai-responses`、`openai-codex-responses`、`anthropic-messages` |

三种目标协议在「字段要求」上差异很大：

- **`openai-completions`**：通常需要 `baseUrl` 和 `apiKey`；`defaultModel` 作为模型标识透传；自定义 Header 放在 `options.headers` 中，由运行时合并到请求头。
- **`openai-responses`**：同上，但模型名称通常不带 `/v1/chat/completions` 语义，且会经历一次 URL 尾部斜杠规范化处理。
- **`anthropic-messages`**：MiniMax 的 Anthropic Messages 路由仍共享官方模型表；自定义提供者会把缺少显式 `api` 的情况一律视为该协议。

对初学者来说，最常见的成功路径是：**只填 `apiKey` 与 `baseUrl`，并确保自定义提供者的 `api` 字段正确填写**。进阶场景才涉及 `httpHeaders`、超时重试、Header 签名以及中继代理下的网络异常定位。

## 项目结构

BYOK 相关能力横跨 `@mavis/config`（配置解析与写入保护）与本地运行时（模型选择与凭据解析）。关键模块如下：

```mermaid
graph TB
    subgraph "配置层"
        Config["config.ts<br/>ProviderOptions / CustomProviderConfig"]
        ByokSchema["byok-config.ts<br/>MinimaxApiConfig / LegacyMigration"]
        AuthMode["provider-auth-mode.ts<br/>managed-login / api-key / oauth"]
        Credential["credential-reference.ts<br/>${env:VAR} 纯字符串引用"]
        Writer["local-model-provider-write.ts<br/>updateLocalByokConfig"]
        EnvBuilder["env-builder.ts<br/>环境变量隔离转发"]
    end

    subgraph "路由与可用性"
        Availability["model-availability.ts<br/>resolveModelCallRoute"]
        ResolverByOk["model-resolver-byok.ts<br/>planCustomProviderResolution"]
        Resolver["model-resolver.ts<br/>BYOK 模型入口"]
    end

    Config --> ByokSchema
    Config --> ProviderAuthMode["provider-auth-mode.ts"]
    Credential --> ByokSchema
    Writer --> ByokSchema
    EnvBuilder --> Resolver
    ByokSchema --> Availability
    Availability --> Resolver
    Resolver --> ResolverByOk
```

**图表来源**
- [config.ts:1250-1340](file://packages/config/src/config.ts#L1250-L1340)
- [byok-config.ts:1-100](file://packages/config/src/byok-config.ts#L1-L100)
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)
- [local-model-provider-write.ts:1-120](file://packages/config/src/local-model-provider-write.ts#L1-L120)
- [env-builder.ts:1-24](file://packages/config/src/env-builder.ts#L1-L24)
- [model-availability.ts:1-160](file://packages/config/src/model-availability.ts#L1-L160)
- [model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [model-resolver.ts:340-469](file://packages/local-runtime/src/runtime/model-resolver.ts#L340-L469)

### 与三种协议的对应位置

三种协议不是并列的三张独立表，而是由自定义提供者的 `api` 字段解析出来的结果：

```mermaid
flowchart TD
    StartNode["解析 custom_provider.*.api"] --> CheckOpenaiCompletions{"等于 openai-completions ?"}
    CheckOpenaiCompletions -->|"是"| ApiA["使用 openai-completions 协议"]
    CheckOpenaiCompletions -->|"否"| CheckOpenaiResponses{"等于 openai-responses ?"}
    CheckOpenaiResponses -->|"是"| ApiB["使用 openai-responses 协议"]
    CheckOpenaiResponses -->|"否"| CheckCodex{"等于 openai-codex-responses ?"}
    CheckCodex -->|"是"| ApiC["使用 openai-codex-responses 协议<br/>并对 baseUrl 做尾部斜杠清理"]
    CheckCodex -->|"否"| DefaultApi["回退为 anthropic-messages"]
```

**图表来源**
- [model-resolver-byok.ts:135-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L135-L165)

**本节来源**
- [byok-config.ts:201-320](file://packages/config/src/byok-config.ts#L201-L320)
- [config.ts:1250-1340](file://packages/config/src/config.ts#L1250-L1340)
- [model-resolver-byok.ts:135-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L135-L165)

## 核心组件

### byok-config.ts：BYOK Schema 与迁移

`byok-config.ts` 主要承担两件事：定义可接受的 BYOK 数据结构，并在受管运行时上把历史 `provider.*` 中的 BYOK 配置安全迁移到 `custom_provider` 中。

| 类型 | 职责 | 必填性 |
|---|---|---|
| `MinimaxApiConfig` | 代表「MiniMax API」设置页数据 | 至少需要 `apiKey`；`baseURL` 可选 |
| `parseMinimaxApiConfig` | 从原始对象解析 `apiKey`、`baseURL`、`modelContextLimits` | 返回 `undefined` 时说明没有有效字段 |
| `parseModelContextLimits` | 校验每模型的 context 值为正整数 | 非空记录才会进入模型列表 |
| `normalizeLegacyThinkingEfforts` | 兼容旧版 `thinking.effort` 等字段 | 不影响 BYOK 基础字段 |
| `applyRequiredProviderOverrides` | 对 `provider.minimax` 注入运行期保护 | 不修改用户拥有的 `minimax_api` / `custom_provider` |

`MinimaxApiConfig` 暴露的关键字段是 `apiKey` 与 `baseURL`，另外还维护面向官方模型的 `modelContextLimits`。注意它并不直接持有 `httpHeaders`；Header 通过更通用的 `ProviderOptions.headers` 机制进入后续请求链路。

迁移侧最关键的安全设计是：

1. 只检测形状符合 `hasLegacyByokProviderShape` 的记录——即存在非空 `options.apiKey`、`options.baseURL` 和非空的 `models`。
2. 不允许误转已存在的内置 `minimax` 与 `minimax_api`。
3. 迁移后的自定义提供者统一加上 `kind: 'custom'`、`enabled: true`，并把旧选项包装进新的 `options`。
4. 写操作始终经过受保护写入函数，避免普通配置更新接口触碰秘密字段。

**本节来源**
- [byok-config.ts:1-100](file://packages/config/src/byok-config.ts#L1-L100)
- [byok-config.ts:100-200](file://packages/config/src/byok-config.ts#L100-L200)
- [byok-config.ts:201-320](file://packages/config/src/byok-config.ts#L201-L320)
- [byok-config.ts:320-595](file://packages/config/src/byok-config.ts#L320-L595)

### provider-auth-mode.ts：认证模式识别与优先级

`provider-auth-mode.ts` 给出统一的认证模式三元组：

| 值 | 含义 | 常见触发条件 |
|---|---|---|
| `managed-login` | 使用平台托管登录与 Token Plan | 显式声明，或 baseURL 命中托管主机白名单 |
| `api-key` | 使用显式 `apiKey` | 默认回退路径，也是 BYOK 最常用的模式 |
| `oauth` | 使用 OAuth 认证提供方 | 自定义提供者中 `authMode` 或 `kind` 显式设为 `oauth` |

优先级规则如下：

1. 若用户提供合法字符串 `authMode`，以 `explicit` 为准。
2. 否则判断 `baseURL` 是否属于托管 MiniMax 主机：支持 `agent.minimax.io`、`agent.minimax.cn`，并保留历史域名用于兼容。
3. 托管主机回退为 `inferred-managed-base-url`。
4. 最终回退为 `default-api-key`。

当显式传入未知 `authMode` 值时，系统不会崩溃，而是生成兼容性警告，继续走推断逻辑。对于 `managed-login` 但指向非托管 host 的情况，也会在输出警告中提示用户，除非显式允许覆盖。

```mermaid
flowchart TD
    InputStart["接收 authMode 与 baseURL"] --> TrimBase["规范化并检查托管主机"]
    TrimBase --> HasExplicit{"authMode 是否为已知值 ?"}
    HasExplicit -->|"是"| ExplicitBranch["source = explicit"]
    ExplicitBranch --> ManagedCheck{"authMode 是 managed-login<br/>但 baseURL 非托管 ?"}
    ManagedCheck -->|"是"| WarningA["记录警告"]
    ManagedCheck -->|"否"| ReturnA["返回 resolved 结果"]
    WarningA --> ReturnA

    HasExplicit -->|"否"| ManagedFallback{"baseURL 是托管主机 ?"}
    ManagedFallback -->|"是"| InferredBranch["source = inferred-managed-base-url"]
    ManagedFallback -->|"否"| DefaultBranch["source = default-api-key"]
    InferredBranch --> ReturnB["返回 resolved 结果"]
    DefaultBranch --> ReturnB
```

**图表来源**
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)

### credential-reference.ts：外部凭据引用写法

这个模块解决一个敏感问题：明文密钥不应该长期留在配置文件中。它接受两种形式：

| 写法 | 解析行为 |
|---|---|
| `"sk-xxxx"` | 作为明文密钥直接返回 |
| `"${API_KEY}"` | 从环境变量中读取真实值 |
| `"Bearer ${T}"` | 不展开，按明文传递 |
| `"$NAME"` | 不展开，按明文传递 |

关键约束是**必须是整串 `${VAR}` 引用**。因为部分插值无法在配置边界做确定性拒绝，所以系统宁可保持保守：只认完整引用。

两个对外方法体现不同的容错等级：

- `resolveProviderCredential`：严格模式，缺少环境变量会抛错。
- `probeProviderCredential`：探测模式，变量缺失时只表示「配置了但未解析」，适合连接指纹、控制台展示等不会立即发请求的场景。

```mermaid
flowchart TD
    StartRead["读取凭证字段的原始值"] --> TypeCheck{"值是字符串吗 ?"}
    TypeCheck -->|"否"| ThrowError["抛出类型错误"]
    TypeCheck -->|"是"| TrimValue["去除首尾空白"]
    TrimValue --> IsEmpty{"值为空吗 ?"}
    IsEmpty -->|"是"| ReturnUndefined["返回 undefined"]
    IsEmpty -->|"否"| MatchPattern{"是否匹配 ^\\$\\{NAME\\}$ ?"}
    MatchPattern -->|"否"| ReturnPlaintext["返回原始文本"]
    MatchPattern -->|"是"| LookupEnv["从 env 查变量名"]
    LookupEnv --> Found{"环境变量存在吗 ?"}
    Found -->|"否"| StrictThrow["严格模式下抛错"]
    Found -->|"是"| ReturnResolved["返回去空白后的环境变量值"]
    StrictThrow --> ProbeFallback["探测模式返回未解析状态"]
```

**图表来源**
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)

### local-model-provider-write.ts：持久化 BYOK 配置

手动编辑配置文件很容易引入 YAML 语法错误或意外删除其他字段。该文件提供的写入通道把 BYOK 根限定在两个安全区：

- `minimax_api`
- `custom_provider`

它同时维护 `minimaxModelSource`、`defaultModel`、`defaultModelVariant` 等运行时选择项。写入前会做一次轻量草稿转换与合法性校验，包括：

| 检查项 | 失败后果 |
|---|---|
| `defaultModel` 为空字符串 | 抛出本地模型配置验证错误 |
| `contextLimit` 不是安全整数、不大于 0、或超过最大范围 | 抛出本地模型上下文配置错误 |
| `thinking.effort` 为空字符串 | 抛出思考深度相关错误 |
| `minimax_api` 或 `custom_provider` 不是对象 | 抛出 BYOK 子树无效错误 |
| 危险路径片段如 `__proto__` | 在其它写路径中被拦截 |

此外，当上层写入的 `defaultModel` 变化时，会同步清理旧的 `defaultModelThinking` 与 `defaultModelContextWindow`，避免残留陈旧信息。

所有写操作都通过 `withLockedConfig` 完成，这是防止并发覆盖的第一道防线。

**本节来源**
- [local-model-provider-write.ts:1-120](file://packages/config/src/local-model-provider-write.ts#L1-L120)
- [local-model-provider-write.ts:120-230](file://packages/config/src/local-model-provider-write.ts#L120-L230)

### model-resolver-byok.ts：三种协议的执行规划

这是 BYOK 配置真正决定协议走向的位置。其核心逻辑是：

1. 如果用户选择了 `minimax_api`，则强制协议为 `anthropic-messages`。
2. 如果是 `custom_provider:<key>`，则读取 `.api`。
3. 仅当 `.api` 精确等于 `openai-completions`、`openai-responses` 或 `openai-codex-responses` 时才返回相应协议。
4. 否则一律按 `anthropic-messages` 处理。
5. 自定义提供者还必须存在对应模型键，否则被视为不可用。
6. 若既没有 `apiKey` 也没有 OAuth `authProvider`，则提前报错，而不是等到网络层再失败。

`openai-codex-responses` 有一个特殊的 baseUrl 处理：会去掉末尾斜杠，而其他协议会走 `normalizeProviderBaseUrl`。

**本节来源**
- [model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)

## 架构总览

整体调用链可以概括为：配置层定义字段 → 运行时选择协议 → 凭据层解析密钥 → 模型可用性检查 → 实际请求发出。

```mermaid
sequenceDiagram
    participant User as "用户或 TUI 设置页"
    participant Config as "配置层"
    participant Write as "BYOK 写入器"
    participant Route as "模型路由与可用性"
    participant Resolver as "BYOK 解析器"
    participant Upstream as "OpenAI / Anthropic / 自建端点"

    User->>Config: 输入 BYOK 配置
    Config->>Write: updateLocalByokConfig
    Write->>Write: 草稿校验与安全替换
    Write-->>Config: 持久化的 minimax_api 或 custom_provider
    User->>Route: 请求模型解析
    Route->>Resolver: 根据 minimaxModelSource 或 custom_provider:key 派发
    Resolver->>Resolver: 校验 apiKey / baseURL / 模型是否存在
    Resolver->>Upstream: 携带 baseUrl、apiKey、协议头部发起请求
    Upstream-->>Resolver: 返回模型结果
    Resolver-->>User: 可用模型或错误原因
```

**图表来源**
- [local-model-provider-write.ts:1-120](file://packages/config/src/local-model-provider-write.ts#L1-L120)
- [model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [model-resolver.ts:340-469](file://packages/local-runtime/src/runtime/model-resolver.ts#L340-L469)

## 详细组件分析

### BYOK Schema：`minimax_api` 与 `custom_provider` 的必填字段

`config.ts` 中的 `ProviderOptions` 是所有提供者通用的底层选项容器，包含 `apiKey`、`baseURL`、`headers` 及扩展字段。`MinimaxApiConfig` 是面向 MiniMax 专用设置的简化视图，而 `CustomProviderConfig` 在此基础上追加 `kind` 和 `enabled`。

| 字段 | 作用 | 开放协议下的必填性 |
|---|---|---|
| `apiKey` | 上游认证令牌 | `openai-completions`、`openai-responses`、`anthropic-messages` 通常都需要；OAuth 模式可由认证提供方补齐 |
| `baseURL` | 网关地址 | 自定义提供者解析时必须非空；否则在解析阶段报缺少 `base_url` |
| `authMode` | `managed-login`、`api-key` 或 `oauth` | BYOK 一般为 `api-key` |
| `headers` | 自定义请求头 | 由运行时与模型级 `headers` 合并 |
| `modelContextLimits` | 只影响共享官方模型的上下文窗口筛选 | 不适用于第三方自定义模型 |
| `timeout`、`chunkTimeout` | 超时控制 | 通过 `ProviderOptions` 传递到运行时 |

值得注意的是，`httpHeaders` 在实际代码中以 `headers` 的形式出现在通用 Provider 选项里；而 `extraHeaders` 这类名称不在本仓库核心 Schema 中，若需要扩展，应优先复用通用的 `headers` 对象结构，或确认上层调用方是否已将其映射为 `headers`。

#### 三种协议字段对照

| 字段 | openai-completions | openai-responses | anthropic-messages |
|---|---|---|---|
| `options.apiKey` | 必需 | 必需 | 必需（或 OAuth authProvider） |
| `options.baseURL` | 必需 | 必需 | 必需 |
| `api` 字段 | 必须写 `openai-completions` | 必须写 `openai-responses` | 缺省时自动当作该协议 |
| `models[modelId]` | 必须存在 | 必须存在 | 通常来自共享或用户目录 |
| `options.headers` | 支持 | 支持 | 支持 |
| `limit.context`、`limit.output` | 决定上下文与 token 上限 | 同上 | BYOK 回退为 200K 上下文 / 16K token |

BYOK 的上下文与 maxTokens 回退策略值得单独注意：自定义提供者在找不到模型自身限制时会采用 `contextWindow: 200_000` 与 `maxTokens: 16_384`，而不是历史遗留的更小默认值。

### 认证优先级与 BYOK、Token Plan 并存

`model-availability.ts` 中的 `resolveModelCallRoute` 决定了同一个 `minimax` 提供商在不同配置下如何变成不同调用路线：

1. 若 providerId 是 `minimax_api`，直接走 `minimax_api_key`。
2. 若以 `custom_provider:` 开头，走 `custom_provider`。
3. 其余非 `minimax` .provider 走 `configured_provider`。
4. 对 `minimax`，再看 `minimaxModelSource`；为 `minimax_api_key` 时走 `minimax_api_key`。
5. 否则基于 `authMode`：托管登录走 `managed_token_plan`，其余走 `configured_provider`。

这意味着**BYOK 与 Token Plan 可以共存**：Token Plan 负责托管路由，`minimax_api` 或 `custom_provider` 只在使用源限定引用时生效。选择错误时不会静默失效，而是通过模型可用性检查返回不可用信息，其中区分了「默认模型不可用」与「请求指定模型不可用」。

```mermaid
stateDiagram-v2
    [*] --> 选择提供程序
    选择提供程序 --> MinimaxApiKey : "providerId = minimax_api"
    选择提供程序 --> CustomProvider : "custom_provider:*"
    选择提供程序 --> ManagedTokenPlan : "minimax + managed-login"
    选择提供程序 --> ConfiguredProvider : "其他情况"
    MinimaxApiKey --> ManagedTokenPlan : "minimaxModelSource 回落到托管"
    ManagedTokenPlan --> Available : "模型在官方目录中"
    ConfiguredProvider --> Available : "自定义模型键存在"
    CustomProvider --> Available : "enabled=true 且模型存在"
    Available --> [*]
```

**图表来源**
- [model-availability.ts:80-160](file://packages/config/src/model-availability.ts#L80-L160)
- [model-resolver.ts:180-265](file://packages/local-runtime/src/runtime/model-resolver.ts#L180-L265)

### 引用外部凭据：`${env:VAR}` 与加载顺序

`${env:VAR}` 的解析发生在凭据读入时，而不是配置解析的初始阶段。因此以下特征成立：

- 每次访问凭据都会尝试解析。
- 环境变量旋转后无需重新修改配置文件。
- 只有**整串引用**会被展开；部分插值保持原样，因此不要写成 `${PREFIX}${TOKEN}`。
- 严格模式下，若环境变量为空或未定义，会抛出带提供程序名与字段名的错误。
- 探测模式下，缺失环境变量只是「已配置但未解析」，不会阻断查看型操作。

加载顺序建议遵循最小权限原则：先给每个环境准备独立的变量文件，再通过环境变量注入进程。不要把多个来源拼接成一个长串后再放入 `${VAR}`，否则无法被正确识别。

**本节来源**
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)

### 持久化写入：避免手工编辑损坏配置文件

`updateLocalByokConfig` 的设计目标是让图形界面和后端脚本成为唯一的可靠写入者。它的主要防护包括：

| 风险 | 防护措施 |
|---|---|
| 并发写入覆盖 | 锁定配置文件段 |
| 误删现有配置 | 只重建草稿，再按需替换 root |
| 非法密钥字段 | 类型校验与字符串过滤 |
| 默认模型选择与思考参数不一致 | 写 `defaultModel` 时清理旧的 thinking 和 context window 条目 |
| 旧版 BYOK 残留 | 只在受管运行时执行谨慎迁移，并保留备份 |

如果需要新增 BYOK 所需字段，应在 `LocalByokConfigDraft` 与草稿构建阶段一并加入校验，而不是让任意对象直接写入配置文件。

**本节来源**
- [local-model-provider-write.ts:1-200](file://packages/config/src/local-model-provider-write.ts#L1-L200)

### 环境变量注入与环境隔离

`env-builder.ts` 本身不做业务实现，而是把共享的环境构建能力重导出，使配置包与子进程沙箱都能使用同一份运行时边界键列表。这种设计的价值在于：

1. 受管环境变量清单集中在单一下层包中。
2. 父进程与子进程对哪些键应当透出有统一认知。
3. 避免配置包与 Agent Core 之间出现循环依赖。

常用能力包括构建子进程环境、剥离托管运行时键、从现有环境找出历史键，以及对代理授权相关键进行集中管理。

```mermaid
graph LR
    EnvBuilder["env-builder.ts"]
    SharedRuntime["shared runtime-boundary-env"]
    ConfigPackage["@mavis/config"]
    AgentCore["@mavis/agent-core"]

    EnvBuilder --> SharedRuntime
    ConfigPackage --> EnvBuilder
    AgentCore --> SharedRuntime
```

**图表来源**
- [env-builder.ts:1-24](file://packages/config/src/env-builder.ts#L1-L24)

## 依赖关系分析

BYOK 的配置不是孤立模块，它与可用性判定、运行时路由、凭据解析形成闭环。

```mermaid
graph TB
    ConfigTs["config.ts"]
    ByokConfigTs["byok-config.ts"]
    ProviderAuthMode["provider-auth-mode.ts"]
    CredentialRef["credential-reference.ts"]
    LocalWriter["local-model-provider-write.ts"]
    ModelAvailability["model-availability.ts"]
    ResolverByOk["model-resolver-byok.ts"]
    Resolver["model-resolver.ts"]
    EnvBuilder["env-builder.ts"]

    ConfigTs --> ByokConfigTs
    ConfigTs --> ModelAvailability
    ByokConfigTs --> ModelAvailability
    ProviderAuthMode --> ModelAvailability
    CredentialRef --> ConfigTs
    LocalWriter --> ConfigTs
    ModelAvailability --> Resolver
    Resolver --> ResolverByOk
    ResolverByOk --> ModelAvailability
    EnvBuilder --> Resolver
```

**图表来源**
- [config.ts:1033-1340](file://packages/config/src/config.ts#L1033-L1340)
- [byok-config.ts:201-320](file://packages/config/src/byok-config.ts#L201-L320)
- [model-availability.ts:1-200](file://packages/config/src/model-availability.ts#L1-L200)
- [model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [model-resolver.ts:340-469](file://packages/local-runtime/src/runtime/model-resolver.ts#L340-L469)

### 关键耦合点

1. **`model-availability.ts` 是唯一决策者**：模型是否可用于某条路由、哪个路由会被选中，都应该通过它取得一致答案。
2. **BYOK 不能绕过可用性检查**：即使 `apiKey` 与 `baseUrl` 正确，只要模型不存在，路由也会返回不可用。
3. **凭据解析与请求发送分离**：配置层只做引用识别，真正泄露风险高的步骤发生在请求层。
4. **写入与读取严格分层**：读取路径可以安全地叠加托管预设，但不会改写用户拥有的 BYOK 分支。

## 性能与稳定性考虑

BYOK 配置对性能的影响主要集中在三方面。

第一是配置解析。BYOK 字段数量少，且只在启用 BYOK 或显示设置页时参与，不应成为主热路径瓶颈。真正的性能重点应放在网络层。

第二是凭据解析。`credential-reference.ts` 每次解析都可能读环境变量；不过这通常是轻量进程内存访问。为避免重复开销，建议在应用启动阶段完成关键凭证的一次性解析，并将结果传递给下游组件。

第三是默认限制回退。自定义提供者若未填写 `limit.context` 与 `limit.output`，会使用 200K 上下文与 16K token。如果后端实际能力较小，这会浪费请求配额。最佳做法是在 `models[<modelId>]` 中显式声明限制，而不是依赖回退值。

### 推荐实践

- 尽量让 `options.headers` 和 `models[modelId].headers` 保持一致，避免逐请求重新计算。
- 对高延迟网关增加 `timeout` 与重试预算，而不是无限等待。
- 不要在超大 YAML 中手写大量 BYOK 字段；能通过 UI 或 API 写入就用写入通道。
- 使用 `${env:VAR}` 而不是明文，既能支持密钥轮换，也让 diff 更安全。
- 变更 `defaultModel` 后确认对应的 `defaultModelContextWindow`、`defaultModelThinking` 已被清理。

## 故障排查指南

### 常见问题速查

| 症状 | 优先检查 | 相关文件 |
|---|---|---|
| 报 `base_url not configured` | `custom_provider.*.options.baseURL` 是否为空 | [model-resolver-byok.ts:120-155](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L120-L155) |
| 报 `api_key not configured` | 是否既无 `apiKey` 又无 OAuth `authProvider` | [model-resolver-byok.ts:112-122](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L112-L122) |
| 模型始终不可用 | 模型键是否真实存在于 `models` 中 | [model-resolver-byok.ts:108-140](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L108-L140) |
| 协议不是预期的 | 是否写错了 `api` 字段 | [model-resolver-byok.ts:135-155](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L135-L155) |
| `${ENV_VAR}` 没有生效 | 是否写成部分插值，或环境变量未设置 | [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93) |
| `minimax_api` 不生效 | 是否被其他路由选择覆盖 | [model-availability.ts:80-130](file://packages/config/src/model-availability.ts#L80-L130) |

### 自定义 Header 透传

自定义 Header 来自两个可能的层级：

1. 提供者级别的 `options.headers`。
2. 模型级别的 `models[<modelId>].headers`。

两者由 `mergeProviderHeaders` 合并，随后放入由 BYOK 解析产生的 `configHeaders`。这意味着：

- Header 命名应保持服务端契约大小写，例如 `Authorization`、`X-Custom-Header`。
- Authorization 这类敏感头要放在环境变量中，避免写进 YAML。
- 如果中间件网关要求额外鉴权头，应放在 `X-Custom-*` 等非标准头族中，以减少与上游 SDK 默认头的冲突。
- 调试时可打印有效头部集合，但绝不能打印完整 Authorization 值。

### 中继地址代理下的网络异常排查

当 `baseURL` 指向内部代理或反向代理时，常见异常可分为五类：

1. **DNS 或连接失败**：多为代理不可达、证书不被信任或内网路由错误。先在目标环境中用相同 `baseURL` 和 `apiKey` 做最简 HTTP 测试。
2. **超时**：先判断是 DNS、TCP、TLS、还是应用层超时。可在客户端侧加外层诊断计时，并与代理超时对齐。
3. **401 / 403**：检查上游是否期望不同的鉴权格式，例如 Bearer Token、API Key Query 或自定义 Head。此时应检查 `Authorization` 是否正确到达代理后端，而非只看客户端日志。
4. **429 / 4xx 业务错误**：通常是网关限流、账户余额不足或模型不在网关模型表中。
5. **5xx 网关错误**：可能是上游响应过大、代理内存耗尽或后端连接池耗尽。

排障流程如下：

```mermaid
flowchart TD
    StartError["收到网络或协议异常"] --> NetworkLayer{"DNS / TCP / TLS 是否失败 ?"}
    NetworkLayer -->|"是"| ProxyCheck["检查代理可达性与证书链"]
    NetworkLayer -->|"否"| TimeoutCheck{"是否触发超时 ?"}
    TimeoutCheck -->|"是"| TimeoutTune["调整超时并重测最长一步耗时"]
    TimeoutCheck -->|"否"| AuthCheck{"是 401 或 403 ?"}
    AuthCheck -->|"是"| HeaderTrace["核对 Authorization 与实际网关要求"]
    AuthCheck -->|"否"| BusinessCheck{"429 或业务码 ?"}
    BusinessCheck -->|"是"| QuotaCheck["核对配额、模型可用性与频率限制"]
    BusinessCheck -->|"否"| ServerError{"是 5xx ?"}
    ServerError -->|"是"| UpstreamDiagnostics["在上游网关查看请求体与队列"]
    ServerError -->|"否"| ProtocolCheck{"协议与 baseUrl 是否匹配 ?"}
    ProtocolCheck -->|"否"| FixApi["修正 api 字段与 baseUrl"]
    ProtocolCheck -->|"是"| ReconstructRequest["重建最小复现请求"]
```

### BYOK 与 Token Plan 的选择冲突

如果设置了 `minimaxModelSource: 'minimax_api_key'`，`minimax` 路由会走用户 API Key；如果改为托管登录，则会回到 Token Plan 路由。切换前请确认：

1. `minimaxModelSource` 是否被上层逻辑再次覆盖。
2. `custom_provider` 是否仍然能列出对应模型。
3. 默认模型在新路由下是否仍然可用。
4. 迁移标记和备份是否在受控范围内。

**本节来源**
- [credential-reference.ts:1-93](file://packages/config/src/credential-reference.ts#L1-L93)
- [local-model-provider-write.ts:1-200](file://packages/config/src/local-model-provider-write.ts#L1-L200)
- [model-resolver-byok.ts:1-165](file://packages/local-runtime/src/runtime/model-resolver-byok.ts#L1-L165)
- [model-resolver.ts:340-469](file://packages/local-runtime/src/runtime/model-resolver.ts#L340-L469)
- [provider-auth-mode.ts:1-105](file://packages/config/src/provider-auth-mode.ts#L1-L105)

## 结论

BYOK 的三条协议并不共享同一套必填字段，也不共享同一套默认行为：

- `openai-completions` 与 `openai-responses` 都需要可靠的 `baseUrl` 与密钥，并且必须通过 `custom_provider` 的 `api` 字段显式声明协议。
- `anthropic-messages` 既可以用于 MiniMax 官方 API Key 路由，也可以作为自定义提供者的默认协议。
- 真正决定行为的是三层协作：配置 Schema 定义字段，可用性模块决定路由，BYOK 解析器决定凭据、URL 规范化和协议族。

对初学者来说，成功的最低配置只需三项：正确的协议、可用的 `baseUrl`、有效的 `apiKey`，再加上一个确实存在的模型键。对高级用户来说，真正有价值的工作是把环境变量引用写稳定，把 Header 透传到网关，把超时与重试与上游代理对齐，并用受保护的写入通道替代手工编辑。这样既能避免 YAML 语法损坏，也能让 BYOK 配置在团队协作中保持可追溯、可回滚和安全。