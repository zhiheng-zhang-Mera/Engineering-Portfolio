# 系统设计
# System design

## 目标与约束
## Goals and constraints

研究编排可能跨本地推理、外部服务和多个设备。设计目标是让本机保存唯一可恢复的工作状态，阻止策略之外的数据外发，并保留任务与外部尝试之间的审计关联。外部模型质量不作为权限控制依据。
Research orchestration may span local inference, external services, and multiple devices. The design aims to keep one recoverable local source of work state, prevent data from leaving policy boundaries, and preserve audit links between tasks and external attempts. External-model quality is not used as an authorization basis.

## 组件责任
## Component responsibilities

- **Host / Composition：** `Celestial.CRI.Host` 是本机 API、客户端同步和组合根；默认绑定回环地址，LAN 需显式 `--lan`。
- **Host / Composition:** `Celestial.CRI.Host` provides the local API, client synchronization, and composition root; it binds to loopback by default, and LAN access requires explicit `--lan`.
- **Intel / Orchestrator：** 研究步骤与结果编排；原始问题、本地拆解和重构走本地模型路径。
- **Intel / Orchestrator:** Orchestrates research steps and results; the original question, local decomposition, and reconstruction use the local-model path.
- **Policy：** 数据等级、脱敏、残留检测、用户偏好及供应商能力/预算/健康筛选。拒绝逻辑是确定性的。
- **Policy:** Handles data classes, sanitization, residual detection, user preferences, and provider capability/budget/health filtering. Rejection logic is deterministic.
- **Platform / Worker：** 供应商 API 或网页执行放在独立 worker 会话，留下每次尝试及外部审计。
- **Platform / Worker:** Provider API or web execution runs in a separate worker session, leaving attempt-level records and external audits.
- **Workspace：** 会话、消息、运行、事件、设备游标、幂等记录和产物元数据由本机权威存储维护。
- **Workspace:** The local authoritative store maintains conversations, messages, runs, events, device cursors, idempotency records, and artifact metadata.
- **Contracts：** 对 Host、客户端和功能模块之间的协议类型进行约束。
- **Contracts:** Defines protocol types shared by the Host, clients, and feature modules.

## 状态与恢复
## State and recovery

工作区 JSON 经临时文件写入再原子替换。产物引用需通过路径包含、内容长度和 SHA-256 校验。同步采用持久事件序号和客户端游标；幂等键防止重放请求重复创建工作。`ResearchRun` 表示研究级生命周期，不取代底层 `TaskId`、`AttemptId` 和执行回执。
Workspace JSON is written to a temporary file and then atomically replaced. Artifact references are checked for path containment, content length, and SHA-256. Synchronization uses persistent event sequences and client cursors; idempotency keys prevent replayed requests from creating duplicate work. `ResearchRun` represents the research-level lifecycle and does not replace lower-level `TaskId`, `AttemptId`, or execution receipts.

## 隐私执行顺序
## Privacy enforcement order

先推导有效数据类别（未知默认为 D2），再应用本地专用/仅 D0 等用户收窄偏好，检测并脱敏字段，随后检查残留命中。资格过滤结合供应商排除项、能力、预算、数据策略和健康状态。决策器看见的只是合格集合；无法通过确定性策略的候选不可能被选择器重新放行。
First derive the effective data class (unknown defaults to D2), then apply narrowing preferences such as local-only or D0-only, detect and sanitize fields, and check for residual matches. Eligibility filtering considers provider exclusions, capabilities, budget, data policy, and health. The decision component sees only eligible candidates; a candidate rejected by deterministic policy cannot be re-enabled by the selector.

## 失败与不确定性
## Failures and uncertainty

派发前写外部审计。worker 结果作为不可信数据进行记录和后续处理。网络中断时若不能判断服务端是否已接收请求，保留 `OUTCOME_UNKNOWN`，交由显式恢复流程处理，而非自动再发以避免重复副作用。设备端从 Host 同步，不作为第二个真相源。
Write the external audit before dispatch. Worker results are recorded and processed as untrusted data. If a network interruption leaves acceptance by the service uncertain, retain `OUTCOME_UNKNOWN` for an explicit recovery flow instead of automatically resending and risking duplicate side effects. Devices synchronize from the Host rather than becoming a second source of truth.
