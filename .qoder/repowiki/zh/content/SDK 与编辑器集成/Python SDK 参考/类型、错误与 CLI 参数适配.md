# 类型、错误与 CLI 参数适配

<cite>
**本文引用的文件**
- [types.py](file://packages/code-sdk-python/src/minimax_code/types.py)
- [errors.py](file://packages/code-sdk-python/src/minimax_code/errors.py)
- [_args.py](file://packages/code-sdk-python/src/minimax_code/_args.py)
- [__init__.py](file://packages/code-sdk-python/src/minimax_code/__init__.py)
- [pyproject.toml](file://packages/code-sdk-python/pyproject.toml)
- [README.md](file://packages/code-sdk-python/README.md)
</cite>

## 目录
1. [文档目标与范围](#文档目标与范围)
2. [类型契约：types.py](#类型契约typespy)
3. [错误体系：errors.py](#错误体系errorspy)
4. [选项校验与 CLI 参数构建：_args.py](#选项校验与-cli-参数构建_argspy)
5. [环境与构建配置：pyproject.toml](#环境与构建配置pyprojecttoml)
6. [架构与数据流](#架构与数据流)
7. [依赖分析](#依赖分析)
8. [常见问题与最佳实践](#常见问题与最佳实践)
9. [结论](#结论)

### 文档目标与范围

本参考聚焦 Python SDK `minimax_code` 的公共接口边界：

- 数据类型契约由 `types.py` 提供，采用 `TypedDict`、`Literal`、`NotRequired` 与 frozen dataclass 表达协议。
- `errors.py` 维护 `mcode exec` 退出码、异常层次以及两类无结果错误的映射函数。
- `_args.py` 把 `ThreadOptions`、`RunOptions` 转换为健壮的 `--flag=value` 命令清单。
- `pyproject.toml` 声明了 Python ≥3.10、`typing_extensions>=4.7`、hatchling 构建、mypy strict 和 ruff target 3.10。

这些内容共同实现 TypeScript SDK 契约的向后兼容镜像：新增事件、未知字段或更严格的运行时判断不会破坏已有解析逻辑。

[本节为概念性范围说明]

### 类型契约：types.py

#### 顶层字面量与基础结构

`types.py` 使用模块级 docstring 明确其职责是契约注释、JSON 传递结构和 TypeScript 对齐约定。核心字面量包括：

| 别名 | 含义 |
| --- | --- |
| `ExecResultStatus` | 运行终态：`succeeded`、`failed`、`timeout`、`cancelled`、`limit_exceeded` |
| `ExecErrorCategory` | 失败类别：`config`、`runtime`、`internal` |
| `UsageSource` | 用量来源：`completed_responses`、`analytics_fallback`、`unavailable` |
| `ExecItemType` | 增量项类型：`agent_message`、`reasoning`、`tool_call` |
| `PermissionPolicy` | 权限策略：`smart`、`full`、`off` |
| `ContextMode` | 上下文模式：`standard`、`lightweight` |
| `PromptMode` | Prompt 模式：`tui`、`coding`、`work` |

这些 `Literal` 构成静态检查边界；而 JSON 仍按普通 dict 在传输层流动。

**本节源**
- [types.py:1-25](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L25)

#### ExecResult 与 Usage

`ExecResult` 表示一次 `exec.completed.result` 事件的最终契约：

| 字段 | 是否必需 | 语义 |
| --- | --- | --- |
| `schemaVersion` | 必需 | 固定 `Literal[1]`，用于协议版本判定 |
| `type` | 必需 | 固定 `Literal["exec.result"]` |
| `runId`、`sessionId`、`turnId` | 必需 | 会话与轮次标识 |
| `status` | 必需 | 上述五种执行状态之一 |
| `durationMs` | 必需 | 执行耗时 |
| `output` | 可选 | 任意的工具输出或结构化返回 |
| `error` | 可选 | 可选的错误对象 |
| `model` | 可选 | 实际使用的模型身份 |
| `usage` | 可选 | Token 用量信息 |
| `usageSource` | 可选 | 用量数据来源 |
| `usageIncomplete` | 可选 | 用量是否为估算或未完全统计 |

`ExecError` 中只有 `category` 和 `message` 是必需的，`code` 与 `retryable` 标记为 `NotRequired`，这样旧版 CLI 不发送重试提示时仍可解析。

`Usage` 通过 `TypedDict(total=False)` 表达全部可选字段；docstring 约束逻辑关系：`totalTokens` 应等于 `inputTokens + outputTokens`，缓存读/写用量作为独立 bucket 单独计算。

**本节源**
- [types.py:26-61](file://packages/code-sdk-python/src/minimax_code/types.py#L26-L61)
- [types.py:62-75](file://packages/code-sdk-python/src/minimax_code/types.py#L62-L75)

#### ModelIdentity

`ModelIdentity` 中的 `providerId` 和 `modelId` 是定位模型的必需键，`variant`、`providerSource`、`providerKind`、`protocol` 使用 `NotRequired`。这一设计允许上游增加提供者元信息，同时保持现有下游代码无需修改。

**本节源**
- [types.py:44-51](file://packages/code-sdk-python/src/minimax_code/types.py#L44-L51)

#### ExecItem 与 ThreadEvent

`ExecItem` 描述增量内容更新：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `str` | 条目标识 |
| `type` | `ExecItemType` | 消息、推理或工具调用 |
| `content` | 可选 | 当前快照内容 |
| `contentDelta` | 可选 | 追加文本增量 |
| `toolCall` | 可选 | 原始工具调用快照 |

`ToolCall` 使用裸 dict 并标注为实验性质，避免对字段做过早的类型收缩。

`ThreadEvent` 是流式传输的核心结构。它的 `schemaVersion`、`type`、`sequence`、`timestampMs`、`runId`、`sessionId`、`turnId` 属于事件骨架，其余都标记为 `NotRequired`。docstring 显式列出已知事件及其携带字段，并要求未知 `type` 走 default branch。

这种“必须字段 + `NotRequired` 扩展 + forward reference”的组合，使 SDK 能够接收未来 CLI 发布的额外事件，而不会因为未知键抛错或阻塞解析。

```mermaid
flowchart TD
    Start["收到 ThreadEvent dict"] --> ReadType["读取 type 与 schemaVersion"]
    ReadType --> Known{"是否为已知事件？"}
    Known -->|"是"| MatchFields["读取已知的 NotRequired 字段"]
    Known -->|"否"| PassThrough["原样保留整条 event"]
    MatchFields --> HandleItem["处理 item.started/updated/completed"]
    MatchFields --> HandleTurn["处理 turn.started/completed/failed"]
    MatchFields --> HandleResult["处理 exec.completed.result"]
    PassThrough --> Consumer["消费者自行决定"]
    HandleItem --> End(["返回消费结果"])
    HandleTurn --> End
    HandleResult --> End
    Consumer --> End
```

**图表源**
- [types.py:76-112](file://packages/code-sdk-python/src/minimax_code/types.py#L76-L112)

**本节源**
- [types.py:76-112](file://packages/code-sdk-python/src/minimax_code/types.py#L76-L112)

#### 聚合数据类

三个 frozen dataclass 对应 `ThreadItem` 联合：

| 类型 | 必需属性 | 默认值 |
| --- | --- | --- |
| `AgentMessageItem` | `id`、`text` | `incomplete=False`、`type="agent_message"` |
| `ReasoningItem` | `id`、`text` | `incomplete=False`、`type="reasoning"` |
| `ToolCallItem` | `id`、`tool_call` | `incomplete=False`、`type="tool_call"` |

它们被冻结，防止上层误改增量状态。`ThreadItem` 是这三者的联合类型，供 `Turn.items` 等位置复用。

`Turn` 封装成功的一次 `thread.run()` 结果，包含最终回复、条目、会话与轮次标识、耗时、`ExecResult`，以及可选的 `usage`、`model`，并将 `status` 固定为 `succeeded`。

`MCodeOptions.env` 实现了自定义 `__repr__`：它只展示环境变量名并替换值为占位符，从而允许安全地记录选项而不泄露密钥。

```mermaid
classDiagram
    class AgentMessageItem {
        +str id
        +str text
        +bool incomplete
        +str type
    }

    class ReasoningItem {
        +str id
        +str text
        +bool incomplete
        +str type
    }

    class ToolCallItem {
        +str id
        +RawToolCall tool_call
        +bool incomplete
        +str type
    }

    class Turn {
        +str final_response
        +list~ThreadItem~ items
        +str session_id
        +str turn_id
        +int duration_ms
        +ExecResult result
        +Usage usage
        +ModelIdentity model
        +str status
    }

    class MCodeOptions {
        +str bin
        +str data_dir
        +dict env
        +str config_path
        +__repr__() str
    }

    ThreadItem *-- AgentMessageItem : "联合"
    ThreadItem *-- ReasoningItem : "联合"
    ThreadItem *-- ToolCallItem : "联合"
    Turn o-- ThreadItem : "包含"
    MCodeOptions ..> RunOptions : "配套传入"
```

**图表源**
- [types.py:114-192](file://packages/code-sdk-python/src/minimax_code/types.py#L114-L192)

**本节源**
- [types.py:114-192](file://packages/code-sdk-python/src/minimax_code/types.py#L114-L192)

### 错误体系：errors.py

#### 基类与 pickle 支持

`MCodeError` 继承自 `Exception`，并提供以下诊断能力：

| 属性 | 类型 | 用途 |
| --- | --- | --- |
| `exit_code` | `int | None` | mcode 进程退出码 |
| `stderr` | `str` | CLI 尾部 stderr，仅用于诊断 |
| `session_id` | `str | None` | 关联会话 |
| `result` | `ExecResult | None` | 完整结果快照 |
| `items` | `list[ThreadItem]` | 生成时保留的条目快照 |

由于子类初始化签名可能不同，`__reduce__` 没有直接返回 `(cls, self.args)`，而是返回辅助函数 `_restore_error`，随后重建实例并恢复 `__dict__`。这保证异常跨子进程 pickling、日志序列化和测试比较可预测。

**本节源**
- [errors.py:14-43](file://packages/code-sdk-python/src/minimax_code/errors.py#L14-L43)

#### 派生错误类型

| 错误类 | 触发场景 |
| --- | --- |
| `MCodeInvocationError` | SDK 选项无效，或 mcode 以 exit 2 拒绝调用 |
| `MCodeRunError` | 执行终结状态为 `failed`、`timeout` 或 `limit_exceeded`，并附带 `status`、可选 `category` |
| `MCodeAbortError` | 执行被取消 |
| `MCodeProtocolError` | CLI 输出不符合 SDK 协议假设 |
| `MCodeNotFoundError` | 找不到 mcode CLI |
| `MCodeVersionError` | mcode 版本过低或协议版本不受支持 |
| `ThreadBusyError` | Thread 已有进行中的 Turn |

其中 `ThreadBusyError` 根据 `thread_id` 定制消息；没有 thread ID 时使用新 thread 的描述形式。

**本节源**
- [errors.py:45-87](file://packages/code-sdk-python/src/minimax_code/errors.py#L45-L87)

#### 退出码表与错误映射

`MCODE_EXEC_EXIT_CODES` 将 CLI 命名的退出原因映射到数值：

| 名称 | 退出码 |
| --- | --- |
| `success` | 0 |
| `invocation` | 2 |
| `config` | 3 |
| `runtime` | 4 |
| `timeout` | 6 |
| `limit` | 7 |
| `internal` | 70 |
| `cancelled` | 130 |
| `broken_pipe` | 141 |

当存在 `exec.completed` 时，`error_for_result` 优先使用该结果对象。它会把 `succeeded` 视为 `failed` 语义分支之外的“成功”情况，但只有非 `cancelled` 且带有失败语义的状态才会进入 `MCodeRunError`。若 `error.message` 为空或非字符串，则回退为基于状态的消息。

当没有 `exec.completed` 或 CLI 提前退出时，`error_for_exit` 承担判定职责：

| 输入 | 返回值 |
| --- | --- |
| `timed_out=True` | `MCodeRunError(status="timeout")` |
| 退出码为 `invocation` | `MCodeInvocationError` |
| 退出码为 `cancelled` 或小于 0 | `MCodeAbortError` |
| 退出码为 `broken_pipe` | `MCodeProtocolError` |
| 退出码为 0 | `MCodeProtocolError`，表示未发出 `exec.completed` |
| 其余退出码 | 查 `_STATUS_BY_EXIT_CODE`，缺省为 `failed/internal` |

内部判定表给出明确的分类约定：

| 退出码 | status | category |
| --- | --- | --- |
| 3 | `failed` | `config` |
| 4 | `failed` | `runtime` |
| 6 | `timeout` | 空 |
| 7 | `limit_exceeded` | 空 |
| 70 | `failed` | `internal` |

```mermaid
flowchart TD
    Exit(["CLI 退出"]) --> TimedOut{"SDK timeout_ms 强制停止？"}
    TimedOut -->|"是"| TimeoutErr["抛出 MCodeRunError<br/>status=timeout"]
    TimedOut -->|"否"| Code{"判定退出码"}
    Code -->|"2"| InvErr["抛出 MCodeInvocationError"]
    Code -->|"130 或小于 0"| AbortErr["抛出 MCodeAbortError"]
    Code -->|"141"| PipeErr["抛出 MCodeProtocolError"]
    Code -->|"0"| ProtoErr["抛出 MCodeProtocolError"]
    Code -->|"3/4/6/7/70"| StatusLookup["查状态表"]
    StatusLookup --> RunErr["抛出 MCodeRunError"]
    StatusLookup --> DefaultBranch["默认 failed/internal"]
```

**图表源**
- [errors.py:14-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L14-L167)

**本节源**
- [errors.py:14-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L14-L167)

### 选项校验与 CLI 参数构建：_args.py

#### 白名单枚举校验

`validate_thread_options` 对 `ThreadOptions` 逐项校验：

| 校验项 | 合法值 | 违规后果 |
| --- | --- | --- |
| `permission` | `smart`、`full`、`off` | 抛出 `MCodeInvocationError` |
| `mode` | `standard`、`lightweight` | 抛出 `MCodeInvocationError` |
| `prompt_mode` | `tui`、`coding`、`work` | 抛出 `MCodeInvocationError` |
| resume + `mode=lightweight` | 不允许 | 抛出 `MCodeInvocationError` |

`lightweight` 不能 resume 的原因在于该模式的设计面向轻量上下文，不应承载已有 Session 恢复路径。

`validate_run_options` 使用 `_positive_int` 确保非布尔值的正整数。`timeout_ms` 还有上限约束：

| 约束 | 表达式 | 含义 |
| --- | --- | --- |
| 最小值 | `value > 0` | 必须严格为正整数 |
| 最大值 | `MAX_TIMEOUT_MS = 2**31 - 1` | 不超过有符号 32 位正数上限 |
| `max_steps` | `_positive_int` | 正整数即可 |

**本节源**
- [ _args.py:1-44](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L44)

#### build_exec_args 的传参规则

`build_exec_args` 构造 `mcode exec` 的命令参数，遵循以下原则：

1. 首元素为 `exec`。
2. 固定输出格式为 `stream-json`，输入来自 stdin，输入格式为 json。
3. `cwd` 始终写入，使用绝对路径。
4. 可选字段通过内部 `push` 追加形如 `--flag=value` 的参数。
5. `model`、`effort`、`permission`、`prompt_mode`、`config`、system prompt 相关选项按 `ThreadOptions` 推送。
6. 没有 `session_id` 时推入 `--mode`；否则推入 `--session`。
7. `run.files` 每项追加一次 `--file`。
8. `timeout_ms` 附加 `ms` 后缀，`max_steps` 转为字符串。

采用 `--flag=value` 而不是空格分隔，可以防止用户路径或文件名以连字符开头时被 shell 或子进程解析为另一个 flag。

```mermaid
flowchart TD
    Build(["构建参数"]) --> Base["exec --output-format=stream-json<br/>--input=- --input-format=json<br/>--cwd=绝对路径"]
    Base --> Optional["推送 model / effort / permission / prompt_mode / config"]
    Optional --> Session{"是否存在 session_id？"}
    Session -->|"否"| ModeFlag["--mode"]
    Session -->|"是"| SessionFlag["--session"]
    ModeFlag --> SystemPrompts["system-prompt-file"]
    SessionFlag --> SystemPrompts
    SystemPrompts --> Files["每条 run.files 追加 --file"]
    Files --> TimeoutCheck{"是否指定 timeout_ms？"}
    TimeoutCheck -->|"是"| TimeoutFlag["--timeout=毫秒值"]
    TimeoutCheck -->|"否"| StepsCheck["检查 max_steps"]
    TimeoutFlag --> StepsCheck
    StepsCheck --> ReturnArgs(["返回参数列表"])
```

**图表源**
- [ _args.py:45-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L45-L90)

**本节源**
- [ _args.py:45-90](file://packages/code-sdk-python/src/minimax_code/_args.py#L45-L90)

### 环境与构建配置：pyproject.toml

| 配置项 | 值 | 影响 |
| --- | --- | --- |
| `requires-python` | `>=3.10` | 要求 Python 3.10 及以上 |
| `dependencies` | `typing_extensions>=4.7` | 提供 `NotRequired` 稳定实现 |
| `build-system.requires` | `hatchling>=1.27` | 统一构建后端 |
| `build-backend` | `hatchling.build` | hatchling wheel 构建 |
| `[tool.ruff.target-version]` | `py310` | 格式和 lint 目标为 3.10 |
| `[tool.mypy]` | `strict=true`、`python_version="3.10"` | 启用 mypy strict 并锁定检查版本 |
| `[dependency-groups.dev]` | pytest、ruff、mypy 等 | 开发环境可发现工具链 |
| wheel packages | `src/minimax_code` | 包结构来源于 `src/minimax_code` |

这些声明与 `types.py` 中大量使用 `TypedDict`、`Literal` 和 `dataclasses.frozen` 的要求一致：Python 3.10 提供了足够的基础类型能力，而 `NotRequired` 由运行时依赖补充。

**本节源**
- [ pyproject.toml:1-54](file://packages/code-sdk-python/pyproject.toml#L1-L54)

### 架构与数据流

Python SDK 位于 CLI 进程之外，以 subprocess 驱动 `mcode exec`：选项经由 `_args.py` 转换，错误由 `errors.py` 统一解释，类型由 `types.py` 描述。`__init__.py` 对外暴露客户端、线程、同步 API、错误类、选项类型与事件结构。

```mermaid
graph TB
    subgraph "应用代码"
        UserApp["Python 应用"]
    end

    subgraph "minimax_code 包"
        Init["__init__.py 导出"]
        Types["types.py"]
        Args["_args.py"]
        Errors["errors.py"]
        Client["client / sync / thread"]
    end

    subgraph "操作系统进程"
        McodeProcess["mcode exec"]
    end

    UserApp --> Client
    Client --> Args
    Client --> Errors
    Client --> Types
    Args --> McodeProcess
    Errors --> McodeProcess
    McodeProcess -->|"stream-json"| Client
    Types --> Client
```

**图表源**
- [ __init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)
- [ types.py:1-10](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L10)
- [ errors.py:1-6](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L6)
- [ _args.py:1-5](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L5)

**本节源**
- [ __init__.py:1-66](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L66)
- [ README.md:1-20](file://packages/code-sdk-python/README.md#L1-L20)

### 依赖分析

Python SDK 的内部依赖呈线性单向流向：

| 来源文件 | 主要依赖 |
| --- | --- |
| `types.py` | 标准库 `dataclasses`、`typing` 与 `typing_extensions.NotRequired` |
| `_args.py` | `os.path`、`errors.MCodeInvocationError`、`types.ThreadOptions`、`types.RunOptions` |
| `errors.py` | `collections.abc.Sequence`、`types.ExecResult`、`types.ThreadItem` |
| `__init__.py` | 客户端、线程、同步 API、错误和类型 |

```mermaid
graph LR
    Types["types.py"] --> Errors["errors.py"]
    Types --> Args["_args.py"]
    Args --> Errors
    Errors --> Init["__init__.py"]
    Types --> Init
    Args --> Init
```

**图表源**
- [ types.py:1-10](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L10)
- [ errors.py:1-8](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L8)
- [ _args.py:1-6](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L6)
- [ __init__.py:1-12](file://packages/code-sdk-python/src/minimax_code/__init__.py#L1-L12)

`errors.py` 反向依赖 `types.py`，而 `_args.py` 依赖 `errors.py` 的 `MCodeInvocationError`。没有循环 import，因为所有类型都通过相对导入获得。外部唯一运行时依赖是 `typing_extensions>=4.7`。

**本节源**
- [ types.py:1-10](file://packages/code-sdk-python/src/minimax_code/types.py#L1-L10)
- [ errors.py:1-8](file://packages/code-sdk-python/src/minimax_code/errors.py#L1-L8)
- [ _args.py:1-6](file://packages/code-sdk-python/src/minimax_code/_args.py#L1-L6)
- [ pyproject.toml:21-24](file://packages/code-sdk-python/pyproject.toml#L21-L24)

### 常见问题与最佳实践

#### 字段缺失时应如何获取默认值

`NotRequired` 并不意味着 `dict.get(...)` 会返回 Python 内置默认值；JSON 可能完全不包含该键。推荐做法是在解析后使用 `.get("usage")` 这类方法，并在业务层给出合适降级：

| 缺失字段 | 建议行为 |
| --- | --- |
| `usage` | 设为 `None` 或跳过用量统计 |
| `usageSource` | 使用 `unavailable` 的等价处理方式 |
| `usageIncomplete` | 默认按不完整处理 |
| `error.message` | 使用 `error_for_result` 中“status ...”的回退 |
| `error.category` | 回退为 `None`，再交给 `_STATUS_BY_EXIT_CODE` 的默认分支 |

注意 `exec.result` 中仍有 `type` 与 `status` 等必需字段，缺失时应视作协议问题而非简单取默认。

#### 未知 ThreadEvent.type 应保持 default branch

`ThreadEvent` 的 docstring 明确要求消费者检查 `type` 并为未知类型保留默认分支。原因是 CLI 未来可能加入新事件；保留 default branch 可以避免解析循环抛出未处理异常，也让旧客户端继续向前消费事件。

对于已知事件，仍应按 `item`、`result`、`model`、`usage`、`status`、`error`、`durationMs` 等 `NotRequired` 字段做安全访问。

#### Pickled 错误反序列化的注意事项

自定义 `__reduce__` 让 `MCodeError` 及所有子类可以在多进程环境中序列化。反序列化由 `_restore_error` 完成，先构造实例再恢复属性字典。使用中需要注意：

- 不要依赖 `Exception` 基类用 `self.args` 自动重建带命名参数的构造函数。
- 若自定义子类增加新的实例属性，请确保写入 `__dict__`，以便 `_restore_error` 恢复。
- `stderr` 与 `result` 可能较大，跨进程传递时应考虑仅在本地保留必要快照。

#### repr(MCodeOptions.env) 不会泄露密钥

`MCodeOptions.__repr__` 只保留 `env` 的键，并把值统一替换为占位符。这使得 `log(MCodeOptions(...))` 或调试输出安全，但仍建议在真实日志中避免打印完整命令行参数，尤其是含 token、私钥、临时文件或敏感路径的值。

#### 超时为何可能报 timeout 而非 cancelled

`error_for_exit` 的 `timed_out` 标志专门区分两种超时：

- CLI 自身因 `timeout_ms` 终止：走 `_STATUS_BY_EXIT_CODE` 或其他正常退出分支。
- SDK 在 CLI 关闭超时后强制杀死：视为 `status="timeout"`。

因此，当调用方观察到 `MCodeRunError.status == "timeout"` 且由 SDK 兜底杀进程产生时，不应把它当作用户主动取消。

#### ThreadOptions.mode 与 resume 的不兼容

如果 `resuming=True`，`lightweight` 会被显式拒绝。此时正确做法是为恢复调用指定 `standard` 或省略 `mode`，而不是硬编码轻量模式。

#### RunOptions 的正整数边界

大于 `2**31 - 1` 的 `timeout_ms` 会被拦截。这个上限避免了平台与底层系统时间精度差异导致的时间溢出。同时，布尔值会被 `_positive_int` 排除，因为 Python 中 `bool` 是 `int` 的子类。

**本节源**
- [ types.py:62-112](file://packages/code-sdk-python/src/minimax_code/types.py#L62-L112)
- [ errors.py:44-167](file://packages/code-sdk-python/src/minimax_code/errors.py#L44-L167)
- [ _args.py:9-44](file://packages/code-sdk-python/src/minimax_code/_args.py#L9-L44)
- [ README.md:60-110](file://packages/code-sdk-python/README.md#L60-L110)

### 结论

Python SDK 的关键稳定点集中在三处：

1. `types.py` 用 `Literal` 控制取值，用 `NotRequired` 容纳未来字段，并用 frozen dataclass 保护不可变结果模型。
2. `errors.py` 通过 `MCODE_EXEC_EXIT_CODES`、`_STATUS_BY_EXIT_CODE`、`error_for_result` 和 `error_for_exit` 把 CLI 退出行为收敛为清晰的可捕获异常。
3. `_args.py` 使用白名单、正整数校验与 `--flag=value` 方式，把 Python 选项变为健壮 CLI 参数。

配合 `pyproject.toml` 的 Python ≥3.10、`typing_extensions>=4.7`、hatchling 构建、mypy strict 和 ruff target 3.10 声明，这套设计的目标是：上游协议可演进、下游业务逻辑可不改动，同时在严格类型检查和明确错误语义下保持高可观测性。

[本节为总结，不引用具体源码片段]