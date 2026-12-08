# 06 模型说要执行，谁来决定放不放行？

[返回目录](README.md) · [上一章](05-tool-disclosure-and-cache.md) · [下一章](07-extensions-and-plugins.md)

**权限决定这次工具调用能不能继续；扩展可以给 Agent 增加能力，也可以处理工具结果；pi 则在执行循环的指定位置回调宿主。** MiniMax Code 管规则和装配，pi 运行到相应位置时，调用已经接好的处理函数。

前一章的 `RuntimeTool` 就接在这条链上。宿主的前置处理接到 `agent.beforeToolCall`，后置处理接到 `agent.afterToolCall`。模型提出调用，只是这条执行链的开始，并不意味着工具已经获准执行。

## 一次工具调用，先检查，再执行，再处理结果

pi 真正调用工具函数之前，会 `await` 宿主接入的 `beforeToolCall` 处理结果。宿主在这里运行前置检查、扩展 hooks 和权限判断。检查没有结束，工具就先不执行；允许之后，才会走到 `RuntimeTool.impl.execute()`，由工具实现真正干活。

工具返回后，pi 再调用 `afterToolCall`，让宿主接好的后置处理加工结果。例如下一章的扩展会按条件缩短过长日志。处理后的工具结果加入对话，模型才能据此判断下一步。

```mermaid
flowchart TD
    A["模型提出调用"] --> B["执行前回调"]
    B --> C["宿主前置检查"]
    C --> D{"通用权限结果"}
    D -->|allow| E["执行工具实现"]
    D -->|deny| F["返回拒绝结果"]
    D -->|ask| G["等待用户审批"]
    G -->|允许| E
    G -->|拒绝或取消| F
    E --> H["执行后回调"]
    H --> I["宿主处理结果"]
    I --> J["结果加入对话"]
    F --> J
    J --> K["模型看到结果"]
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

图里的“执行前回调”和“执行后回调”分别就是 `beforeToolCall`、`afterToolCall`。其中 `allow / deny / ask` 画的是**进入通用权限检查后的分支**。更前面的专项策略可能直接拦截；部分 TUI 内置工具也可能跳过这一层，后文单独说明。

权限检查不是在提示词里写一句“危险操作请先询问”，然后依赖模型遵守。代码中的 `LocalTurnPermissionGate` 拿到**真实工具名、实际参数和会话信息**，再决定允许、拒绝还是询问。策略拒绝时，可以直接把错误结果和原因交给模型，**不需要先执行一遍工具函数**。因此模型自己说“已经获得同意”，不算程序收到授权。

---

## 一次需要确认的写入，怎样停住，又怎样继续？

假设模型要修改项目里的一个文件，而且这次写入**已经被策略判为需要人工确认**。这个前提很重要：不是所有写入都会弹窗，也不是所有入口都经过相同检查。

调用走到执行前检查时，宿主得到 `ask`，于是保存待审批请求，创建一个等待审批结果的 Promise，再发送 `permission.ask` 事件。TUI 收到事件，展示这次操作和可选决定。此时写文件的实现还没有执行，停住的是等候检查结果的那段执行代码。

如果你在界面上选择允许，宿主收到决定，按匹配规则处理授权，再结束这个 Promise 的等待。检查返回允许后，执行链才继续到 `impl.execute()`，实际写入文件。写入结果随后经过 `afterToolCall`，回到模型面前。

如果你拒绝，宿主就让等待以拒绝结束，本次写入不会执行，模型收到拒绝结果。等待期间任务被取消，也按拒绝结束，不会因为没人回答就默认执行。

**等待的是实际执行代码的 Promise，不是让模型再生成一句“用户已经同意”。** 界面按钮把决定交给宿主，不直接调用写文件函数；只有这次审批的结果回到执行链，等待才算结束。

### `allowOnce` 的名字，不能代替真实授权范围

| 选择或内部名 | 当前 TUI 文案或含义 | 规则保存与结果 |
| --- | --- | --- |
| `allowOnce` | **Allow for this conversation** | 有可保存的匹配规则时，记录会话级允许；后续匹配动作可能不必再问。 |
| 全局允许 | **Always allow matching actions** | 将相应规则保存到全局；仍受匹配范围限制，不是允许今后做任何事。 |
| 拒绝（deny） | 拒绝当前请求 | 返回拒绝；有对应匹配规则时，也可能保存会话级拒绝规则。 |

所以，不能仅凭 `allowOnce` 就读成“仅这一次”。要看实际保存的规则与作用范围。

键盘操作也要看所在页面：**主选项页按 Esc 会拒绝；二级确认页的 Esc 可能先返回上一级。**

---

## TUI 的例外：跳过局部检查，不是取消所有限制

生产装配保留了这个真实条件：

```ts
enforceBuiltinTools:
	options.executor.cliProductPolicy === true && options.executor.tuiProductPolicy !== true,
```

| 产品标记 | `enforceBuiltinTools` 的结果 |
| --- | --- |
| CLI 策略为 `true`，TUI 策略不为 `true` | `true`：要求这层通用检查强制覆盖内置工具。 |
| 当前 TUI：两个产品标记均为 `true` | `false`：可走内置工具的局部跳过路径。 |

当前 TUI 中，**来源标记为 `builtin` 或 `builtin-matrix`、且 Plugin 的 `PreToolUse` 没有要求 `ask`** 的调用，会跳过这层通用权限检查。这里的“内置”由这两个来源值判断，不是只要工具名字看起来常用，就能跳过。

- **`PreToolUse` 要求 `ask` 时，不能通过这条内置工具路径跳过检查。**
- 临时 side-session 的确认、Plan 模式的工具限制、专项安全 hooks，仍可能阻止调用。

这既解释了“写文件不一定弹窗”，也限定了例外的范围：跳过的是一层检查，不是整条执行链。

---

## 插件、参数变化和默认分支，分别怎么看？

生产执行前链会处理专项检查、插件执行前处理、工具策略和权限判断。Plugin 的 `allow` 不是最高权限。

| 情况 | 实际约束 |
| --- | --- |
| Plugin 返回 `allow`，但策略已经 `deny` | 插件允许不能盖过已有的策略拒绝。 |
| Plugin 更新了参数 | 需要重新校验、重新作出决定，不能沿用旧参数的批准。 |
| 工具没有注册对应 checker 等情况 | 权限核心可能默认 `allow`；不能概括成“没有允许规则就全部 ask”。 |

例如，原本批准写入**甲文件**，插件却把参数改为**乙文件**。甲文件的批准不能直接成为乙文件的授权，这就是参数更新后需要重新检查的原因。

---

## 换一个入口，检查面对的还是同一个工具吗？

外层入口和里面真正执行的工具，不一定是同一个检查对象。前一章的隐藏工具调用尤其需要区分：

| 调用入口 | 执行前后检查面对谁？ | 应怎样理解 |
| --- | --- | --- |
| `run_code` 中调用子工具 | 构造真实子工具调用，复用执行前后的 hooks。 | 外层获准运行代码，不代表子工具全部放行；子调用也继承产品策略，不等于每次弹窗。 |
| `mcp_invoke` 使用 `tool_ref` | 先解析真实目标，让后续 hooks 和权限检查面对目标工具；通过后登记一次性授权。 | 这条路径显式处理了真实目标的授权。 |
| `mcp_invoke` 使用 `tool_name` | 本次追踪未发现相同的目标改写流程；入口解析到目标后直接调用其实现。 | 未证明它与 `tool_ref` 具有完全相同的目标级审批。 |

> **这是源码观察，不是本次已经运行复现的绕过漏洞，也不代表所有 MCP 调用都没有保护。**

---

## 权限模式不是“总安全开关”

有的模式改变“遇到待确认动作后怎么办”，有的预置某些编辑动作的允许规则。它们不能代替整条执行链。

- **`bypassPermissions`**：在对应权限处理层，把剩余 `ask` 转为 `allow`，但保留 `deny`。
- **Plan**：另一个工具策略，不是同一组权限模式中的普通值。

更细的模式和配置读取限制见[附录](09-questions-and-boundaries.md)。判断实际行为时，要同时看**入口、工具来源、产品策略**，不能概括为“所有工具统一审批”。

工具权限也只约束它覆盖的调用路径，**不等于任意 Plugin 代码已受到操作系统隔离**。

---

## 想顺着源码读

- [执行前后回调的接线](../../packages/agent-core/src/pi-turn-runner/tools.ts#L93)与[调用工具实现](../../packages/agent-core/src/pi-turn-runner/tools.ts#L175)
- [pi 等待执行前检查](../../third_party/pi-mono/packages/agent/src/agent-loop.ts#L803)
- [生产工具执行前处理链](../../packages/local-runtime-v2/src/service/turn-system/agent-host/execution/plugin-hook-tool-lifecycle.ts#L91)
- [TUI 对应的产品标记](../../packages/local-runtime-v2/src/services.ts#L1053)与[内置工具检查条件](../../packages/local-runtime-v2/src/service/turn-system/agent-host/native-production-dependencies.ts#L300)
- [何时跳过通用权限检查](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts#L667)与[内置工具来源的准确值](../../packages/local-runtime-v2/src/service/turn-system/agent-host/runner/policy/local-turn-permission-gate.ts#L991)
- [创建待审批请求](../../packages/local-runtime/src/api/local-permission-approval-service.ts#L53)与[保存会话或全局规则](../../packages/local-runtime/src/api/local-permission-approval-service.ts#L148)
- [审批按钮的实际文案](../../packages/tui/src/tui/features/interaction/permission-picker.ts#L94)
- [子工具重新进入检查](../../packages/agent-core/src/pi-turn-runner/ptc-tool-executor.ts#L207)
- [统一入口对真实目标的处理](../../packages/local-runtime-v2/src/service/turn-system/agent-host/execution/plugin-hook-tool-lifecycle.ts#L306)

[下一章：扩展实际改了哪一步？](07-extensions-and-plugins.md)
