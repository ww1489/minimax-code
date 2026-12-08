# MCode 与 Thread 主入口

<cite>
**本文引用的文件**
- [mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [thread.ts](file://packages/code-sdk/src/thread.ts)
- [exec-process.ts](file://packages/code-sdk/src/exec-process.ts)
- [types.ts](file://packages/code-sdk/src/types.ts)
- [cli-resolver.ts](file://packages/code-sdk/src/cli-resolver.ts)
- [protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [errors.ts](file://packages/code-sdk/src/errors.ts)
- [items.ts](file://packages/code-sdk/src/items.ts)
- [args.ts](file://packages/code-sdk/src/args.ts)
- [index.ts](file://packages/code-sdk/src/index.ts)
- [version.ts](file://packages/code-sdk/src/version.ts)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件总览](#核心组件总览)
4. [架构概览](#架构概览)
5. [MCode 入口类详细分析](#mcode-入口类详细分析)
6. [Thread 执行流程详细分析](#thread-执行流程详细分析)
7. [依赖关系分析](#依赖关系分析)
8. [性能与并发特征](#性能与并发特征)
9. [可运行示例说明](#可运行示例说明)
10. [常见问题排查](#常见问题排查)
11. [结论](#结论)

## 简介

`@minimax-ai/code-sdk` 的 `MCode` 与 `Thread` 是 TypeScript SDK 面向最终使用者的主入口。一个 `MCode` 实例负责一次进程级地解析并验证外部 CLI，而每个 `Thread` 表示一条“会话”：它不持有完整上下文，只保存会话标识；每次调用 `run()` 或 `runStreamed()` 都会启动一个新的 `mcode exec` 子进程，并通过 `--session` 参数继续已有的会话。

本文聚焦以下要点：

- `MCodeOptions.bin`、`.dataDir`、`.env`、`.configPath`、`.resolveFromCwd` 如何影响 CLI 解析与子进程环境。
- `startThread()` 与 `resumeThread(id)` 的创建语义差异。
- `thread.id` 首次可用的时机。
- `run(input, options)` 的完整处理链路、非成功路径抛出的错误类型。
- `runStreamed(input, options)` 返回的 `{ events: AsyncGenerator }` 的消费模型，以及中断循环如何取消 Turn。
- 临时系统提示文件的写入路径、权限、清理与 `untrackTempDir`。
- `busy` 标志导致的 `ThreadBusyError`。
- 常见问题定位思路。

[无需来源，该部分为概念性导言]

## 项目结构

本次文档涉及的核心源码位于 `packages/code-sdk/src`。其中 `MCode` 与 `Thread` 位于独立模块中，CLI 解析、协议校验、错误类型与事件累积则由其他模块支撑。

```mermaid
graph TB
    MCode["MCode<br/>入口对象"] --> Host["ThreadHost<br/>配置与懒初始化"]
    MCode --> Thread["Thread<br/>单条会话"]
    Thread --> Args["args.ts<br/>选项校验与命令拼接"]
    Thread --> ItemAcc["items.ts<br/>ItemAccumulator"]
    Thread --> ExecProcess["exec-process.ts<br/>子进程与流式事件"]
    ExecProcess --> Protocol["protocol.ts<br/>JSONL 事件解析"]
    ExecProcess --> Errors["errors.ts<br/>异常分类"]
    MCode --> CliResolver["cli-resolver.ts<br/>CLI 查找与版本检查"]
    CliResolver --> Types["types.ts<br/>公共类型"]
```

**图示来源**
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [args.ts:1-99](file://packages/code-sdk/src/args.ts#L1-L99)
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [errors.ts:1-120](file://packages/code-sdk/src/errors.ts#L1-L120)
- [cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [types.ts:1-200](file://packages/code-sdk/src/types.ts#L1-L200)

**章节来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)

## 核心组件总览

| 组件 | 职责 | 关键方法或属性 |
|---|---|---|
| `MCode` | SDK 进程级入口，解析并缓存 CLI、注入子进程环境 | `constructor(options)`、`startThread()`、`resumeThread(id, options)` |
| `Thread` | 单条 Session 的代表，维护会话标识、互斥标志与临时文件 | `id`、`run()`、`runStreamed()` |
| `ExecProcess` | 封装单个 `mcode exec` 生命周期、标准输出事件队列、超时与终止策略 | `events()`、`done`、`interrupt()`、`stderr`、`exitCode` |
| `ItemAccumulator` | 把 CLI 的 `item.*` 事件合并为按 `id` 去重的最终快照 | `apply(event)`、`items()` |
| `buildExecArgs` | 构造稳定的 `mcode exec` 参数列表 | 输入包含线程选项、会话、运行选项与系统提示文件路径 |
| `parseEventLine` | 逐行解析 CLI 输出的 JSONL，校验 schema、类型与结果结构 | 失败时抛出协议或版本异常 |

**章节来源**
- [mcode.ts:12-61](file://packages/code-sdk/src/mcode.ts#L12-L61)
- [thread.ts:43-189](file://packages/code-sdk/src/thread.ts#L43-L189)
- [exec-process.ts:88-200](file://packages/code-sdk/src/exec-process.ts#L88-L200)
- [items.ts:21-74](file://packages/code-sdk/src/items.ts#L21-L74)
- [args.ts:23-63](file://packages/code-sdk/src/args.ts#L23-L63)
- [protocol.ts:13-63](file://packages/code-sdk/src/protocol.ts#L13-L63)

## 架构概览

从使用者角度看，SDK 处于 Node.js 进程与外部 `mcode` CLI 之间。`MCode` 不立即建立 CLI 连接，而是把解析、版本检查包装进惰性 Promise；`Thread.start()` 只在第一次真正需要运行时才消费该 Promise。

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant MCodeClass as "MCode"
    participant ThreadClass as "Thread"
    participant Resolver as "cli-resolver"
    participant Child as "mcode exec 进程"

    App->>MCodeClass: new MCode(options)
    MCodeClass->>MCodeClass: 构建 host.childEnv() 与 prepareCli()
    App->>MCodeClass: startThread(options)
    MCodeClass->>ThreadClass: new Thread(host, options, null)
    App->>ThreadClass: thread.run(prompt)
    ThreadClass->>ThreadClass: validateRunOptions()
    ThreadClass->>ThreadClass: mkdtemp() 写入临时提示文件
    ThreadClass->>Resolver: await host.prepareCli()
    Resolver->>Child: mcode --version
    Child-->>Resolver: 版本信息
    ThreadClass->>ThreadClass: buildExecArgs()
    ThreadClass->>Child: spawn(child_process)
    Child-->>ThreadClass: exec.started → session/resumed
    ThreadClass-->>App: events 流式事件
    Child-->>ThreadClass: item.* 与 turn.completed
    Child-->>ThreadClass: exec.completed
    ThreadClass-->>App: Turn 或失败异常
```

**图示来源**
- [mcode.ts:26-61](file://packages/code-sdk/src/mcode.ts#L26-L61)
- [thread.ts:54-158](file://packages/code-sdk/src/thread.ts#L54-L158)
- [args.ts:23-63](file://packages/code-sdk/src/args.ts#L23-L63)
- [exec-process.ts:134-200](file://packages/code-sdk/src/exec-process.ts#L134-L200)
- [version.ts:52-95](file://packages/code-sdk/src/version.ts#L52-L95)

## MCode 入口类详细分析

### MCode 构造函数与 ThreadHost

`MCode` 的构造接受可选的 `MCodeOptions`。构造时并不发起任何进程操作，只是构建一个 `ThreadHost`，供所有后续 `Thread` 复用：

- `configPath` 在赋值前先进行 `resolve()`，使其成为绝对路径。
- `childEnv` 每次被调用时都会复制当前选项与环境，并据此生成新的 `MINIMAX_DATA_DIR`。
- `prepareCli` 使用 `this.cli ??=` 惰性建立；Promise 拒绝后把 `this.cli` 设为 `undefined`，使下次调用能重试。

| 选项 | 类型 | 行为 |
|---|---|---|
| `bin` | `string` | 显式指定 CLI 路径或 JS 入口；优先于包查找、工作目录查找和 PATH |
| `resolveFromCwd` | `boolean` | 开启后允许搜索 `process.cwd()` 下的 `@minimax-ai/code` 及上方 `node_modules/.bin/mcode` |
| `dataDir` | `string` | 若存在，将其解析为绝对路径并设置到子进程的 `MINIMAX_DATA_DIR` |
| `env` | `Record<string, string \| undefined>` | 提供时替换 `process.env`；否则以 `process.env` 作为初始环境 |
| `configPath` | `string` | 传给 CLI 的 `--config` |

**章节来源**
- [mcode.ts:12-36](file://packages/code-sdk/src/mcode.ts#L12-L36)

### MCodeOptions.dataDir 与 MINIMAX_DATA_DIR 的关系

`childEnv()` 的行为具有以下特征：

1. 以 `this.options.env` 为起点；未传入时使用 `process.env`。
2. 仅当 `this.options.dataDir` 不为 `undefined` 时才覆盖 `MINIMAX_DATA_DIR`。
3. 即使 `this.options.dataDir` 为空字符串，也会写入键值；真正的解析发生在 `childEnv()` 内部，因此空字符串也会被传递。
4. 每次调用都重新计算环境，避免不同 `Thread` 意外共享可变对象。

需要注意的是，`dataDir` 只影响子进程环境，不会改变 SDK 自身解析 CLI 时的当前工作目录。

**章节来源**
- [mcode.ts:38-44](file://packages/code-sdk/src/mcode.ts#L38-L44)

### MCodeOptions.resolveFromCwd 与 bin 对 CLI 解析的影响

`prepareCli()` 调用 `resolveCli()`，并把三项参数传给它：

- `bin`：来自 `options.bin`。
- `resolveFromCwd`：当 `options.resolveFromCwd` 为真时传入。
- `env`：来自 `childEnv()`，已包含 `MINIMAX_DATA_DIR`。

实际解析顺序是：

1. 若提供 `bin`，先按是否为路径判断是否直接检查文件，再回退到 PATH。
2. 其次查找 SDK 安装位置旁是否安装了 `@minimax-ai/code`。
3. 然后在启用 `resolveFromCwd` 或设置了 `projectSearchFrom` 时向上搜索工程目录。
4. 最后在 `PATH` 中查找名为 `mcode` 的可执行文件。
5. 找不到时抛出 `MCodeNotFoundError`。

因此：

- 在未信任的工作目录中运行 SDK 时，默认不要打开 `resolveFromCwd`，避免执行用户目录中的意外 CLI。
- CI 环境中更推荐使用 `bin` 或保证 `PATH` 正确。
- 若 CLI 安装成功后仍报错，由于失败的 `prepareCli()` Promise 会被清空，下一次调用会重新尝试解析，这对“先报找不到 CLI，再安装”的交互很有帮助。

**章节来源**
- [mcode.ts:46-61](file://packages/code-sdk/src/mcode.ts#L46-L61)
- [cli-resolver.ts:53-120](file://packages/code-sdk/src/cli-resolver.ts#L53-L120)
- [errors.ts:139-152](file://packages/code-sdk/src/errors.ts#L139-L152)

### MCode.startThread 与 resumeThread 的语义区别

| 场景 | 方法 | 会话 ID | 创建新 Session | 继续已有 Session |
|---|---|---|---|---|
| 初次对话 | `startThread(options)` | `null` | 是 | 否 |
| 恢复已持久化会话 | `resumeThread(id, options)` | 使用传入 id | 否 | 是 |

两个方法都会调用 `validateThreadOptions()`。两者的差异包括：

- `startThread()` 调用时 `resuming` 为 `false`。
- `resumeThread()` 会对 `id` 做字符串与空白检查，否则抛出 `MCodeInvocationError`。
- `resumeThread()` 传入 `true`，因此 `mode === 'lightweight'` 会被明确拒绝。

会话标识并非在构造时立即确定：`thread.id` 在首次收到事件后才更新。不过如果构造时已通过 `resumeThread()` 传入 id，则该 id 一开始就是有效的。

**章节来源**
- [mcode.ts:26-36](file://packages/code-sdk/src/mcode.ts#L26-L36)
- [args.ts:65-91](file://packages/code-sdk/src/args.ts#L65-L91)

## Thread 执行流程详细分析

### Thread 类职责与状态

`Thread` 持有三个与生命周期相关的重要状态：

- `sessionId`：可为 `null`；首次事件到达后被填充。
- `busy`：防止同一 `Thread` 同时执行多个 Turn。
- 构造参数中的 `options`：包含 `systemPrompt`、`appendSystemPrompt`、`model`、`effort`、`permission`、`promptMode`、`cwd`、`mode` 等线程级配置。

| 成员 | 类型 | 含义 |
|---|---|---|
| `id` | `string \| null` | 会话标识；首个 Turn 的事件到来后可用，但失败后仍然保持已知值 |
| `run()` | 函数 | 阻塞等待成功 Turn，非成功时抛出异常 |
| `runStreamed()` | 函数 | 立即返回事件异步生成器，适合 UI 或日志实时消费 |
| `stream()` | 私有协程 | 转发 `ExecProcess.events()` 并在完成后释放资源 |

**章节来源**
- [thread.ts:36-73](file://packages/code-sdk/src/thread.ts#L36-L73)

### thread.id getter

`id` 是一个普通 getter，读取私有字段 `sessionId`。关键语义如下：

- 通过 `startThread()` 创建的 Thread，第一次有事件时才会获得真实会话 id。
- 通过 `resumeThread(id)` 创建的 Thread，其 `id` 从一开始就是传入值。
- 即便 Turn 最终失败，只要至少发送过一条协议事件，会话 id 仍可作为下次 `resumeThread()` 的参数。
- SDK 没有主动暴露“Session 已创建完成”的 Promise；事件到达是最可靠的第一次通知点。

**章节来源**
- [thread.ts:54-58](file://packages/code-sdk/src/thread.ts#L54-L58)
- [thread.ts:102-109](file://packages/code-sdk/src/thread.ts#L102-L109)

### run(input, options) 完整流程图

`run()` 的行为可以拆分为五个阶段：

1. **进入准备阶段**：调用 `start()`。若 `this.busy` 为真，则抛出 `ThreadBusyError`。
2. **参数校验阶段**：检查 `input` 是否为字符串；调用 `validateRunOptions(options)`；检查 `AbortSignal.aborted`。
3. **CLI 与系统提示阶段**：等待 `host.prepareCli()`；必要时在临时目录中写入 `system-prompt.txt` 或 `append-system-prompt.txt`。
4. **进程启动阶段**：调用 `buildExecArgs()` 拼接参数；创建 `ItemAccumulator`；构造 `ExecProcess`。
5. **事件消费阶段**：通过 `for await (this.stream(started))` 逐个消费事件，直到出现 `exec.completed`；最终根据结果决定返回 `Turn` 还是抛出 `MCodeRunError`。

```mermaid
flowchart TD
    Start(["run(prompt, options)"]) --> BusyCheck{"ThreadBusyError ?"}
    BusyCheck -->|"是"| BusyError["抛出 ThreadBusyError"]
    BusyCheck -->|"否"| ValidateInput["检查 input 是否为字符串"]
    ValidateInput --> ValidateOptions["validateRunOptions(options)"]
    ValidateOptions --> AbortPrecheck{"signal.aborted ?"}
    AbortPrecheck -->|"是"| AbortErr["抛出 MCodeAbortError"]
    AbortPrecheck -->|"否"| PrepareCli["await host.prepareCli()"]
    PrepareCli --> PromptFiles{"需要系统提示文件？"}
    PromptFiles -->|"是"| WriteTemp["mkdtemp 并写 mode 0o600 文件"]
    PromptFiles -->|"否"| BuildArgs["buildExecArgs()"]
    WriteTemp --> BuildArgs
    BuildArgs --> Accumulator["创建 ItemAccumulator"]
    Accumulator --> Spawn["new ExecProcess(...)"]
    Spawn --> StreamEvents["for await stream(events)"]
    StreamEvents --> Completed{"exec.completed ?"}
    Completed -->|"是"| Status{"result.status === succeeded ?"}
    Status -->|"是"| ReturnTurn["构造并返回 Turn"]
    Status -->|"否"| RunError["抛出 errorForResult 转换后的异常"]
    Completed -->|"流结束但未收到"| ProtocolError["抛出 MCodeProtocolError"]
```

**图示来源**
- [thread.ts:60-100](file://packages/code-sdk/src/thread.ts#L60-L100)
- [thread.ts:102-158](file://packages/code-sdk/src/thread.ts#L102-L158)
- [args.ts:23-63](file://packages/code-sdk/src/args.ts#L23-L63)
- [errors.ts:183-200](file://packages/code-sdk/src/errors.ts#L183-L200)
- [protocol.ts:34-46](file://packages/code-sdk/src/protocol.ts#L34-L46)

**章节来源**
- [thread.ts:60-100](file://packages/code-sdk/src/thread.ts#L60-L100)

### run(input, options) 的非成功路径

`run()` 返回 Promise。它只在 Turn 状态为 `succeeded` 时解决。否则抛出的异常可能来自以下来源：

| 触发位置 | 典型异常 | 原因 |
|---|---|---|
| 同一 Thread 已有进行中的 Turn | `ThreadBusyError` | `busy` 标志未释放 |
| `input` 不是字符串 | `TypeError` | 调用者传入错误类型 |
| `timeoutMs`、`maxSteps` 非法 | `MCodeInvocationError` | 由 `validateRunOptions()` 抛出 |
| 传入前 signal 已中止 | `MCodeAbortError` | `throwIfAborted()` |
| CLI 无法解析或版本太低 | `MCodeNotFoundError` / `MCodeVersionError` | `prepareCli()` 失败 |
| 进程无法正常读取 stdout | `MCodeProtocolError` | `protocol.ts` 校验失败 |
| Turn 结果不是 `succeeded` | `MCodeRunError` | `errorForResult()` 映射 |
| 退出但没有收到 `exec.completed` | `MCodeProtocolError` | `run()` 显式检查 |

其中 `MCodeRunError` 携带 `status`、`category`、`code`、`retryable`、`result`、`items` 与 `sessionId`。对于 `cancelled`，会降级为 `MCodeAbortError`；对于 exit code、broken pipe 或未知退出，`errorForExit()` 会选择最接近的语义。

**章节来源**
- [thread.ts:60-100](file://packages/code-sdk/src/thread.ts#L60-L100)
- [errors.ts:118-200](file://packages/code-sdk/src/errors.ts#L118-L200)
- [protocol.ts:24-46](file://packages/code-sdk/src/protocol.ts#L24-L46)

### runStreamed(input, options) 的返回结构与消费方式

`runStreamed()` 的结构设计目的是让调用方可以：

1. 接收每个 CLI 事件。
2. 看到 `turn.failed` 作为普通事件，而不是 JavaScript 异常。
3. 在浏览器循环中随时 `break`，从而取消 Turn 并等待 CLI 退出。
4. 拿到 `exec.completed` 后，再从 `AsyncGenerator` 的返回值处获得 Turn。

调用方式遵循以下步骤：

1. 调用 `thread.runStreamed(prompt, options)`。
2. 解构出 `events`。
3. 遍历事件，按 `event.type` 分支处理 `session.resumed`、`item.started`、`item.updated`、`item.completed`、`turn.completed`、`turn.failed`、`exec.completed`。
4. 收到 `exec.completed` 后停止消费。
5. 若只想打印消息而不消费完整 Turn，可在任意时刻 `break`；这时底层会调用 `interrupt()`。
6. 若希望尽快释放 CLI 资源，应确保循环结束并让 `return()` 触发 finally 分支。

注意：虽然 `runStreamed().events` 本身不抛 Turn 业务错误，但若进程或协议发生严重错误，迭代器会抛出 `MCodeError` 子类。`turn.failed` 属于正常业务事件。

**章节来源**
- [thread.ts:102-130](file://packages/code-sdk/src/thread.ts#L102-L130)
- [types.ts:120-152](file://packages/code-sdk/src/types.ts#L120-L152)

### 事件流的中间层：stream()

`stream()` 是一个异步生成器，作用是将 `ExecProcess.events()` 的输出原样转发给上层，并在 finally 中等待 `started.released`。这个设计带来两个重要保障：

- 即使调用方不消费整个流，CLI 进程也会继续运行并释放资源。
- 一旦消费者提前停止，`ExecProcess.events()` 的 finally 会调用 `interrupt()`。

**章节来源**
- [thread.ts:120-130](file://packages/code-sdk/src/thread.ts#L120-L130)

### 系统提示文件的写入路径与删除规则

系统提示只在 `start()` 进入相应分支时创建。其行为如下：

1. 当 `systemPrompt` 或 `appendSystemPrompt` 任一存在时，使用 `tmpdir()` 加前缀 `mcode-sdk-` 创建临时目录。
2. 将该目录注册到全局集合，以便 `process.exit()` 也能同步清理。
3. 分别写入 `system-prompt.txt` 或 `append-system-prompt.txt`。
4. 文件通过 `writeFile` 以 UTF-8 编码和模式 `0o600` 写入，仅所有者可读可写。
5. `buildExecArgs()` 会把这两个文件路径加入命令行参数。
6. 当 Turn 结束后，`release()` 递归删除临时目录，并调用 `untrackTempDir()`。
7. 若 `process.exit()` 直接退出，Node 的 `exit` 钩子会执行 `rmSync(..., { recursive: true, force: true })`。

需要注意的细节：

- `untrackTempDir()` 只是从全局集合移除记录，真正的删除逻辑在 `rm()` 之后执行，二者共同保证多次调用不会重复删除。
- 删除使用 `.catch(() => undefined)`，因此临时目录清理失败不会影响 Turn 的主错误传播。
- 若调用方在临时文件写入过程中传入 `signal` 且已中止，`throwIfAborted()` 会在写入前后都进行检查，并最终走到 `release()` 清理。

**章节来源**
- [thread.ts:111-158](file://packages/code-sdk/src/thread.ts#L111-L158)
- [exec-process.ts:57-105](file://packages/code-sdk/src/exec-process.ts#L57-L105)

### busy 标志与 ThreadBusyError

`busy` 标志用于保证同一 `Thread` 在同一时刻最多只有一个进行中的 Turn。它在 `start()` 开始处检查，并在 `release()` 中重置。

如果出现连续调用而没有等待前一轮完成，就会得到 `ThreadBusyError`。该错误的 message 中包含可能的会话 id，方便定位具体是哪条会话产生冲突。

SDK 不提供自动排队。推荐的重试策略是：

- 捕获 `ThreadBusyError`。
- 记录会话 id 与调用栈。
- 延迟一小段时间后重试，或直接改用在另一 `Thread` 上调用。
- 若业务目标是串行对话，应使用 `resumeThread(thread.id)` 显式延续同一会话，而不是重复调用同一个 `Thread`。

**章节来源**
- [thread.ts:102-158](file://packages/code-sdk/src/thread.ts#L102-L158)
- [errors.ts:154-159](file://packages/code-sdk/src/errors.ts#L154-L159)

## 依赖关系分析

```mermaid
classDiagram
    class MCode {
        -Promise cli
        -ThreadHost host
        +constructor(options)
        +startThread(options)
        +resumeThread(id, options)
        -childEnv()
        -prepareCli()
    }

    class Thread {
        -string sessionId
        -bool busy
        +id
        +run(input, options)
        +runStreamed(input, options)
        -stream(started)
        -start(input, options)
    }

    class ExecProcess {
        -ChildProcess child
        -ThreadEvent[] queue
        -Map timers
        +events()
        +done
        +interrupt()
        +stderr
        +exitCode
    }

    class ItemAccumulator {
        -Map states
        +apply(event)
        +items()
    }

    class ThreadHost {
        <<interface>>
        +configPath
        +childEnv()
        +prepareCli()
    }

    MCode --> ThreadHost : "创建并持有"
    Thread --> ThreadHost : "通过 host 获取环境与 CLI"
    Thread --> ItemAccumulator : "组装 items"
    Thread --> ExecProcess : "启动 mcode exec"
    ExecProcess --> ItemAccumulator : "onEvent 写入"
```

**图示来源**
- [mcode.ts:12-61](file://packages/code-sdk/src/mcode.ts#L12-L61)
- [thread.ts:11-158](file://packages/code-sdk/src/thread.ts#L11-L158)
- [exec-process.ts:88-200](file://packages/code-sdk/src/exec-process.ts#L88-L200)
- [items.ts:21-74](file://packages/code-sdk/src/items.ts#L21-L74)

### args.ts 的调用链条

`buildExecArgs()` 负责把所有用户与线程配置安全地转成 CLI 参数。它采用 `--flag=value` 形式，使以 `-` 开头的值不会被误认为 flag。

| 参数来源 | CLI 参数 | 说明 |
|---|---|---|
| `thread.model` | `--model` | 可选 |
| `thread.effort` | `--effort` | 可选 |
| `thread.permission` | `--permission` | 可选 |
| `thread.promptMode` | `--prompt-mode` | 可选 |
| `configPath` | `--config` | 可选 |
| `thread.mode` | `--mode` | 新建会话时传入 |
| `sessionId` | `--session` | 已存在会话时传入 |
| `run.files` | 多个 `--file` | 逐项追加 |
| `run.timeoutMs` | `--timeout` | 毫秒 |
| `run.maxSteps` | `--max-steps` | 正整数 |

**章节来源**
- [args.ts:23-63](file://packages/code-sdk/src/args.ts#L23-L63)

### 版本检查与最小 CLI 版本

SDK 通过 `checkCliVersion()` 启动一次轻量 `mcode --version` 调用：

- 最小要求由 `MIN_CLI_VERSION` 固定为 `0.6.3`。
- 预发布版本如 `0.6.3-preview.N` 可以满足 `0.6.3`。
- 版本解析失败、`mcode --version` 返回非零退出码或版本低于要求时，抛出 `MCodeVersionError`。
- 该检查发生在 `prepareCli()` 内，因此 `startThread()` 和 `resumeThread()` 第一次真正运行 Turn 时才会执行。

**章节来源**
- [version.ts:12-95](file://packages/code-sdk/src/version.ts#L12-L95)
- [mcode.ts:46-61](file://packages/code-sdk/src/mcode.ts#L46-L61)

## 性能与并发特征

### 惰性建立 CLI

`private cli: Promise<ResolvedCli>` 只在 `prepareCli()` 首次被访问时创建。这意味着：

- 构造 `MCode()` 或 `startThread()` 不会立即拉起 CLI。
- `checkCliVersion` 的额外进程开销只在首次 Turn 时发生。
- 失败后会清空调度值，使第二次调用有机会成功。

这一设计适合测试、批量任务和长时间运行的宿主进程。

### 单 Thread 串行约束

`busy` 标志禁止同一 Thread 并发执行 Turn。这保证了会话状态不会被交错修改。

| 调用方式 | 并发行为 | 风险 |
|---|---|---|
| 同一 Thread 顺序调用 | 受 `busy` 保护 | 立即失败，需要重试或改用新 Thread |
| 同一 Thread 并发调用 | 第二起报错 | `ThreadBusyError` |
| 多 Thread 调用 | 各自独立 | 建议业务层保证会话幂等或串行化 |
| 同一会话 `resumeThread()` | 推荐用于多轮对话 | 每次 Turn 仍启动新进程，但继承上一轮会话 |

### 进程关闭预算

`ExecProcess` 维护了明确的关闭时间表：

| 名称 | 默认时间 | 用途 |
|---|---|---|
| `cancelGraceMs` | 60 秒 | SIGTERM 等待 CLI 自行关闭 |
| `terminateGraceMs` | 5 秒 | 收到 `exec.completed` 后，剩余进程强制退出 |
| `backstopExtraMs` | 约 90 秒 | timeoutMs 之外额外保留的时间 |
| `exitDrainMs` | 2 秒 | 进程退出后继续排空管道 |

因此，“超时未触发”的常见原因是：`runStreamed()` 未被消费；`events()` 尚未开始消费；或者父进程正在退出，而子进程仍在 `exitDrainMs` 缓冲期内。

### ItemAccumulator 的时间复杂度

`ItemAccumulator.apply()` 使用 `Map<string, ItemState>` 按 `id` 索引：

- 平均插入与查找为 O(1)。
- 整体累计开销近似 O(n)，n 为 `item.*` 事件数。
- 快照去重只对不含 `contentDelta` 的全量更新生效，增量文本不做去重。
- `items()` 输出按首次出现顺序映射，时间复杂度为 O(k)，k 为条目数量。

**章节来源**
- [items.ts:21-74](file://packages/code-sdk/src/items.ts#L21-L74)
- [exec-process.ts:20-44](file://packages/code-sdk/src/exec-process.ts#L20-L44)
- [mcode.ts:46-61](file://packages/code-sdk/src/mcode.ts#L46-L61)

## 可运行示例说明

由于示例不应直接粘贴长段源码，下面给出分步实现方式，读者可以按步骤拼接到自己的脚本中。

### 第一步：创建 MCode

在顶层创建一个 `MCode` 实例，并传入需要的选项：

- 若在可信项目根目录下运行，并希望从 `package.json` 找 CLI，可设置 `resolveFromCwd: true`。
- 若需要持久化数据目录，传入 `dataDir`。
- 如需自定义配置文件，传入 `configPath`。
- 若需完全控制环境变量，传入 `env`；否则留空以继承 `process.env`。

这一步不会创建 CLI 进程。

### 第二步：启动 Thread

调用 `mcode.startThread({ model, effort, permission, promptMode, cwd, mode })`。若已有会话 id，则调用 `resumeThread(id, options)`。

### 第三步：发送 prompt 并同步消费

使用 `await thread.run(prompt, { timeoutMs, maxSteps, files, signal })`。若 Turn 成功，会得到 `Turn`，其字段包括：

- `status`：固定为 `succeeded`。
- `finalResponse`：最终回复字符串。
- `items`：按 `id` 归并后的消息、推理内容与工具调用快照。
- `usage`、`model`、`sessionId`、`turnId`、`durationMs`。
- `result`：原始 `ExecResult`。

### 第四步：流式消费 runStreamed().events

对于 UI 或日志场景，建议改为：

1. 调用 `const { events } = await thread.runStreamed(prompt, options)`。
2. 使用 `for await (const event of events)` 循环。
3. 按 `event.type` 分支打印：
   - `exec.started`
   - `session.started` / `session.resumed`
   - `turn.started`
   - `item.started` / `item.updated` / `item.completed`
   - `turn.completed`
   - `turn.failed`
   - `exec.completed`
4. 在收到 `exec.completed` 后 `break`。
5. 若只需要前半段，可以直接 `break`，循环退出时会取消 Turn。

### 第五步：继续同一 Session

从 `Turn.result.sessionId`、`turn.sessionId`，或由事件中的 `sessionId` 取出会话 id，再用 `mcode.resumeThread(sessionId, options)` 创建新 Thread，继续提问。

### 第六步：处理失败

`run()` 失败时应捕获：

- `MCodeNotFoundError`：CLI 未找到。
- `MCodeVersionError`：版本太低。
- `MCodeProtocolError`：CLI 输出不符合 JSONL 协议。
- `MCodeRunError`：Turn 结果为 `failed`、`timeout`、`limit_exceeded` 等非成功状态。
- `MCodeAbortError`：被信号取消。
- `ThreadBusyError`：同一 Thread 并发调用。

`runStreamed()` 中 `turn.failed` 是普通事件；只有协议或进程层面的故障才抛异常。

**章节来源**
- [thread.ts:60-130](file://packages/code-sdk/src/thread.ts#L60-L130)
- [types.ts:160-200](file://packages/code-sdk/src/types.ts#L160-L200)
- [errors.ts:24-200](file://packages/code-sdk/src/errors.ts#L24-L200)

## 常见问题排查

### 找不到 CLI

症状：抛出 `MCodeNotFoundError`。

可能原因：

1. 未安装 `@minimax-ai/code`。
2. `bin` 指向的文件不存在。
3. 未开启 `resolveFromCwd`，但项目中也没有合适的 `node_modules/.bin/mcode`。
4. `PATH` 中没有 `mcode`。
5. Windows `.cmd` / `.bat` 入口无法解析到 JS 入口。

排查建议：

- 先检查 `bin` 是否存在。
- 再确认 `resolveFromCwd` 是否符合部署环境的安全要求。
- 最后确认 `PATH`。
- 若 CLI 版本过低，应先查看 `MCodeVersionError`。
- 错误消息通常附带安装提示；也可直接参考 SDK 提供的 `MCODE_INSTALL_HINT`。

**章节来源**
- [cli-resolver.ts:53-120](file://packages/code-sdk/src/cli-resolver.ts#L53-L120)
- [cli-resolver.ts:151-169](file://packages/code-sdk/src/cli-resolver.ts#L151-L169)
- [errors.ts:139-152](file://packages/code-sdk/src/errors.ts#L139-L152)

### lightweight 无法 resume

症状：`resumeThread(id, { mode: 'lightweight' })` 抛出 `MCodeInvocationError`。

原因：`validateThreadOptions()` 在 `resuming` 为 `true` 时拒绝 `mode === 'lightweight'`。文档语义是轻量模式必须对应全新 Thread，不能恢复既有会话。

解决方案：

- 为新 Task 重新调用 `startThread({ mode: 'lightweight' })`。
- 对于需要上下文的历史对话，不要用 `lightweight` 模式继续。
- 若确需继续使用相同配置，请移除 `mode` 或改为 `standard`。

**章节来源**
- [args.ts:65-91](file://packages/code-sdk/src/args.ts#L65-L91)

### 超时未触发

症状：CLI 运行很久没有返回，也没有 `exec.completed`。

可能原因：

1. `runStreamed()` 没有开始消费事件，因此事件队列不会被驱动，CLI 也可能因输出管道未读而停滞。
2. 只传入了 `maxSteps` 而未传 `timeoutMs`。
3. SDK 的 backstop 时间是 `timeoutMs + backstopExtraMs`，不是 `timeoutMs`。
4. 进程已经退出，但 stderr 管道仍被子进程保持打开，此时处于 `exitDrainMs` 窗口。
5. Node 进程即将退出，但资源清理仍在 `exit` 钩子中同步执行。

解决方案：

- 始终消费 `events()`，或在不再需要时让它自然结束。
- 为 `timeoutMs` 设置明显小于 Node 计时器上限的值。
- 打印 stderr 与 `MCodeError.stderr` 尾部，查看 CLI 卡在哪里。
- 注意 `timeoutMs` 的上限由 `MAX_TIMEOUT_MS` 限制。

**章节来源**
- [exec-process.ts:20-44](file://packages/code-sdk/src/exec-process.ts#L20-L44)
- [exec-process.ts:134-172](file://packages/code-sdk/src/exec-process.ts#L134-L172)
- [args.ts:94-99](file://packages/code-sdk/src/args.ts#L94-L99)

### stream 已结束但没收到 exec.completed

症状：`run()` 抛出 `MCodeProtocolError`，描述为 mcode 结束但没有 `exec.completed`。

可能原因：

1. 进程启动失败，stdout 不可用。
2. CLI 崩溃，stdout 被关闭。
3. 输出管道损坏，exit code 对应 broken pipe。
4. 事件流遇到无法解析的 JSON。
5. `schemaVersion` 不受支持。
6. `exec.completed` 的 `result` 字段结构不完整。
7. `runStreamed()` 的回调抛出异常，导致内部解析链路中断。

排查建议：

- 打印 `MCodeError.stderr` 尾部，最大 64 KiB。
- 捕获 `MCodeProtocolError` 后再区分 JSON 解析、schema 与 result 结构问题。
- 若是 broken pipe，重点检查 CLI 是否在读取 stdin 前就退出了。

**章节来源**
- [thread.ts:66-76](file://packages/code-sdk/src/thread.ts#L66-L76)
- [protocol.ts:24-63](file://packages/code-sdk/src/protocol.ts#L24-L63)
- [errors.ts:130-152](file://packages/code-sdk/src/errors.ts#L130-L152)
- [exec-process.ts:172-223](file://packages/code-sdk/src/exec-process.ts#L172-L223)

### 多轮调用冲突时的重试策略

当业务代码快速调用 `thread.run()` 多次时，会出现 `ThreadBusyError`。推荐的稳定策略如下：

```mermaid
flowchart TD
    Start(["发送多轮调用"]) --> TryRun["await thread.run(prompt)"]
    TryRun --> Success{"成功？"}
    Success -->|"是"| NextTurn["继续下一轮"]
    Success -->|"否"| Classify{"错误类型"}
    Classify -->|"ThreadBusyError"| Retry["短暂延迟后重试或切换到新 Thread"]
    Classify -->|"MCodeNotFoundError"| Install["安装或修正 bin / PATH"]
    Classify -->|"MCodeVersionError"| Upgrade["升级 @minimax-ai/code"]
    Classify -->|"MCodeRunError"| Diagnose["检查 status、category、retryable"]
    Classify -->|"MCodeProtocolError"| CheckOutput["检查 stdout 和 stderr 尾"]
    Classify -->|"MCodeAbortError"| Cancel["视为正常取消"]
    NextTurn --> Resume["使用 resumeThread(id) 继续会话"]
    Retry --> TryRun
```

**图示来源**
- [errors.ts:118-200](file://packages/code-sdk/src/errors.ts#L118-L200)
- [args.ts:65-91](file://packages/code-sdk/src/args.ts#L65-L91)

具体实践建议：

1. 将 `MCodeError` 全部纳入日志与告警。
2. 对 `retryable` 为真的 `MCodeRunError` 做一次有限重试。
3. 对 `ThreadBusyError` 做指数退避重试，并限制最大重试次数。
4. 对 `MCodeNotFoundError` 与 `MCodeVersionError` 不做自动重试，改为向用户或运维报告。
5. 对 `MCodeProtocolError` 保留 stderr 尾部与触发轮次的 sessionId，便于复现。
6. 多轮对话统一使用 `resumeThread(thread.id)`，而不是复用同一 `Thread` 发起重叠调用。

**章节来源**
- [errors.ts:118-200](file://packages/code-sdk/src/errors.ts#L118-L200)
- [thread.ts:102-158](file://packages/code-sdk/src/thread.ts#L102-L158)

### 日志与诊断建议

生产使用建议：

- 为每个 `MCodeError` 打印 `name`、`message`、`sessionId`、`exitCode`、`status`、`category`、`code`、`retryable`。
- 保留 `stderr` 末尾最多 64 KiB。
- 对 `turn.failed` 也记录 `status`、`durationMs` 与 `error.message`。
- 对 `item.*` 事件统计总数，帮助发现大量重复快照或无限增量输出。
- 在 `runStreamed()` 外层打印每个事件的 `type`、`runId`、`sessionId`、`turnId` 与 `timestampMs`。
- 记录 `timeoutMs` 与实际 `durationMs` 差值，判断是否触发了 SDK backstop。
- 对于 `MCodeVersionError`，保留 CLI 实际版本号与 SDK 最小版本常量。

**章节来源**
- [errors.ts:24-117](file://packages/code-sdk/src/errors.ts#L24-L117)
- [types.ts:88-152](file://packages/code-sdk/src/types.ts#L88-L152)

## 结论

`MCode` 与 `Thread` 的设计围绕“单次 Turn 一个进程、长期会话靠 sessionId 延续”展开。`MCode` 负责进程级的 CLI 解析与版本检查，`Thread` 负责单次执行的参数准备、事件消费和资源释放。

使用时最需要把握的原则是：

1. 用 `startThread()` 创建新会话，用 `resumeThread(thread.id)` 继续历史会话。
2. 用 `thread.id` 获取最近一次已知的会话标识，但它只在事件到达后才更新。
3. 使用 `run()` 获得简单阻塞语义；使用 `runStreamed()` 获得完整事件流。
4. `turn.failed` 是普通事件，不应该当作 JavaScript 异常处理。
5. 中断 `events()` 会取消 Turn 并等待 CLI 退出。
6. 同 `Thread` 不允许并发 Turn；再次调用会抛出 `ThreadBusyError`。
7. CLI 查找默认不扫描工作目录，应避免对未信任目录使用 `resolveFromCwd`。
8. 数据目录通过 `dataDir` 传入，并以 `MINIMAX_DATA_DIR` 暴露给 CLI。
9. 临时系统提示文件使用 `tmpdir()/mcode-sdk-*` 和 `0o600`，进程退出时会递归删除。
10. 超时、中断和管道耗尽都有明确的预算时间，诊断时应结合 stderr 与事件时间戳。

[无需来源，该部分为总结性内容]