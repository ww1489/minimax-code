# 上下文与协议：context-manager、conversation-contract、mcp、skills

<cite>
**本文引用的文件**
- [index.ts](file://packages/agent-modules/context-manager/src/index.ts)
- [manager.ts](file://packages/agent-modules/context-manager/src/manager.ts)
- [settings.ts](file://packages/agent-modules/context-manager/src/settings.ts)
- [types.ts](file://packages/agent-modules/context-manager/src/types.ts)
- [context-usage-estimator.ts](file://packages/agent-modules/context-manager/src/context-usage-estimator.ts)
- [token-estimator.ts](file://packages/agent-modules/context-manager/src/token-estimator.ts)
- [count-tokens-body.ts](file://packages/agent-modules/context-manager/src/count-tokens-body.ts)
- [replay-token-counting.ts](file://packages/agent-modules/context-manager/src/replay-token-counting.ts)
- [output-limit.ts](file://packages/agent-modules/context-manager/src/output-limit.ts)
- [provider-budget.ts](file://packages/agent-modules/context-manager/src/provider-budget.ts)
- [image-decode-gate.ts](file://packages/agent-modules/context-manager/src/image-decode-gate.ts)
- [request-media.ts](file://packages/agent-modules/context-manager/src/request-media.ts)
- [skill-catalog.ts](file://packages/agent-modules/context-manager/src/skill-catalog.ts)
- [visual-token-pricing.ts](file://packages/agent-modules/context-manager/src/visual-token-pricing.ts)
- [process-local.ts](file://packages/agent-modules/conversation-contract/src/process-local.ts)
- [index.ts](file://packages/agent-modules/mcp/src/index.ts)
- [oauth.ts](file://packages/agent-modules/mcp/src/oauth.ts)
- [auth.ts](file://packages/agent-modules/mcp/src/runtime/auth.ts)
- [connection-pool.ts](file://packages/agent-modules/mcp/src/runtime/connection-pool.ts)
- [name-registry.ts](file://packages/agent-modules/mcp/src/runtime/name-registry.ts)
- [tool-name.ts](file://packages/agent-modules/mcp/src/runtime/tool-name.ts)
- [call-error.ts](file://packages/agent-modules/mcp/src/runtime/call-error.ts)
- [types.ts](file://packages/agent-modules/mcp/src/runtime/types.ts)
- [factory.ts](file://packages/agent-modules/mcp/src/runtime/transport/factory.ts)
- [http.ts](file://packages/agent-modules/mcp/src/runtime/transport/http.ts)
- [stdio.ts](file://packages/agent-modules/mcp/src/runtime/transport/stdio.ts)
- [authorized-fetch.ts](file://packages/agent-modules/mcp/src/runtime/transport/authorized-fetch.ts)
- [registry.ts](file://packages/agent-modules/skills/src/registry.ts)
- [directory-watcher.ts](file://packages/agent-modules/skills/src/directory-watcher.ts)
- [types.ts](file://packages/agent-modules/skills/src/types.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：最小示例与配置指引](#附录最小示例与配置指引)

## 引言

本文聚焦四个协同工作的模块：

- **Context Manager**：在模型调用前评估上下文窗口使用量，决定是否压缩历史；通过视觉 token 定价、工具声明计数、图像解码门控和输出限制恢复，让“估算结果”与“真实请求”保持一致。
- **Conversation Contract**：作为本地进程契约边界的窄接口，只暴露无网络身份的信号化会话流结果类型，避免把 HTTP、凭证或网络层泄漏到消费方。
- **MCP Runtime**：负责按 `stdio`、HTTP 或 SSE 启动远程 MCP 服务，维护连接池、工具名注册、错误归一化和 OAuth 授权失败路由。
- **Skills**：提供技能的发现、缓存、目录监听与热更新，并通过稳定的名称映射暴露给上层工具系统。

这些模块共享同一目标：**防止上下文溢出和无限重试**。它们不是独立的计算器，而是围绕一次 LLM 调用的输入预算、可视化内容成本、技能说明预算、工具声明体积、输出截断以及图像内存占用做协同决策。

## 项目结构

四个模块都位于 `packages/agent-modules` 下，各自导出稳定入口。

| 模块 | 职责边界 | 关键入口 |
|---|---|---|
| `@mavis/context-manager` | 上下文压缩触发、token 估算、媒体与输出门控 | [src/index.ts](file://packages/agent-modules/context-manager/src/index.ts) |
| `conversation-contract` | 本地进程内会话帧契约 | [src/process-local.ts](file://packages/agent-modules/conversation-contract/src/process-local.ts) |
| `@mcp-runtime` | MCP 服务器连接、工具调用与授权 | [src/runtime/types.ts](file://packages/agent-modules/mcp/src/runtime/types.ts)、[src/runtime/connection-pool.ts](file://packages/agent-modules/mcp/src/runtime/connection-pool.ts) |
| `@mavs/skills` | 技能清单发现、描述渲染与文件系统监听 | [src/registry.ts](file://packages/agent-modules/skills/src/registry.ts)、[src/directory-watcher.ts](file://packages/agent-modules/skills/src/directory-watcher.ts) |

```mermaid
graph TB
    ContextManager["@mavis/context-manager<br/>manager.ts"]
    ConversationContract["conversation-contract<br/>process-local.ts"]
    McpRuntime["mcp runtime<br/>connection-pool.ts"]
    SkillsRegistry["skills<br/>registry.ts"]

    ContextManager --> TokenEstimator["token-estimator.ts"]
    ContextManager --> VisualPricing["visual-token-pricing.ts"]
    ContextManager --> CountTokensBody["count-tokens-body.ts"]
    ContextManager --> Settings["settings.ts"]
    ContextManager --> ProviderBudget["provider-budget.ts"]
    ContextManager --> ImageGate["image-decode-gate.ts"]
    ContextManager --> RequestMedia["request-media.ts"]
    ContextManager --> SkillCatalog["skill-catalog.ts"]

    RequestMedia --> ImageGate
    SkillCatalog --> TokenEstimator

    SkillsRegistry --> DirectoryWatcher["directory-watcher.ts"]
    SkillsRegistry --> SkillsTypes["types.ts"]

    ContextManager --> SkillCatalog
    McpRuntime --> TransportFactory["transport/factory.ts"]
    TransportFactory --> HttpTransport["transport/http.ts"]
    TransportFactory --> StdioTransport["transport/stdio.ts"]
    HttpTransport --> AuthorizedFetch["transport/authorized-fetch.ts"]

    McpRuntime --> McpAuth["runtime/auth.ts"]
    McpRuntime --> NameRegistry["runtime/name-registry.ts"]
    McpRuntime --> ToolName["runtime/tool-name.ts"]
    McpRuntime --> CallError["runtime/call-error.ts"]
```

**图示来源**
- [manager.ts:1-60](file://packages/agent-modules/context-manager/src/manager.ts#L1-L60)
- [settings.ts:1-37](file://packages/agent-modules/context-manager/src/settings.ts#L1-L37)
- [context-usage-estimator.ts:1-45](file://packages/agent-modules/context-manager/src/context-usage-estimator.ts#L1-L45)
- [factory.ts:1-32](file://packages/agent-modules/mcp/src/runtime/transport/factory.ts#L1-L32)
- [registry.ts](file://packages/agent-modules/skills/src/registry.ts)

**本节来源**
- [index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)
- [types.ts:1-60](file://packages/agent-modules/mcp/src/runtime/types.ts#L1-L60)

## 核心组件

### Context Manager 的职责

`manager.ts` 中的 `ContextManager` 是上下文生命周期钩子。它不直接实现每种 token 算法，而是以以下协作方式完成一次压缩检查：

1. 使用 `settings.ts` 的默认值和注入值合并出 `ContextManagerSettings`。
2. 通过 `createDefaultContextTokenEstimator()` 获取可替换的 `TokenEstimator`。
3. 通过 `evaluateTrigger` 判断是否应当压缩。
4. 选择 `ContextCompactionPlan`，生成摘要并替换消息前缀。
5. 通过 observer 报告压缩前置、跳过、提交和失败事件。

`manager.ts` 明确区分两类路径：云端与旧版模型继续按 `computeCompactionTriggerAt` 的既有逻辑工作；local-runtime-v2 的动态 Provider 输入上限由 `provider-budget.ts` 单独提供。这样，`settings.ts` 负责通用阈值，`provider-budget.ts` 负责 Provider 级别的稳健上限。

**本节来源**
- [manager.ts:40-120](file://packages/agent-modules/context-manager/src/manager.ts#L40-L120)
- [manager.ts:120-200](file://packages/agent-modules/context-manager/src/manager.ts#L120-L200)
- [types.ts:20-40](file://packages/agent-modules/context-manager/src/types.ts#L20-L40)

### Conversation Contract 的职责

`process-local.ts` 非常短，但语义很清晰。它对外只暴露：

- `ProcessLocalContext`：只有可选的 `AbortSignal`，不接受网络身份或 HTTP Header。
- `ProcessLocalStreamResult<Frame, Failure>`：本地消费的同步或异步会话帧结果，成功时带流，失败时带状态码和体。

这个类型的价值在于契约边界：调用方不能误以为它是 HTTP 调用、认证流程或网络重试对象。任何需要跨进程或网络的细节必须由更外层封装，而不是从会话结果中冒出来。

```mermaid
flowchart LR
    Caller["外部调用者"]
    Boundary["conversation-contract<br/>process-local.ts"]
    LocalConsumer["本地进程会话消费者"]

    Caller --> Boundary
    Boundary -->|ok: true| LocalConsumer
    Boundary -->|ok: false| LocalConsumer
```

**图示来源**
- [process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)

### MCP Runtime 的运行时类型

`types.ts` 是所有 MCP 运行时代码的基础契约，包括三类传输配置：

| 配置类型 | 字段要点 | 用途 |
|---|---|---|
| `StdioTransportConfig` | `command`、`args`、`env`、`cwd` | 启动本地子进程 |
| `HttpTransportConfig` | `url`、`headers`、`protectHeadersOnRedirect` | HTTP MCP 工具调用 |
| `SseTransportConfig` | `url`、`headers`、`protectHeadersOnRedirect` | Server-Sent Events MCP 订阅 |

`ResolvedMcpServer` 把 name、transport、enabled、timeout 等解析结果交给连接池。`McpConnectionTokenOverrides` 允许按连接 key、环境变量、Header 或 OAuth authorizer 覆写启动期行为。

**本节来源**
- [types.ts:10-95](file://packages/agent-modules/mcp/src/runtime/types.ts#L10-L95)
- [types.ts:95-189](file://packages/agent-modules/mcp/src/runtime/types.ts#L95-L189)

### Skills 模块的数据模型

`types.ts` 定义了技能描述的核心数据结构。`DirectoryWatcher` 负责文件系统的增量变更观察，`registry.ts` 负责实际的任务分发。这种拆分使文件监听不会直接进入技能资源查询路径。

**本节来源**
- [types.ts](file://packages/agent-modules/skills/src/types.ts)

## 架构总览

下面的图展示 Context Manager 如何在一次 LLM 调用前后组合估算、门控与补偿策略。

```mermaid
sequenceDiagram
    participant Hook as "LLM 调用钩子"
    participant Manager as "ContextManager<br/>manager.ts"
    participant Budget as "provider-budget.ts"
    participant Settings as "settings.ts"
    participant Counter as "remote token counter"
    participant Estimator as "token-estimator.ts"
    participant Visual as "visual-token-pricing.ts"
    participant Catalog as "skill-catalog.ts"
    participant Media as "request-media.ts"
    participant Gate as "image-decode-gate.ts"
    participant Provider as "Provider / Model"

    Hook->>Manager: "beforeLlmCall(input)"
    Manager->>Settings: "computeCompactionTriggerAt()"
    Manager->>Budget: "resolveDynamicMaxTokens()"
    Manager->>Counter: "countContextTokens(messages, tools, systemPrompt)"
    Counter-->>Manager: "tokens + source"
    Manager->>Visual: "messagesContainImageData() / countMessagesWithVisualPricing()"
    Manager->>Catalog: "measureSkillCatalogDescriptionTokens()"
    Manager->>Estimator: "estimateContextTokens(messages)"
    Manager->>Media: "selectRequestImages()"
    Media->>Gate: "acquireImageDecode(bytes)"
    Gate-->>Media: "lease or deferral"
    Media-->>Manager: "bounded messages"
    Manager-->>Hook: "continue / skip / replaceMessages"
```

**图示来源**
- [manager.ts:100-200](file://packages/agent-modules/context-manager/src/manager.ts#L100-L200)
- [settings.ts:20-37](file://packages/agent-modules/context-manager/src/settings.ts#L20-L37)
- [provider-budget.ts:10-35](file://packages/agent-modules/context-manager/src/provider-budget.ts#L10-L35)
- [count-tokens-body.ts:1-40](file://packages/agent-modules/context-manager/src/count-tokens-body.ts#L1-L40)
- [visual-token-pricing.ts:40-90](file://packages/agent-modules/context-manager/src/visual-token-pricing.ts#L40-L90)
- [request-media.ts:60-110](file://packages/agent-modules/context-manager/src/request-media.ts#L60-L110)
- [image-decode-gate.ts:130-190](file://packages/agent-modules/context-manager/src/image-decode-gate.ts#L130-L190)

## 详细组件分析

### Context Manager：管理器的协调链路

`manager.ts` 对外暴露 `checkpoint`，内部通过 `ContextManagerLock.withSessionLock` 确保同一会话顺序执行压缩检查。这避免了多轮并发检查对同一历史产生重复摘要或不一致的重编号。

```mermaid
flowchart TD
    Entry(["checkpoint(input)"]) --> Lock("session 级锁")
    Lock --> Evaluate["evaluateTrigger()<br/>settings + tokenCounter"]
    Evaluate --> ShouldCompact{"shouldCompact ?"}
    ShouldCompact -->|"否"| Skip["skip(input, reason)"]
    ShouldCompact -->|"是"| Plan["selectPlan(messages, tokens, triggerAt)"]
    Plan --> SafePlan{"有安全切点 ?"}
    SafePlan -->|"否"| Skip
    SafePlan -->|"是"| Summary["generateSummary()"]
    Summary --> ValidSummary{"摘要非空 ?"}
    ValidSummary -->|"否"| Skip
    ValidSummary -->|"是"| Replace["replaceMessages(summary + keptMessages)"]
    Skip --> End(["返回 skip 决策"])
    Replace --> End2(["返回 replaceMessages 决策"])
```

**图示来源**
- [manager.ts:55-130](file://packages/agent-modules/context-manager/src/manager.ts#L55-L130)

#### manager.ts 与其他模块的关系

| 依赖 | 作用 |
|---|---|
| `settings.ts` | 决定默认开关、保留 token、回退 contextWindow、安全边距 |
| `provider-budget.ts` | 计算 Provider 输入上限和自动压缩触发点 |
| `count-tokens-body.ts` | 构造远端 `count_tokens` 请求体 |
| `token-estimator.ts` | 将消息序列转为 token 估计 |
| `visual-token-pricing.ts` | 用像素维度估算图片和视频成本 |
| `skill-catalog.ts` | 计算技能描述占用的上下文预算 |
| `request-media.ts` | 按模型和图片预算裁剪待发送图片 |
| `image-decode-gate.ts` | 控制进程级图像解码并发与内存预算 |
| `output-limit.ts` | 处理输出提前截断时的自动重试恢复 |

**本节来源**
- [manager.ts:40-200](file://packages/agent-modules/context-manager/src/manager.ts#L40-L200)
- [index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)

#### settings.ts：压缩阈值与安全预留

`DEFAULT_CONTEXT_MANAGER_SETTINGS` 提供了启停开关、`reserveTokens`、`keepRecentTokens`、`minMessagesToCompact`、`contextWindowFallback`、`safetyMarginTokens` 和 `strategyVersion`。

`computeCompactionTriggerAt` 实现了两条重要规则：

- MiniMax-M3 在 512K 或 1M 上下文模式下使用产品固定的 90% 行。
- 其他模型取 `contextWindow - max(reserveTokens, perTurnMaxTokens + safetyMarginTokens)`。

这意味着当单轮输出预算变大时，触发点会左移，而不是继续使用固定偏移。

**本节来源**
- [settings.ts:1-37](file://packages/agent-modules/context-manager/src/settings.ts#L1-L37)

#### provider-budget.ts：Provider 输入上限与自动触发

`provider-budget.ts` 承担的是比 `settings.ts` 更保守的输入上限策略：

- `resolveDynamicMaxTokens` 把动态输出的下限限制为 `configuredMaxTokens` 与 `reserveTokens` 的小者，并用剩余空间约束最大输出。
- `resolveCompactionTokenBudget` 同时给出 `providerInputLimit` 和 `automaticTriggerAt`。前者是硬的上限，后者是可与用户 `compactionTriggerAt` 合并的自动触发点。
- 用户设置只能向下收窄自动触发，无效值会被忽略。
- `resolveSegmentCompactionBudget` 为分段重建分配 summary、recentTurns、userWords、ledger、spaces、status 六部分的百分比份额。

**本节来源**
- [provider-budget.ts:1-161](file://packages/agent-modules/context-manager/src/provider-budget.ts#L1-L161)

#### token-estimator.ts：BPE 估算与长序列稳定性

该模块注释解释了它存在的根本原因：`Math.ceil(chars / 4)` 对中日韩文本存在 4 至 8 倍的严重低估，导致压缩触发过晚，进而触发 Provider 输入超限拒绝。

默认实现的关键设计：

| 特性 | 设计目的 |
|---|---|
| 使用 gpt-tokenizer 的 o200k_base | 提供更接近 BPE 的分词边界 |
| 按 Unicode 字符类别拆分字母、数字、空格、符号 | 避免单个超长预处理单元带来二次时间复杂度 |
| 限制精确分词的最大字符长度 | 控制单次 tokenizer 调用长度 |
| 每个消息附加 4 token 的结构性开销 | 模拟角色包装与分隔符 |
| 保留 pi-agent-core 的 ground-truth 模式 | 使用最后一次有 usage 的 assistant 消息，把误差限制在后缀窗 |

`TokenEstimator` 接口被设计为可插拔，以便未来可用远端 `count_tokens` 实现替换。

**本节来源**
- [token-estimator.ts:1-120](file://packages/agent-modules/context-manager/src/token-estimator.ts#L1-L120)
- [token-estimator.ts:120-200](file://packages/agent-modules/context-manager/src/token-estimator.ts#L120-L200)

#### count-tokens-body.ts：向远端计数器发送兼容体

模块目标是构造一个总是能通过 Messages 兼容校验的请求体，而不是真正还原完整的 tool_use / tool_result 配对。配对容易因 message id 不一致而失败，因此这里采取降级策略：

- 普通 text 保持原文。
- image 替换为 `[image]`。
- thinking 直接内联。
- tool_call 转为 `name(json)`。
- tool_result 转为带标签文本。
- 相邻同名消息合并。
- 若首条是 assistant，则插入合成 user 占位。

同时，`tools` 必须原样传入，因为 MCP 重型会话的工具声明可达数万 token；遗漏会导致系统性偏低计数。

**本节来源**
- [count-tokens-body.ts:1-60](file://packages/agent-modules/context-manager/src/count-tokens-body.ts#L1-L60)
- [count-tokens-body.ts:60-200](file://packages/agent-modules/context-manager/src/count-tokens-body.ts#L60-L200)

#### replay-token-counting.ts：回放投影而非实际计费

`countProjectedReplayMessages` 明确说明它估算“调用方模型投影之后”的回放文本，不包含加密签名、ID 或不透明 reasoning 的实际字节。对于 OpenAI Completions、OpenAI Responses、Azure OpenAI Responses，它分别走对应转换器；无法转换时回退到本地助手消息估算。

这一函数用于回放场景，不参与实际 Provider 计费，也避免因不透明推理块而阻塞发送。

**本节来源**
- [replay-token-counting.ts:1-121](file://packages/agent-modules/context-manager/src/replay-token-counting.ts#L1-L121)

#### visual-token-pricing.ts：按像素维度的视觉 token 定价

视觉 token 的成本取决于 resized 后的像素尺寸，而不是 base64 文件大小。模块中的常量体现了一条明确的保守方向：低估会造成上下文溢出重试循环，而高估只会更早触发压缩。

| 常量 | 含义 |
|---|---|
| `MAX_IMAGE_EDGE` | 模拟 Provider 缩放后的最大单边长度 |
| `MAX_IMAGE_TOKENS` | 对应上限视觉 token |
| `IMAGE_PATCH_SIZE` | 28px patch 计数粒度 |
| `HEADER_SNIFF_BASE64_CHARS` | 仅读取 base64 前缀嗅探宽高，不解码完整图片 |
| `FALLBACK_IMAGE_TOKENS` | 缺失或未解析尺寸时的保守回退 |

`countMessagesWithVisualPricing` 是当前唯一集中处理视觉定价的地方。它先用通用的 `estimateMessages` 计算基础 token，再把每张图片的视觉 stand-in 替换为按维度计算的数值。

**本节来源**
- [visual-token-pricing.ts:1-80](file://packages/agent-modules/context-manager/src/visual-token-pricing.ts#L1-L80)
- [visual-token-pricing.ts:80-150](file://packages/agent-modules/context-manager/src/visual-token-pricing.ts#L80-L150)
- [visual-token-pricing.ts:150-200](file://packages/agent-modules/context-manager/src/visual-token-pricing.ts#L150-L200)

#### output-limit.ts：输出长度过早截断的恢复决策

`decideOutputLimitRecovery` 根据上一次响应是否没有任何可见正文来判断是否属于“推理阶段就被输出上限截断”。它会回溯当前响应前面的 recovery prompt 数量，并在达到重试上限后返回 exhausted。

两种提示模板分别是：

- 没有可见回复，仍在推理：要求更简短推理并尽快进入答案或下一个工具调用。
- 工具调用尚未完成：提示拆分大型工具调用。

这是一种无需额外进程的转录驱动重试：只要中间出现正常完成的消息或其他消息，计数器就会重置。

**本节来源**
- [output-limit.ts:1-113](file://packages/agent-modules/context-manager/src/output-limit.ts#L1-L113)

#### image-decode-gate.ts：进程级图像解码门控

这是一个进程级全局 gate。每个图片进入对话时会先全尺寸解码，再缩放到目标大小。大照片的全尺寸解码会显著消耗内存，因此该模块提供：

| 配置项 | 含义 |
|---|---|
| `maxSourceBytes` | 单张图片原始字节上限 |
| `maxPixels` | 单张图片像素上限 |
| `maxConcurrent` | 并发解码数 |
| `memoryBudgetBytes` | 飞行中解码的预估内存上限 |
| `queueTimeoutMs` | 等待队列超时后再 defer |
| `maxImagesPerInput` | 一次用户输入中为内联媒体解码的图片数 |
| `underMemoryPressure` | 探测进程是否处于内存压力 |

`acquireImageDecode` 会在三种情况下 defer：

- `image_too_large_to_decode`：超出源字节、像素或内存权重。
- `memory_pressure`：检测到压力且图片大于约 4MP。
- `image_decode_busy`：超过 `queueTimeoutMs` 仍未获得许可。

解码完成后必须调用 `release`，否则会占用活跃计数和内存统计。

**本节来源**
- [image-decode-gate.ts:1-75](file://packages/agent-modules/context-manager/src/image-decode-gate.ts#L1-L75)
- [image-decode-gate.ts:120-200](file://packages/agent-modules/context-manager/src/image-decode-gate.ts#L120-L200)

#### request-media.ts：请求媒体与历史占位

`request-media.ts` 负责三件事：

1. 从模型能力与宿主请求体预算推导 `maxImages` 与 `maxImageBytes`。
2. `selectRequestImages` 按历史顺序保留图片，超过预算后退回到 half budget。
3. `boundRequestMedia` 生成一份不影响 canonical history 的请求副本，并把被丢弃的图片换成 `[Earlier image omitted ...]`。

此外，模块暴露了 `isRequestMediaRejection`，用来识别可以通过压缩历史修复的上下文溢出、图片限制或请求过大错误。

**本节来源**
- [request-media.ts:1-110](file://packages/agent-modules/context-manager/src/request-media.ts#L1-L110)
- [request-media.ts:110-200](file://packages/agent-modules/context-manager/src/request-media.ts#L110-L200)

#### skill-catalog.ts：技能说明预算与确定性渲染

`skill-catalog.ts` 的目标是让可用技能说明尽量符合上下文窗口，并保持确定性的渲染顺序。

| 概念 | 行为 |
|---|---|
| 预算 B | min(2% 上下文窗口, 5000 token)，只约束说明 |
| 受保护技能 | 始终列出完整说明 |
| 非受保护技能 | 说明先归一化为整段，再限制最长 1024 code point |
| 内置 tier | 官方 Office 插件名称与 builtin 共享保留优先级 |
| 使用频率 | decayed usage score、新技能保护、builtin tier、名称顺序 |
| 确定性 | 相同输入始终输出相同字节 |

`renderLocalSkillsCatalogResult` 可能把部分技能的说明降为 name-only，并在结果中返回被删去的名称集合、description cap truncation 标记和估算 token 数。

**本节来源**
- [skill-catalog.ts:1-120](file://packages/agent-modules/context-manager/src/skill-catalog.ts#L1-L120)
- [skill-catalog.ts:120-200](file://packages/agent-modules/context-manager/src/skill-catalog.ts#L120-L200)

### Conversation Contract：本地进程契约

`process-local.ts` 的契约很小，但它的约束是协议级的：

- `ProcessLocalContext` 只接受 `AbortSignal`，意味着取消是调用方控制权。
- `ProcessLocalStreamResult` 只描述成功迭代或带状态的失败，不提供 fetch、认证、代理、重定向等网络实现细节。
- 消费者应显式结束迭代器，避免惰性流长期持资源。

由于没有 HTTP 头或身份字段，这个类型适合成为进程间或框架层之间的稳定边界。真正的会话持久化、转码、认证或异常上报应在外层完成。

**本节来源**
- [process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)

### MCP Runtime：权限、连接池、工具名与错误

#### auth.ts：凭据与挑战类型

`auth.ts` 不持有存储或产物状态，它只做三件事：

1. 定义 `McpAuthRequiredReason`：`auth_required`、`insufficient_scope`、`reauth_required`。
2. 定义 `McpAuthChallenge`，其中不含访问令牌。
3. 定义 `findMcpAuthRequiredError`，按错误链中的 `name` 匹配，从而容忍跨实例的双安装情况。

`McpRequestAuthorizer.authorize` 可以返回 undefined；此时 authorized fetch 会把失败解释为 `auth_required`，而不是静默丢失请求。

**本节来源**
- [auth.ts:1-73](file://packages/agent-modules/mcp/src/runtime/auth.ts#L1-L73)

#### connection-pool.ts：连接复用、并发信号量与空闲清理

连接池承担以下责任：

- 每个 server 最多一个持久连接。
- 首次调用时惰性建立。
- 闲置后按 idle timeout 清理。
- 每个 server 的信号量把并发 `tools/call` 限制到 `maxConcurrency`。
- stdio stderr 行统一输出成日志。
- 未刷新缓冲区达到 64KiB 安全阀时强制刷新，避免 runaway child 让内存无界增长。

连接键允许携带 `connectionKey`，使同一个逻辑 server 在不同 env、header 或 serverOverride 下得到独立缓存。

**连接泄漏风险及缓解**

| 风险 | 缓解机制 |
|---|---|
| 未 release 的解码租约会保持 active 计数 | 每次 `acquireImageDecode` 返回的 lease 必须在解码完成后释放 |
| 连接建立后被 disconnect | 使用 generation counter 让旧 `doConnect` 不再写入陈旧连接 |
| Abort 期间仍占用信号量槽 | 信号量的 acquire waiter 会在 abort 时拆队并 reject，避免泄露 running 槽 |
| Idle timeout 未到前退出 | 由调用方显式关闭 `McpConnectionPool` |
| 未注册的 `StderrLineObserver` 抛错 | 观察者异常被捕获并记录 warn，不让其卡住 drain 循环 |

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting : "ensureConnection"
    Connecting --> Connected : "连接成功"
    Connecting --> Error : "启动失败"
    Connected --> Disconnected : "idleTimeout 或显式断开"
    Error --> Connecting : "重试建立"
    Disconnected --> [*]
    Error --> [*]
```

**图示来源**
- [connection-pool.ts:1-80](file://packages/agent-modules/mcp/src/runtime/connection-pool.ts#L1-L80)
- [types.ts:70-100](file://packages/agent-modules/mcp/src/runtime/types.ts#L70-L100)

#### name-registry.ts：主机范围名称分配

`McpNameRegistry` 是两级分配器：

- 服务器级别 segment。
- 工具级别 segment，格式为 `mcp__{server.segment}__{tool.segment}`。

分配保证：

- 不以公开名称推导最终标识。
- 已删除身份保留其分配，防止新来源抢占旧名称。
- 同主机范围内去冲突。
- 磁盘持久版本使用原子临时文件加 exclusive lock。
- 天然名称优先于带序号冲突后缀。

**本节来源**
- [name-registry.ts:1-80](file://packages/agent-modules/mcp/src/runtime/name-registry.ts#L1-L80)
- [name-registry.ts:80-200](file://packages/agent-modules/mcp/src/runtime/name-registry.ts#L80-L200)

#### tool-name.ts：投影名称规范

该模块把公开名称限制为安全字符集，并用下划线补齐、压缩下划线、裁剪尾部下划线。它不改变内部路由所需的全量原始身份。

| 函数 | 职责 |
|---|---|
| `normalizeMcpNameSegment` | 过滤控制字符、非安全字符并规范化 |
| `buildMcpToolRuntimeName` | 拼出 `mcp__server__tool` |
| `buildMcpServerRuntimeName` | 拼出 `mcp__server` |
| `shortenMcpNameSegment` | 在不破坏可读前缀的前提下截断 |

**本节来源**
- [tool-name.ts:1-47](file://packages/agent-modules/mcp/src/runtime/tool-name.ts#L1-L47)

#### call-error.ts：错误归一化

`describeMcpCallError` 把 SDK 或 transport 的错误转换为脚本可消费的结构：

- JSON-RPC 错误归并为 `code`、`message`、可选 `data`。
- 连接或超时错误沿 `cause` 链最内层提取 `name`、`message`、`code`。
- `cause` 链限制深度，防止循环引用。
- SDK 前缀 `MCP error <code>: ` 会被剥离，留给上层更干净的 message。

该函数不做任何 host 决策；它只复制 SDK 或 transport 声明的事实。

**本节来源**
- [call-error.ts:1-59](file://packages/agent-modules/mcp/src/runtime/call-error.ts#L1-L59)

#### transport/{factory, http, stdio, authorized-fetch}.ts

`factory.ts` 按 `config.type` 分派：

| type | 产出 |
|---|---|
| `stdio` | stdio 子进程通道 |
| `http` | Streamable HTTP 通道 |
| `sse` | SSE client 通道 |

`stdio.ts` 的重要实现约定：

- cwd 默认为主机 home 目录，不在 `/` 下创建 `.playwright-mcp` 等工作区相对目录。
- stderr 使用 `'pipe'`，否则 pool 的日志注入会静默失效。
- 子进程 env 是三层覆盖：宿主环境 → 服务器配置 env → 注入 env，且 Windows 下按键比较区分大小写。
- 最大缓冲区放大到 64MiB，避免单个高分辨率图片结果关闭连接。

`http.ts` 会优先使用 `authorized-fetch.ts`，当满足以下条件之一时：

- 配置了 authorizer。
- 需要防止配置的 header 跟随跨源重定向。

否则只是把 `requestInit.headers` 传给 SDK。

`authorized-fetch.ts` 使用 `redirect: 'manual'`，逐跳判断 origin：

- 只对 MCP origin 注入 origin headers 和 Bearer。
- 遇到 401 或 403 insufficient_scope 时，先从 authorizer 获取新令牌再重放一次。
- 第二次仍然挑战时，按 insufficient_scope 或 reauth_required 失败。
- SSE GET 非 200 时直接返回 401/403 Response，不抛出；eventsource 会把这类响应当作连接失败。

```mermaid
sequenceDiagram
    participant Pool as "McpConnectionPool"
    participant Factory as "transport/factory.ts"
    participant Http as "transport/http.ts"
    participant Fetch as "authorized-fetch.ts"
    participant Authorizer as "McpRequestAuthorizer"
    participant Server as "MCP Server"

    Pool->>Factory: "createTransport(config)"
    Factory->>Http: "createHttpTransport(...)"
    Http->>Fetch: "useAuthorizedFetch?"
    Fetch->>Authorizer: "authorize(signal)"
    Authorizer-->>Fetch: "access token"
    Fetch->>Server: "第一次请求"
    Server-->>Fetch: "401 或 403"
    Fetch->>Authorizer: "onChallenge(challenge, usedToken)"
    Authorizer-->>Fetch: "fresh token"
    Fetch->>Server: "重放一次"
    Server-->>Pool: "工具结果或授权失败"
```

**图示来源**
- [factory.ts:1-32](file://packages/agent-modules/mcp/src/runtime/transport/factory.ts#L1-L32)
- [http.ts:40-72](file://packages/agent-modules/mcp/src/runtime/transport/http.ts#L40-L72)
- [authorized-fetch.ts:120-221](file://packages/agent-modules/mcp/src/runtime/transport/authorized-fetch.ts#L120-L221)

#### oauth.ts：凭据流程补充

`oauth.ts` 不重复 auth 的类型定义，而是补充凭据流程的使用上下文。它与 `McpRequestAuthorizer.authorize` 配合工作：authorizer 负责存储读取、刷新、过期和 scope 不足时的决策，transport layer 只负责按 `WWW-Authenticate` 挑战发起一次重放。

**本节来源**
- [oauth.ts](file://packages/agent-modules/mcp/src/oauth.ts)

### Skills：发现、缓存与目录监听

`registry.ts` 是技能发现与缓存中心。它通常把静态内置技能、插件技能和目录扫描的结果合并成一个幂等的技能列表，并对外提供按名称检索的能力。

`directory-watcher.ts` 负责文件系统监听。它把事件推送到 registry，由 registry 重新计算并输出新的技能列表。这样可以把高频 fs event 处理与昂贵的清单渲染解耦。

```mermaid
flowchart LR
    FS["文件系统"]
    Watcher["directory-watcher.ts"]
    Registry["registry.ts"]
    Snapshot["稳定快照"]
    Consumers["工具与上层消费者"]

    FS --> Watcher
    Watcher --> Registry
    Registry --> Snapshot
    Snapshot --> Consumers
```

**图示来源**
- [registry.ts](file://packages/agent-modules/skills/src/registry.ts)
- [directory-watcher.ts](file://packages/agent-modules/skills/src/directory-watcher.ts)

#### 与 context-manager 的 skill-catalog.ts 的配合

两者分工不同：

| 模块 | 关注点 |
|---|---|
| skills/registry.ts | 哪些技能可用、如何缓存、如何按名称查找 |
| context-manager/skill-catalog.ts | 这些技能进入系统提示时应占据多少 token |

skill-catalog 的渲染结果包含 `catalogTokens`、`descriptionsDropped` 和 `nameOnly`，供上层判断是否触发了技能描述预算，或者是否需要提示用户通过 `skill` 工具手动加载。

**本节来源**
- [skill-catalog.ts:120-200](file://packages/agent-modules/context-manager/src/skill-catalog.ts#L120-L200)

## 依赖关系分析

```mermaid
graph LR
    Index["context-manager index.ts"]
    Manager["manager.ts"]
    Settings["settings.ts"]
    Budget["provider-budget.ts"]
    Estimator["token-estimator.ts"]
    Body["count-tokens-body.ts"]
    Replay["replay-token-counting.ts"]
    Visual["visual-token-pricing.ts"]
    Media["request-media.ts"]
    Gate["image-decode-gate.ts"]
    Catalog["skill-catalog.ts"]
    Types["types.ts"]

    Index --> Manager
    Index --> Types
    Manager --> Settings
    Manager --> Budget
    Manager --> Estimator
    Manager --> Catalog
    Manager --> Media
    Manager --> Types
    Media --> Gate
    Catalog --> Estimator
    Replay --> Estimator
    Replay --> Visual
    Visual --> Estimator
    Body --> Estimator
```

**图示来源**
- [index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)
- [manager.ts:1-60](file://packages/agent-modules/context-manager/src/manager.ts#L1-L60)
- [skill-catalog.ts:1-25](file://packages/agent-modules/context-manager/src/skill-catalog.ts#L1-L25)

**本节来源**
- [index.ts:1-121](file://packages/agent-modules/context-manager/src/index.ts#L1-L121)

## 性能考量

### 连接池泄漏与内存增长

MCP 连接池的多个层次都需要正确关闭：

- 子进程必须由池的生命周期统一管理。
- stdio stderr 缓冲有 64KiB 安全阀，但仍需停止监听后断开连接。
- 自定义 metrics、logger 或 stderr observer 不应保存长时间持有的闭包或强引用。
- 图像解码的 `release` 若未调用，会使 `active`、`activeBytes` 和 `decoded` 持续偏高。

最佳做法是：

1. 应用启动时创建连接池。
2. 会话结束后调用断开方法。
3. 如果同一会话反复切换 env 或 header，使用不同的 `connectionKey`，避免共用已绑定旧环境的连接。
4. 测试中使用 no-op logger，生产环境务必注入真正 logger。

### token 计数偏差的来源

| 场景 | 偏差方向 | 建议 |
|---|---|---|
| 中日韩文本只用 chars/4 | 低估 | 使用 BPE 估算或 CJK-aware 回退 |
| 省略 tools 声明 | 低估 | 始终传递完整工具 schema |
| 图像 body | 估算近似 | 使用按维度视觉定价，并保留 safe margin |
| 规划回放 | 非实际计费 | 不要把它当作 Provider 账单依据 |
| 技能说明 B | 名称本身不计入 | 注意 catalog 实际可能超过 B |
| 视觉 token stand-in | 高估或低估 | 只在视觉定价分支替换，避免重复扣除 |

`token-estimator.ts` 偏向高估，这是有意设计的方向。因为它能在输入超限前触发压缩，避免 4xx 硬性拒绝。

### 目录监听对长会话的影响

长会话中频繁的文件写入会激活 directory watcher。为避免它拖慢 UI 或主 turn 线程，建议：

- 批量合并 fs event。
- 将重算放入后台任务或节流窗口。
- 只在变化确实改变可用技能集合时写出新快照。
- 使用 stable 键和增量 diff，避免每次都重建整套技能索引。
- 对超大目录使用增量遍历，不在一次事件里遍历整个 worktree。

### 输出极限重试的成本

`output-limit.ts` 默认最多重试 3 次。每次重试都会追加 system-reminder，这会占用上下文。长会话中大量重试会快速消耗输入窗口，所以：

- 不要在已经耗尽重试后继续无条件重试。
- 如果连续多次都是 truncated tool call，应提示拆分工具。
- 如果推理内容很长，应考虑让下游 agent 缩短思考文本。

**本节来源**
- [output-limit.ts:60-113](file://packages/agent-modules/context-manager/src/output-limit.ts#L60-L113)
- [image-decode-gate.ts:130-200](file://packages/agent-modules/context-manager/src/image-decode-gate.ts#L130-L200)
- [connection-pool.ts:1-80](file://packages/agent-modules/mcp/src/runtime/connection-pool.ts#L1-L80)

## 故障排查指南

### Context Manager 常见问题

| 症状 | 可能原因 | 排查位置 |
|---|---|---|
| 始终不压缩 | 启用了但未达到消息数或 token | `manager.evaluateTrigger`、`settings.minMessagesToCompact` |
| 压缩过早 | reserveTokens 或 safetyMarginTokens 过大 | `settings.ts`、`provider-budget.ts` |
| 压缩后仍 4xx | tools 未被传入远端计数器 | `count-tokens-body.ts` |
| 视觉 token 与实际不同 | 使用了 flat stand-in 而非 dimension pricing | `visual-token-pricing.ts` |
| 图片不显示 | decode busy 或超过 source pixel/budget | `image-decode-gate.ts` |
| 输出重复重试 | 回复中没有可见正文 | `output-limit.ts` |
| 压缩摘要为空 | 摘要生成失败或内容为空白 | `manager.checkpointLocked` |

### MCP 工具调用问题

| 症状 | 可能原因 | 排查位置 |
|---|---|---|
| 401/403 反复失败 | 第二次仍 challenge，已是 reauth_required 或 insufficient_scope | `auth.ts`、`authorized-fetch.ts` |
| 头部泄露到第三方域名 | 跨源重定向未使用 authorized fetch | `http.ts`、`authorized-fetch.ts` |
| 子进程找不到工作区目录 | cwd 不是 home 或配置 cwd 不存在 | `stdio.ts` |
| 子进程 stdout/stderr 无输出 | stderr 未 pipe 或未 attach 观察者 | `stdio.ts`、`connection-pool.ts` |
| 工具名冲突 | 多服务导出同名工具 | `name-registry.ts`、`tool-name.ts` |
| 脚本拿到难以诊断的错误 | 上游未调用 describeMcpCallError | `call-error.ts` |
| 超时但怀疑工具已执行 | 超时错误可能已发送到服务端 | `connection-pool.ts` |

### Skills 目录监听问题

- 文件移动后立即读不到新内容：检查 watch debounce 和 snapshot 提交时机。
- 大量小文件导致 CPU 上涨：合并 event 并限制递归深度。
- 文件名含不可打印字符：`normalizeMcpNameSegment` 会用 `_` 替换非安全字符。
- 名称冲突不稳定：确认使用的是 `McpNameRegistry.assignServers` / `assignTools` 的原子事务。
- 受保护技能说明被截断：受保护技能不受 1024 code point 上限影响。

**本节来源**
- [call-error.ts:1-59](file://packages/agent-modules/mcp/src/runtime/call-error.ts#L1-L59)
- [authorized-fetch.ts:120-221](file://packages/agent-modules/mcp/src/runtime/transport/authorized-fetch.ts#L120-L221)
- [stdio.ts:40-99](file://packages/agent-modules/mcp/src/runtime/transport/stdio.ts#L40-L99)

## 结论

这四个模块共同构成了一个围绕“输入预算”的控制系统：

- Context Manager 决定何时压缩。
- `token-estimator.ts`、`count-tokens-body.ts` 和 `visual-token-pricing.ts` 尽可能把估算贴近真实请求。
- `provider-budget.ts` 与 `settings.ts` 分担通用阈值与 Provider 输入上限。
- `request-media.ts` 和 `image-decode-gate.ts` 控制图片和图像解码的资源。
- `output-limit.ts` 在输出提前结束时提供有限恢复。
- `conversation-contract/process-local.ts` 以无网络身份的窄契约限定本地会话边界。
- MCP runtime 以 factory + transport 的方式按类型启动服务器，并用 connection pool、name registry、authorizer、error normalizer 维持稳定连接。
- Skills 的 registry 与 directory watcher 让技能目录变更可被发现，而 skill-catalog 只负责把这些技能变成可控的上下文预算。

最重要的实践建议是：**不要让任意一个估算器孤立运行**。视觉定价、工具声明、system prompt、history、thinking、images 和视频必须一起考虑，否则压缩触发点会与真实请求逐渐漂移。

## 附录：最小示例与配置指引

### MCP 服务连接与工具调用最小思路

推荐顺序是：

1. 从宿主的 server lookup 解析出 `ResolvedMcpServer`。
2. 调用 `createTransport` 获取 SDK Transport。
3. 把 transport 交给连接池。
4. 首次调用时惰性建立连接。
5. 使用 `tools/list` 更新 `McpToolInfo`。
6. 调用 `tools/call` 时带上 per-call timeout、可选 `signal` 和 meta。
7. 工具返回错误时使用 `describeMcpCallError` 输出可诊断结构。
8. 会话或应用退出时断开连接并销毁连接池。

如果服务需要 OAuth：

- 通过 `McpConnectionTokenOverrides.authorizer` 注入 `McpRequestAuthorizer`。
- `authorize` 返回 undefined 表示暂时无令牌。
- 收到 401 或 403 insufficient_scope 时，由 `onChallenge` 返回一次性的新令牌。
- 第二次仍挑战时，上传层应视为重认证或 scope 不足失败，不再重试。

### 通过 settings 调整上下文预算

可以从以下层面逐步收紧或放宽预算：

| 配置项 | 适用场景 | 注意事项 |
|---|---|---|
| `enabled` | 快速关闭压缩做对比测试 | 设为 false 会让压缩完全跳过 |
| `reserveTokens` | 控制输出预算空间 | 增大后会早压缩 |
| `safetyMarginTokens` | 应对估算偏差 | 与单轮 maxTokens 共同影响触发点 |
| `contextWindowFallback` | 模型未上报 contextWindow 时的兜底 | 过小会过度压缩，过大可能溢出 |
| `minMessagesToCompact` | 短会话保护 | 过高会延迟压缩 |
| `compactionTriggerAt` | 进一步压低自动触发点 | 无效值会被忽略 |
| `outputLimits.maxRetries` | 输出截断恢复 | 过高会增加输入窗口和重试成本 |
| `requestMedia.image` | 图片缩放与编码 | 过大仍会被 `PROVIDER_IMAGE_MAX_BASE64_BYTES` 限制 |
| `image.decode.*` | 进程图像解码门控 | 未配置则全部关闭 |

### 常见风险与缓解手段速查

| 风险 | 缓解手段 |
|---|---|
| 连接池泄漏 | 显式断开连接并按应用生命周期销毁池 |
| 图像内存暴涨 | 配置 `maxSourceBytes`、`maxPixels`、`memoryBudgetBytes`、`maxConcurrent`、`maxImagesPerInput` |
| token 计数偏差 | 传入 tools、systemPrompt、apiKey、headers 并启用 visual pricing |
| 技能目录卡顿 | 合并 watch event、限制遍历深度、使用稳定键与增量快照 |
| 输出极限无限重试 | 限制重试次数，结合 truncated tool call 提示拆分 |
| 头部随重定向泄露 | 启用 `protectHeadersOnRedirect` 或始终注入 authorizer |
| 子进程崩溃静默发生 | 注入 `McpRuntimeLogger` 并注册 stderr observer |

**本节来源**
- [settings.ts:1-37](file://packages/agent-modules/context-manager/src/settings.ts#L1-L37)
- [provider-budget.ts:1-161](file://packages/agent-modules/context-manager/src/provider-budget.ts#L1-L161)
- [request-media.ts:20-60](file://packages/agent-modules/context-manager/src/request-media.ts#L20-L60)
- [image-decode-gate.ts:40-75](file://packages/agent-modules/context-manager/src/image-decode-gate.ts#L40-L75)
- [types.ts:100-189](file://packages/agent-modules/mcp/src/runtime/types.ts#L100-L189)
- [auth.ts:40-73](file://packages/agent-modules/mcp/src/runtime/auth.ts#L40-L73)