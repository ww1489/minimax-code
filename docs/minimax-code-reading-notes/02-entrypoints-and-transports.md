# 02 这些模块真的是通过网络互相调用吗？

[返回目录](README.md) · [上一章](01-architecture.md) · [下一章](03-pi-runtime.md)

**一句话：“交给宿主、再交给 pi”主要是同进程函数调用，不是每一步都发 HTTP 请求。**

```mermaid
flowchart TD
    A["脚本与 Code SDK"]
    B["IDE"]
    subgraph local ["mcode 同一进程"]
        C["终端界面"]
        D["exec 入口"]
        E["ACP 入口"]
        F["本地宿主"]
        G["pi 库"]
        H["本机工具"]
        C -->|函数调用| F
        D -->|函数调用| F
        E -->|函数调用| F
        F -->|函数调用| G
        G -->|调用宿主工具| H
    end
    A -->|标准输入输出| D
    B -->|标准输入输出 JSON-RPC| E
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

图中三种入口是不同启动方式的对照，不表示一次启动会同时启用它们。SDK 场景里的边界框，就是它启动的 mcode 子进程；pi 始终在里面，不是独立服务。

---

## 先看进程边界，再看通信方式

| 连接 | 进程关系 | 通道 | 数据或协议 |
| --- | --- | --- | --- |
| 终端界面 → 宿主 → pi | 默认同进程 | 函数、Promise、事件回调 | 内存中的参数与结果 |
| Code SDK → exec | 父子进程 | 标准输入、输出、错误管道 | 任务 JSON、事件 JSONL、诊断 |
| IDE → ACP 入口 | 跨进程 | 标准输入输出 | 按行分隔的 JSON-RPC |
| 默认 MiniMax 模型请求 | 本机 → 远端服务 | HTTPS | SSE 流式响应 |
| 本地 MCP | 本机子进程 | 标准输入输出 | MCP 消息 |
| 远端 MCP | 本机 → 远端服务 | Streamable HTTP；旧式 HTTP/SSE | MCP 消息 |
| CLI → 本地 Chrome | 本机跨进程 | WebSocket | CDP 控制消息 |
| 宿主 → 本地磁盘 | 直接访问文件 | 文件读写 | SQLite、会话消息文件 |

你直接启动 mcode 聊天时，终端界面和宿主默认就在同一个进程里。执行可能需要等待，但 **Promise 和事件回调不等于网络通信**。

同样，代码名字里有 service，也不代表它监听了 HTTP 端口。

### 工具在进程内，不代表它干的活也都在进程内

假设模型要求执行测试。pi 调用 MiniMax Code 的 Bash 工具，这一步可以是同进程函数调用；但 Bash 工具真正执行命令时，可以启动 shell 和测试程序的子进程。前一句说的是“谁调用谁”，后一句说的是“命令在哪里运行”，两者并不矛盾。

浏览器也一样。浏览器工具本身是 mcode 里的函数，但网页运行在 Chrome 进程中。工具通过 WebSocket 发送 CDP 控制消息，让 Chrome 导航、点击或执行脚本，再取得结果。不能因为工具代码在本地模块里，就把 Chrome 也算进 mcode 进程。

| 场景 | pi 怎样调用工具 | 工具怎样完成工作 |
| --- | --- | --- |
| 读普通文件 | 调用宿主提供的 Read 实现 | 经文件系统接口读文件，不需要另起一个文件服务 |
| 运行测试 | 调用宿主提供的 Bash 实现 | 可以启动子进程，收集其输出和退出状态 |
| 操作网页 | 调用宿主提供的浏览器工具 | CLI 本地路径经 WebSocket 控制另一个 Chrome 进程 |

因此，图上的“pi → 工具”只说明调用关系，不能代替工具内部的进程边界。**工具是本地模块，不代表它执行的动作始终在本进程内。**

---

## 脚本和 IDE 怎样把任务交进去？

### SDK：输入一份 JSON，输出一串事件

假设你写了一个 Python 程序，批量提交代码检查任务。Python 程序已经是一个进程，MiniMax Code SDK 在这个父进程里使用，并启动 `mcode exec` 子进程执行任务。

这不是把 pi 塞进你的 Python 程序。SDK 是客户端，真正的本地宿主和 pi 执行循环在 mcode 子进程里。Python SDK 的说明还明确指出：每轮任务启动一个新的 `mcode exec`，用会话标识续接原会话。因此，续聊不要求某个子进程或 Agent 对象永久存活。

两个进程不能直接调用对方内存里的普通函数，所以通过启动时接好的管道传数据，而不是调用 HTTP 接口。

| 通道 | 方向 | 传什么 |
| --- | --- | --- |
| 标准输入 `stdin` | SDK → mcode | 任务：JSON 文档 |
| 标准输出 `stdout` | mcode → SDK | 事件：JSONL，每行一个 |
| 标准错误 `stderr` | mcode → SDK | 诊断信息 |

TypeScript SDK 发送任务时，有这样一行实际代码：

```ts
stdin.end(JSON.stringify({ prompt: this.options.prompt }));
```

它把任务整理成 JSON，写入子进程后关闭这次输入。返回方向则按行读取，每行解析一个事件：**输入 JSON 文档，输出 JSONL 事件流，两者不对称。**

命令行参数负责选择模式、工作目录和会话等选项，不能说所有任务内容都放在命令行参数里。

也别混淆两种“使用 SDK”：MiniMax Code 使用 pi 是本进程调用库；你的 Python 或 TypeScript 程序使用 MiniMax Code SDK，当前是启动子进程。

### ACP：也是入口，不是另一套 Agent 引擎

IDE 需要发起任务、接收进度，还可能处理取消和其他交互。ACP 为这些消息规定格式，当前 `mcode acp` 经标准输入输出传递按行分隔的 JSON-RPC 消息。

消息进入 mcode 后，仍接到本地宿主，并没有复制一套 Agent 引擎。

仓库还有 `code-acp` 启动器，可以再启动 mcode 并转接输入输出。**直接运行 `mcode acp` 时，不应多算启动器那一层进程。**

---

## 跨出 mcode 后，也不是同一种通道

### 模型：默认 MiniMax 是 HTTPS + SSE

本机可以读文件、执行命令，但模型答案来自模型服务。默认 MiniMax 路径发出 HTTPS 请求，再持续读取 SSE 响应。

SSE 可以理解为“同一个 HTTP 响应里，答案一段一段到达”，所以界面能够边生成边显示。

其他模型适配路径可能不同，例如可选的 Codex 路径可能使用 WebSocket。不能把这个选择套到默认 MiniMax 请求上。

### 三种“流”不能混在一起

“流式”只是说数据陆续到达，不代表使用同一种协议。模型回答分段到达、程序内部逐个传递事件、SDK 逐行接收 JSON，都可以被叫作流，但它们发生在不同边界上。

| 流 | 发生在哪里 | 流里是什么 |
| --- | --- | --- |
| 模型 SSE | 默认 MiniMax 模型服务与 mcode 之间的 HTTPS 响应 | 模型服务返回的流式片段，由模型适配层解析 |
| 内部异步流与事件回调 | mcode 进程内的 pi、适配层、宿主和入口之间 | 内存中的文字增量、工具状态和运行时事件 |
| exec JSONL | mcode 子进程的 stdout 管道与 SDK 之间 | 序列化后的事件，每行一个 JSON 对象 |

例如，模型通过 SSE 返回“调用 Read”的要求，pi 解析到工具调用后组织执行。工具开始、结束以及后续文字生成，会产生程序内部事件；适配层先转换事件，exec 入口再把对应输出写成 JSONL，SDK 才能按行读取。

所以 SDK 读到的不是模型 SSE 原文，内部异步流也不意味着 pi 和宿主之间又建立了一条网络连接。一次 exec 任务还可能包含多次模型请求，中间夹着工具执行，不能把整个 JSONL 事件流当成某一次模型响应。

### MCP：先分本地子进程和远端服务

假设你接入一个处理本地文件的 MCP Server：它可以是另一段本机程序，由宿主启动，经标准输入输出交换 MCP 消息。

远端 MCP 则需要网络请求，当前支持 Streamable HTTP，也保留旧式 HTTP/SSE 传输。因此，“调用 MCP 工具”并不对应一种固定物理通道。

**追踪边界：原笔记未发现 MCP 的 WebSocket transport，不应把它画成已确认路径。**

### Chrome：WebSocket 上传的是 CDP 控制消息

当你要求 Agent 打开页面、点击按钮或读取网页时，CLI 的本地浏览器路径会启动 Chrome，并建立 CDP 连接。CDP 是 Chrome 的控制协议。

当前实现先让 Chrome 选择可用调试端口，再读取它写出的 `DevToolsActivePort` 文件，最后建立 WebSocket 连接。连接中传递“导航到哪里”“执行什么操作”等控制消息。

**范围仅限 CLI 本地 Chrome。** Desktop 插件提供浏览器能力的其他路径，原笔记没有全部追踪。

### 磁盘：保存会话不是连接数据库服务器

宿主直接打开本地 SQLite 文件，也读写会话消息文件。这里没有另一个数据库服务进程在等网络请求。

架构图把“本地会话数据”单独画一块，是为了表示存储，不是声称它是一个服务。

---

## 这一章记住什么

先问“是不是同一个进程”，再问“通道是什么、传什么消息”。不要把函数调用、标准管道、模型网络请求和磁盘访问画成同一种箭头。

IPC 只是“进程间通信”的总称，socket 也太宽泛；要读懂实际架构，需要把通道和消息协议分别说清楚。

## 想顺着源码读

- [TUI 把宿主直接嵌入进程](../../packages/tui/src/runtime/embedded-host.ts#L75)
- [exec 复用本地 runtime](../../packages/tui/src/cli/run-exec-command.ts#L52)
- [SDK 启动子进程](../../packages/code-sdk/src/exec-process.ts#L139)与[发送输入、读取事件](../../packages/code-sdk/src/exec-process.ts#L245)
- [Python SDK 每轮启动进程并续接会话](../../packages/code-sdk-python/src/minimax_code/thread.py#L1)
- [Bash 直接前台执行组件](../../packages/agent-tools/src/core-tools/pi-bash.ts#L34)与[宿主接入子进程环境及输出控制](../../packages/agent-tools/src/core-tools/bash-tool.ts#L335)
- [进程内订阅 pi 事件](../../packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L223)与[转换、投递运行时事件](../../packages/agent-core/src/pi-turn-runner/events.ts#L656)
- [ACP 的标准输入输出连接](../../packages/tui/src/acp/stdio.ts#L20)与[启动器桥接](../../packages/code-acp/acp.js#L872)
- [生产模型默认接口](../../packages/local-runtime-v2/src/infra/config/model-catalog.ts#L8)与[流式请求](../../third_party/pi-mono/packages/ai/src/providers/anthropic.ts#L602)
- [MCP 挑选通信方式](../../packages/agent-modules/mcp/src/runtime/transport/factory.ts#L16)
- [Chrome 的端点发现](../../packages/tui/src/runtime/browser/headless-chrome-transport.ts#L82)与[WebSocket 连接](../../packages/tui/src/runtime/browser/headless-cdp-connection.ts#L64)
- [直接打开本地数据库](../../packages/local-runtime-v2/src/infra/db/client.ts#L186)

[下一章：pi 到底替 MiniMax Code 做了什么？](03-pi-runtime.md)
