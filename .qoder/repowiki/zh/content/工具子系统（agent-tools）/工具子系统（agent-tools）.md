# 工具子系统（agent-tools）

<cite>
**本文引用的文件**   
- [index.ts](file://packages/agent-tools/src/index.ts)
- [core-tools/index.ts](file://packages/agent-tools/src/core-tools/index.ts)
- [core-tools/defs.ts](file://packages/agent-tools/src/core-tools/defs.ts)
- [core-tools/bash-tool.ts](file://packages/agent-tools/src/core-tools/bash-tool.ts)
- [core-tools/pi-bash.ts](file://packages/agent-tools/src/core-tools/pi-bash.ts)
- [core-tools/read-tool.ts](file://packages/agent-tools/src/core-tools/read-tool.ts)
- [core-tools/write-edit-tools.ts](file://packages/agent-tools/src/core-tools/write-edit-tools.ts)
- [core-tools/grep-tool.ts](file://packages/agent-tools/src/core-tools/grep-tool.ts)
- [core-tools/glob-tool.ts](file://packages/agent-tools/src/core-tools/glob-tool.ts)
- [desktop/index.ts](file://packages/agent-tools/src/desktop/index.ts)
- [ask-user/local-ask-user.ts](file://packages/agent-tools/src/ask-user/local-ask-user.ts)
- [cloud/matrix-tools/index.ts](file://packages/agent-tools/src/cloud/matrix-tools/index.ts)
- [tool-policy/index.ts](file://packages/agent-tools/src/tool-policy/index.ts)
- [skill-catalog-window/index.ts](file://packages/agent-tools/src/skill-catalog-window/index.ts)
- [plugin-hooks/index.ts](file://packages/agent-tools/src/plugin-hooks/index.ts)
- [mcp-disclosure/mcp-disclosure.ts](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts)
- [ptc-script/index.ts](file://packages/agent-tools/src/ptc-script/index.ts)
- [package.json](file://packages/agent-tools/package.json)
- [tool-output-budget.ts](file://packages/agent-extension/src/tool-output-budget.ts)
- [output-limit-recovery.ts](file://packages/agent-extension/src/output-limit-recovery.ts)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录：新增自定义工具的完整步骤](#附录新增自定义工具的完整步骤)

## 引言

`@mavis/agent-tools` 是 Mavis 工具体系的“平台拥有”层，负责定义宿主中立的工具 schema、实现 host-neutral 的核心工具逻辑，并提供桌面端（desktop）、云端矩阵（matrix）、交互提问（ask-user）、MCP 能力披露（mcp-disclosure）、技能目录窗口（skill-catalog-window）、计划到代码转换相关脚本（ptc / ptc-script）以及 tool-policy 策略等能力的统一出口。

该包被多个上层模块消费：

- `@mavis/agent-runtime` 与 `@mavis/local-runtime` 通过其导出装配各环境的工具注册表；
- `@mavis/agent-extension` 在其之上附加 `tool-output-budget` 与 `output-limit-recovery` 扩展，把工具输出体积控制、截断恢复纳入运行时管线；
- TUI、插件、Matrix 云运行时、浏览器内核等都通过不同 subpath 引入所需的子能力，避免 Electron、子进程或沙箱依赖进入中性层。

理解这个子系统的关键，是分清三层分工：**schema 与纯逻辑放在 core-tools 与 shared；桌面环境专属实现放在 desktop；上层运行时通过 `toRuntimeTool` 等工厂包装后，按 capability / permission 注入运行**。

## 项目结构

顶层出口只暴露跨环境公开的能力，不直接持有 Electron 等依赖：

```mermaid
graph TB
    Root["agent-tools 顶层出口 index.ts"] --> CoreTools["core-tools<br/>读取 / 写入 / 编辑 / bash / grep / glob"]
    Root --> Desktop["desktop<br/>Local*Tool 注册与环境适配"]
    Root --> AskUser["ask-user<br/>本地 AskUser 交互"]
    Root --> Matrix["cloud/matrix-tools<br/>云端媒体与搜索工具"]
    Root --> ToolPolicy["tool-policy<br/>工具策略与权限执行计划"]
    Root --> SkillCatalog["skill-catalog-window<br/>技能目录窗口状态与 hook"]
    Root --> PluginHooks["plugin-hooks<br/>供应商结果兼容"]
    Root --> McpDisclosure["mcp-disclosure<br/>MCP 工具发现与展示"]
    Root --> PtcScript["ptc-script<br/>PTC 脚本清单"]
```

**图表来源**
- [index.ts:1-9](file://packages/agent-tools/src/index.ts#L1-L9)

每个入口的职责划分如下：

| 入口 | 主要职责 | 典型消费者 |
|---|---|---|
| `./index.ts` | 重新导出跨环境公开 API，屏蔽实现细节 | 运行时、TUI、其他 workspace package |
| `./core-tools/*` | 无 IO 约束的工具 schema 与编排逻辑 | desktop、cloud、host 封装 |
| `./desktop/*` | 绑定物理文件系统、ripgrep、bash、权限、任务、Mavis、Matrix 等 | `buildLocalToolRegistry` |
| `./ask-user/*` | 用户问卷 v1/v2 的本地同步/异步流程 | 桌面端工具注册表 |
| `./cloud/matrix-tools/*` | 面向云端 Media / Search / AIGC 的 tool 集合与常量 | 云端工具注册表 |
| `./tool-policy/*` | 内置工具上限、模型能力门控、权限执行计划 | 工具编目装配阶段 |
| `./skill-catalog-window/*` | 技能窗口 plan、state、hook 与记录导入导出 | 会话编排侧 |
| `./plugin-hooks/*` | 供应商返回结果的兼容性包装 | edit / grep / read / write 等多处 |
| `./mcp-disclosure/*` | MCP server 的 tool 扫描、索引、tokenization 与会话状态 | 会话中的 MCP 展示入口 |
| `./ptc-script/*` | PTC 脚本清单、路径与文本解析 | Desktop 侧 ptc 集成 |
| `packages/agent-extension` | `tool-output-budget` 与 `output-limit-recovery` 运行时扩展 | agent-runtime 启动时装配 |

**章节来源**
- [index.ts:1-9](file://packages/agent-tools/src/index.ts#L1-L9)
- [package.json:5-85](file://packages/agent-tools/package.json#L5-L85)

## 核心组件

### 工具定义与 schema 规范

核心工具集中在 `core-tools/defs.ts`，全部使用 TypeBox 生成 TypeBox schema，再由 pi-agent-core 解析为运行时可用的 tool definition。每个 schema 同时承担两件事：一是给模型提供人类可读的 description，二是作为参数校验的输入契约。当前六个 core-tool 分别为：

- `read`：并行读取，支持 offset/limit 分页、PDF 的 pages、image、视频（受 model capabilities 驱动）。
- `write`：顺序写入，可创建父目录并报告 bytes_written / created。
- `edit`：顺序替换，支持 `replace_all`，内部走 pi edit pipeline，保留 BOM 与行尾符。
- `bash`：顺序执行 shell 命令，支持 timeout、`run_in_background`，并把后台任务交给 background adapter。
- `grep`：并行 ripgrep 搜索，支持 files_with_matches / content / count 三种 output_mode 与 offset 分页。
- `glob`：并行 ripgrep 文件枚举，支持 sort=modified、绝对路径 pattern 拆分、ignore 策略与敏感文件过滤。

**章节来源**
- [core-tools/defs.ts:1-200](file://packages/agent-tools/src/core-tools/defs.ts#L1-L200)
- [core-tools/index.ts:1-47](file://packages/agent-tools/src/core-tools/index.ts#L1-L47)

### host-neutral 核心工具类

`core-tools` 下的四个类遵循同一约定：构造函数接收 workspaceRoot + Host 端口，`execute(ctx, input, signal)` 完成参数检查 → resolve 真实路径 → 调用底层能力 → 包装 tool result。Desktop 子类再把这些类包装成具体 `Local*BashTool` / `LocalReadTool` 等，从而把 Electron、child process、sandbox 等副作用推到边缘。

| 类 | 输入类型 | 主要行为 | 关键边界 |
|---|---|---|---|
| `CoreReadTool` | `LocalReadToolInput` | 设备检查 → 非规则文件检查 → 视频/PDF/Notebook 分发 → 二进制检测 → pi read | FIFO/块设备阻塞防护、PTC child 全量预算 |
| `CoreWriteTool` | `LocalWriteToolInput` | 写前捕获旧文件 → Pi write → 计算 diff 与字节数 | 单 execute 级 capture 防止并发共享 |
| `CoreEditTool` | `LocalEditToolInput` | 兼容 schema → pi edits → replace_all → line-number prefix 重试 | BOM 保持、mutation queue、userModified=false |
| `CoreBashTool` | `LocalBashToolInput` | 描述解析 → 命令校验 → timing 决策 → foreground/background/managed | env sanitizer、trash handler、超时收敛 |
| `CoreGrepTool` | `LocalGrepToolInput` | 目标目录归一 → 敏感 root 短路 → buildArgs → runRg → parse | argv 放 last、deny-list 最后追加 |
| `CoreGlobTool` | `LocalGlobToolInput` | 绝对 pattern 拆分 → realpath 越界检查 → rg --files → filter | 安全 deny-list 永远位于 scan policy 之后 |

**章节来源**
- [core-tools/read-tool.ts:1-200](file://packages/agent-tools/src/core-tools/read-tool.ts#L1-L200)
- [core-tools/write-edit-tools.ts:1-200](file://packages/agent-tools/src/core-tools/write-edit-tools.ts#L1-L200)
- [core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)
- [core-tools/grep-tool.ts:1-200](file://packages/agent-tools/src/core-tools/grep-tool.ts#L1-L200)
- [core-tools/glob-tool.ts:1-200](file://packages/agent-tools/src/core-tools/glob-tool.ts#L1-L200)

### 桌面端工具注册

`desktop/index.ts` 的 `buildLocalToolRegistry(deps)` 是桌面端唯一的工具装配点。它把 host-neutral 实现实例化，再通过 `toRuntimeTool` 转成 runtime 可用对象，并按 dependency 条件加入 skill、memory、code review、mavis、ask-user、web fetch/search、task、website deploy 等可选能力。所有必须存在的核心工具（read、write、edit、bash、grep、glob、todo-write）都无条件注册。

`deps.bashEnvPolicy` 被显式标记为必传，用于在组装阶段决定 Bash 子进程的环境清理策略——生产回调解析当前运行时策略，测试通常传入关闭模式。这种“必填依赖”方式让每一处组装都能明确看到策略来源，而不把策略隐藏在全局配置里。

**章节来源**
- [desktop/index.ts:1-200](file://packages/agent-tools/src/desktop/index.ts#L1-L200)

### ask-user 交互工具

`LocalAskUserTool` 负责把模型对用户的提问投递给 Adapter，并把用户选择、跳过、新消息、过期、被替代等 outcome 翻译成稳定的 model-facing text。v2 questionnaire 始终不终止 Turn：它通过 `waiting_for_user`、`response_mode`、`auto_selected`、`context_images`、`answers` 等字段通知编排器下一步该做什么。当用户在已有指令进行中又收到一个问题时，适配器返回 suppressed，工具会提示模型忽略该问题并继续处理新指令。Goal 模式下若无人回答，最多等待 60 秒后自动选择推荐项，并明确告知模型这些不是用户本人的选择。

**章节来源**
- [ask-user/local-ask-user.ts:1-182](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L182)

### cloud matrix 工具

`cloud/matrix-tools/index.ts` 集中完成三件事：

1. 按固定顺序实例化全部 Matrix tool class，再用 `toRuntimeTool` 包装为数组；
2. 导出 `MATRIX_TOOL_NAMES` 常量供 Capability 列表 spread 引用，并保持与 `mcp_service.thrift::McpService.api.post` 出现顺序一致；
3. 导出 `getSuppressedToolNamesForModelCapabilities`，作为原生模态已吸收的兜底工具（如 images_understand / videos_understand）的唯一来源，让 harness turn tool catalog 和 cloud tool catalog 共用同一份 SoT。

工厂 `buildMatrixTools(archonServer, ossMediaClient, workspaceScope, aigcRegisterServiceGetter, options)` 要求每个工具共享一个 archon 客户端以统一身份/审计/限流；OSS media client 用于文件上传与 CDN 拉回；workspace scope 对所有 file_path 入参做 fence 防护，输出路径只认 workspaceRoot。web_search 不走 Other，而是挂在 WEB capability 下。

**章节来源**
- [cloud/matrix-tools/index.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L200)

### tool-policy 策略

`tool-policy/index.ts` 是一个纯函数入口，导出三部分：

- `filterCanonicalNativeToolCeiling` / `isCanonicalBuiltinTurn`：canonical builtin ceiling 与 turn 分类；
- `withPermissionExecutionPlan` / `withPermissionWriteTarget`：把权限执行计划与写入目标挂到工具上下文中；
- `getSuppressedToolNamesForModelCapabilities`：模型能力决定的工具抑制名单。

由于整个 entry 都是纯函数，`test/neutral-subpaths` 上的 closure 测试可以保证没有隐式宿主依赖。工具注册与 suppression 分离后，策略可以独立于 Electron / 沙箱 被测试与复用。

**章节来源**
- [tool-policy/index.ts:1-16](file://packages/agent-tools/src/tool-policy/index.ts#L1-L16)

### skill-catalog-window 与 plugin-hooks 集成

`skill-catalog-window/index.ts` 暴露三类能力：

- **plan**：根据意图与可用技能列出窗口 plan，并提供 reason label；
- **hooks**：`createSkillCatalogContextHook` / `createSkillCatalogResponseHook` 以及 `messagesHaveSkillAvailabilityNotice`，用于在对话上下文与回复两侧插入可用性提示；
- **state / notice / record**：window 生命周期、不可用提示标签、会话导出与恢复。

`plugin-hooks/index.ts` 只重新导出 transcript 与 vendor-tool-response。后者被 read、write、edit、grep 等多个工具使用，用于把 host-neutral 的实现产物转换成供应商兼容形状，保证外部插件能消费到稳定的 response 结构。

**章节来源**
- [skill-catalog-window/index.ts:1-27](file://packages/agent-tools/src/skill-catalog-window/index.ts#L1-L27)
- [plugin-hooks/index.ts:1-2](file://packages/agent-tools/src/plugin-hooks/index.ts#L1-L2)

### mcp-disclosure 工具发现

`src/mcp-disclosure/` 包含 MCP 服务器工具发现、tokenize、search index、window 显示、turn wiring、request context、session state 与 loading 等子模块。对外唯一入口由 package.json 的 `./mcp-disclosure` export 指向 `mcp-disclosure.ts`，供运行时按 MCP manifest 动态发现 server、建立索引并在对话中以 window notice 的形式呈现可用工具。它不假设任何特定 Electron 能力，因此可以被不同 host 接入。

**章节来源**
- [mcp-disclosure/mcp-disclosure.ts](file://packages/agent-tools/src/mcp-disclosure/mcp-disclosure.ts)
- [package.json:55-60](file://packages/agent-tools/package.json#L55-L60)

### ptc 与 ptc-script 相关脚本

ptc 相关能力分布在两个位置：

- `core-tools/pi-bash.ts` 暴露 `runPiBash`，通过 pi 的 bash tool 以 head_tail 策略、`DESKTOP_BASH_MAX_OUTPUT_BYTES` / `PREVIEW_BYTES` / `MAX_PENDING_OUTPUT_BYTES` 等限制执行一条命令，并把错误转换为本地 bash result；这是 `CoreBashTool` 直连前台执行的默认路径。
- `ptc-script/index.ts` 与 `desktop/ptc-script-*` 系列共同维护 PTC 脚本目录、保存、文本解析、根目录与安全范围，是计划到代码转换过程中的脚本资源管理面。

**章节来源**
- [core-tools/pi-bash.ts:1-60](file://packages/agent-tools/src/core-tools/pi-bash.ts#L1-L60)
- [package.json:70-73](file://packages/agent-tools/package.json#L70-L73)

### tool-output-budget 与 output-limit-recovery：预算控制与异常恢复

这两个功能属于 `@mavis/agent-extension`，挂载在 `@mavis/agent-runtime` 的生命周期钩子上，用来限制“工具输出占用多少上下文 token”。

`toolOutputBudgetExtension` 在 `after_tool_call` 上工作：

1. 先过滤不能外部化的场景：PTC child（存在 parentToolCallId）的结果不会换成引用；并且当前 turn 必须有 `read` 工具才能可靠地回读 artifact。
2. 只统计 text block 字节数，含 host 生成的 marker。
3. 按 perToolMaxInlineBytes 优先级、`sensitiveTools` 列表、`getMaxInlineBytes` 实时配置取 limit。
4. 不超过 limit 时直接透传；超过时保留 bounded 数量的 source reference marker，并把其余文本发给 `writeArtifact`。
5. 成功则替换结果内容为一个 recovery receipt + 有限 marker + 原有 media blocks，同时记录 externalized / original_bytes / reference 等 details。
6. 失败则写入 onArtifactError 回调，并把 fallbackPreviewBytes 对应的 head/tail 预览留在 text 中，标记 fallback=true。

`outputLimitRecoveryExtension` 在 `after_llm_call` 上工作：

1. 调用 context-manager 的 `decideOutputLimitRecovery(message, messages, maxRetries)` 得到 none / recovered / retry / exhausted 四类决策；
2. 仅观察：retry 时向 observer 报告并返回 retry；exhausted 时报告并返回 fail；recovered 直接 continue。
3. 观察者抛错不会改变恢复语义，因为 try/catch 被包裹在通知函数内。

```mermaid
sequenceDiagram
    participant Runtime as "Agent Runtime"
    participant Budget as "tool-output-budget 扩展"
    participant Writer as "Host 持久化 writer"
    participant Recovery as "output-limit-recovery 扩展"

    Runtime->>Budget: after_tool_call(toolResult)
    Budget->>Budget: 累加 text block 字节并查 perTool 限制
    alt 未超限
        Budget-->>Runtime: 原样透传
    else 超限且允许恢复
        Budget->>Writer: writeArtifact(artifactInput)
        alt 成功
            Writer-->>Budget: {reference,...}
            Budget-->>Runtime: receipt + bounded markers + media
        else 失败
            Writer--xBudget: throw
            Budget-->>Runtime: fallback head-tail preview
        end
    end

    Runtime->>Recovery: after_llm_call(message, messages)
    Recovery->>Recovery: decideOutputLimitRecovery(...)
    alt decision.received
        Recovery-->>Runtime: continue
    else decision.retry
        Recovery-->>Runtime: retry with prompt
    else decision.exhausted
        Recovery-->>Runtime: fail with reason
    end
```

**图表来源**
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)

**章节来源**
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)

## 架构总览

下图把工具注册表、host-neutral 实现、环境适配、策略门控与运行时扩展串联起来：

```mermaid
graph LR
    Host["运行时主机<br/>local-runtime / agent-runtime"] --> Registry["buildLocalToolRegistry / buildCloudToolRegistry"]
    Registry --> Native["core-tools<br/>CoreRead / CoreWrite / CoreEdit / CoreBash / CoreGrep / CoreGlob"]
    Registry --> Desktop["desktop / Local*Tool"]
    Registry --> Optional["ask-user / web-fetch / task / website-deploy / matrix"]
    Registry --> Policy["tool-policy<br/>ceiling / permission-plan / suppression"]
    Native --> OutputLimit["desktop/output-limit<br/>byte / preview / continuation"]
    Native --> Shared["shared<br/>read-guards / grep-parse / rg-scan-policy"]
    Host --> ExtensionA["tool-output-budget<br/>after_tool_call"]
    Host --> ExtensionB["output-limit-recovery<br/>after_llm_call"]
    Desktop --> Model["模型与 Tool Catalog"]
```

**图表来源**
- [desktop/index.ts:1-200](file://packages/agent-tools/src/desktop/index.ts#L1-L200)
- [core-tools/index.ts:1-47](file://packages/agent-tools/src/core-tools/index.ts#L1-L47)
- [tool-policy/index.ts:1-16](file://packages/agent-tools/src/tool-policy/index.ts#L1-L16)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)

## 详细组件分析

### bash 子进程工具的执行时序

`CoreBashTool.execute` 是最复杂的 core-tool：它要合并 direct、managed foreground、background 三条路径，还要处理 env sanitizer、host trash、timeout 收敛与 PTC child full-output 回读。

```mermaid
flowchart TD
    Start["execute(ctx,input,signal)"] --> Validate["解析 description 并校验 command"]
    Validate --> Timing["根据是否后台 / managed / foreground 决定 timeout"]
    Timing --> BackgroundCheck{"需要背景执行?"}
    BackgroundCheck -->|否| Foreground["前台执行: createOperations 或 pi 本地 shell"]
    BackgroundCheck -->|是| Managed{"有 runManagedForeground?"}
    Managed -->|是| ManagedExec["startBackground 或 runManagedForeground"]
    Managed -->|否| DirectAsBg["退回直连前台"]
    Foreground --> OutputLimit["应用 DESKTOP_BASH 输出限制与 continuation"]
    ManagedExec --> OutputLimit
    DirectAsBg --> OutputLimit
    OutputLimit --> Trash{"请求 host trash?"}
    Trash -->|是| HostTrash["executeHostTrash(request)"]
    Trash -->|否| Complete["返回 ToolResult 并完成 PTC 完整性报告"]
    HostTrash --> Complete
```

**图表来源**
- [core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)
- [core-tools/pi-bash.ts:1-60](file://packages/agent-tools/src/core-tools/pi-bash.ts#L1-L60)
- [desktop/local-bash-timing.ts](file://packages/agent-tools/src/desktop/local-bash-timing.ts)

#### Bash 超时收敛规则

| 路径 | 默认最长时间 | 说明 |
|---|---:|---|
| 直连前台命令 | 300 秒 | `maxForegroundTimeoutSeconds` 更小时取更小值 |
| 自动升级的 managed 前台 | 最长 3600 秒 | 前台时间与后台时间合计 |
| 显式后台 | 由 timeout 决定，否则 1 小时 | 后台启动不会重置已消费的 timeout |
| PTC child 前台 | 可能低于 host 默认值 | 由 `maxForegroundTimeoutSeconds` 收敛 |

**章节来源**
- [core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)

### 文件系统读写与编辑

`read` 的守卫链非常讲究顺序：设备检查最先执行，否则打开 `/dev/zero` 风格路径会让后续所有步骤永久阻塞；随后是非规则文件检查，覆盖 FIFO / socket / block device 在 path-only stat 下看不到的情况；然后才是视频、PDF、notebook 分发与二进制检测。

`write` 每次 execute 新建 capture context，避免进程级 singleton 的实例 map 被并发写入共享；写入后仍由 pi 的 mutation queue 保证编码与锁的正确性。

`edit` 先把兼容 schema（file_path、old_string、new_string、replace_all）翻译为 pi 的 edits，并把 replace_all 通过 `buildReplaceAllEdit` 变成一次完整文件替换，从而复用 pi 的 unified-diff、BOM 与行尾还原。line_number_prefixes_stripped=true 时还会用 `normalizeEditsForLineNumberRetry` 重建可重试的 old/new pair。

```mermaid
flowchart TD
    EditStart["CoreEditTool.execute"] --> Build["buildPiEditInput(file_path, workspaceRoot, host)"]
    Build --> ReplaceAll{"replace_all=true?"}
    ResolvePath["resolveCandidatePath(file_path, workspaceRoot, host)"]
    ReplaceAll -->|是| ReadFull["buildReplaceAllEdit 全文件替换"]
    ReplaceAll -->|否| SingleEdit["单次 oldText/newText"]
    ReadFull --> CallPi["createEditTool + executeEditWithLineNumberRetry"]
    SingleEdit --> CallPi
    CallPi --> Capture["takeCapture + withCompatibleEditToolResponse"]
    Capture --> Report["withDesktopCompletenessReport(data)"]
```

**图表来源**
- [core-tools/write-edit-tools.ts:1-200](file://packages/agent-tools/src/core-tools/write-edit-tools.ts#L1-L200)

**章节来源**
- [core-tools/read-tool.ts:1-200](file://packages/agent-tools/src/core-tools/read-tool.ts#L1-L200)
- [core-tools/write-edit-tools.ts:1-200](file://packages/agent-tools/src/core-tools/write-edit-tools.ts#L1-L200)

### grep 与 glob：argv 安全性与输出模式

`buildGrepArgs` 是纯函数，把 user 输入的 pattern、glob、ignoreCase、literal、context 组织成 ripgrep argv。关键硬保护有三条：

1. pattern 放入 `--` 之后，避免 `-` 开头的模式被 ripgrep 解析为 flag；
2. 用户 glob 用 `--glob=<value>` 形式绑定；
3. 敏感 deny-list 在末尾追加，利用 rg 的 last-match-wins 确保 secrets 不被用户 glob 重新 include。

`sortFilesByMtime` 在 test 环境强制按文件名排序，让断言确定；生产环境按 mtimeMs 降序排列，stat 失败的文件置 0 排到最后，并通过 `Promise.allSettled` 容忍扫描期间文件消失。

`CoreGlobTool` 额外做了绝对路径 pattern 的安全折叠：pattern 中静态前缀只能落在经过 `realpath` 比较的工作区范围内，越界会被拒绝，并要求调用方把目录放进 `path`，使权限闸门能够真正审查。

**章节来源**
- [core-tools/grep-tool.ts:1-200](file://packages/agent-tools/src/core-tools/grep-tool.ts#L1-L200)
- [core-tools/glob-tool.ts:1-200](file://packages/agent-tools/src/core-tools/glob-tool.ts#L1-L200)

### 云 matrix 工具注册流程

`buildMatrixTools` 的输入是 archon、OSS、workspaceScope，输出是可直接 push 进 tools 列表的 `RuntimeTool[]`。`MATRIX_TOOL_NAMES` 的注释特别强调不要按字母排序，要保持与 thrift `api.post` 顺序一致，以便后续新增工具插在对应业务组；web_search 单独挂在 WEB capability，因此不在 Other 列表中。

```mermaid
sequenceDiagram
    participant Reg as "cloud/matrix-tools/index.ts"
    participant Tools as "tools/*.ts 实现"
    participant Cap as "Capability 列表"
    participant Catalog as "tool catalog"

    Reg->>Reg: buildMatrixTools(archon, oss, scope, aigc, options)
    Reg->>Tools: new MatrixXxxTool(archon, oss, scope)
    Tools-->>Reg: MatrixXxxTool instance
    Reg->>Reg: toRuntimeTool(instance)
    Reg-->>Cap: MATRIX_TOOL_NAMES
    Reg-->>Catalog: getSuppressedToolNamesForModelCapabilities()
    Note over Cap,Catalog: Two consumers share one suppression list
```

**图表来源**
- [cloud/matrix-tools/index.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L200)

### MCP 工具发现与展示

`mcp-disclosure` 模块把 MCP server manifest 转为可在对话中使用的工具信息：`catalog` 装载目录，`tool-search` / `bounded-tool-search` 做受限搜索，`tokenize` / `compaction-summary` 控制展示体积，`window` / `window-notice` 生成 UI 侧 notice，`turn-wiring` / `request-context` / `session-state` 把发现结果绑定到 turn 上下文。package.json 把它作为 `./mcp-disclosure` 导出，便于运行时按需加载，而不污染主包入口的闭包大小。

**章节来源**
- [package.json:55-60](file://packages/agent-tools/package.json#L55-L60)

## 依赖关系分析

`@mavis/agent-tools` 的运行时依赖主要是 pi 系列 SDK、TypeBox、ripgrep、diff、js-yaml、minimatch、shell-quote、tar、undici、unpdf、zod，开发期还有 vitest、@types/node 等。其设计刻意让 core-tools 入口保持“无 Electron、无子进程、无 sandbox executor”的中立形态，这在 `core-tools/index.ts` 的头部注释与测试 `test/core-tools/neutral-import-graph.test.ts` 中有明确要求。

```mermaid
graph TB
    AgentTools["@mavis/agent-tools"]
    PiCoding["pi-coding-agent<br/>createRead/Edit/Bash/Write/Grep/Glob"]
    PiCore["pi-agent-core<br/>AgentTool / ToolImpl"]
    AgentCore["@mavis/agent-core<br/>tools SPI"]
    Shared["@mavis/shared<br/>image-dimensions / safety / platform"]
    Rg["@vscode/ripgrep<br/>rg 二进制封装"]
    DiffNode["diff<br/>text 差异"]
    Zip["jszip / tar<br/>ptc / 打包"]
    Yaml["js-yaml<br/>ptc-script"]
    Zod["zod / typebox<br/>schema"]

    AgentTools --> PiCoding
    AgentTools --> PiCore
    AgentTools --> AgentCore
    AgentTools --> Shared
    AgentTools --> Rg
    AgentTools --> DiffNode
    AgentTools --> Zip
    AgentTools --> Yaml
    AgentTools --> Zod
```

**图表来源**
- [package.json:86-115](file://packages/agent-tools/package.json#L86-L115)
- [core-tools/index.ts:1-47](file://packages/agent-tools/src/core-tools/index.ts#L1-L47)

耦合方面有几个值得注意的特征：

- **低耦合**：core-tools 通过 `CoreToolHost`、`CoreToolFs`、`CoreRgOptions` 等 port 解耦文件系统、rg runner 与超时选项，使 desktop 与其他 host 可以使用同一套逻辑。
- **单向依赖**：`plugin-hooks/vendor-tool-response` 被 read/edit/grep/write 多处消费，但自身不反向依赖具体工具；tool-policy 是纯函数，被上层工具编目消费。
- **潜在环路风险**：`tool-output-budget` 依赖 `source-reference-marker`，而后者可能依赖 tool 结果结构。代码通过 `parentToolCallId` 判断 PTC child 并提前返回来避免递归引用，这是典型的环路规避手法。
- **测试覆盖边界**：核心工具的测试放在 `packages/agent-tools/test/` 与 `packages/agent-core/test/unit/tools`，desktop bash/browser 测试放在 `packages/agent-tools/test/desktop/`。

**章节来源**
- [package.json:1-115](file://packages/agent-tools/package.json#L1-L115)
- [core-tools/index.ts:1-47](file://packages/agent-tools/src/core-tools/index.ts#L1-L47)

## 性能考量

这一层的性能关注点主要在四个方面：

1. **输出体积控制**  
   read、write、edit、bash、grep、glob 都会把结果压进对话上下文。`output-limit.ts` 提供 DESKTOP_READ_TEXT_MAX_BYTES、DESKTOP_BASH_MAX_BYTES、DESKTOP_BASH_PREVIEW_BYTES、DESKTOP_GREP_CONTENT_MAX_BYTES 等阈值，并配合 head/tail 预览、line limit、continuation 分页与 `next_offset` 重读，避免单个大文件或长期命令撑爆上下文。

2. **pty/ripgrep 并行度与排序代价**  
   glob 默认不启用 rg `--sort*`，因为 `--sort` 会禁用并行；大目录中按 mtime 排序反而会使整体变慢。只在明确需要时使用 sort=modified，或者用更窄的 search root。grep 的 `sortFilesByMtime` 用 `Promise.allSettled` 批量 stat，避免逐文件 stat 串行拖慢。

3. **PTC child 全量读路的预算切换**  
   `CoreReadTool` 构造了两个 pi read：普通版本用默认 truncation，PTC child 版本则改用 `Number.POSITIVE_INFINITY` 行限制与 `PTC_CHILD_FULL_OUTPUT_MAX_BYTES` 字节限制。超大窗口会退化为 direct-call page 与 next_offset，避免一次性拼出超长编号字符串。

4. **tool-output-budget 的外部化成本**  
   `toolOutputBudgetExtension` 会在超限后序列化 text、计算 source marker、调用 host writer，并生成 receipt。writer 失败会走 fallback preview，因此 `fallbackPreviewBytes` 必须足够小，以避免失败路径再次打满输出。建议通过 `perToolMaxInlineBytes` 对高频大输出工具设置更激进的 limit，让常见场景不进 writer 分支。

[本节为通用指导，不直接分析具体源文件，故不提供章节来源]

## 故障排除指南

| 现象 | 可能原因 | 排查路径 |
|---|---|---|
| `bash` 命令立即失败报 invalid regex 或 bad command | `validateBashCommand` 拦截了不安全参数 | 检查 command 是否使用了不支持语法；看 `details.status='invalid_input'` 与错误码 |
| `grep` 总是返回 “ripgrep binary not found” | cwd 不存在或被提前报错掩盖 | grep/glob 在执行 spawn 前先做 stat，missing 路径应改为 “path does not exist”，而不是误报 rg 缺失 |
| `glob` 绝对路径无结果 | 绝对 pattern 被当作相对 glob | 使用 splitAbsoluteGlob 提取静态前缀，越界时要求把目录放进 path |
| `read` 读到乱码 | 文件是二进制却被当成 UTF-8 | `detectBinaryRead` 会把静默垃圾转成可恢复工具错误 |
| `read` 视频无输出 | 模型不支持 video 能力或路径不存在 | 视频先走 `read-video.js`，找不到再退给 pi；需确认 parentAgentConfig.model.capabilities |
| `edit` 报匹配不唯一 | old_string 不够精确 | 加大上下文或用 replace_all；line-number-prefix 残留时会走 `normalizeEditsForLineNumberRetry` |
| `write` 并发结果互相污染 | 工具实例被跨执行共享 capture map | write/edit 必须在 execute 级别新建 capture，不应停留在实例属性 |
| tool 结果被换成了 “[externalized]” | 输出超过 `toolOutputBudgetExtension` 的 limit | 调大 `maxInlineBytes` / `perToolMaxInlineBytes`，或优化 prompt 减少工具输出 |
| LLM 响应因输出限制被截断 | 模型 output limit 耗尽 | 检查 `outputLimitRecoveryExtension` 的 maxRetries 与 onExhausted 日志 |
| MCP 工具不可见 | server 未被 catalog 装载或 window 未渲染 | 检查 mcp-disclosure catalog 装载、tokenize 体积与 session state 是否初始化 |

调试技巧方面：

- **查看原始 args**：grep/glob 的 argv 由 `buildGrepArgs`、`buildGlobArgs` 这类纯函数构建，可直接在测试中调用并打印，无需 fork ripgrep 即可验证排除策略与敏感列表。
- **断定点位**：read 守卫的顺序是排查死锁/挂起问题的关键起点；bash 的第一步是 resolveDescription 与 validateCommand，它们会立刻给出 `invalid_input` 错误而非进入子进程。
- **区分 PTC child 与普通调用**：output-limit 与 read 的全量/限额分支都通过 `isPtcChildCall` 判断。如果怀疑 PTCA 路径表现异常，优先检查这条分支。
- **扩展观测**：tool-output-budget 与 output-limit-recovery 都接受 optional observer 回调，可通过 onArtifactError、onRetry、onRecovered、onExhausted 拿到 sessionId、turnId、attempts、model、originalBytes 等信息，不需要改动主流程。

**章节来源**
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)
- [core-tools/grep-tool.ts:1-200](file://packages/agent-tools/src/core-tools/grep-tool.ts#L1-L200)
- [core-tools/glob-tool.ts:1-200](file://packages/agent-tools/src/core-tools/glob-tool.ts#L1-L200)
- [core-tools/read-tool.ts:1-200](file://packages/agent-tools/src/core-tools/read-tool.ts#L1-L200)

## 结论

`@mavis/agent-tools` 采用“中性 schema + host-neutral 核心实现 + 环境 subclass + 运行时扩展”的分层结构：core-tools 负责正确的行为与安全性，desktop 负责把硬件、fs、shell、权限、任务等副作用桥接进去，tool-policy 负责把内置天花板、能力门控和权限执行计划抽成纯函数，最后由 `@mavis/agent-extension` 在运行时把输出预算与输出限制恢复注入调用链路。这样设计的收益是：同一套 read/edit/grep/glob/bash 可以在本地、云、远程 compute 等多种宿主下复测复用；新增工具只需增加 schema、host-neutral 编排与环境装配三处，即可被策略与注册表识别；输出体量的治理不再散落在各个工具内部，而是由 extension 统一接管。

[本节为总结，不直接分析具体源文件，故不提供章节来源]

## 附录：新增自定义工具的完整步骤

### 第一步：定义工具 schema 与输入类型

在合适的 category 下添加定义。如果工具是通用的，应该像 read/write/edit 那样放在 `core-tools/defs.ts`；如果是桌面独有功能（例如任务、Mavis、网站部署），放在 `desktop/` 下并导出到 `desktop/index.ts`。schema 推荐使用 TypeBox，description 要说明安全约束、是否走权限评审以及结果含义。

参考路径：

- core-tool schema：[core-tools/defs.ts:1-200](file://packages/agent-tools/src/core-tools/defs.ts#L1-L200)
- 桌面端工具导出：[desktop/index.ts:1-200](file://packages/agent-tools/src/desktop/index.ts#L1-L200)
- 包 subpath 声明：[package.json:5-85](file://packages/agent-tools/package.json#L5-L85)

### 第二步：实现 handler 类

handler 应实现 `ToolImpl<typeof XxxDef.schema, Ctx>`，并在 `execute(ctx, input, signal)` 中完成：

1. 检查 `signal.aborted`；
2. 校验必填参数；
3. 通过 `CoreToolHost` / `CoreToolFs` 访问 IO，不直接 import physical-fs；
4. 调用底层实现（pi、rg、外部 SDK）；
5. 用 `withProgrammaticResult` 或 `attachProgrammaticErrorData` 带上可诊断数据；
6. 必要时包装为 `withDesktopCompletenessReport`，方便 PTC 跟踪。

若涉及 PTC child 特殊逻辑，应检查 `isPtcChildCall(ctx)` 并使用 `PTC_CHILD_FULL_OUTPUT_MAX_BYTES` 之类的预算常量。

参考路径：

- CoreBashTool 实现：[core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)
- CoreGrepTool 实现：[core-tools/grep-tool.ts:1-200](file://packages/agent-tools/src/core-tools/grep-tool.ts#L1-L200)
- CoreReadTool 实现：[core-tools/read-tool.ts:1-200](file://packages/agent-tools/src/core-tools/read-tool.ts#L1-L200)
- tool 执行基元与上下文：[@mavis/agent-core/tools](file://packages/agent-core/src/index.ts)

### 第三步：在入口注册

如果工具是 desktop 本地工具，加入 `buildLocalToolRegistry`，按是否需要 adapter 决定是否 `if (deps.xAdapter)` 后推入，并使用 `toRuntimeTool(new XxxTool(...))` 包装。如果是 matrix 云端工具，按 `cloud/matrix-tools/index.ts` 的方式在 `buildMatrixTools` 中实例化并 push，再把 name 加入 `MATRIX_TOOL_NAMES`。最后，若是跨环境公开能力，要在 `src/index.ts` 与 `package.json` 的 exports 中增加 export。

参考路径：

- desktop 注册：[desktop/index.ts:1-200](file://packages/agent-tools/src/desktop/index.ts#L1-L200)
- matrix 注册：[cloud/matrix-tools/index.ts:1-200](file://packages/agent-tools/src/cloud/matrix-tools/index.ts#L1-L200)
- 顶层导出：[index.ts:1-9](file://packages/agent-tools/src/index.ts#L1-L9)
- exports 声明：[package.json:5-85](file://packages/agent-tools/package.json#L5-L85)

### 第四步：放置单元测试

- 纯函数（如 buildGrepArgs、buildGlobArgs、splitAbsoluteGlob、parseCountOutput）放在同目录附近的小测试文件中；
- 工具行为测试放在对应 package 的 test 目录下：core-tool 放 `packages/agent-core/test/unit/tools` 或 `packages/agent-tools/test/`；桌面相关测试放 `packages/agent-tools/test/desktop/`；
- 如果需要验证不带 Electron 和子进程的闭包，参照 `test/neutral-subpaths` 的方式对新入口做 closure 测试。

现有参考：

- [desktop/edit-diff-bounds.test.ts](file://packages/agent-tools/src/desktop/edit-diff-bounds.test.ts)
- [test/desktop/local-bash-output.test.ts](file://packages/agent-tools/test/desktop/local-bash-output.test.ts)
- [test/desktop/local-bash-timeout.test.ts](file://packages/agent-tools/test/desktop/local-bash-timeout.test.ts)
- [test/desktop/local-browser-run-script.test.ts](file://packages/agent-tools/test/desktop/local-browser-run-script.test.ts)
- [test/desktop/local-memory.test.ts](file://packages/agent-tools/test/desktop/local-memory.test.ts)

### bash 示例调用路径

`CoreBashTool` 接受的 input 包含 command、description、timeout 与 run_in_background。直连前台命令的典型执行路径是 `CoreBashTool.execute` → `runPiBash` → pi 的 `createBashTool(workspaceRoot, {output:{strategy:'head_tail',...}})` → `localBashResultFromPi`。若要模拟远程 compute，可只传入 `createOperations` 让前台命令走自己的 operations；若要支持后台，则传 `backgroundAdapter`，实现 `startBackground` 并可选择性实现 `runManagedForeground`。

参考路径：

- [core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)
- [core-tools/pi-bash.ts:1-60](file://packages/agent-tools/src/core-tools/pi-bash.ts#L1-L60)
- [core-tools/defs.ts:200-272](file://packages/agent-tools/src/core-tools/defs.ts#L200-L272)

### ask-user 示例调用路径

`LocalAskUserTool` 通过 constructor 接收 `AskUserAdapter`，`execute` 调用 `adapter.begin(ctx, input, signal)`，然后按结果分派：

- 带 suppressed：返回 not asked 结果；
- 带 responseMode：走 v2Result，不终止 Turn；
- 旧版 questionnaire：返回 waiting_for_user 并终止 Turn。

v2 结果会携带 request_id、schema_version、step_count、response_mode、policy_overridden、answered、auto_selected、context_images、answers 等字段。测试时应覆盖 answered/dismissed/new_message/new_message_queued/expired/superseded/goalAutoSelected 分支。

参考路径：

- [ask-user/local-ask-user.ts:1-182](file://packages/agent-tools/src/ask-user/local-ask-user.ts#L1-L182)
- [ask-user/types.ts](file://packages/agent-tools/src/ask-user/types.ts)
- [ask-user/prepare-ask-user-arguments.ts](file://packages/agent-tools/src/ask-user/prepare-ask-user-arguments.ts)

### 工具执行与安全注意事项

| 维度 | 当前位置 | 建议 |
|---|---|---|
| 超时 | `local-bash-timing.ts`、`CoreBashTool`、`CoreGrepTool` | 前台命令不要给远大于实际需要的 timeout；PTC child 注意 `maxForegroundTimeoutSeconds` 下限 |
| 沙箱 | `permission-execution.ts`、`local-sensitive.ts`、`path-guard.js` | 敏感搜索 root 提前短路；grep/glob 的 deny-list 必须位于最后；绝对 pattern 必须经 realpath 校验 |
| 输出体积 | `output-limit.ts`、`tool-output-budget.ts` | 大输出工具用 perToolMaxInlineBytes 收窄，避免频繁调用 writer |
| 恢复 | `output-limit-recovery.ts` | 合理设置 maxRetries，并用 onExhausted 区分“可重试”和“彻底耗尽” |
| 调试 | 各 tool’s attachProgrammaticErrorData / withProgrammaticResult | 优先从 isError、error_code、original_bytes、details 入手 |

**章节来源**
- [core-tools/bash-tool.ts:1-200](file://packages/agent-tools/src/core-tools/bash-tool.ts#L1-L200)
- [core-tools/grep-tool.ts:1-200](file://packages/agent-tools/src/core-tools/grep-tool.ts#L1-L200)
- [core-tools/glob-tool.ts:1-200](file://packages/agent-tools/src/core-tools/glob-tool.ts#L1-L200)
- [tool-output-budget.ts:1-200](file://packages/agent-extension/src/tool-output-budget.ts#L1-L200)
- [output-limit-recovery.ts:1-96](file://packages/agent-extension/src/output-limit-recovery.ts#L1-L96)