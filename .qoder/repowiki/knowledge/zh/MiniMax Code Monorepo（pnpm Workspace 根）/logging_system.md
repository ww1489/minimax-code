## 1. 使用的框架与工具

- **核心日志引擎**: `pino`（通过 `packages/shared/src/logging/structured-logger.ts`）。
- **开发/终端可读格式**: `pino-pretty`，被封装在 `createPrettyStream` 中，默认 `singleLine: true`、`hideObject: true`、`translateTime: 'SYS:HH:MM:ss.l'`。
- **磁盘持久化**: 自实现的 `DiskLogTransport`（`disk-transport.ts`），基于 `node:fs/promises`，**不引入任何第三方日志框架**。
- **依赖注入位置**: 日志对象作为依赖传入，而非模块内全局单例直接 `import logger` —— 由 local-runtime 启动阶段调用 `configureLocalRuntimeLogging` / `configureImLogger` 替换底层实例。

## 2. 关键文件与包

| 文件 | 职责 |
|---|---|
| `packages/shared/src/logging/structured-logger.ts` | 创建 pino 实例、自动推断 caller 位置 (`source` 字段)、`wrapTraceContextLogger` trace context 代理、`createStructuredLogger(options)` API |
| `packages/shared/src/logging/disk-transport.ts` | 按小时切分 + 总字节封顶的磁盘轮转传输，提供 `write()`/`flush()`/`close()`/`getCurrentFilePath()` |
| `packages/shared/src/logging/redact-log-secret.ts` | 日志敏感信息脱敏辅助 |
| `packages/shared/src/logging/index.ts` | 统一导出 `createStructuredLogger`、`wrapTraceContextLogger`、`createDiskLogTransport` 等 |
| `packages/shared/src/local-runtime-logging/logger.ts` | Local Runtime 主工程日志门面：`info/warn/error` + `ctxInfo/ctxWarn/ctxError`，`configureLocalRuntimeLogging` / `flushLocalRuntimeLogging` / `shutdownLocalRuntimeLogging` |
| `packages/shared/src/local-runtime-logging/im-logger.ts` | IM 子系统独立门面，固定 prefix = `im-runtime`，与主运行时光标分离；API 镜像上一份 |
| `packages/shared/src/local-runtime-logging/metric-registry.ts`、`metrics.ts`、`legacy-metric-names.ts`、`index.ts` | 指标采集相关，不属于日志但同属 observability 子目录 |
| `packages/tui/src/observability/` | TUI 侧的可观测性适配层（消费上层 logger） |
| `packages/local-runtime-v2/src/application/` | v2 运行时装配处，最终调用 `configureLocalRuntimeLogging` / `configureImLogger` 挂入 disk 输出 |

## 3. 架构与约定

### 3.1 分层模型（四层）

```
业务代码
   → 门面 (logger.ts / im-logger.ts)
      → wrapTraceContextLogger（把 ctx.traceId 标准化到 `{ ctx: { traceId } }`）
         → pino + pino-pretty 格式化 → 双通道写入
            ├─ primary（process.stdout 或 fd） → 终端 / journald / stdio 采集器
            └─ optional DiskLogTransport → `<dir>/<prefix>-<YYYYMMDDHH>[.N].log`
```

### 3.2 结构化字段约定

- 每次日志都会混入 `source` 字段，由 `getCallerLocation()` 从调用栈解析出 `basename(file):lineNumber`，自动跳过 `/pino/` 和自身 `structured-logger.ts` 等内部堆帧。
- 上下文日志统一走 `ctx*` 方法，traceId 放在标准 `{ ctx: { traceId } }` 字段中；禁止手写顶层 `traceId`，由 `wrapTraceContextLogger` 代理保证。
- pino-pretty 的 messageFormat 会保留所有非标准键（`standardKeys = {level, time, pid, hostname, source, msg, traceId}`）并做 JSON 序列化追加，形成类似 `[source] [traceId] message {k:v}` 的单行文本。

### 3.3 颜色与双通道输出设计

- 当 `NODE_ENV !== 'production'` 时 `colorize` 默认为 on（包括 Electron 应用，因为其 `NODE_ENV` 未设置）。
- 磁盘通道始终剥离 ANSI CSI 序列（`stripAnsi`）后再写入，原因是反馈上传 bundle 中的 `LOCAL_RUNTIME_ERROR_LEVEL_REGEX` 扫描器需要纯净文本以提取 ERROR/WARN/FATAL 上下文。终端副本保留颜色。
- `isolateLoggerDestination` 把 stdout 包装为独立 `Writable`，stdout 失败不抛错（避免刷屏 terminal），磁盘失败进入 `onError` 回调；任何一条日志失败都不会传播给调用者。

### 3.4 磁盘轮转策略（disk-transport.ts）

| 配置项 | 默认值 | 含义 |
|---|---|---|
| `maxBytesPerFile` | 50 MiB | 单文件大小软上限，超过后在同小时内递增 `.1.log`、`.2.log`…（整行大于上限仍完整写入） |
| `maxTotalBytes` | 512 MiB | 该目录下所有文件总大小硬上限，超出即回收最老文件 |
| `retentionMs` | 7 天 | mtime 硬截止，超过即删除 |
| `now` | `Date.now` | 时钟钩子，供测试注入可变的“当前时间” |
| `onError` | no-op | 后台 IO 失败的唯一错误出口，**write 从不抛错** |
| `prefix` | `'runtime'` | 输出 `<prefix>-<YYYYMMDDHH>.log`；IM 日志强制 `'im-runtime'` |

- 轮转时机：**每小时一次**（`formatHourKey` → `YYYYMMDDHH`），比 Electron main-process 日志器的按天切分更细——因为本地运行时繁忙场景下活跃度 >100k 行/小时，按天会导致单文件过大、grep/尾读困难。
- 单次写入用单个 promise chain 串行化同一 transport 的全部 write，保证行顺序严格不变；`flush()` 让调用方在打包诊断前等待落盘。

### 3.5 进程生命周期约定

- Host 启动时调用 `configureLocalRuntimeLogging({ dir })` / `configureImLogger({ dir })` 挂载磁盘 arm，省略 `dir` 则退化为 stdout-only（测试/早期 boot 路径）。
- Electron `will-quit` 或 CLI 优雅关闭时调用 `shutdownLocalRuntimeLogging()` / `shutdownImLogger()`，同步释放上一个传输（旧传输的 close 以 fire-and-forget 在后台执行，避免拖慢冷启动）。
- 诊断收集/反馈上报路径调用 `flushLocalRuntimeLogging()` / `flushImLogger()` 再读取日志目录。

### 3.6 可见性范围约束（有文档背书）

- `local-runtime-logging/logger.ts` 的注释明确写道：business code **must** 导入该模块提供的 logger API，**不得**调用 `console.*`，也**不得**直接触及 `@mavis/shared/logging`；这样能保证字段形状稳定、来源经过 trace context wrapper，且 host 可以无侵入地替换传输实现。
- 诊断事件（带隐私标记的 JSONL、redaction metadata、diagnostic bundles）有意保持在 `packages/local-runtime/src/observability/`，它们属于诊断事件 sink，不是工程日志门面。
- IM 日志的主机接入点同样位于 Electron main 与 CLI `tui.ts` 中，由 `bindAccessControlAuditLogger` 适配器桥接到 AC store。

### 3.7 测试友好性

- 暴露 `__getBaseLoggerForTests()` 和 `__getActiveDiskTransportForTests()` 两个仅用于 spec 的内联辅助，使测试可以直接断言结构化调用与旋转状态，无需 mock 整个 module。

## 4. 已观察到的模式与约束（描述性总结）

1. 所有工程日志经由 `createStructuredLogger` / `wrapTraceContextLogger` 构建，再经 `LocalRuntimeLogger` 门面调用 `info/warn/error` + `ctx*`。
2. `source` 字段自动生成（caller file:line），`traceId` 一律从 `{ ctx: { traceId } }` 注入。
3. 磁盘日志固定走 `<dir>/<prefix>-<YYYYMMDDHH>[.N].log` 命名；main 运行时使用 `runtime-*`，IM 子系统固定 `im-runtime-*`，两者互斥。
4. 磁盘写入永不阻塞调用者、永不抛错，错误统一走 `options.onError`。
5. 磁盘通道永远去掉 ANSI 转义；控制台输出保留颜色（开发/非 production 环境默认开启）。
6. 轮转粒度是小时级别 + 每文件 50MiB + 总用量 512MiB + 7 天 retention，全部可在 `ConfigureLocalRuntimeLoggingOptions` 覆盖。
7. 宿主负责生命周期管理（configure / flush / shutdown），transport 本身不注册任何 process exit hook（代码注释明确指出这是 host concern）。
8. IM 日志与主运行日志拥有独立的 Pino 实例和独立磁盘传输，以避免审计行与通道杂音互相干扰，便于单独 grep/保留/轮转。

### 权威来源清单

- `packages/shared/src/logging/structured-logger.ts`：`getCallerLocation`、`createPrettyStream`、`createStructuredLogger`、`isolateLoggerDestination`、`wrapTraceContextLogger`。
- `packages/shared/src/logging/disk-transport.ts`：`DiskLogTransportOptions` 接口注释 + `createDiskLogTransport` 中的常量与旋转逻辑。
- `packages/shared/src/local-runtime-logging/logger.ts`：Module-level facade、`configureLocalRuntimeLogging`、`flushLocalRuntimeLogging`、`shutdownLocalRuntimeLogging`、`__getBaseLoggerForTests`。
- `packages/shared/src/local-runtime-logging/im-logger.ts`：`configureImLogger`、`imLogger` 门面、`__getActiveDiskTransportForTests`。
- `packages/shared/src/logging/index.ts`：公共导出入口。
- `packages/tui/src/observability/`（由目录结构确认存在配套适配层）。
