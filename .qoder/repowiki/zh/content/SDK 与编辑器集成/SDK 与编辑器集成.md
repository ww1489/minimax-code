# SDK 与编辑器集成

<cite>
**本文引用的文件**
- [packages/code-sdk/src/index.ts](file://packages/code-sdk/src/index.ts)
- [packages/code-sdk/src/mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [packages/code-sdk/src/thread.ts](file://packages/code-sdk/src/thread.ts)
- [packages/code-sdk/src/types.ts](file://packages/code-sdk/src/types.ts)
- [packages/code-sdk/src/errors.ts](file://packages/code-sdk/src/errors.ts)
- [packages/code-sdk/src/args.ts](file://packages/code-sdk/src/args.ts)
- [packages/code-sdk/src/cli-resolver.ts](file://packages/code-sdk/src/cli-resolver.ts)
- [packages/code-sdk/src/project-bin.ts](file://packages/code-sdk/src/project-bin.ts)
- [packages/code-sdk/src/protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [packages/code-sdk/src/items.ts](file://packages/code-sdk/src/items.ts)
- [packages/code-sdk/src/exec-process.ts](file://packages/code-sdk/src/exec-process.ts)
- [packages/code-sdk/src/version.ts](file://packages/code-sdk/src/version.ts)
- [packages/code-sdk-python/src/minimax_code/client.py](file://packages/code-sdk-python/src/minimax_code/client.py)
- [packages/code-sdk-python/src/minimax_code/sync.py](file://packages/code-sdk-python/src/minimax_code/sync.py)
- [packages/code-sdk-python/src/minimax_code/thread.py](file://packages/code-sdk-python/src/minimax_code/thread.py)
- [packages/code-sdk-python/src/minimax_code/types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [packages/code-sdk-python/src/minimax_code/errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [packages/code-sdk-python/examples/basic.py](file://packages/code-sdk-python/examples/basic.py)
- [packages/code-sdk-python/examples/streaming.py](file://packages/code-sdk-python/examples/streaming.py)
- [packages/code-acp/acp.js](file://packages/code-acp/acp.js)
- [packages/code-acp/README.md](file://packages/code-acp/README.md)
- [packages/code-acp/package.json](file://packages/code-acp/package.json)
- [packages/mcode-tools-host/src/integration.ts](file://packages/mcode-tools-host/src/integration.ts)
- [packages/mcode-tools-host/src/lease-broker.ts](file://packages/mcode-tools-host/src/lease-broker.ts)
- [packages/mcode-tools-host/src/broker-endpoint.ts](file://packages/mcode-tools-host/src/broker-endpoint.ts)
- [packages/mcode-tools-host/src/index.ts](file://packages/mcode-tools-host/src/index.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详解](#组件详解)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时特性](#性能与超时特性)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 引言

本仓库的“SDK 与编辑器集成”围绕三条通信线展开：

| 层 | 语言 | 入口 | 职责 |
|---|---:|---|---|
| TypeScript SDK | TypeScript | `packages/code-sdk/src/index.ts` | 解析本地 `mcode` CLI，启动子进程并通过 JSONL 流驱动线程 |
| Python SDK | Python | `packages/code-sdk-python/src/minimax_code/__init__.py` 对应的包导出 | 封装异步 `MCode`、同步 `SyncMCode`，并提供可运行示例 |
| ACP 集成 | Node | `packages/code-acp/acp.js` | 零依赖宿主绑定，立即响应 ACP `initialize`，后续桥接真实 `mcode` |
| mcode-tools 租约服务 | Node | `packages/mcode-tools-host/src/lease-broker.ts` | 分配 OAuth 租约 broker 端点，维护访问令牌有效期 |

所有 SDK 都通过同一个内部契约 `exec.result`（`schemaVersion` 为 `1`）与 `mcode exec` 进程通信。理解这条事件线和错误分类，是正确集成流式响应、终止会话和区分超时的关键。

## 项目结构

```mermaid
graph TB
    TS["TypeScript SDK<br/>index.ts"] --> MCode["MCode<br/>mcode.ts"]
    TS --> Thread["Thread<br/>thread.ts"]
    Thread --> Args["buildExecArgs / validate<br/>args.ts"]
    Thread --> Items["ItemAccumulator<br/>items.ts"]
    Thread --> ExecProcess["ExecProcess<br/>exec-process.ts"]
    ExecProcess --> Protocol["parseEventLine<br/>protocol.ts"]
    ExecProcess --> Errors["错误类映射<br/>errors.ts"]
    ExecProcess --> Version["版本检查<br/>version.ts"]
    TS --> Resolver["resolveCli / buildSpawnCommand<br/>cli-resolver.ts"]
    Resolver --> ProjectBin["project-bin.ts"]

    PY["Python SDK"] --> PClient["MCode / SyncMCode<br/>client.py / sync.py"]
    PY --> PThread["Thread / StreamedTurn<br/>thread.py"]
    PThread --> PTypes["types.py"]
    PThread --> PErrors["errors.py"]

    ACP["ACP 入口 acp.js"] -->|"stdio 桥接"| Runtime["@minimax-ai/code<br/>mcode 或缓存版"]
    BROKER["租约 broker<br/>lease-broker.ts"] --> Endpoint["broker-endpoint.ts"]
    Integration["mcode-tools 集成<br/>integration.ts"] --> BROKER
```

**图表来源**
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [packages/code-sdk/src/exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [packages/code-sdk/src/cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L480)
- [packages/code-acp/acp.js:1-200](file://packages/code-acp/acp.js#L1-L200)
- [packages/mcode-tools-host/src/lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)

### TypeScript SDK 导出摘要

[packages/code-sdk/src/index.ts](file://packages/code-sdk/src/index.ts) 不引入运行时依赖，只暴露以下公共成员：

| 导出名 | 类型 | 用途 |
|---|---|---|
| `MCode` | 类 | 一次解析 CLI、一次版本检查，并创建线程 |
| `Thread` | 类 | 代表一个对话；每次 `run` 启动新进程，使用 `--session` 继续 |
| `MCodeError` | 类 | 所有 SDK 异常基类，包含 `exitCode`、`signal`、`stderr` |
| `MCodeRunError` | 类 | Turn 以失败、超时、额度限制或退出码映射状态结束 |
| `MCodeAbortError` | 类 | `AbortSignal` 或退出码 `130` 导致的取消；`name` 为 `AbortError` |
| `MCodeInvocationError` | 类 | 参数校验失败，或 `mcode` 返回退出码 `2` |
| `MCodeNotFoundError` | 类 | 找不到可用 `mcode`，默认附带安装提示 |
| `MCodeProtocolError` | 类 | JSONL 协议损坏、管道断开或事件缺少必需字段 |
| `MCodeVersionError` | 类 | CLI 版本低于最低要求，或事件 `schemaVersion` 不受支持 |
| `ThreadBusyError` | 类 | 同一 `Thread` 正在执行另一个 Turn |
| `MCODE_EXEC_EXIT_CODES` | 常量对象 | `success`、`invocation`、`config`、`runtime`、`timeout`、`limit`、`internal`、`cancelled`、`brokenPipe` |
| `MAX_TIMEOUT_MS` | 常量 | 受 Node 定时器安全整数限制约束的最大毫秒值 |
| `MIN_CLI_VERSION` | 常量 | SDK 要求的最低 CLI 版本 |
| 类型声明 | `export type *` | `types.ts` 中的全部类型 |

**本节来源**
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)

### Python SDK 包布局

| 文件 | 作用 |
|---|---|
| `client.py` | 异步 `MCode` 与底层 `ThreadHost` |
| `sync.py` | 面向没有事件循环的代码提供 `SyncMCode`、`SyncThread` |
| `thread.py` | `Thread`、`StreamedTurn`、`_Exec` 与 JSONL 读取循环 |
| `types.py` | TypedDict 数据模型，包括 `ExecResult`、`ThreadEvent`、`Turn` 与选项 |
| `errors.py` | Python 异常树及退出码到错误的映射函数 |

`basic.py` 演示一次性调用、输出 `final_response` 并使用 `thread.id` 恢复会话；`streaming.py` 演示逐个打印消息增量与工具调用完成事件。二者均通过 `asyncio.run(main())` 启动，适合在普通脚本中验证集成。

**本节来源**
- [packages/code-sdk-python/src/minimax_code/client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [packages/code-sdk-python/src/minimax_code/sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-200](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L200)
- [packages/code-sdk-python/src/minimax_code/types.py:1-192](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L192)
- [packages/code-sdk-python/examples/basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)
- [packages/code-sdk-python/examples/streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py#L1-L24)

## 核心组件

### TypeScript `MCode` 类

`MCode` 的职责可以概括为“选择 CLI → 版本检查 → 建立共享主机”。

| 成员 | 签名与语义 |
|---|---|
| 构造函数 | `constructor(options?: MCodeOptions)`；若传入 `bin`，后续跳过自动解析；`dataDir` 写入 `MINIMAX_DATA_DIR`；`env` 替代子进程环境变量 |
| `startThread(options?)` | 返回新的 `Thread`；第一次 `Turn` 会真正创建 `Session` |
| `resumeThread(id, options?)` | 对空字符串或非字符串直接抛出 `MCodeInvocationError`；已恢复线程不得再次设置轻量上下文模式 |

`prepareCli()` 把 CLI 解析推迟到首次使用；失败后会清空缓存的 Promise，因此用户安装或升级 CLI 后再次调用仍可成功。

`MCodeOptions` 的关键配置项：

| 属性 | 说明 |
|---|---|
| `bin` | 可直接执行的 `mcode` 或 JS 入口；完全跳过路径查找 |
| `resolveFromCwd` | 是否在 `process.cwd()` 向上搜索 `@minimax-ai/code` 与 `node_modules/.bin/mcode`；不受信工作目录应关闭 |
| `dataDir` | 写入 `MINIMAX_DATA_DIR`，控制 Session 与配置目录 |
| `env` | 完整替换子进程环境，而非合并 |
| `configPath` | 传递给 CLI 的 `--config` 文件路径 |

**本节来源**
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [packages/code-sdk/src/types.ts:200-232](file://packages/code-sdk/src/types.ts#L200-L232)

### TypeScript `Thread` 类

`Thread` 只持有当前 `sessionId`；每个 Turn 都是独立进程。

| 方法 | 返回值 | 行为 |
|---|---|---|
| `id` | `string \| null` | 首个事件出现后立即可见，即使该 Turn 失败 |
| `run(input, options?)` | `Promise<Turn>` | 等待 `exec.completed`，然后统一返回成功结果或抛出 `MCodeError` 子类 |
| `runStreamed(input, options?)` | `Promise<StreamedTurn>` | 事件正常迭代，`turn.failed` 只是事件；提前终止循环会等待 Turn 释放资源 |
| 私有 `start(...)` | `StartedTurn` | 串行锁、临时系统提示文件、参数构建与 `ExecProcess` 构造 |
| 私有 `stream(started)` | `AsyncGenerator<ThreadEvent>` | 产出事件并在 finally 中释放进程 |

`options.input` 不是字符串时抛出 `TypeError`，其他非法参数走 `validateRunOptions`。若 `timeoutMs` 未提供，`runStreamed` 仍受内部退避定时器约束，直到 `exec.completed` 或子进程退出。

### Python `MCode` 与 `SyncMCode`

| 类 | 构造函数 | 重要方法 |
|---|---|---|
| `MCode(options?)` | `MCodeOptions` 或 `None` | `start_thread`、`resume_thread`、内部 `_prepare_cli` |
| `SyncMCode(options?)` | 创建私有事件循环 | `start_thread`、`resume_thread`、`close`，支持 `with` |
| `SyncThread(loop, thread)` | 包装已有 `Thread` | `id`、`run`、`run_streamed` |

同步包装器不会重新开启已运行的事件循环；若在 `async def` 或 Jupyter 中调用，会先尝试关闭协程并抛出 `RuntimeError`。这是 Python 版最容易遇到的集成陷阱。

**本节来源**
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [packages/code-sdk-python/src/minimax_code/client.py:1-76](file://packages/code-sdk-python/src/minimax_code/client.py#L1-L76)
- [packages/code-sdk-python/src/minimax_code/sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)

### Python `Thread` 与 `StreamedTurn`

Python 实现的 Turn 生命周期分为三层：

| 层级 | 责任 |
|---|---|
| `Thread._start` | 复用 `prepare_cli`，写入临时提示文件，构建 `build_exec_args`，创建子进程 |
| `_Exec` | 监控 stderr、watch exit、`read_line`、SIGTERM/SIGKILL、`exec.completed` 后的 drain |
| `Thread._events` | 发送 `{prompt}`，逐行解析事件，收集 items，处理超时 backstop 与 `error_for_exit` |
| `StreamedTurn` | 管理 `cancel`、`aclose`、背景回收任务以及 async context manager |

`run_streamed` 返回的对象本身是一个 async iterator；无论正常结束、`break`、异常还是 task cancellation，最终都会调用终结逻辑并释放 Thread。

**本节来源**
- [packages/code-sdk-python/src/minimax_code/thread.py:200-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L200-L480)

### 错误体系与超时语义

两类 SDK 共享同一组退出码和错误语义。TypeScript 侧通过 `errorForResult` 和 `errorForExit` 把 `ExecResult.status` 或进程退出码转换为具体异常；Python 侧由 `errors.py` 中的同名映射实现对应行为。

| 退出码 | TypeScript 名称 | Python 名称 | 典型错误 | 语义 |
|---|---|---|---|---|
| `0` | `success` | `success` | `MCodeProtocolError` | 进程退出但未发出 `exec.completed` |
| `2` | `invocation` | `invocation` | `MCodeInvocationError` | 参数或调用被拒绝 |
| `3` | `config` | `config` | `MCodeRunError`，类别 `config` | 运行时配置无法加载 |
| `4` | `runtime` | `runtime` | `MCodeRunError`，类别 `runtime` | 子任务或后端失败 |
| `6` | `timeout` | `timeout` | `MCodeRunError`，状态 `timeout` | 超出 `maxSteps`、后端超时或 SDK backstop 强制停止 |
| `7` | `limit` | `limit` | `MCodeRunError`，状态 `limit_exceeded` | 用量限额 |
| `70` | `internal` | `internal` | `MCodeRunError`，类别 `internal` | 服务端或中间层错误 |
| `130` | `cancelled` | `cancelled` | `MCodeAbortError` | 显式取消 |
| `141` | `brokenPipe` | `broken_pipe` | `MCodeProtocolError` | CLI 报告输出管道中断 |

当 `result.status` 是 `cancelled` 时，两条链路的 API 都把调用方抛出的错误标记为取消；而 `status` 为 `succeeded` 但实际是外部非预期结果的情况，也会归类为 `failed` 的 `MCodeRunError`。

**本节来源**
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [packages/code-sdk-python/src/minimax_code/errors.py:1-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L167)

## 架构总览

```mermaid
sequenceDiagram
    participant Host as "宿主代码"
    participant Client as "MCode / MCode 客户端"
    participant Thread as "Thread / ThreadHost"
    participant CLI as "mcode 子进程"
    participant Stream as "JSONL stdout"

    Host->>Client: "start_thread(ThreadOptions)"
    Client->>Thread: "new Thread(host, options, sessionId)"
    Host->>Thread: "run(input, RunOptions)"
    Thread->>Thread: "validateRunOptions 与 buildExecArgs"
    Thread->>Thread: "prepareCli / checkCliVersion"
    Thread->>CLI: "spawn 命令并注入 prompt"
    CLI-->>Stream: "exec.started、item.started、item.updated..."
    Stream-->>Thread: "解析事件并累积 ThreadItem"
    Thread->>Thread: "await stream to exec.completed"
    alt "成功"
        Thread-->>Host: "Turn(finalResponse + items)"
    else "失败或退出"
        Thread->>Thread: "errorForResult / errorForExit"
        Thread-->>Host: "MCodeRunError / MCodeAbortError / ..."
    end
```

**图表来源**
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [packages/code-sdk/src/exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk/src/args.ts:1-99](file://packages/code-sdk/src/args.ts#L1-L99)
- [packages/code-sdk-python/src/minimax_code/thread.py:200-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L200-L480)

## 组件详解

### TypeScript SDK：方法签名与返回值

#### MCode

| 方法 | 参数 | 返回值 | 异步 | 常见错误 |
|---|---|---|---|---|
| `new MCode(options?)` | `MCodeOptions` | `this` | 否 | 无同步校验，`dataDir` 仅解析路径 |
| `startThread(options?)` | `ThreadOptions` | `Thread` | 否 | `ThreadOptions.permission`、`mode`、`promptMode` 不合法时抛出 `MCodeInvocationError` |
| `resumeThread(id, options?)` | `string id`、`ThreadOptions` | `Thread` | 否 | `id` 为空时抛出 `MCodeInvocationError` |

内部 `childEnv` 只在 `dataDir` 存在时才改写 `MINIMAX_DATA_DIR`；同时会保留调用方的 `options.env` 或 `process.env`。

#### Thread

| 方法 | 参数 | 返回值 | 异步 | 行为说明 |
|---|---|---|---|---|
| `run` | `input: string`、`options?: RunOptions` | `Promise<Turn>` | 是 | 串行消费 `runStreamed` 的事件，直到 `exec.completed` |
| `runStreamed` | `input: string`、`options?: RunOptions` | `Promise<StreamedTurn>` | 是 | 返回事件迭代器；提前退出会在 finally 中释放 Thread |
| `id` | — | `string \| null` | 否 | 首次事件携带 `sessionId` 后即更新 |

#### 关键类型

| 类型 | 含义 |
|---|---|
| `ExecResultStatus` | `succeeded`、`failed`、`timeout`、`cancelled`、`limit_exceeded` |
| `ExecErrorCategory` | `config`、`runtime`、`internal` |
| `UsageSource` | `completed_responses`、`analytics_fallback`、`unavailable` |
| `ExecItemType` | `agent_message`、`reasoning`、`tool_call` |
| `ThreadEvent` | 一条原始 JSONL 事件 |
| `ThreadItem` | 按 `id` 归并后的标准化 item |
| `Turn` | `run` 成功后返回的稳定结果 |

**本节来源**
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [packages/code-sdk/src/types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)

### TypeScript CLI 解析顺序

`resolveCli` 决定“哪个 `mcode` 可以被启动”：

```mermaid
flowchart TD
    Start(["调用 resolveCli"]) --> Option{"是否提供 bin?"}
    Option -->|绝对或相对路径| Exists{"路径存在?"}
    Exists -->|否| NotFound["抛出 MCodeNotFoundError"]
    Exists -->|是| FromOption["fromExecutable(option)"]
    Option -->|否| Package["@minimax-ai/code 就近解析"]
    Package --> FoundPkg{"找到入口?"}
    FoundPkg -->|是| FromPackage["kind=node"]
    FoundPkg -->|否| Project{"resolveFromCwd 允许项目搜索?"}
    Project -->|是| ProjectBin["查找 node_modules/.bin/mcode"]
    ProjectBin --> FoundProject{"找到可解析的 launcher?"}
    FoundProject -->|是| FromProject["from project"]
    FoundProject -->|否| PathSearch["从 PATH 查找 mcode"]
    Project -->|否| PathSearch
    PathSearch --> FoundPath{"PATH 中存在?"}
    FoundPath -->|是| FromPath["from path"]
    FoundPath -->|否| NotFound
```

**图表来源**
- [packages/code-sdk/src/cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [packages/code-sdk/src/project-bin.ts:1-143](file://packages/code-sdk/src/project-bin.ts#L1-L143)

`findProjectBin` 会从起始目录向上遍历 `node_modules/.bin`；Windows 依次检查 `mcode.cmd` 与 `mcode.ps1`，POSIX 只检查 `mcode`。版本化 Windows root launcher 会读取 `<prefix>/current`，并在每次 `buildSpawnCommand` 时重新跟随发布目录。

**本节来源**
- [packages/code-sdk/src/cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [packages/code-sdk/src/project-bin.ts:1-143](file://packages/code-sdk/src/project-bin.ts#L1-L143)

### 事件协议解析

`parseEventLine` 接受 CLI 的 JSONL 单行输入，完成五层校验：

1. 空白行返回 `undefined`；
2. 必须能解析为 JSON；
3. 必须是对象；
4. 必须匹配 SDK 支持的 `schemaVersion`；
5. 必须有 `type` 与 `sessionId`，且 `item.*` 事件的 `item` 是对象。

`exec.completed` 的 `result` 会被额外验证为包含 `schemaVersion`、`status`、`sessionId`、`turnId` 的记录。

未知事件类型会被原样透传；调用方仍需针对 `event.type` 做 default 分支。

**本节来源**
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [packages/code-sdk/src/types.ts:100-200](file://packages/code-sdk/src/types.ts#L100-L200)

### 流式响应时序

```mermaid
sequenceDiagram
    participant App as "应用"
    participant T as "Thread"
    participant E as "ExecProcess"
    participant C as "mcode"

    App->>T: "runStreamed(prompt, options)"
    T->>T: "start(prompt, options)"
    T->>E: "new ExecProcess(command, prompt, onEvent)"
    E->>C: "spawn 子进程"
    C-->>E: "stdout 各条 JSONL"
    E->>E: "parseEventLine"
    E->>T: "onEvent(sessionId, item)"
    Note over T,E: "Thread 维护 busy 与 items"
    App->>T: "async for event in streamed"
    loop 直到 exec.completed
        T-->>App: "ThreadEvent"
    end
    E-->>T: "done 可释放 Thread"
    T->>T: "转换 status 为 Turn 或 MCodeError"
```

**图表来源**
- [packages/code-sdk/src/thread.ts:70-189](file://packages/code-sdk/src/thread.ts#L70-L189)
- [packages/code-sdk/src/exec-process.ts:110-200](file://packages/code-sdk/src/exec-process.ts#L110-L200)
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

### Python 同步包装器的边界

`SyncMCode` 持有自己的 `asyncio.AbstractEventLoop`。正常关闭流程为：

1. 延迟 50 毫秒让子进程传输通道收尾；
2. 运行 `shutdown_asyncgens`；
3. 关闭事件循环。

当它已经在一个运行中的事件循环中被调用时，`_run` 直接抛出 `RuntimeError`，避免“在另一个运行事件循环上跑事件循环”。

**本节来源**
- [packages/code-sdk-python/src/minimax_code/sync.py:1-101](file://packages/code-sdk-python/src/minimax_code/sync.py#L1-L101)

### ACP 集成入口

`packages/code-acp/package.json` 将二进制 `code-acp` 指向 `acp.js`。这个脚本是编辑器与 `mcode` 之间的最小中介：

| 场景 | 行为 |
|---|---|
| 机器已有兼容 `@minimax-ai/code` | 使用相邻安装、官方 installer 的版本化布局或 `PATH` 上的 `mcode` |
| 冷启动无兼容版本 | 向客户端的 ACP `initialize` 立即返回握手信息，随后用独立 npm 配置下载目标发布 |
| 已安装后再发起请求 | 回放初始化握手，并把后续 session 流量桥接到真实 `mcode` |

脚本对外导出认证方法集合：

| 常量 | 用途 |
|---|---|
| `BOOTSTRAP_AUTH_METHODS` | 浏览器登录、中国大陆/全球登录、`MCODE_PROVIDER_API_KEY` |
| `BASE_EXTENSION_METHODS` | 会话激活、转向、队列操作与委托管理 |
| `GOAL_EXTENSION_METHODS` | goal 查询、创建、打补丁与清空 |
| `BASE_EXTENSION_NOTIFICATIONS` | current_session_update、queue_update、delegation_update |

它还内置 Windows `cmd.exe` 元字符转义和跨平台参数拼接，使 `.cmd` 与 `package.json` `bin.mcode` 下的 shim 都能作为 `node` 入口启动。

`npx -y @minimax-ai/code-acp@<version> acp` 是最常见的编辑器触发方式；实际调用者只需知道“这里有一个标准的 ACP server”，不需要掌握 `mcode` 的安装位置。

**本节来源**
- [packages/code-acp/package.json:1-27](file://packages/code-acp/package.json#L1-L27)
- [packages/code-acp/acp.js:1-200](file://packages/code-acp/acp.js#L1-L200)
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)

### mcode-tools-host 租约 Broker

mcode-tools 集成不是直接持有凭证，而是启动一个 OAuth 访问令牌租约服务：

| 组件 | 职责 |
|---|---|
| `startMcodeToolsHostIntegration` | 验证资源、启动 broker、安装 profile scoped launcher，失败时清理 launchers 与 broker |
| `allocateBrokerEndpoint` | 分配本地 socket/命名 pipe 端点，必要时隔离实例以避免多宿主争用 |
| `startMcodeToolsAuthLeaseBroker` | 缓存可用 lease、合并多次获取请求、根据鉴权状态返回 `AUTH_REQUIRED` 或 `BROKER_UNAVAILABLE` |
| `ActiveMcodeToolsHostIntegration` | 暴露 `launcherPath`、`brokerEndpoint`、`packageName`、`version` 和 `dispose` |

租赁请求的授权端点是 `@mavis/oauth-lease-protocol` 定义的 `lease` 与 `status` 方法。成功的 `lease` 响应包含 `accessToken`、`expiresAtMs`、`generation`、`audience` 和 `scopes`；非活跃请求会返回 `unauthorized`，宿主负责触发实际的登录动作。

```mermaid
classDiagram
    class McodeToolsHostIntegration {
        +launcherPath: string
        +brokerEndpoint: string
        +packageName: string
        +version: string
        +dispose(): Promise<void>
    }
    class McodeToolsAuthLeaseBroker {
        +endpoint: string
        +capabilityFile: string
        +dispose(): Promise~void~
    }
    class AuthLeaseBroker {
        +handleRequest(request): Promise
        +acquireLease(minValidityMs): Promise
        +getOrStartLeaseRequest(minValidityMs)
    }
    McodeToolsHostIntegration --> McodeToolsAuthLeaseBroker : "启动并托管"
    McodeToolsAuthLeaseBroker --> AuthLeaseBroker : "OAuth 租约协议"
```

**图表来源**
- [packages/mcode-tools-host/src/integration.ts:1-147](file://packages/mcode-tools-host/src/integration.ts#L1-L147)
- [packages/mcode-tools-host/src/lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)
- [packages/mcode-tools-host/src/broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)

`leaseWaitTimeoutMs` 默认最大值为 `25_000` 毫秒，不允许非安全整数、负数或零。超过截止时间的客户端收到 `BROKER_UNAVAILABLE`，而受保护的 Core commit 并不因此被取消——这意味着上层通常需要结合自身请求级超时重试或降级。

**本节来源**
- [packages/mcode-tools-host/src/lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)
- [packages/mcode-tools-host/src/broker-endpoint.ts:1-57](file://packages/mcode-tools-host/src/broker-endpoint.ts#L1-L57)
- [packages/mcode-tools-host/README.md:1-23](file://packages/mcode-tools-host/README.md#L1-L23)

### 基本用法示例

#### Python 基本示例

[packages/code-sdk-python/examples/basic.py](file://packages/code-sdk-python/examples/basic.py) 展示了最简路径：

1. 用 `MCode()` 创建客户端；
2. `start_thread(ThreadOptions(cwd=".", permission="smart"))`；
3. `await thread.run(prompt)`；
4. 读取 `turn.final_response`、`thread.id` 与 `turn.usage`；
5. 用 `resume_thread(thread.id)` 延续对话。

注意：如果希望 `thread.id` 一定可恢复，必须在确认其不为 `null` 后才传入 `resume_thread`；首次失败的 Turn 也可能拥有 `sessionId`。

#### Python 流式示例

[packages/code-sdk-python/examples/streaming.py](file://packages/code-sdk-python/examples/streaming.py) 演示三类处理：

| 事件模式 | 处理建议 |
|---|---|
| `item.started` / `item.updated` | `item.type` 为 `agent_message` 时输出 `contentDelta` |
| `item.completed` | `toolCall.name` 可用于标注工具执行完成 |
| `turn.failed` | `event.error.message` 通常可直接展示给用户 |
| 迭代结束后 | 需要额外打印分隔符或收集增量文本 |

如果下游只需要最终回答，更推荐使用 `thread.run()`；只有需要逐步渲染界面、统计 Token 或使用增量内容时才使用 `run_streamed`。

**本节来源**
- [packages/code-sdk-python/examples/basic.py:1-22](file://packages/code-sdk-python/examples/basic.py#L1-L22)
- [packages/code-sdk-python/examples/streaming.py:1-24](file://packages/code-sdk-python/examples/streaming.py#L1-L24)
- [packages/code-sdk-python/src/minimax_code/thread.py:330-420](file://packages/code-sdk-python/src/minimax_code/thread.py#L330-L420)

## 依赖关系分析

```mermaid
graph LR
    Index["code-sdk index.ts"] --> MCodeTs["mcode.ts"]
    Index --> ThreadTs["thread.ts"]
    Index --> ErrorsTs["errors.ts"]
    Index --> ArgsTs["args.ts"]
    Index --> Types["types.ts"]

    ThreadTs --> ArgsTs
    ThreadTs --> Items["items.ts"]
    ThreadTs --> ExecProcess["exec-process.ts"]
    ExecProcess --> Protocol["protocol.ts"]
    ExecProcess --> ErrorsTs
    ThreadTs --> Resolver["cli-resolver.ts"]
    Resolver --> Project["project-bin.ts"]
    ThreadTs --> VersionTs["version.ts"]

    PClient["Python client.py"] --> PTThread["thread.py"]
    PTThread --> PTypes["types.py"]
    PTThread --> PErrors["errors.py"]
    PClient --> PSync["sync.py"]
```

**图表来源**
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L480)

### 耦合点与注意事项

| 依赖 | 影响 |
|---|---|
| `types.ts` 与 `types.py` | 它们是 SDK 与 CLI 的兼容性边界；新增字段必须向后兼容且保持 `schemaVersion === 1` |
| `cli-resolver.ts` 与 `project-bin.ts` | 解析顺序直接影响 CI 与多 workspace 环境下选中哪个 `mcode` |
| `exec-process.ts` 与 `version.ts` | 两次独立的 spawn；版本检查失败不会污染已缓存的 CLI 解析结果 |
| Python `SyncMCode` 与 `thread.py` | 两个文件共同实现“后台 Task 引用防止 GC”这一关闭语义 |
| mcode-tools 集成与 OAuth lease protocol | 集成层不持有 Refresh Token，只接收短期 Access Token 租赁 |

**本节来源**
- [packages/code-sdk/src/cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [packages/code-sdk/src/version.ts:1-141](file://packages/code-sdk/src/version.ts#L1-L141)
- [packages/mcode-tools-host/src/integration.ts:1-147](file://packages/mcode-tools-host/src/integration.ts#L1-L147)

## 性能与超时特性

### TypeScript 子进程计时

| 常量 | 时间单位 | 语义 |
|---|---:|---|
| `CLI_SHUTDOWN_BUDGET_MS` | 60 000 | CLI 优雅关停预算 |
| `CLI_STARTUP_SLACK_MS` | 30 000 | 子任务、Session 与模型解析前的缓冲 |
| `backstopExtraMs` | 90 000 | SDK backstop 定时器比 `timeoutMs` 多出的杀进程预留 |
| `terminateGraceMs` | 5 000 | `exec.completed` 之后容许 lingering 进程存活 |
| `exitDrainMs` | 2 000 | CLI 退出后继续读取标准输出 |
| `cancelGraceMs` | 60 000 | SIGTERM → SIGKILL |

Node 定时器使用带符号 32 位整数延迟；因此 `MAX_TIMEOUT_MS` 等于 `2^31 - 1 - backstopExtraMs`。超过该值的 `timeoutMs` 会被 `validateRunOptions` 拒绝，而不是静默溢出。

当 `timeoutMs` 到达后，SDK 会强制 `SIGKILL`；若 CLI 已经完成 `exec.completed`，则不再视为超时。Python 侧同样有 `BACKSTOP_EXTRA_S = CLI_SHUTDOWN_BUDGET_S + CLI_STARTUP_SLACK_S`。

**本节来源**
- [packages/code-sdk/src/exec-process.ts:1-100](file://packages/code-sdk/src/exec-process.ts#L1-L100)
- [packages/code-sdk/src/args.ts:80-99](file://packages/code-sdk/src/args.ts#L80-L99)
- [packages/code-sdk-python/src/minimax_code/thread.py:1-70](file://packages/code-sdk-python/src/minimax_code/thread.py#L1-L70)

### Python 标准输出限制

Python 实现中每行 stdout 缓冲区上限为 `64 MiB`，单行超限会抛出 `MCodeProtocolError("mcode stdout line exceeds the size limit.")`。超长响应建议改为流式事件聚合，而不是等待整个 JSONL 输出。

**本节来源**
- [packages/code-sdk-python/src/minimax_code/thread.py:30-60](file://packages/code-sdk-python/src/minimax_code/thread.py#L30-L60)
- [packages/code-sdk-python/src/minimax_code/thread.py:420-480](file://packages/code-sdk-python/src/minimax_code/thread.py#L420-L480)

### Item 去重策略

`ItemAccumulator` 通过 `id` 合并多条 `item.*` 事件：

| 场景 | 结果 |
|---|---|
| `item.updated` 快照与上一次相同且未完成 | 返回 `false` 并丢弃该事件 |
| `contentDelta` | 总是追加，不去重 |
| `item.completed` | 完成后标志位为真 |
| 未收到 `item.completed` | `ThreadItem` 上带有 `incomplete: true` |
| 已知 item 类型 | 转为 `AgentMessageItem`、`ReasoningItem` 或 `ToolCallItem` |
| 未知 item 类型 | 留在流中但不进入标准化 `items()` |

这种设计让 UI 可以在大量重复 snapshot 下保持渲染稳定，同时保证最终 `items()` 反映 Turn 的真实产物。

**本节来源**
- [packages/code-sdk/src/items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)

## 常见问题排查

### “进程找不到：mcode”

**现象**

- 抛出 `MCodeNotFoundError`；
- TypeScript 消息中可能包含安装提示或“pass `bin`”的建议；
- Python 可能在 `create_subprocess_exec` 失败时抛出 `MCodeNotFoundError`，并附上底层 `OSError`。

**原因与定位**

| 情况 | 检查方法 |
|---|---|
| 未安装任何 `mcode` | 先确保 `@minimax-ai/code` 可用 |
| `resolveFromCwd` 被禁用 | 不要假设 `cwd` 下有 `node_modules/.bin/mcode` |
| `bin` 是 shell shim 但无法解析出 JS 入口 | 把 JS 入口传给 `bin` |
| Windows `.cmd` 根 launcher 的 `current` 失效 | 重新安装 CLI，或指定 JS entry |
| `PATH` 环境变量与 Node 看到的 `PATH` 不一致 | 通过 `options.env` 显式传入完整 `PATH` |

**推荐做法**

- CI 中使用 `bin` 指向确定的 `mcode` JS 入口或已安装的 `mcode`；
- 桌面应用优先用 `resolvePackageEntry` 就近解析到的依赖，而非用户 `PATH`；
- 生产环境把 `@minimax-ai/code` 作为明确的 dependency，降低多版本冲突；
- Python 中遇到 `Could not start mcode at ...` 时，查看 `MCodeError.stderr` 与底层 `Exception.__cause__`。

**本节来源**
- [packages/code-sdk/src/errors.ts:120-170](file://packages/code-sdk/src/errors.ts#L120-L170)
- [packages/code-sdk/src/cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [packages/code-sdk/src/project-bin.ts:1-143](file://packages/code-sdk/src/project-bin.ts#L1-L143)
- [packages/code-sdk-python/src/minimax_code/thread.py:300-360](file://packages/code-sdk-python/src/minimax_code/thread.py#L300-L360)

### “认证失败或初始化卡住”

ACP 脚本的冷启动逻辑是为了避免 IDE 在首次安装时直接超时：它会先用零依赖路径回答 `initialize`，再在后台完成安装。如果遇到始终无法连接真实 `mcode`，重点不在 ACP，而在后续桥接阶段。

| 问题 | 排查步骤 |
|---|---|
| `initialize` 一直不返回 | 检查 `MCODE_ACP_CACHE_DIR` 是否有可读写权限 |
| 网络受限环境 | 通过 `MCODE_ACP_NPM_REGISTRY` 指定可访问镜像 |
| 版本不兼容 | 确认 `MCODE_ACP_TARGET_VERSION` 与当前发行保持一致 |
| ABI 不匹配 | Node `versions.modules` 与已安装发布的 Node ABI 必须一致 |
| 环境变量未传递 | ACP 使用的认证变量由宿主配置传递，不应依赖宿主的 shell profile |
| mcode-tools 返回 `AUTH_REQUIRED` | Broker 检测到用户登出或 generation 变更；需要宿主触发登录流程 |
| 租约长时间不可用 | 客户端在 `leaseWaitTimeoutMs` 内重试；若持续失败需上报 host 诊断 |

此外，TypeScript SDK 还会单独执行 `mcode --version`；如果该命令因权限、`ENOENT` 或退出码非零失败，会抛出 `MCodeVersionError` 或 `MCodeNotFoundError`。

**本节来源**
- [packages/code-acp/acp.js:1-200](file://packages/code-acp/acp.js#L1-L200)
- [packages/code-sdk/src/version.ts:1-141](file://packages/code-sdk/src/version.ts#L1-L141)
- [packages/mcode-tools-host/src/lease-broker.ts:1-200](file://packages/mcode-tools-host/src/lease-broker.ts#L1-L200)

### “stream 结束，但 finalResponse 为空”

`finalResponseOf` 的实现规则决定了这一结果的来源：

1. `output` 是字符串时直接使用；
2. `output` 是 `null` 或 `undefined` 时变为空字符串；
3. 其他类型会用 `JSON.stringify`；
4. 如果没有 `exec.completed`，`run` 会抛出 `MCodeProtocolError`；
5. Python 版对 `durationMs` 做了 `int` 校验，否则抛出 `MCodeProtocolError`。

因此，“流结束但没有 `finalResponse`”通常来自以下之一：

| 现象 | 真正错误类型 | 处理方式 |
|---|---|---|
| `run` 直接抛错 | `MCodeRunError`、`MCodeAbortError`、`MCodeProtocolError` | 不要当成成功 Turn |
| `turn.failed` 出现在流中 | 普通事件 | 应在循环中捕获并显示 `event.error.message` |
| 前端只消费到 `item.updated` | 上游消费者过早退出 | 确保迭代至 `StopAsyncIteration` 或流闭包释放 Turn |
| 只读取流，未读 `turn.failed` | 仍然成功迭代，但最终 `run()` 不执行 | 明确分离“渲染事件”和“判断成功失败” |

Python 中还有一个特殊风险：如果 `break` 或异常导致 `StreamedTurn` 未被完全遍历，`_TurnIterator.__del__` 会触发后台关闭。关闭期间会等待上一次 Turn 的 CLI 彻底退出，因此下一次 `run` 可能短暂阻塞在 `ThreadBusyError` 之前的等待中。

**本节来源**
- [packages/code-sdk/src/thread.ts:140-189](file://packages/code-sdk/src/thread.ts#L140-L189)
- [packages/code-sdk-python/src/minimax_code/thread.py:220-330](file://packages/code-sdk-python/src/minimax_code/thread.py#L220-L330)

### “超时后被 kill，但仍然报 internal failure”

SDK 的 backstop 杀掉 CLI 后，如果 CLI 来不及写出 `exec.completed`，`errorForExit` 会依据 `timed_out` 标志返回状态为 `timeout` 的 `MCodeRunError`。但如果 `timed_out` 未设置，而其他非零退出码又不属于已知映射，则会落入默认的 `failed` / `internal`。

调试这类问题时，应当同时保存：

- `MCodeError.exitCode`；
- `MCodeError.stderr`（最多尾部 64 KiB）；
- `ThreadItem[]`，它们常包含最后一条 agent 输出或工具输出；
- `ExecResult?.error.message`。

**本节来源**
- [packages/code-sdk/src/errors.ts:170-212](file://packages/code-sdk/src/errors.ts#L170-L212)
- [packages/code-sdk-python/src/minimax_code/errors.py:110-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L110-L167)
- [packages/code-sdk/src/exec-process.ts:100-170](file://packages/code-sdk/src/exec-process.ts#L100-L170)

### “Resume 时报 Session 或工作区不匹配”

TypeScript 与 Python 都对 `resumeThread` 做基础校验，但真正的空间一致性由 CLI 校验：

| 条件 | 行为 |
|---|---|
| `ThreadOptions.mode` 为 `lightweight` | 只能新建 Thread，不可 resume |
| Python 中未显式传 `cwd` | 使用 `resume_thread` 调用时刻的绝对路径；若 Session 最初的工作区不同，CLI 会报错 |
| 传入空或空白字符串 | 同步阶段直接抛出 `MCodeInvocationError` |
| `resumeThread` 传入非字符串 | 抛出 `MCodeInvocationError` |

恢复的最佳实践是持久化三部分：`thread.id`、最初创建 Thread 时使用的 `cwd`、以及必要的 `model`、`permission`、`promptMode`。

**本节来源**
- [packages/code-sdk/src/thread.ts:30-60](file://packages/code-sdk/src/thread.ts#L30-L60)
- [packages/code-sdk-python/src/minimax_code/client.py:40-70](file://packages/code-sdk-python/src/minimax_code/client.py#L40-L70)
- [packages/code-sdk/src/args.ts:60-80](file://packages/code-sdk/src/args.ts#L60-L80)

## 结论

集成 MiniMax Code SDK 时要遵守三条主线：

1. **明确一次客户端、多次线程**：`MCode` 负责解析与校验 CLI；`Thread` 负责单个对话的生命周期，不要在单一 `Thread` 上并发调用 `run`。
2. **以 `ThreadEvent` 做界面渲染，以 `Turn` 做结果决策**：`runStreamed` 用于增量体验；`run` 统一封装为成功对象或错误对象。
3. **用退出码与 `errorForResult` / `errorForExit` 的分类做故障处理**：`timeout`、`limit_exceeded`、`cancelled`、`config`、`runtime`、`internal`、`invocation`、`broken_pipe` 分别对应不同的恢复策略。

ACP 层的目标是让编辑器把 MiniMax Code 当作标准 ACP 插件使用，而 mcode-tools 集成只承担资源校验、launcher 安装、broker 端点分配与访问令牌租赁；敏感身份仍然由宿主维护。这样既保证了编辑器无需关心 npm 缓存、ABI、Node 版本和本地 socket 名称，又保留了在生产环境中精确控制版本、代理、数据目录和凭据存储的能力。