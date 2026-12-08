# TypeScript SDK 参考

<cite>
**本文引用的文件**
- [index.ts](file://packages/code-sdk/src/index.ts)
- [mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [thread.ts](file://packages/code-sdk/src/thread.ts)
- [errors.ts](file://packages/code-sdk/src/errors.ts)
- [types.ts](file://packages/code-sdk/src/types.ts)
- [items.ts](file://packages/code-sdk/src/items.ts)
- [args.ts](file://packages/code-sdk/src/args.ts)
- [cli-resolver.ts](file://packages/code-sdk/src/cli-resolver.ts)
- [project-bin.ts](file://packages/code-sdk/src/project-bin.ts)
- [protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [exec-process.ts](file://packages/code-sdk/src/exec-process.ts)
- [version.ts](file://packages/code-sdk/src/version.ts)
- [package.json](file://packages/code-sdk/package.json)
- [tsconfig.json](file://packages/code-sdk/tsconfig.json)
- [README.md](file://packages/code-sdk/README.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [公共 API 详细参考](#公共-api-详细参考)
6. [参数与类型约束](#参数与类型约束)
7. [协议与进程执行](#协议与进程执行)
8. [依赖与兼容性边界](#依赖与兼容性边界)
9. [错误语义与常见问题排查](#错误语义与常见问题排查)
10. [性能考虑](#性能考虑)
11. [结论](#结论)

## 简介

`@minimax-ai/code-sdk` 是一个在 Node.js 中以编程方式驱动本地 MiniMax Code 代理的 TypeScript SDK。它不直接调用运行期内部接口，而是启动 `mcode exec --output-format stream-json` 子进程，通过标准输入的 JSONL 输出进行双向交互，并把结果归一化为 `MCode` 和 `Thread` 两类公开对象。

SDK 的职责包括：定位并校验 CLI、构建 `mcode exec` 命令行、维护会话、将事件流聚合为消息、工具调用和推理项、处理超时与取消、把进程退出码映射到结构化错误，并在调用链结束后清理临时文件和子进程。

## 项目结构

源码集中在 `packages/code-sdk/src`，每个模块承担清晰职责：

| 模块 | 责任 |
| --- | --- |
| `index.ts` | 导出 `MCode`、`Thread`、全部错误类、`MAX_TIMEOUT_MS`、`MIN_CLI_VERSION` 和所有类型 |
| `mcode.ts` | 客户端入口；缓存 CLI 解析和版本检查，负责创建或恢复线程 |
| `thread.ts` | 会话封装；验证输入、管理占用锁、启动进程、聚合 `run()` 与 `runStreamed()` |
| `exec-process.ts` | 子进程生命周期、JSONL 行读取、事件队列、取消、超时兜底和资源释放 |
| `protocol.ts` | 单行协议校验、`schemaVersion` 检查与结果合法性断言 |
| `items.ts` | 把 `item.started/updated/completed` 合并成按 `id` 去重的最终项 |
| `args.ts` | 构建 CLI 参数字典、校验 Thread/Run 选项、定义最大超时 |
| `cli-resolver.ts` | 定位 CLI：显式路径 → SDK 旁包 → 工作目录项目 → PATH；生成启动命令 |
| `project-bin.ts` | 向上查找 `node_modules/.bin/mcode`，解析 `.cmd` / shell shim 与安装器指针 |
| `version.ts` | 执行 `--version`，解析并比较最小版本 |
| `errors.ts` | 错误基类、业务子类、退出色表以及结果到异常的转换函数 |
| `types.ts` | 面向发布包的协议类型定义 |

```mermaid
graph TB
    Index["index.ts<br/>公共入口"]
    MCode["mcode.ts<br/>MCode 客户端"]
    Thread["thread.ts<br/>Thread 会话"]
    Args["args.ts<br/>参数构建与校验"]
    Resolver["cli-resolver.ts<br/>CLI 定位"]
    ProjectBin["project-bin.ts<br/>项目本地二进制定位"]
    Version["version.ts<br/>版本校验"]
    Exec["exec-process.ts<br/>子进程与事件流"]
    Protocol["protocol.ts<br/>协议解析"]
    Items["items.ts<br/>项聚合"]
    Errors["errors.ts<br/>错误类与转换"]
    Types["types.ts<br/>类型定义"]

    Index --> MCode
    Index --> Thread
    Index --> Errors
    Index --> Args
    MCode --> Resolver
    MCode --> Version
    MCode --> Thread
    MCode --> Args
    Thread --> Args
    Thread --> Items
    Thread --> Exec
    Exec --> Protocol
    Exec --> Errors
    Resolver --> ProjectBin
    Resolver --> Errors
    Items --> Types
    Exec --> Types
    Thread --> Types
    Args --> Types
```

**图表来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [project-bin.ts:1-143](file://packages/code-sdk/src/project-bin.ts#L1-L143)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)
- [args.ts:1-99](file://packages/code-sdk/src/args.ts#L1-L99)
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)

**本节来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)
- [thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)
- [exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)
- [project-bin.ts:1-143](file://packages/code-sdk/src/project-bin.ts#L1-L143)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)
- [args.ts:1-99](file://packages/code-sdk/src/args.ts#L1-L99)
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)

## 核心组件

### MCode 客户端

`MCode` 是包的顶层入口。构造时保存选项并搭建一个抽象的 `ThreadHost`，其中 `prepareCli` 只在首次使用时解析并缓存 CLI，随后完成 `--version` 兼容性校验；`childEnv` 负责注入数据目录环境。

构造函数不会立即执行任何外部操作，只有 `startThread` 或 `resumeThread` 之后实际运行的第一个 Turn 才会触发 CLI 定位和版本检查。如果初始定位失败，异常被暂存并把内部 Promise 重置为空，这样后续重试可以成功。

| 成员 | 参数说明 | 返回值 | 异步性 |
| --- | --- | --- | --- |
| `constructor(options?)` | `MCodeOptions`，默认空对象 | 新 `MCode` 实例 | 同步 |
| `startThread(options?)` | `ThreadOptions`，默认空对象；新建会话，首个 Turn 才真正创建 Session | `Thread` | 同步 |
| `resumeThread(id, options?)` | 非空字符串 id；`ThreadOptions`，默认空对象；恢复已有会话 | `Thread` | 同步 |
| `options.bin` | 明确的可执行文件或脚本路径，跳过包与 PATH 查找 | — | — |
| `options.resolveFromCwd` | 是否在工作目录中查找 CLI | — | — |
| `options.dataDir` | 作为 `MINIMAX_DATA_DIR` 传入子进程 | — | — |
| `options.env` | 替换而非合并子进程环境 | — | — |
| `options.configPath` | 传给 CLI 的运行时配置文件 | — | — |

`resumeThread` 会在 id 不是字符串或为空时立即抛出 `MCodeInvocationError`；否则会把 id 去掉首尾空白后交给 `Thread`。

```mermaid
classDiagram
    class MCode {
        -Promise~ResolvedCli~ cli
        -ThreadHost host
        +constructor(options)
        +startThread(options) Thread
        +resumeThread(id, options) Thread
        -childEnv() Record
        -prepareCli() Promise~ResolvedCli~
    }

    class Thread {
        -string sessionId
        -boolean busy
        +id string
        +run(input, options) Promise~Turn~
        +runStreamed(input, options) Promise~StreamedTurn~
        -stream(started) AsyncGenerator
        -start(input, options) Promise~StartedTurn~
    }

    class ThreadHost {
        <<interface>>
        +configPath string
        +childEnv() Record
        +prepareCli() Promise~ResolvedCli~
    }

    MCode --> Thread : "创建"
    Thread --> ThreadHost : "依赖"
```

**图表来源**
- [mcode.ts:13-61](file://packages/code-sdk/src/mcode.ts#L13-L61)
- [thread.ts:14-24](file://packages/code-sdk/src/thread.ts#L14-L24)
- [thread.ts:25-189](file://packages/code-sdk/src/thread.ts#L25-L189)

**本节来源**
- [mcode.ts:13-61](file://packages/code-sdk/src/mcode.ts#L13-L61)
- [thread.ts:1-30](file://packages/code-sdk/src/thread.ts#L1-L30)

### Thread 会话

`Thread` 持有 Session id，但不在构造函数中请求远程状态。每次 `run` 都会创建一个 `mcode exec` 进程，并通过 `--session` 继续同一 Session；`run()` 会等待 `exec.completed` 并将非成功结果转为异常。

| 方法 | 参数校验 | 超时策略 | 取消语义 | 返回类型 | 异常行为 |
| --- | --- | --- | --- | --- | --- |
| `run(input, options?)` | `input` 必须是字符串，否则抛 `TypeError` | 调用端设置 `timeoutMs` 或 SDK 兜底超时 | 进入开始前检测 `signal.aborted`，立即抛 `MCodeAbortError` | `Promise<Turn>` | 非成功结束、找不到 `exec.completed`、进程错误或协议错误均拒绝 |
| `runStreamed(input, options?)` | 同上 | 同上 | 同上；迭代提前中断也会取消进程 | `Promise<StreamedTurn>` | 仅对进程或协议错误拒绝；`turn.failed` 是普通事件 |
| `id` | 属性访问 | — | — | `string \| null` | 无；首个事件到达后才可能变为具体值 |

线程在同一时刻只允许一个 Turn。若另一个 Turn 已启动，后续 `run` 或 `runStreamed` 抛 `ThreadBusyError`。即使调用方没有消费流，`runStreamed` 仍会启动进程，因为析构时会释放资源；未消费的迭代者在停止后也会调用 `interrupt()`。

**本节来源**
- [thread.ts:25-189](file://packages/code-sdk/src/thread.ts#L25-L189)

## 架构总览

从应用代码到 CLI 进程的完整调用链路如下。

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Client as "MCode"
    participant Thread as "Thread"
    participant Resolver as "cli-resolver"
    participant Process as "ExecProcess"
    participant CLI as "mcode exec"

    App->>Client: "new MCode(options)"
    Client->>Client: "准备 ThreadHost"
    App->>Client: "startThread()/resumeThread()"
    Client->>Thread: "创建线程"
    App->>Thread: "run()"
    Thread->>Thread: "validateRunOptions() 与 AbortSignal 检查"
    Thread->>Resolver: "prepareCli()"
    Resolver->>Resolver: "可选执行 --version 兼容性检查"
    Thread->>Process: "spawn mcode exec"
    Process->>CLI: "写入 prompt"
    CLI-->>Process: "JSONL stdout 事件"
    Process->>Thread: "onEvent 聚合 item"
    Thread->>App: "events() 依次产出事件"
    CLI-->>Process: "exec.completed"
    Process-->>Thread: "event 完成"
    Thread-->>App: "resolved Turn"
```

**图表来源**
- [mcode.ts:22-61](file://packages/code-sdk/src/mcode.ts#L22-L61)
- [thread.ts:47-149](file://packages/code-sdk/src/thread.ts#L47-L149)
- [exec-process.ts:102-200](file://packages/code-sdk/src/exec-process.ts#L102-L200)
- [cli-resolver.ts:63-121](file://packages/code-sdk/src/cli-resolver.ts#L63-L121)
- [version.ts:79-117](file://packages/code-sdk/src/version.ts#L79-L117)

## 公共 API 详细参考

### 导出清单

`index.ts` 导出的不只是两个类，还包括错误体系、协议常量、类型声明和参数常量。

| 导出名 | 来源 | 用途 |
| --- | --- | --- |
| `MCode` | `mcode.ts` | 客户端入口 |
| `Thread` | `thread.ts` | 会话与 Turn |
| `MCodeError` | `errors.ts` | 所有 SDK 异常基类 |
| `MCodeInvocationError` | `errors.ts` | 调用方非法参数或 CLI 拒绝参数 |
| `MCodeRunError` | `errors.ts` | 非成功的 Turn 完成结果 |
| `MCodeAbortError` | `errors.ts` | 主动或被动取消 |
| `MCodeProtocolError` | `errors.ts` | 输出不是合法 JSONL 或管道断裂 |
| `MCodeNotFoundError` | `errors.ts` | 无法定位 CLI |
| `MCodeVersionError` | `errors.ts` | CLI 太旧、版本读不到或不兼容 |
| `ThreadBusyError` | `errors.ts` | 线程正在运行另一个 Turn |
| `MCODE_EXEC_EXIT_CODES` | `errors.ts` | 各退出码常量 |
| `MAX_TIMEOUT_MS` | `args.ts` | Node.js 定时器安全上限减回保底余量 |
| `MIN_CLI_VERSION` | `version.ts` | 最低要求的 CLI 版本 |
| 全部类型 | `types.ts` | `ExecResult`、`ExecItem`、`ThreadEvent`、`ThreadItem`、`Turn` 等 |

**本节来源**
- [index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)

### Thread 基本用法

以下示例展示如何创建客户端、启动线程、发送提示、消费流并最终清理。为避免泄露实现细节，这里以步骤形式给出可执行的 API 顺序，具体字段请对照 `types.ts` 与参数表。

1. 引入 `MCode`。
2. 调用 `new MCode(options)`。
3. 调用 `mcode.startThread(threadOptions)` 或 `mcode.resumeThread(id, threadOptions)`。
4. 调用 `await thread.run(prompt, runOptions)` 获取一次性结果。
5. 也可调用 `const { events } = await thread.runStreamed(prompt, runOptions)`，再使用 `for await (const event of events)` 逐个消费。
6. 对于 `item.*` 事件，可使用 `ThreadItem` 类型，其 `incomplete` 标志表示 `item.completed` 尚未到达。
7. 当 `event.type === 'exec.completed'` 时，可拿到完整 `ExecResult`。
8. 如果 `run()` 对应状态不是 `succeeded`，会抛出 `MCodeRunError`。
9. 应用应当记录 `thread.id`，以便未来用 `resumeThread` 继续同一会话。
10. 进程、临时文件和事件队列由 SDK 在完成或提前退出后自动释放；无需手动关闭 `Thread`。

**本节来源**
- [mcode.ts:22-53](file://packages/code-sdk/src/mcode.ts#L22-L53)
- [thread.ts:47-149](file://packages/code-sdk/src/thread.ts#L47-L149)
- [items.ts:11-74](file://packages/code-sdk/src/items.ts#L11-L74)
- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)

## 参数与类型约束

### ThreadOptions 校验规则

`validateThreadOptions` 在 `startThread` 和 `resumeThread` 中被调用。第二次调用时使用恢复模式标记。

| 字段 | 有效值 | 校验行为 |
| --- | --- | --- |
| `permission` | `smart`、`full`、`off` | 非法时抛 `MCodeInvocationError` |
| `mode` | `standard`、`lightweight` | 非法时抛 `MCodeInvocationError` |
| `mode` 在恢复模式下 | 不允许 `lightweight` | 抛 `MCodeInvocationError` |
| `promptMode` | `tui`、`coding`、`work` | 非法时抛 `MCodeInvocationError` |
| `cwd` | 任意路径 | 传入 `--cwd`，默认宿主工作目录 |
| `model`、`effort` | 字符串 | 透传到 `--model` 与 `--effort` |
| `systemPrompt` | 字符串 | 写入权限为 `0o600` 的临时文件 |
| `appendSystemPrompt` | 字符串 | 写入另一个临时文件 |
| `files` | 字符串数组 | 每个追加一个 `--file` |
| `timeoutMs` | 正整数且不大于 `MAX_TIMEOUT_MS` | 传为 `--timeout <n>ms` |
| `maxSteps` | 正整数 | 传为 `--max-steps` |

`validateRunOptions` 同时检查 `timeoutMs` 和 `maxSteps` 是否为安全整数且大于零；超上限的 `timeoutMs` 同样使用 `MCodeInvocationError`。

**本节来源**
- [args.ts:20-99](file://packages/code-sdk/src/args.ts#L20-L99)
- [thread.ts:82-117](file://packages/code-sdk/src/thread.ts#L82-L117)

### RunOptions 的超时与取消

`timeoutMs` 有双重保护：

1. 它被转换为 CLI 侧的 `--timeout`。
2. SDK 启动一个更晚触发的兜底计时器，触发时间为 `timeoutMs + backstopExtraMs`，即 60 秒关闭预算加上 30 秒启动松弛时间。

若 CLI 未能在 SDK 强制终止前自行退出，会被 SIGKILL。`backstopExtraMs` 来自 `processTimings.backstopExtraMs`，测试可以改写该对象以缩短等待时间。

`signal` 在进入流程前、解析 CLI 后、写入系统提示文件后都会被检查；信号已在之前被触发时，统一抛出 `MCodeAbortError`。

**本节来源**
- [thread.ts:88-149](file://packages/code-sdk/src/thread.ts#L88-L149)
- [exec-process.ts:36-85](file://packages/code-sdk/src/exec-process.ts#L36-L85)
- [exec-process.ts:129-152](file://packages/code-sdk/src/exec-process.ts#L129-L152)
- [args.ts:92-99](file://packages/code-sdk/src/args.ts#L92-L99)

### Item 模型

`ItemAccumulator` 把 CLI 发来的 `item.started`、`item.updated`、`item.completed` 按 `id` 合并：

- 文本增量会累加，但完整内容会覆盖增量。
- 没有 `contentDelta` 的完整快照会被序列化去重，避免重复提交相同 snapshot。
- 已知类型为 `agent_message`、`reasoning`、`tool_call`；未知事件保持流式传递但不出现在 `items()` 结果中。
- 若 Run 结束时某条 item 缺少 `item.completed`，结果中的该项包含 `incomplete: true`。

```mermaid
flowchart TD
    Start["收到 item 事件"] --> Kind{"是 item.started 或 updated 或 completed？"}
    Kind -->|否| Drop["丢弃并继续消费"]
    Kind -->|是| Snapshot{"是否有 contentDelta？"}
    Snapshot -->|否| BuildSnapshot["序列化完整 item"]
    Snapshot -->|是| DeltaText["追加 contentDelta"]
    BuildSnapshot --> Dedup{"与上一条未完成的快照相同？"}
    Dedup -->|是| Drop
    Dedup -->|否| Merge["按 id 合并 state"]
    DeltaText --> Merge
    Merge --> Complete{"事件是 item.completed？"}
    Complete -->|是| MarkComplete["标记完成"]
    Complete -->|否| KeepOpen["保持未完成"]
    MarkComplete --> Done["更新 text、toolCall 与快照"]
    KeepOpen --> Done
    Done --> End["可进入 items()"]
```

**图表来源**
- [items.ts:11-74](file://packages/code-sdk/src/items.ts#L11-L74)

**本节来源**
- [items.ts:1-74](file://packages/code-sdk/src/items.ts#L1-L74)

## 协议与进程执行

### 协议常量与消息格式

`parseEventLine` 是 CLI 输出的第一道关口：

- 空行返回 `undefined`。
- 非 JSON 抛出 `MCodeProtocolError`。
- 非对象抛出 `MCodeProtocolError`。
- `schemaVersion` 必须等于当前支持的 `SUPPORTED_SCHEMA_VERSION`，否则抛出 `MCodeVersionError`。
- 必须包含字符串类型的 `type` 和 `sessionId`。
- `item.*` 事件必须带有包含字符串 `id` 和 `type` 的 `item`。
- `exec.completed` 必须带有满足 schemaVersion、status、sessionId、turnId 的对象 `result`。

协议层不关心新增的字段或未来未知的 `event.type`，因此 SDK 可以向前兼容更高版本的扩展字段。

**本节来源**
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [types.ts:1-232](file://packages/code-sdk/src/types.ts#L1-L232)

### 进程执行模型

`ExecProcess` 是事件流的底层载体。它使用 `shell: false` 与三个 pipe 启动进程，并把 stdio 上的逐行文本交给 `parseEventLine`。

关键时序特征：

| 阶段 | 行为 |
| --- | --- |
| 构造 | 立即 spawn，注册 `'error'`，附加事件读取 |
| 事件就绪 | 推入队列为下一次 `events()` 消费准备 |
| 消费者暂停 | `events()` 挂起 Promise，直到有新事件或进程结束 |
| 消费者提前跳出 | `finally` 块触发 `interrupt()`，而不是让 CLI 继续运行 |
| 取消信号 | SIGTERM → 等待 `cancelGraceMs` → SIGKILL |
| CLI 超时 | 兜底计时器在 `timeoutMs + backstopExtraMs` 后 SIGKILL |
| 正常结束 | 先保留最多 64 KiB 的 stderr，再按退出色映射 |
| 无结果结束 | 使用 `errorForExit` 生成 `MCodeInvocationError`、`MCodeAbortError`、`MCodeProtocolError` 或 `MCodeRunError` |
| 进程退出后 | 还会继续读管道 `exitDrainMs`，防止继承管道的后代无限阻塞 |

```mermaid
flowchart TD
    Spawn["spawn mcode exec"] --> Attach["读取 stdout/stderr 并按行解析"]
    Attach --> Parse{"是否合法协议事件？"}
    Parse -->|否| ProtocolError["记录 stderr 尾部并抛出 MCodeProtocolError"]
    Parse -->|是| Enqueue["放入事件队列"]
    Enqueue --> Consumer{"events() 是否正在消费？"}
    Consumer -->|是| Yield["产出一个 ThreadEvent"]
    Consumer -->|否| Wake["唤醒消费循环"]
    Yield --> More{"还有事件吗？"}
    More -->|是| Consumer
    More -->|否| Exit{"进程已结束？"}
    Exit -->|否| Sleep["等待下一个事件或结束"]
    Exit -->|是| Finish["释放资源"]
    Sleep --> Consumer
```

**图表来源**
- [exec-process.ts:102-200](file://packages/code-sdk/src/exec-process.ts#L102-L200)
- [exec-process.ts:200-230](file://packages/code-sdk/src/exec-process.ts#L200-L230)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

**本节来源**
- [exec-process.ts:1-200](file://packages/code-sdk/src/exec-process.ts#L1-L200)
- [protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)
- [thread.ts:103-149](file://packages/code-sdk/src/thread.ts#L103-L149)

## 依赖与兼容性边界

### Node.js 版本约束

`package.json` 使用 `engines` 声明支持范围：

| 条件 | 含义 |
| --- | --- |
| `>=22.19 <23` | 第 22 次大版本的后继补丁分支 |
| `>=24.2 <27` | 第 24 次大版本及其近期后继版本的前缀 |

SDK 本身无任何运行时 `dependencies`，只使用 Node.js 内置模块：`fs/promises`、`os`、`path`、`child_process`、`readline`、`module`、`fs`。类型与配置来自 `tsconfig.json`，编译输出为 ESM，目标目录为 `dist`。

### ESM 与 CJS 兼容性

`package.json` 中 `"type": "module"`，`exports` 同时暴露 `import` 与 `default`。官方 README 指出：Node.js 在受支持范围内都能通过 `require('esm')` 加载 ES 模块，因此 CommonJS 仍可 `require()`。不过，由于源码直接使用 `import.meta.url`，最佳实践仍是采用 ESM 或支持动态导入的方式集成。

```mermaid
graph TB
    Package["package.json<br/>type=module"]
    Exports["exports<br/>import/default"]
    TSConfig["tsconfig.json<br/>outDir=dist"]
    Dist["dist/index.js<br/>ESM"]
    CJS["CommonJS 调用方"]
    ESM["ESM 调用方"]

    ESM --> Dist
    CJS --> Exports
    Exports --> Dist
    TSConfig --> Dist
```

**图表来源**
- [package.json:1-68](file://packages/code-sdk/package.json#L1-L68)
- [tsconfig.json:1-10](file://packages/code-sdk/tsconfig.json#L1-L10)
- [cli-resolver.ts:134-137](file://packages/code-sdk/src/cli-resolver.ts#L134-L137)

**本节来源**
- [package.json:1-68](file://packages/code-sdk/package.json#L1-L68)
- [tsconfig.json:1-10](file://packages/code-sdk/tsconfig.json#L1-L10)
- [cli-resolver.ts:1-200](file://packages/code-sdk/src/cli-resolver.ts#L1-L200)

## 错误语义与常见问题排查

### MCodeError 子类分支

| 异常 | name | 典型原因 | 重要字段 |
| --- | --- | --- | --- |
| `MCodeError` | `MCodeError` | 基类 | `exitCode`、`signal`、`stderr`、`cause`、`sessionId` |
| `MCodeInvocationError` | `MCodeInvocationError` | SDK 或 CLI 拒绝调用 | 与基类相同 |
| `MCodeRunError` | `MCodeRunError` | `status` 不是 `succeeded` | `status`、`category`、`code`、`retryable`、`result`、`items`、`sessionId` |
| `MCodeAbortError` | `AbortError` | `AbortSignal`、CLI 返回取消 | `result`、`items`、`sessionId` |
| `MCodeProtocolError` | `MCodeProtocolError` | 输出不是 JSON、字段缺失或 schema 不支持 | 与基类相同 |
| `MCodeNotFoundError` | `MCodeNotFoundError` | CLI 不可用 | 带 `installCommand`，除非显式关闭安装提示 |
| `MCodeVersionError` | `MCodeVersionError` | 版本太旧、读不出版本、`--version` 失败 | `version` |
| `ThreadBusyError` | `ThreadBusyError` | 并发调用同一 Thread | 不含额外字段 |

### 退出码映射

`MCODE_EXEC_EXIT_CODES` 把 CLI 的终端退出码与 SDK 错误分类对齐：

| 退出码 | 名称 | SDK 侧影响 |
| --- | --- | --- |
| `0` | `success` | 若无 `exec.completed`，视为协议错误 |
| `2` | `invocation` | `MCodeInvocationError` |
| `3` | `config` | `MCodeRunError`，`failed`、`config` |
| `4` | `runtime` | `MCodeRunError`，`failed`、`runtime` |
| `6` | `timeout` | `MCodeRunError`，`timeout` |
| `7` | `limit` | `MCodeRunError`，`limit_exceeded` |
| `70` | `internal` | `MCodeRunError`，`failed`、`internal` |
| `130` | `cancelled` | `MCodeAbortError` |
| `141` | `brokenPipe` | `MCodeProtocolError` |

### 常见问题排查

#### 进程找不到

可能原因：

1. `bin` 指向的路径不存在。
2. `resolveFromCwd` 未开启，工作目录也没有可信的 `node_modules/.bin/mcode`。
3. `PATH` 中没有 `mcode`。
4. Windows 上找到 `.cmd` 但无法识别 JS entry。
5. 版本化安装器的 `current` 指针丢失或 release key 不匹配。

处理方式：

- 显式传入 `bin`，最好直接传入 CLI 的 JS entry。
- 仅在信任的工作目录下开启 `resolveFromCwd`。
- CI 中使用全局安装或 `bin`。
- 捕获 `MCodeNotFoundError`，并使用 `installCommand` 或 `version` 字段向用户呈现升级建议。

#### 认证失败

认证问题通常表现为 CLI 返回非成功退出码。SDK 会把它放进 `MCodeRunError.result.error` 与 `stderr` 尾部。排查要点：

1. 检查 `MCode.options.env` 是否完整保留了 `PATH`、凭证所在环境变量。
2. 注意 `env` 是**整体替换** `process.env`，而不是合并；漏传常用变量可能导致 CLI 无法读取凭据或 Node.js。
3. 查看 `error.stderr` 尾部（最多 64 KiB）和 `error.code`。
4. 若是 `status === 'failed'`，则检查 `category` 是否为 `config`、`runtime` 或 `internal`。
5. 若 `retryable` 为 `true`，上层可以考虑有限重试；其余情况优先解决凭据或配置。

#### stream 结束未触发

常见原因：

1. 调用 `runStreamed()` 但没有消费返回的 `events`。
2. 消费者提前 `break`，此时 `events()` 的 `finally` 会触发 `interrupt()`。
3. 主进程退出，而子进程仍有继承管道的后代保持管道打开。
4. CLI 已经崩溃但未写入 `exec.completed`。

SDK 保证：

- 未消费的流仍然运行到完成，并在完成后释放资源。
- 提前中断会发送 SIGTERM，随后根据 `cancelGraceMs` 发送 SIGKILL。
- 进程退出后还会读取管道最多 `exitDrainMs`。
- 未消费的 `runStreamed()` 也会在 `done` Promise 上触发清理。

排查建议：

- 确认 `runStreamed()` 返回的对象没有被回收。
- 始终遍历整个 async iterator，或使用 `try/finally` 确保最终完成。
- 记录 `event.sessionId`、`event.turnId` 以及 `stderr`。
- 若退出码为 `141`，关注网络或上游服务断开；为 `200` 之外的情况单独处理。

#### 退出码非零

排查流程：

1. 若异常是 `MCodeAbortError`，确认是否使用了 `AbortController`，或者 CLI 收到了 SIGTERM。
2. 若异常是 `MCodeRunError`，打印 `status`、`category`、`code`、`message`、`retryable` 和 `durationMs`。
3. 若异常是 `MCodeProtocolError`，说明 CLI 没有发出合法的 `exec.completed`。
4. 若异常是 `MCodeInvocationError`，检查 `--model`、`--permission`、`--prompt-mode`、`cwd`、`timeoutMs`、`maxSteps` 是否被正确构建。
5. 将 `stderr` 尾部保存到日志，但不要记录完整的 system prompt 或其他敏感临时文件内容。
6. 对可重试的非致命错误采用有限次数、可退避的重试，不要无条件循环重试。

```mermaid
stateDiagram-v2
    [*] --> 运行中
    运行中 --> 接收事件 : "stdout JSONL"
    接收事件 --> 运行中 : "item/turndone 事件"
    运行中 --> 已取消 : "signal 或 exit 130"
    运行中 --> 完成 : "exec.completed succeeded"
    运行中 --> 失败 : "exec.completed 非成功"
    运行中 --> 协议错误 : "输出非法或缺失结果"
    运行中 --> 进程错误 : "spawn error 或管道断裂"
    已取消 --> [*]
    完成 --> [*]
    失败 --> [*]
    协议错误 --> [*]
    进程错误 --> [*]
```

**图表来源**
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [thread.ts:47-149](file://packages/code-sdk/src/thread.ts#L47-L149)
- [exec-process.ts:102-230](file://packages/code-sdk/src/exec-process.ts#L102-L230)

**本节来源**
- [errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)
- [args.ts:20-99](file://packages/code-sdk/src/args.ts#L20-L99)
- [thread.ts:47-149](file://packages/code-sdk/src/thread.ts#L47-L149)
- [exec-process.ts:36-85](file://packages/code-sdk/src/exec-process.ts#L36-L85)

## 性能考虑

- **一个 Turn 一个进程**：SDK 不会复用同一个 `mcode exec` 进程，而是每次 Turn 重新 spawn。
- **CLI 定位只缓存一次**：`MCode` 内的 `cli` Promise 只解析一次；若初次失败，Promise 会被清空，从而允许下一次调用再次尝试。
- **事件队列缓冲**：未消费事件会被暂存在 `ExecProcess.queue` 中，以保证后台仍能推进清理逻辑。
- **超时由两端控制**：CLI 自身 `timeoutMs` 加上 SDK 的 `backstopExtraMs`，总共约 90 秒额外缓冲，适合长连接场景下的收尾开销。
- **临时文件及时删除**：含 `systemPrompt` 或 `appendSystemPrompt` 的 Turn 会创建临时文件，并在 Turn 完成后递归删除。
- **SIGTERM 优先**：取消时先优雅退出，再 SIGKILL，提高写出 `exec.completed` 的可能性。
- **stderr 限制采样**：只保留最近 64 KiB，避免日志膨胀。
- **内存增长风险**：长时间运行的程序应避免无限累积 `items`；应只记录必要的 `text`，或直接消费 `event.item`。

**本节来源**
- [mcode.ts:43-61](file://packages/code-sdk/src/mcode.ts#L43-L61)
- [thread.ts:79-149](file://packages/code-sdk/src/thread.ts#L79-L149)
- [exec-process.ts:36-85](file://packages/code-sdk/src/exec-process.ts#L36-L85)
- [exec-process.ts:88-101](file://packages/code-sdk/src/exec-process.ts#L88-L101)
- [items.ts:11-52](file://packages/code-sdk/src/items.ts#L11-L52)

## 结论

`@minimax-ai/code-sdk` 的设计目标是把本地 CLI 的行为收敛为稳定的面向对象 API：

- `MCode` 负责 CLI 定位与版本检查。
- `Thread` 负责会话语义、输入校验、占用来保证串行 Turn，以及成功结果的聚合。
- `ExecProcess` 负责子进程生命周期、协议校验、取消与超时兜底。
- `errors.ts` 提供清晰的错误分支和退出色表，使上层可以用类型判断替代字符串魔法值。
- `types.ts` 把 CLI 的事件与结果包装为可在 npm 发布的类型契约。
- 默认不包含任何第三方运行时依赖，仅依赖 Node.js 内置能力，并通过显式的 `engines` 与 peer dependency 限定兼容范围。

在使用时，优先选择 `runStreamed()` 配合逐步消费，便于前端渲染、限流与取消；在需要确定结果后再用 `run()`。遇到非成功状态时，应同时记录 `status`、`category`、`retryable`、`exitCode` 和 `stderr` 尾部，这是定位认证、配置、超时与协议故障的最有效信息。