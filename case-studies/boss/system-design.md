# Codex Boss 系统设计

本文对应固定源码提交 [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。这是桌面控制平面，不是一个独立大模型，也不包含可保证第三方网页长期稳定的服务端。

## 边界与组件职责

| 区域 | 主要职责 | 不应被误解为 |
|---|---|---|
| Renderer | 显示对话、任务、provider 页面和证据；发出窄化 IPC 请求 | 可直接访问 Node 或决定持久状态的可信控制端 |
| Preload bridge | 只暴露 `BossBridge` 定义的方法并转发固定 IPC channel | 任意 IPC、任意 shell 的通用代理 |
| Electron 主进程 | 生命周期、模块组合、IPC 绑定、状态变更、调度和恢复 | 无需人工介入的远程自治后端 |
| `MainCommander` / dispatch handler | 创建任务上下文，编译初始计划，执行确定性/计划/worker 路由，协调当前 task | 单一不可变流程；普通任务和 WorkBook 有不同入口 |
| Runtime adapter | 将 provider 特有健康、调用和失败转换成 `RuntimeResult` | 对模型输出真实性的担保 |
| Provider view | 在独立 Electron partition 中显示真实外部网页并执行可见交互 | 受控、稳定的第三方 API |
| Store / ledger / history | 保存 task snapshot、事件、运行记录、检查点、会话历史和产物 | 一个单体数据库事务覆盖所有外部副作用 |
| Finalizer | 检查运行、artifact、review、checkpoint 与证据状态，生成最终消息 | 自动判断事实正确性的独立 oracle |

## 一个任务的主路径

1. `boss:dispatch-task` 校验输入、provider id、provider 是否已打开、provider 数量上限和 Chat 输入；GitHub URL 可被解析为绑定到会话的输入对象。附件/WorkBook 入口进入独立 dispatch 分支。
2. 普通路径调用 `MainCommander.createTask`：执行确定性 `compileIntent`，创建 queued task 和 provider runs，保存对话绑定、策略、可选验证契约/复核策略、执行账本与 intake 阶段。
3. 若 Chat 请求需要 Work 能力，会记录升级决策或停在待人工确认状态；否则开始 task。工作执行先尝试 deterministic 路径，再尝试计划路径，最后才调用 provider dispatch。
4. `RoleRouter`、runtime registry 与 budget/resource controller 选择可用 adapter。`Scheduler` 对每个调用施加并行与超时上限；符合 replay-safe 条件时按有限次数重试或切换后备 adapter。AUTH_REQUIRED、USER_ACTION_REQUIRED、不可恢复失败会停止自动尝试。
5. adapter 返回的成功响应进入 raw artifact 和 task/run ledger；它仍是外部不可信输出。review/验证契约检查输出格式、要求满足情况与证据。未通过时停留在等待/失败/修复路径，不能直接当作合格完成。
6. `continuationFor` 只有在当前轮全部 run 已完成且 review 为 PASS、checkpoint 为 COMMITTED 并且无需 reconciliation 时才允许进入完成分支。Finalizer 再确认 artifact 存在且非空、证据包没有未决争议，并对带验证契约的任务要求验证 verdict PASS。
7. 最终响应会引用证据包与 source artifact ids。合成调用失败时，非强制合成策略可保留已接受回答；`CODEX_REQUIRED` 则置为 waiting 并安排恢复。

```mermaid
stateDiagram-v2
  [*] --> queued: 创建任务并持久化
  queued --> running: 调度/开始
  queued --> cancelled: 人工取消
  queued --> failed: 进入执行前失败
  running --> waiting: 需要用户、证据、provider 或恢复
  running --> paused: 人工暂停
  running --> cancelled: 人工取消
  running --> failed: 不可恢复错误
  running --> completed: 已有通过的产物且满足完成门
  waiting --> running: 恢复/重试
  waiting --> paused: 暂停
  waiting --> cancelled: 取消
  waiting --> failed: 明确失败
  waiting --> completed: 门条件满足后完成
  paused --> running: 恢复
  paused --> cancelled: 取消
  failed --> queued: 显式重试/重置
  cancelled --> [*]
  completed --> [*]
```

上图是 `TaskStateMachine` 定义的状态关系，不表示每个业务分支都只经由该类写状态。源码中仍存在 workflow 直接调用 `StateStore.setTaskStatus` 的情况；该 setter 会对 completed 做当前轮 artifact 与 PASS review 的附加校验，但整体状态变迁并非完全由一个 reducer 集中执行。这是后续可收敛的状态一致性边界。

## 两类状态不要混为一谈

- Task 状态描述总体生命周期：queued、running、waiting、paused、cancelled、completed、failed。
- Provider run 状态描述一次模型/网页调用的 phase、outcome、review 与 artifact。
- Dispatch checkpoint 描述多 provider 一轮预填/发送/采集的事务边界以及是否需要人工 reconciliation。
- Conversation/history 状态用于对话组织与证据归档。

窗口关闭不会自动把 task 判为完成。`continuationFor` 还要求当前轮 run 全部 PASS 与 completed，并且 dispatch checkpoint 已 COMMITTED。Finalizer 通过 taskId 找关联 artifact/evidence，并用 artifact id 再次校验当前回答未在合成期间变化。

## 持久化与启动恢复

组合根由 `createPersistenceModule` 建立状态存储、共享 TaskLedger、对话历史、workspace registry、API settings 等服务。`StateStore` 读取 `state.json` 并对变更持久化；TaskLedger 以按任务分目录的版本化 JSON 检查点保存阶段/用量/失败历史，并用 revision 检查陈旧写入。`runtime-paths.ts` 把持久数据、临时缓存、history 和 acceptance artifact 分到明确根路径。API settings 通过 Electron `safeStorage` 回调加解密，renderer 快照只携带是否配置等状态，不应拿到明文密钥。

重启后 Store 从文件恢复并标记启动 session；ledger 可恢复任务进度，恢复调度器对等待重试时间的工作重新排期。自动恢复有边界：外部网页已经发生的发送动作无法由本机回滚，因此 dispatch checkpoint 会要求 reconciliation，且非 replay-safe 请求不会因 timeout/UNKNOWN 自动重放。

## Adapter 契约和外部依赖

`RuntimeAdapter` 用统一的 id/kind/capabilities/healthCheck/execute/cancel 约束 provider；`RuntimeRegistry` 拒绝重复 id，并能检查 adapter compatibility。网页 adapter 通过 provider view 的可见页面完成交互；Codex CLI adapter 探测登录后，以 `spawn` 执行 ephemeral、read-only sandbox 命令；API adapter 将 HTTP/provider 结果统一映射为成功、可重试、永久失败或取消。`UnsupportedRuntime` 用明确不支持结果表达尚无实现的路径。

对第三方站点，身份登录、DOM selector、网页结构、限流和服务可用性不由 Boss 控制。其失败结果会暴露为认证、页面变化、限流、用户动作、超时、不可用等状态，而不是把“无法连接”包装成成功。

## 关键设计限制

1. “完成”能证明工作流的结构前置条件满足，不能证明模型事实正确。
2. capability authorization 接口存在于 `ExecutionGate`，但当前主进程以无选项形式构造 gate；源码注释也明确说迁移仍是渐进的。不能据此宣称全部执行路径都已接入统一 capability enforcement。
3. Renderer 的隔离设置较强，但窄化 API 的安全性仍依赖每个 IPC handler 自己的输入验证、权限检查与副作用控制；不得把类型声明等同运行时验证。
4. 多文件状态与外部网页副作用不处在同一原子事务中，因而必须保留检查点、幂等和人工 reconciliation。
