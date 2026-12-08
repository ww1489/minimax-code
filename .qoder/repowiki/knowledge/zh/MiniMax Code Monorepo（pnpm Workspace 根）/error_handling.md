## 总览

该仓库是一个 pnpm workspace 多包仓库，包含 Mavis Agent 运行时（local-runtime / local-runtime-v2）、浏览器核心（browser-core）、CLI/TUI 产品（tui）以及 TypeScript / Python 两版 mcode SDK（code-sdk、code-sdk-python）。错误处理没有统一的顶层框架，而是按“调用面”分成了若干互相独立、各自定义错误的子域，并在跨进程/跨语言边界通过**退出码 + JSONL 协议 + 枚举化 code** 来协商。

## 1. TUI 层：`TuiFailure` + 分类 + 呈现

`packages/tui/src/failure.ts` 定义了统一的 `TuiFailure` 错误类及其选项类型：
- `TuiFailureCategory` = `'invocation' | 'config' | 'runtime' | 'protocol' | 'internal' | 'cancelled' | 'brokenPipe'`
- `TuiFailureOptions` 扩展原生 `ErrorOptions`，额外携带 `code: string`、可选的 `retryable?: boolean` 与 `details?: Readonly<Record<string, unknown>>`
- 构造函数强制设置 `this.name = 'TuiFailure'`
- 提供 `toTuiFailure(error, fallback)`：若已是 `TuiFailure` 则原样返回（幂等），否则以 fallback 中的 category/code/retryable 包装任意 error，并将原始 error 放入 `cause` 链

`packages/tui/src/user-facing-failure.ts` 负责把失败对象渲染成用户可见文案：
- `TuiFailurePresentation = { message, diagnostic? }`
- `presentTuiFailure(error, options)` 拼接 summary / nextStep / preservation 三部分
- `formatTuiActionFailure` 把 diagnostic 拼进一句自然语句
- `redactTuiSensitiveText(value)` 在展示前做敏感信息脱敏：移除不可打印控制字符，正则替换 `-----BEGIN ... PRIVATE KEY-----`、`sk-...`、`Bearer ...`、Authorization Header、JWT (`eyJ...`) 以及常见的 apikey/token/password/secret/key 赋值
- 特殊标记 `output_limit_exhausted_marker = 'output_limit_exhausted'`，对应摘要常量 `OUTPUT_LIMIT_EXHAUSTED_SUMMARY`，并提供 `isOutputLimitExhaustedFailure(message)` 识别

约束：所有对外展示的失败信息都必须经过 `redactTuiSensitiveText`；`TuiFailure` 是唯一被推荐向上层透传的失败载体。

## 2. mcode SDK：`MCodeError` 族 + 退出码映射

`packages/code-sdk/src/errors.ts` 是 SDK 侧最完整的错误建模：
- `MCODE_EXEC_EXIT_CODES` 冻结了 CLI 退出码：`success=0`、`invocation=2`、`config=3`、`runtime=4`、`timeout=6`、`limit=7`、`internal=70`、`cancelled=130`、`brokenPipe=141`
- `MCodeErrorDetails` 可选携带 `exitCode`、`signal`、最多 64 KiB 的 `stderr`、`cause`、`sessionId`
- `MCodeError` 基类：`name='MCodeError'`，附带 `exitCode`、`signal`、`stderr` 三个字段
- 具体子类：
  - `MCodeInvocationError`（调用拒绝，退出码 2）
  - `MCodeRunError`（非成功状态）：携带 `status`（Exclude<'succeeded'>）、`category`、`code`、`retryable`、`result`、`items`、`sessionId`
  - `MCodeAbortError`（取消，`name='AbortError'`，退出码 130）
  - `MCodeProtocolError`（JSONL 契约破坏 / broken pipe，退出码 141）
  - `MCodeNotFoundError`：暴露常量 `installHint = MCODE_INSTALL_HINT`，支持 `installHint: false` 隐藏安装提示
  - `MCodeVersionError`：附带 `version` 字段
  - `ThreadBusyError`：线程已有 Turn 在进行时抛出
- 工厂函数：
  - `errorForResult(result, items, details)`：根据 `ExecResult.status`（含 `cancelled` → `MCodeAbortError`）映射到具体错误
  - `errorForExit(details)`：按退出码精确选择异常类型，并对 `success==0 但未发 exec.completed` 走 `MCodeProtocolError`
  - 内部 `STATUS_BY_EXIT_CODE` 表把 config/runtime/internal 映射为 `{ status:'failed', category:... }`，其余为 `internal`
- 辅助 `lastLine(text)` 仅取 stderr 最后一行作为 reason

跨语言端 `packages/code-sdk-python/src/minimax_code/errors.py` 是对等的 Python 实现（Python 版本不出现此模块时，本卡片不对其细节断言）。

## 3. 浏览器核心：`BrowserErrorTriple` 三方协议

`packages/browser-core/src/browser-errors.ts` 定义了 provider 与两端共享的稳定契约：
- `BrowserErrorTriple = { readonly code, readonly reason, readonly next }`
- `formatBrowserErrorTriple(triple)` 输出字符串格式 `"CODE: reason Next: next"`——注释明确指出这是“thrown errors carry it as one message”的统一形态，并由桌面 broker 原样转发
- `browserErrorTripleResult(triple)` 生成 `{ success:false, code, error, recovery }` 对象形式

这意味着浏览器层的失败既可用结构化对象传递，也可压缩为单行消息跨边界传递，且三字段语义固定。

## 4. 本地运行时错误上报管道

`packages/local-runtime/src/error-reporting/` 是一个独立的 desktop 错误日志上报子系统，设计目标在模块注释中声明：**“Failures must never affect the main flow”**。
- `index.ts` 导出 `createDesktopErrorReporter`、`formatErrorLog`、`DESKTOP_ERROR_REPORTING_DEFAULTS`、`MAX_EVENT_LOG_BYTES`、`EVENT_LOG_WIRE_VERSION`、`HKDF_SALT`、加密工具与 LLM 集成钩子
- `reporter.ts` 的 `createDesktopErrorReporter(options)` 由批处理器、加密器、Matrix Gateway 客户端组合而成，流程：
  1. `report(event)` 先做大小检查（`Buffer.byteLength(event.event_log, 'utf8') > MAX_EVENT_LOG_BYTES` 则直接丢弃、不做截断，见 design §2）
  2. 仅接受 `event_type === 'llm_request_failure'`，其他事件在上传边界被拒绝（design §2）
  3. 通过内置 `DesktopErrorBatcher` 缓冲并按阈值/定时器批量 flush；`flushIntervalMs`、`maxBufferEvents`、`maxBatchEvents`、`batchSize` 均可配置
  4. flush 回调 `encryptAndSend`：读取 `authContext`（token + user_id），任一缺失即整体放弃整个批次且不重入（design §4.1）
  5. 逐个事件尝试 `encryptEventLog(...)`，单个失败仅 `logger.warn('[error-reporting] failed to encrypt desktop error event; skipping it')`，不会丢弃同批次其它事件
  6. 最终 POST 到 `sendDesktopErrorBatch`；外层再兜住一次 catch，写 `[error-reporting] desktop error flush failed`
- `close()` 内以 `Promise.race([batch.flush(), timeout])` 限制 300 ms 优雅关闭（`CLOSE_FLUSH_TIMEOUT_MS`），注释指明 design §3
- `flush()` 本身也 try/catch
- `formatErrorLog(input)` 是白名单式归一：只保留经校验的 `appVersion`（正则 `/^\d{1,5}\.\d{1,5}\.\d{1,5}$/`）、`metricKind`（限定于 `LLM_ERROR_REASONS`）、以及 `error` / `providerError` 两个字段（经 `snapshotErrorValue`），并写入固定 `schemaVersion: 3`；明文内容、provider URL、message、stack trace 都故意排除，以避免 prompt/凭证/本地路径泄露
- `llm-integration.ts` 暴露 `createLLMFailureReportHook` 及常量 `LLM_REQUEST_FAILURE_CODE_LOCATION = 'packages/agent-core/src/pi-turn-runner/metrics.ts#recordLLMSettled'`、`LLM_REQUEST_FAILURE_EVENT_TYPE`，由 agent-core 在 LLM settle 处主动调用

## 5. 平台级业务错误码

`packages/shared/src/platform-error-codes.ts` 导出后端业务拒绝码：`USER_SEND_RESTRICTED_ERROR_CODE = 40320`。其 JSDoc 明确两条规则：
- “后端直接把这些码写进响应的 `errorCode`，界面和文案按码处理”
- “这些不是模型错误，不放进 `LLM_ERROR_CODES`”

这构成了“平台拒绝类错误”与“LLM 重试类错误”之间的边界约定。

## 6. 架构约定与设计决策总结

| 层次 | 错误载体 | 关键约定 |
|---|---|---|
| TUI / host | `TuiFailure` + `toTuiFailure` | 用 `category` + `code` + `retryable` 表达，`cause` 链保存原始错误；所有展示文本过 `redactTuiSensitiveText` |
| mcode SDK | `MCodeError` 族 | 用 Node `spawn` 退出码作为硬编码断点；`errorForResult` / `errorForExit` 是唯一转换入口 |
| 浏览器核心 | `BrowserErrorTriple` | `code/reason/next` 三元组，既可结构化也可压成单行字符串跨 broker 传输 |
| 桌面上报 | `DesktopErrorReporter` | 只接收 `llm_request_failure`；上报路径必须 try/catch 到底；密文在发送时按 token 派生 key；超大型 log 直接丢弃而非截断 |
| 平台错误码 | `platform-error-codes.ts` | 后端的 `errorCode`，与 `LLM_ERROR_CODES` 互斥 |

总体观察到的约束（均来自源码注释或类型/值签名）：
1. `TuiFailure.code` 是必填字段，`retryable` 默认 `false`；`toTuiFailure` 对 `TuiFailure` 实例幂等。
2. mcode 的错误类别由一组冻结的数字退出码驱动，新增类别应同时更新 `MCODE_EXEC_EXIT_CODES` 与 `STATUS_BY_EXIT_CODE`。
3. `formatErrorLog` 的 schemaVersion 固定为 `3`，只有 appVersion、metricKind、error、providerError 四列合法。
4. 错误上报全链路 catch，并统一走 `logger.warn`，禁止向主流程传播任何异常。
5. 用户可见的失败文本一律经过 `redactTuiSensitiveText`，禁止直接把 error.message 抛给终端。

此外，`packages/shared/src/byok-error-attribution.ts`、`packages/shared/src/llm-error-classifier.ts`、`packages/shared/src/local-resource-errors.ts`、`packages/agent-core/src/pi-turn-runner/metrics.ts`、`packages/tui/src/terminal-text.ts` 等文件还承载各垂直领域的错误分类/标注/归因逻辑，但不在本次证据扫描范围内，故不作展开描述。