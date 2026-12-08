# TUI 内置命令、快捷键与程序状态通知

<cite>
**本文引用的文件**
- [packages/tui/src/cli/main.ts](file://packages/tui/src/cli/main.ts)
- [packages/tui/src/cli/provider-command.ts](file://packages/tui/src/cli/provider-command.ts)
- [packages/config/src/tui-config.ts](file://packages/config/src/tui-config.ts)
- [packages/tui/src/tui/shell/status-line-config.ts](file://packages/tui/src/tui/shell/status-line-config.ts)
- [packages/tui/src/tui/commands/catalog.ts](file://packages/tui/src/tui/commands/catalog.ts)
- [packages/tui/src/tui/controller/product/command-flow.ts](file://packages/tui/src/tui/controller/product/command-flow.ts)
- [packages/tui/src/tui/platform/terminal-program-status.ts](file://packages/tui/src/tui/platform/terminal-program-status.ts)
- [packages/tui/src/tui/engine/keybindings.ts](file://packages/tui/src/tui/engine/keybindings.ts)
- [packages/tui/src/tui/app-composition.ts](file://packages/tui/src/tui/app-composition.ts)
- [packages/tui/src/tui/app.ts](file://packages/tui/src/tui/app.ts)
- [packages/tui/src/tui/features/auth/codex-login.ts](file://packages/tui/src/tui/features/auth/codex-login.ts)
</cite>

## 目录

1. [总览](#总览)
2. [项目结构](#项目结构)
3. [交互模式内置命令参考](#交互模式内置命令参考)
4. [快捷键参考](#快捷键参考)
5. [认证与提供商管理命令](#认证与提供商管理命令)
6. [配置项：终端标题、程序状态与通知](#配置项终端标题程序状态与通知)
7. [依赖关系分析](#依赖关系分析)
8. [故障诊断与终止行为](#故障诊断与终止行为)
9. [结论](#结论)

## 总览

Minimax Code 的 `mcode` 可执行文件在启动时由 `runTuiCli` 注册全部子命令，再通过 `Commander.js`（`createProgram(...).parseAsync(processRef.argv, { from: 'node' })`）分发。交互型 TUI 仅接收需要交互式启动的参数；其余参数通过 `runTuiExec`、`runAcp`、`runLogin`、`runLogout`、`runProvider`、`runPlugin`、`runTelemetry`、`runMcp` 等回调走非交互式路径，并调用 `completedCommandExitMode = 'natural'` / `'force'` 决定进程退出方式。

本参考重点记录三类边界：

| 类别 | 入口与承载位置 | 作用范围 |
|---|---|---|
| 交互模式命令 | `packages/tui/src/tui/commands/catalog.ts` 中的 `COMMAND_SOURCES` 以及 `command-flow.ts` 的 `createHandlers()` | 在 Composer 中输入 `/...` 或从自动补全选择 |
| 快捷键 | `packages/tui/src/tui/engine/keybindings.ts` 的 `TUI_KEYBINDINGS` 及 `tui.engine` 组件 | 编辑器、滚动页、输入框和取消器 |
| 非交互 CLI | `packages/tui/src/cli/provider-command.ts`、`auth-command.ts`、`main.ts` | 脚本、自动化与 CI 消费 |

## 项目结构

```mermaid
graph TB
    Main["CLI 入口<br/>packages/tui/src/cli/main.ts"]
    Program["Program 构造器<br/>cli/program.ts"]
    Exec["headless exec 命令<br/>cli/run-exec-command.ts"]
    Acp["ACP 命令<br/>cli/run-acp-command.ts"]
    Provider["提供商命令<br/>cli/provider-command.ts"]
    Auth["登录/登出命令<br/>cli/auth-command.ts"]
    Catalog["命令目录<br/>tui/commands/catalog.ts"]
    CommandFlow["命令处理器<br/>tui/controller/product/command-flow.ts"]
    StatusLine["TUI 展示读取<br/>tui/shell/status-line-config.ts"]
    ProgramStatus["OSC 7501 程序状态<br/>tui/platform/terminal-program-status.ts"]
    KeyBindings["键盘绑定<br/>tui/engine/keybindings.ts"]

    Main --> Program
    Program --> Exec
    Program --> Acp
    Program --> Provider
    Program --> Auth
    Program --> Catalog
    Catalog --> CommandFlow
    CommandFlow --> Provider
    CommandFlow --> Auth
    ProgramStatus --> Main
    StatusLine --> Main
    KeyBindings --> CommandFlow
```

**图示来源**
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)
- [packages/tui/src/tui/commands/catalog.ts:139-160](file://packages/tui/src/tui/commands/catalog.ts#L139-L160)
- [packages/tui/src/tui/controller/product/command-flow.ts:1127-1180](file://packages/tui/src/tui/controller/product/command-flow.ts#L1127-L1180)
- [packages/tui/src/tui/platform/terminal-program-status.ts:1-65](file://packages/tui/src/tui/platform/terminal-program-status.ts#L1-L65)

**节来源**
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)
- [packages/tui/src/tui/commands/catalog.ts:139-160](file://packages/tui/src/tui/commands/catalog.ts#L139-L160)

## 交互模式内置命令参考

### 命令可用性判定

命令是否可用由 `TuiCommand.runAvailability` 与运行时上下文共同决定：

| 判定项 | 含义 |
|---|---|
| `idle` | 必须没有正在进行的 Turn 才允许使用；若 `context.hasLiveRun` 为真则不可用 |
| `controller` | 需要先等待控制器就绪 |
| `full` | 需要完整准备流程 |
| `visibleWhen` | 由返回函数按上下文决定是否可见 |

所有显式声明 `runAvailability: 'idle'` 的命令在活跃会话中会被禁用；未声明该字段的命令（如 `/model`、`/settings`、`/plugins`、`/skills`、`/status`）仍可在运行中打开对应的视图，但它们内部会检查是否需要先停止对话。

### 命令清单

| 命令 | 别名 | 调用语法 | 输出格式 | 副作用与限制 |
|---|---|---|---|---|
| `/sessions` | — | `/sessions [query]` | 会话列表/查询面板，支持模糊搜索、编号引用、恢复与会话管理 | 标记为 `idle`；活跃 Turn 不可用。直接传入类似数字、`ses_`、`mvs_`、`session:` 或短 Session ID 且成功激活时不会进入列表页面 |
| `/help` | — | `/help` | 应用帮助内容 | 无会话切换副作用，立即就绪 |
| `/status` | — | `/status` | 账户与权限状态概览；加载失败时显示 “Couldn't load account status.” 并以 `error` 附加提示 | 若服务读取失败会触发 `nextStep: 'Retry /status.'` |
| `/provider` | — | `/provider` | 提供商管理器（增删选测、Token Plan 与 API Key 源选择） | OAuth 提供商连接测试被跳过，提示使用 `/login` 管理 Token Plan 登录 |
| `/compact` | — | `/compact [自定义指令]` | 压缩当前会话历史 | 以“登录保护动作”执行，要求已登录；有活跃 Turn 时会阻止，避免破坏进行中的回答 |
| `/model` | — | `/model [查询]` | 模型选择器；可从提供商/Advisor 视角打开 | 变更保存在所选 Session 上；失败时返回 “Retry /model or /provider.” |
| `/settings` | — | `/settings` | 设置面板（prompt suggestion、主题、状态栏、热键等） | 写入 config.yaml 失败时报告 “Check config.yaml syntax and permissions” |
| `/plugins` | — | `/plugins [过滤]` | 插件管理与安装结果 | 刷新失败时返回 “Restart MCode or retry /plugins.” |
| `/skills` | — | `/skills [过滤]` | 技能目录 | 加载失败时返回 “Retry /skills.” |
| `/clear` | 即 `new` | `/clear` | 新建空白会话 | **停止当前轮次，暂停 Goal 与队列**。由于是会话切换，底层改用 `session_leave` 而不是 `user_stop`，因此它不是用户主动结束对话，而是停止 live Turn、暂停 Goal 和 Queue 的会话迁移 |
| `/exit` | — | `/exit` | 关闭 TUI | 释放 `terminalTitle`、停用 program status、停止后台任务、清空提示词建议 |
| `/resume` | 即 `sessions` | `/resume <会话引用>` | 若 `<会话引用>` 匹配有效会话且激活成功，则静默切换到该会话 | 引用可为纯数字、`ses_`、`mvs_`、`session:` 或 UUID 前缀 |
| `/stop` | — | `/stop` | 停止当前活跃轮次；如果没有活跃轮次则提示 “No turn is currently running.” | 调用 `abortLiveTurn()`；不影响队列中的待发送条目 |

#### `/clear` 的流程语义

```mermaid
flowchart TD
    Start(["输入 /clear"]) --> Switch["触发会话生命周期桥接"]
    Switch --> Leave{"离开原因"}
    Leave -->|"会话切换"| ClearActive["标记下一个插件钩子为 clear"]
    ClearActive --> StopTurn["停止正在执行的 Turn"]
    StopTurn --> PauseGoal["暂停 Goal 自动继续"]
    PauseGoal --> PauseQueue["暂停队列处理"]
    PauseQueue --> NewSession["切换到新会话"]
    NewSession --> End(["完成"])
```

**图示来源**
- [packages/tui/src/tui/controller/session-lifecycle-bridge.ts:24-32](file://packages/tui/src/tui/controller/session-lifecycle-bridge.ts#L24-L32)
- [packages/tui/src/tui/commands/catalog.ts:139-142](file://packages/tui/src/tui/commands/catalog.ts#L139-L142)

#### `/resume` 与 `/sessions` 的关系

`/resume` 与 `/sessions` 使用同一个命令名，别名指向自身，因此二者均可列出会话；但形如 `/resume ses_xxx` 的请求优先尝试直接激活该会话，只有激活失败后才回退到会话管理器。解析 `_looksLikeSessionReference` 时使用以下前缀：

- 纯数字
- `ses_`
- `mvs_`
- `session:` 与 `session-`
- 八位十六进制以上 ID

若目标不在当前快照中，还会跨分页缓存查找；找不到时会向用户提供 “Retry /sessions.”。

**节来源**
- [packages/tui/src/tui/commands/catalog.ts:139-178](file://packages/tui/src/tui/commands/catalog.ts#L139-L178)
- [packages/tui/src/tui/controller/product/command-flow.ts:1127-1166](file://packages/tui/src/tui/controller/product/command-flow.ts#L1127-L1166)
- [packages/tui/src/tui/controller/product/command-flow.ts:1174-1235](file://packages/tui/src/tui/controller/product/command-flow.ts#L1174-L1235)
- [packages/tui/src/tui/controller/product/command-flow.ts:1705-1731](file://packages/tui/src/tui/controller/product/command-flow.ts#L1705-L1731)
- [packages/tui/src/tui/controller/product/command-flow.ts:1785-1810](file://packages/tui/src/tui/controller/product/command-flow.ts#L1785-L1810)

## 快捷键参考

TUI 的默认键位定义集中在 `TUI_KEYBINDINGS` 中。部分常用交互映射如下：

| 按键 | 绑定键名 | 默认行为 | 对队列与子进程的影响 |
|---|---|---|---|
| Enter | `tui.input.submit` | 提交输入 | 提交成功后消息进入队列或轮次调度；失败时保留草稿，不中断其他操作 |
| Enter / Ctrl+J | `tui.editor.newLine` | 插入换行符（编辑器） | 仅在编辑多行输入时生效，不参与命令提交 |
| Tab | `tui.input.tab` | 自动补全 | 不提交、不改变队列 |
| Esc | 输入组件的取消逻辑 | 取消当前输入、弹窗或加载器 | 取消器 AbortSignal 可能中止上游 UI 请求，但不等同于 `Ctrl+C` 的全局取消 |
| Shift+Enter | `tui.input.newLine` | 插入换行；某些终端下原生 Shift+Enter 会被识别成特殊序列，随后还原为标准回车 | 用于在编辑器内换行而非提交 |
| Ctrl+C | `tui.select.cancel` | 取消选择/列表 | 全局事件会下发给聚焦组件；编辑器与选择器据此中止当前交互层 |
| Ctrl+S | — | 代码仓库的源码级绑定定义包含多个控件组合，但默认 `TUI_KEYBINDINGS` 中并未暴露独立保存命令 | 常见终端会把 `Ctrl+S` 交给终端流控处理；如需保存，应优先使用配置文件保存流程而非猜测平台实现 |
| Alt+M | — | 默认绑定表未定义 | 可通过 declaration merging 覆盖；当前构建没有将 `Alt+M` 注册为切换模型的通用键 |
| Shift+Tab | `plan` 快捷键 | 打开/切换计划模式 | 当存在待定 Agent 交互时，会改为先显示该交互；若已在 plan 模式则给出退出 plan 提示 |

需要注意几个易误解点：

1. **Enter 的两种用途**：在 Composer 里通常是提交；在编辑器、选择器和设置列表中可能成为确认、换行或值切换。
2. **Shift+Tab 展开历史**：仓库中 `Shift+Tab` 实际绑定到 `plan` 命令，不是历史查看；历史相关能力由 `history` 命令和 `tui.editor.historyPrevious` / `tui.editor.historyNext` 提供，其中后两者默认键位为空数组，需由 host 另行配置。
3. **Esc 的作用域**：只取消当前焦点所在交互层（输入、选择器、取消器）。若当前回合处于活跃轮次，普通 Esc 不会直接中止 Tool 调用；若要中止运行中的轮次，应使用 `stop` 或由宿主提供的中止能力。
4. **Ctrl+C 的中止语义**：默认绑定在 `select` 控件表示 “cancel selection”，而 TUI 主控也会把 C0 控制字符传递给聚焦组件，由该组件决定如何处理。它与 `stop` 的区别在于前者主要中断上层交互状态，后者专门停止 live Turn。

```mermaid
flowchart LR
    Input["用户输入"] --> Detect["键码检测"]
    Detect --> Editor{"聚焦编辑器?"}
    Detect --> Select{"聚焦选择/列表?"}
    Detect --> General{"其他控件"}
    Editor -->|"Enter"| Submit["提交或插入换行"]
    Select -->|"Ctrl+C"| CancelSelection["取消选择"]
    General -->|"Esc"| CancelFocus["取消当前焦点交互"]
    General -->|"Stop"| AbortTurn["中止活跃轮次"]
```

**图示来源**
- [packages/tui/src/tui/engine/keybindings.ts:141-175](file://packages/tui/src/tui/engine/keybindings.ts#L141-L175)
- [packages/tui/src/tui/engine/components/input.ts:104-106](file://packages/tui/src/tui/engine/components/input.ts#L104-L106)
- [packages/tui/src/tui/engine/components/cancellable-loader.ts:5-19](file://packages/tui/src/tui/engine/components/cancellable-loader.ts#L5-L19)
- [packages/tui/src/tui/controller/product/command-flow.ts:1145-1166](file://packages/tui/src/tui/controller/product/command-flow.ts#L1145-L1166)

**节来源**
- [packages/tui/src/tui/engine/keybindings.ts:1-200](file://packages/tui/src/tui/engine/keybindings.ts#L1-L200)
- [packages/tui/src/tui/controller/product/command-flow.ts:1127-1166](file://packages/tui/src/tui/controller/product/command-flow.ts#L1127-L1166)

## 认证与提供商管理命令

### 认证命令

| 命令 | 关键参数 | 文本输出 | 行为 |
|---|---|---|---|
| `mcode login` | `[--region] [--no-browser] [--lane]` | 登录流程结束后的状态与必要提示 | 完成后若重启要求为真，会通过 `requestRestart(region, initialPrompt)` 重启；否则更新认证上下文并刷新账户状态。若需要后续 `/checkin`，则带该提示重启 |
| `mcode logout` | `[--region]` | 登出结果、可选注销 URL | 若浏览器无法自动打开会打印手动粘贴提示；最终刷新账户状态 |
| `mcode checkin` | — | 每日签到文案 | 通过交互登录命令入口的 `pendingLoginContinuation = 'checkin'` 分支驱动 |
| `mcode set-region` | 见 `provider-command` 风格 | 区域设置结果 | 区域选择由登录命令内部的 region picker 统一处理，使不同来源都能获得一致的地区选择流程 |

这些命令的输出都会经过 `main.ts` 的 stdout 包装，末尾追加换行符，并使 `completedCommandExitMode = 'natural'`，从而在非 win32 平台使用 `process.exit(exitCode)`。

### 提供商命令

`mcode provider` 接收一个对象形式的 CLI 请求，其 action 类型如下：

| action | 必需字段 | JSON 文本输出 | 副作用 |
|---|---|---|---|
| `list` | — | `snapshot` 对象，含 `providers[]`，每项含 `providerId`、`active`、`enabled`、`kind`、`apiKeyEnv`、`apiKeys`、`hasApiKey`、`maskedApiKey` | 只读 |
| `add` | `name`、`baseUrl`、`apiFormat`、`models[]`、`--environment` 中的密钥 | 添加结果或 `formatTuiActionFailure` | 可写数据目录、创建候选项；带 `--save-and-use` 时还执行连接测试并设置为 active |
| `remove` | `providerId`、`--yes` | 删除结果 | 拒绝缺少 `--yes` 的请求 |
| `test` | `providerId`、可选 `modelId`、`--json` | 成功标志 + `status.state` / `lastErrorMessage` | 不修改配置 |
| `set-minimax-key` | 可选 `apiKeyEnv` | “MiniMax API Key saved and selected.” | 保存并选中 MiniMax API Key |
| `use` | `source` | `Using MiniMax Token Plan.` 或 `Using MiniMax API Key.` | 切换 Minimax 提供商来源 |

#### `add` 参数字段

| 参数 | 类型 | 说明 |
|---|---|---|
| `name` | 字符串 | 提供商名称 |
| `baseUrl` | 字符串 | 提供商基础地址 |
| `apiFormat` | `McodeProviderApiFormat` | API 格式枚举 |
| `models` | 字符串数组 | 模型 ID 列表 |
| `contextLimit` | 可选数字 | 每个模型的 context token 上限 |
| `outputLimit` | 可选数字 | 每个模型的 output token 上限 |
| `supportImage` | 可选布尔值 | 是否为模型增加 `{ capabilities: { support_image: true } }` |
| `apiKeyEnv` | 可选字符串 | 环境变量名；空或 `trim()` 后仍为空时回退到 `MCODE_PROVIDER_API_KEY` |
| `saveAndUse` | 可选布尔值 | 保存到候选项并立即选中第一个模型 |

#### 凭据取值规则

`add` 与 `set-minimax-key` 都遵循同一套取值顺序：

```mermaid
flowchart TD
    Start(["解析 add / set-minimax-key"]) --> ReadParam["读取 request.apiKeyEnv"]
    ReadParam --> Trim{"trimmed 后非空?"}
    Trim -->|"是"| UseParam["使用指定环境变量名"]
    Trim -->|"否"| Fallback["使用 MCODE_PROVIDER_API_KEY"]
    UseParam --> Lookup{"options.environment 中存在该键?"}
    Fallback --> Lookup
    Lookup -->|"找到且 trim 后非空"| UseEnv["使用该 API key"]
    Lookup -->|"缺失或空"| Fail["抛出缺失密钥错误"]
    UseEnv --> Validate{"validate modelId?"}
    Validate -->|"带 --save-and-use"| SaveTest["保存候选项并测试连接"]
    Validate -->|"不带"| SaveOnly["仅创建提供商"]
    SaveTest --> Done(["返回结果"])
    SaveOnly --> Done
```

**图示来源**
- [packages/tui/src/cli/provider-command.ts:52-96](file://packages/tui/src/cli/provider-command.ts#L52-L96)
- [packages/tui/src/cli/provider-command.ts:142-152](file://packages/tui/src/cli/provider-command.ts#L142-L152)

#### `test` 的特殊输出

- `providerId === 'minimax_oauth'` 时无论 JSON 与否都会返回失败结果，因为 MiniMax OAuth 登录和连通性由 `/login` 管理。
- 非 `minimax_oauth` 提供商的成功返回 `success: true`；失败则携带 `status.lastErrorMessage ?? status.state`。
- 文本模式下，失败由 `formatTuiActionFailure` 封装为带 `summary: 'Provider test failed.'` 和 `nextStep` 的诊断信息。

#### `use source`

`source` 仅接受两个值：

| `source` | 返回文本 |
|---|---|
| `token_plan` | `Using MiniMax Token Plan.` |
| `minimax_api_key` | `Using MiniMax API Key.` |

该分支不访问网络，只持久化选择的 MiniMax 提供商来源，并在 `finally` 中统一关闭 headless 运行时。

#### 示例说明

以下为 YAML 示例示意，具体字段必须以解析结果为准：

```yaml
tui:
  terminalTitle: ["app-name", "project-name", "session-name", "status"]
  programStatus: true
  notifications:
    when: unfocused
    method: auto
    events: []
```

CLI `provider list` 在默认文本模式下输出固定三列：

- 第一列：`*` 表示 active，空格表示 non-active。
- 第二列：`active`、`enabled` 或 `disabled`。
- 第三列：MiniMax OAuth 提供商显示 `managed login`；多个 API key 时显示数量；单个有效 key 显示掩码值或 `key saved`；没有 key 则显示 `no key`。

**节来源**
- [packages/tui/src/cli/provider-command.ts:1-192](file://packages/tui/src/cli/provider-command.ts#L1-L192)
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)

## 配置项：终端标题、程序状态与通知

### `tui.terminalTitle`

| 配置形式 | 效果 |
|---|---|
| `null` | 明确关闭终端标题更新 |
| 空数组 | 视为无效值，保持构建默认 |
| 非空字符串数组 | 按数组顺序渲染标题；未知 id 由 TUI 忽略 |
| 未设置 | 使用构建默认顺序 |

数组中每个元素是 kebab-case 标识符。文档与实现约定中最常见的顺序是：

1. `app-name`
2. `project-name`
3. `session-name`
4. `status`

实际顺序由 TUI 的状态栏与标题项目录维护，而非硬编码字符串列表；任何新增 item 都会被过滤掉，因此旧配置文件在新版本仍可安全加载。

解析阶段只保留满足形状的值，例如字符串、trim 后不为空。

### `tui.programStatus`

| 值 | 行为 |
|---|---|
| 未设置或 `true` | TTY 环境中启用 OSC 7501 程序状态报告 |
| `false` | 完全禁用报告 |
| 非布尔值 | 被忽略，维持构建默认 |

报告只在 `isTTY`、对象已激活且输出与上一次不同时发送，格式为：

```
ESC ] 7501;state=...:app=mcode BEL
```

`state` 来自 `REPORTS` 映射，支持的程序状态包括：

| 内部状态 | OSC 7501 `state` |
|---|---|
| `ready` | `idle` |
| `run` | `working` |
| `done` | `done` |
| `fail` / `error` | `error` |
| `perm` / `plan` | `blocked:kind=permission` |
| `ask` | `blocked:kind=question` |
| `auth` | `blocked:kind=auth` |
| `cancel` | `idle` |

当 TUI 被停用或销毁时，只要上一个状态不是 `done` 也不是 `error`，就会强制发送一次 `ready`，从而让终端回到 idle。

### `tui.notifications`

| 字段 | 允许值 | 默认语义 |
|---|---|---|
| `when` | `unfocused`、`always`、`never`、未设置 | 未知值被忽略；未设置时不注入该字段 |
| `method` | `auto`、`osc9`、`osc777`、`bel`、未设置 | 未知值被忽略 |
| `events` | 字符串数组或未设置 | 省略时启用全部受支持的事件；空数组表示显式禁用 |

注意文档与实现的细微差异：当未设置 `notifications` 时 `parseTuiConfig` 不会把该字段写入结果；但若设置了块，`when`、`method`、`events` 三者中任一合法时才回写对应字段。

### 配置解析优先级

```mermaid
flowchart TD
    Load["读取 dataDir/config.yaml"] --> Parse["parseTuiConfig"]
    Parse --> TerminalTitle{"terminalTitle 是什么?"}
    TerminalTitle -->|"null"| Disable["关闭终端标题"]
    TerminalTitle -->|"数组"| FilterArray["过滤非字符串并 trim"]
    TerminalTitle -->|"未设置"| NoOverride["不覆盖"]
    FilterArray --> ProgramStatus{"programStatus 是布尔值?"}
    NoOverride --> ProgramStatus
    ProgramStatus -->|"true/false"| EnableOrDisable["启用或禁用程序状态"]
    ProgramStatus -->|"否"| Skip["忽略"]
    EnableOrDisable --> Notifications{"notifications 是对象?"}
    Skip --> Notifications
    Notifications -->|"是"| NormalizeFields["规范化 when/method/events"]
    Notifications -->|"否"| Finalize["输出最终配置"]
    NormalizeFields --> Finalize
```

**图示来源**
- [packages/config/src/tui-config.ts:1-152](file://packages/config/src/tui-config.ts#L1-L152)
- [packages/tui/src/tui/shell/status-line-config.ts:20-43](file://packages/tui/src/tui/shell/status-line-config.ts#L20-L43)

### VS Code 与 tmux 的要求

- VS Code 需要启用 `terminal.tabs.title` 相关设置才能使 `terminalTitle` 生效；未启用时标题更新只是无副作用的空转。
- tmux 若要透传 OSC 7501，需要启用 passthrough；未启用时终端会将未知 OSC 丢弃。
- 代码中明确注释：OSC 7501 第 0.4 版中检测是可选的，未知 OSC 应该被终端忽略，因此即使宿主不支持也不应抛错或中断 Turn。

### 标题与程序状态在不同生命周期中的行为

| 场景 | 终端标题 | OSC 7501 程序状态 |
|---|---|---|
| 会话重命名 | 由标题项目录反映新名称，失败时保留原有标题 | 无变化 |
| 会话转轮 | 根据 `app.composition.ts` 和 `app.ts` 的活动状态重新设置 active | 随活跃会话切换而更新 |
| 恢复 | 恢复后重新激活 title；若恢复前的标题尚未重置，销毁阶段可能再次发出 `ready` | 随会话生命周期重建状态 |
| 退出 | 释放 `terminalTitle` | `dispose()` 若非 done/error 则发送 idle |
| 挂起 | 暂停 UI 后不阻塞输出 | 由自动化状态存储依据账号事实计算，登录后清除 |

### headless exec 与 ACP 的行为

`runTuiExec` 与 `runTuiAcp` 都由 `main.ts` 作为独立命令注册，二者都让 `completedCommandExitMode = 'natural'`。ACP 通过 `defaultRunAcp(version, lane?, systemPromptOverrides?)` 调用 `runTuiAcpCommand`；exec 则使用 `RawTuiExecOptions`。文档要求明确指出：这两种 headless 场景不发射 `tui.programStatus`，因此自动化消费者不应依赖 OSC 7501 获取 exec/ACP 的子进程运行状态，而应通过各自协议的返回值和日志判断。

**节来源**
- [packages/config/src/tui-config.ts:1-152](file://packages/config/src/tui-config.ts#L1-L152)
- [packages/tui/src/tui/shell/status-line-config.ts:1-43](file://packages/tui/src/tui/shell/status-line-config.ts#L1-L43)
- [packages/tui/src/tui/platform/terminal-program-status.ts:1-65](file://packages/tui/src/tui/platform/terminal-program-status.ts#L1-L65)
- [packages/tui/src/tui/app-composition.ts:177-195](file://packages/tui/src/tui/app-composition.ts#L177-L195)
- [packages/tui/src/tui/app.ts:905-965](file://packages/tui/src/tui/app.ts#L905-L965)
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)

## 依赖关系分析

```mermaid
graph LR
    CliMain["CLI main.ts"]
    Commander["Program.parseAsync"]
    CmdFlow["command-flow.ts"]
    Catalog["catalog.ts"]
    FeatureFlow["feature-flow.ts"]
    ProviderCmd["provider-command.ts"]
    AuthCmd["auth-command.ts"]
    TuiApp["tui/app.ts"]
    Title["terminal-title.ts"]
    Status["terminal-program-status.ts"]
    Config["tui-config.ts"]

    CliMain --> Commander
    Commander --> CmdFlow
    Catalog --> CmdFlow
    CmdFlow --> FeatureFlow
    CmdFlow --> ProviderCmd
    CmdFlow --> AuthCmd
    TuiApp --> Title
    TuiApp --> Status
    Config --> TuiApp
```

**图示来源**
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)
- [packages/tui/src/tui/commands/catalog.ts:1-40](file://packages/tui/src/tui/commands/catalog.ts#L1-L40)
- [packages/tui/src/tui/controller/product/command-flow.ts:1127-1166](file://packages/tui/src/tui/controller/product/command-flow.ts#L1127-L1166)
- [packages/tui/src/tui/platform/terminal-program-status.ts:1-65](file://packages/tui/src/tui/platform/terminal-program-status.ts#L1-L65)

**节来源**
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)
- [packages/tui/src/tui/controller/product/command-flow.ts:1840-2060](file://packages/tui/src/tui/controller/product/command-flow.ts#L1840-L2060)

## 故障诊断与终止行为

### “模型不可用”

模型不可用时，命令处理器通常把问题归入提供商、模型 ID 或连接三个原因之一。典型提示包括：

- `Couldn't load sessions.` / `Retry /sessions.`
- `The previous model is still selected. Retry /model.`
- `The provider was saved, but the active Session did not switch models. Select it in /model.`
- `Retry /model or /provider.`

排查要点是依次验证：

1. `mcode provider list` 中目标提供商为 active；
2. `mcode provider test --json` 的 `status.state` 不是 `unsupported`；
3. `--models` 中的第一个模型 ID 确实存在于提供商；
4. 若使用的是 `saveAndUse`，失败意味着“既没有保存也没有选择”。

### “未登录”

未登录会抛出 `TuiLoginRequiredError`。受保护的命令通过 `runLoginProtectedAction` 捕获它并输出 warning 级别的 `error.message`；普通失败则使用 `formatTuiActionFailure` 输出 error 级别信息。

登录流程的关键诊断位置：

- `login` 失败：`"Sign-in wasn't completed."` + `"Resolve the reported connection or service error before retrying sign-in."`
- `logout` 失败：`"Couldn't sign out."` + `"Check the connection, then retry /logout."`
- 登录成功后还需调用 `requireLoginForAgentAction()` 刷新账号状态；再次失败时只会刷新账号状态而不重新抛出异常。
- 登录需要重启时，`mcode login` 会退出原进程并通过 `consumeLoginRestartHandoff` 携带 `resumeDraftAfterLogin` 与新 prompt。

### “权限询问阻塞”

权限或计划确认会令程序状态变为 `blocked`：

| 阻塞来源 | OSC 7501 |
|---|---|
| 工具权限 | `state=blocked:kind=permission` |
| 计划确认 | `state=blocked:kind=permission` |
| 人机问题 | `state=blocked:kind=question` |
| 需要认证 | `state=blocked:kind=auth` |

TUI 侧的典型表现是出现 pending interaction、permission mode flow 或 questionnaire continuation。诊断时应首先运行 `/decision`、`/permissions status` 或 `permission` 查看具体待办请求，而不是直接重复发送消息。

### TUI 终止与输出收尾

| 阶段 | 行为 |
|---|---|
| 正常命令 | `completedCommandExitMode = 'natural'`，`stderr` 与 `stdout` 最多等待 `OUTPUT_DRAIN_TIMEOUT_MS`（默认 250ms） |
| force 命令 | `completedCommandExitMode = 'force'`，始终调用 `process.exitCode` |
| Windows + natural | 只设置 `exitCode`，不立即退出，交给 Node 自然收尾 |
| 异常 | 通过 `tuiErrorDiagnostic` 格式化后写入 stderr，并把 `exitCode` 置为 1 |
| SQLite 原生依赖失败 | 如果是 npm global prefix 安装或模块版本不匹配，会给出重装指引 |

```mermaid
stateDiagram-v2
    [*] --> Parsing
    Parsing --> Interactive : "交互式启动参数"
    Parsing --> Headless : "exec/acp/login/logout/etc"
    Interactive --> Running : "启动 TUI"
    Headless --> Complete : "completedCommandExitMode=natural"
    Interactive --> Complete : "completedCommandExitMode=force"
    Running --> Complete : "退出/错误"
    Complete --> [*]
```

**图示来源**
- [packages/tui/src/cli/main.ts:201-235](file://packages/tui/src/cli/main.ts#L201-L235)
- [packages/tui/src/tui/platform/terminal-program-status.ts:1-65](file://packages/tui/src/tui/platform/terminal-program-status.ts#L1-L65)

**节来源**
- [packages/tui/src/cli/main.ts:235-368](file://packages/tui/src/cli/main.ts#L235-L368)
- [packages/tui/src/tui/controller/product/command-flow.ts:1840-2003](file://packages/tui/src/tui/controller/product/command-flow.ts#L1840-L2003)
- [packages/tui/src/tui/features/auth/codex-login.ts:94-100](file://packages/tui/src/tui/features/auth/codex-login.ts#L94-L100)

## 结论

本参考整理了 TUI 的三个关键契约面：

1. **交互命令**以 `catalog.ts` 的描述符为单一权威入口，并由 `command-flow.ts` 分派；除 `/clear`、`/sessions`、`/goal`、`/plan`、`/review`、`/parent`、`/btw`、`/history`、`/rewind`、`/edit`、`/rename`、`/archive`、`/compact`、`/status`、`/tasks`、`/permission`、`/suggestions`、`/login`、`/logout`、`/doctor`、`/context`、`/steer`、`/feedback`、`/checkin`、`/settings`、`/statusline`、`/theme`、`/hotkeys`、`/reload`、`/model`、`/advisor`、`/provider`、`/plugins`、`/skills`、`/mcp`、`/add-dir`、`/decision`、`/permissions`、`/usage`、`/export`、`/transcript`、`/copy`、`/stop`、`/queue` 等之外，其余命令需通过宿主贡献扩展。
2. **快捷键**的核心入口是 `TUI_KEYBINDINGS`；Enter 提交、Esc 取消焦点交互、Ctrl+C 交由聚焦组件决定，而 `Alt+M` 与 `Ctrl+S` 不在默认键表中。
3. **`tui` 配置**区分了“形状校验”与“呈现逻辑”：`tui-config.ts` 负责白名单校验，`status-line-config.ts` 负责只读呈现加载，`terminal-program-status.ts` 负责把活跃状态映射成 `ESC ] 7501;...:app=mcode BEL`。

对于自动化集成，最重要的是记住三点：headless exec 与 ACP 不发射 program status；提供商密钥优先使用 `--api-key-env` 指定的环境变量名，其次才是 `MCODE_PROVIDER_API_KEY`；未登录、模型不可用、权限询问三类失败都有明确的提示位置和推荐下一步操作。