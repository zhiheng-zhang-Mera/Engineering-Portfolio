# Codex Boss 测试与可靠性
# Codex Boss testing and reliability

## 已执行的验证
## Executed verification

以下均针对固定提交 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，环境为 Windows。
All checks below target pinned revision [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080) on Windows.

| 层级<br>Layer | 命令/证据<br>Command/evidence | 结果与边界<br>Result and boundary |
|---|---|---|
| 类型检查 | `pnpm typecheck` | PASS：renderer、Electron 与 test TypeScript 配置均编译成功 |
| Typecheck | `pnpm typecheck` | PASS: renderer, Electron, and test TypeScript configurations compiled successfully |
| 构建 | `pnpm build` | PASS：Vite renderer bundle 与 Electron 输出生成 |
| Build | `pnpm build` | PASS: Vite renderer bundle and Electron outputs generated |
| 单元/架构 suite | `pnpm test --reporter=json --outputFile=...`（本次复核） | 3,678 项：3,673 PASS、5 FAIL；失败详情见下方 |
| Unit/architecture suite | `pnpm test --reporter=json --outputFile=...` (this review) | 3,678 tests: 3,673 PASS, 5 FAIL; details below |
| 桌面 smoke | Native Electron smoke mode | PASS：`rendererLoaded=true`、`nativeCompleted=true`、`completionVisible=true`；仅本地任务，无 provider session |
| Desktop smoke | Native Electron smoke mode | PASS: `rendererLoaded=true`, `nativeCompleted=true`, `completionVisible=true`; local task only, no provider session |
| 外部 CI | [run 36492659490](https://github.com/zhiheng-zhang-Mera/Codex-Boss/actions/runs/36492659490) | 成功，但运行在不同提交 `06d423c171cacf5cd7ab741616fa58e57b3003dd` |
| External CI | [run 36492659490](https://github.com/zhiheng-zhang-Mera/Codex-Boss/actions/runs/36492659490) | Passed, but ran at a different commit, `06d423c171cacf5cd7ab741616fa58e57b3003dd` |

## 本次失败分类
## Failure classification for this run

| 测试<br>Test | 数量<br>Count | 观察到的失败<br>Observed failure | 归因与后续<br>Attribution and follow-up |
|---|---:|---|---|
| `tests/acceptance/platform-architecture-diagnostics.test.ts` | 2 | 缺少 `artifacts/platform-foundation/phase-01/architecture-snapshot.json`，后续断言报 `ENOENT` | checkout 中缺少生成的验收产物；须按项目流程生成并复核，不能手造文件让测试通过 |
| `tests/acceptance/platform-architecture-diagnostics.test.ts` | 2 | Missing `artifacts/platform-foundation/phase-01/architecture-snapshot.json`; a subsequent assertion reports `ENOENT`. | The checkout lacks a generated acceptance artifact; generate and review it through the project process rather than fabricating a file to pass the test. |
| `tests/unit/city/architecture-hosted-shadow.test.ts` | 1 | 找不到冻结提交 `b5b511d750f11a7573b24e7b04c545b44d73b3da` | 当前 Git 是 shallow clone，缺少提交对象；完整历史后重跑 |
| `tests/unit/city/architecture-hosted-shadow.test.ts` | 1 | Frozen commit `b5b511d750f11a7573b24e7b04c545b44d73b3da` was not found. | The current Git checkout is shallow and lacks the commit object; rerun with full history. |
| `tests/unit/city/city-final-acceptance.test.ts` | 1 | E1 期望 `UNVERIFIED`，实际为 `OPEN` | E1 由实际 exit code 决定；历史不完整导致 provenance validator 无法按 Git 锚定。完整历史后单独复核 |
| `tests/unit/city/city-final-acceptance.test.ts` | 1 | E1 expected `UNVERIFIED` but was `OPEN`. | E1 depends on the actual exit code; incomplete history prevents Git anchoring by the provenance validator. Recheck E1 separately with full history. |
| `tests/unit/city/city-ledger-provenance.test.ts` | 1 | CC-063 预期首次引入提交前缀 `bc0ec39`，resolver 返回空或不匹配 | checkout 缺少该提交对象；完整 Git 历史后复核，保留约束，不弱化断言 |
| `tests/unit/city/city-ledger-provenance.test.ts` | 1 | CC-063 expected introduction commit prefix `bc0ec39`, but the resolver returned empty or a mismatch. | The checkout lacks that commit object; rerun with full Git history, retaining rather than weakening the assertion. |

此前作品集记录为 **9 失败、2 跳过**，概述了缺失 phase artifacts、冻结祖先、Windows temp path 及缺失 catalogue/artifact 目录；当时没有逐断言 JSON。本次相同 pinned SHA 的结构化复跑为 **5 失败、0 pending**，失败分布不同。这里只发布本次可逐项核对的结果，并保留旧摘要为历史观察；不得拼接为一次运行。旧 9 项无法可靠逐条映射。
An earlier portfolio record reported **9 failed, 2 skipped**, mentioning missing phase artifacts, frozen ancestors, Windows temp paths, and missing catalog/artifact directories; no assertion-level JSON was retained. A structured rerun at the same pinned SHA yielded **5 failed, 0 pending**, with a different distribution. This page publishes the individually verifiable current results and retains the earlier summary as a historical observation; the two must not be combined into one run. The earlier nine failures cannot be reliably mapped individually.

## 可靠性机制与失效路径
## Reliability mechanisms and failure paths

### Worker/runtime 终止
### Worker/runtime termination

`Scheduler.executeWithTimeout` 用 `AbortController` 将超时传给 adapter，并把超时/异常映射为统一失败结果。`maxRetries <= 3` 限制重试；AUTH_REQUIRED、USER_ACTION_REQUIRED 和永久失败会停止自动尝试。仅 replay-safe 的 TIMEOUT/UNKNOWN 可有限重试或转向后备 runtime。网页 adapter 不支持真正取消已被外部页面接受的动作。
`Scheduler.executeWithTimeout` propagates timeouts to adapters with `AbortController` and maps timeouts/exceptions to a normalized failure. `maxRetries <= 3` bounds retries; AUTH_REQUIRED, USER_ACTION_REQUIRED, and permanent failures stop automatic attempts. Only replay-safe TIMEOUT/UNKNOWN requests may be retried a bounded number of times or sent to a fallback runtime. A web adapter cannot truly cancel an action already accepted by an external page.

### 应用退出与恢复
### Application exit and recovery

任务计划和阶段信息写入 StateStore 与 TaskLedger；ledger revision 检测陈旧 checkpoint。恢复调度器记录 `retryAt` 与 failure context。多文件持久化可能在崩溃时留下局部状态，因此恢复需 reconciliation，不能宣称跨文件原子提交。
Task plans and phases are written to StateStore and TaskLedger; ledger revisions detect stale checkpoints. The recovery scheduler records `retryAt` and failure context. Multiple persisted files can leave partial state after a crash, so recovery needs reconciliation; cross-file atomic commits are not claimed.

### 重复执行与外部副作用
### Duplicate execution and external side effects

并行 batch 为每个结果保留 settled 状态，adapter 重试和 batch 并行度有界。WorkBook 多网页发送以 checkpoint 关联预检、发送、采集与 COMMITTED 结果。若 provider 可能已接收部分发送，则记录 `requiresReconciliation`；不假装本地回滚删除远端消息，也不自动重放不安全动作。
Parallel batches retain settled state for each result, and adapter retries/batch concurrency are bounded. WorkBook multi-page sends use checkpoints to link preflight, send, collection, and COMMITTED results. If a provider may have accepted a partial send, `requiresReconciliation` is recorded; the system does not pretend a local rollback deleted the remote message or automatically replay an unsafe action.

### 错误完成与证据缺失
### Incorrect completion and missing evidence

`continuationFor` 在本轮 run 未全部 PASS、缺少已提交 checkpoint 或存在 reconciliation 时拒绝 COMPLETE。`TaskFinalizer` 查找本轮 artifact 并读取 evidence bundle；artifact 缺失/为空或争议未决会阻止最终答复。带 verification contract 时，REWORK 会让任务回到 waiting。它能减少“收到响应即完成”，但事实核验仍取决于 reviewer 与来源质量。
`continuationFor` rejects COMPLETE if current-round runs have not all passed, the committed checkpoint is missing, or reconciliation is pending. `TaskFinalizer` finds current-round artifacts and reads the evidence bundle; missing/empty artifacts or unresolved disputes block the final response. With a verification contract, REWORK returns the task to waiting. This reduces “response received means complete,” but factual validation still depends on reviewers and source quality.

## 尚未建立的可靠性证据
## Reliability evidence not yet established

- 本轮未做长时间 soak、真实 provider 登录/发送/捕获、所有 provider 页面变化回归或跨机器迁移测试。
- No long soak, real provider login/send/capture, regression across all provider page changes, or cross-machine migration test was performed in this round.
- 本机 smoke 只覆盖本地任务完成画面，未证明 renderer/main 崩溃恢复或真实 agent session 恢复。
- The local smoke covers only a local-task completion screen; it does not prove renderer/main crash recovery or recovery of real agent sessions.
- Git 历史未完整获取，两项历史锚定断言不可执行；验收产物也未生成。
- Full Git history was unavailable, making two history-anchored assertions unexecutable; acceptance artifacts were also not generated.
- CI 通过来自不同 commit，不能替代 pinned commit 的 CI 结果。
- The successful CI run is from a different commit and cannot replace CI results for the pinned revision.
