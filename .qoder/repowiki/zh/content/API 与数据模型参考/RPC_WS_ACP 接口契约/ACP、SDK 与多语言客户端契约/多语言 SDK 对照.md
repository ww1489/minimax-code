# 多语言 SDK 对照

<cite>
**本文引用的文件**   
- [mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [thread.ts](file://packages/code-sdk/src/thread.ts)
- [args.ts](file://packages/code-sdk/src/args.ts)
- [items.ts](file://packages/code-sdk/src/items.ts)
- [errors.ts](file://packages/code-sdk/src/errors.ts)
- [protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [types.ts](file://packages/code-sdk/src/types.ts)
- [index.ts](file://packages/code-sdk/src/index.ts)
- [client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [_protocol.py](file://packages/code-sdk-python/src/minimax_code/_protocol.py)
- [__init__.py](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [basic.py](file://packages/code-sdk-python/examples/basic.py)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能注意事项](#性能注意事项)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介

`@minimax-ai/code` 的 TypeScript SDK 和 Python SDK 共享同一个底层协议：它们都通过本地 `mcode exec --output-format stream-json` 子进程进行交互，使用 `schemaVersion` 为 `1` 的 JSONL 事件流。TS 端默认暴露异步 Promise API；Python 端在 `async` 实现之上再提供一个同步包装层。理解两端映射后，开发者可以按“创建客户端 → 启动 Thread → 运行 Turn → 消费事件或最终结果 → 关闭线程”的统一流程迁移代码。

## 项目结构

TS SDK 位于 `packages/code-sdk/src`，Python SDK 位于 `packages/code-sdk-python/src/minimax_code`。两端的入口类、选项类型、Thread 生命周期与错误体系基本对称。

```mermaid
graph TB
    subgraph "TypeScript"
        TSIndex["index.ts"]
        TSMCode["mcode.ts"]
        TSThread["thread.ts"]
        TSArgs["args.ts"]
        TSItems["items.ts"]
        TSProtocol["protocol.ts"]
        TSErrors["errors.ts"]
        TSTypes["types.ts"]
    end

    subgraph "Python"
        PYInit["__init__.py"]
        PYClient["client.py"]
        PYSync["sync.py"]
        PYThread["thread.py"]
        PYTypes["types.py"]
        PYProtocol["_protocol.py"]
        PYArgs["_args.py"]
        PYErrors["errors.py"]
        PYItems["_items.py"]
    end

    subgraph "外部进程"
        Mcode["mcode exec stream-json"]
    end

    TSIndex --> TSMCode
    TSIndex --> TSThread
    TSIndex --> TSErrors
    TSMCode --> TSArgs
    TSMCode --> TSThread
    TSThread --> TSArgs
    TSThread --> TSProtocol
    TSThread --> TSItems
    TSProtocol --> TSProtocol
    TSArgs --> TSTypes

    PYInit --> PYClient
    PYInit --> PYSync
    PYInit --> PYThread
    PYInit --> PYTypes
    PYClient --> PYThread
    PYThread --> PYProtocol
    PYThread --> PYItems

    TSThread --> Mcode
    PYThread --> Mcode
```

**图表来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)

**章节来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)

## 核心组件

### TypeScript 端

| TS 名称 | 职责 | 关键约定 |
|---|---|---|
| `MCode` | 解析并检查一次 CLI，复用 `prepareCli()` 缓存。 | `constructor(options)` 接受配置；不直接传参时返回空对象。 |
| `MCode.startThread()` | 新建 Thread，首次 `run()` 才真正创建 Session。 | 参数是 `ThreadOptions`；内部调用 `validateThreadOptions(options, false)`。 |
| `MCode.resumeThread(id, options)` | 继续使用已有 sessionId。 | id 非空；`lightweight` 模式不允许 resume。 |
| `Thread.run(input, options)` | 串行执行一个 Turn，成功后返回 `Turn`。 | 失败抛错；等待 `exec.completed`，否则抛出协议错误。 |
| `Thread.runStreamed(input, options)` | 返回带事件的 `StreamedTurn`。 | 中断迭代即取消 Turn 并释放资源。 |
| `ItemAccumulator` | 将 `item.started/updated/completed` 合并为 `ThreadItem[]`。 | 按 `id` 合并；重复快照去重；未完成的项带 `incomplete: true`。 |

`MCode` 构造函数只保存 `MCodeOptions` 以及由 host 提供的 `configPath`、`childEnv()`、`prepareCli()`。CLI 路径、数据目录、工作目录等均由 host 侧处理，避免把大量运行时字段暴露到公共构造参数中。

**章节来源**
- [mcode.ts:12-40](file://packages/code-sdk/src/mcode.ts#L12-L40)
- [mcode.ts:41-61](file://packages/code-sdk/src/mcode.ts#L41-L61)
- [thread.ts:36-120](file://packages/code-sdk/src/thread.ts#L36-L120)
- [items.ts:15-48](file://packages/code-sdk/src/items.ts#L15-L48)

### Python 端

| Python 名称 | 职责 | 关键约定 |
|---|---|---|
| `minimax_code.MCode` | 与 TS `MCode` 一一对应。 | 参数用 `MCodeOptions` 命名属性。 |
| `SyncMCode` / `SyncThread` | 同步封装；持有独立事件循环。 | 不能在已运行的 event loop 内调用阻塞 API。 |
| `Thread.run(input, options)` | 异步完成一个 Turn。 | 返回值是冻结 dataclass `Turn`。 |
| `Thread.run_streamed(input, options)` | 返回可 `async for` 遍历的 `StreamedTurn`。 | 提前跳出或异常会自动 cancel/close。 |
| `AgentMessageItem` / `ReasoningItem` / `ToolCallItem` | 标准化 item 模型。 | 以 dataclass 而非 dict 暴露；`type` 是字面量常量。 |
| `parse_event_line(...)` | 校验 `schemaVersion`、`type`、`sessionId`、`item`、`result`。 | 未知类型透传，新增事件向后兼容。 |

Python 的 `SyncMCode` 会创建独立 `asyncio` 事件循环，并在 `close()` 时依次让出子进程、关闭 async generator 并关闭循环；`SyncThread.run_streamed()` 会把异步迭代器转换为同步 `Iterator[ThreadEvent]`。

**章节来源**
- [client.py:14-76](file://packages/code-sdk-python/src/minimax_code/client.py#L14-L76)
- [sync.py:31-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L31-L101)
- [thread.py:50-120](file://packages/code-sdk-python/src/minimax_code/thread.py#L50-L120)
- [types.py:106-192](file://packages/code-sdk-python/src/minimax_code/types.py#L106-L192)

## 架构总览

两端都围绕“客户端负责 CLI 发现与版本检查、Thread 负责单次 turn 的子进程生命周期”这一划分。TS 的 `ThreadHost` 接口与 Python 的 `ThreadHost` 类功能等价，仅因语言差异而采用 interface 与类两种形式。

```mermaid
flowchart TD
    App["应用代码"] --> Client["MCode<br/>创建 / resume"]
    Client --> Options["ThreadOptions<br/>cwd / model / permission / mode"]
    Client --> ThreadObj["Thread"]
    ThreadObj --> Validate["验证输入与选项"]
    Validate --> Cli["准备 mcode CLI"]
    Cli --> Spawn["启动 mcode exec stream-json"]
    Spawn --> Stream["JSONL 事件流"]
    Stream --> Parser["protocol.parseEventLine"]
    Parser --> Items["ItemAccumulator<br/>按 id 聚合"]
    Parser --> Result["exec.result"]
    Result --> Turn["Turn / finalResponse"]
    Stream --> Close["release / aclose / SIGINT / SIGKILL"]
```

**图表来源**
- [mcode.ts:41-61](file://packages/code-sdk/src/mcode.ts#L41-L61)
- [thread.ts:60-160](file://packages/code-sdk/src/thread.ts#L60-L160)
- [protocol.ts:11-40](file://packages/code-sdk/src/protocol.ts#L11-L40)
- [items.ts:15-48](file://packages/code-sdk/src/items.ts#L15-L48)
- [thread.py:116-170](file://packages/code-sdk-python/src/minimax_code/thread.py#L116-L170)

## 详细组件分析

### 命令与线程入口

#### TS：`MCode` 与 `Thread`

- `new MCode(options = {})`：`options.configPath` 会被解析为绝对路径保存进 host；其余配置如 `bin`、`dataDir`、`env`、`resolveFromCwd` 通过 `childEnv()` 与 `prepareCli()` 间接影响 CLI 查找与环境变量。
- `startThread(options)`：先调 `validateThreadOptions(options, false)`，再返回新 `Thread(this.host, options, null)`。
- `resumeThread(id, options)`：对非字符串或非空 id 抛出 `MCodeInvocationError`；调用 `validateThreadOptions(options, true)`，传入 `this.sessionId.trim()`。
- `Thread.id`：首个事件携带 sessionId 后变得可用，即使该 turn 失败也可取到。
- `Thread.run(input, options)`：如果 `busy` 为真则抛 `ThreadBusyError`；写入临时 prompt 文件后构建 `buildExecArgs(...)`；成功时返回 `status: 'succeeded'` 且包含 `finalResponse`、`items`、`usage`、`model`、`sessionId`、`turnId`、`durationMs`、`result`。
- `Thread.runStreamed(input, options)`：返回 `{ events }`；事件来源于内部 `stream(started)`，其 finally 保证 `started.released` 始终被 await。

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant MCode as "MCode"
    participant Thread as "Thread"
    participant Process as "mcode exec 进程"
    participant Protocol as "protocol.parseEventLine"

    App->>MCode: "startThread(options)"
    MCode-->>App: "Thread"
    App->>Thread: "run(prompt)"
    Thread->>Thread: "validateRunOptions / busy"
    Thread->>Process: "spawn buildExecArgs(...)"
    Process-->>Thread: "事件流"
    Thread->>Protocol: "逐行解析"
    Protocol-->>Thread: "ThreadEvent"
    Thread->>Thread: "累积 items、捕获 exec.result"
    alt "结果不是 succeeded"
        Thread-->>App: "抛出 MCodeRunError"
    else "成功"
        Thread-->>App: "Promise<Turn>"
    end
    Note over Thread,Process: "结束前 always 释放 busy、删除临时目录"
```

**图表来源**
- [mcode.ts:24-40](file://packages/code-sdk/src/mcode.ts#L24-L40)
- [thread.ts:36-96](file://packages/code-sdk/src/thread.ts#L36-L96)
- [thread.ts:98-160](file://packages/code-sdk/src/thread.ts#L98-L160)
- [protocol.ts:11-40](file://packages/code-sdk/src/protocol.ts#L11-L40)

**章节来源**
- [mcode.ts:12-61](file://packages/code-sdk/src/mcode.ts#L12-L61)
- [thread.ts:20-189](file://packages/code-sdk/src/thread.ts#L20-L189)

#### Python：`MCode`、`SyncMCode`、`SyncThread`

- `MCode(options=None)`：`__init__` 把相对/绝对 `config_path` 写入 `_host`，并把 `_child_env` 与 `_prepare_cli` 作为可调函数传给 `ThreadHost`。
- `start_thread(options=None)`：解析默认值、调用 `validate_thread_options(options, resuming=False)`，并通过 `_with_absolute_cwd` 固定工作目录。
- `resume_thread(thread_id, options=None)`：校验非空 str；允许空 options，此时 cwd 是当前目录的绝对路径。
- `SyncMCode`：初始化自己的 `asyncio.new_event_loop()`；`close()` 优先走 `shutdown_asyncgens()`，避免子进程 transport 残留。
- `SyncThread`：`run()` 调用 `_run(loop, thread.run(...))`；`run_streamed()` 通过 `__anext__()` 拉取，并最终 `aclose()`。

**章节来源**
- [client.py:16-76](file://packages/code-sdk-python/src/minimax_code/client.py#L16-L76)
- [sync.py:31-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L31-L101)

### 命令行与选项解析

TS 的 `args.ts` 同时承担两类职责：

1. `buildExecArgs({ configPath, thread, sessionId, run, systemPromptFile, appendSystemPromptFile })`
   - 固定基础参数：`exec`、`--output-format=stream-json`、`--input=-`、`--input-format=json`、`--cwd=<绝对路径>`。
   - 可选 flag：`--model`、`--effort`、`--permission`、`--prompt-mode`、`--config`。
   - 新建 thread 发 `--mode`，resume 发 `--session <id>`。
   - `run.files` 展开为多个 `--file`；`run.timeoutMs` 转成 `<n>ms`；`run.maxSteps` 转为数字。
2. `validateThreadOptions(options, resuming)`
   - `permission` 只能是 `smart`、`full`、`off`。
   - `mode` 只能是 `standard`、`lightweight`。
   - `resuming && mode === 'lightweight'` 抛 `MCodeInvocationError`。
   - `promptMode` 只能是 `tui`、`coding`、`work`。
3. `validateRunOptions(options)`
   - `timeoutMs` 必须是正整数且不大于 `MAX_TIMEOUT_MS`。
   - `maxSteps` 必须是正整数。

Python 对应的 `types.py` 把同等语义写成 `TypedDict`、`Literal` 与 frozen dataclass，例如：

| 含义 | TypeScript | Python |
|---|---|---|
| 权限 | `PermissionPolicy = 'smart' \| 'full' \| 'off'` | `PermissionPolicy = Literal['smart', 'full', 'off']` |
| 上下文模式 | `ContextMode = 'standard' \| 'lightweight'` | `ContextMode = Literal['standard', 'lightweight']` |
| Prompt 模式 | `PromptMode = 'tui' \| 'coding' \| 'work'` | `PromptMode = Literal['tui', 'coding', 'work']` |
| 线程选项 | `interface ThreadOptions` | `@dataclass ThreadOptions` |
| 运行选项 | `interface RunOptions` | `@dataclass RunOptions` |
| 客户端选项 | `interface MCodeOptions` | `@dataclass MCodeOptions` |

`MCodeOptions.env` 在 Python 端对 `repr()` 做了脱敏，只展示键名。

**章节来源**
- [args.ts:11-99](file://packages/code-sdk/src/args.ts#L11-L99)
- [types.ts:201-232](file://packages/code-sdk/src/types.ts#L201-L232)
- [types.py:26-192](file://packages/code-sdk-python/src/minimax_code/types.py#L26-L192)

### Item 与消息类型

TS 的 `types.ts` 声明了 CLI 契约的全部公开类型：`ExecResultStatus`、`ExecErrorCategory`、`ModelIdentity`、`Usage`、`RawToolCall`、`ExecItem`、各事件类型、`ThreadEvent`、`AgentMessageItem`、`ReasoningItem`、`ToolCallItem`、`ThreadItem`、`Turn`、`StreamedTurn`。

`items.ts` 中的 `ItemAccumulator.apply(event)`：

- 非 `item.*` 事件原样返回 `true`。
- 对于 `item.updated` 且无 `contentDelta` 的快照，若与上一次快照相同且尚未完成，视为重复并返回 `false`。
- 遇到 `contentDelta` 追加文本；有 `content` 则替换文本。
- 保留 `toolCall` 快照；`item.completed` 置 `completed`。
- `items()` 返回首次出现顺序的 `ThreadItem[]`，未知类型丢弃。

Python 端 `types.py` 中对应的是 `AgentMessageItem`、`ReasoningItem`、`ToolCallItem` dataclass，以及组合后的 `ThreadItem` union；`exec.completed` 的结果放在 Python 的 `Turn.final_response`、`Turn.items`、`Turn.session_id`、`Turn.turn_id`、`Turn.duration_ms`、`Turn.result` 等字段上。

**章节来源**
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)
- [types.ts:140-232](file://packages/code-sdk/src/types.ts#L140-L232)
- [types.py:106-192](file://packages/code-sdk-python/src/minimax_code/types.py#L106-L192)

### 协议与事件解析

TS 的 `protocol.ts`：

- 导出 `SUPPORTED_SCHEMA_VERSION = 1`。
- `parseEventLine(line)` 返回 `ThreadEvent | undefined`；空行为 `undefined`。
- 必须存在 `schemaVersion`、`type`、`sessionId`。
- 所有 `item.*` 事件必须有 `item.id` 与 `item.type`。
- `exec.completed` 的 `result` 必须包含正确的 `schemaVersion`、`status`、`sessionId`、`turnId`。
- 任一校验失败抛出 `MCodeProtocolError`；版本不匹配抛出 `MCodeVersionError`。

Python 的 `_protocol.py`：

- 同样导出 `SUPPORTED_SCHEMA_VERSION = 1`。
- 空行返回 `None`。
- JSON 解码失败、`type` 或 `sessionId` 不是字符串、非法 `item`、非法 `exec.result` 都抛 `MCodeProtocolError`。
- 其他未知字段保持为 dict 并透传，使新版 CLI 不会破坏解析逻辑。

```mermaid
flowchart TD
    Line["一行 stdout"] --> Trim["trim() / strip()"]
    Trim --> Empty{"是否为空？"}
    Empty -->|是| Undefined["TS 返回 undefined<br/>Python 返回 None"]
    Empty -->|否| Json["JSON 解码"]
    Json --> DecodeOk{"是否有效？"}
    DecodeOk -->|否| ProtoErr["MCodeProtocolError"]
    DecodeOk --> CheckSchema{"schemaVersion == 1？"}
    CheckSchema -->|否| VersionErr["MCodeVersionError"]
    CheckSchema --> CheckEnvelope{"type / sessionId 有效？"}
    CheckEnvelope -->|否| ProtoErr
    CheckEnvelope --> IsItem{"type 以 item. 开头？"}
    IsItem -->|是| ValidateItem["校验 item.id + type"]
    IsItem -->|否| CompletedCheck
    ValidateItem --> CompletedCheck{"type == exec.completed？"}
    CompletedCheck -->|是| ValidateResult["校验 result.schemaVersion/status/sessionId/turnId"]
    CompletedCheck -->|否| Return
    ValidateResult --> Return["返回 ThreadEvent / ThreadEvent dict"]
```

**图表来源**
- [protocol.ts:11-40](file://packages/code-sdk/src/protocol.ts#L11-L40)
- [_protocol.py:18-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L18-L56)

**章节来源**
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [_protocol.py:1-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L1-L56)

### 错误体系

TS 暴露的错误集中在 `errors.ts`，并由 `index.ts` 统一重新导出：

| 错误 | `name` | 触发场景 |
|---|---|---|
| `MCodeError` | `MCodeError` | 基类，含 `exitCode`、`signal`、`stderr`。 |
| `MCodeInvocationError` | `MCodeInvocationError` | CLI 拒绝调用或 SDK 提前 reject 选项。 |
| `MCodeRunError` | `MCodeRunError` | Turn 非 `succeeded` 或非成功退出码。 |
| `MCodeAbortError` | `AbortError` | 取消或 exit 130。 |
| `MCodeProtocolError` | `MCodeProtocolError` | JSONL 不符合契约或管道断裂。 |
| `MCodeNotFoundError` | `MCodeNotFoundError` | 找不到可用 CLI；有 `installCommand`。 |
| `MCodeVersionError` | `MCodeVersionError` | schema version 或 CLI 版本过低。 |
| `ThreadBusyError` | `ThreadBusyError` | 同一 Thread 已有未完成 Turn。 |

`MCODE_EXEC_EXIT_CODES` 把 CLI 退出码映射为标准含义：`success 0`、`invocation 2`、`config 3`、`runtime 4`、`timeout 6`、`limit 7`、`internal 70`、`cancelled 130`、`brokenPipe 141`。

`errorForResult(result, items, details)`：

- `cancelled` → `MCodeAbortError`。
- 其它非 `succeeded` → `MCodeRunError`，状态至少为 `failed`。

`errorForExit(details)`：按 `invocation`、`cancelled`、`brokenPipe`、`success` 及后续表映射分派，缺失 `exec.completed` 时用 `MCodeRunError`，并附带最后一行 stderr。

Python 端在 `errors.py` 定义同名错误类；`thread.py` 中的 `error_for_result` 与 `error_for_exit` 与 TS 的逻辑一致，只是用 Python 语法表达退出码表与最后几行 stderr。

**章节来源**
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)

### 最小可用代码片段

**TypeScript 推荐写法**

导入出口来自 `@minimax-ai/code` 的顶层 `index.ts`，它重新导出了 `MCode`、`Thread`、全部错误类和 `type * from './types.js'`。典型流程为：

1. `const code = new MCode(options)`；
2. `const thread = code.startThread(ThreadOptions)`；
3. `await thread.run(prompt, { signal?, timeoutMs?, maxSteps? })`；
4. 从返回 `Turn` 读取 `finalResponse`、`items`、`usage`、`model`、`sessionId`、`turnId`、`durationMs`；
5. 用 `try/catch` 区分 `MCodeRunError`、`MCodeAbortError`、`MCodeProtocolError` 等；
6. `await thread.close()` 或在未用完事件流时显式释放。

TS 没有名为 `send(prompt)` 的方法；最接近语义的是 `thread.run()` 与 `thread.runStreamed()`。若需要逐条消费事件，应遍历 `runStreamed().events`，而不是 `messages`；`ItemAccumulator` 提供的是 `items()` 的最终快照。

**Python 等效写法**

示例 `basic.py` 展示了标准流程：`import minimax_code`、构造 `MCode()`、`client.start_thread(ThreadOptions(cwd=".", permission="smart"))`、`await thread.run(prompt)`、输出 `turn.final_response`，随后 `client.resume_thread(thread.id)`。

| 步骤 | TypeScript | Python |
|---|---|---|
| 导入 | 从包根导入 `MCode`、`ThreadOptions` 等 | `from minimax_code import MCode, ThreadOptions` |
| 创建客户端 | `new MCode(options)` | `MCode(MCodeOptions(...))` 或 `MCode()` |
| 创建线程 | `startThread(ThreadOptions)` | `start_thread(ThreadOptions)` |
| 运行对话 | `thread.run(prompt, runOptions)` | `await thread.run(prompt, runOptions)` |
| 读取结果 | `turn.status === 'succeeded'`、`turn.finalResponse` | `turn.final_response`、`turn.status == 'succeeded'` |
| 继续会话 | `code.resumeThread(id)` | `client.resume_thread(id)` |
| 同步封装 | 不使用；原生为 async | `SyncMCode(...).start_thread(...)` |

**章节来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [mcode.ts:24-40](file://packages/code-sdk/src/mcode.ts#L24-L40)
- [thread.ts:36-96](file://packages/code-sdk/src/thread.ts#L36-L96)
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)
- [basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)

## 依赖关系分析

```mermaid
graph LR
    TSIndex["code-sdk index.ts"] --> TSMCode["mcode.ts"]
    TSIndex --> TSThread["thread.ts"]
    TSIndex --> TSErrors["errors.ts"]
    TSIndex --> TSArgs["args.ts"]
    TSMCode --> TSArgs
    TSMCode --> TSThread
    TSThread --> TSArgs
    TSThread --> TSProtocol["protocol.ts"]
    TSThread --> TSItems["items.ts"]
    TSProtocol --> TSErrors
    TSArgs --> TSTypes["types.ts"]
    TSThread --> TSTypes

    PYInit["minimax_code __init__.py"] --> PYClient["client.py"]
    PYInit --> PYSync["sync.py"]
    PYInit --> PYThread["thread.py"]
    PYInit --> PYTypes["types.py"]
    PYClient --> PYThread
    PYThread --> PYProtocol["_protocol.py"]
    PYThread --> PYTypes
    PYSync --> PYClient
```

**图表来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)

### 模块映射

| 职责 | TypeScript | Python |
|---|---|---|
| 客户端入口 | `mcode.ts` 中的 `MCode` | `client.py` 中的 `MCode` |
| 同步封装 | 不适用 | `sync.py` 中的 `SyncMCode` / `SyncThread` |
| 线程与轮次 | `thread.ts` 中的 `Thread` | `thread.py` 中的 `Thread` |
| 协议解析 | `protocol.ts` 中的 `parseEventLine` | `_protocol.py` 中的 `parse_event_line` |
| 类型定义 | `types.ts` | `types.py` |
| Item 聚合 | `items.ts` 中的 `ItemAccumulator` | `_items.py` |
| 选项与 CLI 参数 | `args.ts` | `_args.py` |
| 错误 | `errors.ts` | `errors.py` |
| 公开重导出 | `index.ts` | `__init__.py` |

### 方法名与成员映射

| TypeScript | Python | 说明 |
|---|---|---|
| `MCode.constructor(options)` | `MCode.__init__(options)` | TS 使用 `MCodeOptions`；Python 使用同命 dataclass。 |
| `MCode.startThread(options)` | `MCode.start_thread(options)` | snake_case。 |
| `MCode.resumeThread(id, options)` | `MCode.resume_thread(thread_id, options)` | 第二个参数仍叫 `options`。 |
| `Thread.id` | `Thread.id` | 均可能为 `null` 或 `None`。 |
| `Thread.run(input, options)` | `Thread.run(input, options)` | Python 为 `async`。 |
| `Thread.runStreamed(input, options)` | `Thread.run_streamed(input, options)` | TS 返回 `Promise<StreamedTurn>`；Python 返回 `StreamedTurn`。 |
| `StreamedTurn.events` | `StreamedTurn.events` | TS 为 `AsyncGenerator`；Python 为 `AsyncIterator`。 |
| `StreamedTurn.aclose()` | `StreamedTurn.aclose()` | 两者语义一致。 |
| `MCode.options.bin` | `MCodeOptions.bin` | Python 支持 `$MCODE_BIN` 与 `PATH` 查找。 |
| `MCode.dataDir` | `MCodeOptions.data_dir` | 映射到子进程 `MINIMAX_DATA_DIR`。 |
| `ThreadOptions.permission` | `ThreadOptions.permission` | 同为 enum/Literal。 |
| `ThreadOptions.mode` | `ThreadOptions.mode` | TypeScript 命名为 `mode`；Python 也用 `mode`。 |
| `ThreadOptions.promptMode` | `ThreadOptions.prompt_mode` | 这是命名风格差异之一。 |
| `ThreadOptions.systemPrompt` | `ThreadOptions.system_prompt` | 命名风格差异。 |
| `ThreadOptions.appendSystemPrompt` | `ThreadOptions.append_system_prompt` | 命名风格差异。 |
| `RunOptions.timeoutMs` | `RunOptions.timeout_ms` | 命名风格差异。 |
| `RunOptions.maxSteps` | `RunOptions.max_steps` | 命名风格差异。 |
| `Turn.finalResponse` | `Turn.final_response` | 命名风格差异。 |
| `Turn.sessionId` | `Turn.session_id` | 命名风格差异。 |
| `Turn.turnId` | `Turn.turn_id` | 命名风格差异。 |
| `Turn.durationMs` | `Turn.duration_ms` | 命名风格差异。 |
| `Turn.model` | `Turn.model` | Python 可能为 `None`。 |
| `Turn.usage` | `Turn.usage` | Python 可能为 `None`。 |
| `ThreadBusyError` | `ThreadBusyError` | 两端均有。 |
| `MCODE_EXEC_EXIT_CODES` | `MCODE_EXEC_EXIT_CODES` | 错误码集合保持一致。 |

### 语义差异要点

1. **异步语义**  
   TS 的 `run()` 返回 `Promise<Turn>`，原生就是 async。Python 的 `Thread.run()` 是 `async def`；只有 `SyncMCode` 和 `SyncThread` 提供真正的 blocking API。
2. **命名风格**  
   TS 偏好 camelCase；Python 的属性/字段偏好 snake_case，但 `client.py` 的 `MCode` 仍然保持 `resume_thread(thread_id, options)` 的 `options` 命名，而非 `run_options`。
3. **错误对象形态**  
   两边都有 `MCodeError`、`MCodeRunError`、`MCodeAbortError`、`MCodeProtocolError`、`MCodeInvocationError`、`MCodeNotFoundError`、`MCodeVersionError`、`ThreadBusyError`。TS 的 `MCodeAbortError.name` 是 `AbortError`；`stderr`、`exitCode`、`signal`、`sessionId`、`items` 等字段两侧语义一致。
4. **类型导出位置**  
   TS 从 `@minimax-ai/code` 顶层 `index.ts` 通过 `export type * from './types.js'` 暴露全部类型。Python 在 `minimax_code/__init__.py` 的 `__all__` 中列出 `AgentMessageItem`、`ExecError`、`ExecItem`、`ExecResult`、`ModelIdentity`、`ReasoningItem`、`RunOptions`、`StreamedTurn`、`ThreadEvent`、`ThreadItem`、`ThreadOptions`、`ToolCallItem`、`Turn`、`Usage`。
5. **取消语义**  
   TS 使用 `AbortSignal`；Python 的 `_TurnIterator`、`StreamedTurn.cancel()`、`_close_in_background()`、SIGINT/SIGKILL backstop 共同实现相似效果，但在 Python 里由 `StreamedTurn` 内部管理关闭任务。
6. **线程工具调用结果**  
   两端都在 `item.tool_call` / `raw_tool_call` 中传递实验性快照，SDK 不对具体工具 input/output 做稳定承诺；TS 还额外在 `ToolCallItem` 暴露 `toolCall`。
7. **缺少能力的降级表现**  
   协议层允许未知事件类型透传；TS 和 Python 都要求已知信封字段（`schemaVersion`、`type`、`sessionId`）和新版可能增加的 `item.*` 字段存在。`ThreadEvent` 类型设计也鼓励调用方使用 `switch` 时保留 default 分支。

**章节来源**
- [mcode.ts:12-61](file://packages/code-sdk/src/mcode.ts#L12-L61)
- [client.py:14-76](file://packages/code-sdk-python/src/minimax_code/client.py#L14-L76)
- [sync.py:31-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L31-L101)
- [types.ts:201-232](file://packages/code-sdk/src/types.ts#L201-L232)
- [types.py:106-192](file://packages/code-sdk-python/src/minimax_code/types.py#L106-L192)
- [__init__.py:32-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L32-L66)
- [protocol.ts:20-63](file://packages/code-sdk/src/protocol.ts#L20-L63)
- [_protocol.py:18-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L18-L56)

## 性能注意事项

- `MCode.prepareCli()` 在 TS 端通过 `this.cli ??=` 缓存解析结果；失败的 promise 会被清空，以便安装或升级 CLI 后再试。Python 端通过 `self._cli` 与 `asyncio.Lock()` 实现相似的异步初始化保护。
- 每个 `Thread.run()` 都会 fork 新的 `mcode exec` 进程，并通过 `--session` 复用 session；不要在单条消息上使用无限并发，因为单个 `Thread` 在同一时刻只允许一个 Turn。
- `timeoutMs` 的最大值受 Node timer 的 32 位限制约束，TS 由 `MAX_TIMEOUT_MS` 计算得出，Python 则以 `CLI_SHUTDOWN_BUDGET_S`、`CLI_STARTUP_SLACK_S`、`BACKSTOP_EXTRA_S` 等常量控制 backstop 与退出 drain 时间。
- `ItemAccumulator` 会对重复快照去重，降低高频 `item.updated` 推送的压力；但它不 deduplicate 增量文本。
- Python 的 `StreamedTurn` 通过后台 task 清理 `abandoned turns`，并维护 `_BACKGROUND_CLOSES` 强引用集，防止被垃圾回收过早销毁关闭任务。
- Python `SyncMCode.close()` 使用 `shutdown_asyncgens()` 与短暂的 `sleep(0.05)`，让 subprocess transport 有机会干净退出。

## 故障排除指南

| 现象 | 可能原因 | 定位建议 |
|---|---|---|
| `ThreadBusyError` | 同一 `Thread` 未等上一个 `run()` 结束又发起新请求。 | 改用串行 `await run()` 或每消息一个新 `Thread`。 |
| `MCodeNotFoundError` / install hint | 未找到 `mcode`，也未正确指定 `bin` 或环境变量。 | 查看 `MCodeInstallHint`/`installCommand`，或使用 `bin` / `PATH` / `MCODE_BIN`。 |
| `MCodeVersionError` | CLI schema version 或最低版本不符。 | 检查 SDK 版本与 CLI 版本；更新 `npm install @minimax-ai/code@latest`。 |
| `MCodeProtocolError` | stdout 不是 JSON、缺少 `type` 或 `sessionId`，或 `exec.result` 字段无效。 | 检查底层 CLI 输出；协议层会截断最多 200 字符用于诊断。 |
| `MCodeRunError` | Turn 状态不是 `succeeded`。 | 检查 `status`、`category`、`code`、`retryable`、`result` 和 `items`。 |
| `MCodeAbortError` | 信号取消或退出码 130。 | 确认 `AbortSignal`/Python 的迭代器中止路径。 |
| 资源泄漏 | 忘记释放 `StreamedTurn` 或 `Thread`。 | 显式 `close()`、`aclose()` 或完成整个 `async for`。 |
| Python 报错“已在运行 event loop” | 在 Jupyter 或 async 环境调用 `SyncMCode` / `SyncThread`。 | 使用 `MCode` + `await` 而非同步封装。 |
| Resume 工作区不一致 | Python 端未传入与原 Thread 相同的 `cwd`。 | resume 时显式传入最初创建 Thread 的工作目录。 |

**章节来源**
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [protocol.ts:20-63](file://packages/code-sdk/src/protocol.ts#L20-L63)
- [thread.ts:60-160](file://packages/code-sdk/src/thread.ts#L60-L160)
- [thread.py:50-170](file://packages/code-sdk-python/src/minimax_code/thread.py#L50-L170)
- [sync.py:17-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L17-L101)

## 结论

TypeScript SDK 与 Python SDK 共享相同的 `schemaVersion`、事件结构与错误语义，主要差异集中在模块命名、成员命名和调用风格：

- TS 原生返回 Promise/async generator；Python 的异步 API 由 `SyncMCode`/`SyncThread` 再次包裹成 blocking API。
- TS 用 `camelCase`，Python 多数字段用 `snake_case`；`ThreadOptions` 下的 `promptMode`、`systemPrompt`、`appendSystemPrompt`、`timeoutMs`、`maxSteps` 以及 `Turn` 的 `finalResponse`、`sessionId`、`turnId`、`durationMs` 是最容易写错的映射点。
- `MCode.createThread()` 并非 TS SDK 的真实方法，实际入口是 `startThread()`，发送提示的实际方法是 `run()` 或 `runStreamed()`。
- 两端共同的最佳实践包括：永远在完成或失败路径上关闭 `StreamedTurn` 与 `Thread`、避免在同一线程并发执行 turn、先消费事件再读取最终结果、根据 `status`/`category`/`retryable` 制定重试策略、并始终对未知事件类型预留 default 分支。