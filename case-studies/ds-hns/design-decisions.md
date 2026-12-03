# 设计决策记录
# Design Decision Records

本页根据固定版本的项目架构说明整理；“替代方案”用于解释工程取舍，不代表代码中存在可切换实现。
This page synthesizes the pinned revision's architecture notes. Alternatives explain the trade-offs and do not imply that interchangeable implementations exist in the code.

## DDR-1：桌面客户端与 Runtime Host 分进程
## DDR-1: Separate desktop client and Runtime Host processes

- **问题：** 官方 UI/桌面窗口生命周期与 Harness、workers、健康和恢复治理之间存在不同的运行职责。
- **Problem:** The official UI/desktop-window lifecycle and Harness, workers, health, and recovery governance have different runtime responsibilities.
- **备选：** 所有逻辑留在 Electron 主进程；或由纯 Node Runtime Host 承担后台管理，客户端经实例专属连接访问。
- **Alternatives:** Keep all logic in the Electron main process, or use a plain Node Runtime Host for background management with an instance-scoped client connection.
- **选择与理由：** 项目采用独立 Node Runtime Host；记录目标是让后台 Runtime 不依赖桌面 UI 生命周期。
- **Choice and rationale:** The project uses a detached Node Runtime Host, aiming to keep background runtime independent of the desktop UI lifecycle.
- **代价/后果：** 需要启动协调、实例发现、跨进程错误与恢复管理。准确 IPC 机制、握手认证与重连策略未由现有证据确定。
- **Cost/consequence:** Requires startup coordination, instance discovery, and cross-process error/recovery management. The exact IPC mechanism, handshake authentication, and reconnect strategy are not established by available evidence.

## DDR-2：官方 Harness renderer 不加自定义 preload 或 DOM 注入
## DDR-2: No custom preload or DOM injection into the official Harness renderer

- **问题：** 桌面扩展需增加能力，同时保留官方页面边界。
- **Problem:** Desktop extensions need to add capabilities while preserving the official page boundary.
- **备选：** 在 renderer 注入桥接/DOM 操作；或保持官方 UI 原样，在加载完成后挂载可选扩展。
- **Alternatives:** Inject a bridge/DOM manipulation into the renderer, or leave the official UI unchanged and mount optional extensions after load.
- **选择与理由：** 架构说明选择无自定义 preload、DOM 注入或导航 bridge，并在页面加载后挂载扩展。
- **Choice and rationale:** Architecture notes specify no custom preload, DOM injection, or navigation bridge, with extensions mounting after page load.
- **代价/后果：** 依赖页面生命周期与挂载时机；这不能单独证明扩展有安全沙箱，也未证明上游页面更新时兼容。
- **Cost/consequence:** Depends on page lifecycle and mount timing; this alone does not prove extensions are sandboxed or compatible with upstream page updates.

## DDR-3：Scheduler 请求，Supervisor 独占重启执行
## DDR-3: Scheduler requests; Supervisor exclusively executes restarts

- **问题：** 健康观察应与具破坏性的 Runtime 重启权分离。
- **Problem:** Health observation should be separated from authority to perform disruptive Runtime restarts.
- **备选：** 每个健康插件直接重启；或由 Health Scheduler 提请求，Restart Supervisor 统一验证并执行。
- **Alternatives:** Let every health plugin restart directly, or have Health Scheduler request and Restart Supervisor centrally validate and execute.
- **选择与理由：** 项目架构明确 Supervisor 是唯一重启执行者，负责安全边界、就绪和 checkpoint 连续性。
- **Choice and rationale:** Project architecture names Supervisor as the sole restart executor, coordinating safe boundaries, readiness, and checkpoint continuity.
- **代价/后果：** 形成单一授权入口，但 Supervisor 自身可用性成为关键路径；队列、去重、超时与恢复失败策略没有被本案例完整说明。
- **Cost/consequence:** Creates one authorization path but makes Supervisor availability critical; queueing, deduplication, timeout, and recovery-failure policies are not fully specified in this case.

## DDR-4：可选扩展可禁用
## DDR-4: Make optional extensions disableable

- **问题：** 将官方 Harness 启动与附加扩展问题分开排查。
- **Problem:** Separate official Harness startup from issues in additional extensions.
- **备选：** 扩展始终强制启动；或通过启动配置禁用 Mega。
- **Alternatives:** Always force extensions to start, or allow Mega to be disabled through launch configuration.
- **选择与理由：** 验证记录实际以 `DSH_DISABLE_MEGA=1` 启动，提供不加载 Mega 的桌面运行路径。
- **Choice and rationale:** Verification records show the app launched with `DSH_DISABLE_MEGA=1`, providing a desktop path without Mega.
- **代价/后果：** 可减少可选扩展对启动排查的干扰，但不代表所有内建插件均禁用，也没有单独量化隔离收益。
- **Cost/consequence:** Can reduce optional-extension interference during startup diagnosis, but does not imply all built-in plugins are disabled or quantify isolation benefits.

## 决策证据边界
## Decision evidence boundary

以上选择有固定版本架构与本机启动记录支持；没有完整历史决策日志、替代实现基准、性能实验或重启故障注入结果。架构合理性说明不等同于经实验验证的优越性。
These choices are supported by pinned-revision architecture notes and local startup records. No complete historical decision log, alternative-implementation benchmark, performance experiment, or restart fault-injection result is available. Architectural rationale is not equivalent to experimentally established superiority.
