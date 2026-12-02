# Codex Boss 测试与可靠性

## 已执行的验证

均针对 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，Windows。

| 层级 | 命令/证据 | 结果与边界 |
|---|---|---|
| 类型检查 | `pnpm typecheck` | PASS：renderer、Electron 与 test TypeScript 配置编译成功 |
| 构建 | `pnpm build` | PASS：Vite renderer bundle 与 Electron 输出生成 |
| 单元/架构 suite | `pnpm test --reporter=json --outputFile=...`（本次复核） | 3,678 tests：3,673 PASS、5 FAIL；失败详情见下表 |
| 桌面 smoke | Native Electron smoke mode | PASS：`rendererLoaded=true`、`nativeCompleted=true`、`completionVisible=true`；仅本地任务，无 provider session |
| 外部 CI | [run 36492659490](https://github.com/zhiheng-zhang-Mera/Codex-Boss/actions/runs/36492659490) | 成功，但运行在 `06d423c171cacf5cd7ab741616fa58e57b3003dd`，与审查 revision 不同 |

本次失败逐项：

| 测试 | 数量 | 观察到的失败 | 归因与性质 | 后续措施 |
|---|---:|---|---|---|
| `tests/acceptance/platform-architecture-diagnostics.test.ts` | 2 | 缺少 `artifacts/platform-foundation/phase-01/architecture-snapshot.json`；第二断言因同文件不存在而 `ENOENT` | 当前 checkout 未包含该生成验收产物，属于缺失派生产物；再生成须按项目流程记录来源，不能手动造文件把测试变绿 | 在完整验收流程生成并复核快照，再重跑两项断言 |
| `tests/unit/city/architecture-hosted-shadow.test.ts` | 1 | 找不到冻结提交 `b5b511d750f11a7573b24e7b04c545b44d73b3da` | 环境问题已明确：当前 Git 仓库是 shallow clone，提交对象不在本地；不是运行时代码断言 | 用完整历史 checkout/fetch-depth 0 后重跑 |
| `tests/unit/city/city-final-acceptance.test.ts` | 1 | E1 期望 `UNVERIFIED`，实际 `OPEN` | E1 由 `city-ledger-provenance.cjs` 实际 exit code 决定；当前历史不完整会使 provenance validator 无法通过 Git 锚定。属于验收输入/checkout 条件问题，不能据此断言业务逻辑已回归 | 完整历史后单独复核 E1，再检查剩余 city 仪表 |
| `tests/unit/city/city-ledger-provenance.test.ts` | 1 | CC-063 预期首次引入提交前缀 `bc0ec39`，resolver 返回空或不匹配 | 当前 checkout 缺失 `bc0ec39` 提交对象；同属浅克隆导致的历史证据不可用 | 获取完整 Git 历史后复核；保留该约束，不改弱断言 |

此前既有 portfolio 记录记为 **9 失败、2 skipped**，归类概述提到缺失 phase artifacts、冻结祖先、Windows temp path、缺失 catalogue/artifact 目录；当时没有保留下逐断言 JSON。本轮同一 pinned SHA 的结构化复跑为 **5 失败、0 pending**，失败分布也不同。只发布本轮可逐项核对的 5 项，保留历史 9 项摘要为旧观测；两次计数不一致，不能拼接成一次测试结果。尚未找到旧 run 的逐测试机器报告，因此旧 9 项无法逐条可靠映射。

## 可靠性机制与失效路径

### Worker/runtime 终止

`Scheduler.executeWithTimeout` 以 `AbortController` 把超时传给 adapter，并把超时/异常映射成统一失败结果。有限重试受 `maxRetries <= 3` 校验；AUTH_REQUIRED、USER_ACTION_REQUIRED 和永久失败会停止当前候选的自动尝试。只有 replay-safe 的 TIMEOUT/UNKNOWN 才继续向后备 runtime；非 replay-safe 请求会返回给上层，不能假设远端未执行。

Codex CLI adapter 用 child process map 支持按 job cancel，执行失败会保留 runtime failure。网页调用的取消能力声明为 false，实际取消能力比 CLI 弱；第三方网页已发送的请求不一定可撤回。

### 应用退出与恢复

任务计划和阶段信息写入 StateStore 与 TaskLedger；ledger 版本递增并拒绝 stale checkpoint，支持按任务重新读取最新检查点。恢复调度器记录 `retryAt` 和 failure context。启动时 task store 恢复 snapshot，并处理上次启动 session。数据写入存在多个文件/存储，因此崩溃点可能留下局部状态；恢复代码需要 reconciliation，而非声称跨文件原子提交。

### 重复执行与外部副作用

并行 batch 为每个结果保留 settled 状态；单个 adapter 重试次数和 batch 并行度有界。WorkBook 多网页发送通过 dispatch checkpoint 把预检、发送、采集与 COMMITTED 结果联系起来。若部分外部 provider 已接受发送，记录 `requiresReconciliation`，不以本地回滚假装删除远端消息，也不自动重放不安全动作。

### 错误完成与证据缺失

`continuationFor` 拒绝在当前 run 没有全部 PASS、缺少已提交 checkpoint 或存在 reconciliation 时返回 COMPLETE。`TaskFinalizer` 查找当前轮 artifact、构建/读取 evidence bundle；缺 artifact、空内容或未决争议会阻止输出最终答复。带 verification contract 时，REWORK 会使任务回到 waiting。该设计减少“收到响应即完成”，但对外部科学/事实真伪仍依赖 reviewer 与来源质量。

## 尚未建立的可靠性证据

- 本轮没有完成长时间 soak、真实 provider 登录/发送/捕获、所有 provider 页面变化回归或跨机器迁移测试。
- 本机 smoke 只覆盖本地任务完成画面，没有证明 renderer/main 崩溃恢复或真实 agent 会话恢复。
- 完整 Git 历史尚未取齐，导致两项历史锚定断言不可执行；验收产物也未生成。
- CI 通过来自不同 commit，不能替代 pinned commit 的 CI 结果。
