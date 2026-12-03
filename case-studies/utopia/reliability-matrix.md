# 可靠性与失败模式矩阵
# Reliability and Failure-Mode Matrix

本矩阵区分固定源码可见的处理方式、当前复验结果和仍未知的语义。历史验收只作为独立来源，不继承到固定版本本机复验。
This matrix separates behavior visible in the pinned source, current rerun results, and unknown semantics. Historical acceptance is treated as a separate source and is not inherited by the pinned-revision local rerun.

| 故障/边界 | 已记录机制 | 当前证据 | 未证明/待补验证 |
|---|---|---|---|
| City SQLite 不可用或初始化失败 | canonical City Store 拒绝以空状态启动；保护权威状态一致性 | 固定源码审阅与契约/Store 测试说明 | 本轮未做文件损坏、磁盘满、锁冲突或恢复演练；备份/恢复目标未量化 |
| 客户端 API/schema 版本不兼容 | 请求携带版本头，Gateway 拒绝不兼容版本；事件 WS 有版本/认证检查 | 源码问答和固定契约存在记录 | 全部旧/新客户端组合、错误响应兼容性及 WS 重连回放未完整测试 |
| Reference Node 离线 | Node 通过心跳登记并周期轮询 claim；无法连接时后续周期重试 | 固定源码行为说明；历史验收有单主机+Android 范围报告 | 离线任务超时、租约到期、重新领取和重复副作用保证未在本轮故障注入 |
| 任务领取竞争/重复请求 | Store 对 claim/幂等与状态转换有契约测试；关键路径有唯一状态权威 | 测试套件中含幂等/重放断言类别 | 本轮 3 项测试失败，不可假设所有拒绝路径有效；跨实例并发与 crash-after-side-effect 未验证 |
| 事件 WebSocket 断连 | HTTP snapshot 与 WS event 分工；客户端可重新同步为设计路径 | 协议说明和源码审阅 | cursor 失效/事件 gap/重复或乱序/重连窗口测试不足；不宣称无损 exactly-once stream |
| Filesystem adapter 非法路径/输入 | workspace 边界、受限操作和显式输入验证属于 adapter/契约设计 | 两项文档读取测试目前拒绝 `CORRUPT_INPUT`，作为失败保留 | 失败样本与根因需要取得对应日志核对；拒绝结果仍属有用防线，但未证明全部边缘安全 |
| 远程程序失败/超时 | 显式启用、路径/程序范围、`shell:false`、argv、超时/输出限制和 receipt | 固定源码及问答记录 | 进程树终止、部分副作用、receipt 丢失与重试幂等性未完整验证；不是 OS 级沙箱 |
| Capability Bridge 文档读取拒绝 | Gateway/adapter 请求校验拒绝不合格输入 | 固定复验 `capability-adapters.test.mjs`、`city-roads.test.mjs` 两项失败，均为 `CORRUPT_INPUT` | 当前未知是 fixture、文档路径/编码，还是契约意图；不得静默将拒绝改成成功 |
| inventory 工具缺 `yaml` | 工具必须解析 `city/package.json` 依赖 | 固定复验 `cex790-current-inventory.test.mjs` 失败，无法 resolve `yaml` | 测试依赖声明/隔离策略需修复；不能因此宣称产品 Gateway 运行失败 |
| Gateway health `degraded` | health API 将部分健康暴露为降级状态 | 临时目录隔离烟测 HTTP 200、`status=degraded` | 未定位 degraded 的组件/原因；HTTP 200 只证明端点响应 |

| Failure/boundary | Recorded mechanism | Current evidence | Not proven / follow-up |
|---|---|---|---|
| City SQLite unavailable or initialization failure | Canonical City Store refuses to start empty, protecting authoritative-state consistency | Pinned-source review and Store/contract-test notes | No corruption, disk-full, lock-contention, or recovery drill this round; backup/recovery objectives are unquantified |
| Incompatible client API/schema version | Requests carry version headers; Gateway rejects incompatible versions; event WS checks version/authentication | Recorded in source Q&A and pinned contracts | Full old/new client matrix, error-response compatibility, and WS reconnect/replay not fully tested |
| Reference Node offline | Node registers by heartbeat and polls claim periodically; it retries on later cycles after connection failure | Pinned-source behavior notes; historical acceptance covers one host plus Android | Offline task timeout, lease expiry, re-claim, and duplicate-side-effect guarantees were not fault-injected this round |
| Claim race/duplicate request | Store has contract tests for claim/idempotency/state transitions; one state authority owns critical path | Test suite includes idempotency/replay assertion categories | Three current test failures prevent assuming all rejection paths work; cross-instance races and crash-after-side-effect are unverified |
| Event WebSocket disconnect | HTTP snapshot and WS events have separate roles; client resynchronization is a design path | Protocol notes and source review | Cursor expiry, gaps, duplicate/out-of-order events, and reconnect windows lack full tests; no exactly-once/lossless stream claim |
| Invalid Filesystem adapter path/input | Workspace bounds, constrained operations, and input validation are part of adapter/contract design | Two current document-read tests reject `CORRUPT_INPUT`; failures remain recorded | Failure fixtures/root cause need their logs; rejection is a useful guard but does not prove every edge is safe |
| Remote program failure/timeout | Explicit opt-in, path/program scope, `shell:false`, argv, timeout/output bounds, and receipts | Pinned source and Q&A records | Process-tree termination, partial side effects, lost receipts, and retry idempotency are not fully verified; this is not an OS sandbox |
| Capability Bridge document-read rejection | Gateway/adapter request validation rejects invalid input | Two pinned rerun failures in `capability-adapters.test.mjs` and `city-roads.test.mjs`, both `CORRUPT_INPUT` | Unknown whether fixture, document path/encoding, or intended contract; do not silently change rejection to success |
| Inventory tool missing `yaml` | Tool needs to resolve `city/package.json` dependencies | Pinned rerun `cex790-current-inventory.test.mjs` failed to resolve `yaml` | Test dependency declaration/isolation needs repair; this does not establish Gateway product runtime failure |
| Gateway health `degraded` | Health API surfaces partial health as degraded | Isolated temporary-directory smoke returned HTTP 200 and `status=degraded` | Degraded component/cause was not isolated; HTTP 200 proves endpoint response only |

## 可靠性结论
## Reliability conclusion

Utopia 的源码和契约体现出把状态、版本、拒绝路径与运行收据显式建模的工程意图；本机复验同时暴露输入拒绝和测试依赖问题，并观察到 degraded health。现有证据支持“存在明确的边界/失败表示”，不支持“系统已具备完整多设备故障恢复或生产可靠性”。
Utopia's source and contracts show engineering intent to model state, versions, rejection paths, and runtime receipts explicitly. The local rerun also exposed input-rejection and test-dependency problems and observed degraded health. Evidence supports the presence of explicit boundaries/failure representations, not complete multi-device failure recovery or production reliability.
