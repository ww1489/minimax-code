# v1 兼容适配与内置 Agent 资产

<cite>
**本文档引用的文件**
- [runtime.ts](file://packages/local-runtime-v2/src/compat/v1/runtime.ts)
- [agent-host.ts](file://packages/local-runtime-v2/src/compat/v1/agent-host.ts)
- [session.ts](file://packages/local-runtime-v2/src/compat/v1/session.ts)
- [cron.ts](file://packages/local-runtime-v2/src/compat/v1/cron.ts)
- [agent-host.test.ts](file://packages/local-runtime-v2/src/compat/v1/agent-host.test.ts)
- [builtin-agents.json](file://packages/local-runtime-v2/assets/agents/builtin-agents.json)
- [greeting.md](file://packages/local-runtime-v2/assets/agents/greeting.md)
- [greeting-zh.md](file://packages/local-runtime-v2/assets/agents/greeting-zh.md)
- [managed-prompts.json](file://packages/local-runtime-v2/assets/agents/managed-prompts.json)
- [prompt-exemptions.json](file://packages/local-runtime-v2/assets/agents/prompt-exemptions.json)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：构建、加载与扩展指南](#附录构建加载与扩展指南)

## 简介

本文档聚焦 `local-runtime-v2` 中面向 v1 的兼容性适配层，以及其内置 Agent 资产体系。v2 在重构运行时与服务边界后，仍需要承接旧 v1 Agent 宿主能力、会话迁移数据、后台任务、Cron、Questionnaire、权限等过程本地接口。`src/compat/v1` 承担了这些“桥”的职责；而 `assets/agents` 则通过 `_default`、`_v2`、`_migration`、`desktop-task`、`explore`、`mavis`、`verifier`、`worker`、`workflow` 等目录组织默认 Agent、提示词模板、Persona 和能力描述。

文档既面向希望理解兼容性边界的维护者，也面向需要新增内置 Agent、替换提示词或调整 greeting 行为的实现者。重点覆盖：

- V1 主机能力的延迟绑定、失败清理和 Telemetry 桥接。
- 可委派 Agent 引用校验与存储迁移作用域。
- session、cron、agent-host 三个适配文件的职责边界。
- 默认 Agent 声明、Prompt 白名单、Exempt 策略以及 greeting 渲染约束。
- 实际扩展步骤与构建嵌入路径注意事项。

## 项目结构

本项目以工作区形式组织，本次分析主要涉及以下两个包：

- `packages/local-runtime-v2`：V2 本地运行时实现、服务组合、V1 兼容适配、内置 Agent 资产。
- `assets/agents`：由构建期注入、并被 Prompt 管理和 V2 服务读取的静态资源。

```mermaid
graph TB
    subgraph "本地运行时 V2"
        Runtime["兼容运行时入口<br/>createV1RuntimeCompatibility"]
        AgentHost["v1 代理宿主能力适配器"]
        Session["v1 会话兼容性包装"]
        CronBridge["Cron 清理桥接"]
    end

    subgraph "内置 Agent 资产"
        Default["_default 基础模板"]
        V2Assets["_v2 V2 专属模板"]
        Migration["_migration 历史快照"]
        Mavis["mavis 多模式与技能"]
        Others["explore / verifier / worker / desktop-task / workflow"]
    end

    SubgraphManaged["managed-prompts.json<br/>Prompt 注入清单"] --> Default
    SubgraphManaged --> Mavis
    SubgraphManaged --> Others
    SubgraphExempt["prompt-exemptions.json<br/>禁止远程注入的路径"] --> Migration
    SubgraphExempt --> Mavis
    SubgraphExempt --> Others

    Runtime --> AgentHost
    Runtime --> Session
    Runtime --> CronBridge
    Default --> SubgraphManaged
    Mavis --> SubgraphManaged
    Others --> SubgraphManaged
```

**图表来源**
- [runtime.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L1-L200)
- [agent-host.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/agent-host.ts#L1-L200)
- [session.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/session.ts#L1-L200)
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)
- [managed-prompts.json:1-55](file://packages/local-runtime-v2/assets/agents/managed-prompts.json#L1-L55)
- [prompt-exemptions.json:1-42](file://packages/local-runtime-v2/assets/agents/prompt-exemptions.json#L1-L42)

### 关键目录职责

| 目录 | 职责 | 是否进入默认 Agent 列表 | 典型读者 |
|---|---|---|---|
| `_default` | 跨 Agent 共享的基础提示词模板和根/分支会话模板 | 否 | V2 提示材料组装方、Prompt 管理器 |
| `_v2` | V2 专用 SYSTEM、Worker、Verifier、Explore 及工作区提示模板 | 部分 | V2 运行时与 Prompt 注入逻辑 |
| `_migration` | 已卸载历史内置 Agent 的冻结快照 | 否 | 启动时的 identity detach 迁移流程 |
| `desktop-task` | 桌面任务的标题、checkpoint、output revision、retry、session title 提示素材 | 否 | 桌面任务 Agent |
| `explore` | Explore Agent 的 persona 与系统提示 | 否 | 探索类 Agent |
| `mavis` | 功能模块、模式、在线 mode persona 与 skills | 是 | mavis Agent |
| `verifier` | Verifier Agent 的 persona、agent.md 与 system prompt | 否 | 验证器 Agent |
| `worker` | Worker Agent 的 persona、agent.md 与 system prompt | 否 | 工作者 Agent |
| `workflow` | Code review、goal、plan-mode、prompt-hook 等流程提示材料 | 否 | Workflow 相关 Agent |

**章节来源**
- [builtin-agents.json:1-1](file://packages/local-runtime-v2/assets/agents/builtin-agents.json#L1-L1)
- [_migration/README.md:1-20](file://packages/local-runtime-v2/assets/agents/_migration/README.md#L1-L20)
- [managed-prompts.json:1-55](file://packages/local-runtime-v2/assets/agents/managed-prompts.json#L1-L55)

## 核心组件

### `createV1RuntimeCompatibility`

这是 V1 兼容层的组合入口。它接收一个“延迟对话桥”，并通过 `configureHostOptions` 生成 v1 宿主创建选项，再通过 `createServiceCompatibility` 把 v2 `CreatedLocalRuntimeHost` 转换成 v1 消费者所见的服务形状。

其主要行为包括：

1. **关闭旧的 v1 消费端行为**：例如禁用 v1 cron consumer、禁用 legacy conversation。
2. **挂入 MCP 能力延迟绑定**。
3. **注入全局事件发布者**。
4. **暴露 Agent 清理、skill 状态、Credential 迁移、CLI sunset notice 等 shell 端口**。
5. **将 agent reference resolver、background tasks、sessionV2、plugin、mcp、questionnaires、safety、greeting 等服务映射到 v1 契约**。
6. **返回 `failConversation` 与 `shutdownConversation`，统一把上层错误传递到延迟对话桥**。

该函数不直接了解每个服务的初始化细节，而是通过工厂、闭包和桥接对象降低耦合。

**章节来源**
- [runtime.ts:200-600](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L200-L600)
- [runtime.ts:600-760](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L600-L760)

### `withAgentStorageScope`

该工具封装了“v2 切换期间的 v1 Agent 存储迁移作用域”。它的目标不是加锁，而是保证调用方在执行整个迁移期间持有 dataDir 启动迁移锁。

内部行为要点如下：

- 通过 `withAgentNameConflictMigrationScope` 取得旧版冲突迁移作用域。
- 在操作前记录 `active = true`，任何后续访问都会因 `active === false` 报错。
- `inspectLegacyAgentStorage`、`applyLegacyAgentStorage`、`repairBuiltinAgentNameConflicts` 都附加活跃性检查。
- `applyCollision` 先尝试执行旧版碰撞修复；若执行失败，还会尽量关闭缓存 DB，并把主失败与关闭失败合并为 `AggregateError`。
- 成功时仍需确保返回结果存在，否则抛出明确的“missing result”错误。

这套设计使迁移失败的归因信息更完整，并避免迁移结束后仍能使用失效的作用域句柄。

**章节来源**
- [runtime.ts:100-200](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L100-L200)

### `cleanupFailedV1Startup`

当 v1 初始化中途失败时，V2 不应让已打开的子进程或指标资源泄露。`cleanupFailedV1Startup` 定义了固定顺序的清理步骤：

1. 停止 v1 Cron runtime。
2. 关闭 Channel 子系统。
3. 关闭 v1 runtime。
4. 关闭 metrics client。

每一步都是 try/catch 包装，并且即使 `warn` 本身失败也不会掩盖原始 cleanup 失败和首次启动失败。这种顺序保证了 Crons、Channels、v1 host、metrics 按合理方向释放。

```mermaid
flowchart TD
    Start(["进入清理"]) --> StopCron["停止 v1 Cron"]
    StopCron --> StopChannels["关闭 Channel 子系统"]
    StopChannels --> CloseV1["关闭 v1 运行时"]
    CloseV1 --> CloseMetrics["关闭 Metrics"]
    CloseMetrics --> Done(["清理完成"])
```

**图表来源**
- [runtime.ts:600-760](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L600-L760)

**章节来源**
- [runtime.ts:740-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L740-L820)

### `createDeferredAgentRuntimeTelemetry`

这个适配器解决的是时序问题：v1 Agent telemetry 可能在宿主能力完全绑定前就被发出。它返回一个 `facts` 对象和一个 `bind` 方法；在未 bind 之前，所有 telemetry fact 会被安全消费但不崩溃，同时不会泄漏用户内容。

其中包含三类事实：

- `onNameCompatResolve`：名称兼容性解析意图、类别、来源、是否成功，以及可选错误码。
- `onAgentRoleObservation`：角色观察状态、来源和目标角色类别。
- `onPrimaryProfileOverlay`：每次 overlay branch 都被上报，包括跳过场景；字段仅保留字段名与数量，避免把 display name 或 workspace path 直接作为遥测值。

绑定完成后，度量被映射为计数器、gauge 和 histogram；如果外部传入 `emitBusEvent`，也会一并透传。

**章节来源**
- [runtime.ts:200-330](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L200-L330)

### `resolveDelegatableAgentReference`

该函数负责从 v1 宿主的代理引用解析链出发，判断某次请求是否可以委派给对应 Agent。判定规则明确且保守：

1. 先通过 `resolver.resolveAgentReadScope` 读取范围。
2. 若 `canonicalName === primaryName`，说明请求指向主 session 自身，返回 `"unauthorized"`。
3. 再调用 `resolveTaskTarget` 验证任务目标。
4. 成功返回 `"authorized"`。
5. 任何异常返回 `"unknown"`。

关键约定是：**异常绝不能泄露成员名、角色或 roster 详情，也不能转换为 Task 文本**。因此对外只暴露三种稳定结果，而不是解析器抛出的原错误。

```mermaid
flowchart TD
    Start(["解析请求引用"]) --> ReadScope["读取 Agent 引用作用域"]
    ReadScope --> IsPrimary{"主会话自身?"}
    IsPrimary -->|"是"| Unauthorized["返回 unauthorized"]
    IsPrimary -->|"否"| ResolveTask["验证任务目标"]
    ResolveTask --> Success{"验证成功?"}
    Success -->|"是"| Authorized["返回 authorized"]
    Success -->|"否"| Unknown["返回 unknown"]
    ReadScope --> ErrorCase["解析器抛出异常"] --> Unknown
```

**图表来源**
- [runtime.ts:60-100](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L60-L100)

**章节来源**
- [runtime.ts:60-100](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L60-L100)

### V1 后台任务通知投影

`createBackgroundTaskNotificationProjection` 并不保存额外状态，而是从 durable facts 推导终端 background task 的通知状态：

- 只对处于终态的任务做注解。
- 用 receipt binding 查询当前 Turn ingress。
- 如果已被读或被用户中止，视为 settled。
- 如果无法读取 receipt ledger，只告警并返回原 task 集合，保持未知即未送达语义。

这避免了把 process-local delivery suppression 与 server-backed Turn receipt 混为一谈。

**章节来源**
- [runtime.ts:330-520](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L330-L520)

## 架构总览

```mermaid
graph TB
    Client["V1 消费者"] --> Service["V1ServiceCompatibility"]
    Service --> ProcessLocal["ProcessLocal 支持包装"]
    Service --> CronBridge["Cron 清理桥接"]
    Service --> HostAdapter["V1 Agent Host 产物能力适配器"]
    Service --> SessionWrap["V1 会话兼容性包装"]
    Service --> BackgroundTasks["后台任务桥"]
    Service --> Safety["内容安全检查桥"]
    Service --> Questionnaire["Questionnaire 桥"]
    Service --> Plugin["Plugin 桥"]
    Service --> Mcp["MCP 延迟绑定桥"]

    HostAdapter --> HostAgent["V2 Agent 宿主能力"]
    SessionWrap --> SqliteDiff["Turn Diff 持久化"]
    SessionWrap --> AssetStore["Session Asset Store"]
    BackgroundTasks --> TaskService["背景任务服务"]
    CronBridge --> CronService["Cron Service"]
    ProcessLocal --> ThreadGoal["Thread Goal 包装"]
    ProcessLocal --> Workspace["文件系统与工作区服务"]
    ProcessLocal --> Permission["审批服务"]
```

**图表来源**
- [runtime.ts:520-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L520-L820)
- [agent-host.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/agent-host.ts#L1-L200)
- [session.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/session.ts#L1-L200)
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)

## 详细组件分析

### 运行时与桥接入口：`runtime.ts`

`runtime.ts` 是整个 v1 兼容适配层的“编排中枢”。它没有重新实现业务逻辑，而是把 v2 服务映射到 v1 契约，同时保护 v1 生命周期中的时序、锁定、失败和迁移边界。

#### 暴露的主要 API

| API | 作用 | 重要约束 |
|---|---|---|
| `configureHostOptions` | 把产品选项、agent resolver 和 shell 端口转为 v1 host 创建选项 | 禁用 v1 cron consumer 和 legacy conversation，注入 deferred 能力 |
| `createServiceCompatibility` | 生产 V1 可见的服务组合 | 把所有桥接项集中装配 |
| `withAgentStorageScope` | 提供带活跃性检查的 Agent 存储迁移作用域 | 不负责加锁，调用方需持 dataDir 迁移锁 |
| `cleanupFailedV1Startup` | 失败时按固定顺序释放 v1 子资源 | 每个步骤独立容错 |
| `createDeferredAgentRuntimeTelemetry` | 延迟绑定 Agent telemetry sink | 未绑定时不得崩溃，不得输出用户内容 |
| `resolveDelegatableAgentReference` | 复用 trusted resolution chain 限制只能委派 SubAgent | 不允许主 session 委托自己 |

#### 服务装配要点

`createServiceCompatibility` 返回的对象包含：

- `sandbox.eval`：来自 `evalReporterFactory`。
- `sandbox.writeConfig`：写 sandbox config，并用受保护的配置写入流程。
- `managedWorktrees`：基于活跃 session 推导出运行中 worktree 目录。
- `cron.deleteDefinitionsByAgent`：通过桥转发，未绑定服务时抛 `CRON_UNAVAILABLE`。
- `agentReferences.resolveDelegatable`：委托 `resolveDelegatableAgentReference`。
- `agentHost`：产物能力适配器。
- `generatedAssets`：使用 `registerLocalAsset` 注册临时生成资产。
- `promptSnapshots`、`internalTurnPromptReads`：与 v2 turn system 对接。
- `attachmentRegistration`、`channel`、`backgroundTasks`、`conversation`、`events`、`safety`、`greeting`、`questionnaires`、`sessionV2`、`plugin`、`mcp`。

#### 遗留会话的目标变更模型

`createThreadGoalApplication` 把 v1 的 Thread Goal 集成包装成更稳定的 process-local API：

- `get` 只读获取。
- `create` 会在有 kickoff attachment 时强制要求 kickoff admission。
- `patch` 对裸 `paused` 走原子“用户退出 goal”路径，其他字段走通用 patch。
- `clear` 删除 goal，找不到目标抛出 `ThreadGoalContractError`。
- 只读 legacy session 不可修改，修改会立即失败。

```mermaid
sequenceDiagram
    participant Caller as "V1 调用方"
    participant GoalApp as "Thread Goal 应用包装"
    participant Integration as "Thread Goal 集成"
    participant Store as "持久化存储"

    Caller->>GoalApp: "patch(sessionId, patch)"
    GoalApp->>GoalApp: "校验目标会话是否只读"
    alt "bare paused"
        GoalApp->>Integration: "pauseGoalByUser(sessionId)"
    else "objective 或 budget 修改"
        GoalApp->>Integration: "patchGoal(sessionId, normalizedPatch)"
    end
    Integration->>Store: "写入目标更新"
    Store-->>GoalApp: "返回更新后的 goal 或空结果"
    alt "没有更新"
        GoalApp-->>Caller: "GOAL_NOT_FOUND"
    else "成功"
        GoalApp-->>Caller: "GlobalThreadGoal"
    end
```

**图表来源**
- [runtime.ts:820-1050](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L820-L1050)

**章节来源**
- [runtime.ts:200-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L200-L820)
- [runtime.ts:820-1113](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L820-L1113)

### 代理宿主能力适配：`agent-host.ts`

`agent-host.ts` 的核心目标是把 v2 的 Agent 宿主能力翻译成 v1 product capabilities 能消费的形状。它不直接暴露 v1 Host 给 Turn System，而是围绕以下能力做适配：

| 能力 | 适配方式 |
|---|---|
| `preparation.configBuilder` | 把 hosted 的 config、memory、skills、logger 暴露出来 |
| `preparation.modelResolver` | 仅展开宿主提供的 auth、routing、provider、fetch 能力 |
| `inputPreparation.assets` | 映射到 hosted attachments |
| `inputPreparation.reminders` | 翻译提醒构建，并在无 resource agent name 时使用 fallback |
| `permission` | 转交 hosted permissions |
| `runner.contextUsage`、`runner.logger`、`turnRuntimeFacts` | 转交给 v2 turn 基础设施 |
| `attachmentRegistration` | 只暴露 register/discard/resolveSource |
| `websiteDeploy` | 通过投影适配器屏蔽类型差异 |

此外还定义了生成资产的临时中性基础设施接口，便于 v2 产品所有者注册 image 类的 generated asset。

**章节来源**
- [agent-host.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/agent-host.ts#L1-L200)

#### 适配测试关注点

`agent-host.test.ts` 用于验证 host 能力到 v1 capability 的映射是否正确。典型断言应覆盖：

- model resolver 只在宿主提供时展开能力。
- reminder 在缺少 resource agent name 时使用 fallback agent name。
- website deploy projection 的行为保持不变。
- attachment registration 只暴露最小必要方法集。
- error path 下没有把内部宿主引用暴露给 v1 consumer。

由于该适配层承担“唯一 v1 → v2 AgentHost adapter”职责，新增 capability 时应优先检查是否需要新增投影而非直接改动 v1 契约。

**章节来源**
- [agent-host.test.ts](file://packages/local-runtime-v2/src/compat/v1/agent-host.test.ts)

### 会话兼容性：`session.ts`

`session.ts` 构造一次性的 SQLite store，并对 v1 session 迁移所需能力做最小化包装。

它暴露的接口包括：

| 接口 | 职责 |
|---|---|
| `legacyMigration.primaryAgentName` | 继承 v1 session 的主 Agent 名称 |
| `legacyMigration.assets.register` | 通过 `registerLocalAsset` 导入 legacy attachment |
| `canvasAssets.importDeliverable` | 复制 deliverable 文件到当前 session asset store |
| `canvasAssets.importExternal` | 导入外部文件，不存在时返回 undefined |
| `canvasAssets.resolve` | 把 session asset record 转成统一分辨率结果 |
| `diff.capability` | 提供 diff 读取与 mutate |
| `diff.rewind` | 提供 preview/preflight/apply/deleteTurns |
| `diff.pruneExpired` | 清理过期 diff |
| `communication.deleteSession` | 删除通信消息 |
| `channelBindings` | 列举和删除 channel 绑定 |
| `questionnaires.copyPendingForFork` | fork 时拷贝待处理 questionnaire |
| `permissions.copyForFork` | fork 时拷贝审批上下文 |
| `goals.deleteSession` | 删除 goal |
| `workspace.defaultDirectory` | 回退工作目录 |

```mermaid
flowchart TD
    Start(["开始 v1 会话导入"]) --> CheckPath["校验 deliverable 路径是否已登记"]
    CheckPath -->|"已登记"| Register["写入 session asset store"]
    CheckPath -->|"未登记"| ReturnUndefined["返回 undefined"]
    Register --> Convert["转换为统一会话资产分辨率"]
    Convert --> End(["返回资产信息"])
    ReturnUndefined --> End
```

**图表来源**
- [session.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/session.ts#L1-L200)

**章节来源**
- [session.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/session.ts#L1-L200)

### Cron 清理桥：`cron.ts`

`cron.ts` 非常简短，却非常重要：它为 v1 启动阶段提供一个 stable 清理回调，避免 v1 code 依赖 v2 Cron service 的初始化时机。

关键点：

- `deleteAgentCronTasks(agentName)`：未绑定服务时抛 `CronUnavailableError`，code 为 `CRON_UNAVAILABLE`。
- `bind(service)`：重复绑定会抛错，确保只有一个真实 Cron service。
- `deleteDefinitionsByAgent` 是唯一真正需要的能力，其余服务方法都不需要被 v1 看到。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 已绑定 : "bind(service)"
    已绑定 --> 已绑定 : "deleteAgentCronTasks"
    已绑定 --> 错误 : "重复绑定"
    空闲 --> 错误 : "未绑定就调用 deleteAgentCronTasks"
```

**图表来源**
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)

**章节来源**
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)

### v2 资产与问候语

#### `_default` 模板

`_default` 存放跨 Agent 通用的 Handlebars 模板和静态回退文件，例如：

- `prompt-base-all.md.hbs`
- `prompt-base-windows.md.hbs`
- `prompt-base-worker.md.hbs`
- `prompt-session-root.md.hbs`
- `prompt-session-branch.md.hbs`

它们的静态 `.md` 文件通常作为非模板环境的降级回退，`.hbs` 版本则是正式渲染源。

#### `_v2` 模板

`_v2` 下的 SYSTEM、Worker、Verifier、Explore 和工作区模板是 V2 专属提示段。它们不参与 v1 legacy catalog，也不应该被视作普通内置 Agent 定义。

#### `_migration` 快照

`_migration/README.md` 明确声明这些目录不是内置 roster 的一部分：

- 不出现在 `builtin-agents.json`。
- 不进入内置目录索引。
- 不会向模型 advertised。
- 只在启动 identity detach 流程中被读取一次，用于补齐丢失的 `PERSONA.md` 或 `agent.md`。

表格中记录了 `general` 和 `coder` 是从哪个上游 commit 冻结而来，这对定位历史行为至关重要。

#### `desktop-task`、`explore`、`mavis`、`verifier`、`worker`、`workflow`

| 目录 | 主要用途 |
|---|---|
| `desktop-task` | 归档标题、checkpoint、output revision、retry continuation、session title 等任务流提示 |
| `explore` | Persona、system prompt 与 agent 能力文件 |
| `mavis` | features、modes、skills、personas、system prompt 和根会话模板 |
| `verifier` | 验证器 persona、agent.md、system prompt |
| `worker` | 工作者 persona、agent.md、system prompt |
| `workflow` | code-review、goal recovery、plan-mode 与 prompt hook |

#### `greeting.md` 与 `greeting-zh.md`

这两份文件描述的是**首条欢迎语的生成策略**，而不是普通 prompt base。规范的关键约束如下：

1. 回复第一行必须是 `<greeting-message />`。
2. 紧随其后为 markdown 正文。
3. 不使用结束标签。
4. 以 `###` 标题开场，标题即打招呼的第一句话。
5. 最多只能问一个问题，放在结尾。
6. 不要解释 AI 工作方式，不要编造能力。
7. `<greeting-message />` 是一次性 UI 渲染标签，仅首次回复。
8. 当前 greeting 的格式不能延伸到后续对话。

英文版本强调节奏变化、具体场景、AI 痕迹去除与随机开场风格；中文版本保持相同意图，但针对中文表达给出更具体的句式禁令。

```mermaid
flowchart TD
    Start(["首次问候生成"]) --> InjectTag["第一行插入 greeting-message 占位标记"]
    InjectTag --> OpenHeading["生成口语化 ### 标题"]
    OpenHeading --> ChooseStyle["从指定开场风格中选择一种"]
    ChooseStyle --> FillBody["填充自然正文"]
    FillBody --> LimitQuestion["确保整条回复只提一个问题"]
    LimitQuestion --> RoleClose["根据角色给出具体收尾引导"]
    RoleClose --> NextTurn(["后续对话不再使用该 greeting 格式"])
```

**图表来源**
- [greeting.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting.md#L1-L61)
- [greeting-zh.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting-zh.md#L1-L61)

**章节来源**
- [builtin-agents.json:1-1](file://packages/local-runtime-v2/assets/agents/builtin-agents.json#L1-L1)
- [greeting.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting.md#L1-L61)
- [greeting-zh.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting-zh.md#L1-L61)
- [_migration/README.md:1-20](file://packages/local-runtime-v2/assets/agents/_migration/README.md#L1-L20)

## 依赖关系分析

V1 兼容层对 v2 内部服务的依赖集中在“桥接最小必要能力”上。下图展示主要装配边。

```mermaid
graph LR
    Runtime["createV1RuntimeCompatibility"] --> Options["configureHostOptions"]
    Runtime --> Services["createServiceCompatibility"]
    Services --> Cron["createV1CronAgentCleanupBridge"]
    Services --> Session["createV1SessionCompatibility"]
    Services --> Host["createV1AgentHostProductCapabilities"]
    Services --> Projected["Background Task Notification Projection"]
    Services --> ProcessLocal["ProcessLocal Support"]

    Projected --> Receipt["Turn Ingress Receipts"]
    ProcessLocal --> Goal["Thread Goal"]
    ProcessLocal --> Workspace["Workspace File Tree and Search"]
    ProcessLocal --> Permission["Approval Service"]
```

**图表来源**
- [runtime.ts:200-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L200-L820)
- [session.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/session.ts#L1-L200)
- [agent-host.ts:1-200](file://packages/local-runtime-v2/src/compat/v1/agent-host.ts#L1-L200)
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)

### 风险点与解耦策略

| 依赖面 | 风险 | 现有缓解 |
|---|---|---|
| v1 Consumer 依赖 Cron 可用 | 启动早期即可见 `CRON_UNAVAILABLE` | 通过 bridge 拦截；真正 bind 后才能删除定义 |
| v1 Consumer 在主 session 委派自身 | 破坏委派语义 | 引用解析强制 canonical ≠ primary |
| Telemetry 早于 Host 绑定 | 可能丢失指标 | 延迟 sink，先落库 fact 再绑定 |
| Legacy migration 作用域失效 | 二次操作产生难以诊断的错误 | active 标志 + “scope no longer active” 错误 |
| 迁移失败后残留资源 | 进程级泄漏 | `cleanupFailedV1Startup` 固定顺序清理 |

## 性能考虑

兼容适配层的设计明显偏向“清晰隔离”，而不是零拷贝直连。这带来一些性能含义：

- **代理包装成本有限**：大部分桥只是参数整理和类型投影，真正 I/O 发生在 v2 服务侧。
- **Background Task 通知投影按需计算**：只有终态任务参与 receipt lookup；receipt ledger 读取失败时静默回退到“未读”语义。
- **Telemetry 未绑定时只做内存转发**：不会阻塞 Agent 逻辑，但也意味着未绑定前的指标依赖底层 event emitter 可用性。
- **session asset 导入是复制型操作**：`importDeliverable` 会将 sourcePath 写入 session asset store，应避免高频复制大文件。
- **Prompt snapshot 与 internalTurnPromptReads 使用 bind 单向注入**：避免每次 turn 重新查找注册表。

优化建议应保持兼容性契约优先：任何减少包装层级的工作都应先从协议收敛入手，而不是直接在桥内绕过业务逻辑。

## 故障排查指南

### Cron 删除报 `CRON_UNAVAILABLE`

原因通常是 v1 代码调用了 `deleteAgentCronTasks`，但 `bindAgentCleanup` 尚未绑定服务。

排查步骤：

1. 检查是否调用了 v2 Cron 的 bind 入口。
2. 确认没有重复绑定：第二次 `bind` 会抛出“already bound”。
3. 检查 v1 Cron consumer 是否被关闭；`configureHostOptions` 显式禁用了 v1 cronConsumer。
4. 确认错误 message 是否就是“Cron is not available on this runtime host”。

**章节来源**
- [cron.ts:1-30](file://packages/local-runtime-v2/src/compat/v1/cron.ts#L1-L30)
- [runtime.ts:520-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L520-L820)

### 代理存储迁移抛出 “no longer active”

原因多半是调用方没有在完整的 dataDir 启动迁移锁内执行 `operation`，或者已经执行过一次 `finally` 块导致作用域关闭。

排查步骤：

1. 确认调用方持有 dataDir 迁移锁。
2. 不要在 `finally` 之外再次访问 inspect、apply 或 repair 接口。
3. 如果是 apply 失败后又出现 DB 关闭失败，查看 `migrationId`、`failureStep`、`secondaryFailureStep`。
4. 如果抛 `legacy_agent_source_collision_apply_missing_result`，说明旧迁移没有返回结果。

**章节来源**
- [runtime.ts:100-200](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L100-L200)

### v1 启动失败后仍看到进程或指标残留

说明 `cleanupFailedV1Startup` 没有被正确调用，或者某个 cleanup 步骤抛错后被吞掉。

排查步骤：

1. 确认 v1 host 和 close 函数都传入了该方法。
2. 确认 warn 回调能够输出日志，而不只是静默丢弃。
3. 对照固定顺序：stop cron → shutdown channels → close v1 → close metrics。
4. 注意：警告失败不会被当作主错误抛出，所以日志缺失不等于清理成功。

**章节来源**
- [runtime.ts:740-820](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L740-L820)

### 委派引用被拒绝

如果 v1 委派总是得到 `unauthorized`，最常见原因是请求引用解析到的 canonical name 等于 primary name。

排查步骤：

1. 确认 `requestRef` 确实指向 subagent。
2. 检查 agent resolver 的 read scope。
3. 检查 `resolveTaskTarget` 是否在正常环境运行。
4. 如果拿到的结果是 `unknown`，不要假设是授权决定；这代表解析失败。

**章节来源**
- [runtime.ts:60-100](file://packages/local-runtime-v2/src/compat/v1/runtime.ts#L60-L100)

### greeting 渲染不符合预期

常见原因是：

- 在第二行之后才放 `<greeting-message />`。
- 使用了结束标签。
- 后续对话仍然沿用 `###` 欢迎标题风格。
- 使用了中文 greeting 模板却被英文 locale 加载。

排查步骤：

1. 检查语言分辨是否落在 `greeting.md` 或 `greeting-zh.md`。
2. 检查 UI 是否把第一行作为标记位而非文本输出。
3. 确认首条问候完成后不再套用同一格式。
4. 确认没有用万能结尾句替代角色相关引导。

**章节来源**
- [greeting.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting.md#L1-L61)
- [greeting-zh.md:1-61](file://packages/local-runtime-v2/assets/agents/greeting-zh.md#L1-L61)

## 结论

`compat/v1` 不是新功能层，而是“稳定边界”和“失败边界”。它最重要的三条价值是：

1. 让 v1 consumer 在 v2 内部结构变化时仍能获得稳定的服务能力。
2. 让迁移、销毁、telemetry、Cron、agent reference、session import 等高风险环节具备可观测、可回退、可预测的错误语义。
3. 防止 v1 行为扩散进 v2 turn system、permission、scheduler 等核心领域。

`assets/agents` 则承担了另一维度的稳定性：默认 Agent、治理提示、迁移快照、问候策略共同构成可审计的资产基线。新增或替换资产时，必须同步思考三件事：是否进入默认 Agent 列表、是否纳入 Prompt 管理、是否被 exempt 排除在远程注入之外。

## 附录：构建、加载与扩展指南

### 新增内置 Agent

推荐步骤：

1. 在 `assets/agents/` 下新建以 Agent 名称命名的目录。
2. 放入必要的人机交互资产，至少包括：
   - persona 文件；
   - 英文版与中文版；
   - agent.md（能力声明）；
   - system prompt；
   - 如有分支模式或 session layer，再补充对应提示。
3. 如该 Agent 要进入内置目录索引并可能被远程管理，添加到 `managed-prompts.json` 的 `desktop_agent` 条目中。
4. 若该文件不需要被远程 Prompt 注入，应加入 `prompt-exemptions.json`。
5. 仅在 Agent 确认为官方内置 Agent 时，将名称加入 `builtin-agents.json`。
6. 补充相应测试：提示词模板解析、locale 选择、greeting 渲染、迁移补全、asset 注册。
7. 如果该 Agent 需要新的 handlebars 变量，应在提示模板与渲染侧同步声明，不要让消费者猜测字段。

### 替换提示词模板

替换时应遵循优先级顺序：

| 优先级 | 文件名形态 | 适用场景 |
|---|---|---|
| 最高 | `_default/*.hbs` | 跨 Agent 公共基础模板 |
| 中 | `_v2/**/*` | V2 专属提示片段 |
| 中低 | Agent 目录下的 `system-prompt.md.hbs` | Agent 特定 system prompt |
| 最低 | 静态 `.md` 回退文件 | 无 handlebars 运行时环境的降级 |

替换原则：

- 不要把 `_migration` 下文件当作当前 Agent 的基础；它们是历史快照。
- 新增 template 时要同步确认是否被 `managed-prompts.json` 引用。
- 如果模板不再需要远程下发，应从 managed 列表中移除并加入 exemptions。
- 不要向 handlebars 输入注入不受控的用户路径，尤其是 display name、workspace path、file path。

### 扩展 greeting 风格

不建议直接改代码内的 greeting 路由逻辑。正确做法是在 `greeting.md` 或 `greeting-zh.md` 中调整风格规则：

1. 确定新增风格属于 scenario hook、role intro、jump to work 还是 casual chat。
2. 明确该风格适用的条件，例如是否存在 user_name、description、persona。
3. 保留“最多一个末尾问题”的限制。
4. 保留首行 `<greeting-message />` 和 `###` 标题语义。
5. 明确禁止后续对话继续使用该 format。
6. 如需新行为影响后端判断，才在代码中增加配置开关；否则优先维持纯文档策略。

### 管理 Prompt 注入与豁免

`managed-prompts.json` 是“白名单”，`prompt-exemptions.json` 是“黑名单”。两者共同决定哪些资产可以进入远程 prompt 管理。

- 新增可被远程管理的提示文件，应写入 `managed-prompts.json`。
- 新增不被远程控制的 Skill、agent capability 文件或本地组合模板，应写入 `prompt-exemptions.json`。
- 新增 exemption 时必须写明原因，因为该清单是发布审计的重要输入。
- 如果某个 `.hbs` 文件已有同名静态 `.md` 文件，静态回退仍需列入 exemptions，除非它已经被正式模板管线接管。

### 资产随构建嵌入与加载路径注意事项

- `_migration` 不在 `builtin-agents.json`，也不进入内置目录，只用于一次性身份解耦迁移。
- `greeting.md` 与 `greeting-zh.md` 出现在 `managed-prompts.json`，因此属于默认 Agent prompt 体系。
- `agent.md` 这类 capability configuration 不在 prompt injection 范围内，只应放在 `prompt-exemptions.json`。
- `mavis/skills` 下的 SKILL 和 references 属于内置 skill 资源，通常也应 exempt。
- `_v2/tui/SYSTEM.md.hbs` 和 `_v2/PTC_TOOL_CALLS.md.hbs` 明确排除远程提示投递，因为它们要么由本地组合，要么只在 PTC 真正生效时插入。
- `_default` 中的静态 `.md` 与 `.hbs` 配套文件中，只有静态副本应列入 exemptions。
- 如果未来改为多仓库或多 build target，必须同时检查模板 glob、exemption 清单、built-in 清单三者是否一致。

**章节来源**
- [builtin-agents.json:1-1](file://packages/local-runtime-v2/assets/agents/builtin-agents.json#L1-L1)
- [managed-prompts.json:1-55](file://packages/local-runtime-v2/assets/agents/managed-prompts.json#L1-L55)
- [prompt-exemptions.json:1-42](file://packages/local-runtime-v2/assets/agents/prompt-exemptions.json#L1-L42)
- [_migration/README.md:1-20](file://packages/local-runtime-v2/assets/agents/_migration/README.md#L1-L20)