# Codex Boss 系统设计
# Codex Boss system design

本文对应固定源码提交 [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。这是桌面控制平面，不是独立大模型，也不包含可保证第三方网页长期稳定的服务端。
This document describes pinned source revision [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080). The project is a desktop control plane, not a standalone large model or a server that can guarantee long-term stability of third-party websites.

## 边界与组件职责
## Boundaries and component responsibilities

| 区域<br>Area | 主要职责<br>Main responsibility | 不应被误解为<br>Should not be mistaken for |
|---|---|---|
| Renderer | 显示对话、任务、provider 页面和证据；发出窄化 IPC 请求 | 可直接访问 Node 或决定持久状态的可信控制端 |
| Renderer | Displays conversations, tasks, provider pages, and evidence; sends narrow IPC requests. | A trusted control plane that directly accesses Node or decides durable state. |
| Preload bridge | 只暴露 `BossBridge` 定义的方法并转发固定 IPC channel | 任意 IPC 或任意 shell 的通用代理 |
| Preload bridge | Exposes only `BossBridge` methods and forwards fixed IPC channels. | A general proxy for arbitrary IPC or shell access. |
| Electron 主进程 | 生命周期、模块组合、IPC 绑定、状态变更、调度和恢复 | 无需人工介入的远程自治后端 |
| Electron main process | Lifecycle, module composition, IPC binding, state changes, scheduling, and recovery. | A remote autonomous backend requiring no human intervention. |
| `MainCommander` / dispatch handler | 创建任务上下文、编译初始计划、执行路由并协调当前 task | 单一不可变流程；普通任务和 WorkBook 有不同入口 |
| `MainCommander` / dispatch handler | Creates task context, compiles the initial plan, routes execution, and coordinates the current task. | One immutable path; regular tasks and WorkBook have different entry points. |
| Runtime adapter | 将 provider 特有健康、调用和失败转换为 `RuntimeResult` | 对模型输出真实性的担保 |
| Runtime adapter | Normalizes provider-specific health, calls, and failures into `RuntimeResult`. | A guarantee of model-output truthfulness. |
| Provider view | 在独立 Electron partition 中显示真实外部网页并执行可见交互 | 受控、稳定的第三方 API |
| Provider view | Displays real external websites in isolated Electron partitions and performs visible interactions. | A controlled, stable third-party API. |
| Store / ledger / history | 保存 task snapshot、事件、运行记录、checkpoint、会话历史和产物 | 覆盖所有外部副作用的单体数据库事务 |
| Store / ledger / history | Stores task snapshots, events, run records, checkpoints, session history, and artifacts. | A single database transaction covering all external side effects. |
| Finalizer | 检查运行、artifact、review、checkpoint 与证据，生成最终消息 | 自动判断事实正确性的独立 oracle |
| Finalizer | Checks runs, artifacts, reviews, checkpoints, and evidence before generating the final message. | An independent oracle of factual correctness. |

## 一个任务的主路径
## Main path of a task

1. `boss:dispatch-task` 校验输入、provider id、provider 是否打开、provider 数量上限和 Chat 输入。GitHub URL 可解析为绑定会话的输入对象；附件/WorkBook 走独立 dispatch 分支。
1. `boss:dispatch-task` validates input, provider ID/open state, provider-count limit, and chat input. A GitHub URL can become a session-bound input object; attachments/WorkBook use a separate dispatch branch.
2. 普通路径调用 `MainCommander.createTask`：确定性 `compileIntent` 创建 queued task 与 provider runs，并保存对话绑定、策略、可选验证/复核策略、执行账本和 intake 阶段。
2. The regular path calls `MainCommander.createTask`: deterministic `compileIntent` creates a queued task and provider runs and stores conversation binding, policy, optional verification/review policy, execution ledger, and intake phase.
3. 若 Chat 需要 Work 能力，记录升级决策或等待人工确认；否则执行 task。顺序为 deterministic 路径、计划路径，最后 provider dispatch。
3. If Chat requires Work capability, the system records an escalation decision or waits for human approval; otherwise it starts the task. Execution tries deterministic, then planned, then provider-dispatch paths.
4. `RoleRouter`、runtime registry 与 budget/resource controller 选择 adapter。`Scheduler` 限制并行和超时；满足 replay-safe 时才有限重试或切换后备。认证、人工动作需求和永久失败停止自动尝试。
4. `RoleRouter`, runtime registry, and budget/resource controller select an adapter. `Scheduler` bounds concurrency and timeouts; bounded retries or fallback are allowed only when replay-safe. Authentication, required human action, and permanent failures stop automatic attempts.
5. adapter 成功响应进入 raw artifact 与 task/run ledger，但仍属不可信输出。review/验证契约检查格式、要求和证据；失败后进入等待/失败/修复路径，不直接作为合格完成。
5. A successful adapter response enters raw artifacts and the task/run ledger but remains untrusted. Review/verification contracts check format, requirements, and evidence; failures enter waiting/failure/rework paths rather than being accepted as completion.
6. `continuationFor` 仅在当前轮所有 run 完成且 review PASS、checkpoint COMMITTED 且无需 reconciliation 时允许完成。Finalizer 再检查 artifact 非空、证据无未决争议，以及显式验证契约通过。
6. `continuationFor` allows completion only when all current-round runs are complete and review PASS, the checkpoint is COMMITTED, and no reconciliation is needed. The finalizer then checks for non-empty artifacts, unresolved evidence disputes, and passing explicit verification contracts.
7. 最终响应引用证据包和 source artifact ids。合成调用失败时，非强制合成策略可保留已接受回答；`CODEX_REQUIRED` 则置为 waiting 并安排恢复。
7. The final response references an evidence bundle and source artifact IDs. If synthesis fails, a non-required synthesis policy may retain an accepted response; `CODEX_REQUIRED` instead enters waiting and schedules recovery.

```mermaid
stateDiagram-v2
  [*] --> queued: 创建任务并持久化 / create and persist task
  queued --> running: 调度/开始 / schedule/start
  queued --> cancelled: 人工取消 / human cancel
  queued --> failed: 执行前失败 / fail before execution
  running --> waiting: 等待用户、证据、provider 或恢复 / await user, evidence, provider, or recovery
  running --> paused: 人工暂停 / human pause
  running --> cancelled: 人工取消 / human cancel
  running --> failed: 不可恢复错误 / unrecoverable error
  running --> completed: 产物通过完成门 / artifact passes completion gate
  waiting --> running: 恢复/重试 / resume/retry
  waiting --> paused: 暂停 / pause
  waiting --> cancelled: 取消 / cancel
  waiting --> failed: 明确失败 / explicit failure
  waiting --> completed: 门条件满足 / gate conditions met
  paused --> running: 恢复 / resume
  paused --> cancelled: 取消 / cancel
  failed --> queued: 显式重试/重置 / explicit retry/reset
  cancelled --> [*]
  completed --> [*]
```

上图是 `TaskStateMachine` 定义的状态关系，不表示所有业务分支都只经由该类写状态。源码中仍有 workflow 直接调用 `StateStore.setTaskStatus`；该 setter 对 completed 会附加当前轮 artifact 与 PASS review 校验，但状态变迁并未完全集中于单一 reducer。这是后续可收敛的一致性边界。
The diagram shows relationships defined by `TaskStateMachine`; it does not mean every business branch writes state only through that class. Some workflows still call `StateStore.setTaskStatus` directly. That setter adds current-round artifact and PASS-review checks for `completed`, but transitions are not fully centralized in one reducer. This is a consistency boundary that could be consolidated.

## 两类状态不要混为一谈
## Do not conflate these state types

- Task 状态表示总体生命周期：queued、running、waiting、paused、cancelled、completed、failed。
- Task state represents the overall lifecycle: queued, running, waiting, paused, cancelled, completed, or failed.
- Provider run 状态记录一次模型/网页调用的 phase、outcome、review 与 artifact。
- Provider-run state records the phase, outcome, review, and artifact for one model/web call.
- Dispatch checkpoint 记录多 provider 一轮预填/发送/采集边界及是否需人工 reconciliation。
- Dispatch checkpoints record the prefill/send/collection boundary for a multi-provider round and whether human reconciliation is required.
- Conversation/history 状态用于对话组织与证据归档。
- Conversation/history state organizes conversations and archives evidence.

关闭窗口不会自动判定 task 完成。`continuationFor` 要求本轮 run 全部 PASS 且 completed、dispatch checkpoint 已 COMMITTED。Finalizer 通过 taskId 查关联 artifact/evidence，并再次比较 artifact id，防止合成期间输出变化却提交旧结论。
Closing the window does not automatically complete a task. `continuationFor` requires all current-round runs to PASS and complete and the dispatch checkpoint to be COMMITTED. The finalizer finds linked artifacts/evidence by task ID and compares artifact IDs again to avoid submitting a stale conclusion if output changes during synthesis.

## 持久化与启动恢复
## Persistence and startup recovery

`createPersistenceModule` 组合状态存储、共享 TaskLedger、对话历史、workspace registry 与 API settings。`StateStore` 读取 `state.json` 并持久化变更；TaskLedger 以按任务分目录的版本化 JSON checkpoint 保存阶段/用量/失败历史，并以 revision 检查 stale write。`runtime-paths.ts` 将持久数据、临时缓存、history 和 acceptance artifacts 分配到明确根目录。API settings 通过 Electron `safeStorage` 回调加解密；renderer snapshot 仅传递是否已配置等状态，不应接触明文密钥。
`createPersistenceModule` composes state storage, shared TaskLedger, conversation history, workspace registry, and API settings. `StateStore` reads `state.json` and persists changes; TaskLedger stores versioned per-task JSON checkpoints for phases, usage, and failure history, using revisions to detect stale writes. `runtime-paths.ts` assigns durable data, temporary caches, history, and acceptance artifacts to explicit roots. API settings use Electron `safeStorage` callbacks for encryption/decryption; renderer snapshots carry only configuration status and must not expose plaintext keys.

重启时 Store 恢复文件并标记启动 session；ledger 可恢复任务进度，恢复调度器重新安排达到 `retryAt` 的等待任务。外部网页已发生的发送无法由本机回滚，因此 dispatch checkpoint 可能要求 reconciliation，非 replay-safe 请求也不会因 timeout/UNKNOWN 自动重放。
On restart, Store restores files and marks a startup session; the ledger can restore task progress, and the recovery scheduler reschedules waiting work at `retryAt`. A send already performed on an external website cannot be rolled back locally, so dispatch checkpoints may require reconciliation and non-replay-safe requests are not automatically replayed after timeout/UNKNOWN.

## Adapter 契约与外部依赖
## Adapter contract and external dependencies

`RuntimeAdapter` 以统一 id/kind/capabilities/healthCheck/execute/cancel 约束 provider；`RuntimeRegistry` 拒绝重复 id 并可检查兼容性。网页 adapter 通过 provider view 的可见页面交互；Codex CLI adapter 探测登录并用 `spawn` 执行 ephemeral、read-only sandbox 命令；API adapter 将 HTTP/provider 结果映射为成功、可重试、永久失败或取消。`UnsupportedRuntime` 明确表达尚未实现的路径。
`RuntimeAdapter` standardizes provider ID/kind/capabilities/healthCheck/execute/cancel; `RuntimeRegistry` rejects duplicate IDs and can check compatibility. Web adapters interact through visible provider views; the Codex CLI adapter checks login and uses `spawn` for ephemeral, read-only sandbox commands; API adapters map HTTP/provider results to success, retryable, permanent failure, or cancellation. `UnsupportedRuntime` explicitly represents unimplemented paths.

第三方站点的登录、DOM selector、页面结构、限流与可用性不由 Boss 控制。失败会体现为认证、页面变更、限流、需要用户动作、超时或不可用，而不会把“无法连接”包装成成功。
Boss does not control third-party login, DOM selectors, page structure, rate limits, or availability. Failures surface as authentication, page changes, rate limiting, required user action, timeout, or unavailability rather than wrapping “cannot connect” as success.

## 关键设计限制
## Key design limitations

1. “完成”只能证明工作流结构前置条件满足，不能证明模型事实正确。
1. “Complete” proves only that workflow preconditions were met; it does not establish that model-generated facts are correct.
2. `ExecutionGate` 有 capability authorization 接口，但主进程当前构造 gate 时未注入 authorizer，且迁移仍是渐进的；不能声称所有执行路径均由其强制保护。
2. `ExecutionGate` has a capability-authorization interface, but the main process currently constructs it without an authorizer and migration remains gradual; it cannot be claimed to enforce controls on every execution path.
3. Renderer 隔离较强，但窄化 API 仍依赖每个 IPC handler 做输入验证、权限检查与副作用控制；类型声明不等于运行时验证。
3. Renderer isolation is strong, but the narrow API still depends on each IPC handler for input validation, authorization, and side-effect control; type declarations are not runtime validation.
4. 多文件状态与外部网页副作用不处于同一原子事务中，因此需要 checkpoint、幂等和人工 reconciliation。
4. Multi-file state and external web side effects are not part of one atomic transaction, so checkpoints, idempotency, and human reconciliation are required.
