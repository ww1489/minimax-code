# Client 与同步/异步客户端

<cite>
**本文引用的文件**   
- [client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [_cli.py](file://packages/code-sdk-python/src/minimax_code/_cli.py)
- [thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [basic.py](file://packages/code-sdk-python/examples/basic.py)
- [README.md](file://packages/code-sdk-python/README.md)
</cite>

## 目录

1. [介绍](#介绍)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与生命周期注意事项](#性能与生命周期注意事项)
8. [故障诊断指南](#故障诊断指南)
9. [示例逐行解读：examples/basic.py](#示例逐行解读examplesbasy)
10. [结论](#结论)

## 介绍

Python SDK `minimax_code` 是本地 MiniMax Code 智能体的 Python 客户端层，面向 `mcode` 命令行工具。它把 `mcode exec --output-format=stream-json` 的输出解析为事件流，并以异步优先的线程模型暴露给用户，同时提供面向没有事件循环环境的阻塞式封装。

需要重点区分三种使用方式：

| 类 | 运行环境 | 事件循环责任 | 典型入口 |
|---|---|---|---|
| `MCode` | 已有事件循环 | 由调用方管理，例如 `asyncio.run(main)`、FastAPI、Jupyter、其他 `async def` | `start_thread()` / `resume_thread()` |
| `SyncMCode` | 普通同步脚本 | SDK 创建并关闭自己的私有事件循环 | `with SyncMCode() as client:` |
| `SyncThread` | 同步脚本中操作单个会话 | 包装内部 `Thread` 的异步 API | `thread.run()` / `thread.run_streamed()` |

底层行为统一遵循“每次 Turn 启动一个 `mcode exec` 子进程，并通过 `--session` 延续会话”的设计；SDK 不缓存进程，只缓存解析完成的 CLI 路径与版本检查结果。

## 项目结构

Python SDK 位于 `packages/code-sdk-python`，本次文档直接相关的源代码都在 `src/minimax_code` 下，公开 API 通过 `__init__.py` 暴露给用户。

```mermaid
graph TB
    A["examples/basic.py"] --> B["MCode<br/>client.py"]
    A --> C["ThreadOptions<br/>types.py"]
    B --> D["Thread<br/>thread.py"]
    B --> E["ThreadHost<br/>thread.py"]
    B --> F["_prepare_cli()<br/>client.py"]
    F --> G["resolve_cli / check_cli_version<br/>_cli.py"]
    G --> H["ResolvedCli<br/>_cli.py"]
    B --> I["MINIMAX_DATA_DIR / _child_env<br/>client.py"]
    J["SyncMCode / SyncThread<br/>sync.py"] --> B
    J --> K["私有事件循环<br/>sync.py"]
    D --> L["_Exec / StreamedTurn<br/>thread.py"]
    M["MCodeOptions / ThreadOptions / RunOptions<br/>types.py"] --> B
    M --> D
    N["MCodeError 系列<br/>errors.py"] --> G
    N --> D
```

**图示来源**

- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [_cli.py:1-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L1-L205)
- [thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L480)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)
- [errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)

**本节引用来源**

- [client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [sync.py:1-101](file://packages-code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)

## 核心组件

### `MCode`：一次解析、按需启动线程

`MCode.__init__(options)` 只做两件事：

1. 保存 `MCodeOptions`，默认空对象；
2. 用 `ThreadHost` 建立子进程配置：

   - `config_path` 被转换为绝对路径；
   - `child_env` 指向 `_child_env()`；
   - `prepare_cli` 指向异步方法 `_prepare_cli()`。

`_prepare_cli()` 是懒加载的关键：第一次真正需要启动 `mcode exec` 时才执行。它使用 `asyncio.Lock` 保证同一进程中最多只有一个并发路径执行 CLI 解析与版本校验。成功时写入 `self._cli`；失败时保留其初始值 `None`，因此“找不到 CLI 或版本太旧”不会永久阻止后续安装完成后的重试。

CLI 查找优先级是：

1. `MCodeOptions.bin`；
2. 环境变量 `MCODE_BIN`；
3. `PATH` 中的 `mcode`。

`MINIMAX_DATA_DIR` 只在 `MCodeOptions.data_dir` 非空时设置到子进程环境，且会先转成绝对路径，避免依赖工作目录变化改变数据目录位置。

**本节引用来源**

- [client.py:11-74](file://packages/code-sdk-python/src/minimax_code/client.py#L11-L74)
- [types.py:121-140](file://packages/code-sdk-python/src/minimax_code/types.py#L121-L140)

### `start_thread()` 与 `resume_thread()`

两个方法的差异集中在首次 Session 语义与 `cwd` 约束上：

| 方法 | 首次会话创建时机 | `cwd` 要求 | 轻量模式限制 |
|---|---|---|---|
| `start_thread(options)` | 首个 Turn 触发 `session.started` | 可省略；缺省为当前工作目录，并在 `Thread` 创建时固定 | 允许 |
| `resume_thread(thread_id, options)` | 立即把 `thread_id` 作为 `sessionId` 传给 `mcode exec --session` | 应传入与创建时相同的 `cwd`；若省略，会读取调用时的当前目录，但可能与 CLI 记录的 Workspace 不符 | 不允许 resume，`validate_thread_options` 会在 resume 分支拒绝 |

两者都调用 `Thread(self._host, _with_absolute_cwd(options), session_id)`。`_with_absolute_cwd()` 使用 `os.path.abspath()` 把相对目录解析为绝对目录，这是为了避免之后执行 `os.chdir()` 改变实际工作区。

`resume_thread()` 对空或非字符串 ID 抛出 `MCodeInvocationError`，用于快速发现调用错误。

**本节引用来源**

- [client.py:26-52](file://packages/code-sdk-python/src/minimax_code/client.py#L26-L52)
- [client.py:75-76](file://packages/code-sdk-python/src/minimax_code/client.py#L75-L76)
- [types.py:142-159](file://packages/code-sdk-python/src/minimax_code/types.py#L142-L159)

### `SyncMCode` 与 `SyncThread`

`SyncMCode` 是一个阻塞入口，它的内部状态包括：

- `self._loop = asyncio.new_event_loop()`：私有事件循环；
- `self._client = MCode(options)`：内部异步客户端。

所有阻塞方法都把协程交给 `_run()`。如果检测到已有运行中的事件循环，`_run()` 先尝试调用协程对象的 `close()`，然后抛出 `RuntimeError`。这个设计有两层考虑：

- 避免在 Jupyter、Flask AsyncEngine、FastAPI、`async def` 等环境中阻塞主事件循环；
- 主动关闭未等待的协程，减少“从未 await 协程”的运行时告警。

`close()` 的正常流程是：

1. 若循环已关闭则返回；
2. 若从运行中的事件循环调用（属于不支持的使用方式），直接关闭私有循环而不再次运行 Turn；
3. 否则调用 `shutdown_asyncgens()`，保证异步生成器可以释放资源；
4. 关闭事件循环。

上下文管理器协议让 `with SyncMCode() as client:` 成为推荐用法，`__exit__` 会无条件调用 `close()`。

```mermaid
flowchart TD
    Start(["SyncMCode.__init__"]) --> NewLoop["创建新事件循环"]
    NewLoop --> BuildClient["构造内部 MCode"]
    BuildClient --> Use{"是否在运行中的事件循环内调用？"}
    Use -->|"否"| Exec["run_until_complete(协程)"]
    Use -->|"是"| CloseCoro["尝试关闭协程"]
    CloseCoro --> RaiseRuntime["抛出 RuntimeError"]
    Exec --> Done{"是否 close() 或退出 with？"}
    Done -->|"否"| KeepAlive["保持循环存活"]
    Done -->|"是"| Shutdown["等待 async generator 关闭"]
    Shutdown --> LoopClose["关闭事件循环"]
    KeepAlive --> End([退出)
    LoopClose --> End
    RaiseRuntime --> End
```

**图示来源**

- [sync.py:20-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L101)

**本节引用来源**

- [sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)

### `_cli.ResolvedCli`：一次解析、多次复用

`ResolvedCli` 描述“如何启动 CLI”，包含三个关键字段：

| 字段 | 含义 |
|---|---|
| `path` | 可直接运行的可执行文件，或通过 Node 执行的 JS 入口 |
| `node` | Windows npm/pnpm shim 或 installer launcher 中检测到的固定 Node 路径；为空时使用 `PATH` 中的 `node` |
| `launcher` | Windows installer 根启动器路径；若存在，每次 `command()` 都会重新读取发布指针 |

`resolve_cli()` 的解析顺序与 `command()` 的执行语义是互补关系：

- 先按 `bin → MCODE_BIN → PATH/mcode` 找到候选；
- 再根据扩展名决定是否跳过 shell、是否需要跟随 npm/pnpm `.cmd` shim，或直接使用 installer 的版本化指针；
- `check_cli_version()` 通过实际运行 `--version` 做兼容性校验。

当 `ResolvedCli.launcher` 不为空时，`command()` 会重新读取 `<prefix>\current` 和 `<prefix>\releases\<release>\.mcode-launcher.cmd`，从而在同一个长生命周期的 Turn 之间也能感知 `mcode` 自更新。

**本节引用来源**

- [_cli.py:45-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L45-L116)

### 每个 Turn 一个 `mcode exec` 子进程

`Thread._start()` 负责：

1. 处理并发保护：如果上一次 Turn 被提前中断，会先等待其关闭任务完成；
2. 构建参数列表，把 `ThreadOptions`、`RunOptions`、`config_path`、提示词文件以及 `--session` 一并交给 `build_exec_args()`；
3. 调用 `asyncio.create_subprocess_exec(cli.command(args), ...)` 启动独立进程；
4. 维护 `StreamedTurn`、事件生成器与后台清理回调。

`--session` 的值来自 `self._session_id`；首次调用时为 `None`，因此 CLI 会创建新 Session。一旦收到第一个事件中的 `sessionId`，`self._session_id` 就会被填充，后续 `run()` 会把该 ID 传给 `--session`，实现同 Workspace 下的会话延续。

每个 `mcode exec` 的生命周期由以下部分共同控制：

| 机制 | 作用 |
|---|---|
| `timeout_ms` | 由 CLI 负责超时；SDK 在此基础上额外设置 backstop |
| backstop | `timeout_ms` 秒后经过缓冲期调用 `kill_for_timeout()` |
| 正常结束 | 读取到 `exec.completed` 后最多再等待 5 秒让 lingering 进程退出 |
| 取消 | SIGTERM；Windows 上直接终止；仍未退出时使用 SIGKILL |
| 管道保持 | 退出后再读取 stderr 最长 2 秒，防止继承管道的子进程阻塞 |

**本节引用来源**

- [thread.py:256-335](file://packages/code-sdk-python/src/minimax_code/thread.py#L256-L335)
- [thread.py:336-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L336-L460)
- [thread.py:213-239](file://packages/code-sdk-python/src/minimax_code/thread.py#L213-L239)

## 架构总览

```mermaid
sequenceDiagram
    participant User as "应用程序"
    participant Sync as "SyncMCode"
    participant Loop as "私有事件循环"
    participant Client as "MCode"
    participant Host as "ThreadHost"
    participant Cli as "ResolvedCli"
    participant Proc as "mcode exec 子进程"

    User->>Sync: "start_thread()"
    Sync->>Loop: "_run(...)"
    Loop->>Client: "start_thread(ThreadOptions)"
    Client->>Host: "Thread(host, absolute_cwd, None)"

    Note over Client,Proc: "首次 run() 时才准备 CLI 并启动进程"

    User->>Sync: "run(prompt)"
    Sync->>Loop: "_run(Thread.run)"
    Loop->>Client: "prepare_cli()"
    Client->>Cli: "resolve_cli(bin, env)"
    Client->>Cli: "check_cli_version(cli, env)"
    Client-->>Client: "成功才缓存 ResolvedCli"

    Client->>Proc: "mcode exec --session ... <prompt>"
    Proc-->>Client: "stream-json 事件"
    Client->>Client: "首次事件提取 sessionId"
    Client-->>User: "Turn(result, usage)"

    User->>Client: "resume_thread(thread.id)"
    Client->>Proc: "mcode exec --session <persisted id>"
    Proc-->>Client: "沿用上次 Workspace 与权限策略"
```

**图示来源**

- [client.py:11-74](file://packages/code-sdk-python/src/minimax_code/client.py#L11-L74)
- [sync.py:20-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L101)
- [_cli.py:90-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L90-L116)
- [thread.py:256-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L256-L460)

## 详细组件分析

### CLI 解析与 Windows shims

`_cli.resolve_cli()` 对显式参数和 `MCODE_BIN` 做 `expanduser()` 与 `abspath()`，不存在时抛出 `MCodeNotFoundError`。对于 `PATH` 中的 `mcode`，使用 `shutil.which("mcode", path=...)`，其中 `PATH` 也按平台大小写规则解析——Windows 下使用键名的 `upper()` 比较，因此 `Path`、`PATH` 都可匹配。

进入 `_from_executable()` 后，主要分三条路径：

1. JS 入口或以 `.exe`、`.com` 结尾的可执行文件，直接返回 `ResolvedCli(path)`；
2. `.cmd` / `.bat` 走 `resolve_cmd_launcher()`；
3. 其他 shell shim 走 `_parse_shim(_SHELL_SHIM_ENTRY, ...)`, 并附加相邻位置的 `node.exe`。

Windows installer 的根启动器识别依据是两行文本：读取 `current` 得到的 release key，以及以 `CALL "%~dp0releases\<release>\.mcode-launcher.cmd"` 的方式调用发布级启动器。只有这两个约定同时满足且 release 符合 `[0-9A-Za-z][0-9A-Za-z._-]*` 的正则时，才会记录 `launcher` 字段。

随后每次调用 `ResolvedCli.command()`，仍会再次跟随版本指针，这保证了：即使某个 Turn 过程中 CLI 完成了自更新，下一个 Turn 也能命中新版。

```mermaid
flowchart TD
    Entry["resolve_cli(bin, env)"] --> HasBin{"bin 或 MCODE_BIN 是否为非空字符串？"}
    HasBin -->|"是"| Expand["expanduser + abspath"]
    Expand --> Exists{"文件是否存在？"}
    Exists -->|"否"| NotFoundBin["MCodeNotFoundError(bin 或 MCODE_BIN)"]
    Exists -->|"是"| FromExe["_from_executable(path)"]
    HasBin -->|"否"| Which["shutil.which(mcode, env.PATH)"]
    Which --> Found{"找到 mcode？"}
    Found -->|"否"| NotFoundPath["MCodeNotFoundError(PATH)"]
    Found -->|"是"| FromExe
    FromExe --> Extension{"扩展名类型？"}
    Extension -->|"JS/.exe/.com"| Direct["ResolvedCli(path)"]
    Extension -->|".cmd/.bat"| CmdLaunch["resolve_cmd_launcher"]
    Extension -->|"其他 shim"| ShellShim["_parse_shim(SHELL_SHIM_ENTRY)"]
    CmdLaunch --> Pointer{"是否为官方版本化指针？"}
    Pointer -->|"是"| Launcher["ResolvedCli(launcher, launcher=launcher)"]
    Pointer -->|"否"| Failed["None 并上报 MCodeNotFoundError"]
```

**图示来源**

- [_cli.py:90-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L90-L116)
- [_cli.py:118-162](file://packages/code-sdk-python/src/minimax_code/_cli.py#L118-L162)
- [_cli.py:164-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L164-L205)

**本节引用来源**

- [_cli.py:45-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L45-L205)

### 版本校验的错误分支

`check_cli_version(cli, env)` 的运行流程如下：

1. 执行 `cli.command(["--version"])`；
2. 标准输入设为 `DEVNULL`，标准输出、标准错误分别用管道收集；
3. 最长时间 30 秒；
4. `OSError` 和 `asyncio.TimeoutError` 转为 `MCodeNotFoundError`；
5. `returncode != 0` 转为 `MCodeVersionError`，携带 `exit_code` 与解码后的 stderr；
6. 用正则 `(\\d+)\\.(\\d+)\\.(\\d+)` 提取版本号；
7. 无法解析时抛出 `MCodeVersionError`；
8. 小于 `MIN_CLI_VERSION=(0, 6, 3)` 时抛出 `MCodeVersionError`，提示最小版本并要求升级。

因为 `_prepare_cli()` 只在成功路径赋值 `self._cli`，所以版本校验失败后不会缓存 CLI，用户可以在安装新版本后重新实例化 `MCode` 并再次调用 `start_thread()`。

```mermaid
flowchart TD
    Start(["check_cli_version(cli, env)"]) --> VersionProc["create_subprocess_exec(--version)"]
    VersionProc --> Wait{"communicate 完成？"}
    Wait -->|"OSError 或超时"| NotFound["MCodeNotFoundError"]
    Wait -->|"成功"| ReturnCode{"returncode == 0？"}
    ReturnCode -->|"否"| OldCLI["MCodeVersionError(exit_code, stderr)"]
    ReturnCode -->|"是"| Parse["parse_version(text)"]
    Parse --> Parsed{"能解析出 X.Y.Z？"}
    Parsed -->|"否"| Schema["MCodeVersionError(无法读取版本)"]
    Parsed -->|"是"| Compare{"版本 >= (0, 6, 3)？"}
    Compare -->|"否"| Upgrade["MCodeVersionError(提示升级)"]
    Compare -->|"是"| Pass(["通过"])
```

**图示来源**

- [_cli.py:190-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L190-L205)
- [client.py:57-69](file://packages/code-sdk-python/src/minimax_code/client.py#L57-L69)

**本节引用来源**

- [_cli.py:190-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L190-L205)

### Thread、Turn 与流式迭代

`Thread.run()` 的行为可以概括为：

1. 通过 `_start()` 获取 `StreamedTurn`；
2. 使用 `async with streamed:` 确保即使循环体抛错也能正确关闭；
3. 迭代事件直到收到 `exec.completed`；
4. 如果没有 `result`，抛出 `MCodeProtocolError`；
5. 如果 `status != "succeeded"`，抛出 `MCodeRunError` 或 `MCodeAbortError`；
6. 如果 `durationMs` 类型异常，抛出 `MCodeProtocolError`；
7. 最终返回 `Turn`，其中 `usage` 和 `model` 可能为空，`items` 由 `ItemAccumulator` 累计。

`run_streamed()` 返回尚未消费的 `StreamedTurn`；对调用方而言，普通迭代是安全边界：遇到 `turn.failed` 只是普通事件，真正的错误或未完成退出才会从异步生成器抛出。

`StreamedTurn` 支持两种取消语义：

| 方式 | 效果 |
|---|---|
| `streamed.cancel()` | 发送 SIGTERM；CLI 继续输出结尾事件，流结束后结束 |
| 提前跳出 `async for`、异常或 Task cancel | 启动后台关闭任务，SIGTERM 后再 SIGKILL；下一次 `Thread.run()` 会先等待该关闭任务 |

此外，`_TurnIterator.__del__` 会在迭代器未被完全消费时发起背景关闭，这覆盖了 `break` 或异常离开循环的情况，避免因解释器 shutdown 阶段禁止创建任务而忽略清理逻辑。

**本节引用来源**

- [thread.py:336-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L336-L460)
- [thread.py:72-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L72-L200)

### 数据类型与选项契约

SDK 的类型定义刻意采用宽松设计：事件和 Result 使用 `TypedDict`，新增字段使用 `NotRequired`；`agent_message`、`reasoning`、`tool_call` 使用 union 加 frozen dataclass 组合。这样较新的 `mcode` CLI 添加字段或事件后，不会影响当前 Python SDK 的解析。

| 类型 | 用途 | 关键约束 |
|---|---|---|
| `MCodeOptions` | 客户端级配置 | `env` 非空时会替换整个子进程环境；`repr()` 隐藏 secret |
| `ThreadOptions` | 线程与工作区配置 | `mode="lightweight"` 不可 resume |
| `RunOptions` | 单次 Turn 配置 | `files` 相对于 `cwd`；`timeout_ms` 由 CLI 强制、SDK 提供 backstop |
| `ThreadEvent` | CLI 流事件 | `type` 必须判断；未知类型原样透出 |
| `ExecResult` | `exec.completed.result` | `schemaVersion: 1`，`status` 决定成功或错误分支 |
| `Turn` | `run()` 的返回值 | `usage`、`model` 可为 `None` |

**本节引用来源**

- [types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)

## 依赖关系分析

```mermaid
classDiagram
    class MCode {
        -MCodeOptions _options
        -ResolvedCli _cli
        -asyncio.Lock _lock
        +__init__(options)
        +start_thread(options) Thread
        +resume_thread(thread_id, options) Thread
        -_child_env() dict
        -_prepare_cli() ResolvedCli
    }

    class SyncMCode {
        -asyncio.AbstractEventLoop _loop
        -MCode _client
        +__init__(options)
        +start_thread(options) SyncThread
        +resume_thread(thread_id, options) SyncThread
        +close() void
        +__enter__() SyncMCode
        +__exit__(*exc) void
    }

    class SyncThread {
        -asyncio.AbstractEventLoop _loop
        -Thread _thread
        +id str
        +run(input, options) Turn
        +run_streamed(input, options) Iterator
    }

    class ThreadHost {
        +str config_path
        +Callable child_env
        +Callable prepare_cli
    }

    class Thread {
        -ThreadHost _host
        -ThreadOptions _options
        -str _session_id
        -bool _busy
        +id str
        +run(input, options) Turn
        +run_streamed(input, options) StreamedTurn
    }

    class ResolvedCli {
        +str path
        +str node
        +str launcher
        +command(args) list
    }

    class StreamedTurn {
        +AsyncIterator events
        +cancel() void
        +aclose() void
        +__aenter__() StreamedTurn
        +__aexit__(...) void
    }

    MCode --> ThreadHost : "持有"
    MCode --> ResolvedCli : "懒加载并缓存"
    SyncMCode --> MCode : "包装"
    SyncThread --> Thread : "包装"
    Thread --> ThreadHost : "调用"
    Thread --> StreamedTurn : "创建"
    StreamedTurn --> Thread : "共享关闭与释放"
```

**图示来源**

- [client.py:11-76](file://packages/code-sdk-python/src/minimax_code/client.py#L11-L76)
- [sync.py:20-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L101)
- [thread.py:72-335](file://packages/code-sdk-python/src/minimax_code/thread.py#L72-L335)
- [_cli.py:45-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L45-L116)

**本节引用来源**

- [client.py:11-76](file://packages/code-sdk-python/src/minimax_code/client.py#L11-L76)
- [sync.py:20-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L101)
- [thread.py:72-335](file://packages/code-sdk-python/src/minimax_code/thread.py#L72-L335)
- [_cli.py:45-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L45-L116)

## 性能与生命周期注意事项

| 方面 | SDK 行为 | 实践建议 |
|---|---|---|
| CLI 解析 | 进程级 `asyncio.Lock` 单例，成功后缓存 | 同一进程中复用同一个 `MCode` 实例 |
| 子进程 | 每次 `mcode exec` 新建 | 长时间对话应使用 `resume_thread()` 复用 `thread.id` |
| `data_dir` | 只注入 `MINIMAX_DATA_DIR` 环境变量 | 长期运行的服务应固定 `data_dir`，避免随业务 `chdir()` 变化 |
| `env` | 非空时整体替换子进程环境 | 避免泄露 token；日志中使用 `repr(MCodeOptions(env=...))` |
| `timeout_ms` | CLI 超时时由 SDK 额外 wait 缓冲期 | 合理放大 backstop 时间，避免误判“卡住” |
| 取消 | SIGTERM，Windows 上立即终止 | 交互式场景优先 `streamed.cancel()` |
| 未耗尽迭代 | `__del__` 触发背景关闭 | 生产代码推荐 `async with streamed:` 或显式 `await streamed.aclose()` |
| `cwd` | `start_thread()` 创建 Thread 时解析绝对路径 | resume 时必须传相同工作目录 |
| 轻量模式 | `ThreadOptions(mode="lightweight")` | 不支持 resume |

需要注意的是，“每个 Turn 一个子进程”并非无限内存占用：进程退出、stdout 管道、stderr drain task 与临时提示词目录都会在事件循环任务完成后释放。只有在 `run()` 或 `async for` 中途取消时，SDK 才会显式发起关闭序列。

[本节为通用指导，不包含特定源码行号引用]

## 故障诊断指南

### CLI 未找到：`MCodeNotFoundError`

可能来源有三处：

| 触发点 | 说明 |
|---|---|
| `bin` 或 `MCODE_BIN` 指向的文件不存在 | 报错中包含来源名称和绝对路径 |
| `PATH` 中找不到 `mcode` | 提示安装、`MCODE_BIN` 与 `MCodeOptions(bin=...)` |
| `.cmd` / `.bat` 无法确定 JS 入口 | 提示显式传入 CLI 的 JS 入口 |
| Windows 版本化指针失效 | `ResolvedCli.command()` 认为 installer 根启动器不再指向可用发布版 |
| `--version` 执行失败 | `OSError` 或 30 秒超时同样归入 `MCodeNotFoundError` |

安装提示使用常量 `MCODE_INSTALL_HINT = "npm install -g @minimax-ai/code@latest"`。建议在捕获错误后立即向用户展示该命令。

**本节引用来源**

- [_cli.py:90-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L90-L116)
- [_cli.py:118-162](file://packages/code-sdk-python/src/minimax_code/_cli.py#L118-L162)
- [_cli.py:190-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L190-L205)
- [errors.py:18-19](file://packages/code-sdk-python/src/minimax_code/errors.py#L18-L19)

### 版本过旧：`MCodeVersionError`

当 `mcode --version` 返回非零退出码、无法解析语义版本，或解析出的版本小于 `(0, 6, 3)` 时抛出。该错误携带：

- `exit_code`：CLI 返回码；
- `stderr`：CLI 原始输出，适合贴进问题报告；
- `session_id`、`result`、`items`：部分字段仅在运行时错误更常见，版本阶段通常不含 `session_id`。

由于 `_prepare_cli()` 失败时不缓存 `ResolvedCli`，应用可以等待运维安装新版本后重试，也可以重新构造 `MCode(options)`。

**本节引用来源**

- [_cli.py:190-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L190-L205)
- [client.py:57-69](file://packages/code-sdk-python/src/minimax_code/client.py#L57-L69)

### 启动后无输出或无响应

排查顺序建议如下：

1. **确认命令确实执行**：`resolved_cli.path` 是否正确、是否被 Windows 别名覆盖、Node shim 是否能解析到真实 JS 入口；
2. **检查输出格式**：SDK 期望 CLI 使用 `--output-format=stream-json`；该参数由 `build_exec_args()` 拼接到 `mcode exec`，不应手工修改；
3. **查看退出码**：`MCodeExecutionExitCodes` 中 `success=0`、`invocation=2`、`config=3`、`runtime=4`、`timeout=6`、`limit=7`、`internal=70`、`cancelled=130`、`broken_pipe=141`；
4. **关注 `exec.completed`**：`Thread.run()` 依赖它结束 Turn；如果 CLI 退出但未产生 `exec.completed`，SDK 会通过 `error_for_exit()` 映射为 `MCodeRunError`、`MCodeInvocationError`、`MCodeAbortError` 或 `MCodeProtocolError`；
5. **注意超大 stdout**：每行上限约 64MB；超过会抛出 `MCodeProtocolError("mcode stdout line exceeds the size limit.")`；
6. **Windows shim 行为**：SDK 避免通过 `cmd.exe` 启动 CLI，否则会失去取消控制和精确子进程回收；因此无法解析的 `.cmd` 会被拒绝。

**本节引用来源**

- [errors.py:11-20](file://packages/code-sdk-python/src/minimax_code/errors.py#L11-L20)
- [errors.py:89-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L89-L167)
- [thread.py:336-460](file://packages/code-sdk-python/src/minimax_code/thread.py#L336-L460)
- [_cli.py:45-116](file://packages/code-sdk-python/src/minimax_code/_cli.py#L45-L116)

### 已在运行中的事件循环里调用阻塞 API

在 Jupyter Notebook、FastAPI/Starlette 路由、任何 `async def` 中调用 `SyncMCode().run(...)` 会抛出：

```text
RuntimeError: The blocking minimax_code API cannot run inside a running event loop; use the async API (MCode) with await.
```

原因是在 `_run()` 中检测到 `asyncio.get_running_loop()` 能够成功获取，说明已经有事件循环正在运行。此时唯一合法的处理是改用 `MCode` + `await`。

**本节引用来源**

- [sync.py:20-51](file://packages/code-sdk-python/src/minimax_code/sync.py#L20-L51)

### 线程忙：`ThreadBusyError`

如果上层 `async for` 循环被提前中断，`_TurnIterator.__del__` 或 `aclose()` 会开始后台关闭。下一个 `Thread.run()` 会先等待该关闭任务完成；如果关闭尚未结束就立刻发起 Turn，仍然可能看到忙碌错误，但正常代码路径会让前一轮的资源彻底释放。

**本节引用来源**

- [thread.py:56-88](file://packages/code-sdk-python/src/minimax_code/thread.py#L56-L88)
- [thread.py:336-360](file://packages/code-sdk-python/src/minimax_code/thread.py#L336-L360)

## 示例逐行解读：examples/basic.py

```python
"""Run one Turn, a follow-up Turn, and resume the Session from its id."""
```

第一行是模块文档字符串，用于说明示例演示三类场景：首次 Turn、续接 Turn、以及按 `id` 恢复 Session。

```python
import asyncio
import sys
```

- `asyncio` 用于驱动事件循环；
- `sys.argv` 用于从命令行获取 prompt，否则使用默认提示。

```python
from minimax_code import MCode, ThreadOptions
```

导入公共 API：

- `MCode`：一次性配置 CLI、缓存 `ResolvedCli` 的管理器；
- `ThreadOptions`：工作目录、权限策略、模型、模式等线程级配置。

```python
async def main() -> None:
    client = MCode()
```

创建客户端。此时并没有启动任何 `mcode` 子进程，也没有访问磁盘上的 CLI；懒加载只会在首次 `_prepare_cli()` 中被真正触发。

```python
    thread = client.start_thread(ThreadOptions(cwd=".", permission="smart"))
```

创建一个新线程，并把当前目录解析为绝对路径。`permission="smart"` 表示使用智能权限策略，而不是交互式 `ask`——SDK 不支持交互式权限提示，这一点在 README 的 Limitations 中有明确说明。

```python
    turn = await thread.run(sys.argv[1] if len(sys.argv) > 1 else "Say hello in one sentence.")
```

执行 Turn。首次执行时 `thread.id` 仍为 `None`，SDK 会先启动 `mcode exec`，收到 CLI 发出的 `session.started` 事件后才得到 `sessionId`；`turn.final_response` 由 `ExecResult.output` 推导，字符串直接取出，其他 JSON 序列化成字符串。

```python
    print(turn.final_response)
    print("session:", thread.id, "usage:", turn.usage)
```

打印回答，并检查：

- `thread.id`：Session ID；
- `turn.usage`：Token 用量信息，可能是 `None`，也可能是 `Usage` TypedDict。

```python
    assert thread.id is not None
```

断言首次 Turn 已经产生了 `sessionId`。这是合理的测试写法：虽然 `id` 属性在首次事件到达前可能是 `None`，但正常 Turn 完成后一定已填充。

```python
    resumed = client.resume_thread(thread.id)
```

Resume 同一个 Session。由于没有显式传入 `ThreadOptions`，`cwd` 默认是当前工作目录；只要这次执行的工作目录与最初一致，就能继续之前的上下文。若当前目录不同，CLI 会报 Workspace 不一致。

```python
    print((await resumed.run("Repeat your previous answer in five words.")).final_response)
```

在 Resume 后的 Thread 上新增 Turn。第二次 `mcode exec` 仍会新建进程，但 `--session` 携带了先前取得的 `thread.id`，因此 CLI 可在同 workspace 中沿用记忆。

```python
if __name__ == "__main__":
    asyncio.run(main())
```

模块直跑时，用一个独立的主事件循环调度 `main()`。如果把这段代码放进 Jupyter、FastAPI、或已有的 `async def` 函数，应该去掉 `asyncio.run()`，改为 `await main()`。

```mermaid
sequenceDiagram
    participant Shell as "操作系统/终端"
    participant Main as "main()"
    participant Client as "MCode"
    participant Thread as "Thread"
    participant CLI as "mcode exec"

    Shell->>Main: "python examples/basic.py [prompt]"
    Main->>Client: "MCode()"
    Client->>Client: "保存 MCodeOptions，构造 ThreadHost"
    Main->>Client: "start_thread(ThreadOptions(cwd='.', permission='smart'))"
    Client->>Thread: "创建 Thread，cwd 固定为绝对路径"
    Main->>Thread: "await run(prompt)"
    Thread->>Client: "_prepare_cli()"
    Client->>CLI: "mcode --version"
    CLI-->>Client: "版本通过"
    Client-->>Thread: "ResolvedCli"
    Thread->>CLI: "mcode exec --output-format=stream-json"
    CLI-->>Thread: "session.started → sessionId"
    Thread-->>Main: "Turn(final_response, usage)"
    Main->>Client: "resume_thread(thread.id)"
    Client->>Thread: "创建带 session_id 的 Thread"
    Main->>Thread: "await run(new_prompt)"
    Thread->>CLI: "mcode exec --session <thread.id>"
    CLI-->>Main: "沿用之前工作区的上下文"
```

**图示来源**

- [basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)
- [client.py:26-52](file://packages/code-sdk-python/src/minimax_code/client.py#L26-L52)
- [thread.py:336-400](file://packages/code-sdk-python/src/minimax_code/thread.py#L336-L400)
- [_cli.py:190-205](file://packages/code-sdk-python/src/minimax_code/_cli.py#L190-L205)

**本节引用来源**

- [basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)
- [README.md:36-60](file://packages/code-sdk-python/README.md#L36-L60)
- [README.md:110-140](file://packages/code-sdk-python/README.md#L110-L140)

## 结论

`minimax_code` 的 Python SDK 以“一个 `MCode`、多个 `Thread`、每次 Turn 一个 `mcode exec` 子进程”为核心模型：

- `MCode.__init__` 只做轻量配置和 `ThreadHost` 初始化；`_prepare_cli()` 承担懒加载、进程级异步锁与“仅成功才缓存”的版本容错；
- `MINIMAX_DATA_DIR` 由 `MCodeOptions.data_dir` 注入子进程环境，并在写入前取绝对路径；
- `start_thread()` 首次 Turn 才创建 Session，`resume_thread()` 要求传入兼容的 `cwd` 且拒绝轻量模式；
- `ResolvedCli` 支持 `bin → MCODE_BIN → PATH` 三级解析、npm/pnpm `.cmd` shim 跟随，以及 installer 版本化指针的前置重复读取；
- `check_cli_version()` 对 `--version` 的非零退出码、解析失败和低于 `(0, 6, 3)` 的统一抛出 `MCodeVersionError`；
- `SyncMCode` 通过私有事件循环提供阻塞体验，但在已有事件循环中调用会被拒绝；
- 错误体系以 `MCodeError` 为基础，附带 `exit_code`、`stderr`、`session_id`、`result`、`items`，便于跨进程 pickling 和线上问题定位。

生产部署时建议优先使用 `MCode` + `await`；仅在纯同步脚本中使用 `SyncMCode()`，并通过 `with` 语句保证事件循环与 async generator 可靠关闭；长期对话务必持久化 `thread.id`，并使用 `resume_thread()` 配合相同 `cwd` 恢复 Session。