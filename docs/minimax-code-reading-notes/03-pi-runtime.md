# 03 pi 到底替 MiniMax Code 做了什么？

[返回目录](README.md) · [上一章](02-entrypoints-and-transports.md) · [下一章](04-tool-registration.md)

**一句话：pi 负责反复请求模型、调用工具、回填结果；MiniMax Code 保留会话、工具和产品规则。**

> 继续这个任务：把超时时间从 30 秒改成 60 秒，再运行测试。

```mermaid
flowchart TD
    A["宿主准备本轮材料"]
    B["pi 请求模型"]
    C{"需要调用工具吗"}
    D["宿主检查与工具调用"]
    E["回填工具结果"]
    F["输出说明并结束"]
    A --> B
    B --> C
    C -->|是| D
    D -->|成功或错误| E
    E --> B
    C -->|否| F
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

模型通常不会一次请求就完成任务。它要先读文件，再决定具体修改，最后根据测试结果判断是否完成。每次得到工具结果，都可能再次请求模型。

## 在这个例子里，循环怎样推进？

| 阶段 | 模型可能提出的要求 | 回填给模型的材料 |
| --- | --- | --- |
| 读配置 | “先读一下配置文件” | 经宿主执行前检查后取得的内容 |
| 改文件 | “把超时值 30 改成 60” | 编辑结果 |
| 跑测试 | “运行测试” | 测试结果 |

哪个工具该调用、参数是什么，由模型提出；pi 负责组织执行、把结果放回上下文、继续请求模型。这套循环就在 pi 的 Agent 代码中，宿主没有完整重写一遍。

如果工具被拒绝或执行失败，返回的也可以是错误结果。模型随后可能解释失败、调整操作或结束，不是一定继续修改文件。宿主接入的取消和停止控制也可能提前结束执行，图中只画了常见的正常路径。

---

## 宿主先给 pi 一份本轮材料

实际代码会创建一个 pi `Agent`。下面摘出 `new Agent(...)` 的初始状态部分，不是完整构造参数：

```ts
initialState: {
	systemPrompt: turn.input.systemPrompt,
	model: turn.llm.model,
	thinkingLevel: turn.thinkingLevel,
	tools: turn.tools,
	messages: turn.initialMessages,
},
```

模型、工作规则、工具和历史，都由外面交进来。尤其是工具和历史：不是 pi 自己凭空找出来的，而是 MiniMax Code 先准备好，再交给它。模型请求函数也接入了宿主的配置与控制逻辑。

`PiTurnRunner` 负责这次交接，还连接取消、工具前后处理和事件回传。普通用户消息通过 `agent.prompt(...)` 启动执行；已经具备所需消息、需要继续推进的路径可以调用 `agent.continue()`。源码还对恢复未完成的工具调用单独分支处理。

这里区分的是本轮执行怎样启动或恢复，不是说第二轮用户消息一律调用 `continue()`，也不等于 pi 接管了 MiniMax Code 的会话存储。

### 为什么每轮新建 Agent，还能接着聊？

**Agent 对象不等于会话记录。** 第一轮结束，宿主把发生过的事情保存下来。第二轮你说“再把它改成 90 秒”，宿主读出历史，交给一个新 Agent。

新对象仍能看到上次读了什么、改了什么，因为这些信息在传入的消息里，不要求上一个执行对象一直存活。当前主链使用自己的历史存储，并非依赖 pi 的 `SessionManager` 保存对话。完整过程在第 08 章讲。

---

## 使用零件，接上自己的控制系统

这里要分清 pi 的几个部分。`pi-agent-core` 提供模型与工具的执行循环，`pi-ai` 提供模型协议和流式响应等底层能力。对 `pi-coding-agent`，MiniMax Code 则挑选工具实现、消息转换等组件来用。

**主链直接嵌入底层 `Agent`，不是通过 `createAgentSession()` 采用整套高层 `AgentSession`。** 可以理解成“不买整辆车，但使用它的发动机、变速箱等零件，再接上自己的控制系统”。会话怎么保存、哪些操作要审批、工具结果怎么展示，仍由 MiniMax Code 组织。

这些组件也不是偷偷访问包的内部文件。当前仓库中的 `@earendil-works/pi-coding-agent` 明确导出了 `/tools` 和 `/messages` 编程入口，MiniMax Code 正是通过这些入口导入工具工厂和消息转换函数。

这份 pi 的源码就在仓库的 `third_party/pi-mono` 中，相关包也列在当前 workspace 里。因此这里不只是引用一个看不到实现的外部 npm 包：沿着导入继续读，就能看到这份实际使用的 Agent 循环、工具实现和消息转换代码。理解行为时应以仓库内的版本为准，不能直接拿线上最新版文档替代。

| 实际场景 | pi 提供的组件 | 宿主继续负责什么 |
| --- | --- | --- |
| 模型要读文件 | `createReadTool` | 文件系统操作、特殊格式分流、结果转换与限制 |
| 模型要修改文本 | `createEditTool` | 对外参数、全部替换处理、有条件的失败重试 |
| 模型要创建或覆盖文件 | `createWriteTool` | 文件操作、写入变化记录和结果转换 |
| 模型要运行测试 | `createBashTool` | 执行路径、前后台任务、取消和输出策略 |
| 压缩后继续请求模型 | `convertToLlm` | 压缩决策、摘要生成、请求整理和历史保存 |

下面沿着实际场景，看这些组件在哪一步被用到。

## 场景一：模型想读一个源文件

### 先创建工具对象，还没有开始读文件

MiniMax Code 的 `CoreReadTool` 从 `/tools` 导入 `createReadTool`。构造工具时，它把自己的文件操作交进去：

```ts
const options = {
	autoResizeImages: false,
	operations: {
		access: (path: string) => host.fs.access(path),
		readFile: (path: string) => host.fs.readFile(path),
		detectImageMimeType: (path: string) =>
			detectPiSupportedImageMimeTypeFromFile(path, host.fs),
	},
};
this.tool = createReadTool(workspaceRoot, options);
```

**`createReadTool()` 只是创建工具对象，没有开始读文件，也没有调用模型。** 这里传入的是函数，等以后真正执行时才调用它们。不能看到构造函数里有 `readFile`，就以为程序此刻已经把文件读了一遍。

这些参数相当于告诉 pi：“读取、截取行数、整理结果这些逻辑用你的；但真正访问文件时，调用我提供的 `host.fs`。”关键是 `readFile: (path: string) => host.fs.readFile(path)`，它把组件逻辑和实际文件操作接起来。

### 模型真正调用 Read 时，宿主先检查和分流

假设模型现在要求读取配置文件。调用先进入 MiniMax Code 的 `CoreReadTool`，不会直接跳到 pi 的默认读取实现。

宿主先解析路径，检查特殊设备和非普通文件，避免读取某些路径时一直等待。随后按格式分流：PDF 和 notebook 走专门的读取逻辑，视频先尝试自己的处理路径。其他文件还要经过二进制检查，避免把无法当作文本读取的内容硬解码成乱码。

对这里的普通源文件，完成这些步骤后才执行 pi 读取组件。普通直接调用路径的关键几行是：

```ts
const res = await this.tool.execute('', piInput, signal);
const result = piReadResultToToolResult(LocalReadToolDef.name, res, {
	offset: input.offset,
});
```

`res` 是 pi 工具返回的结果，`piReadResultToToolResult()` 再把它转成 MiniMax Code 使用的工具结果。外层还会处理展示长度和结果信息，所以本项目的 Read 不等于未经包装的 pi 默认 Read。

在 pi 读取组件内部，文本分支会调用注入的 `ops.readFile(absolutePath)`，再把内容按行拆开，处理 `offset`、`limit` 和截取。实际文件访问仍然落到前面传入的 `host.fs.readFile`。

```mermaid
flowchart LR
    A["pi Agent 循环"] -->|组织工具调用| B["CoreReadTool 读取工具"]
    B -->|普通文件执行| C["pi 读取组件"]
    C -->|调用注入操作| D["host.fs 文件系统"]
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

**这里两次出现 pi，不是套了两层 AI：外面是 Agent 循环，里面只是普通的文件操作函数。** 模型决定要读哪个文件；pi Agent 组织调用；MiniMax Code 检查和分流；pi 的读取组件复用已有算法；宿主的文件系统接口真正读出数据。结果再沿调用关系返回，供下一次模型请求使用。

## 场景二：模型已经决定怎么改，要把修改落实到文件

模型读到配置后，可能要求把 `timeout: 30` 替换成 `timeout: 60`。到这一步，“改哪个文件、旧文本是什么、新文本是什么”已经由模型给出。编辑组件不需要再问一次模型如何修代码。

MiniMax Code 对外使用 `file_path`、`old_string`、`new_string`、`replace_all`，而当前 pi 编辑组件接收 `path` 和 `edits`，所以宿主先转换参数。

| MiniMax Code 对外参数 | pi 接收的位置 | 含义 |
| --- | --- | --- |
| `file_path` | `path` | 文件路径 |
| `old_string` | `edits` 中的 `oldText` | 待替换的旧文本 |
| `new_string` | `edits` 中的 `newText` | 替换后的新文本 |
| `replace_all` | 由宿主预处理，不是原样传入的同名字段 | 全部替换时生成相应的编辑输入并记录替换次数 |

普通替换路径的实际转换很短：

```ts
return {
	path: input.file_path,
	edits: [{ oldText: input.old_string, newText: input.new_string }],
};
```

随后宿主创建 `createEditTool`，注入捕获文件修改的操作，再通过 `executeEditWithLineNumberRetry()` 调用它。宿主保留对外参数和产品需要的修改信息，pi 负责底层文本替换、换行符处理、文件修改排队和 diff 等工作。

`replace_all` 也不是简单把一个布尔值改名。宿主会先准备全部替换所需的编辑输入，再送入 pi 的编辑流程，并把替换次数补回结果。

### 为什么还要有条件地处理行号？

读取结果为了方便定位，可能在每行前面显示行号。模型若把 `12→timeout: 30` 整行复制进旧文本，而磁盘上实际只有 `timeout: 30`，普通文本匹配就会失败。

宿主不会在第一次执行前一律删掉行号，因为文件真实内容也可能恰好长得像带行号的文本。它先正常执行；失败后，若编辑文本块符合行号前缀格式且确实能被规范化，才去掉对应前缀重试一次。新文本也可按同样规则处理，避免把显示用的行号写入文件。取消或存储耗尽等情况不会靠这次重试恢复。

这不是让 pi“帮忙想怎么改代码”，而是**模型已经决定了改什么，再调用 pi 提供的编辑算法来落实**。参数兼容和这类产品补丁，留在 MiniMax Code 的包装层里。

### 创建或覆盖文件，也会复用 pi 的 Write 组件

如果模型要写入整个文件，而不是替换一小段文本，MiniMax Code 也不必重新实现一套底层写入工具。宿主先基于自己的 `host.fs` 创建能够记录写入变化的文件操作，再把这些操作注入 `createWriteTool()`。

真正创建并执行组件的代码是：

```ts
const tool = createWriteTool(this.workspaceRoot, { operations });
const res = await executeWithFailurePath(input.path, () => tool.execute('', input, signal));
```

第一行创建工具，第二行才执行这次写入。之后宿主取出记录到的文件变化，组织 MiniMax Code 的返回结果。它与 Read、Edit 的分工相同：模型给出要写的内容，宿主保留文件操作和结果管理，pi 提供可复用的工具实现。

## 场景三：改完代码，要执行测试命令

模型现在要求运行测试。直接前台执行路径会进入 MiniMax Code 的 `runPiBash()`，它从 `/tools` 使用 `createBashTool` 创建工具，再执行命令并转换结果：

```ts
return localBashResultFromPi(await tool.execute('', input, signal));
```

这行之前的创建参数同样重要，但不需要把整段配置背下来。MiniMax Code 指定了 `head_tail` 输出策略、预览和输出量限制，还能传入自己的执行操作与进程启动钩子。命令执行组件用 pi 的，输出保留多少、如何展示、是否持久保存、执行方式和进程环境如何处理，则接入宿主自己的规则。

例如，测试输出几万行时，不能把整份日志毫无限制地塞回模型。直接路径可以保留头尾预览，结果回到宿主后还会按产品规则限制展示。取消信号也要向下传递，不能只让界面停止显示，却不管正在执行的任务。

### 直接前台不是所有 Bash 的统一入口

MiniMax Code 外层还要选择执行方式。对普通命令，主要有下面几条路径：

| 路径 | 宿主怎样处理 | 与 runPiBash 的关系 |
| --- | --- | --- |
| 显式后台执行 | 支持后台任务时，通过 `startBackground` 启动并返回任务标识 | 不是直接前台分支 |
| 托管前台执行 | 条件允许且适配器支持时，交给 `runManagedForeground`；可完成，也可转成后台任务 | 托管不可用时，可以退回直接前台 |
| 直接前台执行 | 调用 `runPiBash`，等待本次结果，再补充时间和输出信息 | 这里直接复用 pi Bash 组件 |

比如测试跑得很久，产品可能需要把它变成可查询、可取消、完成后能通知的后台任务。仅有“启动一个 shell 并收集输出”不足以完成这些管理工作，所以外层仍需要宿主自己的任务系统。

这些路径也不能用来断言其他执行方式完全不复用 pi。准确边界是：**直接前台明确调用 `runPiBash`；不能把所有 Bash 行为都归结为这一条直接执行路径。**

## 场景四：对话太长，压缩以后还要继续问模型

“消息转换”不是再运行一次 Agent，也不是让 pi 负责保存历史。它是一个普通的数据转换函数。

假设任务进行了很久，宿主已经把前面的对话压缩成摘要：“配置超时已改成 60 秒，下一步需要运行测试。”MiniMax Code 的压缩流程把摘要整理成内部消息，源码中的关键结构是：

```ts
const checkpoint: AgentMessage = {
	role: 'compactionSummary',
	summary: appendCompactionState(body, state),
	tokensBefore,
	timestamp: options.timestamp,
};
```

问题是，`compactionSummary` 是程序内部的消息类型，不能直接把这个 role 当作模型接口的普通消息发送。模型需要知道摘要内容，但不必理解宿主内部怎样表示压缩检查点。

因此，准备模型请求时，MiniMax Code 从 `/messages` 导入 `convertToLlm`。但它不是把消息直接转交出去就结束了。原对话里的这段源码，能看见转换前后还有哪些工作：

```ts
const providerVisible = messages.filter((message) => !isHostOnlyMessage(message));
const compatible = removeOrphanToolResults(
	mergeImmediateSendBatches(convertToLlm(providerVisible)).map(stripHostOnlyFields),
);
```

第一行先过滤只供宿主使用的消息。第二个表达式从里面往外执行：`convertToLlm` 转换消息，`mergeImmediateSendBatches` 合并即时发送批次，接着清理内部字段，再处理找不到对应调用的孤立工具结果。后面还会按目标模型整理内容，处理图片等媒体。

这些步骤也说明，pi 的消息转换函数只是整个请求整理流程中的一环，MiniMax Code 仍然决定哪些内部信息可以交给模型。

`convertToLlm()` 遇到 `compactionSummary`，会把已有摘要放进一条 `user` 消息，前后加上摘要说明和标签。下面是简化后的前后对照，摘要内容为举例，英文前缀按源码保留：

```text
内部消息：
role: compactionSummary
summary: 配置超时已改成 60 秒，下一步需要运行测试。

发给模型的消息：
role: user
content[0].text:
The conversation history before this point was compacted into the following summary:

<summary>
配置超时已改成 60 秒，下一步需要运行测试。
</summary>
```

那句英文的意思就是“此前的对话已压缩成下面这份摘要”。转成 `user` 是为了用模型能接受的消息格式携带上下文，并不是用户刚刚又发送了这句话。

**摘要由 MiniMax Code 的压缩流程产生；pi 这里只负责把已有摘要转换成模型消息，不负责生成摘要。** 不要把“生成摘要”和“把摘要换成可发送的格式”看成同一项工作。

同样，这里整理的是本次请求使用的消息列表，不会因此改写已保存的原始历史。宿主压缩流程怎样保存检查点和历史，是另一条职责；`convertToLlm()` 本身不负责磁盘会话管理。

---

## 这套组合的价值和代价

MiniMax Code 不必从头实现模型与工具循环、模型服务适配和每一种基础文件操作，同时仍然掌握自己的会话、权限、Skills、MCP 和界面。四个场景都说明了同一件事：复用组件，不等于交出整个产品的管理权。

代价是两边的工具参数、消息类型、hooks 和事件必须接得上。升级 pi 时，“还能编译”只是其中一项，还要确认这些接法没有改变产品行为。例如，工具返回结构变化，可能影响宿主结果转换；消息转换变化，则可能影响实际发给模型的上下文。

## 这一章记住什么

pi 负责让模型和工具一轮轮跑起来；工具组件落实模型已经提出的动作；MiniMax Code 负责任务环境和产品规则。续聊靠宿主历史，不靠同一个 Agent 常驻；通过 `/tools` 和 `/messages` 复用组件，也不等于采用整套 `AgentSession`。

---

## 想顺着源码读

- [创建 Agent 并传入初始状态](../../packages/agent-core/src/pi-turn-runner/agent.ts#L52)、[选择 prompt、continue 或恢复分支](../../packages/agent-core/src/pi-turn-runner/agent.ts#L307)、[PiTurnRunner 连接执行前后的工作](../../packages/agent-core/src/pi-turn-runner/pi-turn-runner.ts#L178)
- [pi 的模型与工具循环](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L171)
- [pi-coding-agent 明确导出的 tools 和 messages 入口](../../third_party/pi-mono/packages/coding-agent/package.json#L11)与[加入当前 workspace 的 pi 包](../../pnpm-workspace.yaml#L1)
- [创建读取工具并注入文件操作](../../packages/agent-tools/src/core-tools/read-tool.ts#L75)、[宿主检查与格式分流](../../packages/agent-tools/src/core-tools/read-tool.ts#L105)、[实际执行与结果转换](../../packages/agent-tools/src/core-tools/read-tool.ts#L208)
- [pi 读取组件调用注入操作并处理文本行](../../third_party/pi-mono/packages/coding-agent/src/core/tools/read.ts#L317)
- [创建并执行编辑组件](../../packages/agent-tools/src/core-tools/write-edit-tools.ts#L105)、[全部替换与普通参数转换](../../packages/agent-tools/src/core-tools/write-edit-tools.ts#L167)、[有条件的行号重试](../../packages/agent-tools/src/shared/edit-line-number-retry.ts#L66)
- [注入文件操作并执行 Write 组件](../../packages/agent-tools/src/core-tools/write-edit-tools.ts#L60)
- [runPiBash 的工具创建和输出设置](../../packages/agent-tools/src/core-tools/pi-bash.ts#L34)、[显式后台执行](../../packages/agent-tools/src/core-tools/bash-tool.ts#L268)、[托管前台与直接前台分支](../../packages/agent-tools/src/core-tools/bash-tool.ts#L315)
- [宿主构造压缩摘要消息](../../packages/local-runtime-v2/src/service/turn-system/compaction/algorithm/checkpoint-format.ts#L118)
- [发送前的消息转换和清理](../../packages/agent-core/src/pi-turn-runner/outbound-message-normalizer.ts#L51)、[摘要说明前缀](../../third_party/pi-mono/packages/coding-agent/src/core/messages.ts#L11)、[compactionSummary 转成 user 消息](../../third_party/pi-mono/packages/coding-agent/src/core/messages.ts#L176)

[下一章：自己的工具，怎样交给 pi 调用？](04-tool-registration.md)
