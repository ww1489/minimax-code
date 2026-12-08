# @mavis/shared 常量与工具

<cite>
**本文档引用的文件**
- [packages/shared/src/index.ts](file://packages/shared/src/index.ts)
- [packages/shared/package.json](file://packages/shared/package.json)
- [packages/shared/src/memory-limits.ts](file://packages/shared/src/memory-limits.ts)
- [packages/shared/src/base64.ts](file://packages/shared/src/base64.ts)
- [packages/shared/src/bounded-json-stringify.ts](file://packages/shared/src/bounded-json-stringify.ts)
- [packages/shared/src/image-dimensions.ts](file://packages/shared/src/image-dimensions.ts)
- [packages/shared/src/hard-link-support.ts](file://packages/shared/src/hard-link-support.ts)
- [packages/shared/src/windows-file-system.ts](file://packages/shared/src/windows-file-system.ts)
- [packages/shared/src/next-step.ts](file://packages/shared/src/next-step.ts)
- [packages/shared/src/keyed-operation-lane.ts](file://packages/shared/src/keyed-operation-lane.ts)
- [packages/shared/src/thinking-effort.ts](file://packages/shared/src/thinking-effort.ts)
- [packages/shared/src/watch-interval.ts](file://packages/shared/src/watch-interval.ts)
- [packages/shared/src/mavis-tags.ts](file://packages/shared/src/mavis-tags.ts)
- [packages/shared/src/navigation-text.ts](file://packages/shared/src/navigation-text.ts)
- [packages/shared/src/llm-retry-event.ts](file://packages/shared/src/llm-retry-event.ts)
- [packages/shared/src/global-events.ts](file://packages/shared/src/global-events.ts)
- [packages/shared/src/cron-purpose.ts](file://packages/shared/src/cron-purpose.ts)
- [packages/shared/src/queued-message-wrapper.ts](file://packages/shared/src/queued-message-wrapper.ts)
- [packages/shared/src/queued-message-source.ts](file://packages/shared/src/queued-message-source.ts)
- [packages/shared/src/platform-error-codes.ts](file://packages/shared/src/platform-error-codes.ts)
- [packages/shared/src/product-build-identity.ts](file://packages/shared/src/product-build-identity.ts)
- [packages/shared/src/browser-manifest.ts](file://packages/shared/src/browser-manifest.ts)
- [packages/shared/src/plugin-skill-name.ts](file://packages/shared/src/plugin-skill-name.ts)
- [packages/shared/src/fetched-web-sources.ts](file://packages/shared/src/fetched-web-sources.ts)
- [packages/shared/src/sensitive-paths.ts](file://packages/shared/src/sensitive-paths.ts)
- [packages/shared/src/session-handoff-sensitive-path.ts](file://packages/shared/src/session-handoff-sensitive-path.ts)
- [packages/shared/src/storage-cleanup.ts](file://packages/shared/src/storage-cleanup.ts)
- [packages/local-runtime-v2/src/service/model-system/connector/handlers/provider-request.ts](file://packages/local-runtime-v2/src/service/model-system/connector/handlers/provider-request.ts)
- [packages/local-runtime-v2/src/service/turn-system/lifecycle/session-turn-deletion.ts](file://packages/local-runtime-v2/src/service/turn-system/lifecycle/session-turn-deletion.ts)
- [packages/tui/src/update/service.ts](file://packages/tui/src/update/service.ts)
- [packages/tui/src/auth/storage.ts](file://packages/tui/src/auth/storage.ts)
- [packages/agent-core/src/index.ts](file://packages/agent-core/src/index.ts)
</cite>

## 目录

1. [简介](#简介)
2. [包结构与导出入口](#包结构与导出入口)
3. [核心模块职责分类](#核心模块职责分类)
4. [架构总览](#架构总览)
5. [详细模块分析](#详细模块分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [常见误用与陷阱](#常见误用与陷阱)
9. [新增 shared 工具的规范](#新增-shared-工具的规范)
10. [结论](#结论)

## 简介

`@mavis/shared` 是 MiniMax Code 的跨运行时共享层。它把 daemon、local runtime、cloud runtime、tui、agent-core 等宿主都需要的常量、边界约束、格式契约和平台无关工具集中在一个发布包中，避免各进程各自实现相同的规则。

它的职责边界可以用一句话概括：**共享值优先于实现**。例如 `memory-limits.ts` 只描述内存预算；`mavis-tags.ts` 只描述标签正则；`platform-error-codes.ts` 只定义后端错误码。真正发起文件系统写入的是 TUI 或 local-runtime-v2，但它们通过共享工具拿到统一的失败语义。

## 包结构与导出入口

包的 TypeScript 入口是 `index.ts`，它会重新导出内存限制、产品构建标识、键控操作通道、会话 LLM 重试事件、浏览器清单、Mavis 标签、watch interval、排队消息包装器、定时任务用途、日志与指标代理等类型与函数。同时，`package.json` 使用路径子包（subpath）形式显式声明独立可导入模块，如 `@mavis/shared/mavis-tags`、`@mavis/shared/llm-retry-event`、`@mavis/shared/keyed-operation-lane` 等。

这意味着消费方有两种选择：

| 方式 | 示例含义 | 适用场景 |
|---|---|---|
| 从默认入口导入 | `import { ... } from '@mavis/shared'` | 常用常量与基础工具一次性引入 |
| 从路径子包导入 | `import { KeyedOperationLane } from '@mavis/shared/keyed-operation-lane'` | 仅需单一小模块，且需要显式暴露路径别名 |

```mermaid
graph TB
    Entry["默认导出入口 index.ts"]
    Subpaths["路径子包 package.json"]
    Consumers["本地运行时 v2<br/>TUI<br/>Agent Core"]
    IndexExports["索引重导出"]
    SourceFiles["src/*.ts 实现文件"]

    Consumers --> Entry
    Consumers --> Subpaths
    Entry --> IndexExports
    IndexExports --> SourceFiles
    Subpaths --> SourceFiles
```

[该图展示包导出的两条路径与消费方之间的关系，属于包级结构说明，不直接映射具体代码逻辑]

**本节来源**
- [packages/shared/src/index.ts:1-200](file://packages/shared/src/index.ts#L1-L200)
- [packages/shared/package.json:1-120](file://packages/shared/package.json#L1-L120)

## 核心模块职责分类

共享包可以按职责分为九类：内存限制、字符串与 JSON 处理、图像处理、文件系统能力探测、流程控制、提示词工程、会话与遥测、构建与插件、安全与存储。下表列出每类包含的主要文件和对外行为。

| 分类 | 主要文件 | 关键职责 |
|---|---|---|
| 内存限制 | `memory-limits.ts` | 定义 MEMORY.md、daily digest、topic file、cleanup 触发阈值的字节与字符预算 |
| 字符串与 JSON 处理 | `base64.ts`、`bounded-json-stringify.ts` | base64 零中间列表解码、带上限与敏感字段遮蔽的 JSON 序列化 |
| 图像处理 | `image-dimensions.ts` | 从前 N 字节解析 PNG、JPEG、GIF、WebP 宽高 |
| 文件系统能力探测 | `hard-link-support.ts`、`windows-file-system.ts` | 硬链接支持错误语义与 Windows 文件错误重试 |
| 流程控制 | `keyed-operation-lane.ts`、`next-step.ts` | 同键串行队列、下一步卡片校验与裁剪 |
| 提示词工程 | `thinking-effort.ts`、`watch-interval.ts`、`mavis-tags.ts`、`navigation-text.ts`、`llm-retry-event.ts` | 思考强度排序、观察间隔解析、owner 标签剥离、导航文本投影、LLM 重试事件结构 |
| 会话与遥测 | `global-events.ts`、`cron-purpose.ts`、`queued-message-wrapper.ts`、`queued-message-source.ts`、`platform-error-codes.ts` | 全局事件类型、Cron 会话用途、中 turn 用户注入、IM 路由聚合、平台拒绝码 |
| 构建与插件 | `product-build-identity.ts`、`browser-manifest.ts`、`plugin-skill-name.ts` | 构建环境解析、原生消息清单、插件 Skill 运行期命名 |
| 安全与存储 | `fetched-web-sources.ts`、`sensitive-paths.ts`、`storage-cleanup.ts`、`session-handoff-sensitive-path.ts` | Web 引用收集、VCS 与密钥匹配、存储清理策略、会话交接敏感路径检测 |

**本节来源**
- [packages/shared/src/index.ts:1-200](file://packages/shared/src/index.ts#L1-L200)
- [packages/shared/package.json:1-120](file://packages/shared/package.json#L1-L120)

## 架构总览

shared 层本身不参与业务请求循环，它被上层消费为“值 + 确定性转换”。下图展示它与典型宿主之间的调用方向。

```mermaid
graph TB
    Shared["@mavis/shared"]
    LocalRuntimeV2["本地运行时 v2"]
    Tui["终端界面 TUI"]
    AgentCore["Agent Core"]
    Config["配置子系统"]

    LocalRuntimeV2 --> Shared
    Tui --> Shared
    AgentCore --> Shared
    Config --> Shared

    Shared -- "提供" --> MemoryLimits["内存预算常量"]
    Shared -- "提供" --> BoundedJson["上限 JSON"]
    Shared -- "提供" --> ImageDims["图片尺寸"]
    Shared -- "提供" --> FileSystem["Windows 重试与硬链接错误"]
    Shared -- "提供" --> MavisTags["Owner 标签"]
    Shared -- "提供" --> QueuedMessage["排队用户消息"]
    Shared -- "提供" --> GlobalEvents["全局事件契约"]
```

[该图为架构示意，展示共享层的输入输出方向，不直接对应单文件实现]

## 详细模块分析

### 内存限制

`memory-limits.ts` 定义了三层内存模型。热层 `MEMORY.md` 有软目标 `15 KB`，强制上限 `20 KB`，并在达到 `18 KB` 时提前触发一次 cleanup；tail 与 summary 分别有 `10 KB` 和 `4 KB` 的注入字符预算。daily 摘要最多保留 60 天，每个 agent 最多 10 个 topic 文件，单个 topic 最多 `30 KB`。

| 常量 | 值语义 | 影响范围 |
|---|---|---|
| `MEMORY_SOFT_LIMIT_BYTES` | `15 KB` | 热层推荐清理起点 |
| `MEMORY_HARD_LIMIT_BYTES` | `20 KB` | 热层立即清理阈值 |
| `MEMORY_CLEANUP_TRIGGER_BYTES` | `18 KB` | append 后主动调度清理 |
| `MEMORY_INJECTION_CAP_CHARS` | 已废弃，现为硬极限 | 外部兼容 |
| `MEMORY_SUMMARY_INJECTION_CAP_CHARS` | `4 KB` | summary 注入预算 |
| `MEMORY_TAIL_INJECTION_CAP_CHARS` | `10 KB` | tail 注入预算 |
| `DAILY_RECENT_CAP_CHARS` | `10 KB` | 近期 daily 注入预算 |
| `MAX_TOPIC_FILES` | `10` | topic 数量上限 |
| `MAX_TOPIC_FILE_BYTES` | `30 KB` | 单个 topic 上限 |
| `DAILY_DIGEST_TTL_DAYS` | `60` | daily 归档 TTL |
| `CLEANUP_DEDUP_WINDOW_MS` | `24 h` | 同 agent 清理去抖 |
| `MEMORY_CLEANUP_MIN_BYTES` | `10 KB` | 小于此值不再跑清理 |

典型调用方式是 memory prompt composer 读取这些常量决定是否需要压缩或截断尾内容。注意 `MEMORY_CONTEXT_CAP_CHARS` 与 `MEMORY_TOOL_OUTPUT_MAX_BYTES` 虽然也是内存预算，但它们面向 context 与 tool output，不应被误认为 system prompt 的 hard limit。

**本节来源**
- [packages/shared/src/memory-limits.ts:1-71](file://packages/shared/src/memory-limits.ts#L1-L71)

### 字符串与 JSON 处理

`base64.ts` 仅提供 `decodeBase64Bytes(content): Uint8Array<ArrayBuffer>`。注释明确说明这是为了避免 `Uint8Array.from(string)` 在 Node 引擎中产生的逐字符临时数组；实现使用 `atob` 后再拷贝成 `Uint8Array`。若传入非标准 base64，底层 `atob` 会抛出，调用方应将其视为解码错误。

`bounded-json-stringify.ts` 提供三项能力：

1. `maxBytes` 必须是非负安全整数，否则抛出 `RangeError`。
2. 返回类型为 `BoundedJsonStringifyResult`，可能是 `success`、`limit_exceeded`、`error`。
3. `isSensitiveFieldKey` 可对键做判定并替换为 `redactedValue`，默认 `[REDACTED]`。

它的内部 `jsonStringByteLength` 是按 UTF-8 字节逐个计算转义、控制字符、surrogate pair、CJK 等长度的，因此返回结果符合 `Buffer.byteLength(json, 'utf8')` 的一致性预期，不会只按 JavaScript 字符串长度估算。

| 选项 | 类型 | 默认语义 |
|---|---|---|
| `maxBytes` | 非负安全整数 | 必填；非法则抛 `RangeError` |
| `isSensitiveFieldKey` | `(key: string) => boolean` | 可选；命中后替换值 |
| `redactedValue` | 字符串 | 默认 `[REDACTED]` |
| `maskString` | `(value: string) => string` | 仅对字符串调用 |

返回值语义是重点：当整个序列化体超过预算时，仍可能返回成功状态，因为 `JSON.stringify` 已经产生完整字符串，随后才由 `sizeBytes > maxBytes` 检查拦截。这意味着“成功”并不保证 `json` 一定不超过预算——实际更常见的保护发生在 replacer 预测量阶段，而最终兜底检查负责捕获边界情况并返回 `limit_exceeded`。调用方不能假定 `status === 'success'` 就永远安全。

**本节来源**
- [packages/shared/src/base64.ts:1-7](file://packages/shared/src/base64.ts#L1-L7)
- [packages/shared/src/bounded-json-stringify.ts:1-171](file://packages/shared/src/bounded-json-stringify.ts#L1-L171)

### 图像处理

`image-dimensions.ts` 的入口是 `parseImageDimensionsFromBytes(bytes: Uint8Array): ImageDimensions | undefined`。它只读取文件前缀，并按 PNG → JPEG → GIF → WebP 顺序尝试解析，任一成功即返回宽高，全部失败则返回 `undefined`。

常量 `IMAGE_DIMENSION_HEADER_BYTES = 96 KB` 表示解析所用的最大头字节预算。所有维度先经过 `normalizeDimensions`，要求 `width` 和 `height` 为有限正数，并且不超过 `MAX_MEDIA_DIMENSION = 1_000_000`。这个上限用于防御恶意或非图像数据造成的异常分辨率。

JPEG 路径扫描 marker，排除 SOI、EOI 及一组 standalone marker，遇到 SOF 才读宽高。WebP 分支区分 VP8、VP8L、VP8X。GIF 只识别 `GIF87a` 与 `GIF89a`。PNG 固定查找 IHDR 段起始位置。

需要注意该函数没有 IO：它只接受已读取的字节切片。若调用方传入大缓冲但只用了部分，仍需自行控制字节长度；函数不会对入参做一次额外深拷贝，也不会限制超出 `96 KB` 后的继续扫描。

**本节来源**
- [packages/shared/src/image-dimensions.ts:1-161](file://packages/shared/src/image-dimensions.ts#L1-L161)

### 文件系统能力探测

#### 硬链接支持

`hard-link-support.ts` 的核心是 `HARD_LINK_UNSUPPORTED_ERROR_CODE = 'HARD_LINK_UNSUPPORTED'` 以及 `HardLinkUnsupportedError`。构造函数会把文件系统拒绝的原因写入 `directoryPath`、`linkErrorCode`，并在 message 中提示可用文件系统：NTFS、APFS、ext4 可用；FAT32、exFAT 及部分网络盘不可用。

错误判断走 `isHardLinkUnsupportedError(error)`，靠 `error.code` 是否为稳定字符串来识别，而不是比较 message。这一点很关键：message 面向展示，code 面向产品与 CLI 文案分发。

```mermaid
flowchart TD
    Start["写入新数据文件"] --> Probe["在同一目录尝试创建硬链接"]
    Probe --> Supported{"是否成功？"}
    Supported -->|"是"| Publish["原子发布数据"]
    Supported -->|"否"| Inspect["提取 error.code"]
    Inspect --> Raise["抛出 HardLinkUnsupportedError"]
    Raise --> Caller["上层统一转换为平台错误提示"]
```

**图表来源**
- [packages/shared/src/hard-link-support.ts:1-52](file://packages/shared/src/hard-link-support.ts#L1-L52)

#### Windows 文件错误重试

`windows-file-system.ts` 提供两个导出：

- `retryWindowsFileSystemOperation<T>(operation, options?)`
- `isRetryableWindowsFileError(error, platform = process.platform)`

默认重试次数为 `4`，基础延迟为 `50 ms`，实际等待为 `delayMs * (attempt + 1)`。可选项包括 `platform`、`retries`、`retryDelayMs` 和 `wait`。`wait` 默认同步阻塞，使用 `Atomics.wait`；测试或测试环境可通过自定义 `wait` 避免真实挂起。

只有 `EACCES`、`EBUSY`、`EPERM` 三者之一才被视为可重试；其他平台直接返回 `false`。注意该模块**只做重试**，不会判断“应该重试的业务前提”，所以调用方应先确认是幂等读写再包裹。

```mermaid
sequenceDiagram
    participant Consumer as "调用方"
    participant Wrapper as "retryWindowsFileSystemOperation"
    participant Operation as "operation()"

    Consumer->>Wrapper: 执行文件操作
    Wrapper->>Operation: 调用 operation()
    Operation-->>Wrapper: 成功返回
    Wrapper-->>Consumer: 返回结果
    Note over Wrapper: 未发生重试

    Consumer->>Wrapper: 执行文件操作
    Wrapper->>Operation: 调用 operation()
    Operation-->>Wrapper: 抛出 EACCES / EBUSY / EPERM
    Wrapper->>Wrapper: wait(50 × attempt)
    alt 仍在重试次数内
        Wrapper->>Operation: 再次调用 operation()
    else 次数耗尽或不匹配
        Wrapper-->>Consumer: 原样抛出错误
    end
```

**图表来源**
- [packages/shared/src/windows-file-system.ts:1-50](file://packages/shared/src/windows-file-system.ts#L1-L50)

**本节来源**
- [packages/shared/src/hard-link-support.ts:1-52](file://packages/shared/src/hard-link-support.ts#L1-L52)
- [packages/shared/src/windows-file-system.ts:1-50](file://packages/shared/src/windows-file-system.ts#L1-L50)

### 流程控制

#### 键控操作通道

`keyed-operation-lane.ts` 提供 `KeyedOperationLane<Key>`，它按 key 维护队列尾 Promise。任何 `run(key, operation)` 都会：

1. 找到当前 key 的尾部 Promise；
2. 把新 gate 挂到其后；
3. 忽略前驱失败，防止后续同 key 操作被污染；
4. release 时移除 map 条目。

这意味着同一 key 的操作串行执行，不同 key 并发执行。它在 `session-turn-deletion.ts` 中被以 `string` 作为 session id 键使用，从而保证同一 session 的删除过程不会被并发覆盖。

```mermaid
classDiagram
    class KeyedOperationLane~Key~ {
        -Map tails
        +acquire(key) Promise~()~
        +run(key, operation) Promise~T~
    }
    class ReleaseGate {
        +release() void
    }
    KeyedOperationLane --> ReleaseGate : "返回释放函数"
```

**图表来源**
- [packages/shared/src/keyed-operation-lane.ts:1-44](file://packages/shared/src/keyed-operation-lane.ts#L1-L44)

#### Next step

`next-step.ts` 负责 wrap-up 步骤卡片的验证、归一化和裁剪。对外公开 `readNextStepCard`、`isNextStepAction`、`breaksAppActionLimits`、`trimNextStepActions`，以及常量系列。

常量方面：

| 常量 | 含义 |
|---|---|
| `NEXT_STEP_APP_ACTIONS` | `commit`、`review_changes`、`new_session`、`archive_session` |
| `NEXT_STEP_ASK_TARGET` | `50`，建议问题长度 |
| `NEXT_STEP_ASK_MAX` | `200`，卡片问题最大长度 |
| `NEXT_STEP_RECAP_MAX` | `96` |
| `NEXT_STEP_MAX_ACTIONS` | `4` |
| `NEXT_STEP_LABEL_MIN` | `2` |
| `NEXT_STEP_LABEL_MAX` | `40` |

`readNextStepCard` 接收 `unknown`，既支持对象也支持 JSON 字符串；它丢弃 `isError === true` 的数据、`suppressed === true` 的旧卡、超出 recalc/apk 长度限制的值，以及缺少 `turn_id` 的结构。旧版 `items`、`questions` 卡片会被降级为仅 recap 的可读形态。

`breaksAppActionLimits` 规定：存在 app action 时不允许 `selectionMode === 'multiple'`，不允许 `allowOther === true`，且动作总数不得超过 `2`。这是一个生产者与消费者共用的安全契约，因此 agent-core、local-runtime-v2 都复用同一函数而非各自实现。

**本节来源**
- [packages/shared/src/keyed-operation-lane.ts:1-44](file://packages/shared/src/keyed-operation-lane.ts#L1-L44)
- [packages/shared/src/next-step.ts:1-191](file://packages/shared/src/next-step.ts#L1-L191)

### 提示词工程

#### Thinking effort

`thinking-effort.ts` 提供三个函数：

| 函数 | 返回 | 备注 |
|---|---|---|
| `getKnownThinkingEffortRank(effort)` | `number \| undefined` | 对空白修剪后小写匹配；未知关键词返回 `undefined` |
| `sortThinkingEffortOptions(options)` | `string[]` | 已知项按等级升序排序，未知项保持原相对位置 |
| `normalizeThinkingEffortList(values)` | `string[]` | 过滤非字符串、空白、重复，然后排序 |

已知等级从 `off = 1` 到 `ultra = 9`，其中 `min/minimal/light/low`、`med/medium/normal/standard`、`xhigh/x-high` 是同一等级的同义词。

重要语义是：未知 provider sentinel 或供应商专属名称不被插入排序中的某个固定位置，而是保留原始 slot。这使得上游提供商的 `default`、`recommended`、`auto` 等名称不会被打乱成无意义顺序。

#### Watch interval

`watch-interval.ts` 同时承担“时间单位解析”和“过期 TTL 解析”两种输入。

`parseWatchInterval(input: string): ParsedInterval` 接受：

- `30s`、`5m`、`2h`、`1d`、`1w`
- `1h30m`、`2d12h` 等复合形式
- 含空格的 5 字段 cron 表达式，透传给 croner

它返回 `{ cronExpr, approxSeconds, raw }`。秒以下周期使用 croner 支持的六字段 `*/N * * * * *`，整分钟、整小时、整天使用星号 slash 形式。混合周期会向下舍入到分钟或小时，宁可少触发也不静默丢 tick。

`parseSelfReminderTtl(input?: string, nowMs: number): ParsedTtl` 还支持 `'never'`，返回 `seconds: null` 和 `expiresAtMs: null`。超过 `MAX_SELF_REMINDER_TTL_SECONDS = 30 天` 或低于 1 秒都会抛错。

| 常量 | 值 | 语义 |
|---|---|---|
| `MAX_SELF_REMINDER_TTL_SECONDS` | `30 × 86400` | 守护进程允许的最大 TTL |
| `DEFAULT_SELF_REMINDER_TTL_SECONDS` | `14 × 86400` | 省略 TTL 时的默认值 |
| `TTL_NEVER` | `'never'` | 永不过期哨兵 |

#### Mavis 标签

`mavis-tags.ts` 是整个系统的 owner 标签唯一真相源。它定义了两套行为：

| 标签 | 正则 | 对外可见性 |
|---|---|---|
| `<mavis-thinking>` | `MAVIS_THINKING_BLOCK_RE` | 完全移除 |
| `<mavis-progress>` | `MAVIS_PROGRESS_BLOCK_RE` | 去除标签，保留 inner text |

导出工具如下：

| 符号 | 作用 |
|---|---|
| `stripMavisThinkingTags` | 删除 thinking block 并 trim |
| `stripMavisProgressTags` | 删除 progress 标签，inner text 转为普通文本 |
| `extractVisibleContent` | thinking 完全移除 + progress 展开后的最终可见内容 |
| `isThinkingOrProgressOnly` | 去除两类内容后为空则视为无需提醒 |
| `isThinkingOnlyContent` | 已废弃；仅按 thinking 判定 |
| `containsMavisThinkingBlock` | 不含 `.test` 副作用的安全检查 |
| `containsMavisProgressBlock` | 同上 |
| `containsMavisPairedBlock` | 任意 `<mavis-*>` 配对块检测 |
| `stripMavisTagsForIm` | IM 出站全量 strip，包括嵌套 |
| `MAVIS_INNERMOST_PAIRED_BLOCK_RE` | 按内层向外剥除的同族配对块正则 |

关于正则，文档特别强调：

- 两组主标签都是 `giu`：case-insensitive、dotall、unicode。
- `MAVIS_PROGRESS_BLOCK_RE` 是 global regex，直接使用 `.test()` 会改变 `lastIndex`，从而产生“第一次 true、第二次 false”的假象。因此官方模式是使用 `match()` 的 `contains*` 函数。
- `MAVIS_INNERMOST_PAIRED_BLOCK_RE` 用反向引用 `\1` 保证同名配对，并用负前瞻阻止同一族内层开启符落入外层，配合 `stripMavisTagsForIm` 的 fixed-point 循环剥离多层嵌套。

**本节来源**
- [packages/shared/src/thinking-effort.ts:1-72](file://packages/shared/src/thinking-effort.ts#L1-L72)
- [packages/shared/src/watch-interval.ts:1-200](file://packages/shared/src/watch-interval.ts#L1-L200)
- [packages/shared/src/mavis-tags.ts:1-182](file://packages/shared/src/mavis-tags.ts#L1-L182)

#### Navigation text

`navigation-text.ts` 提供 `toNavigationPlainText(content?): string`。它会：

1. 取出 `<user-provided-context>`、`<mavis-chat-context>`、`<html-selection-context>` 三类上下文中的人类可读评论；
2. 跳过传输上下文标记行；
3. 剥离大量协议内标签，如 `agent-message`、`system-reminder`、`permission-ask`、`mavis-thinking` 等；
4. 剥离 `<media>` 自关闭标签；
5. 将 Markdown 精简为纯文本；
6. 先把用户评论拼接在前，再把剩余正文补在后面；
7. 空白归一化为单个 ASCII 空格，并最终 trim。

这个函数用于生成历史跳转、搜索预览、消息列表摘要等“人类可读标题”，因此它对 `<mavis-thinking>` 这类标签的处理不是简单剥离，而是连同协议包装一起清空，避免在导航文案里出现调试片段。

**本节来源**
- [packages/shared/src/navigation-text.ts:1-134](file://packages/shared/src/navigation-text.ts#L1-L134)

#### LLM retry event

`llm-retry-event.ts` 只导出类型与 `SESSION_LLM_RETRY_EVENT_TYPE = 'session.llm_retry'`。类型设计围绕一次重试的生命周期：

| 字段 | 类型 | 含义 |
|---|---|---|
| `schemaVersion` | `1` | 事件版本 |
| `sessionId` | `string` | 所属会话 |
| `turnId` | `string` | 调用所在轮次 |
| `callId` | `string` | 单次 LLM 调用 ID |
| `scope` | `'agent' \| 'compaction' \| 'title' \| 'archive-title'` | 重试范围 |
| `status` | `'waiting' \| 'recovered' \| 'exhausted' \| 'cancelled'` | 重试状态 |
| `retryAttempt` | `number` | 第几次重试 |
| `maxRetries` | `number` | 最大重试 |
| `requestAttempt` | `number` | 底层请求次数 |
| `delayMs` | `number?` | 退避时长 |
| `nextRetryAtMs` | `number?` | 下次重试时刻 |
| `waitingFor` | `'network'?` | 设备离线等待 |
| `error.reason` | `LLMMetricErrorKind` | 原因 |
| `error.code` | `number?` | 底层 HTTP 码 |
| `error.message` | `string` | 人类可读信息 |
| `error.providerId` | `string?` | 用户自定义提供者时携带 |

值得注意的是 `providerId` 只对自定义提供者填写；MiniMax 内置路由不提供，这样客户端可以只在 Runtime 明确指示时才归因给第三方。

**本节来源**
- [packages/shared/src/llm-retry-event.ts:1-40](file://packages/shared/src/llm-retry-event.ts#L1-L40)

### 会话与遥测

#### Global events

`global-events.ts` 通过常量数组集中声明合法事件名，并把类型写成 `GlobalEventType = keyof GlobalEventPayloadMap`。这种方式比单纯枚举字符串更安全：新事件名必须在 payload map 中有定义，否则会编译报错。

当前包括 agent、session、queue、compaction、permission、questionnaire、turn、notification、content rotation、thread goal、workspace、subagent、mcp auth、content review 等生命周期事件。payload map 还承载 `SessionStartSource`、`SessionTerminalPayload`、`CompactionTokenUsage`、`CompactionEventDisplay`、`GlobalMcpAuthState`、`GlobalMcpAuthTarget`、`GlobalThreadGoalStatusReason`、`GlobalThreadGoalWaitReason` 等状态类型。

典型用法是后端 producer 构造 `{ type, payload }`，前端 consumer 对 `type` 做分支；`as const satisfies readonly (keyof GlobalEventPayloadMap)[]` 使枚举数组的类型自动收窄到 payload map 的键集。

#### Cron purpose

`cron-purpose.ts` 维护后台自动化会话的用途前缀和名称格式：

| 符号 | 值或行为 |
|---|---|
| `MEMORY_CLEANUP_CRON_NAME` | `'memory-cleanup'` |
| `CRON_SESSION_PURPOSE_PREFIX` | `'cron:'` |
| `createCronSessionPurpose(agentName, cronName)` | 组成 `cron:<agentName>:<cronName>` |
| `formatCronRunTitle(cronName, _input?)` | 当前返回 cronName |
| `parseCronSessionPurpose(purpose?)` | 反解前缀；不足两段返回 `null` |
| `isLegacyMemoryCleanupTitle(title?)` | 匹配 `Memory cleanup YYYY-MM-DD` |
| `isSelfReminderId(cronId?)` | 匹配 `self-<32 位十六进制>` |
| `SELF_REMINDER_NAME_PREFIX` | `'@self-reminder/'` |
| `isSelfReminderName(name?)` | 前缀匹配 |
| `formatSelfReminderName(reminderId)` | 返回短后缀 `Task follow-up (<后 8 位>)` |

这里的一个易错点是 `parseCronSessionPurpose` 对 `cronName` 做了 `parts.slice(1).join(':')`，意味着 cron 名中可以包含冒号。调用方如果再用冒号分割，就会破坏正确结果。

#### Queued message wrapper

`queued-message-wrapper.ts` 解决“turn 进行中收到用户输入”的问题：把输入放入入站队列，turn 边界处以新的 `role:"user"` 注入，并用 `<queued-user-message source="..." item-id="..." enqueued-at-ms="...">` 包裹，使 LLM 知道内容是 out-of-band 插入。

| 符号 | 签名 | 行为 |
|---|---|---|
| `QUEUED_USER_MESSAGE_TAG` | `'queued-user-message'` | 标签名常量 |
| `escapeQueuedUserMessageTags(text)` | `(text) => string` | HTML 转义嵌入的 open/close 标签 |
| `wrapQueuedMessageText(text, metadata?)` | `(text, meta) => string` | 生成单条 XML 式注入文本 |
| `wrapQueeredMessageBatch(items)` | `(items) => string` | 多条之间以双换行连接 |
| `QueuedMessageMetadata` | 接口 | `source?`、`itemId?`、`enqueuedAtMs?` |

`escapeQueuedUserMessageTags` 只转义 `<` 和 `>`，不碰其余字符，因此 `&`、引号和 Unicode 都保持不变。`escapeAttributeValue` 保守地转义 `&`、`"`、`<`、`>`，供属性写入使用。空输入返回空字符串，便于调用方整体 skip。

#### Queued message source

`queued-message-source.ts` 是批量 draining 后的路由聚合器。规则很简单，但必须与 daemon 保持一致：

1. 如果所有 drained 项 source 都不是 `channel:*`，结果为调用方提供的 fallback，默认 `'api'`。
2. 如果任一项是 channel 源，取 FIFO 中最后一个 channel 项的 `{ source, origin?, inboundContext? }`。
3. 空数组返回 fallback。

| 符号 | 作用 |
|---|---|
| `isChannelSource(source?)` | `source.startsWith('channel:')` |
| `aggregateQueuedSource(items, fallbackSource = 'api')` | 返回纯净三元组 |
| `QueuedItemSourceLike` | `source?`、`origin?`、`inboundContext?` |
| `AggregatedQueuedSource` | `{ source, origin?, inboundContext? }` |

由于它返回的是新生成对象且不抛错，consumer 可直接把 `source` 填充进 `MessageRequest.source`，不必判空。

#### Platform error codes

`platform-error-codes.ts` 目前只有一个常量：`USER_SEND_RESTRICTED_ERROR_CODE = 40320`。它代表“用户被限制发消息”，不是账号封禁。

文档注释明确要求：这类错误码不是模型错误，不应进入 `LLM_ERROR_CODES`。产物端把它写入响应的 `errorCode` 字段，界面与文案层根据数字码处理。新增时应只加数字常量，不要在函数里拼 message。

**本节来源**
- [packages/shared/src/global-events.ts:1-200](file://packages/shared/src/global-events.ts#L1-L200)
- [packages/shared/src/cron-purpose.ts:1-47](file://packages/shared/src/cron-purpose.ts#L1-L47)
- [packages/shared/src/queued-message-wrapper.ts:1-110](file://packages/shared/src/queued-message-wrapper.ts#L1-L110)
- [packages/shared/src/queued-message-source.ts:1-84](file://packages/shared/src/queued-message-source.ts#L1-L84)
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)

### 构建与插件

#### Product build identity

`product-build-identity.ts` 提供构建身份解析：

| 符号 | 类型或行为 |
|---|---|
| `ProductBuildEnvironment` | `'dev' \| 'test' \| 'staging' \| 'prod'` |
| `ProductBuildVariant` | `'standard' \| 'internal' \| 'inside'` |
| `resolveProductBuildIdentity(options?)` | 返回带布尔标志的对象 |
| `normalizeProductBuildEnvironment(buildEnv)` | 标准化环境字符串 |
| `ResolveProductBuildIdentityOptions` | `buildEnv?`、`internalBuild?`、`insideBuild?` |

`normalizeProductBuildEnvironment` 会把 `development` 归一为 `dev`，`production` 归一为 `prod`，其余四个值原样返回；无法识别的值返回 `undefined`，而不是抛错。这使环境变量可以来自 npm 变量、CLI flag 或部署脚本。

`resolveProductBuildIdentity` 会校验 `internalBuild` 和 `insideBuild` 不能同时为 `true`，抛出 Error。构建变体优先级是 `inside > internal > standard`；布尔标志基于 `buildEnv` 和两个 build flag 组合得出。

#### Browser manifest

`browser-manifest.ts` 负责 Chromium 系列浏览器的 NativeMessagingHost 清单。

| 符号 | 作用 |
|---|---|
| `MAVIS_BROWSER_EXTENSION_ID` | 固定 Chrome 扩展 ID |
| `getHostName(profile)` | 生成 `com.mavis.browser_<sanitized_profile>` |
| `generateManifest(opts)` | 产出 `{ name, description, path, type: 'stdio', allowed_origins }` |
| `serializeManifest(manifest)` | 生成末尾带 `\n` 的 JSON 字符串 |
| `getNativeHostDirs(platform = process.platform)` | 按平台返回各浏览器 host 目录 |
| `getManifestFileName(profile)` | 返回 `<host>.json` |
| `getManifestPath(hostDir, profile)` | 返回完整 manifest 路径 |
| `generateHostWrapper(opts)` | 生成 bash 或 bat 包装脚本 |
| `getWindowsRegistryEntries(hostName)` | 返回 HKCU 注册表键路径 |

Windows 上所有 manifest 落在 `LOCALAPPDATA\Mavis\NativeMessagingHosts`，再由 `getWindowsRegistryEntries` 的每个浏览器键指向相同目录。其他平台则分浏览器目录存放。包装脚本会在启动前注入 `MAVIS_PROFILE` 和 `MAVIS_BROWSER_BROKER_SOCKET`。

#### Plugin skill name

`plugin-skill-name.ts` 的 `buildPluginSkillRuntimeName(pluginName, skillName)` 返回 `<pluginName>:<skillName>`。注释强调这个名字只存在于运行时投影边界：磁盘与包元数据仍使用原始 skill 名，只有向 LLM 暴露时再加前缀，从而避免多个 plugin 的 skill 互相碰撞。

**本节来源**
- [packages/shared/src/product-build-identity.ts:1-59](file://packages/shared/src/product-build-identity.ts#L1-L59)
- [packages/shared/src/browser-manifest.ts:1-199](file://packages/shared/src/browser-manifest.ts#L1-L199)
- [packages/shared/src/plugin-skill-name.ts:1-11](file://packages/shared/src/plugin-skill-name.ts#L1-L11)

### 安全与存储

#### Fetched web sources

`fetched-web-sources.ts` 提供 `collectFetchedWebSources(source, content): ContextualWebCitation[]`。它不是对任意 outbound link 做抓取，而是从 fetch 得到的文档中提取引用元数据，因此适合放进 message 或证据。

其行为要点：

- 输入 URL 经 `httpUrl` 清洗，仅允许 `http:`/`https:`，并拒绝带用户名密码的地址。
- 文本先剥离注释和 `<script>`、`<style>`，只切出 `<body>` 之前的 `65 KB` 头部。
- 解析 `<title>`、`<link rel="canonical">`、`<link rel="icon">`。
- 对百度百科 `/item/<title>` 页面生成别名 URL。
- 对 DuckDuckGo HTML 搜索结果页内的 `result__a` 链接进行抽取，最多 100 条。
- 最后按 URL 去重，保留首次出现的条目。

| 常量 | 值 | 语义 |
|---|---|---|
| `MAX_DOCUMENT_CHARS` | `2_000_000` | 文档内容最大字节 |
| `MAX_DOCUMENT_SOURCES` | `100` | 搜索结果条目上限 |

该函数是纯函数，无 IO，因此 persisted message 与双侧 runtime host 都能安全复用相同证据。

#### Sensitive paths

`sensitive-paths.ts` 是桌面与云端 grep/glob 共享的唯一真相源。它使用 `minimatch`，把 VCS 元数据和密钥文件名编译为 matcher 集合，以避免每轮索引都重复编译。

| 常量 | 内容类别 |
|---|---|
| `VCS_GLOB_EXCLUDES` | `.git/**`、`.svn/**`、`.hg/**`、`.bzr/**`、`.jj/**`、`.sl/**` |
| `SECRET_GLOB_EXCLUDES` | `.env`、`.env.*`、`.key`、`.pem`、`.p12`、`.pfx`、`.ssh/**`、`.aws/**`、`.kube/**`、`.npmrc`、SSH 私钥文件 |
| `LOCAL_SENSITIVE_GLOB_EXCLUDES` | VCS 与 secret 的组合 |
| `SENSITIVE_GLOB_EXCLUDES` | 云兼容版本，额外包含 `!**/node_modules/**` |

导出函数为 `isSensitivePath(path: string): boolean`，参数接受绝对路径或相对路径，也接受反斜杠分隔。注意它是 defensive-in-depth：真正的权限边界是 workspace guard 与 permission gate，这些 glob 只是防泄漏增强。工具结果文件刻意保留可搜索，以便截断提示中引导 model 回到工作区文件复看。

另一个实现细节：带 `/` 的模式按 full path 匹配；不带 `/` 的模式对 path 的每个 segment 逐一匹配。这是因为 gitignore 中带斜杠的 glob 会被 anchoring，`'.ssh/*'` 只会匹配根级 `.ssh`，无法阻止 `pkg/.ssh/config`，所以需要 `!**/.ssh/**` 这样的写法。

#### Session handoff sensitive path

`session-handoff-sensitive-path.ts` 提供 `isSensitiveHandoffPath(relativePath: string): boolean`。它的判断优先级是：

1. basename 是 `.env` 或前缀 `.env.`；
2. basename 含 `credential`；
3. basename 匹配 `client-secret.json`、`client_secret.json`、`service-account.json` 等变体；
4. basename 含 `secret`；
5. basename 在敏感文件名白名单内；
6. 任意 segment 属于 `.aws`、`.azure`、`.docker`、`.kube`、`.ssh`；
7. 后缀属于 `.key`、`.pem`、`.p12`、`.pfx`、`.jks`、`.keystore`、`.kdbx`、`.ovpn`、`.ppk`、`.tfstate`。

路径输入统一转为正斜杠并小写后再分段。与 `sensitive-paths.ts` 相比，这里的目标是“会话交接路径检测”，更偏向 filename 与敏感目录段的快速匹配，不依赖 minimatch，因此更快但也更粗。

#### Storage cleanup

`storage-cleanup.ts` 定义存储清理的策略契约。

| 符号 | 类型 | 含义 |
|---|---|---|
| `STORAGE_RETENTION_POLICY_NAMES` | 字面量联合 | logs、turn_diffs、background_tasks、history_mutation_receipts、legacy_history、sqlite_backups、llm_inspector、workspace_snapshots、browser_cache、installer_cache |
| `StorageRetentionPolicyName` | 联合类型 | 以上策略名 |
| `STORAGE_RETENTION_OUTCOMES` | `'ok' \| 'partial' \| 'invalid_config' \| 'failed'` | 清理结果 |
| `StorageRetentionPolicyReport` | 接口 | policy、outcome、deletedEntries、deletedBytes、durationMs |
| `StorageCleanupHost` | 接口 | `begin(mode)`、`complete(id, cancelled?)` |
| `SqliteBackupSkipReason` | `'too_recent' \| 'changed' \| 'in_use'` | SQLite 备份跳过原因 |
| `SqliteBackupFamily` | 接口 | id、bytes、fileCount、hasDatabaseFile、lastWrittenAtMs |
| `SqliteBackupCleanupPlan` | 接口 | retentionMs、generatedAtMs、removable、kept、removableBytes |

注释明确指出：Electron 拥有浏览器 session 和已安装下载物，Retention 逻辑属于 Runtime。`begin` 返回一次清理操作的 id，`complete` 返回每个策略的报告数组。

**本节来源**
- [packages/shared/src/fetched-web-sources.ts:1-130](file://packages/shared/src/fetched-web-sources.ts#L1-L130)
- [packages/shared/src/sensitive-paths.ts:1-87](file://packages/shared/src/sensitive-paths.ts#L1-L87)
- [packages/shared/src/session-handoff-sensitive-path.ts:1-45](file://packages/shared/src/session-handoff-sensitive-path.ts#L1-L45)
- [packages/shared/src/storage-cleanup.ts:1-45](file://packages/shared/src/storage-cleanup.ts#L1-L45)

## 依赖关系分析

共享包向上被四类模块消费：

- **本地运行时 v2**：模型连接器请求、agent 准备 memory prompt、插件 snapshot builder、turn 删除、browser screenshot preprocessor、cron runtime ports、model resolver helpers、catalog provider presets、planning application、llm context inspector、plugin accept、content navigation text。
- **TUI**：更新服务、认证存储、身份存储、CLI program、mcp command。
- **Agent Core**：re-export fetched web sources、citation 工具、next step 常量与函数、mini app suggestion。
- **配置子系统**：config file state、auth context、lock。

```mermaid
graph LR
    Shared["shared"]
    LRv2["本地运行时 v2"]
    TUI["TUI"]
    Core["Agent Core"]
    Config["Config"]

    Shared --> LRv2
    Shared --> TUI
    Shared --> Core
    Shared --> Config

    LRv2 -.-> LRv2
    TUI -.-> TUI
```

[该图仅表达共享层的消费方向；详细调用点在下一节给出]

**本节来源**
- [packages/shared/src/index.ts:1-200](file://packages/shared/src/index.ts#L1-L200)
- [packages/agent-core/src/index.ts:1-55](file://packages/agent-core/src/index.ts#L1-L55)

### 关键引用路径

| 上层模块 | 使用的共享工具 | 用途 |
|---|---|---|
| local-runtime-v2 provider request | `withOpenRouterAttributionHeaders`、`withOpenCodeGoHeaders` | 向 OpenRouter 和 OpenCode 注入请求头 |
| local-runtime-v2 model resolver helpers | `withMiniMaxCodeUserAgent` | 设置用户代理 |
| local-runtime-v2 catalog provider presets | `retryWindowsFileSystemOperation` | Windows 环境下缓存写入重试 |
| local-runtime-v2 package contract | `isRetryableWindowsFileError` | 判断是否需要重试 |
| local-runtime-v2 plugin accept | `buildPluginSkillRuntimeName` | 生成插件 skill 运行期名称 |
| local-runtime-v2 snapshot builder | `buildPluginSkillRuntimeName`、`OFFICIAL_PLUGIN_MARKETPLACE`、`PluginId` | 插件快照与 market 标识 |
| local-runtime-v2 memory prompt composer | memory limits | 压缩 memory prompt |
| local-runtime-v2 session turn deletion | `KeyedOperationLane` | 同 session 删除串行化 |
| local-runtime-v2 input navigation text | `toNavigationPlainText` | 生成导航纯文本 |
| tui update service | `retryWindowsFileSystemOperation` | 更新二进制写入与迁移 |
| tui auth storage | `retryWindowsFileSystemOperation` | 认证上下文读写 |
| agent-core re-export | `NEXT_STEP_*`、`readNextStepCard`、`collectFetchedWebSources` | 向 agent-loop 暴露契约 |

**本节来源**
- [packages/local-runtime-v2/src/service/turn-system/lifecycle/session-turn-deletion.ts:1-50](file://packages/local-runtime-v2/src/service/turn-system/lifecycle/session-turn-deletion.ts#L1-L50)
- [packages/local-runtime-v2/src/service/plugin-system/plugin/accept.ts:1](file://packages/local-runtime-v2/src/service/plugin-system/plugin/accept.ts)
- [packages/tui/src/update/service.ts:1-70](file://packages/tui/src/update/service.ts#L1-L70)
- [packages/tui/src/auth/storage.ts:1-60](file://packages/tui/src/auth/storage.ts#L1-L60)
- [packages/agent-core/src/index.ts:1-55](file://packages/agent-core/src/index.ts#L1-L55)

## 性能注意事项

| 模块 | 性能相关点 |
|---|---|
| `base64.ts` | 避免 `Uint8Array.from(string)` 的逐字符中间数组 |
| `bounded-json-stringify.ts` | replacer 在确定字符串能装入剩余预算后才调用 `maskString` |
| `image-dimensions.ts` | 只读 head，不解码像素；最大 head 为 `96 KB` |
| `keyed-operation-lane.ts` | 通过 Map 尾指针串联 promise，不使用队列结构 |
| `mavis-tags.ts` | IM strip 使用 fixed-point loop，确保多层 nested block 全部剥离 |
| `fetched-web-sources.ts` | 只切 `<body>` 之前 `65 KB`，结果最多 100 条，按 URL 去重 |
| `sensitive-paths.ts` | minimatch 编译一次，避免 10 万级文件扫描阻塞 |
| `windows-file-system.ts` | 重试是指数形递增等待，默认最多 4 次 |
| `watch-interval.ts` | seconds-to-cron 只做数值四则，不做网络或系统查询 |

[本节提供通用优化建议，不直接分析特定代码片段]

## 常见误用与陷阱

### bounded-json-stringify 的截断边界

`maxBytes` 不传、传负数、NaN 或非安全整数都会抛 `RangeError`。`status === 'success'` 不代表结果一定不超过 `maxBytes`；最终 `sizeBytes > maxBytes` 检查返回的是 `limit_exceeded`，而不是抛错。对于超大对象，replacer 中的 `LIMIT_EXCEEDED` 信号更快返回，但最终兜底仍有意义。`BigInt` 会转为字符串；`undefined`、`function`、`symbol` 在非 root 容器下会被丢弃，root level 则会变成 `null`。`WeakMap` 仅用于跟踪容器已发出条目数，不保存序列化对象。

### windows-file-system 的错误重试策略

`isRetryableWindowsFileError` 只认 `EACCES`、`EBUSY`、`EPERM` 且必须 `platform === 'win32'`。其他操作系统上的同名 errno 不会生效。调用方必须先确认操作是幂等的——比如先删除再 rename、先 write staging 再 atomic publish——才能套用重试。`wait` 默认同步阻塞，生产场景通常不需要改；测试中可以通过自定义 `wait` 避免挂起。另外 `retries` 与 `retryDelayMs` 都会被 `Math.max(0, Math.floor(...))` 强制为非负数。

### 平台硬链接错误

`isHardLinkUnsupportedError` 不依赖 message 文本，只看 `error.code === HARD_LINK_UNSUPPORTED_ERROR_CODE`。message 中包含 NTFS/APFS/ext4 的说明，但外部消费者应读取 code 和 `directoryPath`。注意 `errnoCode` 只接受非空、长度为 1 的字符串；Node `ENOENT` 这类 errname 可能为空或被改写，此时 `linkErrorCode` 留空。

### openrouter 头部注入开关

openrouter 头部注入由 `@mavis/shared` 的 `OPENROUTER_ATTRIBUTION_HEADERS`、`isOpenRouterApiUrl`、`withOpenRouterAttributionHeaders` 组成。调用方应在检测到 API URL 为 OpenRouter 后决定是否追加，而不是无条件注入。对非 OpenRouter URL 追加 attribution header 可能造成不必要的请求体积或下游鉴权干扰。

### MAVIS 标签正则一致性要求

`mavis-tags.ts` 是 daemon、IM forwarder、UI 的共同真相源。禁止在消费方复制一份正则。尤其是：

- 不要直接用 `MAVIS_PROGRESS_BLOCK_RE.test()`，应使用 `containsMavisProgressBlock()`。
- 不要对 `MAVIS_INNERMOST_PAIRED_BLOCK_RE` 直接 `.test()`，应使用 `containsMavisPairedBlock()`。
- 嵌套 block 必须用 `stripMavisTagsForIm()` 的 fixed-point loop 处理，不能用单次非贪婪匹配。
- 所有正则都带 `i`、`g`、`u`，标签名称大小写应一致。
- 修改标签名称或正则时必须同步更新 `stripMavisThinkingTags`、`stripMavisProgressTags`、`extractVisibleContent`、`isThinkingOrProgressOnly`、`stripMavisTagsForIm` 等全部 helper。

### watch interval 与 TTL 的差异

`parseWatchInterval` 不接受 `undefined`；`parseSelfReminderTtl(undefined, nowMs)` 会退化为 `DEFAULT_SELF_REMINDER_TTL_SECONDS`。两者都不接受 `0` 或更小。`TTL_NEVER` 只在 TTL 解析器中有效，不能传给 `parseWatchInterval`。秒不到 60 时使用六字段 cron；整分钟以下不能得到精确的秒级 cron，只能近似。

### next step 的 action 数量限制

app action 存在时最多 `2` 个按钮，不允许单选以外多选或 free-form；`selectionMode` 只能是 `single` 或 `multiple`；label 长度按 Unicode code point 计，范围 `2–40`；payload 最多 500 code point。调用方若手动构造 card，应让 `readNextStepCard` 完成校验；producer 与 reader 共用 `breaksAppActionLimits`，不能各自实现。

### queued message 的注入开销

`wrapQueuedMessageText` 对空字符串或纯空白返回空字符串；`wrapQueuedMessageBatch` 会丢弃空结果并仅用双换行连接非空项。调用方不应假设 batch 必然产出非空内容，尤其当大部分 item 是空白或 tag 被 escape 后成为无意义内容时。metadata 的空字段不会出现在 attribute 中，以避免无意义的 `item-id=""`。

### sensitive path 与 handoff path 的区别

`sensitive-paths.ts` 使用 minimatch，适合文件扫描和 rg 排除；`session-handoff-sensitive-path.ts` 使用 basename + segment 快速匹配，适合会话交接路径的快速否决。前者更注重 glob 层级语义，后者注重速度和交接语义。不要把它们的返回值互换当作同等安全边界。

### browser manifest 的安装路径

Windows 下的 registry key 由 `getWindowsRegistryEntries` 返回，安装/卸载代码必须持有写入权；manifest 统一放在 `Mavis\NativeMessagingHosts`。其他平台的目录随浏览器而定。`getHostName` 会对 profile 做小写化和非字母数字替换；profile 包含特殊字符不会导致无效 host 名，但会与 profile 显示名不一致。

### product build identity 的双构建标志冲突

同时设置 `internalBuild` 和 `insideBuild` 会抛出 Error。调用方应保证它们互斥。`buildEnv` 不区分大小写的 `development`/`production`，其他非法值静默变为 `undefined`，导致 `isDev`、`isProd` 等布尔均为 `false`。如果代码按 `buildEnv !== 'prod'` 分支，会得到意外结果。

### platform error code 的分类

`USER_SEND_RESTRICTED_ERROR_CODE = 40320` 属于平台业务拒绝码，不是 `LLM_ERROR_CODES`。把它放入 LLM 错误分类会导致界面误判为模型错误或引发不应有的重试。UI 层应按 `errorCode` 字段做分流。

**本节来源**
- [packages/shared/src/bounded-json-stringify.ts:1-171](file://packages/shared/src/bounded-json-stringify.ts#L1-L171)
- [packages/shared/src/windows-file-system.ts:1-50](file://packages/shared/src/windows-file-system.ts#L1-L50)
- [packages/shared/src/hard-link-support.ts:1-52](file://packages/shared/src/hard-link-support.ts#L1-L52)
- [packages/shared/src/mavis-tags.ts:1-182](file://packages/shared/src/mavis-tags.ts#L1-L182)
- [packages/shared/src/watch-interval.ts:1-200](file://packages/shared/src/watch-interval.ts#L1-L200)
- [packages/shared/src/next-step.ts:1-191](file://packages/shared/src/next-step.ts#L1-L191)
- [packages/shared/src/queued-message-wrapper.ts:1-110](file://packages/shared/src/queued-message-wrapper.ts#L1-L110)
- [packages/shared/src/queued-message-source.ts:1-84](file://packages/shared/src/queued-message-source.ts#L1-L84)
- [packages/shared/src/sensitive-paths.ts:1-87](file://packages/shared/src/sensitive-paths.ts#L1-L87)
- [packages/shared/src/session-handoff-sensitive-path.ts:1-45](file://packages/shared/src/session-handoff-sensitive-path.ts#L1-L45)
- [packages/shared/src/browser-manifest.ts:1-199](file://packages/shared/src/browser-manifest.ts#L1-L199)
- [packages/shared/src/product-build-identity.ts:1-59](file://packages/shared/src/product-build-identity.ts#L1-L59)
- [packages/shared/src/platform-error-codes.ts:1-7](file://packages/shared/src/platform-error-codes.ts#L1-L7)

## 新增 shared 工具的规范

### 1. 判断是否真的属于 shared

只有满足以下条件才加入 `packages/shared`：

- 被两个及以上运行时包导入；
- 其语义需要 daemon、local-runtime、cloud-runtime、tui、agent-core 保持一致；
- 一旦变化会影响跨进程 wire format、prompt token budget、error presentation 或安装路径；
- 本身不依赖主机-specific 的实现，如 `fs.write`、HTTP server、SQLite driver。

如果工具只在单个运行时使用，应留在该运行时内；如果只是类型契约，也可以考虑放在 protocol 或 agent-modules，除非多包都需要加载成本敏感的运行时实现。

### 2. 导出方式选择

优先从 `index.ts` 统一导出公共能力；只有确实需要单独暴露、减少依赖树或已有清晰语义边界时，才在 `package.json` 的 `exports` 中添加 subpath。

新增 subpath 时必须三处一致：

1. `package.json` 的 `exports`；
2. `dist/*` 构建目标；
3. 调用方的 import 路径。

### 3. 类型与函数命名

- 常量用 `SCREAMING_SNAKE_CASE`；
- 错误码用 `_ERROR_CODE` 后缀；
- 工厂函数用 `create*`，构建函数用 `build*`，归一函数用 `normalize*`；
- 读取函数用 `read*`、`collect*`、`resolve*`；
- 谓词用 `is*`；
- 副作用函数要有明确动词，如 `wrap*`、`escape*`、`strip*`、`generate*`。

### 4. 模块必须附带类型定义

每个文件至少导出：

- 对外调用的函数或类签名；
- 输入输出 interface；
- 稳定的常量或字面量联合；
- 必要时导出 `readonly` field 的错误类。

### 5. 错误语义

- 稳定性错误码放常量，如 `HARD_LINK_UNSUPPORTED_ERROR_CODE`、`USER_SEND_RESTRICTED_ERROR_CODE`；
- 人类可读 message 留给上层展示；
- `instanceof` 或 `code` 判定优于字符串比对 message；
- `cause` 要保留在错误上，便于诊断链路串接。

### 6. 与现有正则一致性

新增 owner-facing 标签或协议 wrapper 的正则时，不得另写一套。若需要新家族标签，应仿照 `mavis-tags.ts` 的做法：

1. 用统一命名空间；
2. 提供 `contains*` 安全探测；
3. 提供 strip helper；
4. 把 tag family 加入 `stripMavisTagsForIm`；
5. 在文档注释里写明 case-insensitive、attribute-tolerant、dotall、unicode 的语义约定；
6. 测试应覆盖空字符串、嵌套、attribute、大小写、转义输入。

### 7. 预算与边界

涉及 JSON、memory、image header、web evidence、token、length 的所有模块都应显式导出预算常量或返回 `maxReached` 类结果。禁止在函数体内隐式吞掉越界：要么返回 `limit_exceeded`，要么抛错，要么在注释里明确写出“静默截断到 X 字节”。

### 8. 路径与文件系统的测试要求

新增 Windows 相关工具时，单元测试必须覆盖：

- `platform === 'win32'` 和非 win32；
- 可重试 errno 与不可重试 errno；
- `retries = 0`；
- `retryDelayMs = 0`；
- 自定义 `wait` 不阻塞；
- 同步抛错与异步抛错。

### 9. TypeScript 路径映射要求

包使用 ES module `type: 'module'`，源码使用 `.js` 后缀导入，编译产物位于 `dist`。添加新文件时必须确保：

- 构建脚本能编译新文件；
- 构建产物路径与 `package.json` exports 一致；
- 若在 subpath 中又导入包内其他模块，同样使用 `.js` 后缀；
- 类型导入应始终用 `import type`，避免运行时负担；
- 如果 new module 依赖 `index.ts` 外的文件，不要让它成为公共 API 循环依赖。

### 10. 文档与变更检查

新增公共行为应同步更新 `@mavis/shared` 的使用方式：

- 在相关调用方添加最小导入；
- 在 `package.json` 中确认 export；
- 若影响 prompt、wire format 或安装路径，需检查 agent、daemon、tui、local-runtime-v2 是否都需要调整；
- 若影响错误码或标签，需在错误处理和 UI 文案处对齐。

**本节来源**
- [packages/shared/package.json:1-200](file://packages/shared/package.json#L1-L200)
- [packages/shared/src/mavis-tags.ts:1-182](file://packages/shared/src/mavis-tags.ts#L1-L182)
- [packages/shared/src/windows-file-system.ts:1-50](file://packages/shared/src/windows-file-system.ts#L1-L50)
- [packages/shared/src/bounded-json-stringify.ts:1-171](file://packages/shared/src/bounded-json-stringify.ts#L1-L171)
- [packages/shared/src/hard-link-support.ts:1-52](file://packages/shared/src/hard-link-support.ts#L1-L52)
- [packages/shared/src/index.ts:1-200](file://packages/shared/src/index.ts#L1-L200)

## 结论

`@mavis/shared` 的价值不在功能数量，而在边界一致性。内存 budget、LLM retry 事件、owner 标签、Windows 重试、Cron 用途、排队用户消息、平台错误码、构建身份、manifest 路径、敏感路径和引用收集都具备跨进程的强约定。理解这些约束的方式是先问：

1. 这个值或规则是否在两个运行时共享？
2. 它的稳定契约是类型、常量还是 error code？
3. 超界时应该返回 `limit_exceeded`、抛错，还是静默降级？
4. 是否有全局状态或副作用？
5. 是否需要 `package.json` subpath 显式暴露？

回答完这四个问题，就可以安全地在 local-runtime-v2、tui、agent-core 或其他宿主中使用共享工具，而不必担心某处复制了不同版本的规则。