# Codex Boss 技术问答
# Codex Boss technical Q&A

以下回答依据固定源码提交 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，逐题区分实现证据与边界。
The answers below are based on pinned source revision [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080) and distinguish implementation evidence from limitations.

## 1. 为什么由 Electron 主进程拥有任务状态？
## 1. Why does the Electron main process own task state?

主进程协调 task 状态、调度、provider 页面、本地持久化和 CLI 生命周期。若 renderer 保存权威状态，页面重载或崩溃会脱离真实 provider 执行；若 provider 页面决定完成，未经 review 的外部内容可能直接终结任务。主进程组合 `StateStore`、TaskLedger、`MainCommander` 和 Scheduler；renderer 通过 preload bridge 发命令并订阅快照。代价是主进程组合更复杂，且存储分布在多个持久介质。
The main process coordinates task state, scheduling, provider pages, local persistence, and CLI lifecycle. If the renderer owned authoritative state, reloads/crashes could diverge from provider execution; if provider pages decided completion, unreviewed external content could terminate tasks. The main process composes `StateStore`, TaskLedger, `MainCommander`, and Scheduler; the renderer issues commands and subscribes to snapshots through preload. The trade-off is more complex main-process composition and persistence across multiple stores.

## 2. 如何限制 renderer 访问本机特权能力？
## 2. How is renderer access to local privileged capabilities limited?

Electron 主窗口关闭 Node Integration，启用 sandbox/context isolation，并由 preload 暴露固定 `BossBridge` 方法。renderer 调用产品操作，而非任意 ipcRenderer channel 或 Node API。证据见 `bootstrap/runtime.ts` 与 `preload.ts`。这减少默认权限，但 handler 仍需运行时校验输入和授权；本次未证实所有 handler 检查 sender 来源。
The Electron main window disables Node Integration and enables sandbox/context isolation; preload exposes a fixed set of `BossBridge` methods. The renderer invokes product operations rather than arbitrary ipcRenderer channels or Node APIs. See `bootstrap/runtime.ts` and `preload.ts`. This reduces default privilege, but handlers still need runtime input/authorization checks; this review did not establish sender-origin checks on every handler.

## 3. 任务如何表示与推进？
## 3. How are tasks represented and advanced?

task snapshot 保存目标、provider、模式、状态、输入对象、时间和验证策略；provider run 单独记录 phase、outcome、review 与 artifact。MainCommander 编译初始计划并登记 TaskLedger；`TaskStateMachine` 定义有限状态转换。当前轮 runs 通过并提交 dispatch checkpoint 后才进入完成路径。源码仍存在直接 `setTaskStatus` 调用，因此并非所有迁移都集中在一个 reducer。
Task snapshots store goal, provider, mode, status, input object, timestamps, and verification policy; provider runs separately record phase, outcome, review, and artifacts. MainCommander compiles the initial plan and records it in TaskLedger; `TaskStateMachine` defines finite transitions. Completion is possible only after current-round runs pass and the dispatch checkpoint is committed. Some direct `setTaskStatus` calls remain, so transitions are not fully centralized in one reducer.

## 4. 如何区分执行结束与验证完成？
## 4. How is execution completion distinguished from verified completion?

adapter 的 SUCCESS 只表示一次调用成功返回。run 还需完成并获得 review PASS；dispatch checkpoint 必须 COMMITTED 且不需 reconciliation；当前轮还须有非空 artifact，证据无未决争议。显式 verification contract 返回 REWORK 时 task 停在 waiting。此门槛证明流程完成，不证明现实事实正确。
Adapter SUCCESS means only that one invocation returned successfully. A run also needs completion and review PASS; the dispatch checkpoint must be COMMITTED with no reconciliation; the current round needs a non-empty artifact and no unresolved evidence dispute. An explicit verification contract returning REWORK leaves the task waiting. These gates establish workflow completion, not real-world factual correctness.

## 5. 不同 provider 如何隔离？
## 5. How are different providers isolated?

`RuntimeAdapter` 统一健康检查、能力声明、执行与取消；registry/router 按角色、可用性和策略选择。网页 provider 使用独立持久 Electron session partition；Codex CLI 以独立进程运行；API adapter 负责 HTTP 与 usage 映射。统一 adapter 不意味着取消能力、远端副作用或计量语义相同。
`RuntimeAdapter` standardizes health checks, capability declarations, execution, and cancellation; registry/router select by role, availability, and policy. Web providers use separate persistent Electron session partitions, Codex CLI runs in a separate process, and API adapters handle HTTP and usage mapping. A common adapter does not make cancellation, remote side effects, or metering semantics identical.

## 6. Worker/runtime 异常终止时会怎样？
## 6. What happens when a worker/runtime terminates unexpectedly?

Scheduler 将 timeout 转为可重试失败并向 adapter 发 abort；异常映射为 UNKNOWN。若错误可重试且 task 标记 replay-safe，则可在有限次数内重试或切换后备 runtime；否则停止并写回恢复状态。网页 adapter 不能真正取消已被外部网页接收的动作，因此 timeout 不代表远端未执行。
Scheduler converts timeouts to retryable failures and sends abort to the adapter; exceptions map to UNKNOWN. If retryable and marked replay-safe, work may be retried a bounded number of times or moved to a fallback runtime; otherwise it stops and records recovery state. A web adapter cannot truly cancel an action accepted by an external page, so timeout does not mean the remote action did not occur.

## 7. 怎样处理重复和中断请求？
## 7. How are duplicate and interrupted requests handled?

单 task 执行有 in-flight 去重点；WorkBook dispatch 以稳定 task/checkpoint 和阶段记录区分预检、发送、采集、提交。可安全重放的调用有界重试；若 provider 可能已接收部分消息则要求 reconciliation，避免整组自动重发。无法对第三方网页提供 exactly-once 语义。
Each task has in-flight deduplication; WorkBook dispatch uses stable task/checkpoint and phase records for preflight, send, collection, and commit. Safely replayable calls have bounded retries; if a provider may have received a partial message, reconciliation is required rather than resending the entire set. Exactly-once semantics cannot be guaranteed for third-party websites.

## 8. 应用重启后怎样恢复？
## 8. How does the app recover after restart?

启动时 StateStore 读取 data root snapshot；TaskLedger 按 task id 读取最新 revision checkpoint，scheduler 可重新排期达到 `retryAt` 的工作。Conversation history 与 artifact 清单用于回溯。本轮没有强制终止/重启完整实测，多个 store 也不是单一原子事务。
At startup, StateStore reads the data-root snapshot; TaskLedger loads the latest revision checkpoint by task ID, and the scheduler can reschedule work whose `retryAt` has arrived. Conversation history and artifact lists support review. A full forced-termination/restart exercise was not performed, and multiple stores do not form one atomic transaction.

## 9. 执行证据如何绑定 task？
## 9. How is execution evidence linked to a task?

task id 关联 provider runs；run 结果含 taskId/jobId，成功产物含 artifact id；evidence bundle manifest 引用 artifact ids；最终响应保存 evidenceBundleId 与 sourceArtifactIds。TaskFinalizer 再比较当前 artifact ids，防止合成期间输出变化后提交旧结论。这证明引用链与流程检查，不单独证明本机内容未遭有权限用户篡改。
Task IDs link provider runs; run results carry taskId/jobId, successful artifacts have artifact IDs, evidence-bundle manifests reference artifact IDs, and final responses store evidenceBundleId/sourceArtifactIds. TaskFinalizer compares current artifact IDs again to prevent stale conclusions after output changes during synthesis. This establishes reference links and workflow checks, not tamper-proofing against a local user with sufficient permissions.

## 10. ExecutionGate 是否保护全部高影响操作？
## 10. Does ExecutionGate protect every high-impact operation?

不能这样说。边界清单已将 `ExecutionGate` 与 execution-kind capability mapping 标为 `mapped`；这是映射状态，不等于默认主流程启用。固定提交中，`main.ts` 通过 `new ExecutionGate()` 创建 gate，而无 authorizer 参数；gate 只有收到 `ExecutionGateOptions.authorizer` 才运行 capability 判断。清单其他边界仍有 legacy/out-of-scope 路由，所有 shell、filesystem、git、network 入口也未被逐一验证。来源见[边界清单](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44)、[主流程](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003)和[gate 构造/授权逻辑](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L77)。要证明不可绕过，需要在实际调用入口接线并用拒绝测试覆盖。
That cannot be claimed. The boundary inventory marks `ExecutionGate` and the execution-kind capability mapping as `mapped`; this is a mapping status, not proof that the default main flow enables it. In the pinned revision, `main.ts` creates the gate with `new ExecutionGate()` and no authorizer argument; capability checks run only when `ExecutionGateOptions.authorizer` is supplied. Other inventory entries still use legacy/out-of-scope routes, and every shell, filesystem, git, and network entry point has not been checked individually. See the [boundary inventory](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44), [main flow](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003), and [gate construction/authorization logic](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L77). Proving bypass resistance requires wiring the actual entry points and testing rejection paths.

## 11. 当前测试与构建支持什么结论？
## 11. What conclusions do current tests and builds support?

固定 revision 的记录支持 typecheck、build 和 native smoke 成功；最新完整单测复跑为 3,678 项中 3,673 通过、5 失败。失败涉及缺失架构快照、浅克隆缺历史锚点以及 city provenance 与期望状态不一致等。外部 CI 成功记录来自其他提交。因此可说“本机编译成功、桌面 smoke 可见、单测未全通过”，不能称固定 revision CI 通过或测试全绿。
Pinned-revision records support successful typecheck, build, and native smoke; the latest full unit rerun had 3,673 passes and 5 failures out of 3,678. Failures involved a missing architecture snapshot, missing history anchors in a shallow clone, and city-provenance status mismatches. External CI success is from another commit. The supported summary is “local compilation succeeded, desktop smoke was observed, unit tests were not all green,” not “pinned CI passed” or “all tests passed.”

## 12. 哪些可靠性/安全限制最重要？
## 12. Which reliability/security limitations matter most?

主要限制：第三方网页 DOM 与登录会变；timeout 无法证明远端未接受非幂等操作；artifact review 不是事实真伪 oracle；ExecutionGate authorizer 未注入默认主进程；本轮缺少真实 provider session、崩溃恢复、签名包及完整历史验收证据。因此当前定位是带证据与失败门的本地控制台，不是自治执行代理或安全认证产品。
Key limits: third-party DOM/login flows change; timeout cannot prove a non-idempotent remote operation was not accepted; artifact review is not a truth oracle; the ExecutionGate authorizer is not injected in the default main process; and this review lacks evidence for real provider sessions, crash recovery, signed packages, and full historical acceptance. The current positioning is therefore a local console with evidence and failure gates, not an autonomous execution agent or security-certified product.
