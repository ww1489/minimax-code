# ACP、SDK 与多语言客户端契约

<cite>
**本文引用的文件**   
- [packages/code-acp/acp.js](file://packages/code-acp/acp.js)
- [packages/code-acp/README.md](file://packages/code-acp/README.md)
- [packages/code-acp/package.json](file://packages/code-acp/package.json)
- [packages/code-sdk/src/index.ts](file://packages/code-sdk/src/index.ts)
- [packages/code-sdk/src/mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [packages/code-sdk/src/thread.ts](file://packages/code-sdk/src/thread.ts)
- [packages/code-sdk/src/protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [packages/code-sdk/src/errors.ts](file://packages/code-sdk/src/errors.ts)
- [packages/code-sdk/src/types.ts](file://packages/code-sdk/src/types.ts)
- [packages/code-sdk/package.json](file://packages/code-sdk/package.json)
- [packages/code-sdk-python/src/minimax_code/__init__.py](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [packages/code-sdk-python/src/minimax_code/client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [packages/code-sdk-python/src/minimax_code/sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [packages/code-sdk-python/src/minimax_code/thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [packages/code-sdk-python/src/minimax_code/types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [packages/code-sdk-python/src/minimax_code/_protocol.py](file://packages/code-sdk-python/src/minimax_code/_protocol.py)
- [packages/code-sdk-python/src/minimax_code/errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [packages/code-sdk-python/pyproject.toml](file://packages/code-sdk-python/pyproject.toml)
- [packages/code-sdk-python/examples/basic.py](file://packages/code-sdk-python/examples/basic.py)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [ACP 宿主桥接入口](#acp-宿主桥接入口)
4. [架构总览](#架构总览)
5. [SDK 组件分析](#sdk-组件分析)
6. [TypeScript SDK 与 Python SDK 对照](#typescript-sdk-与-python-sdk-对照)
7. [协议版本与向前兼容性](#协议版本与向前兼容性)
8. [依赖关系分析](#依赖关系分析)
9. [性能考虑](#性能考虑)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 引言

MiniMax Code 的开发者集成分为三个层次：

- **ACP 层**由 `@minimax-ai/code-acp` 提供，是面向编辑器或其他 Agent 客户端的零依赖进程启动器。它负责发现或安装 `mcode`，处理 JSON-RPC 初始化握手，并把后续会话流量透明桥接到真实 CLI。
- **TS SDK** `@minimax-ai/code-sdk` 为 Node.js 提供 `MCode`、`Thread`、事件流、异常类和 `schemaVersion=1` 的类型定义。
- **Python SDK** `minimax-code-sdk` 提供对应语义的 `MCode`、`SyncMCode`、`Thread`、`StreamedTurn`、错误类型和 `TypedDict`。

本文重点说明 ACP 连接契约、两端 SDK 的能力对照、Protocol 版本规则，以及实际集成中最容易出现的连接失败、事件乱序、结果截断和超时问题。

[无来源；本节只做整体概念介绍]

## 项目结构

| 层次 | 仓库位置 | 主要职责 |
|---|---|---|
| ACP 启动器 | `packages/code-acp/acp.js` | 解析参数、查找 `mcode`、缓存安装、回答 ACP `initialize`、转发请求并转发子进程 stdout |
| TypeScript SDK | `packages/code-sdk/src/{index,mcode,thread,protocol,errors,types}` | 解析 `mcode exec --output-format stream-json` 事件、执行 CLI、构建线程与 Turn |
| Python SDK | `packages/code-sdk-python/src/minimax_code/{__init__,client,sync,thread,types,_protocol,errors}` | 与 TS SDK 保持同一数据格式，同时暴露阻塞式包装 |

```mermaid
graph TB
    Editor["编辑器或 ACP 客户端"] --> CodeAcp["code-acp<br/>JSON-RPC 启动与缓存"]
    CodeAcp --> McodeExec["mcode exec<br/>stream-json 事件流"]
    TsSdk["TypeScript SDK<br/>MCode / Thread"] --> McodeExec
    PySdk["Python SDK<br/>MCode / SyncMCode / Thread"] --> McodeExec
    Protocol["stream-json 事件契约<br/>schemaVersion=1"] --- TsSdk
    Protocol --- PySdk
```

**图示来源** 
- [packages/code-acp/acp.js:650-981](file://packages/code-acp/acp.js#L650-L981)
- [packages/code-sdk/src/thread.ts:60-189](file://packages/code-sdk/src/thread.ts#L60-L189)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)

**章节来源**
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)
- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)
- [packages/code-sdk/package.json:1-68](file://packages/code-sdk/package.json#L1-L68)
- [packages/code-sdk-python/pyproject.toml:1-54](file://packages/code-sdk-python/pyproject.toml#L1-L54)

## ACP 宿主桥接入口

### 工作原理

`acp.js` 是一个 ESM 脚本，通过 `node:child_process`、`fs`、`path`、`os` 等内置模块完成以下工作：

1. 从包内 `package.json` 读取默认目标版本，并支持由 `MCODE_ACP_PACKAGE_NAME`、`MCODE_ACP_TARGET_VERSION`、`MCODE_ACP_EXACT_VERSION`、`MCODE_ACP_CACHE_DIR`、`MCODE_ACP_NODE_ABI` 覆盖。
2. 按固定顺序寻找可运行 `mcode`：
   - 隔离的 release 缓存中的 `ready.json` 条目；
   - 使用 `createRequire` 解析相邻依赖中的 `package.json`；
   - 官方安装器的 `.minimax-code/current` 指针；
   - `PATH` 及常见安装位置的 `mcode` 命令；
3. 如果找不到，则进入冷启动流程：获取锁、写入只包含被允许的代理 key 的 `.npmrc-isolated`、调用 `npm install` 到临时 staging 目录，成功后重命名为稳定缓存。
4. 若命令行仅接受 `acp` 子命令，则执行 ACP 桥接流程，否则直接把其余参数交给已解析的 `mcode`。

该设计的关键目标是：在编辑器侧不引入对 `@minimax-ai/code` 原生二进制或运行时包的强依赖；第一次运行时尽快让 ACP handshake 成功。

```mermaid
flowchart TD
    Start(["启动 code-acp"]) --> Existing{"是否找到兼容 mcode？"}
    Existing -->|是| Spawn["直接以 inherit stdio 启动 mcode"]
    Existing -->|否| Command{"参数是否为 acp？"}
    Command -->|不是| BootstrapDirect["锁定并安装后直接执行 mcode"]
    Command -->|是| ReadStdin["逐行读取 stdin JSON"]
    ReadStdin --> Initialize{"是否收到 initialize？"}
    Initialize -->|是| AnswerBootstrap["立即写出初始化的 agentCapabilities 与扩展方法"]
    Initialize -->|否| Buffer["缓冲该行并继续读入"]
    AnswerBootstrap --> BootstrapCache["异步安装或复用 mcode 缓存"]
    BootstrapCache --> Ready{"安装成功？"}
    Ready -->|否| ReportError["向尚未转发的 request 输出 -32603 错误"]
    Ready -->|是| SendInit["向子进程转发带 id 的 initialize"]
    SendInit --> Pipe["子进程响应 bootstrap init 后改为直通管道"]
    Pipe --> Bridge(["后续所有 ACP 消息透传"])
```

**图示来源** 
- [packages/code-acp/acp.js:650-981](file://packages/code-acp/acp.js#L650-L981)
- [packages/code-acp/acp.js:201-649](file://packages/code-acp/acp.js#L201-L649)

### 租户与会话关联字段

ACP 本身不强制业务“租户”字段，但 MiniMax Code 会话由如下标识贯穿：

| 字段 | 出现位置 | 作用 |
|---|---|---|
| `sessionId` | 每个 `exec.*` / `session.*` / `item.*` / `turn.*` 事件顶部 | 关联同一 `--session` 生命周期；TS SDK 首次事件后写入 `Thread.id` |
| `runId` | 每个事件顶部 | 单次 `mcode exec` 实例的唯一标识 |
| `turnId` | 每个事件顶部 | Turn 级标识，供上层区分连续 prompt |
| `sequence` | 每个事件顶部 | 可用于排序或诊断乱序，但不是可靠的全局有序保证 |
| `agentInfo.version` | ACP `initialize` result | 用于客户端显示或日志记录 |

对于需要跨 Host 追踪业务的“租户”，建议由客户端在提示词中携带用户 ID、Workspace 或 session 元信息，并在监听 `session.started` / `session.resumed` 时结合 `sessionId` 做索引。

### 消息帧格式

ACP 通信遵循 JSON-RPC 2.0 与 JSONL 约定：

- 每行一个 JSON 文本。
- 空行应被忽略。
- 请求与响应包含 `jsonrpc`、`id`、`method`（请求）、`result` 或 `error`。
- 子进程的 event stream 不包含 `jsonrpc` 信封，而是带 `schemaVersion`、`type`、`sessionId`、`runId`、`turnId` 等字段。

ACP 桥接层会：

- 在子进程启动前收集无法立即转发的 `initialize` 之外的 buffered lines；
- 记住所有已识别的 `requestId`，以便在 bootstrap 失败时回复 `-32603`；
- 当子进程未收到 `initialize` 时，将 child stdout 直连回 host；
- 当子进程返回 `id === __mcode_acp_bootstrap_init__` 的 initialize 响应后，再恢复剩余 buffer 并切换为全管道直通。

### 能力协商流程

ACP `initialize` 的 `agentCapabilities` 声明包括：

- `loadSession: true`
- `mcpCapabilities.http` 与 `mcpCapabilities.sse`
- `promptCapabilities.image: true`、`audio: false`、`embeddedContext: false`
- `sessionCapabilities.list`、`fork`、`resume`、`close`

扩展方法分两类：

| 类别 | 含义 |
|---|---|
| `BASE_EXTENSION_METHODS` | `session/activate`、`mcode/session/*`、队列与委派相关方法 |
| `GOAL_EXTENSION_METHODS` | `mcode/session/goal/*` 操作 |

当配置文件中未显式设置 `threadGoal: false` 时，`buildBootstrapInitializeResponse` 会把 goal 方法与 `mcode/session/goal_update` 通知插入到标准扩展列表中。客户端能力 `clientCapabilities.auth.terminal` 或 `_meta['terminal-auth']` 为真时，还会附带 `BOOTSTRAP_AUTH_METHODS`，供终端登录或 API key 认证。

### 错误恢复策略

ACP 在三种边界上做了恢复：

1. **bootstrap 期间失败**：关闭 stdin listener、清理 pending requestIds、输出结构化 error 响应、打印诊断日志并以退出码 1 结束。
2. **并发 npm 安装**：使用 `acquireBootstrapLock`，基于目录创建、PID 校验和 owner.mtime 判断过期，避免两个 Host 同时拉取同一 ABI 包。
3. **子进程生命周期**：捕获 `SIGINT`、`SIGTERM`、`SIGHUP`，把信号传给 `mcode`，等待 stdout drain，最多等待约 250 ms，然后安全退出。

编辑器最小可用连接示例可以遵循以下步骤：

```mermaid
sequenceDiagram
    participant Host as "编辑器 ACP 宿主"
    participant Acpi as "code-acp"
    participant Child as "mcode"
    Host->>Acpi: spawn 子进程并发送 initialize
    Acpi->>Host: 立刻返回 bootstrap initialize response
    Host-->>Acpi: 继续发送后续 JSON-RPC 请求
    Acpi->>Child: 下载完成后发送 bootstrap initialize
    Child-->>Acpi: 返回带有相同 bootstrap id 的 initialize
    Acpi->>Host: flush 剩余输出并开始直通管道
    Host->>Child: 发送 session/activate 或 mcode/session/activate
    Child-->>Host: item.*、turn.completed、exec.completed
```

**图示来源** 
- [packages/code-acp/acp.js:650-981](file://packages/code-acp/acp.js#L650-L981)

**章节来源**
- [packages/code-acp/acp.js:1-160](file://packages/code-acp/acp.js#L1-L160)
- [packages/code-acp/acp.js:201-520](file://packages/code-acp/acp.js#L201-L520)
- [packages/code-acp/acp.js:521-649](file://packages/code-acp/acp.js#L521-L649)
- [packages/code-acp/acp.js:650-981](file://packages/code-acp/acp.js#L650-L981)
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)

## 架构总览

```mermaid
graph TB
    subgraph "编辑器与客户端"
        Acphost["ACP Host"]
        TsApp["TypeScript 应用"]
        PyApp["Python 应用"]
    end

    subgraph "进程边界"
        AcpiProc["code-acp 进程"]
        McodeProcess["mcode 进程"]
    end

    subgraph "协议层"
        Jsonrpc["ACP JSON-RPC 2.0"]
        StreamJson["mcode exec stream-json"]
    end

    TsApp -->|"spawn mcode exec"| StreamJson
    PyApp -->|"spawn mcode exec"| StreamJson
    Acphost -->|"stdio JSON-RPC"| Jsonrpc
    Jsonrpc -->|"内部转发"| StreamJson
    StreamJson -->|"schemaVersion = 1 事件"| TsApp
    StreamJson -->|"schemaVersion = 1 事件"| PyApp
```

**图示来源** 
- [packages/code-acp/acp.js:650-981](file://packages/code-acp/acp.js#L650-L981)
- [packages/code-sdk/src/thread.ts:60-189](file://packages/code-sdk/src/thread.ts#L60-L189)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)

## SDK 组件分析

### TypeScript SDK 顶层对象

`packages/code-sdk/src/index.ts` 只重新导出四类内容：

1. `MCode`
2. `Thread`
3. 错误与退出码常量
4. `types.ts` 中的所有公开类型

`MCode` 的核心语义是“一次客户端只解析和检查 CLI 版本一次”。构造函数创建 `ThreadHost`，传入配置文件路径、子进程环境变量生成器和 `prepareCli`。`startThread` 创建新会话，`resumeThread` 接收非空 `sessionId`。

`Thread.run` 会：

- 检查 `busy` 状态；
- 生成临时提示词文件；
- 构造 `mcode exec` 参数；
- 启动进程并通过异步事件循环消费直到收到 `exec.completed`；
- 把非成功状态映射为 `MCodeRunError`；
- 最终返回只包含 `status === 'succeeded'` 的 `Turn`。

`Thread.runStreamed` 返回一个 `StreamedTurn`，其 events 是真正的原始事件流；只有进程错误或协议错误才会 reject。

```mermaid
classDiagram
    class MCode {
        -cli Promise~ResolvedCli~
        -host ThreadHost
        +constructor(options)
        +startThread(options) Thread
        +resumeThread(id, options) Thread
        -childEnv() Record
        -prepareCli() Promise
    }

    class Thread {
        -sessionId string
        -busy boolean
        +id string
        +run(input, options) Turn
        +runStreamed(input, options) StreamedTurn
        -start(input, options) StartedTurn
    }

    class ExecResult {
        +number schemaVersion
        +string type
        +string runId
        +string sessionId
        +string turnId
        +string status
        +number durationMs
    }

    MCode --> Thread : "创建"
    Thread --> ExecResult : "通过事件收敛得到"
```

**图示来源** 
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)

**章节来源**
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)

### Python SDK 顶层对象

Python 包入口 `__init__.py` 导出的顶层符号与 TS SDK 保持语义一致：

| Python 符号 | TypeScript 对应 | 用途 |
|---|---|---|
| `MCode` | `MCode` | 异步版，维护已解析的 CLI |
| `SyncMCode` | 无同步等价物 | 拥有独立事件循环，供同步代码使用 |
| `Thread` | `Thread` | 管理 `--session` 生命周期与单 Turn |
| `SyncThread` | 无 | `Thread.run` 与 `run_streamed` 的阻塞包装 |
| `MCodeOptions` | `MCodeOptions` | `bin`、`data_dir`、`env`、`config_path` |
| `ThreadOptions` | `ThreadOptions` | `cwd`、`model`、`effort`、`permission`、`mode`、`prompt_mode` 等 |
| `RunOptions` | `RunOptions` | `files`、`timeout_ms`、`max_steps` |
| `StreamedTurn` | `StreamedTurn` | 事件迭代器、取消与释放资源 |

`SyncMCode` 明确不能在已有事件循环中使用；若在 `async def`、Jupyter 或已有循环中调用，会主动抛出 `RuntimeError` 并关闭待执行协程，避免留下未 await 的任务。

**章节来源**
- [packages/code-sdk-python/src/minimax_code/__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)
- [packages/code-sdk-python/src/minimax_code/client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [packages/code-sdk-python/src/minimax_code/sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [packages/code-sdk-python/src/minimax_code/types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)

## TypeScript SDK 与 Python SDK 对照

### 顶层对象与命名风格

| 维度 | TypeScript | Python |
|---|---|---|
| 主入口 | `MCode` | `MCode` |
| 阻塞入口 | 无 | `SyncMCode` |
| 会话抽象 | `Thread` | `Thread` |
| 阻塞会话 | 无 | `SyncThread` |
| 流式 Turn | `StreamedTurn` | `StreamedTurn` |
| 选项 | `MCodeOptions`、`ThreadOptions`、`RunOptions` | 同名 dataclass 或 TypedDict |
| 事件类型 | union 类型 | `TypedDict`，未知字段允许通过 |
| 失败结果 | 抛 `MCodeRunError` 或 `MCodeAbortError` | 抛 `MCodeRunError` 或 `MCodeAbortError` |

TS SDK 与 Python SDK 都只保存 `sessionId`，每次 Turn 都启动新的 `mcode exec` 进程，并用 `--session` 延续会话。这是理解两端行为差异的重要前提：`Thread.id` 不一定在构造后立即可用，而是在第一个事件中填充。

### args 与 items

TS SDK 的 `args.ts` 与 `items.ts` 分别负责：

- `buildExecArgs`：把 `thread`、`sessionId`、`run` 和系统提示词路径合并成 CLI 参数；
- `ItemAccumulator`：按 `item.id` 合并 `started`、`updated`、`completed`，产出 `ThreadItem[]`。

Python SDK 的对应实现位于 `._args.build_exec_args` 与 `._items.ItemAccumulator`，对外接口仍由 `thread.py` 暴露给 `Thread.run()` 与 `run_streamed()`。两者对用户的契约都是“无需手动拼接 item；成功 Turn 的结果中给出合并后的 item 列表”。

### 错误类对照

| 错误 | TypeScript | Python | 触发条件 |
|---|---|---|---|
| 基础错误 | `MCodeError` | `MCodeError` | 所有 SDK 异常的基类 |
| 调用拒绝 | `MCodeInvocationError` | `MCodeInvocationError` | 无效参数或 CLI 退出码 2 |
| 运行失败 | `MCodeRunError` | `MCodeRunError` | `failed`、`timeout`、`limit_exceeded` 或未收到的终止结果 |
| 中断取消 | `MCodeAbortError` | `MCodeAbortError` | `AbortSignal`、退出码 130 或显式取消 |
| 协议损坏 | `MCodeProtocolError` | `MCodeProtocolError` | JSON 非法、缺少关键字段、结果 schemaVersion 不匹配 |
| 找不到 CLI | `MCodeNotFoundError` | `MCodeNotFoundError` | 无法定位 `mcode` |
| 版本不兼容 | `MCodeVersionError` | `MCodeVersionError` | 最低版本不足或 `schemaVersion` 不被支持 |
| 线程占用 | `ThreadBusyError` | `ThreadBusyError` | 上一个 Turn 还没结束 |

两端都把 stderr 尾部限制在 64 KiB，作为诊断信息而不是完整的执行历史。

### 同步与异步用法区别

| 场景 | TypeScript | Python |
|---|---|---|
| 无事件循环时的简单调用 | 使用 `await` 即可 | 使用 `SyncMCode` 或 `sync.thread.run()` |
| Jupyter 或 async function | 正常 `await` | 必须使用 `MCode` 与 `await` |
| 提前中断 | `AbortSignal` 传给 `run(options)` | `StreamedTurn.cancel()` 或由迭代器提前 break |
| 清理 | 离开函数或使用 `break` 停止迭代 | `StreamedTurn.aclose()` 或析构背景任务 |
| 默认行为 | `thread.run` 只在 `exec.completed` 且成功时 resolve | 同上，失败走异常分支 |

Python 的 `SyncMCode` 内部持有独立 `asyncio.new_event_loop()`。退出上下文管理器时会先等待 50 ms 让子进程传输关闭，再关闭异步生成器，最后关闭事件循环。

```mermaid
flowchart TD
    Start(["开始一次 Turn"]) --> Busy{"Thread 是否空闲？"}
    Busy -->|否| BusyError["抛出 ThreadBusyError"]
    Busy -->|是| Validate["验证输入与 RunOptions"]
    Validate --> Prepare["准备 mcode exec 参数与环境"]
    Prepare --> Spawn["启动子进程"]
    Spawn --> Stream["消费 ThreadEvent"]
    Stream --> Completed{"是否收到 exec.completed？"}
    Completed -->|否| NoResult["根据 exit code 抛出协议或运行错误"]
    Completed -->|是| Success{"result.status 是否 succeeded？"}
    Success -->|否| RunError["抛出 MCodeRunError"]
    Success -->|是| Return(["返回 Turn 或 item 流"])
```

**图示来源** 
- [packages/code-sdk/src/thread.ts:60-189](file://packages/code-sdk/src/thread.ts#L60-L189)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)

**章节来源**
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [packages/code-sdk-python/src/minimax_code/errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [packages/code-sdk-python/src/minimax_code/sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [packages/code-sdk-python/examples/basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)

## 协议版本与向前兼容性

### schemaVersion 的作用

`schemaVersion=1` 是 TS SDK 与 Python SDK 共同遵守的契约标识：

- TS 侧定义 `SUPPORTED_SCHEMA_VERSION = 1`；
- Python 侧同样定义 `SUPPORTED_SCHEMA_VERSION = 1`；
- `parseEventLine` 在解析首行后立即校验 `value.schemaVersion`；
- `ExecResult` 的 `schemaVersion` 也必须为 `1`。

这使 SDK 可以在收到旧版本或未来扩展事件时，用统一的 `MCodeVersionError` 或 `MCodeProtocolError` 表达“这不是当前客户端能完全信任的结构”，而不会静默忽略重要字段。

### 数值枚举不可变原则

项目已经使用多个数值语义体现不可变契约：

| 值 | 含义 | 风险点 |
|---|---|---|
| ACP protocolVersion `1` | ACP 协议版本 | 新增编号会破坏客户端能力假设 |
| `MINIMAX_CODE_EXEC_EXIT_CODES` | `success=0`、`invocation=2`、`config=3`、`runtime=4`、`timeout=6`、`limit=7`、`internal=70`、`cancelled=130`、`brokenPipe/broken_pipe=141` | 修改数值会改变错误分类 |
| `NEXT_STEP_CARD schema_version=1` | ACP next step card 的固定版本号 | 新增字段要向后兼容，不应删除已有键名 |
| `runtime.event v1` | 服务端事件 schema 名称 | 新版本需保留旧路径或提供迁移逻辑 |
| `mcode exec stream-json schemaVersion=1` | 客户端事件与 `ExecResult` 的版本 | 客户端必须显式拒绝未知版本 |

### clientCapabilities 与扩展协商

ACP `initialize` 返回的 `agentCapabilities` 与 `_meta.minimax-code/extensions` 一起构成扩展契约：

- `methods` 是可调用的会话扩展；
- `notifications` 是服务端主动推送的事件；
- 客户端可通过 `clientCapabilities.auth.terminal` 控制是否下发 `authMethods`；
- `goalEnabled` 由 `readThreadGoalEnabledFromConfig` 决定，从而影响 goal 方法和 goal 通知。

### 客户端升级与旧服务端回滚的注意事项

| 变更方向 | 推荐做法 |
|---|---|
| 升级客户端 | 在事件 switch 上使用 `default` 分支放行新增 event type；不要按 `type` 强依赖完整集合 |
| 新增字段 | 在 `ExecResult`、`ExecItem`、`ThreadEvent` 中优先设为可选；TS SDK 使用 union 与 type predicate，Python 使用 `NotRequired` |
| 回滚服务端 | 客户端应在 `schemaVersion` 检查失败后重试或降级，而不是认为 `mcode` 一定崩溃 |
| 修改退出码 | 禁止重排现有数值；若语义变化，应添加新退出码并在 `errorForResult` / `error_for_exit` 中新增映射 |
| 协议扩展 | ACP `agentCapabilities` 增加可选能力而非要求；客户端使用 `if supportsX` 形式探测 |

### ProtocolErrorCode 与事件错误

ACP 桥接层在 bootstrap 失败时对无法转发的 request 输出 JSON-RPC 错误码 `-32603`。`MCodeProtocolError` 表示的是 SDK 侧的“协议层错误”，并不等同于某个特定 JSON-RPC 数值错误码；真正由运行时产生的运行时错误会随 `turn.failed`、`exec.completed.error` 一起传递。

```mermaid
flowchart TD
    Line["解析一条 stdout 文本行"] --> Parse["尝试 JSON.parse"]
    Parse --> Ok{"解析成功？"}
    Ok -->|否| ProtocolErr["抛出 MCodeProtocolError"]
    Ok --> IsObj{"是否为对象？"}
    IsObj -->|否| ProtocolErr
    IsObj --> CheckSchema{"schemaVersion == 1？"}
    CheckSchema -->|否| VersionErr["抛出 MCodeVersionError"]
    CheckSchema --> HasKeys{"存在 type 与 sessionId？"}
    HasKeys -->|否| ProtocolErr
    HasKeys --> Kind{"event 类型是什么？"}
    Kind --> ItemKind{"以 item. 开头？"}
    ItemKind --> ValidateItem["校验 item.id 与 item.type"]
    ItemKind --> ExecKind{"exec.completed？"}
    ExecKind --> ValidateResult["校验 result.schemaVersion 与关键字段"]
    ValidateItem --> Return(["返回 ThreadEvent 对象"])
    ValidateResult --> Return
```

**图示来源** 
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk-python/src/minimax_code/_protocol.py:1-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L1-L56)

**章节来源**
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk-python/src/minimax_code/_protocol.py:1-56](file://packages/code-sdk-python/src/minimax_code/_protocol.py#L1-L56)
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [packages/code-sdk-python/src/minimax_code/errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [packages/code-acp/acp.js:589-649](file://packages/code-acp/acp.js#L589-L649)

## 依赖关系分析

TS SDK 没有运行时 npm 依赖，CLI 通过 peerDependency 声明。Python SDK 仅在构建期与类型检查阶段需要额外依赖，运行期仅依赖 `typing_extensions`。

```mermaid
graph LR
    TsIndex["TS index.ts"] --> TsMcode["ts mcode.ts"]
    TsMcode --> TsThread["ts thread.ts"]
    TsMcode --> TsErrors["ts errors.ts"]
    TsMcode --> TsArgs["ts args.ts"]
    TsMcode --> TsTypes["ts types.ts"]
    TsThread --> TsItems["ts items.ts"]
    TsThread --> TsExec["ts exec-process.ts"]
    TsThread --> TsProtocol["ts protocol.ts"]

    PyInit["Python __init__.py"] --> PyClient["Py client.py"]
    PyInit --> PySync["Py sync.py"]
    PyInit --> PyThread["Py thread.py"]
    PyInit --> PyTypes["Py types.py"]
    PyThread --> PyArgs["Py _args.py"]
    PyThread --> PyItems["Py _items.py"]
    PyThread --> PyProto["Py _protocol.py"]
    PyThread --> PyErrors["Py errors.py"]
```

**图示来源** 
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [packages/code-sdk-python/src/minimax_code/__init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)

**章节来源**
- [packages/code-sdk/package.json:1-68](file://packages/code-sdk/package.json#L1-L68)
- [packages/code-sdk-python/pyproject.toml:1-54](file://packages/code-sdk-python/pyproject.toml#L1-L54)

## 性能考虑

- **TS `Thread.busy` 是同步布尔标志**，不允许并发 Turn。如果需要并行会话，请创建多个 `Thread`，而不是复用同一个 `Thread`。
- **TS 的 `this.cli` Promise 会被缓存**；如果 `prepareCli` 失败，它会重置为 `undefined`，从而允许用户安装或升级 CLI 后重试，不会因一次错误永久禁用后续调用。
- **Python `Thread` 的 `StreamedTurn` 使用背景关闭任务**，避免 `async for` 中途 `break` 导致 CLI 僵尸进程。
- **Python 关闭预算较大**，因为 `CLI_SHUTDOWN_BUDGET_S` 是 60 秒，目的是给 CLI 留出持久化 Turn 结果的时间；这对交互式短 prompt 有延迟影响，但对长任务更友好。
- **ACP 的 stdout drain 最多等待 250 ms**，之后强制退出，防止孙进程继承 stdout 描述符使 Host 长时间挂起。
- **ACP npm 安装包时只保留允许的代理 key**，既提高安全性，也能减少多余网络环境注入带来的不确定性。

[无来源；本节汇总前述源码中的行为特征]

## 故障排查指南

### 连接失败

常见问题与定位方式：

| 现象 | 可能原因 | 处理建议 |
|---|---|---|
| `MCodeNotFoundError` | 未找到 `mcode`，也未指定 `bin` | TypeScript 端建议使用包安装布局或 `bin`；Python 端可使用 `MCodeOptions(bin=...)` |
| ACP `initialize` 一直等待 | 冷启动 npm 下载慢或镜像不可达 | 设置 `MCODE_ACP_NPM_REGISTRY`，并使用 `MCODE_ACP_CACHE_DIR` 查看缓存 |
| 启动后立即退出 | bootstrap 失败，buffered requests 收到 `-32603` | 查看 console 中 `code-acp:` 开头的错误，以及 `stderr` 中 npm 输出 |
| ACP 扩展方法缺失 | `threadGoal` 被显式设置为 `false` | 检查 `$MINIMAX_DATA_DIR/config.yaml` |

### event 乱序

ACP 和 `mcode exec` 事件都不提供全局单调递增保证。`ThreadEvent.sequence` 在同一进程流中通常是稳定的，但跨 Host 重启、并发 Turn 或调试缓冲区刷新时不能当作唯一序号。

建议做法：

1. 始终用 `sessionId` 建立会话级索引。
2. 用 `runId` 区分不同 `mcode exec` 调用。
3. 对 `item.*` 使用 `item.id` 进行增量合并。
4. 不要在 UI 中以 `sequence` 作为绝对时间线；如确需排序，应以 `timestampMs` 为主、`sequence` 为辅，并允许客户端检测明显倒序并上报诊断信息。

### tool result 截断

`ExecResult.output` 的文档说明 Phase 1 不支持输出 schema，因此它是字符串或任意 payload。工具调用快照 `toolCall` 属于实验性字段，不进入 SDK 兼容性承诺。

排查要点：

- 如果业务需要完整 tool input/output，应在上层按 `sessionId` 与 `runId` 建立结果表。
- `MCodeError.stderr` 最多保留 64 KiB，超出部分不可见，应从 `MCodeProtocolError` 或 `MCodeRunError` 的诊断字段中进一步采集。
- Python 的 `MCodeError.__reduce__` 重写是为了序列化错误时保留属性；如果在分布式环境中反序列化，应确保错误类可导入。
- TypeScript 的 `MCodeNotFoundError.installHint` 与 Python 的 `MCodeInstallHint` 提供了安装提示，便于自动化脚本快速修复环境问题。

### 超时与心跳丢失

TS 与 Python 的超时模型有细微差别：

| 行为 | TypeScript | Python |
|---|---|---|
| 超时来源 | 可由 `RunOptions.timeoutMs` 控制 | 由 `_args.build_exec_args` 与 `ExecProcess` 共同驱动，并附加启动 slack |
| 无 `exec.completed` 的退出 | 根据退出码映射为 `MCodeProtocolError`、`MCodeInvocationError` 或 `MCodeRunError` | `error_for_exit` 会根据 `timed_out`、退出码和 stderr 生成更明确的分类 |
| 取消 | `AbortSignal` | `StreamedTurn.cancel()` 或提前 break |
| 心跳 | 没有 ACP ping/pong | 依赖操作系统级 SIGINT/SIGKILL 和 stdout drain |

排查顺序建议：

1. 先确认 `exec.completed` 是否到达；如果没有，优先判断是否为 timeout 或 broken pipe。
2. 如果是 timeout，检查 CLI 启动阶段是否比模型调用更耗时；必要时增大启动 slack 或拆分 prompt。
3. 如果是 heartbeat 丢失，不要盲目重试整个 Turn；应先根据 `sessionId` 恢复 Session，再决定是否重新提交 prompt。
4. Python 中如果超时后被 SIGKILL，`backstop_fired` 可作为区分“客户端主动超时”与“CLI 自然退出”的信号。

**章节来源**
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [packages/code-sdk-python/src/minimax_code/errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)
- [packages/code-sdk/src/types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)
- [packages/code-acp/acp.js:800-981](file://packages/code-acp/acp.js#L800-L981)

## 结论

ACP、TypeScript SDK 与 Python SDK 的共同契约围绕三件事：

- **ACP 启动握手**：由 `code-acp` 提供零依赖的 JSON-RPC 引导，解决 `initialize` 超时与 mcode 部署路径问题。
- **stream-json 事件契约**：`schemaVersion=1`、`sessionId`、`runId`、`turnId`、`item.id` 构成最小可靠关联链，任何新增字段都应保持向后兼容。
- **错误模型**：TS 与 Python 共享同名的错误类族，只是 Python 使用 dataclass 与 `TypedDict`，TS 使用 class 与联合类型。

编写集成代码时应遵循三条经验原则：

1. 使用 `sessionId` 和 `runId`，而不是靠事件顺序重建会话。
2. 在 unknown event type 处使用 default 分支，永远不在 `schemaVersion` 不一致时静吞错误。
3. 超时优先回退到 resume，而不是无限重试失败的 Turn；取消后也要正确关闭 `StreamedTurn` 或离开 TS 的事件迭代器。