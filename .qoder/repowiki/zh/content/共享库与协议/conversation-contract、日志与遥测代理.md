# conversation-contract、日志与遥测代理

<cite>
**本文档引用的文件**   
- [conversation-contract/src/index.ts](file://packages/agent-modules/conversation-contract/src/index.ts)
- [conversation-contract/package.json](file://packages/agent-modules/conversation-contract/package.json)
- [conversation-contract/src/process-local.ts](file://packages/agent-modules/conversation-contract/src/process-local.ts)
- [shared/src/logging/index.ts](file://packages/shared/src/logging/index.ts)
- [shared/src/logging/structured-logger.ts](file://packages/shared/src/logging/structured-logger.ts)
- [shared/src/logging/disk-transport.ts](file://packages/shared/src/logging/disk-transport.ts)
- [shared/src/logging/redact-log-secret.ts](file://packages/shared/src/logging/redact-log-secret.ts)
- [shared/src/metrics-proxy.ts](file://packages/shared/src/metrics-proxy.ts)
- [local-runtime-v2/src/application/session/process-local-host-contract.ts](file://packages/local-runtime-v2/src/application/session/process-local-host-contract.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详细分析](#组件详细分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：兼容性检查清单](#附录兼容性检查清单)

## 简介

本文档面向需要在共享协议层（`@mavis/conversation-contract`）、本地运行时以及业务模块之间对齐“会话模型”“结构化日志”“指标上报”的实现者，目标是说明三个子系统的接口语义、消费方式与新增字段时的兼容性约束。

需要重点理解的关系是：

- `@mavis/conversation-contract` 只导出类型、常量与纯函数，不持有运行时状态，因此可以被 Electron、CLI、V2 运行时、thread-goal、review 等模块以零副作用的方式引用。
- `shared/src/logging` 提供按小时轮转的磁盘传输和可挂接 traceId 的结构化日志器；日志被 ANSI 清洗后写入磁盘，便于错误上报扫描程序提取 ERROR/WARN/FATAL 上下文。
- `shared/src/metrics-proxy.ts` 提供计数器、仪表盘值和直方图三种指标的本地聚合、批量投递、重试队列或 carry-over 保留模式，并把丢弃结果作为独立指标回送。

这三者共同构成“共享库 + 协议 + 运行时代”链路：契约定义数据边界，日志负责诊断可观测性，指标负责运行期信号。

## 项目结构

```mermaid
graph TB
    subgraph "共享协议"
        CC["@mavis/conversation-contract<br/>会话与任务模型" ]
    end

    subgraph "共享实现"
        LOG["shared/src/logging<br/>结构化日志与磁盘传输"]
        METRICS["shared/src/metrics-proxy.ts<br/>指标客户端与上报代理"]
    end

    subgraph "运行时代"
        LRV2["local-runtime-v2<br/>session / thread-goal / review"]
        LR["local-runtime<br/>API / channels / background-task"]
        APP["桌面 / CLI / TUI 应用入口"]
    end

    subgraph "消费者"
        TASKS["task / cron / background-task"]
        CH["channel:*"]
        MINIAPP["miniapp"]
    end

    CC --> LRV2
    CC --> LR
    CC --> APP
    LOG --> APP
    METRICS --> APP
    LRV2 --> CC
    LRV2 --> METRICS
    LR --> CC
    CH --> CC
    MINIAPP --> CC
```

`conversation-contract` 是一个纯 TypeScript 类型包，`package.json` 把 types 与 module 出口都指向 `src/index.ts`。这意味着导入方可以同时消费类型与运行时导出的常量/辅助函数，而契约本身不含网络调用、文件系统访问或事件监听。

**图表来源**

- [conversation-contract/package.json:1-20](file://packages/agent-modules/conversation-contract/package.json#L1-L20)
- [conversation-concontract/src/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)

## 核心组件

本节汇总文档涉及的三类组件：会话契约、结构化日志与遥测代理。

| 子系统 | 入口 | 关键职责 |
|---|---|---|
| 会话契约 | `@mavis/conversation-contract` | 定义 `ConversationSource`、`ConversationSession`、`ConversationRunLocation`、`hasConversationTaskModelSelection` 等运行时中性模型，并通过 `process-local.ts` 提供进程内流式帧类型。 |
| 结构化日志 | `shared/src/logging` | 使用 pino 输出 `[source] ... message {json}` 单行日志，可选附加小时级磁盘传输，并支持 wrapTraceContextLogger 插入 traceId。 |
| 遥测代理 | `shared/src/metrics-proxy.ts` | 在进程侧对 counter/gauge/histogram 进行 series 聚合、标签归一化和批量上报，并提供重试队列与 Desktop carry-over 两种策略。 |

### 会话契约导出的核心接口

`index.ts` 导出的数据类型可分为五类：

1. **来源分类**

   `ConversationSource` 用字符串字面量联合枚举来源渠道，包括 `api`、`cron`、`task`、`background-task`、`team`、`thread-goal`、`questionnaire`、`communication`、`code_review`、`greeting` 及 `channel:wechat`、`channel:feishu`、`channel:telegram` 通道入口，最后是 `miniapp`。新增渠道时应优先扩展这一联合类型，而不是增加新的 loose string。

2. **会话维度**

   `ConversationSessionKind` 表示会话角色（`conversation`、`task`、`peek`、`channel`、`cron`、`unknown`），`ConversationSessionStatus` 表示生命周期阶段（`idle`、`started`、`error`、`aborted`、`interrupted`）。两者都是可选查询参数，例如 `ConversationSessionListOptions.includeSessionKinds` 和存储映射读取字段。

3. **Agent 思维配置与 Task 模型覆盖**

   `ConversationModelThinkingSelection` 记录用户在一次会话中选择的 thinking effort、关闭行为和 budget；嵌套的 `ConversationModelThinkingBudgets` 允许为 minimal、low、medium、high 分别保存数值或字符串预算。

   `ConversationTaskModelSelection` 是 Task 拥有方的稀疏覆盖，只包含可选的 `model` 与 `effort`。由于它可能是空对象，必须通过 `hasConversationTaskModelSelection` 判断是否真正改变了运行时默认选择行为。

4. **会话标题规范化**

   `SESSION_TITLE_MAX_UNICODE_LENGTH` 是 50 个 Unicode 码位上限。`normalizeConversationSessionTitle` 会把连续空白统一为单个空格、前后去空格，并把长度超过限制的输入转为 `undefined`，使人工输入的标题与自动生成的标题共用同一边界。

5. **执行位置与会话主体**

   `ConversationRunLocation` 描述 session 创建或附加时的工作树、分支、父仓库路径与创建时间。`ConversationRunLocationRequest` 只在 `runLocationRequest` 仍待创建/附加时使用，且与已有的 `runLocation` 互斥。

   `ConversationSession` 是最核心的持久化视图：包含会话标识、代理名称、工作空间目录、运行时代标志（`pi-agent` 或 `opencode`）、根/分支类型、归档与可见性、目的前缀、错误信息元数据、生效模型、思维配置、sideChat 关系、创建者会话标识、createdAtMs 与 updatedAtMs。其中 `purpose` 上可能写入受信任的旧 IM 根标记常量 `TRUSTED_LEGACY_IM_ROOT_PURPOSE_MARKER`，用于让 Project 查询仅把已采纳凭据路线校验通过的 legacy Agent root 视为可信旧根。

`ConversationPluginAgentDefinition` 表示一次 Turn 能力租期内冻结的子插件 Agent，其 `scopedName`、`pluginName`、`sourceFormat`、`origin`、`packageDigest`、`pluginRoot`、`systemPrompt` 等字段用于在 task host 原子绑定 Agent 时区分官方与 local package。

**章节来源**

- [conversation-contract/src/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)
- [conversation-contract/package.json:1-20](file://packages/agent-modules/conversation-contract/package.json#L1-L20)

### process-local.ts 的定位

`ProcessLocalContext` 只接受 `AbortSignal`，不接收 HTTP header 或网络身份，这明确限定它的用途：进程内同步消费会话帧。`ProcessLocalStreamResult<Frame, Failure>` 是一个 ok/fail 联合体——成功时提供同步或异步迭代器，失败时提供数字状态码与具体 body 类型。

因为该类型没有 `await`、没有网络地址、也没有凭据，下游可以直接把它传给不感知 HTTP 的生命周期函数；反之，HTTP 层在确认来源后再构造这样的局部上下文，从而避免凭据泄露到通用会话流消费者。

**章节来源**

- [conversation-contract/src/process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)

### 结构化日志导出

`shared/src/logging/index.ts` 重新导出四类内容：

- `createStructuredLogger`
- `wrapTraceContextLogger`
- `StructuredLoggerOptions`
- `TraceContextLike`
- `createDiskLogTransport`
- `formatHourKey`
- `DiskLogTransport`
- `DiskLogTransportOptions`

所有磁盘相关实现来自 `disk-transport.ts`，日志器逻辑在 `structured-logger.ts`。这种“接口重导出 + 两个具体实现文件”的结构让新增传输实现时不必改动主 `logging/index.ts`。

**章节来源**

- [shared/src/logging/index.ts:1-13](file://packages/shared/src/logging/index.ts#L1-L13)

## 架构总览

```mermaid
sequenceDiagram
    participant Caller as "业务模块"
    participant Logger as "createStructuredLogger"
    participant Pretty as "pino-pretty"
    participant Stdout as "终端/管道目标"
    participant Transport as "DiskLogTransport"
    participant FS as "磁盘文件"

    Caller->>Logger: info(message, metadata)
    Logger->>Pretty: 格式化单行日志
    Pretty->>Stdout: 写入原始流
    alt 已提供 disk 传输
        Pretty->>Transport: stripAnsi 后的 UTF-8 文本
        Transport->>FS: appendFile，必要时按小时轮换
    else 未提供 disk 传输
        Note over Pretty,FS: 仅 stdout 输出
    end
```

**图表来源**

- [shared/src/logging/structured-logger.ts:97-123](file://packages/shared/src/logging/structured-logger.ts#L97-L123)
- [shared/src/logging/structured-logger.ts:125-190](file://packages/shared/src/logging/structured-logger.ts#L125-L190)
- [shared/src/logging/disk-transport.ts:140-227](file://packages/shared/src/logging/disk-transport.ts#L140-L227)

## 组件详细分析

### 会话契约在运行时中的使用

#### local-runtime-v2：会话服务

`local-runtime-v2` 的会话领域大量依赖契约的类型：`ConversationSessionKind`、`ConversationTaskModelSelection`、`ConversationPluginAgentDefinition` 等被注入到 host contract、session record service、model resolution、channel routing 和 V1 兼容适配层中。这类导入都是类型引用，保证 v2 内部模型不会漂移为本地 string literal。

#### thread-goal、review 与 background-task

`thread-goal/kickoff-host.ts`、`review/subagent-result.ts`、`review/hosted-capability-contracts.ts`、`background-task/conversation-delivery.ts` 以及 channel/SSE runner 都从契约读取来源、会话 kind、任务模型选择或插件 Agent 定义。它们不直接解析 JSON schema，因此新增 `ConversationSource` 成员会同时影响 API 路由、背景任务投递、channel 宿主能力和 V1 兼容代码，这正是契约的价值所在。

`ProcessLocalProductHostOptions` 引用 `ConversationSessionKind`、`ConversationTaskModelSelection`、`ConversationPluginAgentDefinition`，并额外暴露 `metricsClient`、`metricsReporter`、`telemetry` 等可观测性钩子，说明会话基础设施是遥测接入的主要插入口。

**章节来源**

- [conversation-contract/src/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)
- [local-runtime-v2/src/application/session/process-local-host-contract.ts:1-135](file://packages/local-runtime-v2/src/application/session/process-local-host-contract.ts#L1-L135)

### 结构化日志最小集成示例

以下流程给出在自定义 package 中挂载 logger 和 disk transport 的最小步骤。为遵守不可嵌入源码的约定，此处仅提供调用顺序与路径指引。

1. 调用 `createDiskLogTransport` 时传入 `dir` 必填参数；`prefix` 默认为 `runtime`，最终生成 `<prefix>-YYYYMMDDHH.log`，超过 `maxBytesPerFile`（默认 50 MiB）时在同一个小时内追加 `.1.log`、`.2.log`……  
   - 路径参考：`[createDiskLogTransport 工厂方法](file://packages/shared/src/logging/disk-transport.ts#L140-L200)`、`[write/fetch/close 门面](file://packages/shared/src/logging/disk-transport.ts#L227-L300)`。

2. 将返回值放入 `StructuredLoggerOptions.disk`，并可选择 `colorize` 与 `destination`。若省略 `destination`，写入 `process.stdout`；省略 `level` 则回退到 `LOG_LEVEL` 环境变量，再回退到 `info`。  
   - 路径参考：`[createStructuredLogger](file://packages/shared/src/logging/structured-logger.ts#L97-L123)`。

3. 把 logger 交给 `wrapTraceContextLogger`。当第一个参数是形如 `{ traceId }` 的对象且不带 `ctx` 时，traceId 会被提升到 log 上下文；如果第一个参数是 `{ ctx: TraceContextLike, ...rest }`，则把 `ctx.traceId` 合并进外层 context。  
   - 路径参考：`[wrapTraceContextLogger Proxy 实现](file://packages/shared/src/logging/structured-logger.ts#L192-L216)`。

4. 每个日志级别都会自动写入 `source`，由 `getCallerLocation()` 从栈帧中提取文件名与行号，忽略 `/node_modules/`、`/pino/` 和自身 logger 文件，并对 `/packages/` 或 `/src/` 返回相对更准确的位置。  
   - 路径参考：`[caller location 推导](file://packages/shared/src/logging/structured-logger.ts#L35-L73)`。

5. 在退出或上传诊断包之前调用 `transport.close()`。`close` 等待当前写链、执行最后一次 retention sweep，随后拒绝新写入；先 `flush()` 再 `close()` 可以确保尚未落盘的日志进入打包范围。  
   - 路径参考：`[flush/close](file://packages/shared/src/logging/disk-transport.ts#L256-L300)`。

#### 磁盘按小时 key 的组织方式

`formatHourKey(epochMs)` 使用本地时区构造日期，得到形如 `YYYYMMDDHH` 的键。旋转决策由 `rotateFor` 在每次写出时比较 `hourKey` 与实际 state：跨小时会重置 `partIndex`，并在同小时内通过 `statSizeOr0` 判断上一分片大小，决定是否需要 `.<N>.log`。`compareLogPaths` 与 `parseLogPath` 负责排序，保留最新文件的前提下按 mtime 与 partIndex 清理旧分片。

**章节来源**

- [shared/src/logging/disk-transport.ts:120-200](file://packages/shared/src/logging/disk-transport.ts#L120-L200)
- [shared/src/logging/disk-transport.ts:227-300](file://packages/shared/src/logging/disk-transport.ts#L227-L300)
- [shared/src/logging/disk-transport.ts:300-427](file://packages/shared/src/logging/disk-transport.ts#L300-L427)
- [shared/src/logging/structured-logger.ts:35-123](file://packages/shared/src/logging/structured-logger.ts#L35-L123)

#### redact-log-secret 的过滤语义

密钥过滤不是一个简单全局字符串替换，而是三层机制：

| 层级 | 工具 | 适用场景 |
|---|---|---|
| 结构化键名判定 | `isSecretKey(key)` | 把 key 去字母数字化后与 `SENSITIVE_KEYS` 精确集合匹配，或以敏感后缀（如 `authorization`、`apikey`、`bearerToken`、`secret`、`credential`）结尾。 |
| 结构化值递归 | `redactSecretValue(value)` | 遍历对象和数组，超过 8 层深度返回 `[truncated]`，遇到循环引用返回 `[circular]`；命中标记的键值整体替换为 `***`。 |
| 文本正则 | `redactSecretText(text)` | 匹配 `sk-...` API key 字面量、引号内的命名键值、`Authorization:` 完整头部值、`Bearer <token>`，以及 `api-key`、`x-api-key`、`client-secret` 等裸 key=value 写法。 |

此外还专门处理异常：`redactErrorForLog(error, { messageChars, stackFrames })` 只取出 error name、截断后的 message 与顶部若干堆栈帧，message 里还会再次应用命名 key-value 规则。这样任何 throwable 都不会直接把原始对象展开进磁盘日志。

设计上的一个重要权衡是显式排除 bare `token`、`tokens`、`key`。这些词太常见，若全面替换会把 token accounting 等用户可读计量字段销毁。因此只对明确语义的 credential 名称进行处理。

**章节来源**

- [shared/src/logging/redact-log-secret.ts:1-242](file://packages/shared/src/logging/redact-log-secret.ts#L1-L242)

### MetricsProxy：类型、代理与客户端

#### 指标数据模型

| 类型 | 语义 |
|---|---|
| `MetricType` | `counter`、`gauge`、`histogram` 三种基本指标类型。 |
| `MetricLabels` | 字符串键到字符串值的扁平映射；key 为空或 value 为 `undefined` 会在 `normalizeLabels` 中被过滤并按 locale 排序，使不同属性顺序产生的 series key 一致。 |
| `MetricPoint` | `counter` 与 `gauge` 带 `name`、可选 `labels`、数值 `value` 与 `updatedAt`；`histogram` 带 `count`、`sum`、按桶序号命名的 buckets，同样带 `updatedAt`。 |
| `ReportMetricsBatchRequest` / `Response` | 上报批次请求包含 `service`、可选 `timestamp` 和 `MetricPoint[]`，响应仅有可选的 `accepted` 计数。 |
| `MetricsBatchReporter` | 抽象出一次批量上报，既可以是真实 POST，也可以是 `reportMetric` 回调。 |

#### MetricsBatchReporter 与 MetricsReportError

`MetricsReporter` 构造函数会去掉 endpoint 末尾多余的斜杠，并对 batchPath 做 `/` 前缀归一化。`reportBatch` 的行为分为两路：

1. 若没有 endpoint，但提供了 `reportMetric`，则逐条调用该回调，并把每条点计入 `accepted`。
2. 否则通过 `fetch` POST JSON 到 `${endpoint}${batchPath}`，请求体由 `toReportBody` 序列化为带 `metrics_type` 的格式；超时默认为 3000 毫秒。HTTP 非 `ok` 时抛出带 `status` 与 `retryable` 的 `MetricsReportError`：429 与 500+ 为可重试，其他为非重试。

**章节来源**

- [shared/src/metrics-proxy.ts:1-43](file://packages/shared/src/metrics-proxy.ts#L1-L43)
- [shared/src/metrics-proxy.ts:217-305](file://packages/shared/src/metrics-proxy.ts#L217-L305)

#### MetricsClientRetryOptions 与两种 delivery

`MetricsClientOptions.delivery` 决定未投递点的处理策略。

1. **默认 retry_queue（`mode: 'retry_queue'`）**

   失败批次进入 `retryBuffer`，下一次 flush 时随正常 snapshot 重新发送。超出 `maxRetryBatches` 或 `maxRetryMetrics` 时丢弃最老批次，并把被放弃批次的 counter 与 histogram delta 通过 `putBack` 合并回 pending series，下次 flush 只需报告一次增量。

   如果重试次数达到 `maxAttempts` 仍未成功，则再次调用 `carryOverGivenUp`；此时 `putBack` 受到 `maxCarryOverSeries` 限制，超过限额的新 series 不会被放进 pending series。

2. **Desktop carry_over（`mode: 'carry_over'`）**

   没有尝试次数上限，也不维护 retry queue。服务端无响应（网络错误或 timeout）、429、502、503、504 会结束本轮，把所有已构造批次及后续批次退回 pending series，并开始指数退避：基础延迟乘以 `2^(失败次数-1)`，最多到 `maxDelayMs`，再加上不超过一半的 jitter。期间普通 interval 调度会被 `scheduleFlush` 替换为直到 `retryAt` 的后延调度。

   非可重试状态码直接丢弃本批 point，并以 `non_retryable_status` 原因记入 `metrics_client_dropped_points_total`；`series_limit` 表示因超出 `maxCarryOverSeries` 或 `maxSeries` 而被丢弃的 series。

| 选项 | 默认值 | 作用 |
|---|---|---|
| `maxCarryOverSeries` | 10 000 | 两次 flush 之间可保留的系列数，含已被 merge 的系列。 |
| `maxSeries` | 50 000 | 整个 client 允许的 counters + gauges + histograms 总量。 |
| `maxRetryBatches` | 100 | retry queue 中的最大请求批次数。 |
| `maxRetryMetrics` | 100 000 | retry queue 中的 total metrics count 上限。 |
| `maxAttempts` | 3 | retry queue 每批最大发送次数。 |
| `baseDelayMs` | 250 | carry-over 的初始指数延迟。 |
| `maxDelayMs` | 5 000 | retry queue 未使用的上限占位。 |
| `random` | `Math.random` | carry-over jitter 随机源。 |

**章节来源**

- [shared/src/metrics-proxy.ts:44-117](file://packages/shared/src/metrics-proxy.ts#L44-L117)
- [shared/src/metrics-proxy.ts:117-200](file://packages/shared/src/metrics-proxy.ts#L117-L200)

#### 批量攒批与 takeSnapshot

`onCollect(collect)` 注册一个收集函数，它在每次快照前同步执行，适合上报忙时长或队列深度等自旋资源。collectors 不会自行发起 flush，避免递归触发。

`takeSnapshot` 依次把 counters、gauges 与 histograms 转换为 `MetricPoint[]`：

- 先把 carriedKeys 清空，然后逐个写入 counters；
- 写入 gauges；
- 若 `stickyGauge` 为 false，清空 gauge Map，因为仪表盘值表达的是最近快照而非累积量；
- 把 bucket 编号映射回 `{ 编号: 计数 }` 结构后写入 histograms；
- 最后清空 counters 和 histograms，只保留 sticky gauge。

批量大小由 `maxBatchSize`（默认 1000）控制，`maxLabelKeys`（默认 20）与 `maxLabelValueLength`（默认 512）在 `validateAndMergeLabels` 阶段就拒绝过宽或过长的标签。

**章节来源**

- [shared/src/metrics-proxy.ts:443-535](file://packages/shared/src/metrics-proxy.ts#L443-L535)
- [shared/src/metrics-proxy.ts:785-860](file://packages/shared/src/metrics-proxy.ts#L785-L860)

#### onReport 与 onError 回调处理建议

`MetricsReporterOptions.reportMetric` 适合不需要 HTTP 调用的轻量宿主：它把单点和 `{ service, timestamp? }` 一起下发给宿主处理，再由 `reportBatch` 全部累计为 accepted。

`MetricsClientOptions.onError` 接收三类错误：

1. 指标校验失败，例如无效 metric name、过多 label keys、label value 超限、series limit exceeded；
2. retry queue 超过 `maxRetryBatches` 或 `maxRetryMetrics`；
3. 到达 `maxAttempts` 后被 carry over 拒绝，或 carry-over 无法恢复、drop point 上报失败时回抛的错误。

建议在 `onError` 中仅记录脱敏摘要，不要把错误对象的 raw 消息直接拼接到结构化日志中；若确实要记录，应通过 `redactErrorForLog(error, { messageChars, stackFrames })` 投影后再写入。

**章节来源**

- [shared/src/metrics-proxy.ts:283-305](file://packages/shared/src/metrics-proxy.ts#L283-L305)
- [shared/src/metrics-proxy.ts:473-535](file://packages/shared/src/metrics-proxy.ts#L473-L535)
- [shared/src/metrics-proxy.ts:860-900](file://packages/shared/src/metrics-proxy.ts#L860-L900)

#### createDesktopReporter 与 createMetricsClient 的用法要点

- `createDesktopReporter(options)` 根据 `configuredDomainUrl`、`isEn`、`isProd`、`isStaging`、`isDev` 决定 base domain，再把默认 batch path 设为 `/matrix/api/v1/metrics/batch`。
- `createMetricsClient(options)` 会把传入的 reporter、serviceName、flushInterval、batch/series/label 限制、bucket 配置、retry 策略与 delivery 合并为内部 `MetricsClientOptions` 实例。
- 默认 flushInterval 是 5000 毫秒。设置 `flushIntervalMs` 为 0 可关闭自动调度，改由 `flush()` 主动驱动。
- `flush()` 总是立即触发一次串行 flush；`close()` 会停止 timer、执行最后一次 collector 收集、关闭 writer，再完成最后 flush。

```mermaid
flowchart TD
    Start(["业务调用 counter/gauge/histogram"]) --> Validate["validateAndMergeLabels<br/>校验 name/labels/seriesLimit"]
    Validate --> Valid{"校验通过?"}
    Valid -->|否| OnError["调用 onError"]
    Valid -->|是| UpdateStore["合并到 counters/gauges/histograms"]
    UpdateStore --> FlushWhenFull{"满足触发条件?"}
    FlushWhenFull -->|否| NextCall(["继续业务调用"])
    FlushWhenFull -->|是| TakeSnapshot["takeSnapshot 聚合 MetricPoint"]
    TakeSnapshot --> Delivery{"delivery 类型"}
    Delivery -->|retry_queue| SendOrBuffer["sendOrBuffer / pushRetryBatch"]
    Delivery -->|carry_over| BatchSend["按 maxBatchSize 分批 sendCarryingOver"]
    SendOrBuffer --> Success{"上报成功?"}
    Success -->|是| Reset["清除重试缓冲"]
    Success -->|否| RetryCheck{"仍大于 maxAttempts?"}
    RetryCheck -->|是| BufferWait["放入 retryBuffer 等待下一轮"]
    RetryCheck -->|否| CarryOver["carryOverGivenUp 并入 pending"]
    BatchSend --> ServerOk{"服务器是否处理?"}
    ServerOk -->|是| Recover["deliveryRecovered 恢复正常调度"]
    ServerOk -->|否| PutBack["putBack 保留系列并重算 droppedPoints"]
```

**图表来源**

- [shared/src/metrics-proxy.ts:117-200](file://packages/shared/src/metrics-proxy.ts#L117-L200)
- [shared/src/metrics-proxy.ts:443-535](file://packages/shared/src/metrics-proxy.ts#L443-L535)
- [shared/src/metrics-proxy.ts:535-720](file://packages/shared/src/metrics-proxy.ts#L535-L720)
- [shared/src/metrics-proxy.ts:900-1021](file://packages/shared/src/metrics-proxy.ts#L900-L1021)

## 依赖分析

```mermaid
graph TD
    ConversationContract["@mavis/conversation-contract/index.ts"] --> SessionRuntime["会话运行时与会话记录"]
    ConversationContract --> BackgroundDelivery["后台任务会话投递"]
    ConversationContract --> ChannelContracts["channel 系统契约"]
    ProcessLocal["conversation-contract/src/process-local.ts"] --> ProcessLocalHost["local-runtime-v2 进程内 host 契约"]

    StructuredLogger["structured-logger.ts"] --> DiskTransport["disk-transport.ts"]
    LogIndex["logging/index.ts"] --> StructuredLogger
    LogIndex --> DiskTransport
    RedactSecret["redact-log-secret.ts"] --> ErrorLog["异常日志投影"]

    Reporter["MetricsBatchReporter/MetricsReporter"] --> Client["MetricsClient"]
    Reporter --> DesktopReporter["createDesktopReporter"]
    Client --> CreateClient["createMetricsClient"]
```

**图表来源**

- [conversation-contract/src/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)
- [conversation-contract/src/process-local.ts:1-12](file://packages/agent-modules/conversation-contract/src/process-local.ts#L1-L12)
- [shared/src/logging/index.ts:1-13](file://packages/shared/src/logging/index.ts#L1-L13)
- [shared/src/logging/structured-logger.ts:1-20](file://packages/shared/src/logging/structured-logger.ts#L1-L20)
- [shared/src/logging/disk-transport.ts:140-227](file://packages/shared/src/logging/disk-transport.ts#L140-L227)
- [shared/src/metrics-proxy.ts:1-117](file://packages/shared/src/metrics-proxy.ts#L1-L117)

### 耦合特征

- 会话契约对外无内部依赖，只被运行时和上层模块消费，符合“共享协议”定位。
- 结构化日志器的 disk 传输是单向依赖，`structured-logger` 只引入 `DiskLogTransport` 类型，实际工厂在另一个文件。
- `redact-log-secret.ts` 不参与 pino 流水线，它是独立的脱敏工具，供错误、BYOK 与诊断产出复用。
- 指标客户端通过 `MetricsBatchReporter` 解耦实际发送方式，从而支持 mock、`reportMetric` 回调与 HTTP reporter。

### 潜在耦合风险

- `normalizeConversationSessionTitle` 把超限 title 转为 `undefined`，下游若假定 `title` 一定存在字符串，就会读到 `undefined` 或 `null`。
- 指标标签的排序与去重发生在 `normalizeLabels`，新增 label 后需确认序列化顺序不会影响下游聚合。
- carry-over 模式中，服务端在 timeout 之后仍返回成功的请求会被再次发送，`non_retryable_status` 与 `series_limit` 两类 dropped points 也可能被重复计数。
- `maxSeries` 是全局上限，新增高基数 label 会快速耗尽配额，导致后续该 name 的全部 series 被拒绝并打印错误。

## 性能考虑

**日志写入**

磁盘传输使用单个 promise chain 串行写相同 transport 的所有块，保证同一 transport 内行顺序，但不会阻塞调用线程。写入成功后才更新 `currentSize`，内部分片滚动后立即 `scheduleSweep`，使 `maxTotalBytes` 在繁忙小时内也能尽快回收旧文件。

retention sweep 在独立 microtask 中运行，不与 write chain 链接，因此慢扫描不会增加日志行延迟；`sweepQueued` 可把多次触发合并为一次。默认 7 天、512 MiB 总字节、50 MiB 单文件都是为长时间运行的本地 runtime 设计的上限。

**指标上报**

- 指标采集是 O(1) per call，`gauge` 直接 set Map，counter/histogram 合并已有 key，bucket 遍历只经过声明的桶个数。
- `flushWhenFull` 有三次短路保护：collector 已在执行、已有 flush pending、carry-over 仍处于 backoff。这样可以避免“每个 point 发一次”的广播式刷新，也不会造成无限重传。
- `takeSnapshot` 结束后清空 counters 与 histograms，避免同一 series 被两次上报；gauge 只有开启 `stickyGauge` 时才保持。
- retry buffer 的驱逐是从队头开始淘汰最老批次，所以长时离线后内存增长上限为 `maxRetryBatches × maxBatchSize` 个点，而不是无限堆积。

**建议**

- 高频指标应避免把会话 id、时间戳或 request id 作为 label；如需追踪链路，应走日志 traceId 字段。
- 直方图桶数量应保持稳定，`normalizeBuckets` 会去重并排序，但频繁变化的 bucket 列表会创建新 series key。
- 如果宿主 `reportMetric` 是异步操作，应在外部加并发或背压保护，避免每个 point 单独创建微任务堆积。

[本节为通用指导，不直接分析具体代码行]

## 故障排查指南

| 现象 | 可能原因 | 排查位置 |
|---|---|---|
| 磁盘日志未产生 | `dir` 创建失败被吞进 `onError`，随后每次写都会再次调用；或未调用 `close()` | `ensureDir` 与 `write` catch 分支 |
| 日志缺失几行 | `close()` 后仍在 `write`；或者 `flush()` 之后又提交的新写入会静默丢弃 | `close/idle closed` 分支 |
| 单文件大小超过预期 | 单行日志长度超过 `maxBytesPerFile` 时不被切分，宁可整行落地 | `rotateFor` 内 `currentSize === 0` 豁免 |
| 旧日志未被清理 | retention sweep 被 `readdir` 失败跳过；单个 `unlink` 失败通过 `onError` 传播 | `runRetentionSweep` |
| 日志含 ANSI 颜色，上传扫描器无法识别 ERROR | 写入磁盘前已 `stripAnsi`，问题通常来自 custom destination | `stripAnsi`、`isolateLoggerDestination` |
| traceId 未出现在日志 | 首个参数不是 `{ traceId }` 且不带 `ctx`，或者 traceId 非字符串 | `isContextObject`、`wrapTraceContextLogger` |
| token 未被遮蔽 | key 不是 `SENSITIVE_KEYS` 精确集合成员，也不以敏感后缀结尾 | `isSecretKey` |
| 指标被丢弃但不报错 | `onError` 未被设置，或被 `throwToOnErrorHandler` 前的分支吞掉 | `validateAndMergeLabels`、`carriedKeys` 溢出分支 |
| 指标反复上报 | carry-over 收到 timeout 后的成功响应；或服务端只处理了首次 | `sendCarryingOver` 与 `CARRY_OVER_RETRY_STATUSES` |
| metric name 校验失败 | 不符合 `^[a-zA-Z_:][a-zA-Z0-9_:]*$` | `METRIC_NAME_RE` |

**章节来源**

- [shared/src/logging/structured-logger.ts:125-216](file://packages/shared/src/logging/structured-logger.ts#L125-L216)
- [shared/src/logging/disk-transport.ts:140-300](file://packages/shared/src/logging/disk-transport.ts#L140-L300)
- [shared/src/logging/disk-transport.ts:340-427](file://packages/shared/src/logging/disk-transport.ts#L340-L427)
- [shared/src/logging/redact-log-secret.ts:55-215](file://packages/shared/src/logging/redact-log-secret.ts#L55-L215)
- [shared/src/metrics-proxy.ts:217-305](file://packages/shared/src/metrics-proxy.ts#L217-L305)
- [shared/src/metrics-proxy.ts:720-860](file://packages/shared/src/metrics-proxy.ts#L720-L860)

## 结论

conversation-contract、structured logging 与 metrics proxy 分别承担了“会话契约”“诊断日志”“运行期指标”的职责：

- 会话契约是共享的不变量。`ConversationSource`、`ConversationSessionKind`、`ConversationSessionStatus`、`TRUSTED_LEGACY_IM_ROOT_PURPOSE_MARKER`、`ConversationModelThinkingSelection`、`ConversationModelThinkingBudgets`、`ConversationTaskModelSelection`、`hasConversationTaskModelSelection`、`SESSION_TITLE_MAX_UNICODE_LENGTH`、`normalizeConversationSessionTitle`、`ConversationRunLocation`、`ConversationRunLocationRequest` 和 `ConversationSession` 定义了本地运行时、thread-goal、review、background-task、channel 以及 miniapp 的共同数据边界；`ProcessLocalContext` 与 `ProcessLocalStreamResult` 则把进程内流式会话帧与网络身份解耦。
- 结构化日志通过 `createStructuredLogger` + `wrapTraceContextLogger` 统一 `source` 与 `traceId`，再通过 `createDiskLogTransport` 按本地时间的 `YYYYMMDDHH` 进行小时轮转，并用 `MAX_REDACTION_DEPTH=8`、`REDACTED = '***'`、命名键白名单与多组正则抑制密钥外泄。
- 指标代理在进程侧缓存 series，用 `maxBatchSize` 分组，用 `maxSeries` 防止基爆炸，用 `maxCarryOverSeries`、`maxRetryBatches`、`maxRetryMetrics`、`maxAttempts` 限制失败期间的内存，最后以 `metrics_client_dropped_points_total` 反身报告丢弃情况。

在部署形态上，Electron、CLI 与 embedded local runtime 共享这些类型；在通信形态上，它们通过 `MetricsBatchReporter` 或 HTTP POST 把本地聚合结果交给远端；在诊断形态上，pino 日志、ANSI 剥离、小时分片与 `redactErrorForLog` 共同保证上传的产物可用且不泄漏凭据。

[本节为总结性内容，不直接分析具体代码行]

## 附录：兼容性检查清单

新增遥测指标或会话字段后，应按下列逐项验证。

### 新增会话字段

| 检查项 | 理由 |
|---|---|
| 字段是否应加入 `ConversationSession` 联合类型 | 该字段会被 API 响应、list 查询、record service 读写和 V1 兼容层共同看到。 |
| 字段是否应保持 optional | 历史 session 行不一定有值，新增 optional 字段通常是安全兼容。 |
| 是否需要 `has...` 判空辅助函数 | 类似 `hasConversationTaskModelSelection`，Empty selection 不应改变运行时选择语义。 |
| 字符串是否加长度规范 | 新增人类可读字符串应考虑 `SESSION_TITLE_MAX_UNICODE_LENGTH` 风格的上限。 |
| 是否存在新旧值共存场景 | 若新增 enum 取值，应确认默认分支和数据库 codec 能否处理旧值。 |
| 是否涉及 workspace / runLocation | `ConversationRunLocationRequest` 与 `runLocation` 互斥，变更会影响工作树创建路径。 |
| 是否影响 query/session-store/read-only 链路 | 字段若用于筛选，应同步检查 `includePurposePrefix`、`includeSessionKinds`、`excludeSessionKinds` 及 store 字段映射。 |
| 是否影响 V1 兼容层 | `v1-conversation-compat` 会从旧表读出新字段，新增必需转换逻辑前应保留 undefined 容错。 |

**章节来源**

- [conversation-contract/src/index.ts:1-200](file://packages/agent-modules/conversation-contract/src/index.ts#L1-L200)

### 新增遥测指标

| 检查项 | 理由 |
|---|---|
| metric name 是否匹配 `^[a-zA-Z_:][a-zA-Z0-9_:]*$` | 非法 name 会直接走 `onError`，不会进入 series 计数。 |
| labels 是否为低基数稳定字符串 | label key/value 参与 series key 计算，高基数会迅速触碰 `maxSeries`。 |
| label 值长度是否不超过 `maxLabelValueLength` | 超限会以 “too many label keys / exceeding max length” 形式失败。 |
| 是否正确选择 counter、gauge 或 histogram | 三种类型的 snapshot 结构和 putBack 合并规则不同。 |
| 是否设置合理 `maxSeries` / `maxBatchSize` / `defaultLabels` | 默认值分别是 50 000、1000、5000 毫秒。 |
| 生产环境应选择哪种 delivery | 桌面端 carry-over 有指数退避和 drop 指标；server 侧重试模式有限 `maxAttempts`。 |
| 是否记录了 `onError` | 系列超限、buffer 超限和 carry-over 放弃都需要宿主记录脱敏摘要。 |
| 是否统计 `metrics_client_dropped_points_total` | 这是发现 silent 丢弃的唯一可靠指标。 |
| `createDesktopReporter` 的目标域是否正确 | 默认 domain 按 `isEn`/`isProd`/`isStaging`/`isDev` 变化。 |
| `reportMetric` 是否是异步热点 | 如果是，应在外部控制并发，避免点到报表的锁竞争。 |

**章节来源**

- [shared/src/metrics-proxy.ts:1-117](file://packages/shared/src/metrics-proxy.ts#L1-L117)
- [shared/src/metrics-proxy.ts:443-535](file://packages/shared/src/metrics-proxy.ts#L443-L535)
- [shared/src/metrics-proxy.ts:720-860](file://packages/shared/src/metrics-proxy.ts#L720-L860)
- [shared/src/metrics-proxy.ts:880-1021](file://packages/shared/src/metrics-proxy.ts#L880-L1021)

### 新增日志功能

| 检查项 | 理由 |
|---|---|
| 是否应先执行 `redactSecretValue` 或 `redactSecretText` | 任何离开进程的 text 都可能携带 token、header、config 明文。 |
| 异常投影是否使用 `redactErrorForLog` | 不要直接把 `JSON.stringify(error)` 写入日志。 |
| 新增敏感 key 名称时要同步更新键集合与 suffix 列表 | 固定词汇表是各 arm 不漂移的关键。 |
| 对象深度是否控制在 8 以内 | 深层结构会显示 `[truncated]`，避免意外泄露大字典。 |
| 新增磁盘输出时是否提供 `dir` | 无效 prefix、`<= 0` 的 `maxBytesPerFile`、`maxTotalBytes`、`retentionMs` 会在 factory 阶段抛错。 |
| 是否在退出前调用 `flush()` 与 `close()` | 未 flush 的内容不会进入上传包；未 close 的 stream 可能丢失最后几条。 |
| 是否把 ANSI colorized 文本写进磁盘 | `stripAnsi` 已处理，但若绕过 `structured-logger` 直接写磁盘文件，颜色不会被移除。 |
| 是否误用了 `now` clock hook | 测试中会注入可变时钟，生产不要传入固定时钟，否则 rotation 永不推进。 |
| 日志行数峰值是否符合 50 MiB/小时、512 MiB 总计 | 突发流量会使同一小时产生多个 `.N.log`，仍需依靠 total cap。 |

**章节来源**

- [shared/src/logging/redact-log-secret.ts:1-242](file://packages/shared/src/logging/redact-log-secret.ts#L1-L242)
- [shared/src/logging/disk-transport.ts:120-200](file://packages/shared/src/logging/disk-transport.ts#L120-L200)
- [shared/src/logging/disk-transport.ts:227-300](file://packages/shared/src/logging/disk-transport.ts#L227-L300)