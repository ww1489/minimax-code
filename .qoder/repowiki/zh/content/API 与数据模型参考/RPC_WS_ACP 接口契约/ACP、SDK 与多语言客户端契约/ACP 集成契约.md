# ACP 集成契约

<cite>
**本文引用的文件**   
- [packages/code-acp/acp.js](file://packages/code-acp/acp.js)
- [packages/code-acp/README.md](file://packages/code-acp/README.md)
- [packages/code-sdk/src/index.ts](file://packages/code-sdk/src/index.ts)
- [packages/code-sdk/src/protocol.ts](file://packages/code-sdk/src/protocol.ts)
- [packages/code-sdk/src/thread.ts](file://packages/code-sdk/src/thread.ts)
- [packages/code-sdk/src/mcode.ts](file://packages/code-sdk/src/mcode.ts)
- [packages/code-sdk/src/types.ts](file://packages/code-sdk/src/types.ts)
- [packages/code-sdk/src/errors.ts](file://packages/code-sdk/src/errors.ts)
- [packages/tui/src/acp/runtime.ts](file://packages/tui/src/acp/runtime.ts)
- [packages/tui/src/acp/stdio.ts](file://packages/tui/src/acp/stdio.ts)
- [packages/tui/src/acp/agent.ts](file://packages/tui/src/acp/agent.ts)
- [packages/tui/src/acp/reserved-session.ts](file://packages/tui/src/acp/reserved-session.ts)
- [packages/tui/src/acp/session-settle.ts](file://packages/tui/src/acp/session-settle.ts)
- [packages/tui/src/acp/control-state.ts](file://packages/tui/src/acp/control-state.ts)
</cite>

## 目录

1. [ACP 协议定位](#acp-协议定位)
2. [项目结构总览](#项目结构总览)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [连接建立流程与参数约定](#连接建立流程与参数约定)
6. [消息帧格式与事件语义](#消息帧格式与事件语义)
7. [租户与会话关联字段](#租户与会话关联字段)
8. [能力协商与降级策略](#能力协商与降级策略)
9. [错误恢复策略](#错误恢复策略)
10. [编辑器侧最小可用连接示例](#编辑器侧最小可用连接示例)
11. [常见问题排查指南](#常见问题排查指南)
12. [调试手段](#调试手段)
13. [结论](#结论)

## ACP 协议定位

ACP（Agent Client Protocol）是 mcode CLI 对外暴露的跨进程代理协议：编辑器或宿主进程通过标准输入输出上的 JSONLines 流驱动 `mcode`，并在初始化阶段协商会话、模型、权限和扩展方法。本仓库中存在两条互补路径：

| 角色 | 实现位置 | 职责 |
|---|---|---|
| 零依赖启动器 | [`packages/code-acp/acp.js`](file://packages/code-acp/acp.js) | 查找或冷启动 `@minimax-ai/code`，把 ACP stdio 请求转发给真实 `mcode acp` |
| SDK 端命令行桥接 | [`packages/code-sdk`](file://packages/code-sdk/src/index.ts) | 解析 CLI、检查版本、启动 `mcode exec` 流式调用 |
| TUI ACP 服务端 | [`packages/tui/src/acp`](file://packages/tui/src/acp/stdio.ts) | 使用 `@agentclientprotocol/sdk` 将运行时会话映射为 ACP 事件 |
| ACP 协议数据契约 | [`packages/code-sdk/src/types.ts`](file://packages/code-sdk/src/types.ts)、[`packages/code-sdk/src/protocol.ts`](file://packages/code-sdk/src/protocol.ts) | 定义 schema、事件类型、校验规则 |

根据文档说明，`@minimax-ai/code` 同时提供 `mcode` 与 `mcode-tools` 两个可执行入口，因此 `npx @minimax-ai/code acp` 无法自动选择正确命令；`@minimax-ai/code-acp` 以单二进制零依赖形式发布，并依次尝试缓存安装、相邻安装、官方安装包和 PATH 中的 `mcode`。它还有一个重要特性：当没有已安装的 `mcode` 时，会先用 Node 自身返回 ACP `initialize`，让客户端不会因等待 npm 拉取而超时，随后再回放握手并把后续会话流量透明桥接到 `mcode acp`。

**章节来源**  
- [packages/code-acp/README.md:1-15](file://packages/code-acp/README.md#L1-L15)  
- [packages/code-acp/acp.js:1-20](file://packages/code-acp/acp.js#L1-L20)

## 项目结构总览

```mermaid
graph TB
    subgraph "编辑器与宿主"
        Editor["编辑器插件"]
        AcpSdk["@agentclientprotocol/sdk"]
    end

    subgraph "桥接层"
        CodeAcp["@minimax-ai/code-acp<br/>acp.js"]
        TuiStdio["TUI ACP 标准 IO 入口"]
    end

    subgraph "CLI 与 SDK"
        McodeToolsHost["mcode-tools-host"]
        LocalRuntime["local-runtime / local-runtime-v2"]
        CodeSdk["@minimax-ai/code-sdk"]
        Protocol["协议与错误类型"]
    end

    subgraph "运行时"
        RuntimePort["TuiAcpRuntime 端口"]
        Sessions["会话、会话活动与轮次"]
    end

    Editor --> AcpSdk
    AcpSdk --> CodeAcp
    AcpSdk --> TuiStdio
    CodeAcp --> LocalRuntime
    TuiStdio --> RuntimePort
    RuntimePort --> Sessions
    CodeSdk --> Protocol
    CodeSdk --> McodeToolsHost
```

**图示来源**  
- [packages/code-acp/acp.js:1-20](file://packages/code-acp/acp.js#L1-L20)  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/code-sdk/src/index.ts:1-16](file://packages/code-sdk/src/index.ts#L1-L16)

整体可分为三层：

1. **传输层**：`acp.ndJsonStream` 在浏览器可读可写流与 Node 流之间做 JSONLines 双向桥接；宿主的 stdin/stdout 被转换为 Web 流后交给 `@agentclientprotocol/sdk` 的连接管理器。
2. **适配层**：[`packages/tui/src/acp/agent.ts`](file://packages/tui/src/acp/agent.ts) 创建 ACP Agent 应用，把编辑器的 `session/new`、`prompt/start`、`tool/result` 等请求映射到内部 `TuiAcpRuntime`。
3. **运行时层**：`TuiAcpRuntime` 聚合会话、配置、对话、轮次、交互、事件、队列、委托、目标与资源管理 API，供 ACP 适配器消费。

**章节来源**  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/tui/src/acp/runtime.ts:1-30](file://packages/tui/src/acp/runtime.ts#L1-L30)

## 核心组件

### code-acp 启动器

`packages/code-acp/acp.js` 是宿桥入口。它的职责不是重新实现 ACP 会话逻辑，而是可靠地把宿主进程连到正确的 `mcode` 实例。

关键行为包括：

| 行为 | 相关代码位置 | 设计目的 |
|---|---|---|
| 候选安装解析 | [packages/code-acp/acp.js:184-250](file://packages/code-acp/acp.js#L184-L250) | 从包 `bin.mcode` 字段取出真实入口 |
| 已缓存发布回用 | [packages/code-acp/acp.js:218-227](file://packages/code-acp/acp.js#L218-L227) | 避免重复安装同一版本号 |
| 相邻依赖解析 | [packages/code-acp/acp.js:229-238](file://packages/code-acp/acp.js#L229-L238) | 复用开发工作区内的 CLI |
| 官方安装包解析 | [packages/code-acp/acp.js:251-320](file://packages/code-acp/acp.js#L251-L320) | 优先使用安装包自带的 Node/Wrapper，避免强制切换运行时 ABI |
| PATH 探测 | [packages/code-acp/acp.js:322-365](file://packages/code-acp/acp.js#L322-L365) | 兼容全局安装及 Homebrew/Linux 标准布局 |
| 版本兼容性检查 | [packages/code-acp/acp.js:166-182](file://packages/code-acp/acp.js#L166-L182) | 支持精确匹配与宽松比较 |
| 并发冷启动锁 | [packages/code-acp/acp.js:386-455](file://packages/code-acp/acp.js#L386-L455) | 防止多个 ACP 客户端同时 npm install 同一版本 |
| npm 环境隔离 | [packages/code-acp/acp.js:481-520](file://packages/code-acp/acp.js#L481-L520) | 只允许已知 proxy key，避免泄漏环境变量 |

### code-sdk 协议解析

SDK 承担“外部调用者”职责：它不直接发起 ACP 会话，而是负责启动 `mcode exec` 子进程，解析其 JSONLines 输出，并把它转成 TypeScript 可用的 `ThreadEvent`。

`packages/code-sdk/src/protocol.ts` 中定义了以下不可变语义：

| 常量或函数 | 语义 |
|---|---|
| `SUPPORTED_SCHEMA_VERSION` | 当前 SDK 仅接受数值 `1`；新 CLI 若写入其他值会被显式拒绝 |
| `parseEventLine` | 解析一行 JSON，拒绝非对象、未知 schema、缺失 `type` 或 `sessionId`、非法 `item` 与 `result` |
| `isItem` | 要求对象包含字符串型 `id` 与 `type` |
| `isResult` | 要求 `schemaVersion === SUPPORTED_SCHEMA_VERSION`，且包含字符串型 `status`、`sessionId`、`turnId` |

这个设计形成了一条清晰的不可变原则：**新增事件名可以向前兼容，但 schema、必需字段、结果枚举含义必须向后兼容**。如果未来要扩展 `ExecResult`，应使用可选字段或升级 schema 的方式，而不是替换现有字段类型。

**章节来源**  
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

### TUI ACP 运行时抽象

ACP 侧并不直接了解本地运行时的模块边界，而是依赖一个统一的端口类型集合：

```mermaid
classDiagram
    class TuiAcpRuntime {
        +会话查询与创建
        +配置选项
        +对话快照
        +轮次订阅
        +用户交互处理
        +事件上报
        +任务队列
        +目标管理
        +会话委托
        +活跃运行控制
    }

    class TuiSession {
        +sessionId
        +model
        +interactionMode
        +usage
        +mcpServers
    }

    class PendingRuntimeSession {
        +workspaceDir
        +model
        +creation
        +written
    }

    TuiAcpRuntime --> TuiSession : "读取与创建"
    TuiAcpRuntime ..> PendingRuntimeSession : "延迟材料化"
```

**图示来源**  
- [packages/tui/src/acp/runtime.ts:1-30](file://packages/tui/src/acp/runtime.ts#L1-L30)  
- [packages/tui/src/acp/reserved-session.ts:1-40](file://packages/tui/src/acp/reserved-session.ts#L1-L40)

`PendingRuntimeSession` 是“预留 ID，延迟创建”的关键结构：调用方可能先打开 thread 却从不使用，为了避免在会话列表中留下空标题会话，实际 Session 只在第一次需要运行时状态时创建。失败时可删除刚创建的 Session，同时保留 reservation，使下次使用可以直接走完成分支。

**章节来源**  
- [packages/tui/src/acp/reserved-session.ts:1-150](file://packages/tui/src/acp/reserved-session.ts#L1-L150)

## 架构总览

```mermaid
sequenceDiagram
    participant Host as "编辑器或宿主进程"
    participant AcpSdk as "@agentclientprotocol/sdk"
    participant Launcher as "code-acp 启动器"
    participant Cli as "mcode CLI"
    participant Adapter as "TUI ACP 适配器"
    participant Runtime as "本地运行时"

    Host->>AcpSdk: "创建 JSONLines 连接"
    AcpSdk->>Launcher: "initialize 请求"
    alt "未找到兼容 mcode"
        Launcher->>Cli: "并行触发 npm 冷启动"
        Launcher-->>AcpSdk: "临时 initialize 响应"
    else "已存在兼容 mcode"
        Launcher->>Cli: "转发 initialize"
        Cli-->>Launcher: "initialize 响应"
        Launcher-->>AcpSdk: "转发响应"
    end
    AcpSdk->>Adapter: "session/new"
    Adapter->>Runtime: "createSession"
    Runtime-->>Adapter: "reserved session"
    AcpSdk->>Adapter: "prompt/start"
    Adapter->>Runtime: "admit turn"
    Runtime-->>Adapter: "轮次开始"
    Adapter->>AcpSdk: "事件流推送"
    AcpSdk-->>Host: "回调 item、usage 等事件"
```

**图示来源**  
- [packages/code-acp/acp.js:1-20](file://packages/code-acp/acp.js#L1-L20)  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/tui/src/acp/reserved-session.ts:40-120](file://packages/tui/src/acp/reserved-session.ts#L40-L120)

该流程表明：ACP 的“连接”并不是 TCP 端口，而是宿主侧 `@agentclientprotocol/sdk` 与子进程的 JSONLines 生命周期；`acp.js` 只负责保证这条子进程确实存在、ABI 兼容、能接收请求并把 stdout 透传回去。

## 连接建立流程与参数约定

### host 传入 CLI 的参数方向

文档目标中提到 `--mcode-tools`、`--tenant-id`、`--project-path`、`--session-id`、`--capability` 等参数，这是典型的 ACP CLI 或工具链参数命名风格。在本仓库的当前实现中，ACP 连接的实际参数集中在两处：

1. **TUI ACP stdio 启动**：由 `serveTuiAcpStdio` 接收 runtime、version、stdin、stdout、abort signal、区域切换回调、API key 与认证信息。这里不存在硬编码 `--mcode-tools` 或 `--tenant-id` 标志；租户标识、工作区和会话由上层构建 runtime 时注入，而不是通过 ACP 启动命令行传递。
2. **SDK 的 `mcode exec` 调用**：由 [`packages/code-sdk/src/thread.ts`](file://packages/code-sdk/src/thread.ts) 组装参数，包含线程配置、会话 ID、提示词文件和运行选项，最终由 CLI 子进程承载。

这意味着：**ACP 的 `initialize` 与后续消息通过 JSON 帧携带身份与上下文，而不是全部通过进程命令行传递**。对于多账号场景，ACP 侧更常见的做法是在宿主启动 ACP 进程时决定所属账号/区域，再通过环境变量或初始化配置进入会话；`@minimax-ai/code-acp` 也提供认证方法列表，包含中国大陆与 Global 两种登录方式及对应 API key 环境变量。

`acp.js` 中导出的认证方法结构如下：

| 认证方法类型 | 用途 |
|---|---|
| `terminal` — 中国大陆登录 | 以终端方式登录中国大陆区域 |
| `terminal` — Global 登录 | 以终端方式登录 Global 区域 |
| `env_var` — 中国大陆 API key | 从 `MCODE_PROVIDER_API_KEY` 读取密钥 |
| `env_var` — Global API key | 同上，但标记为 Global 区域 |

这种按区域命名的方式可以避免“父进程默认使用某个区域，而 ACP 继承脏状态”的问题。

### schemaVersion 与 protocol 常量

| 常量 | 值 | 约束 |
|---|---|---|
| `SUPPORTED_SCHEMA_VERSION` | `1` | 所有 `ThreadEvent` 与 `ExecResult` 都必须一致 |
| `MCODE_EXEC_EXIT_CODES` | `{ success: 0, invocation: 2, config: 3, runtime: 4, timeout: 6, limit: 7, internal: 70, cancelled: 130, brokenPipe: 141 }` | 退出码为冻结常量，不应在发布后重编号 |
| `MIN_CLI_VERSION` | 通过 SDK 导出 | 最低 CLI 版本门槛 |

`ProtocolErrorCode` 的“不可变原则”在此仓库体现为：

1. 错误类别以**枚举类**表达，如 `MCodeProtocolError`、`MCodeVersionError`、`MCodeNotFoundError`。
2. 具体数字错误码集中声明为 `Object.freeze` 的字典，修改会影响上游测试、诊断日志与错误分类。
3. 事件 schemaVersion 是明确的选择点，升级时需同步更新 SDK 支持版本。
4. `ExecErrorCategory` 为 `config | runtime | internal`，用于对运行时故障做粗粒度归因。

**章节来源**  
- [packages/code-acp/acp.js:22-60](file://packages/code-acp/acp.js#L22-L60)  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/code-sdk/src/protocol.ts:1-20](file://packages/code-sdk/src/protocol.ts#L1-L20)  
- [packages/code-sdk/src/errors.ts:1-25](file://packages/code-sdk/src/errors.ts#L1-L25)

## 消息帧格式与事件语义

### 输出帧

mcode 的标准输出是**每行一个 JSON 对象**，由 `parseEventLine` 逐行解析。SDK 只做必要验证，未知事件名会原样透出，这样新版 CLI 新增事件不会影响旧版 SDK 的基础流程。

每个事件都带有共享信封：

| 字段 | 类型 | 含义 |
|---|---|---|
| `schemaVersion` | 数字 | 当前固定为 `1` |
| `sequence` | 数字 | 同一次 run 的输出顺序编号 |
| `timestampMs` | 数字 | 事件产生时间戳 |
| `runId` | 字符串 | 本次 `mcode exec` 运行的唯一 ID |
| `sessionId` | 字符串 | 归属会话 ID；首个事件出现后可作为 Thread 会话标识 |
| `turnId` | 字符串 | 事件所属轮次 ID |

### 事件类型分类

| 事件类型 | 是否携带附加负载 | 典型用途 |
|---|---|---|
| `exec.started` | 否 | 单次执行开始 |
| `session.started` | 否 | 新建会话首次 turn 成功建立 |
| `session.resumed` | 否 | 续接已有会话 |
| `turn.started` | 否 | 某条 prompt 对应的 turn 进入运行阶段 |
| `item.started` | 是 `item` | 消息、推理或 tool call 的开始 |
| `item.updated` | 是 `item` | 增量文本或中间 tool snapshot |
| `item.completed` | 是 `item` | 消息或 tool call 结束 |
| `turn.completed` | 否 | 轮次正常结束，附带用量、模型与时长 |
| `turn.failed` | 否 | 轮次失败，附带 `status`、可选 `error`、`durationMs` |
| `exec.completed` | 是 `result` | 执行终点，只有收到它才能判定完整结果 |

### 字段语义与时序关系

`thread.ts` 明确说明了 `sessionId` 的可见时机：**即使首个 turn 失败，只要第一个事件到达，就能拿到 `sessionId`**。这使得重试、续接、诊断都可以尽早绑定会话。

事件时序大致遵循以下约束：

1. `exec.started` 最先出现。
2. `session.started` 或 `session.resumed` 紧随其后。
3. `turn.started` 标识一条 prompt 真正进入运行态。
4. 多条 `item.*` 事件按 `item.id` 在同一 turn 内合并。
5. `turn.completed`、`turn.failed` 或 `exec.completed` 表示 turn 结束；`exec.completed` 才提供完整 `ExecResult`。
6. 如果进程退出但没有 `exec.completed`，SDK 会结合退出码生成明确的协议错误或运行错误。

```mermaid
flowchart TD
    ExecStart["exec.started"] --> SessionStart["session.started 或 session.resumed"]
    SessionStart --> TurnStart["turn.started"]
    TurnStart --> ItemStarted["item.started"]
    ItemStarted --> ItemUpdated["item.updated"]
    ItemUpdated --> ItemCompleted["item.completed"]
    ItemCompleted --> TurnCompleted["turn.completed"]
    TurnCompleted --> ExecCompleted["exec.completed"]
    TurnStart --> TurnFailed["turn.failed"]
    TurnFailed --> ExecCompleted
    ExecCompleted --> Final["得到 sessionId、turnId、result"]
```

**图示来源**  
- [packages/code-sdk/src/types.ts:1-200](file://packages/code-sdk/src/types.ts#L1-L200)  
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)  
- [packages/code-sdk/src/thread.ts:1-120](file://packages/code-sdk/src/thread.ts#L1-L120)

**章节来源**  
- [packages/code-sdk/src/types.ts:1-200](file://packages/code-sdk/src/types.ts#L1-L200)  
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)  
- [packages/code-sdk/src/thread.ts:1-120](file://packages/code-sdk/src/thread.ts#L1-L120)

## 租户与会话关联字段

### tenantId 的路由作用

在本仓库的公开契约层面，`types.ts` 并未声明全局 `tenantId` 字段；真正的租户路由更多由 `@minimax-ai/code` 的配置、账号、凭据和区域控制。ACP 侧则通过 `initialize` 与认证流程绑定当前 ACP 进程所使用的区域与账户。

值得特别注意的行为是：认证方法名称中直接包含区域区分——中国大陆与 Global 各自维护独立的 `login` 参数与 `MCODE_PROVIDER_API_KEY` 取值语义。这意味着：

1. 同一个 ACP 进程不应混用中国大陆与 Global 凭据。
2. 如果宿主需要在不同租户之间切换，应该启动不同的 ACP 子进程或切换 runtime 实例，而不是在单会话内部隐式改租户。
3. 保存 API key 的区域信息需要同步记录，否则下一次 ACP 启动可能误用另一区域的 token。

### sessionId 与 root Session 生命周期

`sessionId` 在本项目中承担三个职责：

1. **SDK 侧 Thread 标识**：首次 `exec.started` 或 `session.started` 事件中回填。
2. **CLI 子进程续接标识**：`resumeThread` 与 `Thread.start` 都会把 `--session` 传给 CLI，从而延续根会话而非每次创建新根会话。
3. **ACP 运行时投影键**：TUI 适配器根据 `sessionId` 获取或创建运行时 `TuiSession`，并用于队列、会话活动、轮次 watch 和统计。

`reserved-session.ts` 进一步体现了“reservation 不等于创建”的生命周期：

- `session/new` 可以先只申请 ID。
- 首次需要模型、MCP 服务器或持久化会话状态时，才会执行 `createReservedSession`。
- 创建成功后删除待创建标记；若失败则在受控范围内删除刚刚创建的 Session，并重置 `written` 标记，以便下次重试直接走 `getSession` 分支。

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> Creating : "第一次需要运行时状态"
    Creating --> Created : "createSession 成功"
    Creating --> Deleted : "后置步骤失败"
    Created --> Running : "收到 turn 事件"
    Running --> Completed : "turn.completed"
    Running --> Failed : "turn.failed"
    Completed --> [*]
    Failed --> [*]
    Deleted --> [*]
```

**图示来源**  
- [packages/tui/src/acp/reserved-session.ts:40-140](file://packages/tui/src/acp/reserved-session.ts#L40-L140)

**章节来源**  
- [packages/tui/src/acp/reserved-session.ts:1-150](file://packages/tui/src/acp/reserved-session.ts#L1-L150)  
- [packages/code-sdk/src/types.ts:1-200](file://packages/code-sdk/src/types.ts#L1-L200)  
- [packages/code-sdk/src/thread.ts:1-160](file://packages/code-sdk/src/thread.ts#L1-L160)

## 能力协商与降级策略

ACP 的能力协商发生在 `initialize` 之后，主要通过 ACP 提供的 `getCapabilities` 与扩展接口协商，而不是单纯依靠 CLI 命令行开关。

### 静态能力

`acp.js` 导出三类静态能力集合：

| 集合 | 代表能力 | 适用场景 |
|---|---|---|
| `BASE_EXTENSION_METHODS` | `session/activate`、`mcode/session/*` 队列与委托扩展 | 基础编辑器会话集成 |
| `GOAL_EXTENSION_METHODS` | `mcode/session/goal/*` | Goal 目标管理能力 |
| `BASE_EXTENSION_NOTIFICATIONS` | `current_session_update`、`queue_update`、`delegation_update` | 后台状态变化通知 |

这些数组可作为客户端能力清单的依据：如果客户端不需要 Goal 队列，就不必实现对应 UI。

### 动态运行时能力

运行时能力来自 `TuiAcpRuntime`，尤其是 `getPlanModeCapabilities`。ACP 控制状态会把 plan 模式可用性、许可模式和模型列表组合为 `SessionModeState` 与配置选项。

### 降级行为

| 情况 | 当前降级策略 |
|---|---|
| plan 模式不可用 | `modeState` 中省略 Plan 可用模式 |
| 许可模式无法获取 | `Promise.all` 捕获错误，返回 `undefined`，仍继续提供模型选项 |
| 持久化模型的 `listModels` 失败 | 改为从全局 roster 读取模型 |
| 未指定 model 时 | 使用 roster 中选中的模型 |
| 预创建选择未落到运行时 | `withRosterModel` 补充选择 |
| 保留会话创建失败 | 删除新 Session 并保持 reservation，使下次请求重试 |

对于 lightweight、browser、mcp 等能力：

- **mcp** 通过 `configureSessionMcpServers` 注入，属于会话级资源配置；创建前收集，创建后应用，失败会进入回滚分支。
- **lightweight** 通常在配置层表现为不同的 context 或 permission 配置；ACP 侧通过 `configOptions` 把许可模式、模型和思考力度暴露为可调项。
- **browser** 在当前 SDK 输出类型中没有直接映射字段，但运行时仍可单独启用。

需要注意的是，这类能力的“未满足降级”应当始终保留最小可用体验，而不是返回通用 internal error。

**章节来源**  
- [packages/code-acp/acp.js:22-45](file://packages/code-acp/acp.js#L22-L45)  
- [packages/tui/src/acp/control-state.ts:1-120](file://packages/tui/src/acp/control-state.ts#L1-L120)  
- [packages/tui/src/acp/reserved-session.ts:120-150](file://packages/tui/src/acp/reserved-session.ts#L120-L150)

## 错误恢复策略

### 断线重连

ACP 本身是进程内标准 IO 流，断线通常表现为：

- 底层 `connection.closed` 或 `signal.reason` 触发关闭。
- `mcode exec` 子进程退出而没有输出完整 `exec.result`。
- JSONLines 解析抛出协议错误。

TUI ACP 标准 IO 入口在 connection closed 时会清理 abort listener；如果断开原因是 abort，会将原因一并传给 `close(reason)`。编辑器侧应据此判断“取消”还是“意外断线”，必要时重建连接。

### 心跳丢失检测

ACP 没有固定“心跳”字节，心跳语义体现在两个层面：

1. **连接健康**：`@agentclientprotocol/sdk` 的 `connection.closed` promise 会在通道关闭时 resolve。
2. **会话活动**：ACP 侧通过 `watchSessionTurn` 与 `getSessionActivity` 观察会话是否仍在推进。`session-settle.ts` 以 poll 间隔周期性读取会话活动，遇到网络或运行时错误时，会先假设自己尚不了解状态，在确认过至少一次 polling 后再决定是否终止 Prompt。

```mermaid
flowchart TD
    Connect["建立 ACP 连接"] --> Init["initialize 完成"]
    Init --> Watch["订阅会话或轮次事件"]
    Watch --> Active{"有事件到达？"}
    Active -->|"是"| Handle["投递事件"]
    Handle --> Watch
    Active -->|"否"| Timeout["超过最大等待"]
    Timeout --> CheckActivity["读取会话活动"]
    CheckActivity --> ActivityOk{"能证明空闲？"}
    ActivityOk -->|"是"| End["结束 prompt 或 turn"]
    ActivityOk -->|"否"| Poll["等待下一轮"]
    Poll --> Watch
    ActivityOk -->|"读取失败且尚未 polled"| EarlyEnd["提前以 admitted turn 结尾"]
```

**图示来源**  
- [packages/tui/src/acp/session-settle.ts:1-154](file://packages/tui/src/acp/session-settle.ts#L1-L154)

### RUNTIME_EVENT_SCHEMA 校验失败的回退路径

`parseEventLine` 是 SDK 与 CLI 输出的安全边界：

| 失败原因 | 抛出的错误 | 建议处理方式 |
|---|---|---|
| stdout 非 JSON | `MCodeProtocolError` | 中止本轮；检查 CLI stderr 与中断信号 |
| 事件非对象 | `MCodeProtocolError` | 视为严重协议破坏，不再消费该行 |
| `schemaVersion` 不支持 | `MCodeVersionError` | 提示升级 SDK 或锁定 CLI 版本 |
| 缺少 `type` 或 `sessionId` | `MCodeProtocolError` | 该事件无效，不应影响后续事件 |
| `item.*` 的 item 非法 | `MCodeProtocolError` | 丢弃该项，但不一定中断整条 stream |
| `exec.completed` 的 result 非法 | `MCodeProtocolError` | 说明最后一步损坏，不能信任完整结果 |

此外，`errors.ts` 提供了 `errorForExit`，能把无结果的进程退出映射为更具诊断性的错误，包括 invoked 拒绝、cancelled、broken pipe、success 无结果、config/runtime/internal 等。

**章节来源**  
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)  
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)  
- [packages/tui/src/acp/session-settle.ts:1-154](file://packages/tui/src/acp/session-settle.ts#L1-L154)

## 编辑器侧最小可用连接示例

由于本仓库不提供单独的 ACP JS SDK 示例文件，这里给出最小可用的操作步骤，并按当前源码结构标注对应实现。

### 步骤一：建立 JSONLines 流连接

编辑器通过 `@agentclientprotocol/sdk` 把可写流和可读流封装为 `ndJsonStream`，然后调用 agent 的 `connect`：

1. 使用 Node `Writable.toWeb` 与 `Readable.toWeb` 包装 stdout/stdin。
2. 调用 `acp.ndJsonStream`。
3. 使用 `createTuiAcpAgent({ runtime, version })` 创建 ACP agent。
4. 调用 `connect(stream)` 取得连接句柄。

对应源码路径见：

- [`packages/tui/src/acp/stdio.ts`](file://packages/tui/src/acp/stdio.ts)

### 步骤二：初始化与能力检查

连接建立后，SDK 会先执行 ACP `initialize`。编辑器应当：

1. 检查客户端能力。
2. 读取服务端暴露的扩展方法。
3. 使用 `getCapabilities` 获得 model、permission mode、plan 模式等信息。
4. 若平台不允许某些功能，只渲染可用能力，不要假定全局可用。

### 步骤三：创建 session

ACP session 创建流程应尽量区分两阶段：

1. `session/new` 获得 reserved session。
2. 首次 `set_config_option` 或 `prompt/start` 触发现实 Session 创建。

这样编辑器不会因为“预览一个 project 但未提问”而在后端留下大量空标题会话。

### 步骤四：发送 prompt 并订阅 event stream

最小流程如下：

1. 调用 `prompt/start`。
2. 循环消费 event stream，直到服务端发来 turn 结束或 session 结束。
3. 按 `item.type` 分类渲染 agent message、reasoning 与 tool_call。
4. 等待 `exec.completed` 后再显示最终结果。

### 步骤五：捕获错误

编辑器应同时处理三类错误：

| 错误来源 | 表现 | 处理建议 |
|---|---|---|
| 连接关闭 | `connection.closed` resolve | 尝试重连；如果是 `signal.reason` 则当作取消 |
| 协议失效 | 事件解析异常 | 关闭连接，清理正在进行的 prompt |
| 运行时失败 | `turn.failed` 或 `exec.completed` status 非成功 | 显示错误信息，允许重试新的 prompt |

### 步骤六：销毁连接

在编辑器隐藏、窗口销毁或用户切换项目时应显式关闭连接；若 TUI 使用了 `AbortSignal`，应把 `options.signal` 传给 serve 入口，以便一次性解绑监听器。

```mermaid
sequenceDiagram
    participant Editor as "编辑器"
    participant Bridge as "ACP 标准 IO 桥"
    participant Agent as "TUI ACP 适配器"
    participant Runtime as "本地运行时"

    Editor->>Bridge: "open JSONLines stream"
    Bridge->>Agent: "initialize"
    Agent-->>Bridge: "initialize 响应"
    Editor->>Agent: "session/new"
    Agent->>Runtime: "创建或预留会话"
    Runtime-->>Agent: "会话快照"
    Agent-->>Editor: "session/new 完成"
    Editor->>Agent: "prompt/start"
    Agent->>Runtime: "提交 turn"
    Runtime-->>Editor: "item.started / item.updated / item.completed"
    Editor->>Agent: "tool/result"
    Agent->>Runtime: "继续会话"
    Runtime-->>Editor: "turn.completed 或 failed"
```

**图示来源**  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/tui/src/acp/agent.ts:1-200](file://packages/tui/src/acp/agent.ts#L1-L200)  
- [packages/tui/src/acp/reserved-session.ts:40-120](file://packages/tui/src/acp/reserved-session.ts#L40-L120)

**章节来源**  
- [packages/tui/src/acp/stdio.ts:1-37](file://packages/tui/src/acp/stdio.ts#L1-L37)  
- [packages/code-sdk/src/mcode.ts:1-61](file://packages/code-sdk/src/mcode.ts#L1-L61)  
- [packages/code-sdk/src/thread.ts:1-160](file://packages/code-sdk/src/thread.ts#L1-L160)

## 常见问题排查指南

### 连接失败

**可能原因**

1. `acp.js` 没有找到任何兼容 `mcode`：
   - 未进入 npm 发布缓存；
   - 相邻 `node_modules` 中版本不匹配；
   - 官方安装包不存在或非预期 layout；
   - PATH 中的 `mcode --version` 不兼容。
2. 编辑器侧使用的 ACP 参数与实际服务端的 runtime 参数不一致。
3. 子进程启动后被 kill，或标准 IO 管道被截断。

**排查动作**

- 检查缓存目录是否存在 `ready.json` 与匹配的 `package.json`。
- 检查是否命中 `resolveExistingMcode` 的某一分支。
- 对 Windows 用户确认 `buildSpawnInvocation` 生成的 `cmd.exe /d /s /c` 指令没有被 shell 二次解析破坏。
- 在 IDE 侧打印连接失败 reason，区分正常关闭与异常关闭。

### event 乱序

ACP 输出是 JSONLines，但每条事件还携带 `sequence`、`timestampMs`、`runId`、`sessionId`、`turnId`。如果发现乱序，应按以下顺序排查：

1. 确认下游没有把不同 `runId` 的事件混入同一视图。
2. 对 `item` 使用 `item.id` 做同 turn 合并，而不是简单追加。
3. 使用 `sequence` 对单条 stream 排序，但不能跨 turn 使用同一序列重建业务顺序。
4. 检查是否有两个 ACP session 共用同一个事件总线。
5. 如果出现 `exec.started` 后迟迟没有 `exec.completed`，应视为未完成，不能跳过终态事件去拼接最终结果。

### tool result 截断

Tool result 截断可能来自三类问题：

1. **CLI 子进程被杀**：查看 `exitCode` 是否为 `cancelled` 或 `brokenPipe`。
2. **stream 未被消费完**：SDK 的 `stream` generator 仅在 finally 中释放过程，若调用方未遍历完 iterator，可能导致事件未收齐。
3. **大结果被协议层丢弃**：`isResult` 会校验 `ExecResult` 的基本字段；如果结果部分损坏，`exec.completed` 仍可能到达，因此必须以 final `result.status` 为准，不能只看 process exit。

### 超时与心跳丢失

SDK 支持 `timeoutMs`，并通过 `ExecProcess` 管理超时。ACP 侧的心跳语义则由 `getSessionActivity` 的轮询与 `watchSessionTurn` 的事件流共同维持。

建议策略：

- 对长 task prompt 设置较大的 `maxWaitMs`，但不要无限等待。
- 如果长时间没有新事件，读取会话活动而不是反复猜测。
- 首次读取失败时，应先允许一次快速返回；只有在已经 polling 过一次且确认空闲时才结束。
- 如果连接关闭发生在轮次进行中，应在 `finally` 中考虑中止残留 root turn，避免后台一直持有会话锁。

**章节来源**  
- [packages/code-sdk/src/errors.ts:1-212](file://packages/code-sdk/src/errors.ts#L1-L212)  
- [packages/tui/src/acp/session-settle.ts:1-154](file://packages/tui/src/acp/session-settle.ts#L1-L154)  
- [packages/code-sdk/src/thread.ts:1-189](file://packages/code-sdk/src/thread.ts#L1-L189)

## 调试手段

### 本地日志

最直接的本地调试点是：

1. `acp.js` 的 npm 安装 stderr 截断缓冲区最多保留约 16 KiB，可作为冷启动失败的初始线索。
2. `errors.ts` 中的 `MCodeErrorDetails` 包含至多 64 KiB 的 stderr 尾部，便于报告 CLI 自身报错。
3. `truncate` 会把超长的协议事件文本截断到 200 字符，避免诊断信息爆炸，但也会掩盖大 payload 的问题。

### event 抓取

建议在编辑器侧按以下维度录制事件：

| 字段 | 用途 |
|---|---|
| `type` | 区分事件族 |
| `runId` | 分组一次独立 exec |
| `sessionId` | 按会话聚合 |
| `turnId` | 对齐一次 prompt 的生命周期 |
| `sequence` | 修复可能的缓冲乱序 |
| `timestampMs` | 计算首事件耗时与心跳间隔 |
| `item.id` | 合并同一 item 的多条更新 |
| `status` | 判断 turn 是否成功 |

注意避免把用户 prompt、tool input、tool output 中可能的敏感内容上传到遥测，除非已经过清洗。

### ACP 初始化与能力快照

建议同时记录：

- ACP initialize 的 client/server 能力摘要；
- 当前区域与认证方法是否匹配；
- 可用的扩展方法集合；
- 模型列表与计划模式是否启用；
- 许可模式是否被运行时返回。

这些字段比单纯记录 `initialize` 原始 JSON 更适合长期对比不同版本的差异。

**章节来源**  
- [packages/code-sdk/src/errors.ts:1-120](file://packages/code-sdk/src/errors.ts#L1-L120)  
- [packages/code-acp/acp.js:540-610](file://packages/code-acp/acp.js#L540-L610)  
- [packages/code-sdk/src/protocol.ts:1-63](file://packages/code-sdk/src/protocol.ts#L1-L63)

## 结论

ACP 在本仓库中是一个“进程边界协议”，而不是纯内存接口：

- `acp.js` 负责可靠的 CLI 发现、版本兼容、冷启动锁、npm 环境隔离和 stdio 桥接。
- `code-sdk` 负责 CLI 子进程的生命周期、JSONLines 协议校验、退出码映射和面向调用者的错误类型。
- `tui/src/acp` 负责把 ACP 请求翻译为本地运行时操作，并用 session reservation、能力查询、会话活动轮询、Prompt settle 等机制保证用户体验稳定。
- 契约的核心是不可变原则：schema version、事件信封、`ExecResult` 关键字段、退出码枚举都应向后兼容，扩展应以新增可选字段为主。
- 多账号与多租户场景不应在单会话内混用不同区域或凭据；更稳健的做法是以 ACP 进程或 runtime 实例为单位绑定身份。
- 故障恢复的合理路径是：先读会话活动，再决定结束或重试；对协议损坏保持防御性解析；对无结果退出给出可诊断的错误。