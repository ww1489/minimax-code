# Python SDK 参考

<cite>
**本文引用的文件**   
- [pyproject.toml](file://packages/code-sdk-python/pyproject.toml)
- [__init__.py](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [_args.py](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [_cli.py](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [_protocol.py](file://packages/code-sdk-python/src/minimax_code/_protocol.py)
- [basic.py](file://packages/code-sdk-python/examples/basic.py)
- [streaming.py](file://packages/code-sdk-python/examples/streaming.py)
- [fake_mcode.py](file://packages/code-sdk-python/tests/fake_mcode.py)
- [test_sdk.py](file://packages/code-sdk-python/tests/test_sdk.py)
- [README.md](file://packages/code-sdk-python/README.md)
</cite>

## 目录

1. [概述](#概述)
2. [安装与运行环境](#安装与运行环境)
3. [项目结构](#项目结构)
4. [核心 API](#核心-api)
5. [架构总览](#架构总览)
6. [关键组件分析](#关键组件分析)
7. [依赖关系](#依赖关系)
8. [超时、重试与取消](#超时重试与取消)
9. [常见问题定位](#常见问题定位)
10. [结论](#结论)

## 概述

`minimax-code-sdk` 是驱动本地 MiniMax Code Agent（CLI 命令 `mcode`）的 Python SDK。它对外暴露 `MCode`、`Thread`、`SyncMCode`、`SyncThread`、`StreamedTurn` 以及一组数据模型和异常；对内的主要职责包括：

- 通过 `MCodeOptions.bin`、`MCODE_BIN` 环境变量或 `PATH` 解析可执行的 `mcode`；
- 用 `--version` 校验 CLI 最低版本；
- 每次 Turn 启动独立子进程，使用 `mcode exec --output-format=stream-json` 发起请求；
- 对新增 Thread 传入 `mode`，对恢复 Session 传入 `--session`；
- 按 `exec.started`、`item.started`、`item.updated`、`item.completed`、`turn.*`、`exec.completed` 等事件组装结果；
- 实现同步/异步双 API、超时后备中止、SIGTERM/SIGKILL 中止、流迭代提前退出释放 Thread。

Python 包入口位于 `minimax_code`，顶层导出在 [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py)。该文件同时把 `MCode`、`SyncMCode`、`Thread`、异常类型、数据模型统一重新导出，使外部导入形式为 `from minimax_code import MCode, ...`。

**章节来源**
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [README.md:1-20](file://packages/code-sdk-python/README.md)

## 安装与运行环境

| 项目 | 要求 |
| --- | --- |
| 包名 | `minimax-code-sdk` |
| Python 版本 | 大于等于 3.10 |
| TypeScript SDK 对照 | `@minimax-ai/code-sdk`，协议为 `stream-json schemaVersion 1` |
| mcode 最低版本 | 0.6.3 |
| 构建系统 | Hatchling |
| 运行期依赖 | `typing_extensions>=4.7` |
| 开发依赖 | `pytest`、`pytest-asyncio`、`ruff`、`mypy` |
| E2E 测试开关 | `MCODE_SDK_E2E=1` 后执行 `pytest -m e2e` |

安装方式如下：

```bash
pip install minimax-code-sdk
uv add minimax-code-sdk
```

安装完成后，SDK 会先在以下位置查找 `mcode`：

1. `MCodeOptions(bin=...)`；
2. `MCODE_BIN`；
3. `PATH`。

在 Windows 上，如果找到的是 `.cmd` 或 `.bat` 启动器，SDK 会尝试解析其内部的 JS 入口；若无法确定入口，需要显式把 JS 入口传入 `bin`。解析失败的错误类型是 `MCodeNotFoundError`，且抛出时包含提示安装的字符串。

**章节来源**
- [pyproject.toml:1-54](file://packages/code-sdk-python/pyproject.toml)
- [README.md:10-30](file://packages/code-sdk-python/README.md)
- [_cli.py:60-100](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [_cli.py:135-200](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [errors.py:15-30](file://packages/code-sdk-python/src/minimax_code/errors.py)

## 项目结构

Python SDK 源码集中在 `packages/code-sdk-python/src/minimax_code`，示例放在 `examples`，测试放在 `tests`。

```mermaid
graph TB
    Package["Python SDK 包<br/>minimax_code"] --> Init["__init__.py<br/>公共导出"]
    Package --> Client["client.py<br/>MCode 客户端"]
    Package --> Sync["sync.py<br/>SyncMCode、SyncThread"]
    Package --> ThreadModule["thread.py<br/>Thread、StreamedTurn、线程控制"]
    Package --> Types["types.py<br/>数据模型"]
    Package --> Errors["errors.py<br/>异常层次与映射"]
    Package --> Args["_args.py<br/>参数校验与 argv 构建"]
    Package --> Cli["_cli.py<br>mcode 解析与版本检查"]
    Package --> Protocol["_protocol.py<br>stream-json 事件解析"]
    Package --> Items["_items.py<br>item 去重与累积"]
    Package --> Examples["examples<br/>basic.py、streaming.py"]
    Package --> Tests["tests<br/>fake_mcode.py、test_sdk.py"]
```

**图表来源**
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [_cli.py:1-200](file://packages/code-sdk-python/src/minimax_code/_cli.py)

**章节来源**
- [README.md:1-10](file://packages/code-sdk-python/README.md)

## 核心 API

### 客户端：`MCode`

`MCode` 只负责解析 CLI、缓存一次解析结果，并创建 `Thread`。它本身不直接运行 Turn。

| 构造参数 | 类型 | 说明 |
| --- | --- | --- |
| `options` | `MCodeOptions \| None` | 可选配置。若省略，则使用默认选项。 |
| `options.bin` | `str \| None` | 显式指定 `mcode` 可执行文件或 JS 入口。 |
| `options.data_dir` | `str \| None` | 转换为绝对路径后写入子进程的 `MINIMAX_DATA_DIR`。 |
| `options.env` | `dict[str, str] \| None` | 子进程环境。传入时替换 `os.environ`；`repr()` 只输出键名，不会打印 secret。 |
| `options.config_path` | `str \| None` | 作为运行时配置文件传入 CLI。 |

| 方法 | 返回值 | 语义 |
| --- | --- | --- |
| `start_thread(options=None)` | `Thread` | 创建新会话。首次 `run` 才会实际创建 Session。 |
| `resume_thread(thread_id, options=None)` | `Thread` | 继续已有会话。ID 必须是非空字符串。 |
| `_prepare_cli()` | `ResolvedCli` | 私有方法，确保只解析一次并执行 `check_cli_version`。 |
| `_child_env()` | `dict` | 私有方法，拼装环境变量。 |

`start_thread` 会在调用时把 `ThreadOptions.cwd` 转换成绝对路径，因此之后改变当前工作目录不会影响该 Thread 所属 workspace。`resume_thread` 会对空 ID 立即抛出 `MCodeInvocationError`。

**章节来源**
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py)
- [_cli.py:140-160](file://packages/code-sdk-python/src/minimax_code/_cli.py)

### 数据模型：`types.py`

| 类型 | 类别 | 用途 |
| --- | --- | --- |
| `ExecResultStatus` | `Literal` | `succeeded`、`failed`、`timeout`、`cancelled`、`limit_exceeded` |
| `ExecErrorCategory` | `Literal` | `config`、`runtime`、`internal` |
| `UsageSource` | `Literal` | `completed_responses`、`analytics_fallback`、`unavailable` |
| `ExecItemType` | `Literal` | `agent_message`、`reasoning`、`tool_call` |
| `PermissionPolicy` | `Literal` | `smart`、`full`、`off` |
| `ContextMode` | `Literal` | `standard`、`lightweight` |
| `PromptMode` | `Literal` | `tui`、`coding`、`work` |
| `ExecError` | `TypedDict` | CLI 错误分类、消息、可选码与是否可重试。 |
| `ModelIdentity` | `TypedDict` | provider、model、variant 等身份字段。 |
| `Usage` | `TypedDict` | 输入、输出、推理及缓存 token。 |
| `ExecResult` | `TypedDict` | `exec.completed.result`。 |
| `ExecItem` | `TypedDict` | item 增量或快照。 |
| `ThreadEvent` | `TypedDict` | 单个 CLI stream-event。 |
| `AgentMessageItem` | frozen dataclass | Agent 文本。 |
| `ReasoningItem` | frozen dataclass | 推理内容。 |
| `ToolCallItem` | frozen dataclass | 工具调用快照。 |
| `ThreadItem` | Union | 三类 item 的联合。 |
| `Turn` | frozen dataclass | `thread.run()` 成功的聚合结果。 |
| `MCodeOptions` | frozen dataclass | 客户端配置。 |
| `ThreadOptions` | frozen dataclass | Thread 级别配置。 |
| `RunOptions` | dataclass | 单次 Turn 配置。 |

`Turn` 中的 `final_response` 来自 `ExecResult.output`：字符串原样返回，`None` 转为空串，其他值转为 JSON 字符串。`durationMs` 必须是整数；`isinstance(value, bool)` 分支用于防御布尔被误当成整数的情况。

**章节来源**
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py)
- [thread.py:320-360](file://packages/code-sdk-python/src/minimax_code/thread.py)

### 异常层次：`errors.py`

所有 SDK 异常均继承自 `MCodeError`。它附带诊断信息，并在 `__reduce__` 中实现 pickle 友好性。

| 异常 | 含义 |
| --- | --- |
| `MCodeError` | 基类，携带 `exit_code`、`stderr`、`session_id`、`result`、`items`。 |
| `MCodeNotFoundError` | 找不到 `mcode` 可执行文件或 CLI 入口。 |
| `MCodeVersionError` | `mcode --version` 失败、无法读取版本或低于 0.6.3。 |
| `MCodeInvocationError` | SDK 参数非法或 CLI 以 `invocation` 退出码拒绝调用。 |
| `MCodeRunError` | Turn 结束状态为 `failed`、`timeout`、`limit_exceeded`。 |
| `MCodeAbortError` | Turn 被取消。 |
| `MCodeProtocolError` | CLI 输出不是有效 stream-json，或缺少 `exec.completed`。 |
| `ThreadBusyError` | 同一 Thread 仍有 Turn 在进行。 |

`error_for_result` 根据 `ExecResult.status` 选择 `MCodeAbortError` 或 `MCodeRunError`，并从 `error.message`、`error.category` 提取诊断信息。`error_for_exit` 处理“没有收到 `exec.completed`”的情形，把 CLI 退出码和 stderr tail 合并为最终错误。

**章节来源**
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py)

### 参数适配：`_args.py`

`validate_thread_options` 校验 `permission`、`mode`、`prompt_mode` 等白名单字段；当 resume 一个 `mode=lightweight` 的 Thread 时，直接抛 `MCodeInvocationError`。`validate_run_options` 要求 `timeout_ms` 和 `max_steps` 为正整数，并把 `timeout_ms` 上限限定在 `2**31 - 1`。

`build_exec_args` 生成 CLI argv：

- 固定包含 `exec`、`--output-format=stream-json`、`--input=-`、`--input-format=json`、`--cwd=<绝对路径>`；
- 新 Thread 传 `--mode`；已有 `thread_id` 传 `--session`；
- prompt 通过 stdin JSON 发送，system prompt 和 append system prompt 写入临时文件；
- `files` 逐个追加 `--file`；
- `timeout_ms` 转成 `<毫秒>ms`，再交给 CLI 的 `--timeout`。

**章节来源**
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py)

### CLI 适配：`_cli.py`

`resolve_cli` 的实现顺序是：`bin` → `MCODE_BIN` → `mcode`。Windows 上会区分 native、JS 后缀、`.cmd`/`.bat` 启动器、npm/shim，并对 npm 或官方安装程序生成的启动器进一步解析真实 JS 入口。`check_cli_version` 用 `--version` 做兼容性检查，版本解析失败、返回码非零或低于 `(0, 6, 3)` 时会抛出 `MCodeNotFoundError` 或 `MCodeVersionError`。

**章节来源**
- [_cli.py:1-200](file://packages/code-sdk-python/src/minimax_code/_cli.py)

## 架构总览

```mermaid
graph LR
    Application["应用代码"] --> AsyncApi["MCode<br/>异步客户端"]
    Application --> SyncApi["SyncMCode<br/>同步客户端"]
    AsyncApi --> Host["ThreadHost<br/>持有 config/env/cli 工厂"]
    Host --> Thread["Thread<br/>会话状态、busy 锁"]
    SyncApi --> SyncThread["SyncThread<br/>封装 event loop"]
    Thread --> Args["build_exec_args"]
    Thread --> Subprocess["mcode exec stream-json"]
    Subprocess --> Events["ThreadEvent"]
    Events --> Acc["ItemAccumulator"]
    Acc --> Turn["Turn"]
    Events --> Fail["error_for_result / error_for_exit"]
```

**图表来源**
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py)

`Thread` 只持有 session id。每个 Turn 都通过 `asyncio.create_subprocess_exec` 新建进程；随后循环读取 stdout 行，逐行解码为 `ThreadEvent`，通过 `parse_event_line` 转为 typed dict，并由 `ItemAccumulator` 去重、累积 item。直到收到 `exec.completed`，Turn 才完成。

**章节来源**
- [thread.py:1-60](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:280-480](file://packages/code-sdk-python/src/minimax_code/thread.py)

## 关键组件分析

### 异步 API：`MCode` 与 `Thread`

```mermaid
sequenceDiagram
    participant App as "应用程序"
    participant MCode as "MCode"
    participant Thread as "Thread"
    participant Cli as "ResolvedCli"
    participant Proc as "mcode 子进程"
    participant Parser as "_protocol.parse_event_line"

    App->>MCode: "MCode(MCodeOptions)"
    MCode->>MCode: "start_thread(ThreadOptions)"
    MCode->>Thread: "Thread(host, cwd, thread_id=None)"
    App->>Thread: "await thread.run(input, RunOptions)"
    Thread->>Thread: "validate_run_options(timeout_ms、max_steps)"
    Thread->>Cli: "await host.prepare_cli()"
    Cli->>Proc: "command([exec, stream-json, ...])"
    Thread->>Proc: "stdin.write({\"prompt\": input})"
    loop "每行 stdout"
        Proc-->>Thread: "raw line"
        Thread->>Parser: "parse_event_line(line)"
        Parser-->>Thread: "ThreadEvent"
        Thread->>Thread: "apply(item) 去重"
        Thread-->>App: "yield event"
    end
    Thread-->>App: "Turn 或抛出 MCodeError"
```

`Thread.run` 的协程语义如下：

1. 若上一个 StreamedTurn 仍在关闭，先等待其关闭；
2. 若 Thread 仍 busy，抛出 `ThreadBusyError`；
3. 校验 `RunOptions`；
4. 准备 system prompt 临时文件并构建 CLI argv；
5. 启动子进程，绑定 stdin、stdout、stderr；
6. 进入事件循环消费事件；
7. 若未收到 `exec.completed`，调用 `error_for_exit`；
8. 若 `status` 不是 `succeeded`，调用 `error_for_result`；
9. 否则构造 `Turn`。

**章节来源**
- [thread.py:240-360](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [errors.py:95-167](file://packages/code-sdk-python/src/minimax_code/errors.py)

### 流式 API：`StreamedTurn`

`StreamedTurn` 暴露三个关键点：

- `events`：`AsyncIterator[ThreadEvent]`，支持 `async for`；
- `cancel()`：请求 CLI 停止，流会继续收到终止前的事件；
- `aclose()`：在 event loop 上关闭流并完成清理；
- `__aenter__`/`__aexit__`：让 `async with` 成为确定性生命周期。

```mermaid
stateDiagram-v2
    [*] --> 运行中
    运行中 --> 已关闭 : "break、异常、任务取消"
    运行中 --> 已关闭 : "await streamed.aclose()"
    已关闭 --> 已关闭 : "重复 cancel 或 aclose"
```

`_TurnIterator` 保证迭代提前结束时调用 `StreamedTurn._close_in_background`，从而防止 abandoned Turn 泄漏；关闭时使用 `asyncio.shield`，避免外层 cancel 中断内部 cleanup。

**章节来源**
- [thread.py:80-175](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:190-235](file://packages/code-sdk-python/src/minimax_code/thread.py)

### 同步封装：`SyncMCode` 与 `SyncThread`

`SyncMCode` 创建一个私有的 `asyncio` event loop，并在 `close()` 中等待 subprocess transport 关闭、异步生成器收尾，然后关闭 loop。它提供：

| 方法 | 行为 |
| --- | --- |
| `SyncMCode(options=None)` | 创建 loop 与底层 `MCode`。 |
| `start_thread(options)` | 返回 `SyncThread`。 |
| `resume_thread(thread_id, options)` | 返回 `SyncThread`。 |
| `close()` | 关闭 loop；若在运行中的 loop 内调用，只关闭 loop 而不再次 run。 |
| `__enter__`/`__exit__` | 支持 context manager。 |

`SyncThread.run` 阻塞式等待 `Thread.run`，`SyncThread.run_streamed` 从异步生成器中取下一个 `ThreadEvent`，并在迭代提前结束时调用 `aclose`。

需要注意：这些阻塞方法不能在同一运行中的 event loop 上调用；否则会抛出带指引的 `RuntimeError`。

**章节来源**
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py)

### 参数到 CLI 的命令流转

```mermaid
flowchart TD
    Options["ThreadOptions、RunOptions"] --> Validate["_args.validate_*"]
    Validate --> Build["build_exec_args"]
    Build --> Cwd["相对文件与 cwd 解析为绝对路径"]
    Build --> SystemPrompt["system_prompt 写入临时文件"]
    Build --> Flags["--model、--permission、--mode/--session 等"]
    Build --> Files["--file"]
    Build --> Timeout["--timeout 毫秒后缀"]
    Flags --> ExecArgs["argv 列表"]
    Files --> ExecArgs
    Timeout --> ExecArgs
    ExecArgs --> StartProcess["create_subprocess_exec"]
```

**图表来源**
- [_args.py:1-90](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [thread.py:330-410](file://packages/code-sdk-python/src/minimax_code/thread.py)

**章节来源**
- [_args.py:20-90](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [thread.py:300-420](file://packages/code-sdk-python/src/minimax_code/thread.py)

### 与 TypeScript SDK 的约定对齐点

| 对齐点 | Python SDK |
| --- | --- |
| 通信格式 | `mcode exec --output-format=stream-json` |
| 事件 schema | `schemaVersion=1` 的 `ThreadEvent` |
| Session 复用 | 首 turn 创建 session，后续传入 `--session` |
| item 语义 | `item.started`、`item.updated`、`item.completed` |
| 结果 | `exec.completed.result` 中的 `status`、`usage`、`model`、`durationMs` |
| 错误 | `turn.failed`、`exec.completed.result.error` |
| 项目引用 | `packages/code-sdk/src/mcode.ts`、`thread.ts`、`exec-process.ts`、`args.ts`、`errors.ts` |

Python README 明确声明它镜像 TypeScript `@minimax-ai/code-sdk`；`thread.py` 与 `_args.py` 顶部注释也提到对应的 TS 文件，但实际的 protocol 契约体现在 `ThreadEvent`、`ExecResult`、`ExecError` 与 `*_items` 累加逻辑中。

**章节来源**
- [README.md:1-6](file://packages/code-sdk-python/README.md)
- [thread.py:1-6](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [types.py:1-10](file://packages/code-sdk-python/src/minimax_code/types.py)

## 依赖关系

```mermaid
graph LR
    Client["client.py"] --> Args["_args.py"]
    Client --> Cli["_cli.py"]
    Client --> Errors["errors.py"]
    Client --> Thread["thread.py"]
    Client --> Types["types.py"]
    Sync["sync.py"] --> Client
    Sync --> Thread
    Sync --> Types
    Thread --> Args
    Thread --> Cli
    Thread --> Items["_items.py"]
    Thread --> Protocol["_protocol.py"]
    Thread --> Errors
    Thread --> Types
```

`client.py` 是高层入口，`sync.py` 是阻塞包装层，`thread.py` 是实际编排层；`_args.py`、`_cli.py`、`_protocol.py`、`_items.py` 属于较低层的装配与协议能力。`errors.py` 与 `types.py` 被多个模块共同引用。

**图表来源**
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [thread.py:1-60](file://packages/code-sdk-python/src/minimax_code/thread.py)

**章节来源**
- [__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py)
- [thread.py:1-60](file://packages/code-sdk-python/src/minimax_code/thread.py)

## 超时、重试与取消

### 超时语义

- `RunOptions.timeout_ms` 由 CLI 自身负责主计时；
- SDK 额外设置一个后备 timer，延时约 `timeout_ms + BACKSTOP_EXTRA_S`；
- 若 CLI 未按预期自行退出，SDK 调用 `kill_for_timeout`，设置 `_Exec.backstop_fired=True`；
- 结束后 `error_for_exit(..., timed_out=True)` 会产出 `MCodeRunError(status="timeout")`；
- `terminate grace` 为 5 秒，用于 `exec.completed` 之后的 lingering 进程；
- `EXIT_DRAIN_S` 限制 CLI 退出后继续读取管道的时长。

**章节来源**
- [thread.py:30-50](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:220-240](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:390-450](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [errors.py:140-167](file://packages/code-sdk-python/src/minimax_code/errors.py)

### 取消语义

| 触发方式 | 行为 |
| --- | --- |
| `StreamedTurn.cancel()` | 对 Unix 发送 SIGTERM；Windows 下为硬终止。 |
| `async for` 中使用 `break` | 触发背景关闭，SIGTERM 后等待优雅关闭。 |
| 迭代体抛出异常 | 同样触发关闭。 |
| 外层 task 被 cancel | 本次 run 取消；后续 Thread run 会等到上次关闭结束，不再抛 `ThreadBusyError`。 |
| `await streamed.aclose()` | 确定性取消。 |
| `with SyncThread.run_streamed(...)` 或使用上下文 | 关闭 iterator 时释放 Turn。 |

CLI 的 cancel handler 是一次的：重复信号会走默认动作，可能跳过优雅关闭。因此在测试场景中对 `fake_mcode.py` 使用 `pkill -INT` 模拟 SIGINT/SIGTERM 行为，并通过日志断言关闭过程。

**章节来源**
- [thread.py:60-175](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:410-470](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [test_sdk.py:160-200](file://packages/code-sdk-python/tests/test_sdk.py)
- [fake_mcode.py:85-130](file://packages/code-sdk-python/tests/fake_mcode.py)

### 重试策略

SDK 没有内置自动重试。建议由上层根据 `error_for_result` 产出的 `ExecError.category`、`retryable`、`status` 决定：

| 决策依据 | 建议处理方式 |
| --- | --- |
| `category=config`、`invocation` | 不要自动重试；应先修正 model、权限、prompt。 |
| `category=runtime` | 视具体 message 决定是否限频重试。 |
| `category=internal` | 适合有限次数、带 backoff 的重试。 |
| `timeout` | 可重试，但应结合整体 budget。 |
| `cancelled` | 一般不应自动重试，除非是用户主动取消后的业务补偿。 |
| `limit_exceeded` | 不应自动重试，应回退、降级或上报。 |

## 常见问题定位

### mcode 命令未找到

| 症状 | 定位 |
| --- | --- |
| `MCodeNotFoundError`：`Could not find the mcode CLI on PATH` | 检查 `PATH`，或直接设置 `MCODE_BIN`。 |
| `MCodeNotFoundError`：`does not exist` | `MCodeOptions(bin=...)` 指向的文件不存在。 |
| Windows：无法确定 `.cmd` 入口 | 读取 `mcode.cmd` 头 4KB，检查 npm shim 或安装程序 launcher；仍失败则直接传 JS 入口。 |
| Node 未找到 | `_cli.ResolvedCli.command` 对 JS 入口依次使用 `self.node`、`shutil.which("node")`、字面量 `"node"`。 |
| CLI 过旧 | `check_cli_version` 抛 `MCodeVersionError`。 |

推荐排查路径：

1. 确认 `which mcode` 或 PowerShell 中 `$env:Path` 能命中；
2. 用 `MCodeOptions(bin=...)` 精确指定 JS entry；
3. 若使用全局安装，确认 `npm install -g @minimax-ai/code`；
4. 用 `fake_mcode.py` 复现：把 `env["MCODE_BIN"]` 指向 fake，并设置 `FAKE_MCODE_VERSION=0.5.0` 观察版本检查失败路径。

**章节来源**
- [_cli.py:60-100](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [_cli.py:135-170](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [errors.py:15-45](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [test_sdk.py:120-140](file://packages/code-sdk-python/tests/test_sdk.py)

### 认证失败

SDK 本身不负责登录流程，认证失败通常出现在 CLI 侧退出。可通过以下方式判断：

1. 捕获 `MCodeError` 并检查 `exit_code`；
2. 查看 `stderr`；SDK 保存了最后一段 stderr tail；
3. 查看 `result.error.code`、`category`、`message`；
4. 对 `invocation` 退出码，使用 `MCodeInvocationError`；
5. 对 3、4、6、7、70 等退出码，使用 `error_for_exit` 的默认映射。

测试用例中的 `crash`、`failed`、`error_no_message` 覆盖了 CLI 正常退出但 `result.error` 缺失或 message 缺失的情况。

**章节来源**
- [errors.py:95-167](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [test_sdk.py:100-120](file://packages/code-sdk-python/tests/test_sdk.py)
- [fake_mcode.py:130-161](file://packages/code-sdk-python/tests/fake_mcode.py)

### stream 中断或结束未触发

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `exec.started` 后无事件 | CLI 没有 stdout，或命令行参数导致 prompt 未被消费 | 使用 `FAKE_MCODE_SCENARIO=garbage` 观察 `MCodeProtocolError`，再确认 stdin JSON 已被写入。 |
| `exec.completed` 未出现 | CLI 崩溃或以非 `completed` 状态退出 | 检查 `MCodeRunError.status`、`exit_code`、`stderr`、`result`。 |
| 迭代提前结束但未释放 Thread | 忘记 `break`、异常或未 `aclose()` | 改为 `async with await thread.run_streamed(...)`，或在 finally 中 `aclose()`。 |
| 下游 grandchild 持 pipe | SDK 在 CLI 退出后最多等待 `EXIT_DRAIN_S` 读取剩余输出。 | 这是受控的 drain；不要在无限管道上长期阻塞。 |
| CLI 在 `exec.completed` 后仍存活 | SDK 最多等待 5 秒后强制终止。 | 检查 CLI 自身资源释放逻辑。 |
| timeout 未生效 | CLI 尚未开始自己的计时 | SDK 的 `BACKSTOP_EXTRA_S` 已预留启动 slack，但仍可能出现边界延迟。 |
| cancel 无效 | Windows 使用进程终止而非 SIGTERM | Windows 上表现为快速杀死，而不是优雅关闭。 |
| `FutureTask was awaited after CancelledError` | async 接口被用于 sync context，或流未正确关闭 | 在 Jupyter 或 already running loop 中改用异步 API，并确保 `aclose`。 |

验证用的最小思路：

- 成功路径对应 `fake_mcode scenario ok`；
- 失败路径对应 `failed`；
- 中断路径对应 `slow` 并观察 `signal ...`、`completed` 日志；
- linger 路径对应 `linger`；
- grandchild path 对应 `grandchild`、`grandchild_crash`。

**章节来源**
- [thread.py:180-240](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [thread.py:360-450](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [errors.py:95-167](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [fake_mcode.py:60-161](file://packages/code-sdk-python/tests/fake_mcode.py)
- [test_sdk.py:160-200](file://packages/code-sdk-python/tests/test_sdk.py)

### 同步 API 不可用

如果报错形如：“阻塞式 minimax_code 接口不能在运行的事件循环中执行”，说明调用了 `SyncMCode` 或 `SyncThread` 的方法，但当前已有 event loop。Jupyter notebook cell、`async def` 函数以及其他异步框架环境中应直接使用 `MCode` 与 `await`。

`SyncMCode` 的 `close()` 也会检测是否在运行 loop：若是，只关闭 loop，避免二次 `run_until_complete`。

**章节来源**
- [sync.py:15-35](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [sync.py:70-101](file://packages/code-sdk-python/src/minimax_code/sync.py)

## 示例用法

### 同步创建 Client、提交 prompt 并等待结果

`examples/basic.py` 展示了异步版本：构造 `MCode`、用 `ThreadOptions(cwd=..., permission=...)` 创建 Thread、`await thread.run(prompt)`、取得 `turn.final_response` 与 `turn.usage`，再用 `client.resume_thread(thread.id)` 继续同一 workspace 中的对话。

同步等价写法使用 `SyncMCode`：

```python
from minimax_code import SyncMCode

with SyncMCode() as client:
    thread = client.start_thread()
    print(thread.run("hello").final_response)
```

同步版也可用 `thread.run_streamed("again")` 迭代 `ThreadEvent`，并在迭代提前结束时自动调用底层 `aclose()`。

**章节来源**
- [basic.py:1-22](file://packages/code-sdk-python/examples/basic.py)
- [README.md:30-85](file://packages/code-sdk-python/README.md)
- [sync.py:60-101](file://packages/code-sdk-python/src/minimax_code/sync.py)

### 去重与增量消费流式响应

`examples/streaming.py` 展示了 `run_streamed`：

- 对 `agent_message`，消费 `contentDelta`；
- 对 `tool_call`，只在 `item.completed` 时打印最终 tool name；
- 对 `turn.failed`，打印 `event["error"]`。

增量去重的关键在于 `thread.py` 中的 `ItemAccumulator.apply(event)`：

- `item.started` 中的 delta 不会被 skip；
- `item.updated` 中的 snapshot 若与上一次相同，会被忽略；
- 相同 `id` 的重复 tool snapshot 会被过滤；
- 完整消息出现在 `item.completed`。

```mermaid
flowchart TD
    Event["ThreadEvent"] --> CheckItem{"是否有 item"}
    CheckItem -->|否| EmitRaw["直接 yield"]
    CheckItem -->|是| DeltaHas{"有 contentDelta 吗"}
    DeltaHas -->|是| EmitDelta["yield 增量"]
    DeltaHas -->|否| Compare["与上一快照比较"]
    Compare --> Same{"内容与类型一致?"}
    Same -->|是| Skip["丢弃重复快照"]
    Same -->|否| EmitSnapshot["yield 新快照"]
    EmitRaw --> Done["结束"]
    EmitDelta --> Done
    EmitSnapshot --> Done
    Skip --> Done
```

**图表来源**
- [streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py)
- [thread.py:400-450](file://packages/code-sdk-python/src/minimax_code/thread.py)

**章节来源**
- [streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py)
- [types.py:110-160](file://packages/code-sdk-python/src/minimax_code/types.py)
- [test_sdk.py:85-100](file://packages/code-sdk-python/tests/test_sdk.py)

## 结论

`minimax-code-sdk` 的 Python API 围绕 `MCode`、`Thread`、`SyncMCode` 三层展开：前者负责 CLI 与 Session 生命周期，中间层负责子进程与 stream-json 协议装配，后者在不引入外部 event loop 的代码里提供同步外观。

采用本参考时，建议始终：

- 用 `async with await thread.run_streamed(...)` 或 `await streamed.aclose()` 管理流；
- 用 `RunOptions(timeout_ms=...)` 控制长时间 Turn，并用 `MCodeRunError(status="timeout")` 识别后备中止；
- 用 `error_for_result` 的分类区分配置错误、运行错误、内部错误、取消与超限；
- 不在运行中的 event loop 上使用 `SyncMCode`；
- 对认证失败优先检查 `exit_code`、`stderr`、`result.error.category`。

对于复杂业务，可以基于 `ThreadEvent` 做自定义渲染：消息 delta、推理项、工具调用、使用量、模型身份、Turn 状态与耗时均可从事件与 `Turn` 中提取。