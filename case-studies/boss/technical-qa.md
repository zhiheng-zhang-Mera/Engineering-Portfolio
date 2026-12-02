# Codex Boss 技术问答

以下回答基于固定源码提交 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，并在每题中区分实现证据和边界。

## 1. 为什么由 Electron 主进程拥有任务状态？

**回答：** 主进程是 task 状态、调度、provider 页面、本地持久化与 CLI 生命周期的共同协调边界。若 renderer 保存权威状态，页面重载或 renderer 崩溃会与实际 provider 执行脱节；若 provider 页能决定完成，则未经 review 的外部内容可直接终结任务。

主进程组合 `StateStore`、TaskLedger、`MainCommander` 和 Scheduler；renderer 通过 preload bridge 发起命令并订阅快照。证据见 [`persistence.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/bootstrap/persistence.ts)、[`main.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts)。代价是主进程组合复杂，存储服务还分布在多个持久化介质中。

## 2. 如何限制 renderer 对本机特权能力的访问？

**回答：** Electron 主窗口关闭 Node Integration，启用 sandbox 与 context isolation，并用 preload 暴露固定的 `BossBridge` 方法。renderer 调用的是产品操作（如创建 task、更新状态或打开 provider），不是任意 ipcRenderer channel 或 Node API。

证据见 [`runtime.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/bootstrap/runtime.ts) 与 [`preload.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/preload.ts)。这降低了 renderer 的默认权限，但每个 IPC handler 仍需运行时验证输入与授权；本次审查未证实所有 handler 都做 sender 来源检查。

## 3. 任务如何被表示和推进？

**回答：** task snapshot 保存目标、provider、模式、状态、输入对象、时间与验证策略；provider run 独立记录每个调用的 phase、outcome、review 和 artifact。MainCommander 编译初始计划并登记 TaskLedger；`TaskStateMachine` 允许 queued/running/waiting/paused/cancelled/completed/failed 的有限转换。当前轮各 run 通过并提交 dispatch checkpoint 后，才允许 completion 路径。

证据见 [`contracts.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/src/shared/contracts.ts)、[`task-state-machine.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/task-state-machine.ts)、[`continuation-router.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/continuation-router.ts)。限制是现存工作流中还有直接 `setTaskStatus` 调用，状态迁移并非处处只由一个 reducer 管理。

## 4. 如何区分执行结束与经过验证的完成？

**回答：** adapter 的 SUCCESS 只代表一次运行返回成功。run 还需要完成并获得 review PASS；当前 dispatch checkpoint 要 COMMITTED 且无需 reconciliation；最终还必须有当前轮非空 artifact，证据包无未决 dispute/insufficient claim。显式 verification contract 若返回 REWORK，会把 task 停在 waiting。

证据见 [`continuation-router.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/continuation-router.ts)、[`task-finalizer.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/task-finalizer.ts)。这证明工作流门槛被满足，不证明输出在现实世界中一定正确。

## 5. 不同 provider 怎样被隔离？

**回答：** `RuntimeAdapter` 抽象统一健康检查、能力声明、执行和取消；registry 与 router 按角色、可用性和策略选择 adapter。网页 provider 使用独立 Electron 持久 session partition，Codex CLI 使用单独进程调用，API adapter 管理 HTTP 请求与 provider usage 映射。

证据见 [`runtime.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/runtimes/runtime.ts)、[`provider-views.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/provider-views.ts)、[`codex-cli-runtime.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/runtimes/codex/codex-cli-runtime.ts)。统一 adapter 不意味着取消能力、远端副作用或错误语义完全相同。

## 6. Worker / runtime 异常终止时会发生什么？

**回答：** Scheduler 将 timeout 转为 retryable failure 并向 adapter 发 abort；异常会转成 UNKNOWN。若错误可重试且任务声明 replay-safe，可在有界次数内重试或切换后备 runtime；否则停止并把 failure 写回任务恢复状态。认证、人工动作需求和永久失败不会无条件自动重放。

证据见 [`scheduler.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/scheduler.ts)、[`dispatch-ipc.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/bootstrap/dispatch-ipc.ts)。网页 adapter 不支持真正取消外部网页已接受的动作；timeout 只能表示本地等待终止，不能说明远端没有执行。

## 7. 怎样处理重复请求和中断请求？

**回答：** 单个 task 内的执行调度有 in-flight 去重点；WorkBook dispatch 用稳定 task/checkpoint 与阶段记录区分预检、发送、采集和提交。可安全重放的调用有界重试；若某些 provider 可能已经收到消息，则标记需 reconciliation，避免“发生了部分发送却自动整组重发”。

证据见 [`main-commander.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/main-commander.ts)、[`workbook-production.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/workbook-production.ts)。这些措施无法对第三方网页建立真正的 exactly-once 语义。

## 8. 应用重启后怎样恢复？

**回答：** 启动时 StateStore 从 data root 读取 snapshot；任务 ledger 按 task id 读取最新 revision checkpoint，恢复 scheduler 可重新排定达到 retryAt 的等待项。Conversation history 和 artifact 清单提供对话及证据回溯。

证据见 [`store.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/store.ts)、[`task-ledger.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/task-ledger.ts)、[`runtime-paths.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/runtime-paths.ts)。本轮没有做应用强制终止/再启动的完整实测，因此代码路径审查不能替代崩溃恢复验收；多个 store 之间也不是单一原子事务。

## 9. 执行证据怎样绑定到任务？

**回答：** task id 关联 provider runs；run 结果带 taskId/jobId，成功产物有 artifact id；evidence bundle 的 manifest 引用 artifact ids；最终响应保存 evidenceBundleId 与 sourceArtifactIds。TaskFinalizer 会再次比较当前 artifact ids，防止在可选合成期间 task 输出已变化却仍提交旧结论。

证据见 [`contracts.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/src/shared/contracts.ts)、[`task-finalizer.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/task-finalizer.ts)、[`evidence-engine.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/evidence-engine.ts)。目前可证明的是引用关系与流程检查，不能单凭本地 id 证明 artifact 内容未被拥有本机权限的人篡改。

## 10. ExecutionGate 是否已经保护全部高影响操作？

**回答：** 不能这样说。Gate 模块能表达批准后授权、授权失败关闭等决策，但当前主进程构造未注入 capability authorizer；本次也未完成 shell、filesystem、git、network 每个执行入口到 gate 的映射。

证据见 [`execution-gate.ts`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts) 和 [`main.ts` 的 gate 组合点](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts)。剩余工作是形成完整副作用调用清单、逐入口接线，并由拒绝路径测试证明绕过不可达。

## 11. 当前测试与构建能支持什么结论？

**回答：** pinned revision 上，已有记录支持类型检查、构建和 native smoke 成功；最新单测复跑是 3,678 项中 3,673 通过、5 失败。5 项都与平台架构验收材料/历史锚定相关，其中两项由 shallow checkout 明确导致；另有 phase 快照未生成和 city provenance 与期望状态不同的问题。

外部 CI 成功记录对应另一个 commit。因而可说“本机编译成功，桌面 smoke 可见，单测未全通过”；不可说“pinned revision CI 通过”或“测试全绿”。精确命令、环境和五项失败分析见[测试与可靠性](testing-and-reliability.md)。

## 12. 哪些可靠性/安全限制仍最重要？

**回答：** 第一，第三方网页 DOM 与登录会变，无法保证长期可用；第二，超时无法证明远端未接受操作，非幂等请求必须人工协调；第三，artifact review 不是事实真伪 oracle；第四，ExecutionGate capability authorizer 尚未注入默认主进程，不能宣称全操作强制授权；第五，本轮缺少 provider 真实会话、崩溃恢复、签名安装包、完整历史 city 验收的运行证据。

这些限制决定了目前的定位是有证据与失败门的本地控制台，而非自治执行代理或安全认证产品。对应细节见[安全与限制](security-and-limitations.md)和[证据登记](evidence.md)。
