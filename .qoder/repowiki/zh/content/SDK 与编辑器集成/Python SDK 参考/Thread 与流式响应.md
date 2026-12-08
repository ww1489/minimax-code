# Thread 与流式响应

<cite>
**本文档引用的文件**
- [thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [_protocol.py](file://packages/code-sdk-python/src/minimax_code/_protocol.py)
- [_args.py](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [streaming.py](file://packages/code-sdk-python/examples/streaming.py)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [关键实现分析](#关键实现分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源边界](#性能与资源边界)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

`minimax-code` Python SDK 的 `Thread` 是调用本地 MCode CLI、维护会话并执行一次“对话轮次”（Turn）的核心抽象。每个 Turn 会启动一个独立的 `mcode exec` 子进程；`Thread` 自身仅持有 `session_id`，不持有对话状态。

同步 API 通过 `thread.run()` 返回完整的 `Turn`；异步 API 通过 `thread.run_streamed()` 返回可迭代的 `StreamedTurn`，让调用方以事件粒度消费流式增量输出。失败退出、超时、取消和协议异常会通过 `MCodeRunError`、`MCodeAbortError`、`MCodeProtocolError` 等类型统一暴露，便于上层业务做差异化处理。

本文从类职责、数据流、返回值映射、取消与清理、生命周期常量、常见陷阱七个维度完整说明这一路径的实现细节。

## 项目结构

与 `Thread` 和流式执行直接相关的源代码集中在 `packages/code-sdk-python/src/minimax_code/`，示例位于 `examples/streaming.py`：

```mermaid
graph TB
    Client["MCode<br/>客户端入口"] --> ThreadHost["ThreadHost<br/>外部能力注入"]
    ThreadHost --> Thread["Thread<br/>会话与 Turn 编排"]
    Thread --> Args["build_exec_args<br/>命令行拼装"]
    Thread --> Exec["_Exec<br/>子进程管道与信号"]
    Thread --> Iterator["_TurnIterator<br/>async for 包装"]
    Thread --> Protocol["parse_event_line<br/>JSON 行校验"]
    Thread --> Errors["error_for_result<br/>error_for_exit<br/>错误映射"]
    Thread --> Types["Turn<br/>ThreadItem<br/>ExecResult"]
    Streamer["StreamedTurn<br/>流式结果"] --> Iterator
    Streamer --> Exec
    Sync["SyncThread<br/>阻塞封装"] --> Thread
    Example["examples/streaming.py"] --> Thread
```

**图示来源**
- [thread.py:15-40](file://packages/code-sdk-python/src/minimax_code/thread.py#L15-L40)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L90)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)

### 模块职责分工

| 模块 | 职责 |
| --- | --- |
| `thread.py` | 定义 `ThreadHost`、`Thread`、`_Exec`、`StreamedTurn`、`_TurnIterator`，以及 `run` / `run_streamed` 的执行流程、超时后备保护、事件去重与终止后清理 |
| `_protocol.py` | 把一行文本解析为 `ThreadEvent`，校验 `schemaVersion`、字段类型，缺失关键字段时抛出 `MCodeProtocolError` |
| `_args.py` | 验证 `RunOptions`，并将 `ThreadOptions` 与 `RunOptions` 拼成 `mcode exec --output-format=stream-json --input-format=json --cwd=<绝对路径>` 参数列表 |
| `errors.py` | 定义所有 SDK 异常及 `exec.completed` 缺失时的 `error_for_exit` 退避映射 |
| `types.py` | 声明 `ExecResult`、`ThreadEvent`、`Turn`、`ExecItem`、`Usage`、`ModelIdentity`、`RunOptions`、`ThreadOptions` 等公开类型 |
| `client.py` | `MCode.start_thread()` / `resume_thread()` 创建 `Thread`，并在 `ThreadHost.prepare_cli()` 中缓存已版本检查的 CLI |
| `sync.py` | `SyncMCode` / `SyncThread` 在无运行事件循环的上下文中提供 `run()` 与 `run_streamed()` 阻塞视图 |
| `examples/streaming.py` | 按 `event["type"]` 分流 `agent_message`、工具调用完成事件和 `turn.failed` 的增量消费示例 |

**章节来源**
- [thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L480)
- [_protocol.py:1-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L1-L56)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L90)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py#L1-L24)

## 核心组件

### ThreadHost：`Thread` 的外部能力注入器

`ThreadHost` 只是 `Thread` 所需的三项外部依赖：

1. `config_path`：已转为绝对路径的运行时配置位置。
2. `child_env`：每次新建子进程时使用的环境字典构造器；会覆盖 `os.environ`，并为 `MINIMAX_DATA_DIR` 写入绝对路径。
3. `prepare_cli`：懒加载 `ResolvedCli`，并通过加锁确保同一 `MCode` 实例只解析与检查一次 CLI。

```mermaid
classDiagram
    class ThreadHost {
        +config_path
        +child_env()
        +prepare_cli() ResolvedCli
    }

    class Thread {
        -host
        -options
        -session_id
        -busy
        -current
        +id
        +run(input, options) Turn
        +run_streamed(input, options) StreamedTurn
        -_start(input, options, state) StreamedTurn
        -_events(child, prompt, options, state, release) AsyncIterator
        -_release(temp_dir) void
    }

    class StreamedTurn {
        +events
        +cancel()
        +aclose()
        +__aenter__()
        +__aexit__(...)
        -_start_close()
        -_close_in_background()
        -_wait_closing()
        -_close()
    }

    class _TurnIterator {
        -turn
        -done
        +__aiter__()
        +__anext__()
        +__del__()
    }

    Thread --> ThreadHost : "持有"
    Thread --> StreamedTurn : "创建"
    StreamedTurn --> _TurnIterator : "迭代包装"
```

**图示来源**
- [thread.py:40-60](file://packages/code-sdk-python/src/minimax_code/thread.py#L40-L60)
- [thread.py:120-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L120-L200)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)

`ThreadHost` 本身没有执行逻辑，其唯一价值是把“如何获得 CLI 路径和环境”从 `Thread` 中解耦，从而支持测试替身与多客户端场景。`Thread.__init__` 接受的是 `ThreadHost` 而不是直接传入 CLI 信息，这也决定了 `ThreadBusyError` 只在真正创建子进程前才被检测出来。

**章节来源**
- [thread.py:40-60](file://packages/code-sdk-python/src/minimax_code/thread.py#L40-L60)
- [client.py:20-76](file://packages/code-sdk-python/src/minimax_code/client.py#L20-L76)

### 类层次与继承

SDK 的错误体系以 `MCodeError` 为根，`Turn` 作为不可变结果对象，`ThreadEvent` 与 `ExecResult` 使用 TypedDict 保持对较新 CLI 向前兼容：

```mermaid
classDiagram
    class MCodeError {
        +exit_code
        +stderr
        +session_id
        +result
        +items
        +__reduce__()
    }

    class MCodeRunError {
        +status
        +category
    }

    class MCodeAbortError
    class MCodeInvocationError
    class MCodeProtocolError
    class MCodeNotFoundError
    class MCodeVersionError
    class ThreadBusyError

    MCodeRunError --|> MCodeError
    MCodeAbortError --|> MCodeError
    MCodeInvocationError --|> MCodeError
    MCodeProtocolError --|> MCodeError
    MCodeNotFoundError --|> MCodeError
    MCodeVersionError --|> MCodeError
    ThreadBusyError --|> MCodeError
```

**图示来源**
- [errors.py:34-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L34-L167)
- [types.py:124-192](file://packages/code-sdk-python/src/minimax_code/types.py#L124-L192)

`MCodeError` 重载了 `__reduce__`，通过 `_restore_error` 重建子类实例而不调用自定义构造函数。这使通过 pickle 传递包含额外属性的异常不会崩溃——但同样意味着序列化后必须仍保留所有属性值。

**章节来源**
- [errors.py:34-90](file://packages/code-sdk-python/src/minimax_code/errors.py#L34-L90)
- [types.py:124-192](file://packages/code-sdk-python/src/minimax_code/types.py#L124-L192)

## 架构总览

一次 `run()` 或 `run_streamed()` 的典型执行路径如下：

```mermaid
sequenceDiagram
    participant Caller as "调用方"
    participant Thread as "Thread"
    participant Iterator as "_TurnIterator"
    participant Exec as "_Exec"
    participant Process as "mcode exec"
    participant Protocol as "parse_event_line"

    Caller->>Thread: run() 或 run_streamed()
    Thread->>Thread: 校验 input 与 RunOptions
    Thread->>Thread: build_exec_args 生成命令行
    Thread->>Process: create_subprocess_exec
    Note over Process: 参数含 output-format=stream-json<br/>input-format=json 与绝对 cwd
    Thread->>Process: 发送 prompt JSON 到 stdin
    Thread->>Iterator: 创建事件迭代器
    Caller->>Iterator: __anext__()
    Iterator->>Process: stdout.readline()
    Process-->>Iterator: JSON 行
    Iterator->>Protocol: parse_event_line
    Protocol-->>Iterator: ThreadEvent
    Iterator-->>Caller: item.started / item.updated / item.completed
    Caller->>Caller: 按 event["type"] 分流
    Process-->>Iterator: turn.completed / turn.failed / exec.completed
    alt exec.completed 存在
        Iterator-->>Thread: 收集 result
        Thread->>Thread: 组装 Turn 或抛出 MCodeRunError
    else exec.completed 缺失
        Iterator-->>Thread: 正常结束
        Thread->>Thread: error_for_exit 映射
    end
```

**图示来源**
- [thread.py:260-380](file://packages/code-sdk-python/src/minimax_code/thread.py#L260-L380)
- [_args.py:60-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L60-L90)
- [_protocol.py:24-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L24-L56)

### 同步与阻塞封装的关系

`SyncThread` 在已有独立事件循环的对象内通过 `_run()` 运行协程。若当前已经存在运行中的事件循环，它不尝试嵌套调度，而是先关闭未完成的协程再抛出明确的 `RuntimeError`。这种设计避免了 Jupyter、`async def` 环境中的静默行为突变。

**章节来源**
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)

## 关键实现分析

### Thread.run：成功分支与失败映射

`run()` 的关键语义可以概括为：**只有当 `exec.completed.result.status == "succeeded"` 时才返回 `Turn`；否则一律抛出 `MCodeError` 子类**。

#### 返回值结构

成功分支构建的 `Turn` 包含以下字段：

| 字段 | 类型 | 语义 |
| --- | --- | --- |
| `final_response` | `str` | `result.output` 为字符串直接使用；为空字符串；其他类型经 `json.dumps` 序列化 |
| `items` | `list[ThreadItem]` | 由 `ItemAccumulator` 合并 `item.started` / `item.updated` / `item.completed` 得到的稳定快照 |
| `session_id` | `str` | 来自 `result.sessionId` |
| `turn_id` | `str` | 来自 `result.turnId` |
| `duration_ms` | `int` | 来自 `result.durationMs` |
| `result` | `ExecResult` | `exec.completed.result` 完整对象 |
| `usage` | `Usage \| None` | `result.get("usage")` |
| `model` | `ModelIdentity \| None` | `result.get("model")` |
| `status` | `"succeeded"` | 固定字面量，表明这是成功分支 |

需要注意两个防御点：

1. 如果 `exec.completed` 从未到达，会抛出 `MCodeProtocolError`，消息为“mcode finished without exec.completed”。
2. `durationMs` 不是合法整数时会抛出 `MCodeProtocolError`；由于 `bool` 是 `int` 的子类，`True` 会被显式拒绝。

#### 失败分支

非 `succeeded` 的结果通过 `error_for_result(result, items, exit_code=state.get("exit_code"), stderr=...)` 映射：

1. `result["status"] == "cancelled"` → `MCodeAbortError`，消息为 “The MCode run was cancelled.”。
2. 其余非 `succeeded` 状态统一转换为 `MCodeRunError`：
   - `status` 为原始 `failed` / `timeout` / `limit_exceeded`；
   - `message` 取自 `error.message`，回退为 `status <状态名>`；
   - `category` 取自 `error.category`，非字符串时归为 `None`；
   - `exit_code`、`stderr_tail`、`session_id`、`result`、`items` 一并保存在异常上，方便调试。

`error_for_exit` 处理的是 **CLI 退出而没有产生 `exec.completed`** 的情况：

| 条件 | 返回异常 |
| --- | --- |
| `timed_out=True` | `MCodeRunError(status="timeout")`，提示由 SDK 的 `timeout_ms` 后备停止触发 |
| 退出码等于 `invocation`（2） | `MCodeInvocationError` |
| 退出码等于 `cancelled`（130）或负数 | `MCodeAbortError` |
| 退出码等于 `broken_pipe`（141） | `MCodeProtocolError` |
| 退出码等于 0 但没有 `exec.completed` | `MCodeProtocolError` |
| 其他已知退出码 | 按 `_STATUS_BY_EXIT_CODE` 映射为 `MCodeRunError` |
| 未知退出码 | `MCodeRunError(status="failed", category="internal")` |

**章节来源**
- [thread.py:260-330](file://packages/code-sdk-python/src/minimax_code/thread.py#L260-L330)
- [errors.py:90-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L90-L167)
- [types.py:124-170](file://packages/code-sdk-python/src/minimax_code/types.py#L124-L170)

### Thread.run_streamed 与 StreamedTurn：事件消费模型

`run_streamed()` 返回 `StreamedTurn`，其事件流由 `Thread._events()` 生成：

```mermaid
flowchart TD
    Start(["开始 _events"]) --> Init["初始化 ItemAccumulator<br/>注册到 state['items']"]
    Init --> TimeoutCheck{"是否存在 timeout_ms"}
    TimeoutCheck -->|是| RegisterBackstop["注册 kill_for_timeout 定时器"]
    TimeoutCheck -->|否| SendPrompt
    RegisterBackstop --> SendPrompt["写出 prompt JSON 并关闭 stdin"]
    SendPrompt --> ReadLine["read_line 等待下一行"]
    ReadLine --> Empty{"是否收到空行"}
    Empty -->|是| WaitExit["wait_exited"]
    Empty -->|否| Parse["parse_event_line 校验"]
    Parse --> ParseError{"是否 MCodeError"}
    ParseError -->|是| AttachStderr["附加 stderr_tail 后重新抛出"]
    ParseError -->|否| SessionId["首次事件填充 session_id"]
    SessionId --> CompletedCheck{"event.type == exec.completed"}
    CompletedCheck -->|是| SetCompleted["completed = True"]
    CompletedCheck -->|否| ApplyItems
    SetCompleted --> ApplyItems["items.apply(event)"]
    ApplyItems --> Emit{"是否应 yield"}
    Emit -->|是| YieldEvent["yield event"]
    Emit -->|否| NextRead
    YieldEvent --> NextRead["继续读行"]
    NextRead --> ReadLine
    WaitExit --> Shutdown
    ApplyItems --> BreakCheck{"completed 且尚未 break"}
    BreakCheck -->|是| TerminateGrace["wait_exit(TERMINATE_GRACE_S)"]
    TerminateGrace --> Shutdown["shutdown"]
    Shutdown --> CollectState["记录 exit_code 与 stderr_tail"]
    CollectState --> CompleteCheck{"completed ?"}
    CompleteCheck -->|是| ReturnNormal["正常返回"]
    CompleteCheck -->|否| ExitError["error_for_exit 抛错"]
    ReturnNormal --> End(["结束"])
    ExitError --> End
    AttachStderr --> End
```

**图示来源**
- [thread.py:340-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L340-L460)

#### 去重规则

`apply()` 返回 `False` 表示该事件是冗余快照，不应重复投递。其语义要求：

1. 对于 `item.updated`，若本次事件的 `item` 与上一个已接受的快照**完全相同**，则跳过。
2. `contentDelta` 不能被视为普通副本；它代表增量文本，因此即使整体快照没有变化，也应当继续向下游推送。

这条规则的目的是避免 UI 把 CLI 为刷新目的产生的重复快照渲染成重复片段，同时保证 `agent_message` 的增量内容仍然可见。

#### `turn.failed` 的行为

根据函数文档，`run_streamed()` 中 `turn.failed` 是**普通事件**，不会中断迭代。真正的异常只有在进程无法通信或协议解析失败时才会被抛出。这与 `run()` 的行为形成对比：`run()` 在 `exec.completed` 后读取全部 result，发现非 `succeeded` 就抛出错误。

因此，`async for event in streamed:` 的正常终点既可能是 `exec.completed`，也可能是管道关闭；无论哪种情况，只要没有抛出异常，调用方都可以安全地结束循环。

**章节来源**
- [thread.py:320-340](file://packages/code-sdk-python/src/minimax_code/thread.py#L320-L340)
- [thread.py:340-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L340-L460)
- [types.py:60-124](file://packages/code-sdk-python/src/minimax_code/types.py#L60-L124)

### _TurnIterator：提前跳出时的后台关闭

Python 的 `async for` 在遇到 `break` 或循环体异常时并不会可靠调用迭代器的 `aclose()`（PEP 525）。`_TurnIterator` 通过 `__del__` 兜底：

1. 如果迭代已经完成，不做任何事。
2. 若未完成，将 `self._done` 置为 `True` 后调用 `StreamedTurn._close_in_background()`。
3. `__del__` 用 `contextlib.suppress(Exception)` 包裹，防止解释器关闭期间再次引发异常。

`_close_in_background()` 的线程安全性很重要：

- 若关闭任务已经在进行，或事件循环已关闭，直接返回。
- 若当前运行循环就是创建它的循环，启动关闭任务。
- 若在其他线程调用，使用 `call_soon_threadsafe` 回调回到原循环。
- 若 `get_running_loop()` 抛出 `RuntimeError`，说明不再有可用循环，清理责任已无意义。

**章节来源**
- [thread.py:60-120](file://packages/code-sdk-python/src/minimax_code/thread.py#L60-L120)
- [thread.py:140-180](file://packages/code-sdk-python/src/minimax_code/thread.py#L140-L180)

### 取消机制：SIGTERM 与后备 SIGKILL

`_Exec.interrupt()` 是用户级取消的统一入口，其实现遵循以下策略：

| 平台 | 信号 | 原因 |
| --- | --- | --- |
| Windows | `terminate()` | `signal.SIGTERM` 在 Windows 上不支持 |
| Unix | `send_signal(SIGTERM)` | 与 CLI 自身的取消处理器配对 |

之所以选择 `SIGTERM` 而非 `SIGINT`，是因为终端 `Ctrl+C` 会把 `SIGINT` 发送到整个进程组。如果 CLI 已经收到了第一次 `SIGINT`，第二次 `SIGINT` 可能触发默认动作而跳过优雅关停。`SIGTERM` 由 CLI 自行处理，具备一次性回调语义，因而更稳定。

取消后的退出时序如下：

```mermaid
stateDiagram-v2
    [*] --> 运行中
    运行中 --> 已中断 : interrupt() 发出 SIGTERM
    运行中 --> 已退出 : CLI 自然结束
    已中断 --> 优雅等待 : wait_exit(CANCEL_GRACE_S)
    优雅等待 --> 已退出 : CLI 在宽限期内结束
    优雅等待 --> 强制终止 : 超时
    强制终止 --> 已退出 : proc.kill()
    已退出 --> [*]
```

**图示来源**
- [thread.py:210-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L210-L260)
- [thread.py:440-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L440-L460)

`interrupt()` 内部做了幂等保护：`returncode is not None` 或 `_interrupted` 时为真时直接返回。`wait_exit()` 在宽限期超时后会调用 `proc.kill()`，之后再次 `shield` 退出任务以获取最终退出结果。

#### 后备超时

若在 `timeout_ms` 指定的时间内 CLI 仍未结束，`kill_for_timeout()` 会设置 `backstop_fired` 并调用 `proc.kill()`。这个字段随后传入 `error_for_exit(timed_out=...)`，使超时被建模为 `MCodeRunError(status="timeout")`，而不是 `MCodeAbortError`。

#### `StreamedTurn.aclose()` 与确定性释放

| 方式 | 触发时机 | 是否等待关闭 |
| --- | --- | --- |
| `await streamed.aclose()` | 显式调用 | 通过 `asyncio.shield` 等待已完成关闭 |
| `async with streamed:` | 退出上下文 | 等价于 `aclose()` |
| `_TurnIterator.__del__()` | 迭代器被垃圾回收 | 不等待，改为后台任务 |
| 循环 `break` 或循环体异常 | Python 迭代协议 | 进入 `__del__` 的后台清理分支 |

`_close()` 会优先调用底层 `events` 的 `aclose()`，以保证 generator 能正确释放资源；随后调用 `_finalize()`，它会 `await _quiet_shutdown(child)` 并执行 `release()`。

**章节来源**
- [thread.py:120-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L120-L200)
- [thread.py:210-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L260-L260)
- [thread.py:460-475](file://packages/code-sdk-python/src/minimax_code/thread.py#L460-L475)

### ThreadBusyError 的触发条件

`Thread` 有两个并发控制状态：

| 状态 | 含义 |
| --- | --- |
| `_busy` | 上一次 Turn 仍在进行中，或正在关闭 |
| `_current` | 当前挂起的 `StreamedTurn` |

`run()` / `run_streamed()` 在进入 `_start()` 时：

1. 若 `_busy` 为真且 `_current` 非空，先 `await self._current._wait_closing()` 等待旧 Turn 关闭完成。
2. 若此时 `_busy` 仍为真，抛出 `ThreadBusyError(self._session_id)`。
3. 校验 `input` 必须是字符串，否则抛出 `TypeError`。
4. 校验 `options`，然后才置 `_busy = True`。

这意味着“线程忙”错误一定发生在新的子进程启动之前，因此不会泄露临时目录或残留进程。

**章节来源**
- [thread.py:330-380](file://packages/code-sdk-python/src/minimax_code/thread.py#L330-L380)

### `build_exec_args` 与命令过程

参数生成遵循“值走 `--flag=value`”的规则，确保以 `-` 开头的 prompt 不会被当作 flag 解析：

```text
mcode exec --output-format=stream-json --input=- --input-format=json --cwd=<abs> [--model] [--permission] [--mode|--session] [--timeout] [--max-steps] ...
```

其中：

- 初始 Turn 传入 `--mode`，续传 Turn 传入 `--session`。
- `run.timeout_ms` 变为 `--timeout=<毫秒>ms`。
- `run.max_steps` 变为 `--max-steps=<值>`。
- `run.files` 逐个追加 `--file`。
- system prompt 写入 `mcode-sdk-` 前缀的独占权限临时文件，再由 `--system-prompt-file` 传递。
- `--cwd` 始终基于 `ThreadOptions.cwd` 的绝对路径。

**章节来源**
- [_args.py:60-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L60-L90)
- [thread.py:360-390](file://packages/code-sdk-python/src/minimax_code/thread.py#L360-L390)

### streaming.py 的事件分流范式

`examples/streaming.py` 展示了标准的消费模式：

1. 通过 `async for event in streamed:` 消费事件。
2. 若 `item["type"] == "agent_message"`，消费 `item["contentDelta"]`。
3. 若 `item["type"] == "tool_call"` 且整行事件类型为 `item.completed`，则在工具调用完成后打印名称。
4. 若 `event["type"] == "turn.failed"`，打印 error 字段但不中断循环。

这段代码的关键点是：它假设循环会在 `exec.completed` 或管道结束时自然退出。若希望尽早停止，应使用 `streamed.cancel()`；若希望立即关闭底层进程，应使用 `async with streamed:` 或显式 `await streamed.aclose()`。

```mermaid
flowchart LR
    Event["ThreadEvent"] --> CheckType{"event.type"}
    CheckType -->|"item.started / item.updated"| Accumulate["累积 ItemAccumulator"]
    CheckType -->|"item.completed"| Snapshot["提交最终快照"]
    CheckType -->|"turn.started / turn.completed"| Metadata["更新会话元数据"]
    CheckType -->|"exec.started"| MetaStart["建立 run 与 session id"]
    CheckType -->|"exec.completed"| Terminal["终止循环"]
    CheckType -->|"turn.failed"| Report["记录失败但不中断迭代"]
```

**图示来源**
- [streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py#L1-L24)
- [types.py:60-124](file://packages/code-sdk-python/src/minimax_code/types.py#L60-L124)

**章节来源**
- [streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py#L1-L24)

### _Exec：管道、日志尾部与进程守护

| 成员 | 职责 |
| --- | --- |
| `proc` | `asyncio.subprocess.Process` 句柄 |
| `_stderr_task` | 持续写入最后 `STDERR_TAIL_BYTES` 字节 |
| `_exit_task` | 轮询 `proc.returncode`，直到进程被操作系统收回 |
| `stderr_tail` | 最多保留最近 64KB 标准错误，供诊断与异常携带 |
| `backstop_fired` | 标记 `timeout_ms` 后备已触发 SIGKILL |
| `read_line()` | 在 CLI 退出前无限等待；退出后最多读 `EXIT_DRAIN_S` |
| `readline` 超出限制 | `ValueError` 转换为 `MCodeProtocolError` |
| `_STDOUT_LINE_LIMIT` | 单条 stdout 行最大 64MB，避免畸形输入撑爆内存 |

`read_line()` 使用了两个任务的联合等待：

- 第一次等待时，任一任务完成就返回可读行，并把 `_drain_deadline` 设置为 `now + EXIT_DRAIN_S`。
- 后续等待只针对 `readline`，超时时返回空字节表示 EOF。
- `finally` 中取消仍在等待的 `readline`，避免悬垂 future。

**章节来源**
- [thread.py:200-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L200-L260)

## 依赖关系分析

```mermaid
graph TB
    Thread["thread.Thread"] --> Args["_args.build_exec_args"]
    Thread --> Protocol["_protocol.parse_event_line"]
    Thread --> Errors["_errors.error_for_result / error_for_exit"]
    Thread --> Items["_items.ItemAccumulator"]
    Thread --> ExecClass["thread._Exec"]
    ExecClass --> Errors
    Thread --> Types["types.Turn / RunOptions"]
    Client["client.MCode"] --> Thread
    Sync["sync.SyncThread"] --> Thread
    Example["examples.streaming"] --> Thread
    Args --> Types
    Errors --> Types
    Protocol --> Types
```

**图示来源**
- [thread.py:15-40](file://packages/code-sdk-python/src/minimax_code/thread.py#L15-L40)
- [thread.py:330-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L330-L460)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L90)

### 主要耦合关系

1. **Thread → _Exec**：强耦合用于写入 prompt、读取 stdout、发送 SIGTERM、等待退出。
2. **Thread → _protocol.parse_event_line**：事件契约的单点校验入口。
3. **Thread → errors.error_for_result / error_for_exit**：两种失败来源汇聚为统一的 SDK 异常族。
4. **Thread → types.RunOptions / Turn**：输入选项受 `validate_run_options` 约束；成功结果被冻结为 `Turn`。
5. **ThreadClient → MCode**：`MCode` 只负责解析并缓存 CLI，不持有任何会话状态。
6. **SyncThread → Thread**：通过私有事件循环桥接异步 API，不引入额外状态机。

不存在循环导入：`types` 不反向引用 `thread`，`errors` 仅依赖 `types`，`_args` 也仅依赖基础类型和异常。

**章节来源**
- [thread.py:1-40](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L40)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L90)

## 性能与资源边界

### 生命周期常量

| 常量 | 值 | 用途 |
| --- | --- | --- |
| `STDERR_TAIL_BYTES` | 64KB | 标准错误截断窗口，避免携带完整错误日志放大异常大小 |
| `CLI_SHUTDOWN_BUDGET_S` | 60.0 | 允许已在关停流程中的 CLI 持久化 Turn 并写出 `exec.completed` |
| `CLI_STARTUP_SLACK_S` | 30.0 | 为 CLI 在执行自己的 `timeout_ms` 计时器前进行的访问、Session 与模型解析预留时间 |
| `BACKSTOP_EXTRA_S` | `60.0 + 30.0 = 90.0` | SDK 的 `timeout_ms` 后备在 CLI 自身超时后又额外等待的时间 |
| `TERMINATE_GRACE_S` | 5.0 | `exec.completed` 到达后，让仍有输出的长驻 CLI 收尾的宽限期 |
| `EXIT_DRAIN_S` | 2.0 | CLI 退出后仍允许读取 stdout 的最长时间，防止 grandchild 继承管道导致永远不结束 |
| `_EXIT_POLL_S` | 0.05 | 退出任务轮询间隔 |
| `_STDOUT_LINE_LIMIT` | 64MB | `create_subprocess_exec` 的 stdout 行缓冲上限 |

注意 `_EXTRASTRANSITION_` 中的 `CANCEL_GRACE_S` 在代码中直接指向 `CLI_SHUTDOWN_BUDGET_S`，因此 `cancel()` 与 `timeout_ms` 后备使用的软停止宽限期实际都是 60 秒。测试可以通过修改 `CANCEL_GRACE_S` 缩短它。

### 复杂度评估

| 环节 | 时间复杂度 | 空间复杂度 | 说明 |
| --- | --- | --- | --- |
| 事件解析 | 每行 O(n) | 每行 O(n) | 逐行 `json.loads` 后立即交付，不缓存整份输出 |
| `stderr_tail` 更新 | 每块 I/O 一次切片 | 固定 64KB | 使用 `text[-N:]` 保证常数空间 |
| `ItemAccumulator` | 每次事件均摊常到线性 | 累计所有 `ThreadItem` | `run()` 返回稳定副本；流式消费可边到边写 |
| 取消与退出等待 | O(1) 调度 + O(grace) 等待 | O(1) | 基于 `TimerHandle` 与 `wait_for` |
| 大行保护 | 由 asyncio 行缓冲限制 | 最多 64MB | 超限抛出 `MCodeProtocolError` |

优化建议：

- 不要在 `async for` 中对每个 `item.updated` 做重量级复制；需要完整文本时应等到 `item.completed`。
- 对大量流式输出，直接消费 `contentDelta` 比等待全部事件后再回放更好。
- `sys.stdout` 输出在流式示例中使用 `flush=True`，避免缓冲区延迟影响交互体验。
- 长时间运行的 Turn 应在检测到不需要更多事件时尽快 `break`，让 `__del__` 或 `async with` 及时释放 CLI。

**章节来源**
- [thread.py:24-36](file://packages/code-sdk-python/src/minimax_code/thread.py#L24-L36)
- [thread.py:200-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L200-L260)
- [thread.py:340-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L340-L460)

## 故障排查指南

### 流永不结束

最常见原因是 CLI 的孙子进程继承了 stdout。代码为此做了三层防护：

1. CLI 退出后，`read_line()` 只再读 `EXIT_DRAIN_S = 2.0` 秒，然后返回空行。
2. `_watch_exit()` 不依赖 `Process.wait()`，而是轮询 `proc.returncode`，因为 `wait()` 要等所有 pipe 关闭。
3. 若读到超过 64MB 的单行，抛出 `MCodeProtocolError`，消息明确提示“mcode stdout line exceeds the size limit.”。

另一部分是 `exec.completed` 之后的遗留输出：达到 `exec.completed` 后会主动 `wait_exit(TERMINATE_GRACE_S = 5.0)`，随后强制结束仍存活的 CLI。

另一个潜在死循环来源于 `exec.completed` 缺失。若 CLI 没有写出 `exec.completed`，`_events()` 会等到进程真实退出，然后调用 `error_for_exit(...)`，其中退出码为 0 时会抛出 `MCodeProtocolError("mcode exited without emitting exec.completed.")`。

若 CLI 报告 broken pipe，则通过 `MCODE_EXEC_EXIT_CODES["broken_pipe"]` 映射为 `MCodeProtocolError`。

**章节来源**
- [thread.py:200-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L200-L260)
- [thread.py:380-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L380-L460)
- [errors.py:140-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L140-L167)

### item.updated 重复快照

问题现象是对同一个 `agent_message` 多次打印相同片段。

解决方式是：

1. 仅在 `item.started` 时准备接收新片段。
2. 对 `item.updated` 消费 `item["contentDelta"]` 而不是替换整段 `content`。
3. 在 `item.completed` 时把增量拼接为最终文本。
4. 不要把每次事件都当成全新消息。

SDK 内部已通过 `ItemAccumulator` 的 `apply()` 做“与上一快照完全相同的 `item.updated` 跳过”，但应用层仍需按 `delta` 语义消费，避免重复显示。

**章节来源**
- [thread.py:340-420](file://packages/code-sdk-python/src/minimax_code/thread.py#L340-L420)
- [types.py:60-124](file://packages/code-sdk-python/src/minimax_code/types.py#L60-L124)

### 长时间运行的 Turn 如何取消与清理

推荐三种方式：

| 场景 | 推荐方式 |
| --- | --- |
| 想立即中止 CLI 但不一定读完全部事件 | `streamed.cancel()` |
| 想确保底层进程关闭并释放 Thread | `async with streamed:` |
| 需要在异步代码里手动关闭 | `await streamed.aclose()` |

`cancel()` 只做两件事：调用 `StreamedTurn._cancel`，即 `_Exec.interrupt()`，最终发出 `SIGTERM`。真正退出发生在 `StreamedTurn` 的关闭链路上。

若要精确判断是否为超时导致，请比较异常类型：

- `MCodeRunError` 且 `status == "timeout"` → SDK 的 `timeout_ms` 后备触发了 `kill_for_timeout()`。
- `MCodeAbortError` → 正常用户取消或由 CLI 返回的 `cancelled` / 负退出码。
- `MCodeProtocolError` → 协议、行数限制、broken pipe、缺少 `exec.completed` 或 Schema 版本不符。
- `ThreadBusyError` → 同一 Thread 上次 Turn 仍在运行或关闭中。

**章节来源**
- [thread.py:140-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L140-L200)
- [thread.py:210-260](file://packages/code-sdk-python/src/minimax_code/thread.py#L210-L260)
- [errors.py:90-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L90-L167)

### run() 与 run_streamed() 的异常差异

| 异常情况 | `run()` | `run_streamed()` |
| --- | --- | --- |
| `result.status != "succeeded"` | 抛出 `MCodeRunError` | 作为 `exec.result` 出现在流事件中 |
| `turn.failed` | 不参与 `run()` 的最终 result 判断 | 作为普通事件，不中断迭代 |
| 管道断开 | 抛出 `MCodeProtocolError` | 迭代正常结束 |
| 解析失败 | 抛出 `MCodeProtocolError` | 直接从 `__anext__` 抛出 |
| 缺少 `exec.completed` | 抛出 `MCodeProtocolError` | 通过 `error_for_exit` 映射为具体错误类型 |

**章节来源**
- [thread.py:260-340](file://packages/code-sdk-python/src/minimax_code/thread.py#L260-L340)
- [thread.py:380-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L380-L460)

### 阻塞 API 误用在异步环境

`SyncThread` 会检测是否有运行中的事件循环。若存在，则：

1. 尝试关闭尚未 await 的协程；
2. 抛出 `RuntimeError`，提示在运行中的事件循环里使用阻塞 API；
3. 不再 `run_until_complete`，避免出现“never awaited”告警。

Jupyter、FastAPI 或任意 `async def` 调用者都应改用 `MCode` + `await`。

**章节来源**
- [sync.py:20-55](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L55)

### 常见问题速查表

| 现象 | 可能原因 | 定位要点 |
| --- | --- | --- |
| `ThreadBusyError` | 上次 Turn 未彻底结束 | 检查是否提前跳出 `async for`，或使用 `async with streamed:` |
| `MCodeNotFoundError` | CLI 未安装或在 PATH 中找不到 | 确认 `bin`、`$MCODE_BIN` 或全局 npm 安装 |
| `MCodeProtocolError` | 非 JSON、Schema 版本不匹配、字段缺失、行数超限 | 检查 `stderr_tail` 及 CLI 输出格式 |
| `MCodeRunError(status="timeout")` | `timeout_ms` 后备 | 调整超时预算或减少工具调用 |
| `MCodeAbortError` | 用户取消或 CLI 报告 `cancelled` | 区分 `cancel()` 与 `timeout_ms` |
| `MCodeInvocationError` | `RunOptions` 或 `ThreadOptions` 非法 | 查看 `validate_run_options` 报错 |
| `MCodeVersionError` | CLI Schema 版本高于 SDK | 升级 SDK 或降级 CLI |
| 流不结束 | grandchild 继承 stdout、缺少 `exec.completed` | 观察 `EXIT_DRAIN_S` 与 `TERMINATE_GRACE_S` 是否生效 |

**章节来源**
- [errors.py:34-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L34-L167)
- [thread.py:330-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L330-L460)
- [_protocol.py:24-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L24-L56)

## 结论

`Thread` 与 `StreamedTurn` 共同实现了“一个会话、多次 Turn；每个 Turn 一个 CLI 进程”的稳定执行模型。理解其行为边界，需要把握五个关键点：

1. `run()` 在成功时才返回 `Turn`，否则返回带 `exit_code`、`result`、`stderr`、`items` 的 `MCodeError` 子类。
2. `run_streamed()` 把失败建模为事件，只有进程与协议层面的错误才向上抛出；`turn.failed` 不会中断迭代。
3. 取消发送 `SIGTERM`，避免与终端 `Ctrl+C` 的 `SIGINT` 冲突；真正终止依靠 `cancel()` 后的宽限期与后备 `SIGKILL`。
4. 常量体系把“启动缓冲、关停预算、后备超时、剩余输出耗尽、单行上限”显式暴露，使泄漏路径可测量、可调整。
5. `async with streamed:` 提供确定性关闭；`_TurnIterator.__del__` 提供最终兜底，但不应依赖它在耗时操作中同步阻塞。

在使用层面，最稳健的实践是：`async with thread.run_streamed(...) as streamed:`，按 `event["type"]` 分流事件，按需 `break` 取消，并只对 `exec.completed` 做终态判定；同步 `run()` 则适合需要完整结果、无需增量处理的批处理 Turn。