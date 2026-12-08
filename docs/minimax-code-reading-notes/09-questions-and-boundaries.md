# 09 速查：工具默认值、权限模式与常见误解

[返回目录](README.md) · [上一章](08-session-history-and-events.md) · [原始问答](10-original-conversation.md)

> 这一章用来查细节。想理解完整过程，先看对应章节；想确认一个默认值或例外，直接查下面的表。

## 1. 工具什么时候会按需展示？

### 先查默认值

以下是**当前本地工具目录**采用的默认值，不是所有共享库的统一默认值。

| 配置或限制 | 当前值 | 用人话说 |
| --- | --- | --- |
| `enabled` | `true` | 打开自动策略，但不代表所有工具都会被延后展示 |
| `modelWhitelist` | `[]` | 默认没有模型命中自动策略白名单 |
| `thresholdPct` | `0.15` | 计算工具说明的 token 阈值时使用的比例 |
| `minDeferCount` | `1` | 至少有一个候选工具，才继续判断 |
| 候选数量判断 | 超过 `64` 个 | 满足资格后，数量过多可触发延后展示 |
| `topKDefault` | `5` | 一次搜索默认返回 5 项 |
| `topKMax` | `20` | 一次搜索最多返回 20 项 |

**关键点：开关打开，不等于资格通过。** 默认白名单为空，不能据此说“所有 MCP 工具开箱就会懒加载”。

### 再看判断顺序

下图只画自动策略。显式按需工具和 Plugin App 可以有独立处理，不套用这张图的全部条件。

```mermaid
flowchart LR
    A["候选工具"] --> B{"资格达标？"}
    B -->|否| C["不触发自动延后"]
    B -->|是| D{"超出阈值？"}
    D -->|否| C
    D -->|是| E["按需展示用法"]
    E --> F["需要时再搜索"]
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

| 图中的判断 | 实际检查什么 |
| --- | --- |
| 自动处理资格 | 开关开启、有模型、命中白名单、候选数达标 |
| 超过阈值 | 候选数大于 64，或工具定义的估算 token 超过计算阈值 |
| token 阈值 | 不只看比例，还可能受固定预算影响 |

搜索结果中的 `total` 只表示**这次返回了几项**，不是整个工具目录的总数。

---

## 2. “源码里有”与“当前 CLI 在用”，怎么区分？

| 对象 | 本次确认的事实 | 不能据此承诺什么 |
| --- | --- | --- |
| 当前 CLI 工具目录 | 调用规划器时没有传入窗口状态 | 新版跨轮工具窗口已在 CLI 启用 |
| 新版工具窗口代码 | 库中有目录规划、定义快照和请求整理实现 | 重启或压缩后一定自动恢复全部工具用法 |
| 512 项 LRU | 保存进程内状态 | 永久落盘，或等同于模型服务缓存 |
| PTC 隐藏工具 | 可以加入代码调用的子工具集合 | 全部用法都已写进模型看到的工具说明 |
| 缺失工具解析器 | 补充当前执行批次的工具 | 动态改写模型请求里的工具声明 |

> 读源码时分两步：先找到实现，再沿调用方确认它有没有进入当前产品入口。只完成第一步，不能下“已经启用”的结论。

---

## 3. 权限模式改变的是哪一步？

**适用范围：请求已经进入相应权限处理层。** 当前 TUI 的部分内置工具可能跳过通用检查，不能把下面的表理解成所有工具的统一执行流程。

| 模式 | 到这一层后怎么处理 | 不是这个意思 | 普通 YAML 读取接受？ |
| --- | --- | --- | --- |
| `default` | 剩余待确认动作交给审批 | 没有 allow 就一律 ask | 是 |
| `auto` | 对适用动作尝试自动分类，必要时仍询问 | 所有动作自动放行 | 是 |
| `acceptEdits` | 预置 edit、write、apply_patch 等允许规则，再按默认流程处理 | 允许任意工具 | 否 |
| `bypassPermissions` | 把该层剩余 ask 转成 allow，保留 deny | 可以覆盖所有拒绝 | 是 |
| `off` | 前置硬安全检查后跳过审查，删除另有处理 | 关闭整条链上的一切检查 | 是 |
| `dontAsk` | 内部分支把 ask 转成 deny | 不弹窗就默认执行 | 否 |

- **Plan 是独立工具策略**，不是上表中的一个普通权限模式。
- “类型里有这个值”和“直接写进普通 YAML 会生效”是两回事。
- 自动分类失败、不可用或无法确定时，仍可能需要人工确认。

审批如何暂停、按钮如何保存规则、TUI 为什么有例外，见[第 06 章](06-permissions-and-approval.md)。

---

## 4. 扩展和插件，哪些已经接进生产？

| 对象 | 当前确认到哪一步 | 阅读时注意 |
| --- | --- | --- |
| 长输出、图片处理、请求环境报告 | 已确认安装到生产扩展集合 | 三个实例的过程见第 07 章 |
| 失控检测、输出限制恢复 | 生产集合还包含这些宿主扩展 | 配置项不能用相同 ID 替换宿主内置扩展 |
| skills 扩展、`permissionExtension` | 找到实现，但本次未确认当前 CLI 的生产安装 | 导出一个函数，不代表产品已启用 |
| 用户 Plugin | 宿主先解析能力包，再接入对应系统 | 不等于内部 `AgentExtension` 协议 |

本轮开始、结束由宿主驱动；扩展登记工具和处理函数，**不替代 pi 的模型与工具循环**。

---

## 5. 名词与容易混淆的地方

| 名词 | 用人话说 | 别和什么混淆 |
| --- | --- | --- |
| 宿主 | MiniMax Code 中管理会话、能力和规则的本机代码 | 不是模型服务器 |
| provider | 把请求接到某个模型服务的适配代码 | 换它，通信格式也可能变化 |
| schema | 检查参数有哪些字段、是什么类型 | 参数合法，不等于符合用户意图 |
| hook | 程序到某个时机自动调用的函数 | 不一定是模型主动调用的工具 |
| IPC | 进程间通信的总称 | stdio 管道是其中一种，不只指 socket |
| CDP | 控制 Chrome 的协议 | 当前 CLI 用 WebSocket 承载它 |
| pi 的 `turn_end` | 底层一次推进过程的结束事件 | 不一定是整轮用户任务已经收尾 |

### 原对话中的疑问，回到哪里看？

这里留简短答案方便回查，具体例子和推导在对应章节。

| 问题 | 简短答案 | 详解 |
| --- | --- | --- |
| 用的是 pi SDK，还是启动 pi 命令行？ | 主链在同进程创建 pi `Agent`，另外复用工具和消息转换组件 | [第 02 章](02-entrypoints-and-transports.md)、[第 03 章](03-pi-runtime.md) |
| 读文件的链路为什么出现两次 pi？ | 外层是 Agent 执行循环，内层是普通读取函数，不是两个模型在思考 | [第 03 章](03-pi-runtime.md) |
| 自己的工具交给 pi 后，谁执行函数？ | pi 调用包装后的工具，包装函数再回调 MiniMax Code 的实现 | [第 04 章](04-tool-registration.md) |
| 搜到的工具放在哪里？ | 用法作为工具结果追加到消息中，不是在系统提示词或 `tools` 中临时插入全部定义 | [第 05 章](05-tool-disclosure-and-cache.md) |
| 下次用同一个工具，还必须搜索吗？ | 当前有效上下文仍有用法时，技术上不必；搜索不是每次执行的注册或授权步骤 | [第 05 章](05-tool-disclosure-and-cache.md) |
| 工具多了，会不会记混？ | 模型可能选错工具或混用参数；宿主按名称精确查找，但参数合法不等于动作选对 | [第 05 章](05-tool-disclosure-and-cache.md) |
| 搜到工具，就查到工单了吗？ | 没有。搜索拿用法，调用才拿业务数据 | [第 05 章](05-tool-disclosure-and-cache.md) |
| 输入前缀有缓存，就不用重新查工单了吗？ | 不是。模型输入缓存不等于业务结果缓存，也不替模型整理记忆 | [第 05 章](05-tool-disclosure-and-cache.md) |
| 模型说“已经获得同意”，工具就能执行吗？ | 不能据此授权。实际执行代码要等宿主检查和对应审批结果 | [第 06 章](06-permissions-and-approval.md) |
| 扩展是另一个给模型调用的工具吗？ | 不一定。长日志、图片和报告实例是在指定时机自动执行的处理 | [第 07 章](07-extensions-and-plugins.md) |
| 新建了 Agent，上次对话就没了吗？ | 不会因此丢失。宿主保存并重新装入历史 | [第 08 章](08-session-history-and-events.md) |

---

## 6. 这些笔记验证了什么？

| 已确认 | 没有做过的验证 |
| --- | --- |
| 当前源码的调用关系、分支与装配位置 | 真实模型和 MCP 服务调用 |
| 本次 vendored pi-coding-agent 版本为 `0.79.1` | 最新在线 SDK 与本地版本完全一致 |
| 权限调用链和入口差异 | 审批端到端测试或绕过漏洞复现 |
| 缓存选项和遥测读取方式 | 实际缓存命中率、媒体恢复成功率 |

原完整架构图的[生成回执](diagrams/delivery-receipt.json)和[布局检查](diagrams/minimax-code.visual-check.json)仍保留。它做过布局与截图检查，未完成按钮交互验证；这些结果不等于真实产品调用已验证。

## 源码入口

只在需要核对时打开，不必顺着逐个阅读。

- [本地工具搜索默认值](../../packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts#L1152)
- [自动延后披露的条件](../../packages/agent-tools/src/mcp-disclosure/plan.ts#L103)
- [当前 CLI 调用没有传窗口](../../packages/local-runtime-v2/src/service/turn-system/agent-host/assembly/local-turn-tool-catalog.ts#L382)
- [新的跨轮工具连接代码](../../packages/agent-tools/src/mcp-disclosure/turn-wiring.ts#L44)与[进程内会话状态](../../packages/agent-tools/src/mcp-disclosure/session-state.ts#L85)
- [PTC 可执行工具与工具说明分开](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/ptc/run-code-tool.ts#L135)
- [权限规则与默认判断](../../packages/agent-modules/permission/src/permission-core.ts#L168)
- [模式处理与编辑允许规则](../../packages/local-runtime/src/permissions/facade.ts#L566)
- [普通配置接受哪些模式](../../packages/config/src/config.ts#L2179)
- [配置扩展与内置扩展的合并](../../packages/local-runtime-v2/src/service/turn-system/production-composition.ts#L907)
- [当前 vendored 包版本](../../third_party/pi-mono/packages/coding-agent/package.json#L3)
- [pi turn 与宿主 step 的对应](../../packages/agent-core/src/pi-turn-runner/events.ts#L754)

[继续阅读：11 组原始技术问答完整保留版](10-original-conversation.md) · [返回目录](README.md)
