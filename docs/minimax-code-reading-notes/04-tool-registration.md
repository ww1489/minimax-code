# 04 自己的工具，怎样交给 pi 调用？

[返回目录](README.md) · [上一章](03-pi-runtime.md) · [下一章](05-tool-disclosure-and-cache.md)

> **先记住：模型看工具说明，pi 调工具包装，包装再调本机的真实函数。可执行集合，不等于每次请求中模型可见的集合。**

## 同一个读取工具，有“说明”和“实现”两面

假设你已经写好了一个读文件函数，希望模型需要读文件时，pi 能调用它。缺的不是一个 HTTP 服务，而是把下面两份信息交给合适的接收方。

MiniMax Code 用 `RuntimeTool` 把这两面放在一起：

| 对照项 | 说明：`def` | 实现：`impl.execute` |
| --- | --- | --- |
| 存什么 | 名字、用途、参数规则 | 真正执行动作的函数 |
| 读文件的例子 | “读取文件，需要提供路径” | 收到路径，打开文件，返回内容 |
| 谁使用 | 转成工具声明后，由模型阅读 | pi 经包装回调，由本机程序执行 |
| 会发给模型吗 | provider 会把声明转成服务支持的格式 | 不会把执行函数序列化进请求 |

模型知道名字和参数，不等于能自行越过本机程序的控制来执行函数。

---

## 准备阶段：包装工具，再注入 Agent

宿主先创建 `RuntimeTool`，把工具的说明和真实实现放在一起。工具类和定义汇成目录后，再参与本轮装配。此时读文件函数已经在本机准备好了，但还没有因为创建工具就去读文件。

接下来，`newRuntimeTool()` 把宿主的 `RuntimeTool` 包装成 pi 能认识的 `AgentTool`。可以把包装理解为接好两头的接口：说明字段换成 pi 认识的名字，执行入口则接回宿主原来的函数。不是把函数上传到模型服务器，也不需要为这一步搭一个 HTTP 工具注册服务。

```mermaid
flowchart LR
    A["宿主创建 RuntimeTool"] --> B["本轮工具装配"]
    B --> C["包装成 AgentTool"]
    C --> D["交给 new Agent"]
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

目录里有一个工具，不代表本轮一定把它的说明展示给模型。下面先顺着直接交给 Agent 的工具看完，下一章再讲保留在宿主私有注册表里的工具。

### 包装说明字段：名字、描述、参数规则一一对应

例如 `read`，`def` 告诉模型怎样填写路径，`impl.execute` 才负责打开文件。包装器把说明字段这样交给 pi：

```ts
name: b.def.name,
description: b.def.description,
parameters: b.def.schema as AgentTool['parameters'],
```

也就是把 `def.name`、`def.description`、`def.schema` 分别交给 pi 的 `name`、`description`、`parameters`。最后一行的类型标注不改变这个映射关系。

### 注入工具：放进 Agent 的初始状态

宿主收集好包装后的工具，再调用 `new Agent(...)`。下面是创建 Agent 时传入的实际 `initialState` 片段：

```ts
initialState: {
	systemPrompt: turn.input.systemPrompt,
	model: turn.llm.model,
	thinkingLevel: turn.thinkingLevel,
	tools: turn.tools,
	messages: turn.initialMessages,
},
```

`tools: turn.tools` 就是把工具对象交给 pi 的位置。这些对象有说明，也有可供 pi 调用的执行函数。等到请求模型时，provider 再把工具声明转换成模型服务支持的格式。**模型收到的是名字、描述和参数规则，JavaScript 执行函数一直留在宿主进程里。**

同一个初始状态还带入 `turn.initialMessages`。因此，新建一个 Agent 对象不等于从空白对话开始；已有历史可以随本轮一起交给它。

**生产装配不会自动补齐 pi 的默认工具。** 那条路径已被关闭，避免在宿主准备的工具之外，再混入一套默认工具。

---

## 执行阶段：模型提出请求，包装回调真实函数

继续读配置文件的场景。模型看过 `read` 的说明后，返回一条 `toolCall`，其中有准确的工具名和按参数规则填写的路径。意思是“请使用 read，读取这个配置文件”。这时模型只是提出动作，文件还没有被读取。

```mermaid
flowchart TD
    A["模型给出名称和参数"] --> B["pi 查名并校验参数"]
    B --> C["等待执行前检查"]
    C --> D["包装调用真实函数"]
    D --> E["读取文件并返回"]
    E --> F["结果加入消息"]
    F --> G["再次请求模型"]
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

pi 收到调用后，先按**准确名称**找到工具，再准备并校验参数。它不是根据“这个名字听起来像读文件”去猜一个函数。宿主接入了 `beforeToolCall` 时，pi 还会 `await` 这个执行前钩子，等检查结束；如果被阻止，就不会继续执行。具体哪些动作要审批，仍由宿主策略决定。

允许继续后，pi 调用的是包装对象的 `execute()`。包装器整理本次调用的参数和上下文，再回调宿主的真实实现，也就是这行源码：

```ts
result = await b.impl.execute(callCtx, input, toolSignal, onUpdate);
```

`callCtx` 带着当前会话、轮次和工具调用 ID 等信息，让实现知道这次动作属于哪一次任务、哪一次调用。`input` 是工具参数；`toolSignal` 用于取消，`onUpdate` 用于进度更新。对读文件工具来说，到 `impl.execute` 真正运行时，才会打开文件并返回内容。

结果返回后，pi 把它与原来的工具调用对应起来，作为工具结果放进当前消息历史，再带着这段历史请求模型。模型这时才看到了文件内容，可以据此回答，也可以提出下一次工具调用。整个过程不是模型拿到函数后自己执行，而是“模型提出动作，本机执行，结果再交回模型”。

名称不存在、参数不合法、策略拒绝或读取失败，都可能让这条链返回错误结果。模型说出工具名，不代表电脑就无条件照做。

> **包装改变的是接口形状，没有把执行位置搬到模型服务器。**

---

## 三组概念，不要画等号

| 容易混淆的两件事 | 当前实现的边界 |
| --- | --- |
| 可执行集合 = 模型可见集合 | 有些工具已保留真实实现，却未在请求中展示；模型可先搜索用法，再通过固定入口调用。 |
| 有执行前 hooks = 所有工具统一审批 | 当前 TUI 对部分内置工具有例外，见[第 06 章](06-permissions-and-approval.md)。 |
| Agent 允许并行 = 每个工具都会并行 | 单个工具仍有自己的执行方式；当前包装默认是 `sequential`，即顺序执行。 |

读写同一个文件时，不能只看到顶层的 `parallel` 就推断先后关系。先分清“Agent 允许怎样调度”和“这个工具采用什么执行方式”。

下一章接着看：工具已经能执行，但说明还没展示，模型怎样找到它？

---

## 想顺着源码读

- [一个宿主工具的定义与实现](../../packages/agent-core/src/tools/types.ts#L246)
- [本地工具怎样汇成目录](../../packages/agent-tools/src/desktop/index.ts#L134)
- [工具包装与实际函数调用](../../packages/agent-core/src/pi-turn-runner/tools.ts#L159)
- [把工具交给 Agent](../../packages/agent-core/src/pi-turn-runner/agent.ts#L52)
- [生产装配关闭默认工具补齐](../../packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-execution-preparation.ts#L90)
- [pi 查找、校验并执行工具](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L759)
- [模型请求只包含工具声明](../../third_party/pi-mono/packages/ai/src/providers/openai-completions.ts#L1029)

[下一章：工具这么多，模型怎么找到要用的那一个？](05-tool-disclosure-and-cache.md)
