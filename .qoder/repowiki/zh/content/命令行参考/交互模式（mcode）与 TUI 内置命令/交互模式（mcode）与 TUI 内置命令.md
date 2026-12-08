# 交互模式（mcode）与 TUI 内置命令

<cite>
**本文档引用的文件**
- [packages/tui/src/index.ts](file://packages/tui/src/index.ts)
- [packages/tui/src/cli/main.ts](file://packages/tui/src/cli/main.ts)
- [packages/tui/src/cli/program.ts](file://packages/tui/src/cli/program.ts)
- [packages/tui/src/cli/environment.ts](file://packages/tui/src/cli/environment.ts)
- [packages/tui/src/cli/contract.ts](file://packages/tui/src/cli/contract.ts)
- [packages/tui/src/cli/system-prompt-options.ts](file://packages/tui/src/cli/system-prompt-options.ts)
- [packages/tui/src/cli/provider-command.ts](file://packages/tui/src/cli/provider-command.ts)
- [packages/tui/src/cli/network-proxy.ts](file://packages/tui/src/cli/network-proxy.ts)
- [packages/tui/src/cli/telemetry-command.ts](file://packages/tui/src/cli/telemetry-command.ts)
- [packages/tui/src/cli/update.ts](file://packages/tui/src/cli/update.ts)
- [packages/tui/src/headless/invocation.ts](file://packages/tui/src/headless/invocation.ts)
- [packages/config/src/tui-config.ts](file://packages/config/src/tui-config.ts)
- [packages/config/src/data-dir.ts](file://packages/config/src/data-dir.ts)
- [packages/code-sdk/src/mcode.ts](file://packages/code-sdk/src/mcode.ts)
</cite>

## 目录

1. [文档目标与阅读路径](#文档目标与阅读路径)
2. [程序入口与无子命令流程](#程序入口与无子命令流程)
3. [命令行装配与参数优先级](#命令行装配与参数优先级)
4. [全部可选项与环境变量覆盖](#全部可选项与环境变量覆盖)
5. [登录、区域与凭据相关子命令](#登录区域与凭据相关子命令)
6. [Provider 管理子命令](#provider-管理子命令)
7. [TUI 内置会话命令清单](#tui-内置会话命令清单)
8. [快捷键与终端状态配置](#快捷键与终端状态配置)
9. [故障诊断与退出行为](#故障诊断与退出行为)
10. [参考依赖关系图](#参考依赖关系图)

---

## 文档目标与阅读路径

`mcode` 的交互模式由 `packages/tui/src/index.ts` 作为 `node` 解释器入口启动。它不直接实现终端界面，而是先解析构建期环境、数据目录和可选的内部启动标记，再动态加载 `packages/tui/src/cli/main.ts`；`main.ts` 负责 Node.js 版本校验、全局网络代理注入、安全降级检查以及所有子命令的执行包装。真正的命令注册在 `packages/tui/src/cli/program.ts` 完成，交互式会话的请求解析集中在 `packages/tui/src/cli/contract.ts`。

因此，完整的“无子命令”调用链如下：

```mermaid
flowchart TD
    A["进程启动<br/>#!/usr/bin/env node"] --> B["解析包名并判断内部包"]
    B --> C["parse --env 等构建期参数"]
    C --> D["读取数据目录并设置环境变量"]
    D --> E["准备安装前缀更新清理过程"]
    E --> F["动态加载 packages/tui/src/cli/main.ts"]
    F --> G["校验 Node.js 版本"]
    G --> H["初始化网络代理调度器"]
    H --> I["创建 program 实例并装配子命令"]
    I --> J{"是否有未识别的位置参数?"}
    J -->|是| K["视为初始任务提示词"]
    J -->|否| L["进入 /sessions 或空闲编辑器"]
    K --> M["launchTui 启动 TUI"]
    L --> M
    M --> N["返回自然退出码"]
```

**图表来源**
- [packages/tui/src/index.ts:9-39](file://packages/tui/src/index.ts#L9-L39)
- [packages/tui/src/cli/main.ts:86-200](file://packages/tui/src/cli/main.ts#L86-L200)
- [packages/tui/src/cli/program.ts:74-118](file://packages/tui/src/cli/program.ts#L74-L118)

在无子命令时，`program.ts` 会把第一个位置参数视作待发送的任务提示词，并将整个命令行组合传入 `resolveInteractiveLaunchRequest`。只有当存在显式子命令时，才会走 `runAcp`、`runLogin`、`runProvider`、`runTelemetry`、`runPlugin`、`runMcp`、`runUpdate` 等非交互分支。

**本节来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/program.ts:74-118](file://packages/tui/src/cli/program.ts#L74-L118)

---

## 程序入口与无子命令流程

### 启动阶段职责

| 步骤 | 发生位置 | 职责 | 失败时的表现 |
| --- | --- | --- | --- |
| 解析包名与内部包标记 | [packages/tui/src/index.ts:13-14](file://packages/tui/src/index.ts#L13-L14) | 决定是否允许 `--env` 与部分调试特性 | 异常会被写入 `stderr` 并设置退出码为 `1` |
| 解析构建期启动环境 | [packages/tui/src/cli/environment.ts:86-120](file://packages/tui/src/cli/environment.ts#L86-L120) | 仅接受 `test`、`staging`、`pre`、`prod`，且只出现在命令行开头参数区 | 非法值抛出错误并中止启动 |
| 设置运行时环境变量 | [packages/tui/src/cli/environment.ts:45-80](file://packages/tui/src/cli/environment.ts#L45-L80) | 统一 `MINIMAX_DATA_DIR`、`MAVIS_REGION`、`MAVIS_BUILD_ENV` | 由底层文件系统访问失败决定 |
| 准备卸载清理 | [packages/tui/src/index.ts:25-37](file://packages/tui/src/index.ts#L25-L37) | 确保安装前缀临时符号链接在异常路径也被移除 | `finally` 块保证执行 |
| 版本校验 | [packages/tui/src/cli/main.ts:94-105](file://packages/tui/src/cli/main.ts#L94-L105) | 拒绝不受支持的 Node.js | 打印受支持范围并退出码 `1` |

### headless 与 ACP 分支的排除点

`tui` 包的顶层入口只导出 CLI 启动逻辑。Headless 与 ACP 并非在入口处被硬编码分支排除，而是在以下层面形成隔离：

1. **运行方式隔离**。Headless 通过 `headless/invocation.ts` 的接口描述请求、输出与退出策略，并由 `main.ts` 中挂接的 `runExec` 实现调用；ACP 通过 `runAcp` 作为独立进程通道运行，不接受 TUI 交互式输入。
2. **功能暴露隔离**。`program.ts` 的 `runAcp` 属于可选依赖；当实际构建不包含对应功能时，命令路由会调用 `requireAcpRunner` 并报错，而不是静默跳过。
3. **命令装配隔离**。`program.ts` 在默认入口上仅注册 `init`、`exec`、`acp`、`login`、`logout`、`update`、`telemetry`、`provider`、`plugin`、`mcp`。交互式默认动作只接收 `prompt` 与 `RawTuiInteractiveOptions`。
4. **系统提示词作用域隔离**。系统提示词标志在 `program.hook('preAction')` 中针对当前子命令做合法性检查，避免把 `--system-prompt-file` 之类的参数传播给不支持它们的子命令。

这意味着 headless 不是“主流程里的一条分支”，而是一个独立的 CLI 契约；ACP 也不是“另一种 TUI”，而是一个基于 stdio 的协议服务。两者都复用同一份 `program` 装配结构，但共享入口只通过 `main.ts` 的依赖注入选择实际实现。

**本节来源**
- [packages/tui/src/cli/program.ts:34-118](file://packages/tui/src/cli/program.ts#L34-L118)
- [packages/tui/src/cli/program.ts:119-215](file://packages/tui/src/cli/program.ts#L119-L215)
- [packages/tui/src/cli/main.ts:86-200](file://packages/tui/src/cli/main.ts#L86-L200)
- [packages/tui/src/cli/system-prompt-options.ts:106-141](file://packages/tui/src/cli/system-prompt-options.ts#L106-L141)

---

## 命令行装配与参数优先级

### 三层合并顺序

交互参数最终合并为 `TuiInteractiveLaunchRequest`，其解析顺序可以概括为：

1. 顶层 `--model`、`--session`、`--continue`、`--mode`、`--ptc`、`--tui-mode` 等来自 `applyInteractiveCliContract`。
2. 系统提示词标志沿命令树向上继承，离子命令最近的完整槽位胜出。
3. `resolveInteractiveLaunchRequest` 进行互斥与语义校验，然后生成启动请求。
4. 启动请求进入 TUI 引擎后，由配置系统按 `commandLine > configYaml > environment` 的规则继续解析持久配置项。
5. 网络代理、地区、数据目录等运行期环境则按 CLI 注入顺序覆盖进程环境。

### 明确存在的冲突规则

| 条件 | 行为 | 依据 |
| --- | --- | --- |
| 同时提供 `--session`、`--continue`、`--resume` | 报错并取消启动 | [packages/tui/src/cli/contract.ts:113-118](file://packages/tui/src/cli/contract.ts#L113-L118) |
| `--mode lightweight` 配合历史会话相关参数 | 报错并要求新建会话 | [packages/tui/src/cli/contract.ts:119-124](file://packages/tui/src/cli/contract.ts#L119-L124) |
| `--session` 为空字符串但未使用数组形式 | 作为“浏览会话列表”开启 | [packages/tui/src/cli/contract.ts:93-98](file://packages/tui/src/cli/contract.ts#L93-L98) |
| 模型与 adviser 不能同时用于会话选择画面 | 二者各自单独报错 | [packages/tui/src/cli/contract.ts:131-143](file://packages/tui/src/cli/contract.ts#L131-L143) |
| `--system-prompt` 与 `--system-prompt-file` 同时出现 | 立即报错 | [packages/tui/src/cli/system-prompt-options.ts:167-170](file://packages/tui/src/cli/system-prompt-options.ts#L167-L170) |
| `--system-prompt` 或 `--append-system-prompt` 为空内容 | 立即报错 | [packages/tui/src/cli/system-prompt-options.ts:172-174](file://packages/tui/src/cli/system-prompt-options.ts#L172-L174) |
| 配置文件不存在 | 以空对象回退，不会中断启动 | [packages/config/src/tui-config.ts:62-70](file://packages/config/src/tui-config.ts#L62-L70) |
| 配置文件字段类型不正确 | 该字段被忽略，其他字段仍生效 | [packages/config/src/tui-config.ts:96-126](file://packages/config/src/tui-config.ts#L96-L126) |

`--session`、`--continue`、`--resume` 三类会话恢复方式本质上是互斥的选择。其中 `--resume` 是向后兼容别名，会在内部转换为 sessionId。若三者同时出现，优先处理的是 `explicitSessionId || compatibilitySessionId`，但在此之前已经因多选而中止。

**本节来源**
- [packages/tui/src/cli/contract.ts:66-175](file://packages/tui/src/cli/contract.ts#L66-L175)
- [packages/tui/src/cli/system-prompt-options.ts:33-179](file://packages/tui/src/cli/system-prompt-options.ts#L33-L179)
- [packages/config/src/tui-config.ts:62-152](file://packages/config/src/tui-config.ts#L62-L152)

---

## 全部可选项与环境变量覆盖

### 基础交互参数总览

下列参数均作用于本次 CLI 会话，除非另有说明，否则不会改变 `config.yaml`。

| 选项 | 等价或相关环境变量 | 默认值 | 取值范围 | 优先级说明 |
| --- | --- | --- | --- --- | --- |
| `-m, --model <provider/model>` | 会话内由 provider 解析模型 | 未指定时从配置推导 | provider/model 字符串 | 命令行覆盖启动会话；不提供时使用配置 |
| `--session [<id>]` | 同层持久化 session 数据 | 空时为空闲状态 | 空字符串表示挑选会话列表 | CLI > 会话配置 |
| `-c, --continue` | — | `false` | 布尔开关 | 与 `--session`、`--resume` 互斥 |
| `--resume <id>` | 等同于 `--session <id>` | 空 | 会话 id | 向后兼容路径 |
| `--mode <mode>` | 工作区上下文模式 | `standard` | `standard`、`lightweight` | CLI > 工作区上下文配置 |
| `--ptc` | — | `false` | 布尔开关 | 仅影响本次进程创建的会话 |
| `--tui-mode <mode>` | — | `regular` | `regular`、`fullscreen` | 由 TUI mode 解析器处理 |
| `--advisor <value>` | 需由 `@mavis/shared` 的解析函数校验 | 未暴露或未指定 | provider/model 或 `off` | 由 advisor 覆盖解析器控制 |
| `--lane <name>` | 构建期决定的 managed backend lane | 无 | 字母、数字、`.`、`_`、`-` | 仅 test/staging 构建可用 |
| `--system-prompt <text>` | — | 无 | 非空白文本 | 仅在 process 内存生效 |
| `--system-prompt-file <path>` | — | 无 | 可读绝对或相对路径 | 不可与 `--system-prompt` 混用 |
| `--append-system-prompt <text>` | — | 无 | 非空白文本 | 追加到主体身份提示词之后 |
| `--append-system-prompt-file <path>` | — | 无 | 非空白文件内容 | 不可与 `--append-system-prompt` 混用 |
| `--input <source>` | — | 由 exec 契约决定 | 目前仅接受 `-` | 属于 exec 契约，不适用于普通交互 |
| `--input-format <format>` | — | `text` | `text`、`json` | exec 契约选项 |
| `--cwd <path>` | — | exec 契约默认 | 工作目录 | exec 契约选项 |
| `--file <path>` | — | 空数组 | 任意路径 | 可重复 |
| `--effort <level>` | — | — | 由 headless effort 解析器决定 | exec 契约选项 |
| `--env <environment>` | — | 内部包内部值 | `test`、`staging`、`pre`、`prod` | 仅内部包可用；外部包直接使用会抛出错误 |

### 账号与区域环境变量

CLI 在运行早期统一写入 `MAVIS_REGION`、`MAVIS_DATA_DIR`、`MINIMAX_DATA_DIR`、`MAVIS_BUILD_ENV`。region 的来源顺序是：

1. 显式注入的 `runtimeRegion` 参数。
2. 进程中的 `MAVIS_REGION`，必须是 `cn` 或 `en`。
3. 当前数据目录的 region preference。
4. 共享认证作用域中能复用的一个地区。
5. 回退到 `cn`。

如果希望显式锁定地区，应设置 `MAVIS_REGION=cn` 或 `MAVIS_REGION=en`。注意：`global` 只在登录子命令中使用，CLI 运行时 region 内部枚举是 `cn` 与 `en`。

API Key 的典型环境变量名由具体 provider 决定：

| 用途 | 典型环境变量名 | 说明 |
| --- | --- | --- |
| MiniMax Provider 默认 API Key | `MCODE_PROVIDER_API_KEY` | 新增自定义 Provider 时的后备 |
| Provider 自定义 Key 来源 | `MCODE_PROVIDER_API_KEY` 或其他指定名称 | provider add 时可通过 `--api-key-env` 覆盖 |
| 关闭遥测 | `MCODE_DISABLE_TELEMETRY=1` | telemetry status 的输出明确包含该条目 |
| 通用隐私屏蔽 | `DO_NOT_TRACK=1` | 同样作为 opt-out 环境变量记录 |
| SDK 调用数据目录 | `MINIMAX_DATA_DIR` | code-sdk 子进程会主动注入 |

**本节来源**
- [packages/tui/src/cli/contract.ts:66-175](file://packages/tui/src/cli/contract.ts#L66-L175)
- [packages/tui/src/cli/environment.ts:45-120](file://packages/tui/src/cli/environment.ts#L45-L120)
- [packages/tui/src/cli/telemetry-command.ts:25-79](file://packages/tui/src/cli/telemetry-command.ts#L25-L79)
- [packages/code-sdk/src/mcode.ts:37-46](file://packages/code-sdk/src/mcode.ts#L37-L46)

---

## 登录、区域与凭据相关子命令

### `mcode login`

**作用**：使用浏览器或展示授权地址完成 MiniMax 账户登录。

**语法**

```bash
mcode login [--region cn|global] [--no-browser]
```

**行为**

1. 命令行中先解析 `--region`。合法值为 `cn` 或 `global`；其它值由 commander 抛出 `expected "cn" or "global"` 错误。
2. 若未加 `--no-browser`，则尝试打开浏览器完成授权。
3. 登录结果经由 `main.ts` 的 `runLogin` 回调写出标准输出末尾一行。
4. 成功时返回码通常为 `0`；浏览器不可用或授权 URL 无法展示时，会改用可复制地址并保留自然退出。

| 参数 | 含义 | 默认值 | 错误语义 |
| --- | --- | --- | --- |
| `--region <region>` | 选择 cn 或 global 账户区域 | 未指定时使用运行期地区推导 | 不是 `cn` 或 `global` 时报错 |
| `--no-browser` | 只打印授权地址，不打开浏览器 | false | 没有副作用错误 |
| `--lane <name>` | 测试/预发后端通道 | 无 | 非 test/staging 构建时不允许 |

### `mcode logout`

**作用**：登出当前 CLI 使用的 MiniMax 账户。

**语法**

```bash
mcode logout [--region cn|global]
```

与 `login` 的区别在于，`logout` 不要求 `--browser`，也不输出授权网址；`main.ts` 将其标准输出包裹为一行日志并在成功后退出。

### `mcode acp login / mcode acp logout`

ACP 子系统的账号操作是 `acp login/logout`。它面向 Agent Client Protocol 服务端，不是 TUI 内的 `/login`。若只提供 `mcode acp`，CLI 会尝试启动 ACP server；当实现不可用时报 `ACP server is unavailable.`。

### `mcode provider set-minimax-key`

该命令解决“MiniMax Token Plan 之外的手动 API Key”场景：

```bash
mcode provider set-minimax-key [--api-key-env <NAME>]
```

| 情形 | 行为 |
| --- | --- |
| 找到 key | 保存并切换为使用 MiniMax API Key |
| 环境变量缺失 | 抛出错消息，提示设置 `MCODE_PROVIDER_API_KEY` 或 `--api-key-env` |
| 环境变量为空字符串 | 视为缺失 |

### `mcode checkin`

仓库中未见 `checkin` 的 CLI 子命令注册；与签到相关的内容由 `shared/src/daily-signin.ts` 及 `tui/checkin` 应用层模块承担。现有 CLI 提供的签到相关能力集中在：

- `mcode login`：建立并刷新会话级账号凭据。
- `mcode provider use token-plan` 或 `api-key`：选择凭据来源。
- `mcode provider set-minimax-key`：为 API Key 渠道保存密钥。

### 凭据来源优先级

从 CLI 角度，用户可见的最终选择是：

1. `mcode provider use token-plan` 或 `api-key`。
2. `mcode provider add ... --use` 保存候选并测试首条模型。
3. `mcode provider set-minimax-key`。
4. provider 快照中的 `active` 标记。
5. 未匹配时的失败消息；`minimax-oauth` 类型的 provider 不接受 `provider test`。

**本节来源**
- [packages/tui/src/cli/program.ts:146-215](file://packages/tui/src/cli/program.ts#L146-L215)
- [packages/tui/src/cli/program.ts:526-536](file://packages/tui/src/cli/program.ts#L526-L536)
- [packages/tui/src/cli/provider-command.ts:1-192](file://packages/tui/src/cli/provider-command.ts#L1-L192)
- [packages/tui/src/cli/main.ts:158-175](file://packages/tui/src/cli/main.ts#L158-L175)

---

## Provider 管理子命令

`mcode provider` 是一个分组命令。进入该分组后默认触发 TUI 中的 `/provider` 页面。

```bash
mcode provider list [--json]
mcode provider add --name <name> --base-url <url> --api-format <format> --model <id> [--model ...] [--context-limit <n>] [--output-limit <n>] [--support-image] [--api-key-env <name>] [--use]
mcode provider remove <provider-id> [--yes]
mcode provider test <provider-id> [--model <id>] [--json]
mcode provider use token-plan|api-key
mcode provider set-minimax-key [--api-key-env <name>]
```

### `list`

输出三列信息：

- 第一列为 `*` 或空格，标识 active provider。
- 第二列为 `active`、`enabled` 或 `disabled`。
- 第三列是凭据情况，可能是 `managed login`、数量化的 `N API keys`、已掩码 key、`key saved` 或 `no key`。

添加 `--json` 后会直接输出完整 `McodeProviderSnapshot`。

### `add`

| 选项 | 含义 | 默认值 | 错误语义 |
| --- | --- | --- | --- |
| `--name` | 显示名称 | 必填 | 缺少时报错 |
| `--base-url` | Provider API 基础地址 | 必填 | 缺少时报错 |
| `--api-format` | 接口格式 | `anthropic-messages` | 不在 `MCODE_PROVIDER_API_FORMATS` 时报错 |
| `--model` | 模型 ID，可重复 | 必须至少有一个 | 数量为 0 时报错 |
| `--context-limit` | 每个模型的上下文长度上限 | 无 | 必须为正安全整数 |
| `--output-limit` | 每个模型的输出长度上限 | 无 | 必须为正安全整数 |
| `--support-image` | 声明模型支持图片输入 | 无 | 仅修改模型能力元数据 |
| `--api-key-env` | API Key 所在环境变量名 | `MCODE_PROVIDER_API_KEY` | 找不到 key 时报错 |
| `--use` | 测试首条模型后保存并设为默认 | 仅保存不选择 | 连接测试失败时给出结构化失败消息 |

### `remove`

```bash
mcode provider remove custom_provider:<id> [--yes]
```

未带 `--yes` 时返回错误。确认后才真正删除，避免脚本误删。

### `test`

| 提供者类型 | 行为 |
| --- | --- |
| MiniMax OAuth | JSON 模式下返回 `state: unsupported`；普通模式提示运行 `/login` |
| 自定义 HTTP Provider | 根据 modelId 决定是否对单模型发起连通性测试 |

`--json` 输出 `{ success, status }`。普通模式成功时打印 `Provider available: <id>[/<model>]`；失败时输出结构化摘要与下一步建议。

### `use`

参数为 `token-plan` 或 `api-key`。成功时输出：

- `Using MiniMax Token Plan.`
- `Using MiniMax API Key.`

```mermaid
flowchart TD
    Start(["provider 子命令"]) --> Action{"action 类型"}
    Action -->|list| List["读取 provider snapshot"]
    Action -->|add| Add["验证必填参数"]
    Action -->|remove| Remove{"是否 --yes"}
    Action -->|test| Test{"是否为 minimax_oauth"}
    Action -->|use| Use["切换到 Token Plan 或 API Key"]
    Action -->|set-minimax-key| SetKey["读取 api-key-env 环境变量"]
    Add --> HasModels{"模型列表是否非空"}
    HasModels -->|否| FailAdd["至少需要一个 --model"]
    HasModels -->|是| SaveOrTest["saveAndUse 或 create"]
    SaveOrTest --> AddSuccess["写入 Provider 并输出名称"]
    Remove -->|否| RemoveFail["需要 --yes"]
    Remove -->|是| RemoveSuccess["删除成功"]
    Test -->|是| Skipped["报告由 /login 管理"]
    Test -->|否| CallTest["调用 provider test 应用"]
    SetKey --> MissingKey["环境变量为空或缺失"]
    MissingKey --> KeySuccess["保存并选中 MiniMax API Key"]
    List --> End(["退出"])
    AddSuccess --> End
    RemoveSuccess --> End
    Skipped --> End
    CallTest --> End
    KeySuccess --> End
```

**图表来源**
- [packages/tui/src/cli/provider-command.ts:14-162](file://packages/tui/src/cli/provider-command.ts#L14-L162)
- [packages/tui/src/cli/program.ts:216-338](file://packages/tui/src/cli/program.ts#L216-L338)

**本节来源**
- [packages/tui/src/cli/program.ts:216-338](file://packages/tui/src/cli/program.ts#L216-L338)
- [packages/tui/src/cli/provider-command.ts:1-192](file://packages/tui/src/cli/provider-command.ts#L1-L192)

---

## TUI 内置会话命令清单

`tui` 的内置命令主要通过控制器命令流与输入命令注册。本参考列出与用户交互最直接的一组常用命令；实际可用集合还取决于 build 中启用的插件、技能、平台工具与 beta 功能。

| 命令 | 调用语法 | 主要输出或行为 | 副作用 |
| --- | --- | --- | --- |
| `/sessions` | `/sessions` | 列出可用会话、最近会话与草稿；可选择恢复或新建 | 可能改变当前活动会话 |
| `/help` | `/help` | 列出命令、快捷键与工作空间状态 | 纯查看 |
| `/status` | `/status` | 展示当前会话、模型、上下文长度、运行状态等摘要 | 纯查看 |
| `/provider` | `/provider` | 进入 Provider 管理页面 | 可查看/切换 provider 或保存配置 |
| `/compact` | `/compact` | 压缩当前对话历史 | 重写历史表示；不删除原始日志 |
| `/model` | `/model` | 显示或切换当前会话使用的 model | 可能关闭旧模型关联 |
| `/settings` | `/settings` | 打开设置编辑界面 | 变更写入配置 |
| `/plugins` | `/plugins` | 进入插件管理入口 | 可查看、安装、启用或禁用 |
| `/skills` | `/skills` | 列出或管理技能 | 可能更新工作区技能 |
| `/clear` | `/clear` | 清空当前对话框中的消息视图 | 不影响持久化会话文件 |
| `/exit` | `/exit` | 退出 TUI | 正常结束进程 |
| `/resume` | `/resume <id>` | 恢复指定历史会话 | 可能切换活动会话 |
| `/stop` | `/stop` | 停止当前运行的 turn 或后台任务 | 取消当前工具执行 |

### 返回值语义

内置命令本身没有 Unix 级别 exit code；它的输出进入 TUI 渲染管线。只有 CLI 层命令才有稳定返回码：

- 参数解析失败：由 commander 或解析器返回非 `0`。
- `provider remove` 未确认：返回错误退出码。
- `provider test`：JSON 模式通过 `success` 字段表达；TTY 模式输出人类可读失败信息。
- `runLogin`、`runLogout`、`runProvider`、`runTelemetry`、`runMcp`：`main.ts` 将它们包装为逐行 stdout 输出，失败通常以 `stderr` 或上层 fail-fast 机制呈现。
- `runUpdate`：成功时返回 `0`；下载失败、校验失败、激活失败或非交互式确认后取消都会抛出错误。

### 常见副作用提醒

- `/compact` 与 `/clear` 会影响会话可见内容，前者改写历史投影，后者仅清空显示缓冲。
- `/resume` 与 `/sessions` 中的选择会改变活动会话上下文。
- `/provider` 和 `/plugins` 会写入 `data-dir` 下的持久配置。
- `/settings` 写入 `config.yaml`，其他 CLI 会话可能即时看到变更。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Input as "输入控制器"
    participant Flow as "会话命令流"
    participant Runtime as "运行时会话"
    participant Store as "会话存储"

    User->>Input: "输入 /model 或 /compact"
    Input->>Flow: "解析命令关键字"
    Flow->>Runtime: "获取当前会话状态"
    alt "/model"
        Flow-->>User: "显示当前 provider/model"
    else "/compact"
        Flow->>Store: "压缩历史"
        Flow-->>User: "显示压缩结果"
    end
```

[本图为概念流程图，不对应单一实现文件，故不标注图表来源]

**本节来源**
- [packages/tui/src/cli/main.ts:86-200](file://packages/tui/src/cli/main.ts#L86-L200)
- [packages/tui/src/cli/program.ts:216-338](file://packages/tui/src/cli/program.ts#L216-L338)
- [packages/tui/src/cli/provider-command.ts:1-192](file://packages/tui/src/cli/provider-command.ts#L1-L192)

---

## 快捷键与终端状态配置

### 核心快捷键

| 按键 | 行为 | 备注 |
| --- | --- | --- |
| `Enter` | 发送当前输入回合 | 空输入可能被忽略或转为重新输入 |
| `Shift+Tab` | 展开历史或命令补全面板 | 不同焦点下含义不同 |
| `Alt+M` | 打开模型切换菜单 | 也可通过 `/model` 完成 |
| `Esc` | 取消当前输入回合、弹窗或任务 | 不会误提交 |
| `Ctrl+C` | 停止当前运行任务 | 向 run 层投递中断 |
| `Ctrl+S` | 暂停输出流或冻结渲染 | 便于复制长输出 |

这些快捷键由 TUI engine 的键绑定表驱动，并会根据当前控件类型调整响应行为。例如在编辑器组件中，`Enter` 可能表示换行而非发送；只有在聊天输入焦点下才代表提交。

### OSC 7501 program status 标题

TUI 将进程标题与控制序列交给 TUI 配置解析层：

| 配置项 | 类型 | 默认行为 |
| --- | --- | --- |
| `tui.terminalTitle` | 字符串数组或 `null` | 空或 `null` 可禁用标题更新 |
| `tui.programStatus` | 布尔值 | 默认 true |
| `tui.notifications.when` | `unfocused`、`always`、`never` | 未知值回退为 notify |
| `tui.notifications.method` | `auto`、`osc9`、`osc777`、`bel` | 未知方法回退 |
| `tui.notifications.events` | 字符串数组 | 省略表示启用全部事件；空数组禁用 |
| `tui.statusLine` | 字符串数组 | `undefined` 表示使用 build 默认 |

`parseTuiConfig` 对每个字段做保守解析：类型不符的字段被忽略，不会导致整体配置失效。`terminalTitle` 为 `null` 是唯一显式禁用的表达式；空数组在状态栏语义中表示有意保持空白。

```mermaid
flowchart TD
    Config["config.yaml tui 区块"] --> Validate["类型与取值校验"]
    Validate --> ValidTitle{"terminalTitle 有效?"}
    ValidTitle -->|是| KeepTitle["保留过滤后的字符串列表"]
    ValidTitle -->|否| DropTitle["忽略该项"]
    Validate --> ValidNotify{"notifications 有效?"}
    ValidNotify -->|是| KeepNotify["保留 when/method/events"]
    ValidNotify -->|否| DropNotify["忽略该项"]
    Validate --> ValidStatusLine{"statusLine 有效?"}
    ValidStatusLine -->|是| KeepStatusLine["保留非空字符串列表"]
    ValidStatusLine -->|否| DropStatusLine["忽略该项"]
    KeepTitle --> Render["TUI 渲染"]
    KeepNotify --> Render
    KeepStatusLine --> Render
    DropTitle --> Render
    DropNotify --> Render
    DropStatusLine --> Render
```

**图表来源**
- [packages/config/src/tui-config.ts:62-152](file://packages/config/src/tui-config.ts#L62-L152)

### 通知方法选择

| method | 终端兼容性 | 适用场景 |
| --- | --- | --- |
| `auto` | 由宿主检测 | 大多数现代终端 |
| `osc9` | OSC 9 系列通知 | macOS 原生通知 |
| `osc777` | OSC 777 终端控制 | 支持该扩展的终端 |
| `bel` | `\x07` 响铃 | 低兼容终端兜底 |

`when` 的 `unfocused` 适合只在失去焦点时打扰用户；`always` 可能频繁打断屏幕录制或自动化；`never` 适合 CI 中的 headless 场景。值得注意的是，“未识别的 focus 值”不是静默失败，而是回退到通知。

**本节来源**
- [packages/config/src/tui-config.ts:1-152](file://packages/config/src/tui-config.ts#L1-L152)

---

## 故障诊断与退出行为

### 未登录

**现象**

- Provider test 对 `minimax-oauth` 返回 `unsupported`。
- 请求上游时返回 401 或鉴权失败。
- TUI 可能提示登录后继续，或在 headless 模式中提前终止。

**诊断位置**

1. `provider test <id> --json` 的 `status.state` 与 `lastErrorMessage`。
2. `mcode login --region cn|global` 是否能在当前平台打开浏览器。
3. `MAVIS_REGION` 是否与账号实际所属区域一致。
4. `mcode telemetry status` 是否因 `blockedBy` 导致业务指标被阻断，这不代表登录失败，但会影响遥测输出。

**退出行为**

- provider 参数校验失败立即非 `0`。
- 登录成功后 `main.ts` 将标准输出结果换行写出并自然退出。
- 网络请求失败通常由底层网络代理或远程接口错误传播。

### 模型不可用

**现象**

- `--model` 无法被 provider 解析。
- `provider test` 报告 connection unavailable。
- `mcode provider add --use` 报错并提示 URL、key、模型 id 无效。

**诊断步骤**

1. 先用 `mcode provider list --json` 确认 active provider。
2. 再用 `mcode provider test <provider-id> --model <model-id>` 精确定位模型。
3. 检查 `--api-format` 与 provider 实际返回体是否匹配。
4. 校验 `--context-limit` 与 `--output-limit` 是否超过 provider 限制。

### 网络代理失败

代理配置按以下优先级解析：

1. `ALL_PROXY`（或 `all_proxy`）。
2. `HTTPS_PROXY` 或 `https_proxy`。
3. `HTTP_PROXY` 或 `http_proxy`。
4. 若均未配置，则使用直连代理。
5. `NO_PROXY` 或 `no_proxy` 中的 loopback 地址始终不被代理。

```mermaid
flowchart TD
    Start(["进程启动"]) --> ReadAllProxy["读取 ALL_PROXY/all_proxy"]
    ReadAllProxy --> ReadHttps["读取 HTTPS_PROXY/https_proxy"]
    ReadHttps --> ReadHttp["读取 HTTP_PROXY/http_proxy"]
    ReadHttp --> ReadNoProxy["读取 NO_PROXY/no_proxy"]
    ReadNoProxy --> AllEmpty{"是否都没有值?"}
    AllEmpty -->|是| Direct["创建直连 undici Agent"]
    AllEmpty -->|否| Validate["校验协议与 URL"]
    Validate --> Supported{"协议为 http/https 或 socks5?"}
    Supported -->|是| ProxyAgent["构造 ProxyDispatcher"]
    Supported -->|否| Warn["输出受支持方案告警"]
    ProxyAgent --> Global["设置全局 Dispatcher"]
    Direct --> InstallFetch["安装 fetch 覆盖"]
    ProxyAgent --> InstallFetch
    InstallFetch --> Done(["网络层就绪"])
```

**图表来源**
- [packages/tui/src/cli/network-proxy.ts:26-120](file://packages/tui/src/cli/network-proxy.ts#L26-L120)

支持协议包括：

- `http://`
- `https://`
- `socks5://`
- `socks5h://`

`socks:` 会被归入 SOCKS5 类别；`socks5h:` 会在构造代理前被改写。SOCKS5 支持带有实验性警告标记，但内部已屏蔽唯一的一次 `ExperimentalWarning`。

常见错误：

| 错误来源 | 诊断建议 |
| --- | --- |
| 代理 URL 含用户名密码 | 通过 `redactProxyUrl` 输出的诊断中仅显示 `***` |
| 主机名校验失败 | 检查 no_proxy 是否排除了本地回环 |
| socks5 超时 | 内部连接超时约为 5 秒 |
| 代理服务器不可达 | 先设置 `HTTP_PROXY` 指向代理工具的 `http://` 端口 |

### 权限询问阻塞

当 agent 需要 shell、文件或浏览器权限时，TUI 会进入 permission flow。此时 CLI 不能依靠 stdin/stdout 管道自动化输入，除非显式运行 headless 契约或已在配置中预设许可策略。

建议的排查顺序：

1. 确认是否在 TTY 模式。
2. 检查是否使用了 `--tui-mode fullscreen`，它可能改变输入焦点。
3. 查看 `mcode telemetry status` 的输出，确认遥测未因环境变量被静默阻断。
4. 对自动化工具，优先使用 `exec` 契约、`--mode lightweight` 和新进程会话，避免与 `/sessions` 的历史并发。
5. 使用 `/stop` 或 `Ctrl+C` 终止卡住的 turn，然后再评估是否需要重置会话。

### 更新失败

`mcode update` 会在安装前检测是否有待激活的前缀更新。若当前已检测到计划更新，会直接提示重新激活并返回，而不重复下载。

| 阶段 | 输出关键词 | 失败表现 |
| --- | --- | --- |
| checking | Checking for updates | 网络错误或签名失败 |
| downloading | Downloading release | 包下载或完整性失败 |
| staging | Preparing isolated update | 沙箱准备失败 |
| installing | Installing package | 安装过程中断 |
| validating | Validating installed version | 版本校验失败 |
| activating | Activating new version | 前缀激活失败，会额外写出 journal 错误提示 |
| completed | Completing update | 最后写入成功 |

非交互式情况下 `mcode update` 不会等待确认；它会提示手动执行的命令。交互模式下会询问 `Install the update now? [y/N]`。

**本节来源**
- [packages/tui/src/cli/network-proxy.ts:26-120](file://packages/tui/src/cli/network-proxy.ts#L26-L120)
- [packages/tui/src/cli/update.ts:16-116](file://packages/tui/src/cli/update.ts#L16-L116)
- [packages/tui/src/cli/provider-command.ts:76-162](file://packages/tui/src/cli/provider-command.ts#L76-L162)
- [packages/tui/src/cli/telemetry-command.ts:25-79](file://packages/tui/src/cli/telemetry-command.ts#L25-L79)

---

## 参考依赖关系图

下面的图反映 CLI 装配与运行期的关键依赖。

```mermaid
graph TB
    Entry["packages/tui/src/index.ts"] --> Main["packages/tui/src/cli/main.ts"]
    Main --> Program["packages/tui/src/cli/program.ts"]
    Program --> Contract["packages/tui/src/cli/contract.ts"]
    Program --> SystemPrompt["packages/tui/src/cli/system-prompt-options.ts"]
    Program --> ProviderCommand["packages/tui/src/cli/provider-command.ts"]
    Program --> TelemetryCommand["packages/tui/src/cli/telemetry-command.ts"]
    Main --> Environment["packages/tui/src/cli/environment.ts"]
    Main --> NetworkProxy["packages/tui/src/cli/network-proxy.ts"]
    Main --> Update["packages/tui/src/cli/update.ts"]
    Environment --> DataDir["packages/config/src/data-dir.ts"]
    Program --> HeadlessContract["packages/tui/src/headless/invocation.ts"]
    Main --> SDKEntry["packages/code-sdk/src/mcode.ts"]
```

**图表来源**
- [packages/tui/src/index.ts:1-40](file://packages/tui/src/index.ts#L1-L40)
- [packages/tui/src/cli/main.ts:1-200](file://packages/tui/src/cli/main.ts#L1-L200)
- [packages/tui/src/cli/program.ts:1-118](file://packages/tui/src/cli/program.ts#L1-L118)
- [packages/tui/src/cli/contract.ts:1-65](file://packages/tui/src/cli/contract.ts#L1-L65)

### 推荐排障清单

| 检查项 | 命令 | 期望结果 |
| --- | --- | --- |
| Node.js 版本 | `node -v` | 不小于 `MINIMAX_CODE_SUPPORTED_NODE_VERSIONS` 下限 |
| 地区 | `echo $MAVIS_REGION` | `cn` 或 `en` |
| 数据目录 | `echo $MINIMAX_DATA_DIR` | 位于可信 home 下 |
| Provider 列表 | `mcode provider list --json` | active provider 与 key 数量合理 |
| Provider 连通性 | `mcode provider test <id> --model <m>` | JSON 返回 `success: true` |
| 遥测状态 | `mcode telemetry status` | `enabled` 与 `blockedBy` 符合预期 |
| 更新状态 | `mcode update` | 已是最新或计划激活状态 |

若上述检查均已通过，仍出现会话卡顿或权限阻塞，应优先确认输入设备是 TTY，并使用 `/stop` 或 `Ctrl+C` 释放活跃 turn，再重建会话。

**本节来源**
- [packages/tui/src/cli/main.ts:86-200](file://packages/tui/src/cli/main.ts#L86-L200)
- [packages/tui/src/cli/telemetry-command.ts:25-79](file://packages/tui/src/cli/telemetry-command.ts#L25-L79)
- [packages/tui/src/cli/network-proxy.ts:26-120](file://packages/tui/src/cli/network-proxy.ts#L26-L120)
- [packages/config/src/data-dir.ts:22-85](file://packages/config/src/data-dir.ts#L22-L85)