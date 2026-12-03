# Codex Boss 设计决策记录
# Codex Boss design decision record

每项判断均锚定源码提交 [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。实现仅部分符合设计时会明确标出。
Each decision is anchored to source revision [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080). Partial implementation is called out explicitly.

## 1. 由 Electron 主进程拥有任务状态和调度
## 1. Let the Electron main process own task state and scheduling

- **问题：** renderer 重载、窗口关闭或 UI bug 不应丢失任务状态；provider 页面也不能决定任务完成。
- **Problem:** Renderer reloads, window closure, or UI bugs should not lose task state; a provider page must not decide that a task is complete.
- **约束：** 单机桌面程序需与 Electron session、子进程、本地文件和 API 密钥存储协作。
- **Constraint:** The single-machine desktop application must coordinate Electron sessions, child processes, local files, and API-key storage.
- **备选：** renderer 自持状态；本机独立服务；主进程统一组合持久化与调度。
- **Alternatives:** Keep state in the renderer; run a separate local service; or compose persistence and scheduling in the main process.
- **选择：** 主进程组合 `StateStore`、TaskLedger、MainCommander、Scheduler 与 runtime registry；renderer 通过 bridge 读取快照并发送意图。
- **Decision:** The main process composes `StateStore`, TaskLedger, MainCommander, Scheduler, and the runtime registry; the renderer reads snapshots and sends intents through a bridge.
- **收益/代价：** 可靠状态与特权能力集中，窗口生命周期不会决定 task；主进程及跨模块契约复杂度增加。
- **Benefit/trade-off:** Reliable state and privileged capabilities are centralized so window lifetime does not determine task state; main-process composition and cross-module contracts become more complex.
- **证据/限制：** `main.ts` 建立服务与 IPC 模块；`persistence.ts` 创建共享 TaskLedger/StateStore。两者分别持久化，尚非单库原子事务。
- **Evidence/limit:** `main.ts` creates services and IPC modules; `persistence.ts` creates shared TaskLedger/StateStore instances. They persist separately and are not a single-database atomic transaction.

## 2. 用窄化 preload bridge 替代 renderer Node 访问
## 2. Use a narrow preload bridge instead of renderer Node access

- **问题：** 页面若直接拥有 Node/Electron 能力，XSS 或第三方内容更易升级为文件/进程操作。
- **Problem:** If a page has direct Node/Electron capabilities, XSS or third-party content can more easily escalate to file/process operations.
- **备选：** 启用 nodeIntegration；暴露全部 ipcRenderer；或仅由 preload 暴露产品所需命名方法。
- **Alternatives:** Enable nodeIntegration; expose all of ipcRenderer; or have preload expose only named product methods.
- **选择：** preload 通过 `contextBridge.exposeInMainWorld("boss", bridge)` 暴露方法，每项调用固定 IPC channel；窗口启用 context isolation 和 sandbox，并关闭 nodeIntegration。
- **Decision:** Preload exposes methods through `contextBridge.exposeInMainWorld("boss", bridge)`, with each method using a fixed IPC channel; the window enables context isolation and sandboxing and disables nodeIntegration.
- **收益/代价：** API 面较窄，便于类型检查和按 channel 审查；新增 bridge/handler 仍需逐条做运行时参数与授权验证。
- **Benefit/trade-off:** The API surface is narrower and easier to type-check and review by channel; each new bridge/handler still needs runtime input and authorization checks.
- **证据/限制：** `electron/preload.ts` 与 `bootstrap/runtime.ts` 可复核。类型不能替代 handler 输入校验；本次未证实所有 channel 都检查 sender 来源。
- **Evidence/limit:** See `electron/preload.ts` and `bootstrap/runtime.ts`. Types do not replace handler input validation; this review did not establish that every channel checks sender origin.

## 3. 以统一 adapter 接口隔离运行通道
## 3. Isolate execution channels behind a common adapter interface

- **问题：** 网页、HTTP API、Codex CLI 和本机工具的登录、调用与错误模型各不相同。
- **Problem:** Web pages, HTTP APIs, Codex CLI, and local tools have different authentication, invocation, and error models.
- **备选：** 在任务控制器中堆 provider 分支；给每个通道独立 pipeline；或统一 `RuntimeAdapter`。
- **Alternatives:** Add provider-specific branches to the task controller; create a pipeline per channel; or standardize on `RuntimeAdapter`.
- **选择：** adapter 声明 kind、capabilities、健康查询、执行与取消；registry 按 id 管理，scheduler 选候选并归一化 RuntimeResult。
- **Decision:** Adapters declare kind, capabilities, health checks, execution, and cancellation; the registry manages them by ID, while the scheduler selects candidates and normalizes `RuntimeResult`.
- **收益/代价：** 上层可以按能力、预算和错误类型路由；统一调用形状不会消除网页副作用、取消语义和 API 计量差异。
- **Benefit/trade-off:** Higher layers can route by capability, budget, and error type; a common call shape does not erase differences in web side effects, cancellation semantics, or API metering.
- **证据/限制：** 可查 `electron/runtimes/runtime.ts`、`runtime-registry.ts`、各 adapter 与 `scheduler.ts`。第三方变化仍影响兼容性与页面稳定性。
- **Evidence/limit:** See `electron/runtimes/runtime.ts`, `runtime-registry.ts`, adapters, and `scheduler.ts`. Third-party changes still affect compatibility and page stability.

## 4. 每个网页 provider 使用独立持久会话分区
## 4. Give each web provider a separate persistent session partition

- **问题：** 多个网页登录态共享 Cookie/存储可能互相污染。
- **Problem:** Shared cookies/storage across multiple web logins may contaminate sessions.
- **备选：** 共用 default session；每次启动临时会话；或按 provider id 持久化 partition。
- **Alternatives:** Share the default session; use temporary sessions per launch; or persist partitions by provider ID.
- **选择：** `AccountSessionManager.partitionFor` 生成 `persist:codex-boss-<providerId>`；Provider view 使用该 partition，并启用 sandbox 与 context isolation。
- **Decision:** `AccountSessionManager.partitionFor` generates `persist:codex-boss-<providerId>`; the provider view uses that partition with sandboxing and context isolation enabled.
- **收益/代价：** 会话可分别管理并在应用关闭后恢复；持久浏览器数据含敏感登录状态，需保护本地访问、备份与删除。
- **Benefit/trade-off:** Sessions can be managed separately and restored after app closure; persistent browser data contains sensitive login state and requires careful access, backup, and deletion controls.
- **证据/限制：** 见 `account-sessions.ts`、`provider-views.ts`。尚未完整审计所有第三方新窗口、下载和导航场景。
- **Evidence/limit:** See `account-sessions.ts` and `provider-views.ts`. All third-party window, download, and navigation scenarios have not been fully audited.

## 5. 将执行完成与证据/验证通过分开
## 5. Separate execution completion from evidence/verification acceptance

- **问题：** provider 返回文本或 run phase 完成，不等于输出满足用户要求。
- **Problem:** A provider response or completed run phase does not mean the output meets the user’s requirements.
- **备选：** 任意回答即完成；按 review policy 检查 artifact/checkpoint/evidence；或所有任务强制另一模型验证。
- **Alternatives:** Mark any response complete; enforce artifact/checkpoint/evidence gates under review policy; or require another model to verify every task.
- **选择：** Run 保存 review verdict；`continuationFor` 要求当前轮全 PASS、phase completed、checkpoint COMMITTED 且无需 reconciliation；Finalizer 检查 artifact、证据争议和显式验证契约。
- **Decision:** Runs store review verdicts; `continuationFor` requires all current-round runs to PASS and complete, the checkpoint to be COMMITTED, and no reconciliation; the finalizer checks artifacts, evidence disputes, and explicit verification contracts.
- **收益/代价：** 结构性漏项会阻止完成且证据可回溯；review 仍可能判断错误，普通任务没有外部真实性 oracle。
- **Benefit/trade-off:** Structural omissions block completion and evidence stays traceable; review can still be wrong, and ordinary tasks have no external truth oracle.
- **证据/限制：** 见 `continuation-router.ts`、`task-finalizer.ts`、`store.ts#setTaskStatus`。门槛证明流程前置条件，不证明事实正确。
- **Evidence/limit:** See `continuation-router.ts`, `task-finalizer.ts`, and `store.ts#setTaskStatus`. The gate proves workflow preconditions, not factual correctness.

## 6. 超时重试需要 replay-safe 条件和 reconciliation
## 6. Require replay-safe conditions and reconciliation for timeout retries

- **问题：** 超时不代表外部动作未发生，重发可能重复副作用。
- **Problem:** A timeout does not prove the external action did not happen; resending may duplicate side effects.
- **选择：** Scheduler 限制重试次数和并发。TIMEOUT/UNKNOWN 的非 replay-safe 请求停止重试；多网页 provider dispatch 用 checkpoint 记录部分发送与 reconciliation 需求。
- **Decision:** Scheduler bounds retries and concurrency. Non-replay-safe TIMEOUT/UNKNOWN requests stop retrying; multi-provider web dispatch uses checkpoints to record partial sends and reconciliation requirements.
- **收益/代价：** 降低重复副作用；模糊失败可能需要人工检查，自动恢复变慢。
- **Benefit/trade-off:** Reduces duplicate side effects; ambiguous failures may need human inspection, slowing automatic recovery.
- **证据/限制：** 见 `scheduler.ts`、`workbook-production.ts` 与相关测试。网页状态不可由本机事务回滚。
- **Evidence/limit:** See `scheduler.ts`, `workbook-production.ts`, and related tests. Local transactions cannot roll back web-page state.

## 7. 工具输出与执行权限分层
## 7. Separate tool output from execution authorization

- **问题：** 模型/网页 artifact 可能含恶意或错误指令，不能因任务成功就自动作为 shell/文件操作执行。
- **Problem:** Model/web artifacts may contain malicious or incorrect instructions and must not be automatically executed as shell/file operations just because a task succeeded.
- **选择：** `ExecutionGate` 表达 PROPOSED/VALIDATED/APPROVAL_REQUIRED/APPROVED/EXECUTING 等状态；artifact 来源提案需额外批准，若注入 authorizer，则授权失败关闭。
- **Decision:** `ExecutionGate` models PROPOSED/VALIDATED/APPROVAL_REQUIRED/APPROVED/EXECUTING and terminal states; artifact-derived proposals require additional approval, and an injected authorizer fails closed.
- **重要限制：** 默认主流程构造 `new ExecutionGate()`，MainCommander 当前暴露 propose 方法，但构造时未注入 authorizer。不能声称 capability check 已覆盖所有执行操作。
- **Important limit:** The default main flow constructs `new ExecutionGate()`. MainCommander currently exposes a propose method, but no authorizer is injected during construction. Capability checks cannot be claimed to cover every execution operation.
- **证据/后续：** 见 `execution-gate.ts`、`main.ts` gate 构造点与 capability inventory。应逐入口盘点 shell/filesystem/git/network 操作并接线，再以拒绝测试证明无绕过。
- **Evidence/follow-up:** See `execution-gate.ts`, the gate construction point in `main.ts`, and the capability inventory. Enumerate and wire every shell/filesystem/git/network entry point, then use rejection tests to demonstrate there is no bypass.

## 决策者与归属
## Decision-makers and attribution

这些记录描述代码体现的设计与审查推断，不声称所有决策均由 AI 自主作出。项目负责人说明系统结构、UI、功能和交互由人工决定；当前明确的 AI agent 授权范围为按已选方向编码、自动化测试和可行方案枚举。较早分工材料中的自验收/匿名换位验收超出此范围，缺少 session/审批记录，作为历史归类差异待核。
These records describe design reflected in code and review inferences; they do not claim that AI independently made every decision. The project owner says humans decide system structure, UI, features, and interaction; the explicit current AI-agent authorization is coding to the selected direction, automated testing, and feasible-option enumeration. Earlier responsibility notes list self/anonymous role-swapped acceptance beyond this scope; session/approval records are unavailable, so this remains an unresolved historical classification discrepancy.
