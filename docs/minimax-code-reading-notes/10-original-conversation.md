# 10 原始技术问答：完整保留版

[返回目录](README.md) · [上一章](09-questions-and-boundaries.md)

前面的章节按功能整理，适合连续学习；这一章保留整理笔记之前的 11 组正式技术问答，方便找回当时怎样提问、怎样解释、怎样追问。原回答的讲解、例子、代码、表格和结论不做摘要，也不因为正文已经讲过就删除。

只调整 Markdown 标题层级，并把本机绝对链接改为随笔记目录一起使用的相对链接。工具运行日志、过程性进度通知、技能展开文本和后续笔记编辑沟通不收录。完整架构图另保留在 diagrams 目录。

**这是原对话留存，不是把旧回答重新当作最新结论。** 后续核实的补充或修正单独放在相应问答之前；遇到简化说法，应连同对应章节的条件和例外一起阅读。

## 问答索引

| 次序 | 当时讨论的问题 | 按模块阅读 |
| --- | --- | --- |
| 01 | [项目怎样使用 pi Agent 作为运行时](#qa-01) | [第 01 章](01-architecture.md)、[第 02 章](02-entrypoints-and-transports.md) |
| 02 | [怎样复用 pi-coding-agent 的工具和消息转换](#qa-02) | [第 03 章](03-pi-runtime.md) |
| 03 | [怎样注册工具、按需披露并照顾上下文缓存](#qa-03) | [第 04 章](04-tool-registration.md)、[第 05 章](05-tool-disclosure-and-cache.md) |
| 04 | [tool_search 的结果放在上下文哪里](#qa-04) | [第 05 章](05-tool-disclosure-and-cache.md) |
| 05 | [下次使用同一个工具，还需要重新搜索吗](#qa-05) | [第 05 章](05-tool-disclosure-and-cache.md) |
| 06 | [工具多了，会不会记混](#qa-06) | [第 05 章](05-tool-disclosure-and-cache.md) |
| 07 | [权限和扩展怎样接进执行循环](#qa-07) | [第 06 章](06-permissions-and-approval.md)、[第 07 章](07-extensions-and-plugins.md) |
| 08 | [用实际例子解释扩展](#qa-08) | [第 07 章](07-extensions-and-plugins.md) |
| 09 | [六个职责模块怎样共同完成一次任务](#qa-09) | [第 01 章](01-architecture.md) |
| 10 | [架构图中的 HTTP、IPC、socket 和函数调用](#qa-10) | [第 02 章](02-entrypoints-and-transports.md)、[完整架构图](diagrams/minimax-code.html) |
| 11 | [完整架构图中每个模块负责什么](#qa-11) | [第 01 章](01-architecture.md)、[第 02 章](02-entrypoints-and-transports.md) |

---

<a id="qa-01"></a>

## 01 项目怎样使用 pi Agent 作为运行时

整理后的讲解与源码补充：[第 01 章](01-architecture.md)、[第 02 章](02-entrypoints-and-transports.md)。

**用户原问题**

> 说人话  分析下项目的架构 是怎么使用pi agent作为运行时的

**当时的完整回答**

<!-- original-answer-01-start -->
**一句话：MiniMax 自己管理会话、权限、工具和界面，把 pi 的底层 `Agent` 当作“执行引擎”，并没有把整个产品交给 pi。**

### 1. 先看整体关系

```text
你输入：“帮我修这个 bug”
              ↓
MiniMax 的界面与本地运行时
负责会话、历史、模型配置、权限
              ↓
agent-runtime
把本轮的提示词、工具、扩展钩子装配好
              ↓
agent-core 里的 PiTurnRunner
把 MiniMax 的东西转换、接到 pi 上
              ↓
pi Agent
反复执行：问模型 → 调工具 → 再问模型
              ↓
MiniMax 保存结果、更新界面
```

这里不是启动一个 pi 命令行程序，也不是通过 RPC 遥控 pi。**它直接在同一个进程里创建本地运行时，再调用 pi 的代码。**

入口见 [packages/tui/src/runtime/embedded-host.ts:75](../../packages/tui/src/runtime/embedded-host.ts#L75)。

### 2. 用户发一句话，具体怎么跑？

假设你说：“帮我修这个 bug。”

#### 第一步：MiniMax 准备材料

它先确定当前会话和工作目录，然后准备：

- 之前的聊天记录。
- 系统提示词、项目指令、Skills 等内容。
- 这轮可以使用哪些工具。
- 使用哪个模型，以及相关请求配置。
- 工具执行、模型请求前后要运行的检查。

其中，`agent-runtime` 这个名字容易误导人。**它主要是“组装台”，不是实际跑模型循环的地方。**

它的 `assembleTurn()` 收集工具、提示词片段、提醒和钩子，然后把组装结果返回。

见 [packages/agent-runtime/src/registry.ts:345](../../packages/agent-runtime/src/registry.ts#L345)。

#### 第二步：把材料交给 pi

`PiTurnRunner` 会创建一个新的 pi `Agent`，把这些东西塞进去：

```text
systemPrompt ← MiniMax 准备的提示词
model        ← MiniMax 选定的模型
tools        ← MiniMax 提供的工具
messages     ← MiniMax 读取的历史
streamFn     ← 接好配置和控制逻辑的模型请求函数
```

然后普通消息调用 `agent.prompt(...)`，续跑场景调用 `agent.continue()`。

**关键区别：主入口是直接 `new Agent(...)`，不是用 `createAgentSession(...)` 接管整个会话。**

见 [packages/agent-core/src/pi-turn-runner/agent.ts:52](../../packages/agent-core/src/pi-turn-runner/agent.ts#L52)。

#### 第三步：pi 开始跑模型—工具循环

实际过程可能是：

```text
模型：“我要读这个文件”
  → pi 执行 read，拿到代码

模型：“我要修改这几行”
  → pi 执行 edit，拿到修改结果

模型：“我要跑测试”
  → pi 执行 bash，拿到测试输出

模型：“问题修好了”
  → 本轮结束
```

**哪个工具该调用、参数是什么，由模型提出；pi 负责组织执行、把结果放回上下文、继续请求模型。**

这段核心循环确实在 pi 内部，不是 MiniMax 自己重新写了一遍。

见 [third_party/pi-mono/packages/agent/src/agent-loop.ts:209](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L209)。

### 3. 工具和权限，到底谁管？

**MiniMax 管“给哪些工具、允许怎么用”，pi 管“按照模型的调用去执行”。**

MiniMax 的工具会先包装成 pi 能识别的 `AgentTool`。pi 调用它时，最终又回到 MiniMax 提供的工具实现：

```text
模型发起工具调用
       ↓
pi 的工具执行流程
       ↓
接入 MiniMax 的权限检查、执行钩子
       ↓
MiniMax 提供的工具实现
       ↓
结果返回 pi，交给模型继续处理
```

包装入口见 [packages/agent-core/src/pi-turn-runner/tools.ts:159](../../packages/agent-core/src/pi-turn-runner/tools.ts#L159)。

但也不能说“工具全部自己重写”。例如读文件工具，内部仍然复用 pi 的 `createReadTool`，只是接上自己的文件系统能力和额外处理。

见 [packages/agent-tools/src/core-tools/read-tool.ts:75](../../packages/agent-tools/src/core-tools/read-tool.ts#L75)。

所以它是：**自己掌握工具管理权，底层实现能复用 pi 就复用。**

### 4. 连续聊天和流式输出，不是同一回事

这里分两条路。

**给你看的那条路：**

```text
pi 的文字片段、工具执行事件
         ↓
翻译成 MiniMax 自己的事件格式
         ↓
更新会话状态和界面
```

中间的 `EventBridge` 就是翻译层。界面不直接依赖 pi 的原始事件。

见 [packages/agent-core/src/pi-turn-runner/events.ts:656](../../packages/agent-core/src/pi-turn-runner/events.ts#L656)。

**给下一轮模型看的那条路：**

```text
这一轮新增的消息和工具结果
         ↓
MiniMax 自己保存历史
         ↓
下一轮重新读取
         ↓
装进新的 pi Agent
```

因此，**连续聊天不靠同一个 pi 对象一直活着，而靠 MiniMax 保存、恢复历史。** 当前主链用的是自己的历史存储，并非 pi 的 `SessionManager`。

见 [packages/local-runtime-v2/src/service/session-system/messages/history/canonical-history-provider.ts:257](../../packages/local-runtime-v2/src/service/session-system/messages/history/canonical-history-provider.ts#L257)。

### 5. 这套架构，本质上复用了 pi 的哪些部分？

把三个包分开看就清楚了：

- **`pi-agent-core`**：复用执行循环，也就是让模型和工具不断交互。
- **`pi-ai`**：复用模型协议对接、流式响应等底层能力。
- **`pi-coding-agent`**：挑选工具实现、消息转换等组件使用，**没有整体采用它的高层会话管理**。

而会话管理、权限审批、Skills/MCP 装配、上下文压缩策略、界面展示等，仍由 MiniMax 自己组织。

另外，这里的 pi 是放在仓库内、参与 workspace 的源码，不只是一个外部 npm 黑盒。见 [pnpm-workspace.yaml:2](../../pnpm-workspace.yaml#L2)。

这样做的好处是产品行为自己掌控，又不用从零写 Agent 循环；代价是自己的宿主和适配层比较厚，升级 pi 时也需要检查这些连接处。

**最终可以这样记：MiniMax 管“任务怎么准备、允许做什么、怎么保存和展示”，pi 管“让模型和工具一轮轮跑起来”。**
<!-- original-answer-01-end -->

---

<a id="qa-02"></a>

## 02 怎样复用 pi-coding-agent 的工具和消息转换

整理后的讲解与源码补充：[第 03 章](03-pi-runtime.md)。

> **后续补充或边界说明**
>
> 原回答对视频处理和 Bash 路径用了简化说法。视频是先尝试专门处理路径；已确认直接前台明确调用 `runPiBash`，不能反推其他路径完全不复用 pi。第 03 章保留了更精确的分支说明。

**用户原问题**

> pi-coding-agent：挑选工具实现、消息转换等组件使用，是怎么使用的 使用的pi的sdk吗？ 根据实际的场景结合代码讲讲

**当时的完整回答**

<!-- original-answer-02-start -->
**是，用的是 pi 提供的编程接口，但不是把整套 `AgentSession` 拿来用，而是单独调用其中的工具、消息处理函数。**

可以理解成：

> 不买整辆车，但使用它的发动机、变速箱等零件，再接上自己的控制系统。

这些不是偷偷访问内部文件，而是当前仓库这份 pi 包明确导出的入口，例如 `/tools`、`/messages`。见 [third_party/pi-mono/packages/coding-agent/package.json:11](../../third_party/pi-mono/packages/coding-agent/package.json#L11)。

下面按真实场景讲，代码只摘取关键部分。

### 1. 场景：模型想读一个源文件

#### 先从 pi 创建一个“读文件工具”

MiniMax 的代码导入了：

```ts
import {
  createReadTool,
  DEFAULT_MAX_LINES,
} from '@earendil-works/pi-coding-agent/tools';
```

然后创建工具：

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

出处：[packages/agent-tools/src/core-tools/read-tool.ts:75](../../packages/agent-tools/src/core-tools/read-tool.ts#L75)。

这里有两个重点。

**第一，`createReadTool()` 只是创建工具对象，没有开始读文件，也没有调用模型。**

**第二，MiniMax 把“实际怎么访问文件”的函数传了进去。**

也就是告诉 pi：

> 读取、截取行数、整理结果这些逻辑用你的；但真正访问文件时，调用我提供的 `host.fs`。

#### 模型真正调用 read 时，再执行这个工具

MiniMax 先做自己的检查和分流：

- 特殊设备、非普通文件检查。
- PDF、Notebook、视频走自己的读取逻辑。
- 普通文本等再交给 pi。

最后执行：

```ts
const res = await this.tool.execute('', piInput, signal);

const result = piReadResultToToolResult(
  LocalReadToolDef.name,
  res,
  { offset: input.offset },
);
```

这里的 `res` 是 pi 工具返回的结果，再转成 MiniMax 自己的结果格式。

pi 内部确实会调用注入的读取函数，然后处理行数：

```ts
const buffer = await ops.readFile(absolutePath);
const textContent = buffer.toString("utf-8");
const allLines = textContent.split("\n");

const startLine = offset ? Math.max(0, offset - 1) : 0;
```

出处：[third_party/pi-mono/packages/coding-agent/src/core/tools/read.ts:317](../../third_party/pi-mono/packages/coding-agent/src/core/tools/read.ts#L317)。

所以整条调用链是：

```text
模型要求读文件
    ↓
pi-agent-core 组织工具调用
    ↓
MiniMax 的 CoreReadTool
    ↓
pi-coding-agent 的读文件工具
    ↓
MiniMax 提供的 host.fs.readFile
```

**这里两次出现 pi，不是套了两层 AI：外面是 Agent 循环，里面只是普通的文件操作函数。**

### 2. 场景：模型发现错误，要修改代码

这个场景最能说明“用组件，不用整套产品”。

MiniMax 对外使用的编辑参数是：

```text
file_path
old_string
new_string
replace_all
```

但当前 pi 编辑工具接受的是：

```text
path
edits: [{ oldText, newText }]
```

所以 MiniMax 先做参数转换。普通替换路径的实际代码是：

```ts
return {
  path: input.file_path,
  edits: [{
    oldText: input.old_string,
    newText: input.new_string,
  }],
};
```

然后创建并调用 pi 的编辑工具：

```ts
const capture = createCapturingEditOperations(this.host.fs);

const prepared = await buildPiEditInput(
  input,
  this.workspaceRoot,
  this.host,
);

const tool = createEditTool(this.workspaceRoot, {
  operations: capture.operations,
});

const piResult = await executeEditWithLineNumberRetry(
  tool,
  prepared,
  signal,
);
```

出处：[packages/agent-tools/src/core-tools/write-edit-tools.ts:105](../../packages/agent-tools/src/core-tools/write-edit-tools.ts#L105)，参数转换在同文件第 203 行。

这里双方的分工是：

- **MiniMax**：定义模型看到的参数，处理 `replace_all`，捕获修改前的文件，补充产品需要的结果信息。
- **pi**：执行底层文本替换，处理换行符、文件修改排队、生成 diff 等。

还有一个很具体的产品补丁：模型可能把读取结果里的行号一起复制进 `old_string`。MiniMax 会先正常执行；失败后，如果内容符合行号前缀格式，再去掉前缀重试。

这个包装函数第一步其实就是：

```ts
return await tool.execute('', input, signal);
```

出处：[packages/agent-tools/src/shared/edit-line-number-retry.ts:66](../../packages/agent-tools/src/shared/edit-line-number-retry.ts#L66)。

**所以不是让 pi “帮忙想怎么改代码”，而是模型已经决定了改什么，再调用 pi 提供的编辑算法来落实。**

创建或覆盖文件也类似：MiniMax 注入文件操作，调用 `createWriteTool(...)`，再执行 `tool.execute(...)`。

### 3. 场景：改完代码，要执行测试命令

直接前台执行路径，会进入 MiniMax 的 `runPiBash()`。

其中使用的是：

```ts
import {
  createBashTool,
} from '@earendil-works/pi-coding-agent/tools';
```

它创建 pi Bash 工具时，传入自己的输出策略和可选执行操作：

```ts
const tool = createBashTool(workspaceRoot, {
  output: {
    strategy: 'head_tail',
    maxBytes: DESKTOP_BASH_PREVIEW_BYTES,
    maxTotalBytes: DESKTOP_BASH_MAX_OUTPUT_BYTES,
    maxPendingBytes: DESKTOP_BASH_MAX_PENDING_OUTPUT_BYTES,
    maxLines: Number.MAX_SAFE_INTEGER,
    ...(options.persistOutput === false
      ? { persistOutput: false }
      : {}),
  },
  ...(options.createOperations
    ? { operations: options.createOperations() }
    : {}),
  ...(options.spawnHook
    ? { spawnHook: options.spawnHook }
    : {}),
});

return localBashResultFromPi(
  await tool.execute('', input, signal),
);
```

出处：[packages/agent-tools/src/core-tools/pi-bash.ts:41](../../packages/agent-tools/src/core-tools/pi-bash.ts#L41)。

说白了：

> “命令执行工具用 pi 的，但输出保留多少、怎么展示、是否替换执行方式、进程环境如何处理，由 MiniMax 接入自己的规则。”

**不过，不是所有 Bash 都直接走这一条。** MiniMax 还有后台任务和托管前台执行路径，外层先决定走哪种方式，直接执行路径才调用这里。

分支见 [packages/agent-tools/src/core-tools/bash-tool.ts:315](../../packages/agent-tools/src/core-tools/bash-tool.ts#L315)。

### 4. 场景：对话太长，压缩后继续问模型

“消息转换”不是再运行一次 Agent，也不是让 pi 负责保存历史。它是一个普通的数据转换函数。

例如，MiniMax 自己完成压缩后，会构造这样的历史消息：

```ts
const checkpoint: AgentMessage = {
  role: 'compactionSummary',
  summary: appendCompactionState(body, state),
  tokensBefore,
  timestamp: options.timestamp,
};
```

出处：[packages/local-runtime-v2/src/service/turn-system/compaction/algorithm/checkpoint-format.ts:118](../../packages/local-runtime-v2/src/service/turn-system/compaction/algorithm/checkpoint-format.ts#L118)。

问题是：**这是程序内部的消息类型，不能直接当作模型接口的普通消息发送。**

所以准备模型请求时，MiniMax 引入：

```ts
import {
  convertToLlm,
} from '@earendil-works/pi-coding-agent/messages';
```

实际处理链包含：

```ts
const providerVisible = messages.filter(
  (message) => !isHostOnlyMessage(message),
);

const compatible = removeOrphanToolResults(
  mergeImmediateSendBatches(convertToLlm(providerVisible))
    .map(stripHostOnlyFields),
);
```

出处：[packages/agent-core/src/pi-turn-runner/outbound-message-normalizer.ts:73](../../packages/agent-core/src/pi-turn-runner/outbound-message-normalizer.ts#L73)。

pi 的 `convertToLlm()` 遇到压缩摘要时，会转换成模型能接收的用户消息：

```ts
case "compactionSummary":
  return {
    role: "user",
    content: [{
      type: "text",
      text:
        COMPACTION_SUMMARY_PREFIX +
        m.summary +
        COMPACTION_SUMMARY_SUFFIX,
    }],
    timestamp: m.timestamp,
  };
```

出处：[third_party/pi-mono/packages/coding-agent/src/core/messages.ts:176](../../third_party/pi-mono/packages/coding-agent/src/core/messages.ts#L176)。

可以把这个过程理解为：

```text
内部记录：
“这是一条压缩摘要，摘要内容是……”

转换后给模型：
user:
“前面的对话已经压缩，摘要如下：
 <summary>……</summary>”
```

**摘要由 MiniMax 的压缩流程产生；pi 这里只负责把已有摘要转换成模型消息，不负责生成摘要。** 转换之后，MiniMax 还会清理内部字段、处理图片等，而且不会因此改写已保存的原始历史。

---

**所以准确说法是：它在用 pi-coding-agent 的组件级 SDK/API，通过 `import → 创建工具 → 注入自己的操作 → execute → 转换结果` 来复用能力，而不是通过 `createAgentSession()` 把整套会话交给 pi。**
<!-- original-answer-02-end -->

---

<a id="qa-03"></a>

## 03 怎样注册工具、按需披露并照顾上下文缓存

整理后的讲解与源码补充：[第 04 章](04-tool-registration.md)、[第 05 章](05-tool-disclosure-and-cache.md)。

> **后续补充或边界说明**
>
> 阅读时保留三个边界：当前 CLI 的自动策略白名单默认是空数组；找到新版工具窗口的实现，不等于确认 CLI 已启用；缓存友好不等于实测命中保证。详细条件见第 05、09 章。

**用户原问题**

> minimaxcode 是怎么将自己的工具注册到pi里面让pi去调用的？ 又怎么保证这些工具被懒加载且不破坏上下文缓存

**当时的完整回答**

<!-- original-answer-03-start -->
先说结论：**“把工具交给 pi 执行”和“把工具说明发给模型”是两回事。MiniMax 正是利用这个区别做按需披露的，但当前公开代码不能保证所有情况下都不破坏缓存。**

### 1. 自己的工具怎么注册给 pi？

MiniMax 的一个工具分成两部分：

```text
RuntimeTool
├─ def：名字、描述、参数 schema
└─ impl：真正干活的 execute 函数
```

例如 `read`：`def` 告诉模型怎么填写路径，`impl` 才负责读取文件。

中间通过 `newRuntimeTool()` 包装成 pi 能认识的 `AgentTool`。关键映射就是：

```ts
name: b.def.name,
description: b.def.description,
parameters: b.def.schema as AgentTool['parameters'],
```

pi 调用包装对象的 `execute()` 时，包装器再调用：

```ts
result = await b.impl.execute(callCtx, input, toolSignal, onUpdate);
```

其中 `callCtx` 带上当前会话、轮次、工具调用 ID 等信息。

代码：[packages/agent-core/src/pi-turn-runner/tools.ts:159](../../packages/agent-core/src/pi-turn-runner/tools.ts#L159)。

最后创建 pi Agent 时，把这些对象传进去：

```ts
initialState: {
  systemPrompt: turn.input.systemPrompt,
  model: turn.llm.model,
  thinkingLevel: turn.thinkingLevel,
  tools: turn.tools,
  messages: turn.initialMessages,
},
```

代码：[packages/agent-core/src/pi-turn-runner/agent.ts:52](../../packages/agent-core/src/pi-turn-runner/agent.ts#L52)。

所以完整链路是：

```text
MiniMax 创建工具实现
    ↓ 包装成 AgentTool
传给 new Agent({ initialState: { tools } })
    ↓
模型返回 toolCall：工具名 + 参数
    ↓
pi 找到工具，校验参数、运行前置钩子
    ↓
包装器调用 MiniMax 的 impl.execute()
    ↓
工具结果进入消息历史，模型继续回答
```

**模型收到的是工具说明，不是 JavaScript 执行函数。执行函数一直留在宿主进程里。**

### 2. 懒加载不是“搜到一个，就注册一个”

当前生产路径的主要做法是：

> **把大量工具放在宿主的私有注册表里，只给模型暴露搜索入口和调用入口。**

假设某个 MCP 查询工具被判定为需要按需披露，普通非 PTC 模式下会这样装配：

```text
发给模型的工具列表：
  read、edit、bash……
  tool_search
  mcp_invoke

宿主私有注册表：
  查询工具 A → RuntimeTool
  查询工具 B → RuntimeTool
  ……
```

实际装配代码同时创建：

```ts
createToolSearchTool(plan.index, ...),
createMcpInvokeTool(plan.deferredRegistry),
```

见 [packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts:382](../../packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts#L382)。

#### 用一个场景串起来

假设用户要查询某个外部系统，而对应工具被延迟披露：

**第一步：模型搜索。**

```text
模型 → tool_search({ query: "相关功能关键词" })
```

搜索返回命中工具的名称、说明和参数定义。这里的实现本质上是：

```ts
const hits = index.search(...);
const text = JSON.stringify({ hits, total: hits.length });
return { tool_name: 'tool_search', text, content: [{ type: 'text', text }] };
```

**它返回的是一条工具结果，没有把命中的工具追加到 `agent.state.tools`。**

见 [packages/agent-tools/src/mcp-disclosure/tool-search.ts:184](../../packages/agent-tools/src/mcp-disclosure/tool-search.ts#L184)。

**第二步：模型通过固定入口执行。**

```text
模型 → mcp_invoke({
  tool_name: "搜索返回的准确工具名",
  arguments: { 按搜索结果填写的参数 }
})
```

`mcp_invoke` 解析、校验目标后，从私有注册表中找到实现，最终执行：

```ts
return resolution.target.impl.execute(
  ctx,
  resolution.arguments,
  signal,
  onUpdate,
);
```

见 [packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts:98](../../packages/agent-tools/src/mcp-disclosure/mcp-invoke.ts#L98)。

**所以不是“搜索后注册新工具”，而是“搜索后知道怎么通过已有入口调用隐藏工具”。**

### 3. 开启 `run_code` 后有什么区别？

开启 PTC，也就是允许模型写一段代码组合调用工具时，长尾工具进入 `run_code` 的私有可调用目录。

源码刻意分开了：

```ts
const callableTools = [...childTools, ...onDemandTools];
```

- 实际执行可以使用 `callableTools`。
- `run_code` 的描述只根据 `childTools` 生成，不把长尾工具说明全部塞进去。
- 模型先搜索得到说明，再在代码中通过 `tools.<name>(args)` 调用。

见 [packages/local-runtime-v2/src/service/turn-system/agent-host/runner/ptc/run-code-tool.ts:135](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/ptc/run-code-tool.ts#L135)。

另外，代码还有 `resolveMissingTool` 兜底。本地当前用于接住模型直接调用的 PTC 隐藏子工具；pi 只把解析出的工具补进**这批调用的执行上下文**，不改模型请求目录。见 [third_party/pi-mono/packages/agent/src/agent-loop.ts:446](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L446)。

### 4. 这为什么有利于上下文缓存？

把请求简化来看：

```text
第一次：
固定工具定义 + 系统提示 + 历史 A

搜索之后：
固定工具定义 + 系统提示 + 历史 A + 搜索调用与返回的工具说明

执行之后：
固定工具定义 + 系统提示 + 历史 A + 上述消息 + 调用结果
```

关键是：**新工具说明追加在消息后面，而不是搜索一次就修改前面的工具声明。**

这样，在其他部分不变时，已有公共前缀可以继续复用。工具说明仍然占 token，只是需要时才进入上下文。

反过来，如果每次搜索都把新 schema 塞进请求的 `tools`，工具声明部分就发生变化，可能影响后续前缀的缓存复用。

### 5. 但当前代码有两个重要边界

#### 不是所有工具默认都懒加载

当前本地装配器在没有额外配置时：

- `enabled` 默认是 `true`；
- **模型白名单默认却是空数组**；
- 因此配置 MCP 的自动延迟披露默认不会触发；
- 配置白名单后，还要满足数量或 schema token 阈值；
- 普通非 PTC 模式下，`read`、`edit` 等核心工具仍直接暴露。

默认值见 [packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts:1152](../../packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts#L1152)。Plugin App 等还有单独的显式按需策略，不能把它们和自动 MCP 策略混为一谈。

#### “跨轮工具变化也保持前缀稳定”的新版机制没有接入主链

仓库确实有一套缓存窗口实现，会保留工具顺序、对移除工具保留占位，并对新增工具延迟披露。

但当前 CLI 主链调用的是：

```ts
planMcpDisclosure({ entries: mcpEntries, model, options });
```

**没有传入 `window`；相关 `toolSearchTurnWiring` 等入口也未找到生产调用。** 因此不能把库里的这套能力说成当前 CLI 已经启用的保证。

现有方案能避免“搜索一次就改变工具列表”，但跨轮重新装配、工具配置变化、提示词变化或历史压缩，仍可能改变请求前缀。

是否真的命中，要看服务端返回的 `usage.cacheRead`；项目也是据此统计，而不是凭配置判断。见 [packages/agent-core/src/pi-turn-runner/metrics.ts:1346](../../packages/agent-core/src/pi-turn-runner/metrics.ts#L1346)。

**一句话：MiniMax 用包装回调把工具接给 pi，用“固定入口＋按需返回说明”减少工具定义对上下文的扰动；它提供缓存友好的调用方式，不是无条件的缓存命中保证。以上是当前源码核对结果，没有进行真实模型缓存实测。**
<!-- original-answer-03-end -->

---

<a id="qa-04"></a>

## 04 tool_search 的结果放在上下文哪里

整理后的讲解与源码补充：[第 05 章](05-tool-disclosure-and-cache.md)。

**用户原问题**

> tool_search找到的工具会被放在上下文的什么位置？

**当时的完整回答**

<!-- original-answer-04-start -->
**放在 `messages` 的末尾，作为这次 `tool_search` 调用的返回消息。不是放进 system prompt，也不是追加到请求的 `tools` 数组。**

具体位置是：

```text
请求中的 tools
  read、edit、tool_search、mcp_invoke……  ← 搜索本身不改变这个列表

请求中的 messages
  ……之前的历史
  user：帮我查询某个外部系统
  assistant：调用 tool_search
  toolResult：搜索结果                  ← 工具名称、说明、参数 schema 在这里
  assistant：根据搜索结果调用 mcp_invoke
  toolResult：实际执行结果
  assistant：回答用户
```

源码分两步：

**① 搜索结果变成普通文本。**

```ts
const text = JSON.stringify({ hits, total: hits.length });
return { tool_name: 'tool_search', text, content: [{ type: 'text', text }] };
```

见 [tool-search.ts:205](../../packages/agent-tools/src/mcp-disclosure/tool-search.ts#L205)。

**② pi 把它包装成 `toolResult` 消息，追加到当前历史末尾。**

```ts
currentContext.messages.push(result);
```

见 [agent-loop.ts:228](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L228)。

如果走仓库里的 OpenAI Chat Completions 适配器，发送时会转换成 `role: "tool"`，通过 `tool_call_id` 对应刚才的搜索调用。见 [openai-completions.ts:972](../../third_party/pi-mono/packages/ai/src/providers/openai-completions.ts#L972)。

**所以模型是“从工具返回的正文里读到新工具用法”，不是“突然多了一个正式声明的工具”。后续请求会带着这条历史，直到它被压缩或裁剪；搜索这一步本身只追加消息，不回头改已有前缀。**
<!-- original-answer-04-end -->

---

<a id="qa-05"></a>

## 05 下次使用同一个工具，还需要重新搜索吗

整理后的讲解与源码补充：[第 05 章](05-tool-disclosure-and-cache.md)。

> **后续补充或边界说明**
>
> “不必重搜”的前提是本轮有效上下文仍有可用的工具说明，并且工具定义没有变化；新 Agent 对象不等于空白上下文。

**用户原问题**

> 那下次使用同一个工具还是需要调用一次tool_search 对吧

**当时的完整回答**

<!-- original-answer-05-start -->
**不需要每次都搜。** 只要上次搜索结果还在上下文里，模型知道工具名和参数，就能直接调用 `mcp_invoke`；开启 PTC 时则通过 `run_code` 调用。

```text
第一次：tool_search → 获得工具说明 → 调用工具
下一次：从历史中知道怎么用 → 直接调用工具
```

**跨用户轮次也一样**：历史会重新带入，不会因为新建了 pi Agent 就必须重新搜索。

通常只有这些情况才需要再搜：
- 历史压缩后，工具说明丢了。
- 工具或参数发生变化，需要重新确认。
- 要找另一个还不知道怎么用的工具。

`tool_search` 是“查说明书”，不是每次执行前必须走的“注册或授权步骤”。
<!-- original-answer-05-end -->

---

<a id="qa-06"></a>

## 06 工具多了，会不会记混

整理后的讲解与源码补充：[第 05 章](05-tool-disclosure-and-cache.md)。

> **后续补充或边界说明**
>
> 后来补充了“参数合法也可能选错动作”的例子。精确查名和参数校验不会代替模型理解用户意图，见第 05 章。

**用户原问题**

> 但是如果工具多了会不会导致记忆错乱

**当时的完整回答**

<!-- original-answer-06-start -->
**会有这个风险。懒加载只是避免“一开始塞入所有工具”，并不能保证模型一直分得清。**

用过的工具越来越多，说明会逐渐积累在历史里，模型可能：
- 混淆功能相近的工具。
- 把 A 工具的参数用到 B 工具上。
- 沿用历史里的旧说明，忽略后来的变化。

但要分清两层：

| 哪一层 | 会发生什么 |
|---|---|
| 模型 | 可能选错工具、填错参数 |
| 宿主注册表 | 仍按准确名称找实现，不会自己“记混” |

参数校验能挡住部分格式错误，**但挡不住“参数合法，工具却选错了”**。

所以我前面说的“不必每次搜索”，是指**技术上可以复用历史，不代表应该一直依赖很久以前的说明**。更稳妥的是：刚用过且明确的直接调用；工具相似、说明久远或不确定时，再搜索少量相关结果确认。

另外，**上下文缓存只省重复计算，不帮模型整理记忆**。当前这套机制解决的是“少塞工具说明、少改请求前缀”，不是彻底解决大量工具带来的混淆。
<!-- original-answer-06-end -->

---

<a id="qa-07"></a>

## 07 权限和扩展怎样接进执行循环

整理后的讲解与源码补充：[第 06 章](06-permissions-and-approval.md)、[第 07 章](07-extensions-and-plugins.md)。

> **后续补充或边界说明**
>
> 权限结论须连同入口差异一起阅读。`allowOnce` 在当前 TUI 中是会话范围的选项；内置工具的局部跳过、Plugin 参数变化及 `tool_ref` 与 `tool_name` 的差别，见第 06 章。

**用户原问题**

> [@poteto-mode](skill://poteto-mode)  关于权限和扩展又是怎么做的呢

**当时的完整回答**

<!-- original-answer-07-start -->
权限决定一次工具调用能不能继续，扩展决定 MiniMax 给 Agent 增加什么能力。**MiniMax 管规则和装配，pi 在执行循环里调用接好的回调。**

前面讲的 `RuntimeTool` 就接在这条链上。MiniMax 把前置处理函数挂到 `agent.beforeToolCall`，后置处理函数挂到 `agent.afterToolCall`。接线见 [packages/agent-core/src/pi-turn-runner/tools.ts:93](../../packages/agent-core/src/pi-turn-runner/tools.ts#L93)。

```text
模型提出工具调用
    ↓
pi 调用 beforeToolCall
    ↓
MiniMax 运行前置检查、扩展 hooks、权限分支
    ├─ 拒绝：返回错误，不执行工具
    ├─ 询问：等待用户选择
    └─ 放行：继续执行
    ↓
RuntimeTool.impl.execute()
    ↓
pi 调用 afterToolCall
    ↓
MiniMax 处理结果，交回模型
```

权限检查不是写一句“危险操作请先询问”，然后依赖模型遵守。代码中的 `LocalTurnPermissionGate` 接收工具名、实际参数、会话等信息，再处理 `allow / deny / ask`。策略明确拒绝时直接阻断，插件的允许结果不能推翻它。见 [packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts:359](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts#L359)。

假设某次调用最终需要审批，宿主会保存待处理请求，让这次调用等待一个 Promise。随后发送 `permission.ask`，终端显示选项，用户选择后才继续或拒绝。**等待的是执行代码，不是让模型再生成一句“用户已经同意”。** 有匹配规则时，`allowOnce` 保存会话规则，`allowAlways` 保存全局规则。实现见 [packages/local-runtime/src/api/local-permission-approval-service.ts:53](../../packages/local-runtime/src/api/local-permission-approval-service.ts#L53)。

但当前终端产品有个重要例外。它使用 `tui` 宿主身份，最终得到 `enforceBuiltinTools=false`。来源为 `builtin` 或 `builtin-matrix`，且插件没有明确要求 `ask` 的调用，会跳过这个通用权限检查，侧会话确认另算。专项检查和其他策略仍可能拦截，**不能据此说权限全部失效，也不能说每次危险 Bash 都会统一审批。** 开关见 [packages/local-runtime-v2/src/service/turn-system/agent-host/native-production-dependencies.ts:290](../../packages/local-runtime-v2/src/service/turn-system/agent-host/native-production-dependencies.ts#L290)，跳过条件见 [packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts:667](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts#L667)。

扩展则要分清两种。内部扩展是 MiniMax 自定义的 `AgentExtension`，它的接口可以注册工具、贡献提示词、添加提醒、监听工具或模型调用。`init(pi)` 的参数虽然叫 `pi`，**类型却是 MiniMax 自己的 `ExtensionAPI`，不是 pi 原生扩展接口。** 契约见 [packages/agent-runtime/src/types.ts:302](../../packages/agent-runtime/src/types.ts#L302)。

它的生命周期是：

```text
创建宿主 runtime
    ↓
调用各扩展的 init，登记工具工厂和回调
    ↓
每轮 assembleTurn 汇总工具、提示词、提醒和 hooks
    ↓
交给 PiTurnRunner，接到本轮 pi Agent 上
```

所以初始化时是在“登记以后要做的事”，不是立刻执行工具。每轮装配见 [packages/agent-runtime/src/registry.ts:345](../../packages/agent-runtime/src/registry.ts#L345)。

拿实际启用的工具输出预算扩展来说，它注册回调的代码只有：

```ts
init(pi) {
  pi.on('after_tool_call', afterToolCall);
},
```

工具返回的文本超限时，回调把正文保存成文件，再用短回执替换模型将看到的结果。模型需要完整内容时再读取文件。这段行为放在扩展里，工具实现和 pi 循环都不需要各写一遍。它要求本轮能通过 `read` 取回文件，并且不会这样替换 PTC 子工具返回给程序的数据。见 [packages/agent-extension/src/tool-output-budget.ts:61](../../packages/agent-extension/src/tool-output-budget.ts#L61)。

用户安装的 Plugin 是另一层。宿主解析插件包，再把 Skills 放入技能目录，把 MCP 能力转换成工具，把 hook 命令交给宿主调度。它不是直接把一个内部 `AgentExtension` 对象塞给 pi，也不能由此推断 pi 原生插件可以直接安装。能力汇总见 [packages/local-runtime-v2/src/service/plugin-system/plugin/runtime/snapshot-builder.ts:165](../../packages/local-runtime-v2/src/service/plugin-system/plugin/runtime/snapshot-builder.ts#L165)。

结合前面的懒加载，还要注意执行入口不同。`run_code` 的子工具会重新经过 `beforeToolCall`，不只是检查外层一次，见 [packages/agent-core/src/pi-turn-runner/ptc-tool-executor.ts:213](../../packages/agent-core/src/pi-turn-runner/ptc-tool-executor.ts#L213)。`mcp_invoke` 的 `tool_ref` 会换成真实目标再走授权，`tool_name` 没有同样的替换，因此不能笼统保证它们都有相同的目标级审批。

归纳起来，扩展负责向宿主登记能力和回调，权限分支负责决定是否放行，pi 负责在执行循环里触发它们。以上核对了源码接线，没有实测审批交互或插件安全隔离。
<!-- original-answer-07-end -->

---

<a id="qa-08"></a>

## 08 用实际例子解释扩展

整理后的讲解与源码补充：[第 07 章](07-extensions-and-plugins.md)。

> **后续补充或边界说明**
>
> 原回答“超限就保存全文、换短回执”是简化说法。实际还须满足外置条件、本轮具备 `read`、排除 PTC 子调用且保存成功；保存失败只能退回头尾预览。请求报告不记录完整聊天，也不承担 token 统计。内部扩展、用户 Plugin 和 pi 原生插件仍须区分，见第 07 章。

**用户原问题**

> 扩展讲的不太好理解，例子较少

**当时的完整回答**

<!-- original-answer-08-start -->
我上次把接口名和装配流程讲多了。先抓住一句话，**扩展是一段业务代码，MiniMax 让它在指定时机自动执行。**

比如工具刚返回结果，先让扩展处理一下，再把结果交给模型。模型不需要知道这个扩展存在，也不用主动调用它。

下面三个例子都是当前生产代码实际安装的扩展，见 [production-composition.ts:595](../../packages/local-runtime-v2/src/service/turn-system/production-composition.ts#L595)。

**第一个例子，工具返回的日志太长。**

假设用户让 Agent 运行测试。Bash 执行成功，但返回大量日志。

如果没有这项处理，日志可能直接占满模型上下文。工具输出预算扩展会检查长度，超过限制就保存全文，把返回给模型的内容换成短回执，告诉模型去哪里读取全文。

```text
用户：运行测试，看看哪里失败
    ↓
模型调用 bash
    ↓
bash 返回大量日志
    ↓
扩展保存日志全文，生成短回执
    ↓
模型看到回执，按需读取相关日志
```

这里没有新增一个“保存日志”工具。**扩展处理的是刚才那个 Bash 的返回值。**

注册代码只有：

```ts
init(pi) {
  pi.on('after_tool_call', afterToolCall);
}
```

这句可以直接翻译成：

> 以后每次工具调用结束，请执行我的 `afterToolCall` 函数。

执行 `init` 时不会立刻处理日志。它只是登记函数，等以后真有工具结果时才执行。

实际逻辑见 [tool-output-budget.ts:61](../../packages/agent-extension/src/tool-output-budget.ts#L61)。它还要求本轮能用 `read` 取回文件，并且不会这样替换 PTC 子工具返回给程序的数据。

**第二个例子，截图工具返回的图片需要调整。**

假设用户说“看看当前页面”。截图工具返回了图片，但图片还需要符合模型请求的图片限制。

图片处理扩展同样登记在 `after_tool_call`。它拿到工具结果，处理其中的图片，再把调整后的内容交回去。

源码的核心就是：

```ts
const content = await encodeRequestImageBlocks(
  toolContext.result.content,
  options.getImageEncoding?.(),
);
return content ? { content } : undefined;
```

你可以把它理解为：

```text
截图工具负责：拿到图片
图片扩展负责：处理图片，让后续请求使用
模型负责：看图、理解页面
```

因此截图工具不需要各自重复写一套处理逻辑。其他工具返回图片，也能经过这个扩展。

见 [request-media.ts:25](../../packages/agent-extension/src/request-media.ts#L25)。

**第三个例子，记录这一轮究竟向模型提供了哪些工具。**

你前面关心 `tool_search` 会不会改变模型的工具列表。排查时需要知道这一轮实际准备了哪些工具定义。

`session-report` 扩展就在模型请求准备好时，记录当前的系统提示词、工具名称、描述、参数定义和模型配置。

它登记的是另一个时机：

```ts
init(api) {
  api.on('on_llm_call_prepared', capture);
}
```

意思是：

> 请求准备好以后，执行我的 `capture` 函数，记录当前请求环境。

```text
MiniMax 准备系统提示词、工具定义和模型配置
    ↓
触发 on_llm_call_prepared
    ↓
扩展记录这些信息
    ↓
继续请求模型
```

这个扩展不修改工具结果，也不改变模型答案，只负责记录。见 [session-report.ts:13](../../packages/agent-extension/src/session-report.ts#L13)。

把三个例子放一起看，区别就很直接：

| 扩展 | 什么时候运行 | 做什么 |
|---|---|---|
| 工具输出预算 | 工具返回之后 | 保存过长文本，替换成短回执 |
| 图片处理 | 工具返回之后 | 处理结果中的图片 |
| 请求报告 | 模型请求准备好时 | 记录工具定义和请求配置 |

这也解释了工具和扩展的区别。**工具是模型提出调用后执行的功能；上面这些扩展是程序走到指定位置后自动执行的处理。**

这里的 `init(pi)` 使用 MiniMax 自己的扩展接口。`pi` 只是参数名，不代表这些代码直接使用了 pi 原生插件系统。
<!-- original-answer-08-end -->

---

<a id="qa-09"></a>

## 09 六个职责模块怎样共同完成一次任务

整理后的讲解与源码补充：[第 01 章](01-architecture.md)。

> **后续补充或边界说明**
>
> 下文列举的是本轮整体需要的材料，不表示聊天历史由 `assembleTurn()` 读取或产出。历史由宿主准备；装配层汇总工具、提示词、提醒和 hooks，再由宿主把这些材料交给执行层。

**用户原问题**

> 整个minimax code 可以分成几个模块，他们之间是怎么交互的

**当时的完整回答**

<!-- original-answer-09-start -->
**为了看清主流程，可以把 MiniMax Code 分成六个模块。** 这是按职责划分，不是说仓库只有六个包，也不是六个独立服务。终端模式下，大部分模块就在同一个进程里，通过函数和回调交互。

| 模块 | 用大白话说 | 主要代码包 |
|---|---|---|
| ① 交互入口 | 接收你的要求，把过程和结果显示出来 | `tui`、`code-sdk`、`code-sdk-python` |
| ② 本地宿主 | 管理会话，安排这一轮任务，保存进度和历史 | `local-runtime-v2`，并复用部分 `local-runtime` 能力 |
| ③ 能力装配 | 决定这一轮给模型哪些工具、提示词、提醒和扩展回调 | `agent-runtime`、`agent-extension` |
| ④ pi 适配层 | 把 MiniMax 的数据和工具转换成 pi 能用的形式，再把 pi 事件转换回来 | `agent-core` |
| ⑤ Agent 执行引擎 | 反复请求模型、执行模型提出的工具调用、回填结果 | pi 的 `agent`、`ai` |
| ⑥ 工具与专项能力 | 真正读文件、改代码、执行命令、操作浏览器、调用 MCP | `agent-tools`、`agent-modules/*`、`browser-core` |

先看它们怎么连接，再用一个例子走一遍。

```text
用户 / 脚本 / IDE
        │
        ▼
① 交互入口
        │ 用户消息、会话标识
        ▼
② 本地宿主 ─────────── 读取和保存会话历史、运行状态
        │
        ├── 调用③能力装配
        │      得到工具、提示词、提醒、扩展回调
        │
        ▼
④ pi 适配层
        │ 创建并配置 pi Agent
        ▼
⑤ pi 执行循环 ←────────────→ 模型服务
        │
        │ 模型要求调用工具
        ▼
宿主提供的工具调用策略与 hooks
        │ 允许执行时
        ▼
⑥ 具体工具 ───────────────→ 文件 / Shell / 浏览器 / MCP
        │
        └──── 工具结果回到⑤，模型继续判断下一步
```

注意，③不是每执行一个工具就重新走一次的“中转站”。它主要负责提前装配；它登记的回调，会在后续执行时被触发。

以你输入“帮我修复测试失败，并重新运行测试”为例，假设模型选择先读代码，再修改，最后跑测试。

**第一步，入口收下你的要求。**

TUI 负责输入框、聊天显示、工具状态和审批选择等交互。它不负责实现“模型调用工具”的循环。

TUI 会在当前进程创建本地宿主，代码见 [packages/tui/src/runtime/embedded-host.ts:75](../../packages/tui/src/runtime/embedded-host.ts#L75)。

换成 SDK 时，边界有所不同。SDK 是客户端，会启动 `mcode exec` 子进程，通过流式输出取得结果，而不是把整套 Agent 引擎装进你的应用。Python SDK 对这个关系有直接说明：[packages/code-sdk-python/src/minimax_code/thread.py:1](../../packages/code-sdk-python/src/minimax_code/thread.py#L1)。

**第二步，宿主准备“这次任务的背景”。**

宿主要处理的事情包括：

- 这是哪个项目、哪个会话。
- 之前聊过什么、已经执行过什么。
- 使用哪个模型，当前有哪些工具和权限策略。
- 如何取消、保存结果，以及必要时压缩上下文。

例如，“接着上一次修”需要宿主先读出历史，再交给执行器。[packages/local-runtime-v2/src/service/turn-system/agent-host/preparation/turn-preflight.ts:138](../../packages/local-runtime-v2/src/service/turn-system/agent-host/preparation/turn-preflight.ts#L138)

所以，**跨轮对话的记忆主要归宿主管，不是靠同一个 pi Agent 一直活着。**

**第三步，装配这一轮要用的能力。**

你可以把装配结果理解成一份执行材料：

```text
本轮提示词
此前的聊天记录
本轮可用的工具
执行前后的处理回调
需要补充给模型的提醒
```

比如宿主已经准备好读文件、编辑和执行命令的工具，扩展再登记这些处理：

- 工具输出太长时，保存完整内容，返回短回执。
- 工具返回图片时，调整图片编码。
- 模型请求准备好时，记录请求环境。

这些扩展确实安装在生产链路中，见 [packages/local-runtime-v2/src/service/turn-system/production-composition.ts:595](../../packages/local-runtime-v2/src/service/turn-system/production-composition.ts#L595)。

`agent-runtime` 的 `assembleTurn()` 把工具、提示词、提醒和 hooks 汇总后返回。**它名字里有 runtime，但这里做的是装配，不是模型循环。** 见 [packages/agent-runtime/src/registry.ts:345](../../packages/agent-runtime/src/registry.ts#L345)。

**第四步，适配层把材料交给 pi。**

MiniMax 有自己的工具和历史结构，不能直接假设 pi 都认识，所以中间有 `PiTurnRunner`。

最直观的接点就是：

```ts
new Agent({
  initialState: {
    systemPrompt: turn.input.systemPrompt,
    model: turn.llm.model,
    thinkingLevel: turn.thinkingLevel,
    tools: turn.tools,
    messages: turn.initialMessages,
  },
  // 其他执行配置
});
```

实际代码见 [packages/agent-core/src/pi-turn-runner/agent.ts:52](../../packages/agent-core/src/pi-turn-runner/agent.ts#L52)。

这一步也解释了双方关系：**MiniMax 准备任务环境，pi 在这个环境里执行。**

**第五步，pi 驱动模型与工具之间的循环。**

在这个例子里，可能发生：

```text
请求模型
  → 模型要求读代码
  → 执行 read，回填文件内容
请求模型
  → 模型要求修改代码
  → 执行 edit，回填修改结果
请求模型
  → 模型要求运行测试
  → 执行 bash，回填测试输出
请求模型
  → 模型给出最终回复
```

这个循环在 [third_party/pi-mono/packages/agent/src/agent-loop.ts:209](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L209)。源码里能直接看到“请求模型 → 找出 tool calls → 执行 → 把结果追加进 messages”。

pi 的 `ai` 部分负责对接模型服务。模型提出工具调用，pi 组织执行，但真正读写本地文件的仍是宿主提供的工具实现。

**第六步，工具干活，扩展处理结果，事件返回界面。**

pi 调用的是包装后的工具。包装函数最终转回 MiniMax 的实现：

```ts
await b.impl.execute(callCtx, input, toolSignal, onUpdate);
```

见 [packages/agent-core/src/pi-turn-runner/tools.ts:175](../../packages/agent-core/src/pi-turn-runner/tools.ts#L175)。

因此，一次测试命令的关系是：

```text
pi 调用包装工具
  → MiniMax 的 Bash 实现执行命令
  → 取得测试输出
  → 已登记的扩展处理结果，例如缩短过长日志
  → 工具结果回到 pi
  → pi 再请求模型
```

同时还有一条返回界面的线路：

```text
pi 的文字增量、工具开始/结束事件
  → 适配层转换
  → 宿主更新状态、保存历史并投递事件
  → TUI 显示，或 SDK 接收
```

所以你看到的“正在读文件”“测试输出”“最终回复”，不是等整个任务结束才一次性返回。

剩余的配置、认证、共享协议和存储属于这些模块的基础支撑；构建、测试、发布脚本则属于工程支撑，不在每次对话的执行循环里。`agent-modules` 也不全是模型可调用的工具，其中还包含权限、上下文预算、后台任务等领域能力。

记住这条分工就够了：**入口负责交互，宿主负责会话和任务，装配层准备能力，适配层连接 pi，pi 驱动循环，具体工具负责干活。**
<!-- original-answer-09-end -->

---

<a id="qa-10"></a>

## 10 架构图中的 HTTP、IPC、socket 和函数调用

整理后的讲解与源码补充：[第 02 章](02-entrypoints-and-transports.md)、[完整架构图](diagrams/minimax-code.html)。

> **后续补充或边界说明**
>
> 下文保留的是完整 HTML 架构图当时的交付与验收状态，不是后来各章 Mermaid 图的验收记录。原 HTML、图片、图规格和校验文件仍保存在 diagrams 目录。

**用户原问题**

> 画一个架构图吧，另外我说的调用是指 http、IPC、socket、函数调用等

**当时的完整回答**

<!-- original-answer-10-start -->
[打开架构图](diagrams/minimax-code.html) · [查看高清图片](diagrams/minimax-code.visual-check.2048x1320.light.png)

图中已明确标注**函数/回调、stdio 管道 IPC、HTTPS/SSE、WebSocket/CDP、本地文件 I/O**，并区分同进程模块与外部进程。

布局检查 9/9、四种桌面尺寸截图检查通过；交互点击未验证。[校验收据](diagrams/delivery-receipt.json)
<!-- original-answer-10-end -->

---

<a id="qa-11"></a>

## 11 完整架构图中每个模块负责什么

整理后的讲解与源码补充：[第 01 章](01-architecture.md)、[第 02 章](02-entrypoints-and-transports.md)。

**用户原问题**

> 每个模块负责的功能也说明一下

**当时的完整回答**

<!-- original-answer-11-start -->
按[架构图里的 12 个框](diagrams/minimax-code.html)说明。先区分：**框内是同一个 mcode 进程里的模块，框外是其他进程、网络服务或磁盘数据。**

### mcode 进程内部

| 模块 | 负责的功能 | 实际例子 |
|---|---|---|
| **产品入口** | 接收输入、解析命令，把运行过程转换成对应的输出形式。TUI 显示界面，exec 输出机器可读事件，ACP 对接 IDE | 你输入“修复测试”，界面随后显示正在读文件、修改代码、运行测试 |
| **本地宿主** | 管理项目、会话和每轮任务；读取历史、选择模型、接入权限策略、安排上下文压缩、处理取消并保存状态 | 你说“继续刚才的修改”，宿主找到原会话和历史，再启动新一轮执行 |
| **能力与扩展装配** | 准备本轮工具、提示词、提醒和执行回调。扩展通过回调参与执行，不一定新增工具 | 安装“日志过长就保存到文件”“图片重新编码”“记录模型请求环境”等处理 |
| **pi 适配与执行** | 把宿主的数据交给 pi，驱动“请求模型 → 调工具 → 回填结果 → 再请求模型”，并把执行事件交回宿主 | 模型先要求 read，再要求 edit，最后要求 bash；pi 依次组织执行 |
| **宿主工具实现** | 真正执行动作，并把结果转换成统一的工具结果；根据工具类型访问文件、启动命令、连接 MCP 或浏览器 | read 读取文件，edit 修改内容，bash 运行测试，浏览器工具操作网页 |

其中“pi 适配与执行”这个框，实际上合并了三层：

```text
PiTurnRunner
  把 MiniMax 的历史、工具、hooks 转成 pi 能使用的形式
        ↓ 函数调用
pi Agent
  管理模型与工具之间的执行循环
        ↓ 函数调用
pi-ai
  处理模型服务的请求协议和流式响应
```

**模型决定下一步想做什么，pi 组织执行，具体工具真正干活，宿主管理整轮任务及其状态。**

### 进程外部及数据存储

| 图中的框 | 负责的功能 | 怎么与 mcode 交互 |
|---|---|---|
| **你的脚本进程 / SDK** | 让自己的程序能够启动任务、续接会话、消费流式结果，不用自己解析完整命令行协议 | SDK 启动 `mcode exec` 子进程；stdin 发送请求 JSON，stdout 接收 JSONL 事件 |
| **IDE / ACP 客户端** | 在编辑器里提供聊天入口和任务展示，把用户操作转换成 ACP 请求 | 通过 stdio 管道传输 ACP JSON-RPC |
| **MiniMax 模型服务** | 根据提示词、历史和工具说明生成回复，或提出工具调用请求；它不会直接访问你的本地文件 | 默认路径为 HTTPS 请求、SSE 流式响应 |
| **本地会话数据** | 保存会话状态、索引、消息历史、快照等，让退出和重启后仍能恢复上下文 | 宿主通过本地文件 I/O 读写；SQLite 是嵌入式数据库，不是另一个数据库服务 |
| **本地 MCP Server** | 提供独立进程实现的扩展工具，例如某个本地系统的查询能力 | 图中这个模式通过 stdio 传输 MCP JSON-RPC |
| **远端 MCP Server** | 提供远程系统的扩展工具，例如查询业务数据或调用外部服务 | 按配置使用 Streamable HTTP 或旧式 HTTP/SSE 传输 |
| **本地 Chrome 进程** | 真正运行网页，执行页面导航、DOM 操作、脚本和截图等浏览器动作 | CLI 浏览器功能启用时，通过 WebSocket 传输 CDP 命令和事件 |

还有一个容易误解的边界：**“工具是本地模块”不代表它执行的动作也在本进程内。** Bash 工具本身是函数，但执行命令时可以启动子进程；浏览器工具本身也是函数，但控制 Chrome 时走 WebSocket。

所以阅读这张图时，可以分别问两个问题：**这个模块负责什么，以及它执行工作时跨不跨进程、通过什么通道通信。**
<!-- original-answer-11-end -->

---

[返回目录](README.md) · [按模块阅读](01-architecture.md)
