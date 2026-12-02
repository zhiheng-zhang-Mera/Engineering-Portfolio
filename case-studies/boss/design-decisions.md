# Codex Boss 设计决策记录

每项判断都锚定源代码提交 [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。当实现只部分符合设计时，记录会显式标出。

## 1. 让 Electron 主进程拥有任务状态和调度

- **问题：** renderer 重载、窗口关闭或 UI bug 不应直接丢失任务状态；provider 页也不能决定 task 完成。
- **约束：** 应用是单机桌面程序，需要与 Electron session、子进程、本地文件、API 密钥存储协作。
- **备选：** renderer 自持状态；本机独立服务；主进程统一组合持久化与调度。
- **选择：** 主进程组合 `StateStore`、TaskLedger、MainCommander、Scheduler 与 runtime registry；renderer 通过 bridge 读取快照并发送意图。
- **收益/代价：** 可靠状态和特权能力集中，窗口生命周期不会决定 task；主进程规模和模块组合复杂，跨模块状态演进需要更严格契约。
- **证据/限制：** `main.ts` 建立服务与 IPC modules；`persistence.ts` 一次创建共享 TaskLedger/StateStore。`StateStore` 与 ledger 分别持久化，尚非单库原子事务。

## 2. 用类型化、窄化 preload bridge 替代 renderer Node 访问

- **问题：** 页面组件若直接拥有 Node/Electron 能力，XSS 或第三方内容更容易升级成任意文件/进程操作。
- **备选：** renderer 开启 nodeIntegration；裸露全部 ipcRenderer；preload 只暴露产品所需命名方法。
- **选择：** preload 使用 `contextBridge.exposeInMainWorld("boss", bridge)`，每项方法调用固定 IPC channel；窗口配置 `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`。
- **收益/代价：** 可见 API 面较窄、便于类型检查和按 channel 审查；方法数量不少，新增 bridge 与 main handler 仍需逐条验证运行时参数和授权。
- **证据/限制：** `electron/preload.ts` 与 `bootstrap/runtime.ts` 可复核。类型在编译时生效，不能替代 handler 的输入验证；当前审查没有证明每个 channel 都做 sender 来源检查。

## 3. 以统一 adapter 接口隔离运行通道

- **问题：** 网页、HTTP API、Codex CLI 和本机工具的登录、调用和错误模型不同。
- **备选：** 在任务控制器里写 provider-specific 分支；给每个通道独立 task pipeline；统一 `RuntimeAdapter`。
- **选择：** adapter 声明 kind、capabilities、健康查询、执行与取消；registry 按 id 管理，scheduler 选候选并归一化 RuntimeResult。
- **收益/代价：** 上层可以按能力路由、预算和错误类型处理；统一接口只统一调用形状，不抹平网页副作用、取消语义与 API 计量差别。
- **证据/限制：** `electron/runtimes/runtime.ts`、`runtime-registry.ts`、各 adapter 与 `scheduler.ts`。Provider compatibility/version 探测和真实页面兼容性仍受第三方变化影响。

## 4. 每个网页 provider 使用独立持久会话分区

- **问题：** 多个网页登录态若共享 Cookie/存储，账户与会话可能互相污染。
- **备选：** 全部使用 default session；每次启动临时会话；按 provider id 持久化 partition。
- **选择：** `AccountSessionManager.partitionFor` 产生 `persist:codex-boss-<providerId>`；`WebContentsView` 使用该 partition，并关闭 nodeIntegration、启用 sandbox/context isolation。
- **收益/代价：** 会话更易分别管理，关闭应用后可恢复；持久浏览器配置本身包含敏感登录状态，需严控本机目录访问、备份与删除。
- **证据/限制：** `account-sessions.ts`、`provider-views.ts`。尚未对第三方所有新窗口、下载和导航情形做完整安全审计。

## 5. 把“完成”拆成执行完成与证据/验证通过

- **问题：** provider 返回文本或 run phase 完成并不等于输出满足用户要求。
- **备选：** 收到任意回答即 completed；按 review policy 检查并要求 artifact/checkpoint/evidence 满足门；强制另一模型做所有任务的验证。
- **选择：** Run 保存 review verdict；`continuationFor` 要求当前轮全 PASS、phase completed、checkpoint COMMITTED 且无需 reconciliation；TaskFinalizer 检查 artifact 非空、证据争议与显式验证契约。
- **收益/代价：** 结构性漏项会停车，且证据可回溯；review 本身仍可能判断错，普通任务没有外部真实性 oracle。
- **证据/限制：** `continuation-router.ts`、`task-finalizer.ts`、`store.ts#setTaskStatus`。该门保证状态前置条件，不构成事实正确性的数学证明。

## 6. 对超时重试加入 replay-safe 条件和 reconciliation

- **问题：** 超时不代表外部动作未发生，重复发送可能造成重复任务或副作用。
- **备选：** 所有超时都重试；只做一次然后放弃；识别可安全重放请求，并对不确定的外部效果进入人工 reconciliation。
- **选择：** Scheduler 对重试次数与并发数设上限；TIMEOUT/UNKNOWN 的非 replay-safe 请求停止重试。网页多 provider dispatch 用 checkpoint 标记部分发送/需要 reconciliation，不能假装已回滚远端页面。
- **收益/代价：** 降低重复副作用；模糊失败可能需要人工检查，自动恢复速度下降。
- **证据/限制：** `scheduler.ts`、`workbook-production.ts`、dispatch checkpoint 结构及相关测试。网页状态不可由本机事务回滚。

## 7. 将工具输出与执行权限分层

- **问题：** 模型/网页 artifact 可能包含恶意或错误指令，不能因为“任务成功”就自动作为 shell 或文件操作执行。
- **备选：** 将工具输出直接执行；要求确认；提案校验、批准后再执行，并可在执行前调用 capability authorizer。
- **选择：** `ExecutionGate` 区分 PROPOSED/VALIDATED/APPROVAL_REQUIRED/APPROVED/EXECUTING/终态，artifact 来源提案须额外批准；若注入 authorizer 则授权检查抛错视为拒绝。
- **收益/代价：** gate API 表达了 fail-closed 流程；**但默认主流程构造为 `new ExecutionGate()` 且 MainCommander 当前暴露 requestExecution propose 方法，未在构造时注入 authorizer。**不能把尚未完整映射的 capability check 宣称为全局强制执行。
- **证据/限制：** `execution-gate.ts`、`main.ts` gate 构造点与 capability boundary inventory。需逐个盘点实际 shell/filesystem/git/network 调用入口，完成接线后再提升安全声明。

## 决策者与归属

上述记录说明代码呈现出的设计和审查推断，不声称每项决策都由 AI 自主作出。根据项目负责人对工作分配的说明，系统结构、UI、功能与交互决定由人工负责；agent 进行人工选定后的编码与自动化测试、列出可行方案并做自验收/匿名换位验收，最终选择由人工完成。
