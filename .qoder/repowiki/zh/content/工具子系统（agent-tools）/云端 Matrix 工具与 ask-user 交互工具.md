# 云端 Matrix 工具与 ask-user 交互工具

<cite>
**本文档引用的文件**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts](file://packages/agent-tools/src/cloud/matrix-tools/index.ts)
- [packages/agent-tools/src/cloud/matrix-tools/types.ts](file://packages/agent-tools/src/cloud/matrix-tools/types.ts)
- [packages/agent-tools/src/cloud/matrix-tools/client.ts](file://packages/agent-tools/src/cloud/matrix-tools/client.ts)
- [packages/agent-tools/src/cloud/matrix-tools/aigc-helpers.ts](file://packages/agent-tools/src/cloud/matrix-tools/aigc-helpers.ts)
- [packages/agent-tools/src/cloud/matrix-tools/iso-bmff-duration.ts](file://packages/agent-tools/src/cloud/matrix-tools/iso-bmff-duration.ts)
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/web-search.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/web-search.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/images-search-and-download.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/images-search-and-download.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-reverse-search.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-reverse-search.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/transcribe-audio.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/transcribe-audio.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/synthesize-speech.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/synthesize-speech.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-video.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-video.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-image-to-video.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-image-to-video.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/gen-videos.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/gen-videos.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/get-voice-list.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/get-voice-list.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-synthesize-speech.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-synthesize-speech.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-audio.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-audio.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-music.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-music.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts)
- [packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts](file://packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts)
- [packages/agent-tools/src/desktop/matrix-client.ts](file://packages/agent-tools/src/desktop/matrix-client.ts)
- [packages/agent-tools/src/desktop/matrix-env.ts](file://packages/agent-tools/src/desktop/matrix-env.ts)
- [packages/agent-tools/src/desktop/output-limit.ts](file://packages/agent-tools/src/desktop/output-limit.ts)
- [packages/agent-tools/src/ask-user/index.ts](file://packages/agent-tools/src/ask-user/index.ts)
- [packages/agent-tools/src/ask-user/defs.ts](file://packages/agent-tools/src/ask-user/defs.ts)
- [packages/agent-tools/src/ask-user/types.ts](file://packages/agent-tools/src/ask-user/types.ts)
- [packages/agent-tools/src/ask-user/local-ask-user.ts](file://packages/agent-tools/src/ask-user/local-ask-user.ts)
- [packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts)
- [packages/agent-tools/src/ask-user/local-feature-enable.ts](file://packages/agent-tools/src/ask-user/local-feature-enable.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [云端 Matrix 工具详解](#云端-matrix-工具详解)
6. [ask-user 交互工具族详解](#ask-user-交互工具族详解)
7. [桌面端装配与输出限制](#桌面端装配与输出限制)
8. [依赖关系分析](#依赖关系分析)
9. [性能与可靠性特性](#性能与可靠性特性)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 简介

`packages/agent-tools` 中的 `cloud/matrix-tools` 子模块负责把 LLM 的 prompt 和参数转换成对云端 Matrix MCP 后端的请求，并管理输入文件的上传、输出文件的下载以及视频水印资产注册。`ask-user` 子模块则提供统一的本地交互协议：在 TUI 或 headless 环境中弹出问卷、确认框和多选列表，并统一处理异步等待、超时、用户重新发送消息等复杂会话状态。

文档分为三部分：

1. 云端 Matrix 工具：`client.ts` 的请求封装、`types.ts` 的 AIGC 类型契约、`aigc-helpers.ts` 与 `iso-bmff-duration.ts` 的通用能力、`file-transfer.ts` 的文件传输流程，以及 `tools/` 下约 18 个工具的入参、返回值与错误语义。
2. ask-user 工具族：统一协议、L UI 实现、参数标准化、能力开关和用户选择契约。
3. desktop 侧装配：`matrix-client.ts`、`matrix-env.ts` 如何把环境变量和访问令牌注入云端工具执行上下文，以及 `output-limit.ts` 如何压缩云端工具输出。

## 项目结构

矩阵工具目录按“共享基础设施 + 工具定义 + 具体工具类”的分层组织：

```mermaid
graph TB
    subgraph "matrix-tools 入口"
        Index["index.ts<br/>构建工具列表"]
    end

    subgraph "共享基础设施"
        Client["client.ts<br/>callMatrixTool / callMatrixToolRaw"]
        Types["types.ts<br/>MatrixExecutor / 凭据错误 / 媒体错误"]
        FileTransfer["file-transfer.ts<br/>uploadInputFile / downloadOutputFile"]
        Aigc["aigc-helpers.ts<br/>registerAigcIfPresent / inferAigcMimeType"]
        IsoDuration["iso-bmff-duration.ts<br/>readIsoBmffDurationSeconds"]
    end

    subgraph "工具定义"
        ToolDefs["tool-defs.ts<br/>TypeBox schema 与常量"]
    end

    subgraph "具体工具"
        Tools["tools/*<br/>每个工具是一个 bindTool class"]
    end

    Index --> Client
    Index --> ToolDefs
    Index --> Tools
    Tools --> Client
    Tools --> FileTransfer
    Tools --> Aigc
    Tools --> ToolDefs
    Tools --> IsoDuration
    Client --> Types
    FileTransfer --> Types
```

**图表来源**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts:1-310](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L310)
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L1-L200)
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:1-418](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L1-L418)

模块职责边界清晰：

- `index.ts` 只负责实例化工具类、暴露 `MATRIX_TOOL_NAMES` 和模型能力抑制函数；能力路由和结果截断由上层 `buildCloudToolRegistry` 完成。
- `client.ts` 是单一网络出口：解析超时、上报日志、分类请求失败、剥离 `base_resp` 并生成标准 `ToolResult`。
- `types.ts` 是跨包契约：外部可调用 `postJson` 的对象必须满足 `MatrixExecutor`，异常必须能识别为 `MatrixAuthRequiredError` 或 `MatrixMediaError`。
- `file-transfer.ts` 只做工作区路径护栏、OSS 上传、CDN 下载和本地写入，不触碰 JSON schema。
- `tool-defs.ts` 是 schema 唯一事实来源，名称不带 `matrix_` 前缀，仅靠 capability 命名空间区分。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts:1-80](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L80)
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:1-40](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L1-L40)
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:1-60](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L1-L60)

## 核心组件

### 云端请求客户端

`CallMatrixToolOptions` 定义了云端工具调用的统一入参：工具名、archon-server 代理路径、body 对象、执行上下文、HTTP 执行器、可选中止信号和覆盖超时。它刻意接受 `object` 形式的 body，这样 Pattern A 直接透传 TypeBox 推导类型的调用方，和 Pattern B/C/D 内部拼装的 `Record<string, unknown>` 调用方可以共用同一入口。

请求流程如下：

```mermaid
flowchart TD
    Start["callMatrixTool(opts)"] --> CheckAborted{"signal 已中止?"}
    CheckAborted -->|是| Abort["抛出 Operation aborted"]
    CheckAborted -->|否| Post["archonServer.postJson(path, input, signal, timeout)"]
    Post --> PostOk{"POST 成功?"}
    PostOk -->|否| Classify["classifyRequestFailure<br/>aborted / auth_required / http_error / timeout / network_error / invalid_response"]
    Classify --> ReturnFailure["返回 ok:false 的 ToolResult"]
    PostOk -->|是| ReadStatus["读取 base_resp.status_code"]
    ReadStatus --> BusinessFailed{"status_code 非 0?"}
    BusinessFailed -->|是| ReturnBusiness["返回 MATRIX_TOOL_BUSINESS_FAILED"]
    BusinessFailed -->|否| StripBase["删除 base_resp"]
    StripBase --> TextPayload["JSON.stringify(response, null, 2)"]
    TextPayload --> Success["返回 tool_name + text + programmatic.data"]
```

**图表来源**
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:110-170](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L110-L170)

关键设计要点：

| 阶段 | 行为 | 失败语义 |
|---|---|---|
| 中止前置检查 | 进入函数后立即判断 `signal.aborted` | 立即抛错，避免发起无意义请求 |
| 网络层 | 调用 `archonServer.postJson` 并捕获 | 按固定枚举说明原因，保留 `http_status`、`backend`、`timeoutMs`，不泄露下游原文 |
| 业务层 | 读取 `resp.base_resp.status_code` | 非 0 时返回 `MATRIX_TOOL_BUSINESS_FAILED`，不暴露 `status_msg` |
| 结果层 | 删除 `base_resp` 后序列化 payload | 文本用于 LLM 和日志，`programmatic.data` 供 PTC 程序使用 |

`callMatrixToolRaw` 是原始响应版本：返回 `{ ok: true; response } | { ok: false; result }`。它比 `callMatrixTool` 多出两步：当顶层字段 `code` 不是数字 0 时会走固定失败分支；否则保留完整结构化 payload，供需要 `output_url`、`success_items[].output_url` 等字段的文件类工具继续处理。

超时策略由调用点决定：默认来自 `MATRIX_TOOL_TIMEOUTS`，生成类工具更长，其他工具更短。每个工具可传 `timeoutMs` 覆盖，但生产代码应让该表保持唯一事实来源。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:41-110](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L41-L110)
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:171-200](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L171-L200)

### 类型与错误契约

`types.ts` 导出了对外契约：

| 导出项 | 作用 |
|---|---|
| `MatrixToolContext` | 继承 `ToolExecutionContext`，新增 `workspaceRoot` 和 `matrixLogger` |
| `MatrixExecutor` | 只要求 `postJson(pathname, body, signal?, options?)`，便于单测替换 |
| `MatrixMediaClient` | `uploadFile` / `downloadToFile` 的统一媒体接口 |
| `MatrixUploadOptions` | 文件名、MIME、TTL、分类、是否强制远程 URL |
| `MatrixUploadResult` | OSS key、签名 URL、内联 data、MIME、字节数 |
| `MatrixAuthRequiredReason` | `managed_login` 或 `matrix_token` |
| `MatrixGatewayBackend` | `managed` 或 `custom` |
| `MatrixAuthRequiredError` | 尚未发出请求时就缺少凭据 |
| `MatrixMediaError` | 文件未找到、上传失败、下载失败、写入失败、过大、中止 |
| `readMatrixAuthRequiredReason` | 兼容独立打包 reader 中的同名错误类 |
| `readMatrixMediaErrorKind` | 从任意错误对象中提取 `kind` |

这一层刻意弱化具体 HTTP 实现，只保留错误名、reason 与 kind 三张“可被不同进程、不同打包产物共同识别”的标签，从而让 cloud runtime 和 desktop runtime 共享同一段认证失败和用户可见文案分支。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/types.ts:1-130](file://packages/agent-tools/src/cloud/matrix-tools/types.ts#L1-L130)

### 文件传输管道

`file-transfer.ts` 的职责非常窄：文件系统、临时 OSS 链接和 CDN 下载的编排。

```mermaid
flowchart TD
    UploadStart["uploadInputFile(workspacePath, scope, ossMediaClient)"] --> ResolveInput["resolveInputWithinScope(scope)"]
    ResolveInput --> ResolveOk{"在工作区内?"}
    ResolveOk -->|否| EscapeErr["抛出 path_escapes_workspace"]
    ResolveOk -->|是| OssPut["ossMediaClient.uploadFile(abs)"]
    OssPut --> OssOk{"上传成功?"}
    OssOk -->|否| MapKind["根据 readMatrixMediaErrorKind 映射错误"]
    MapKind --> InputNotFound["input_not_found"]
    MapKind --> UploadFailed["input_upload_failed"]
    OssOk -->|是| BuildResult["返回 absolutePath / signedUrl / inlineData / mimeType / ossKey / bytes"]

    DownloadStart["downloadOutputFile(url, workspacePath, scope)"] --> ResolveOut["resolveWithinWorkspace(scope)"]
    ResolveOut --> OutOk{"在工作区内?"}
    OutOk -->|否| OutEscape["抛出 path_escapes_workspace"]
    OutOk -->|是| OssDownload["ossMediaClient.downloadToFile(url, abs)"]
    OssDownload --> DlOk{"下载成功?"}
    DlOk -->|否| AbortedCheck{"中止错误?"}
    AbortedCheck -->|是| ReThrow["原样重抛，由 agent-loop 终止本轮"]
    AbortedCheck -->|否| WriteDl["output_write_failed / output_download_failed"]
    DlOk -->|是| ReturnPath["返回 absolutePath 与 bytes"]
```

**图表来源**
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts:80-180](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts#L80-L180)
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts:201-260](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts#L201-L260)

值得注意的行为差异：

- **输入路径**允许额外根目录，如本地 runtime 的 dataDir 资源树。
- **输出路径**永远只允许真正的 workspace root，即使传入额外输入根。这个不对称性是刻意的：数据附件只能读，不能通过矩阵工具变成写目标。
- `FileTransferError` 有明确 `kind`，工具收到后可直接调用 `fileTransferFailureResult(toolName, path, err)` 生成标准失败 `ToolResult`。
- 下载阶段的 `aborted` 不会被包装成 `FileTransferError`，以便 agent-loop 把“被中止”识别为一轮结束信号，而不是一个可重试下载失败。

`writeOutputText` 为像图片反向搜索这类“不下载远端文件、只写本地文本”的工具提供服务。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts:1-79](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts#L1-L79)
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts:261-302](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts#L261-L302)

### AIGC 水印资产注册

`aigc-helpers.ts` 承担的是“下载完成后的附加动作”，不参与主流程成功判定：

1. 服务端响应可能携带 `clean_oss_key` 和 `visible_oss_key`。
2. 工具先下载到 workspace。
3. 调用 `registerAigcIfPresent`，由 host 的 `AigcRegisterService` 向 archon-server 的 `/api/v1/drive/aigc/register` 登记，并把节点 id 写入 session 范围记录。
4. 后续交付素材时使用已注册节点，避免重复上传字节；聊天侧也能优先挑选带水印的可见版。

如果注册服务不可用、服务端返回 404/405，或者任何 5xx / 网络 / 解析错误，都只记录不中断工具。这保证“AIGC 注册是优化路径，主功能成功不能依赖它”。

MIME 推断基于文件扩展名，未知扩展返回 `application/octet-stream`，这是一个防御性默认值：注册端只用它做展示提示，不会导致文件损坏。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/aigc-helpers.ts:1-141](file://packages/agent-tools/src/cloud/matrix-tools/aigc-helpers.ts#L1-L141)

### ISO BMFF 时长读取

`iso-bmff-duration.ts` 解析 MP4/MOV 首部的 `moov/mvhd` box，读出时长（秒），且不解码任何媒体内容。它通过逐 box 扫描：

- 遇到 size 等于 1 的扩展 box 时按 64 位大整数解析。
- size 等于 0 表示读到文件尾。
- 找到 `mvhd` 后根据版本取 32 位或 64 位 duration。
- 时间缩放因子为 0、结果为非正数、或非有限数值时返回 undefined。

这段逻辑主要用于 `submit_video_generation` 的工作区参考视频：用户上传本地 `.mp4` / `.mov` 时，可在不下载也不解码的情况下快速校验时长，再决定是否需要显式补充公开链接的长度字段。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/iso-bmff-duration.ts:1-80](file://packages/agent-tools/src/cloud/matrix-tools/iso-bmff-duration.ts#L1-L80)

## 架构总览

整体调用链是从 LLM 的工具调用，到 TypeScript tool 类，再到 archon-server 的 MCP 代理，最后到达 Matrix 云端后端：

```mermaid
sequenceDiagram
    participant Prompt as "LLM prompt"
    participant Registry as "buildCloudToolRegistry"
    participant Tool as "Matrix*Tool.execute"
    participant Client as "callMatrixToolRaw"
    participant Desktop as "DesktopMatrixClient.postJson"
    participant Gateway as "Archon MCP gateway"
    participant Cloud as "Matrix 云端后端"

    Prompt->>Registry: 选择工具并传入 input
    Registry->>Tool: toRuntimeTool 包装后的 execute(ctx, input, signal)
    Tool->>Tool: 上传输入文件或拼装 body
    Tool->>Client: callMatrixToolRaw({toolName, path, input, ctx})
    Client->>Desktop: postJson(path, body, signal, {timeoutMs})
    Desktop->>Gateway: POST /mavis/api/v1/mcp/<endpoint>
    Gateway->>Cloud: 转调 mcp-server endpoint
    Cloud-->>Gateway: base_resp + success_items / failed_items
    Gateway-->>Desktop: JSON response
    Desktop-->>Client: normalizeMatrixToolResponse
    Client-->>Tool: {ok:true, response} 或失败 ToolResult
    Tool->>Tool: 拉取 output_url 并写回 workspace
    Tool-->>Prompt: ToolResult.text + details
```

**图表来源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts:60-140](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts#L60-L140)
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:170-200](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L170-L200)
- [packages/agent-tools/src/desktop/matrix-client.ts:200-260](file://packages/agent-tools/src/desktop/matrix-client.ts#L200-L260)

所有工具类遵循统一的构造函数形态：

| 依赖 | 必需用途 | 无文件 I/O 工具仍保留的原因 |
|---|---|---|
| `archonServer: MatrixExecutor` | 发 MCP 请求 | 全部工具都需要 |
| `ossMediaClient: MatrixMediaClient` | 上传/下载媒体 | `web_search`、`get_voice_list` 接收但不使用 |
| `workspaceScope: MatrixPathScope` | 输入输出路径护栏 | 统一构造，部分工具仍使用 |
| `aigcRegisterServiceGetter` | 可选水印注册 | 生成类工具使用，非生成类省略 |

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts:230-310](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L230-L310)

## 云端 Matrix 工具详解

### 工具分类

所有 18 个云工具在 `index.ts` 中注册，同时暴露在 `MATRIX_TOOL_NAMES` 数组里。`web_search` 没有进入该数组，因为它归入 WEB 能力而非 Other。

| 类别 | 工具 | 典型输入特征 | 典型输出 |
|---|---|---|---|
| Web 检索 | `web_search` | 查询词 | 云端聚合结果 |
| 图像理解 | `images_understand` | 最多 10 张本地图 | 文本描述 |
| 图像合成 | `image_synthesize` | prompt、可选参考图、分辨率、比例 | 落盘图片 |
| 图片搜索下载 | `images_search_and_download` | 多个搜索 query | 目录下多张图片 |
| 图像反向搜索 | `image_reverse_search` | 本地图 + markdown 输出路径 | 本地图文报告 |
| 异步视频提交 | `submit_video_generation` | model、prompt、keyframe/reference、duration、resolution、ratio | task_id |
| 视频查询 | `query_video_generation` | task_id、model、输出路径 | 待办状态或 mp4 |
| 同步视频生成 | `gen_videos`、`batch_text_to_video`、`batch_image_to_video` | prompt 列表或图像列表 | 批量 mp4 |
| 语音列表 | `get_voice_list` | 无实际参数 | voice_id 与 voice_name |
| 单次语音合成 | `synthesize_speech` | text、可选 voice/speed/volume/pitch/emotion | 落盘音频 |
| 批量语音合成 | `batch_synthesize_speech` | 多条语音 request | 批量 mp3 |
| 文本转音频 | `batch_text_to_audio` | 多条语音风格 request | 批量 mp3 |
| 文本转音乐 | `batch_text_to_music` | prompt、可选歌词/采样率/比特率/format | 批量 mp3/wav/pcm |
| 音频理解 | `audios_understand` | 多条 audio_info | 文本理解结果 |
| 视频理解 | `videos_understand` | 最多 5 条 video_info | 文本理解结果 |
| 音频转录 | `transcribe_audio` | 本地音频 | 转录文本 |

### web_search

这是一个零文件 I/O 工具，构造函数保留另外两个依赖只是为了和其余 17 个工具保持一致。它直接把 TypeBox 推导出的输入对象放进 `callMatrixTool`，并由 `MATRIX_WEB_FETCH_TOOL_NAME = 'web_fetch'` 作为共享超时表和路径表的键，但不在 `MATRIX_TOOL_NAMES` 里注册模型可见端点。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/web-search.ts:1-43](file://packages/agent-tools/src/cloud/matrix-tools/tools/web-search.ts#L1-L43)
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:75-95](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L75-L95)

### images_understand

Schema 只接受 `image_info` 数组，每项含 `file_path` 和可选 `prompt`。工具把本地路径上传成 media info 后交给云端视觉模型；不需要下载任何生成文件，`ToolResult` 中只有文本结果。

调用示例思路：先列出无法直接看到像素的图片路径，再用 `images_understand` 一次性批询；不要对已经在对话上下文中显示的图调用。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:96-130](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L96-L130)
- [packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts:1-68](file://packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts#L1-L68)
- [packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts:1-68](file://packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts#L1-L68)

### image_synthesize

这是 Pattern D batch：每个请求支持 `prompt`、`output_file_path`、可选 `input_file_paths`、`aspect_ratio`、`resolution`。它的批量语义是：

1. 对每个请求的参考图调用 `uploadInputFiles(forceRemoteUrl: true)`。
2. 上传失败中止整个批量。
3. 用 `slot_<i>.png` 占位调用云端。
4. 根据 `output_file` 里的 `slot_<索引>.` 前缀恢复本地输出路径。
5. 成功条目尝试下载 `output_url`；单个失败只记入 `details.per_request[i]`，不中止其他条目。
6. 若存在 `clean_oss_key` / `visible_oss_key`，在下载完成后进行水印资产登记。

返回的 `details` 包含 `total_downloaded`、`total_failed` 和每个槽位的 `status`：`downloaded`、`failed`、`missing`。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:130-175](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L130-L175)
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts:1-140](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts#L1-L140)
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts:141-220](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-synthesize.ts#L141-L220)

### images_search_and_download

这个工具的特殊之处在于服务端先返回候选图，再由客户端逐个下载。每条 query 的结果形如 `results[n].images[m].image_url`。

下载文件名规则是：清理 `output_dir_path` 尾部斜杠后追加 `<序号>.<推断后缀>`；如果 URL 后缀为空或超过 5 个字符，回退为 `.jpg`。单独的图片下载失败不会影响同一条 query 的其他图片和下一条 query；但如果输出目录越界，会当作整条 query 失败并返回 `path_escapes_workspace`。

最终文本是一条总数摘要，详细内容在 `details.total_downloaded`、`total_failed` 和 `per_query`。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:175-200](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L175-L200)
- [packages/agent-tools/src/cloud/matrix-tools/tools/images-search-and-download.ts:1-167](file://packages/agent-tools/src/cloud/matrix-tools/tools/images-search-and-download.ts#L1-L167)

### image_reverse_search

它是 Pattern D-special：上传一张本地图做视觉反向搜索，再把服务端结构化结果格式化为 Markdown 写到指定路径。

Markdown 以 `# Reverse Image Search Results` 开头；每个结果用有序二级标题，附 link、source、image_url、snippet 四项可选字段；结果为空时输出 `_No results._`。成功后返回 `output_file_path`、`bytes` 与 `result_count`。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:200-230](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L200-L230)
- [packages/agent-tools/src/cloud/matrix-tools/tools/image-reverse-search.ts:1-113](file://packages/agent-tools/src/cloud/matrix-tools/tools/image-reverse-search.ts#L1-L113)

### transcribe_audio

Pattern B：上传一个本地音频文件，附带可选 prompt，调用 `listen_audio` 对应端点，返回转录文本。没有生成物下载环节。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/transcribe-audio.ts:1-64](file://packages/agent-tools/src/cloud/matrix-tools/tools/transcribe-audio.ts#L1-L64)

### synthesize_speech

Pattern C：云端直接返回 `output_url`，工具需下载并写出到 `output_file_path`。

需要注意实现细节：

- 调用前从输入里剥离 `output_file_path`，因为服务端不需要本地路径。
- 若响应缺少 `output_url`，会构造 `missing_output_url` 失败结果；当 `error` 字段存在时把它放进提示文案。
- 成功下载后会尝试水印资产登记。
- 输出 `details.output_file_path` 和 `bytes`。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/synthesize-speech.ts:1-115](file://packages/agent-tools/src/cloud/matrix-tools/tools/synthesize-speech.ts#L1-L115)

### submit_video_generation

这是整个模块里最复杂的工具，实现了异步 V2 视频生成契约与多重本地约束。

#### 模式选择与参数归一化

| 维度 | MiniMax-H3 | MiniMax-Hailuo-2.3 |
|---|---|---|
| 推荐质量 | 更高，且可从 prompt 原生生成同步音轨 | 接受恰好一张图 |
| Keyframe 模式 | 自适应比例 | 不支持 keyframe 自适应方式 |
| Reference 模式 | 支持图像、视频、音频集合 | 不支持参考集合 |
| duration | 4–15 整数 | 只能 6 或 10 |
| resolution | 768P 或 2K，缺省 2K | 768P 或 1080P |
| ratio | 六个固定比例或 adaptive | 由模式决定 |

有效比例计算规则：H3 keyframe 模式固定为 `adaptive`；reference 模式缺省 `adaptive`，也接受具体比例；text-only 模式不接受 `adaptive`；Hailuo-2.3 直接使用用户传参。有效分辨率同理：H3 缺省 2K。

#### 去重保护

同一个 session、turn 和规范化 body 组成的哈希放入进程内 `Set`。由于每个 turn 会重建工具实例，这种“相同 turn 内去重”是在内存层面防止 LLM 反复提交相同任务。重复提交会返回专门的重复提交结果，而不是再次计费。

#### 文件规格

| 媒体类型 | 最大大小 | 其它限制 |
|---|---|---|
| 引用图像 | 30 MB | H3：`.jpg/.jpeg/.png/.webp/.heic/.heif`；Hailuo-2.3：`.jpg/.png/.webp` |
| 引用视频 | 50 MB | H.264/AVC 或 H.265/HEVC，2–15 秒；全部参考视频总时长最多 15 秒；宽高 [256, 5760]；纵横比 [0.4, 2.5]；帧率 [23.976, 60] |
| 引用音频 | 15 MB | `.wav/.mp3`，2–15 秒；引用音频总时长最多 15 秒；必须搭配至少一个图像或视频 |

Hailuo-2.3 的总引用文件上限是 12，H3 的三个集合各自分别受限但总和仍不能超过 12。

#### 公开 URL 与工作区路径的区别

公开 HTTP/HTTPS 链接不下载、不上传，原样透传。工作区路径会被护栏、校验并通过专用公共上传流处理。这个区别很重要：公开视频链接必须按顺序提供 `reference_video_duration_seconds`，因为工具不会为了推断时长而下载它们。

#### 幂等和错误边界

提交失败、超时或 HTTP 失败都应理解为“本轮没有可靠任务”，不应该反推任务已创建并重试。只有在 `submit_video_generation` 返回了 `task_id` 后才能用 `query_video_generation` 轮询。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:230-418](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L230-L418)
- [packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts#L1-L200)

### query_video_generation

这是一个只读查询：验证 model 必须是 `MiniMax-H3` 或 `MiniMax-Hailuo-2.3`，然后查状态。

- 状态不是 `succeeded` 时返回完整响应，不产生新计费。
- 状态是 `succeeded` 但缺少 `video_url` 时返回 `missing_video_url`。
- 成功且有 `video_url` 时立即下载到 `output_file_path`。
- 工具注释指出：H3 的签名 URL 有效期约为 9 小时，因此只在查询到成功时立即下载，而不是长期缓存地址。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:418-470](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L418-L470)
- [packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts:1-110](file://packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts#L1-L110)

### gen_videos、batch_text_to_video、batch_image_to_video

这三个旧式同步工具仍然保留，面向历史调用方，并在下载成功后进行 AIGC 资产登记。

它们的批量实现遵循共同范式：

1. 校验长度一致性，不匹配即返回 `length_mismatch`。
2. 对每个请求生成 `slot_<i>.mp4` 占位。
3. 按服务端返回的 `slot_<i>.` 前缀恢复到 LLM 指定的本地输出路径。
4. `success_items` 和 `failed_items` 分别处理。
5. 单个槽位下载失败只记录到 `per_request`，不阻止其它槽位。
6. 路径越界的 `FileTransferError` 例外：它直接返回失败结果。
7. 成功下载后尝试水印资产登记。

`batch_text_to_video` 的 `prompt_list` 与 `output_file_path_list` 必须等长，可选 `duration_list`、`resolution_list`；`batch_image_to_video` 的图像列表、提示列表、引用类型、时长和分辨率列表也都必须平行对齐。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts:470-645](file://packages/agent-tools/src/cloud/matrix-tools/tool-defs.ts#L470-L645)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-video.ts:1-184](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-video.ts#L1-L184)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-image-to-video.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-image-to-video.ts#L1-L200)
- [packages/agent-tools/src/cloud/matrix-tools/tools/gen-videos.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/tools/gen-videos.ts#L1-L200)

### batch_synthesize_speech、batch_text_to_audio、batch_text_to_music

三个批量语音/音频工具结构相似：都是 N 个 request → `success_items`/`failed_items` → 通过 `slot_<i>.mp3` 恢复到 LLM 指定的本地路径。

区别主要在 body 字段：

| 工具 | 主要输入字段 | 输出格式 |
|---|---|---|
| `batch_synthesize_speech` | text、voice_id、speed、volume、pitch、emotion | mp3 |
| `batch_text_to_audio` | text、voice_id、speed、volume、pitch、emotion | mp3 |
| `batch_text_to_music` | prompt、lyrics、sample_rate、bitrate、format | mp3、wav 或 pcm |

`batch_text_to_music` 会根据 `format` 选择后缀：非 wav 和非 pcm 一律使用 mp3，因此生成的 `output_file` 占位后缀就是最终希望的后缀。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-synthesize-speech.ts:1-178](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-synthesize-speech.ts#L1-L178)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-audio.ts:1-177](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-audio.ts#L1-L177)
- [packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-music.ts:1-181](file://packages/agent-tools/src/cloud/matrix-tools/tools/batch-text-to-music.ts#L1-L181)

### get_voice_list

最简单的 Pattern A 工具：无输入、无文件 I/O。返回 voice_id 与 voice_name 的数据结构，由上层 JSON 序列化和结果截断机制统一处理。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/get-voice-list.ts:1-42](file://packages/agent-tools/src/cloud/matrix-tools/tools/get-voice-list.ts#L1-L42)

### audios_understand 与 videos_understand

两者都是 Pattern B，把 `audio_info` / `video_info` 列表的 `file_path` 批量上传并调用云端理解模型。`videos_understand` 明确限制每调用最多 5 个视频；客户端不应循环逐项调用，而是尽量一次提交。

这两个工具都不下载制品，结果只是文本。因此它们适合“拿到云端分析段落，不再持有二进制文件”的场景，也更适合需要把结果进一步喂给下一个 LLM step 的流程。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts:1-68](file://packages/agent-tools/src/cloud/matrix-tools/tools/audios-understand.ts#L1-L68)
- [packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts:1-68](file://packages/agent-tools/src/cloud/matrix-tools/tools/videos-understand.ts#L1-L68)

## ask-user 交互工具族详解

### 统一导出与工具定义

`ask-user/index.ts` 是一个薄聚合层，把所有定义、本地实现、参数准备和能力控制重新导出，使 desktop 和 cloud 都能使用相同的导出面。

`LocalAskUserToolDef` 和 `LocalFeatureEnableToolDef` 由 `defs.ts` 提供，分别绑定到 `LocalAskUserTool` 和 `LocalFeatureEnableTool`。前者面向一般问答问卷，后者专门用于功能启用同意提示。

**本节源**
- [packages/agent-tools/src/ask-user/index.ts:1-8](file://packages/agent-tools/src/ask-user/index.ts#L1-L8)

### 类型契约

`types.ts` 定义了三件核心事情：

1. `LocalAskUserSyncOutcome`：同步等待可能结束于 `answered`、`dismissed`、`new_message`、`new_message_queued`。
2. `LocalAskUserV2BeginResult`：包含 `requestId`、`schemaVersion`、`stepCount`、`responseMode`、`policyOverridden`、`outcome`。
3. `LocalAskUserBeginResult`：同时兼容旧版简单开始结果、新版 v2 结果和 v3 的“被抑制”结果。
4. `AskUserAdapter<TContext>`：host 侧适配器，工具只负责 `begin(ctx, input, signal?)`。

`answered` 可携带 `autoSelected: true`，表示 Goal 模式下超时后选择了各问题的推荐选项。代码强调：这不是用户的选择，不能在结果中暗示为用户决策。

**本节源**
- [packages/agent-tools/src/ask-user/types.ts:1-79](file://packages/agent-tools/src/ask-user/types.ts#L1-L79)

### 本地实现：TUI 与 headless 行为

`local-ask-user.ts` 的实现很薄，真正行为来自 `adapter.begin`，但它决定了：

- 工具结果文字应该说什么。
- `waiting_for_user` 何时是 false。
- v2 问卷永远不会把 Turn 标记为正在暂停等待。
- 旧版问卷返回 `terminate: true`，让 legacy 宿主知道要挂起本轮。

v2 结果的分支包括：

| 情况 | 行为 |
|---|---|
| `async` 模式 | 不调用 wait，告诉模型继续做不依赖答案的工作 |
| `async` 被策略改写 | 说明用户设置要求在本 context 中改为同步等待 |
| `answered` 且 `autoSelected` | 明确说明是自动选择，不是用户选择 |
| `answered` 且正常回答 | 返回回答内容 |
| `new_message` | 让用户消息主导，问题保持开放 |
| `new_message_queued` | 本轮结束后才处理，当前轮应立即结束 |
| `new_message_queued` 且 `notAsked` | 新消息早于提问就已入队，问题从未显示 |
| `dismissed` 且 `expired` | 问题过期，不能再问 |
| `dismissed` 且 `superseded` | 被更新指令覆盖，不能再问 |

这些文字经过精简，避免重复工具 description 的内容，同时保持 async 模式的“不得假设决定性答案”这条规则只出现一次。

**本节源**
- [packages/agent-tools/src/ask-user/local-ask-user.ts:1-182](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L182)

### 参数标准化与兜底

`prepare-askUserArguments.ts` 处理的主要问题是：LLM 生成的 questionnaire 经常不符合最新版本。

```mermaid
flowchart TD
    Args["prepareAskUserArguments(args)"] --> RecordCheck{"是普通对象?"}
    RecordCheck -->|否| ReturnAsIs["原样返回"]
    RecordCheck -->|是| StripRetired["删除 requiresExplicitResponse"]
    StripRetired --> TopStepCheck{"顶层已有 question 和 options?"}
    TopStepCheck -->|是| WrapToSteps["套进 steps[0]"]
    TopStepCheck -->|否| KeepAsIs["保持原 shape"]
    WrapToSteps --> UnwrapItems["unwrapLegacyItems(steps.item)"]
    KeepAsSteps --> NormalizeSteps["normalizeLegacyAskUserStep()"]
    UnwrapItems --> NormalizeSteps
    NormalizeSteps --> NormalizeOption["recommended 字符串转布尔"]
    NormalizeOption --> MultiSelectFix["multiSelect 转 selectionMode"]
    MultiSelectFix --> Normalized["返回标准化参数"]
```

**图表来源**
- [packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts:60-152](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts#L60-L152)

关键兼容规则：

| LLM 习惯 | 修复方式 |
|---|---|
| 顶层直接放 `question` 和 `options` | 装入 `steps[0]` |
| `steps.item` 包裹 | 展开为数组 |
| `steps.options.item` 包裹 | 展开为数组 |
| `recommended` 是 `"true"` / `"false"` | 转为布尔 |
| `multiSelect` 是布尔或字符串 | 映射为 `selectionMode` |
| `requiresExplicitResponse` | 删除并记录 log，不影响语义 |

如果修复过程中无法确定正确 shape，代码保留原对象，让后续 schema 校验关闭失败。这是一种“保守降级”：宁可校验失败，也不要静默生成语义错误的问卷。

**本节源**
- [packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts:1-59](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts#L1-L59)
- [packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts:60-152](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts#L60-L152)

### 功能启用能力开关

`local-feature-enable.ts` 把 `featureKey` 转成 `{ mode: 'feature-enable', modePayload: { featureKey } }` 传给同一 adapter。

它与普通 question 的重要区别有两点：

1. **绝不能静默跳过**。如果 adapter 返回 suppressed，说明当前宿主不知道如何处理“功能启用”审批，实现上应当抛错，而不是假装用户已同意。
2. **始终期望 `terminate: true`**：功能启用必须等到用户在本地界面做出决定。

**本节源**
- [packages/agent-tools/src/ask-user/local-feature-enable.ts:1-51](file://packages/agent-tools/src/ask-user/local-feature-enable.ts#L1-L51)

### 从 prompt 调用 ask-user 的方式

虽然具体 UI 由宿主实现，但调用形状遵循稳定契约。以下示意只描述数据结构，不含真实密码或密钥。

```json
{
  "mode": "questionnaire",
  "title": "Video specifications",
  "steps": [
    {
      "question": "Which video model should I use?",
      "description": "Choose between higher native sound quality and the more established pipeline.",
      "options": [
        {"label": "H3.0 (Recommended)", "recommended": true},
        {"label": "H2.3"}
      ],
      "selectionMode": "single"
    },
    {
      "question": "What duration in seconds?",
      "options": [
        {"label": "6"},
        {"label": "10"},
        {"label": "15"}
      ]
    }
  ],
  "async": false
}
```

注意事项：

- `steps` 和 `options` 必须是字面量 JSON 数组，不要包成 `{ item: [...] }`。
- 推荐使用 `selectionMode` 而不是已经废弃的 `multiSelect`。
- 需要用户确认的关键步骤不应设为 `async`，否则可能因用户策略被改回同步。
- 对于可能改变交付方向的步骤，模型不得自行假设答案；对于非关键补充信息，可以在明确标注为假设的前提下继续。

**本节源**
- [packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts:1-59](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts#L1-L59)
- [packages/agent-tools/src/ask-user/local-ask-user.ts:1-60](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L60)

## 桌面端装配与输出限制

### 环境变量与 Endpoint 装配

`desktop/matrix-env.ts` 提供区域和构建环境到 Base URL 的映射：

| 变量 | 含义 |
|---|---|
| `MATRIX_BASE_URL` | 最高优先级；覆盖 Managed Base URL |
| `MAVIS_REGION` | 合法值为 `cn` 或 `en`，其他值视为 `en` |
| `MAVIS_BUILD_ENV` | `dev`、`test`、`staging`、`prod`，非法值回退到 `dev` |

`getDesktopMatrixEndpoint` 的输出包含：

- `baseUrl`：去掉末尾斜杠的 Base URL。
- `managed`：是否为受管地址。
- `explicitToken`：非 managed 地址时才保存 `MATRIX_TOKEN`。

因此，如果使用受管地址，token 来自登录态；如果用自定义 `MATRIX_BASE_URL`，则必须设置 `MATRIX_TOKEN`。

**本节源**
- [packages/agent-tools/src/desktop/matrix-env.ts:1-76](file://packages/agent-tools/src/desktop/matrix-env.ts#L1-L76)

### DesktopMatrixClient 与执行上下文

`desktop/matrix-client.ts` 实现了 `MatrixExecutor`，因此 `cloud/matrix-tools` 下的所有工具可以直接复用。

`DesktopMatrixClient` 负责：

- 解析 `baseUrl`、`accessToken`、`authContextGetter`、`endpoint`。
- 选择 managed 登录 token 还是显式 `MATRIX_TOKEN`。
- 构建 `Authorization`、`User-Agent`、routing header。
- 把 `/matrix/api/v1/mcp/...` 转为本地 gateway 的 `/mavis/api/v1/mcp/...`。
- 把远端 `{ code, message, ...payload }` 归一化为 `{ base_resp, ...payload }`。
- 对超长请求设置更大的 Undici dispatcher 超时，留出缓冲以免响应体尚未到达就被误判超时。

```mermaid
flowchart TD
    Env["getDesktopMatrixEndpoint(process.env)"] --> Endpoint{"MATRIX_BASE_URL 已设置?"}
    Endpoint -->|是| Override["使用 normalizeMatrixBaseUrl"]
    Endpoint -->|否| Managed["按 MAVIS_REGION 与 MAVIS_BUILD_ENV 查找受管地址"]
    Override --> TokenCheck{"managed ?"}
    Managed --> TokenCheck
    TokenCheck -->|是| UseLogin["使用 managed login"]
    TokenCheck -->|否| RequireToken["读取 MATRIX_TOKEN"]
    RequireToken --> Headers["buildHeaders()"]
    UseLogin --> GetAccessToken["读取 authContextGetter 或 authContext"]
    GetAccessToken --> HasToken{"有 token?"}
    HasToken -->|否| AuthRequired["抛出 DesktopMatrixAuthError"]
    HasToken -->|是| Ready["可作为 MatrixExecutor 提供给工具"]
```

**图表来源**
- [packages/agent-tools/src/desktop/matrix-env.ts:40-76](file://packages/agent-tools/src/desktop/matrix-env.ts#L40-L76)
- [packages/agent-tools/src/desktop/matrix-client.ts:130-260](file://packages/agent-tools/src/desktop/matrix-client.ts#L130-L260)

`buildHeaders` 是凭据保护的第一道防线：没有 token 时抛出 `DesktopMatrixAuthError`，并把 reason 设为 `managed_login` 或 `matrix_token`。`MatrixAuthRequiredError` 的错误名保持向后兼容，使得独立打包 reader 仍可识别。

`normalizeMatrixToolResponse` 则保证了 cloud tools 对 `base_resp` 的判断逻辑对旧版 gateway 同样适用。

**本节源**
- [packages/agent-tools/src/desktop/matrix-client.ts:1-200](file://packages/agent-tools/src/desktop/matrix-client.ts#L1-L200)
- [packages/agent-tools/src/desktop/matrix-client.ts:260-376](file://packages/agent-tools/src/desktop/matrix-client.ts#L260-L376)

### 输出限制与压缩

`output-limit.ts` 不只服务于 desktop 原生工具，也为 cloud matrix 工具提供统一的“文本输出压缩”语义。它对外暴露两类裁剪策略：

| 策略 | 行为 |
|---|---|
| `prefix_lines` | 保留头部若干行，直到接近上限 |
| `head_tail_lines` | 保留前约 45% 和后约 55% 的行，中间省略 |

同时定义了多个预算常量：

| 常量 | 含义 |
|---|---|
| `DESKTOP_GREP_CONTENT_MAX_BYTES` | grep 预览字节上限 |
| `DESKTOP_READ_TEXT_MAX_BYTES` | 文本读取上限 |
| `DESKTOP_BASH_MAX_BYTES` | bash 输出默认上限 |
| `DESKTOP_BASH_PREVIEW_BYTES` | 预览剩余可用空间 |
| `DESKTOP_BASH_MAX_OUTPUT_BYTES` | bash 结果最大字节数 |
| `DESKTOP_BASH_MAX_PENDING_OUTPUT_BYTES` | 队列中累积上限 |
| `PTC_CHILD_FULL_OUTPUT_MAX_BYTES` | PTC 子调用的完整输出上限 |

一个重要分支是 `isPtcChildCall`：如果 `ctx.parentToolCallId` 非空，说明这是 run_code 程序内的子调用，此时跳过这些输出上限，让程序得到完整结果，避免大量分页读取。子调用的大小另有 PTC bridge 的 16 MiB 单结果限制约束。

`applyDesktopTextLimit` 会比较新结果与旧结果；如果没有截断、也没有变化就直接返回原结果，减少不必要的对象分配。

**本节源**
- [packages/agent-tools/src/desktop/output-limit.ts:1-200](file://packages/agent-tools/src/desktop/output-limit.ts#L1-L200)
- [packages/agent-tools/src/desktop/output-limit.ts:201-341](file://packages/agent-tools/src/desktop/output-limit.ts#L201-L341)

## 依赖关系分析

cloud matrix 工具依赖方向是单向的，没有环形导入：

```mermaid
graph LR
    Web["web-search.ts"] --> Client["client.ts"]
    Understand["*-understand.ts"] --> Client
    Transcribe["transcribe-audio.ts"] --> FileTransfer["file-transfer.ts"]
    Synthesis["*-synthesize*.ts"] --> Client
    Synthesis --> Aigc["aigc-helpers.ts"]
    Batch["batch-*.ts"] --> Client
    Batch --> FileTransfer
    Batch --> Aigc
    VideoGen["submit-video-generation.ts"] --> Iso["iso-bmff-duration.ts"]
    VideoGen --> PathGuard["path-guard.ts"]
    Submit["submit-video-generation.ts"] --> Defs["tool-defs.ts"]
    Query["query-video-generation.ts"] --> Defs
    AllTools["tools/*.ts"] --> Defs
    Client --> Types["types.ts"]
    FileTransfer --> Types
```

**图表来源**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts:60-160](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L60-L160)
- [packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts:1-30](file://packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts#L1-L30)

ask-user 侧依赖更浅：

```mermaid
graph TB
    Index["ask-user/index.ts"] --> Defs["defs.ts"]
    Index --> LocalAsk["local-ask-user.ts"]
    Index --> Feature["local-feature-enable.ts"]
    Index --> Prepare["prepare-ask-user-arguments.ts"]
    Index --> Types["types.ts"]
    LocalAsk --> Types
    LocalAsk --> Defs
    Feature --> Defs
    Feature --> Types
    Prepare --> Prepare
```

**图表来源**
- [packages/agent-tools/src/ask-user/index.ts:1-8](file://packages/agent-tools/src/ask-user/index.ts#L1-L8)
- [packages/agent-tools/src/ask-user/local-ask-user.ts:1-30](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L30)

`index.ts` 把 `matrix-tools` 暴露给上层的 API 可分为四组：

1. 工具构造与名称：`buildMatrixTools`、`MATRIX_TOOL_NAMES`。
2. 调用封装：`callMatrixTool`、`callMatrixToolRaw` 及其 options/result 类型。
3. 基础设施类型：`MatrixExecutor`、`MatrixMediaClient`、`MatrixToolContext`、`MatrixToolLogger`、各种 upload/download 选项。
4. 错误与防护：`MatrixAuthRequiredError`、`MatrixMediaError`、`readMatrixAuthRequiredReason`、`readMatrixGatewayBackend`、`readMatrixMediaErrorKind`、`FileTransferError`、`uploadInputFile`、`downloadOutputFile` 等。

这种分层意味着：测试可以只提供 `postJson` mock，而不必启动真实桌面 HTTP 层；host 也可以把 `matrixLogger` 接入已有 observability 系统。

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/index.ts:1-230](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L230)

## 性能与可靠性特性

### 网络超时与重试

现有代码对“超时应不要自动重试”采取了严格立场，尤其体现在异步视频生成中。工具注释明确要求：submit 的任何失败都不应被视为“任务已成功创建”，不能自动重试 submit；只能在下一轮收到新用户请求后重试，并通过 `query_video_generation` 轮询状态。

请求级超时分布为：

| 层级 | 超时来源 |
|---|---|
| 工具层 | `callMatrixTool` / `callMatrixToolRaw` 从 `MATRIX_TOOL_TIMEOUTS` 取默认，可被 `timeoutMs` 覆盖 |
| 桌面客户端层 | `DEFAULT_TIMEOUT_MS` 为 120 秒 |
| Undici dispatcher | 大于 280 秒的请求才会使用放宽的 headers/body 超时 |
| 下载层 | `downloadOutputFile` 转发 `timeoutMs` |
| 中转端 | abort 信号会在上游轮询停止或被客户端超时触发时短路 |

### 敏感凭据保护

凭据相关保护有多个层次：

1. `DesktopMatrixClient.buildHeaders` 在没有 token 时抛错，不让空或 undefined 的 Bearer 进入网络栈。
2. `MatrixAuthRequiredError` 的 reason 明确区分 managed login 与 custom backend 的 `MATRIX_TOKEN`。
3. `desktop/matrix-client.ts` 的错误类保留 `backend` 字段，帮助定位是受管凭据缺失还是自定义后端凭据缺失。
4. HTTP 非 2xx 响应只保留前 500 字符作为预览，避免把大量敏感响应体打印到普通日志。
5. 工具失败统一通过固定 enum 和固定错误码描述，不把下游业务详情原样输出。
6. `callMatrixTool` 返回文本时已删除 `base_resp`，减少 `status_msg` 等可能残留的服务端消息。
7. `callMatrixToolRaw` 会把远端非 0 的 `code` 识别为固定业务失败，并通过 warning 日志只记录最小必要上下文。

### 文件传输大小限制

大小限制在不同场景有不同位置：

| 场景 | 限制位置 | 限制值 |
|---|---|---|
| 视频提交引用图像 | `submit-video-generation.ts` | 30 MB |
| 视频提交引用视频 | 同上 | 50 MB |
| 视频提交引用音频 | 同上 | 15 MB |
| ISO BMFF 头解析 | `iso-bmff-duration.ts` | 安全整数边界、payload ≥ 20 字节 |
| Bash/Pgrep/read 输出 | `output-limit.ts` | 数千至数十万字节级别预算 |
| PTC 子调用输出 | `output-limit.ts` | 8 MiB |
| PTC bridge 单结果 | 外部 PTC contract | 16 MiB |
| 输出路径 | `file-transfer.ts` | 必须落在 workspace root |

下载阶段还有一个重要保护：`downloadOutputFile` 的路径解析只用真正的 workspace root，即使工具通过额外输入根可读到数据附件，也不能把这些附件目录变成可写输出目标。

### CI 和无 TUI 环境中的行为

ask-user 在 headless 或 CI 环境的处理方式不是无限期阻塞：

- 旧版问卷回到 legacy 协议：工具返回 `terminate: true`，宿主应暂停本轮并等待用户消息。
- v2 问卷返回 `responseMode`、`stepCount`、`policyOverridden` 和 `outcome`，Turn 不会被动挂起。
- 若 60 秒内无人回答，Goal 模式返回 `autoSelected`，明确提示这是自动推荐的选项，而不是用户回复。
- 若新消息已进入队列，`new_message_queued` 会告诉模型结束本轮。
- 若消息在进入提问前就已经入队，`notAsked` 表明问题根本没有显示，无需询问。

这意味着 CI 不必模拟完整 TUI；它只需要消费 `waiting_for_user`、`outcome.kind`、`auto_selected` 和 `notAsked` 等字段。

**本节源**
- [packages/agent-tools/src/ask-user/local-ask-user.ts:1-182](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L182)
- [packages/agent-tools/src/desktop/matrix-client.ts:1-200](file://packages/agent-tools/src/desktop/matrix-client.ts#L1-L200)
- [packages/agent-tools/src/desktop/output-limit.ts:1-200](file://packages/agent-tools/src/desktop/output-limit.ts#L1-L200)

## 故障排查指南

### 认证相关失败

| 现象 | 诊断方式 | 建议操作 |
|---|---|---|
| `MatrixAuthRequiredError` | 用 `readMatrixAuthRequiredReason` 提取 `managed_login` 或 `matrix_token` | 受管环境引导用户登录；自定义 `MATRIX_BASE_URL` 设置 `MATRIX_TOKEN` |
| `DesktopGatewayHttpError.statusCode` 为 401/403 | 查看 `backend` 字段 | 区分 managed 登录失效还是自定义 token 失效 |
| 工具返回 `MATRIX_TOOL_AUTH_REQUIRED` | 文案已提示需要登录或设置 token | 不要在用户完成认证前立即重试 |
| `MATRIX_TOOL_REQUEST_FAILED` | 查看 `failure_cause` 与可选 `http_status` | 按网络、超时、无效响应等分支分别处理 |
| `MATRIX_TOOL_BUSINESS_FAILED` | 查看数值 `status_code` | 业务失败不展示 `status_msg`，由上层决定 UI 文案 |

### 文件传输失败

| 错误 kind | 含义 | 常见原因 |
|---|---|---|
| `input_not_found` | 上传阶段找不到文件 | LLM 先列路径但未先写出 |
| `input_upload_failed` | OSS 上传失败或返回空链接 | 权限、bucket、临时链接过期 |
| `path_escapes_workspace` | 输入或输出越界 | 用了 `/tmp`、父目录、或数据附件目录 |
| `output_download_failed` | CDN 下载失败 | 链接过期、网络中断、服务端限流 |
| `output_write_failed` | 磁盘写入失败 | 权限、磁盘满、路径含非法字符 |

如果下载返回的是 `MatrixMediaError(kind='aborted')`，它不会被包装为 `FileTransferError`。这是刻意设计：agent-loop 需要在不产生可重试下载错误的前提下立刻停止本轮。

### 批量工具部分失败

对于 `image_synthesize`、`batch_synthesize_speech`、`batch_text_to_audio`、`batch_text_to_music`、`batch_text_to_video`、`batch_image_to_video`、`gen_videos`，建议读取 `details.per_request`：

| 槽位 status | 解释 |
|---|---|
| `downloaded` | 已成功下载到 `output_file_path` 并记录 `bytes` |
| `failed` | 有 `error` 消息，通常是 `output_url` 为空或下载失败 |
| `missing` | 服务端既没有在 `success_items` 中返回该槽位，也没有在 `failed_items` 中标注 |

### 视频提交问题

| 现象 | 检查点 |
|---|---|
| prompt 过长 | 不超过 `MAX_VIDEO_GENERATION_PROMPT_LENGTH`，即 7000 字符 |
| 参考媒体数量超限 | 引用集合计不超过 12，图像最多 9、视频最多 3、音频最多 3 |
| 引用音频被拒 | 引用音频不能单独使用，必须有图像或视频 |
| 公开视频链接报错 | 必须按相同顺序提供 `reference_video_duration_seconds` |
| 任务被重复提交 | 同一个 session、turn 和规范化 body 只会生效一次 |
| 查询不到结果 | 只在 `submit_video_generation` 返回 `task_id` 后才查询 |
| 下载文件过期 | H3 视频 URL 约 9 小时有效，应在查询成功后下载 |

**本节源**
- [packages/agent-tools/src/cloud/matrix-tools/client.ts:90-170](file://packages/agent-tools/src/cloud/matrix-tools/client.ts#L90-L170)
- [packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts:40-100](file://packages/agent-tools/src/cloud/matrix-tools/file-transfer.ts#L40-L100)
- [packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts:1-110](file://packages/agent-tools/src/cloud/matrix-tools/tools/query-video-generation.ts#L1-L110)
- [packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/tools/submit-video-generation.ts#L1-L200)

## 结论

`cloud/matrix-tools` 把 18 个云端 AI 能力收敛为清晰的 TypeScript tool 族，其核心价值不在复制业务逻辑，而在建立四层稳定边界：

1. **schema 层**：`tool-defs.ts` 是唯一的工具契约来源，字段说明足够让 LLM 学会正确的两阶段视频提交流程。
2. **调用层**：`client.ts` 只负责超时、凭据失败分类、业务状态码和 `ToolResult` 结构。
3. **I/O 层**：`file-transfer.ts` 把路径护栏、OSS 上传和 CD 下载统一为带 `kind` 的错误模型。
4. **优化层**：`aigc-helpers.ts` 在不影响主流程成功的前提下完成水印资产注册；`iso-bmff-duration.ts` 在不解码媒体情况下提供时长信息。

`ask-user` 则用少量文件覆盖了 CLI、TUI 与 headless 三条路径：`types.ts` 定义生命周期契约，`local-ask-user.ts` 定义结果语义，`prepare-ask-user-arguments.ts` 修复 LLM 生成的过时参数，`local-feature-enable.ts` 保证功能启用不能被静默跳过。

在可靠性方面，这套实现优先保障“人类可读的错误原因”和“不落盘的安全输出路径”，同时为大规模工具结果保留 token 预算和 PTC 子调用完整输出通道。对于网络问题，它在异步视频场景明确拒绝隐式重试，而在下载中止场景保留原始 abort，让 agent-loop 自行决定是否结束本轮。

未来扩展建议保持以下约定不变：新增工具仍在 `index.ts` 注册、`MATRIX_TOOL_NAMES` 按既有顺序插入、工具名不带 `matrix_` 前缀、输入文件通过 `*_file_path`、输出文件强制通过 `*_file_path`，并且任何副作用都不能替代真实的用户确认。