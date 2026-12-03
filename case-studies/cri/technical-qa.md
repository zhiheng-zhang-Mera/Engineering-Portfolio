# 技术问答：Celestial Research Intelligence
# Technical Q&A: Celestial Research Intelligence

以下回答针对固定源码提交 `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`，区分实现观察和未验证假设。
The answers below refer to pinned source revision `7ceeeb6c0862d3285839a0a17e4dad6d4081875f` and distinguish implementation observations from unverified assumptions.

## 1. 主机与客户端如何划分权威？
## 1. How is authority divided between the host and clients?

Host 保存会话、消息、运行、事件、幂等和产物状态；桌面/手机等客户端通过 API 与事件游标同步。这样多个端不各自形成冲突真相源。代价是 Host 离线时新状态不能被提交；本次验证了单机健康 API，未测离线冲突或真机同步。
The Host stores conversation, message, run, event, idempotency, and artifact state; desktop and mobile clients synchronize through APIs and event cursors. This prevents each client from becoming a conflicting source of truth. New state cannot be submitted while the Host is offline; this review checked the local health API, not offline conflicts or device synchronization.

## 2. 研究运行与底层任务尝试为何分层？
## 2. Why are research runs layered over lower-level task attempts?

`ResearchRun` 表示研究工作生命周期；`TaskId`、`AttemptId` 和 receipt 描述具体调度与执行尝试。分层能区分“研究仍在进行”和“某次供应商调用失败/结果不明”。这是源码模型观察；本次未执行跨服务恢复演练。
`ResearchRun` represents the research-work lifecycle; `TaskId`, `AttemptId`, and receipts describe specific dispatch and execution attempts. This distinguishes ongoing research from a failed or uncertain provider call. This is an observation of the source model; no cross-service recovery exercise was run.

## 3. 隐私级别如何确定？
## 3. How are privacy levels determined?

策略解析有效数据类别，未知输入默认为 D2；D3 阻断，`LOCAL_ONLY` 与 `D0_ONLY` 可限制流转。保守默认避免未知内容被默认公开，但分类和规则完备性仍需数据集测试。
Policy resolves the effective data class, defaulting unknown input to D2; D3 is blocked, while `LOCAL_ONLY` and `D0_ONLY` can constrain data flow. The conservative default avoids treating unknown content as public, but classification and rule coverage still require dataset testing.

## 4. 脱敏如何防止残留信息外发？
## 4. How does sanitization prevent residual information from being sent externally?

敏感字段检测/脱敏之后还有残留命中检查；未通过时不会交给供应商候选。源码还区分原始问题、本地拆解与外发子任务。本次没有进行红队或真实敏感样本漏检率评估。
Sensitive-field detection/sanitization is followed by a residual-match check; a failing payload is not passed to provider candidates. The source also distinguishes the original question, local decomposition, and outbound subtask. No red-team exercise or false-negative evaluation with real sensitive samples was performed.

## 5. 决策模型能否越过权限策略？
## 5. Can the decision model override authorization policy?

不能。供应商资格服务先按排除规则、能力、预算、数据等级和健康筛出候选，决策器仅从合格集合中选择。模型负责候选内选择，不负责授予数据权限。
No. Provider eligibility first filters candidates by exclusions, capabilities, budget, data class, and health; the decision component selects only within the eligible set. The model chooses among candidates; it does not grant data access.

## 6. 为什么将外部调用放入独立 worker？
## 6. Why are external calls placed in a separate worker?

供应商 API/网页操作置于独立 worker 会话，Host 保持本地编排和工作区权威。进程隔离减少故障耦合并利于审计，但不等于操作系统沙箱或抵御所有恶意返回值。
Provider API/web operations run in a separate worker session, while the Host retains local orchestration and workspace authority. Process separation reduces failure coupling and helps auditing, but is not an OS sandbox and does not neutralize every malicious response.

## 7. 外部服务超时后如何避免重复副作用？
## 7. How are duplicate side effects avoided after an external timeout?

派发前先记录外部审计，任务有 attempt 级回执；若不能判明对方是否已接受请求，可记录 `OUTCOME_UNKNOWN`，不自动盲目重提。这样优先避免重复动作，但恢复需显式解决不确定性。
An external audit is recorded before dispatch, and tasks have attempt-level receipts. If acceptance cannot be determined, the result may be recorded as `OUTCOME_UNKNOWN` and is not blindly resubmitted. This prioritizes avoiding duplicate actions, but recovery must explicitly resolve the uncertainty.

## 8. 状态如何持久化和防止半写入？
## 8. How is state persisted and protected from partial writes?

工作区 JSON 经临时文件写入并原子替换；有持久事件序号、客户端游标和幂等记录。产物校验路径包含、字节长度与 SHA-256。当前证据不覆盖电源故障或磁盘损坏恢复。
Workspace JSON is written through temporary files and atomically replaced; persistent event sequences, client cursors, and idempotency records are maintained. Artifacts are checked for path containment, byte length, and SHA-256. Current evidence does not cover power-loss or disk-corruption recovery.

## 9. 跨设备同步如何处理事件？
## 9. How does cross-device synchronization handle events?

客户端从持久序号事件流继续读取并上报设备游标；SSE 用于增量通知。Host 仍是状态权威。此机制在源码中可见，本次没有 Android 真机运行记录。
Clients continue reading from the persistent sequence-based event stream and report device cursors; SSE provides incremental notifications. The Host remains authoritative. The mechanism is visible in source, but this review has no Android-device run record.

## 10. 默认网络暴露面是什么？
## 10. What is the default network exposure?

默认绑定 loopback，LAN 需要显式 `--lan`。本次只在 `127.0.0.1` 验证 HTTP 200；没有开启 LAN 或测试远程攻击面。
The service binds to loopback by default; LAN access requires explicit `--lan`. This review verified HTTP 200 only at `127.0.0.1`; LAN was not enabled and remote exposure was not tested.

## 11. 当前固定版本是否完成完整研究？
## 11. Did this pinned version complete an end-to-end research run?

没有。本次 Host/UI 启动成功但健康状态为 `degraded`，本机 Ollama 与 `qwen3:8b` 不可用；未提交研究请求，也未访问外部服务。因此不能声称该版本的模型闭环在本次运行通过。
No. The Host/UI started, but health was `degraded` because local Ollama and `qwen3:8b` were unavailable. No research request was submitted and no external service was contacted. This run therefore cannot be described as a successful model-driven end-to-end flow.

## 12. 哪些能力仍缺少实测证据？
## 12. Which capabilities still lack runtime evidence?

Android 真机、真实外部供应商、负载/性能、断电恢复、隐私红队和生产部署均未在本次验证。测试套件 165 项全过只说明该源码测试覆盖通过，不能替代上述集成与安全评估。
This review did not validate an Android device, a real external provider, load/performance, power-loss recovery, privacy red-teaming, or production deployment. Passing all 165 tests shows that the source test suite passed; it does not replace these integration and security evaluations.

## 13. Loopback 与配对设备如何区分权限？
## 13. How do loopback and paired devices differ in authorization?

`DeviceAuthMiddleware` 将回环请求赋为 `local-host` 并授予全部设备权限；非回环 `/api` 请求需要有效 Bearer 令牌，并按路由上的 `RequiredPermission` 元数据执行细分检查。该策略将整台主机视为本机信任域，不按进程身份认证。`GET /api/health` 没有额外 `RequiredPermission`，但非回环请求仍经过全局令牌校验；响应会包含 state root、实例/互斥体信息、引擎错误和运行计数。来源见[中间件](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L137)、[health route](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiEndpoints.cs#L38)和[响应字段](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/HealthReport.cs#L57)。本次只做固定源码审查，没有发起配对设备或 LAN 请求；该信息暴露应按实现观察和潜在风险理解，不是运行时攻击验证。
`DeviceAuthMiddleware` assigns loopback calls the `local-host` identity and all device permissions. Non-loopback `/api` calls require a valid bearer token, with additional checks against each route's `RequiredPermission` metadata. This treats the whole host as the local trust domain and does not authenticate individual local processes. `GET /api/health` has no extra `RequiredPermission`, although non-loopback requests still pass global token validation; its response includes the state root, instance/mutex details, engine failures, and run counts. See the [middleware](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L137), [health route](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiEndpoints.cs#L38), and [response fields](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/HealthReport.cs#L57). This round only reviewed the pinned source and did not make paired-device or LAN requests; treat this as observed implementation and a potential exposure, not a runtime attack validation.
