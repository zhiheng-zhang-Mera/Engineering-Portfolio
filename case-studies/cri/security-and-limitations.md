# 安全与验证边界
# Security and verification boundaries

## 已核验的保护措施
## Verified safeguards

- 默认本机回环监听；局域网监听需显式开启。
- By default, the service listens on loopback; LAN listening must be explicitly enabled.
- D3 数据类别被策略阻断，未知级别按 D2；用户的 `LOCAL_ONLY`、`D0_ONLY` 等偏好可以进一步收窄流转。
- Policy blocks D3 data and treats unknown data as D2; preferences such as `LOCAL_ONLY` and `D0_ONLY` can further narrow data flow.
- 供应商选择发生在确定性资格检查之后；脱敏后还会检查残留敏感命中。
- Provider selection follows deterministic eligibility checks; residual sensitive matches are checked after sanitization.
- 外部结果按不可信输入处理；审计先于派发，路径包含、长度及 SHA-256 用于产物校验。
- External results are treated as untrusted input; auditing precedes dispatch, and path containment, length, and SHA-256 are used to validate artifacts.
- worker 与 Host 分进程/会话边界；不确定的外部结果不自动盲目重试。
- Workers are separated from the Host by process/session boundaries; uncertain external outcomes are not blindly retried.

## Loopback 与配对设备的权限边界
## Loopback and paired-device permission boundaries

固定提交中的 `DeviceAuthMiddleware` 将 loopback 视为本机权威：回环请求不需要设备令牌，并被标记为 `local-host`、赋予全部 `DevicePermission`。非回环 `/api` 请求需要有效 Bearer 设备令牌；若 endpoint 声明 `RequiredPermission`，中间件会检查该设备是否持有对应权限。源码：[授权中间件](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L113)、[Host 绑定与中间件注册](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/CriHostApplication.cs#L145)。
In the pinned revision, `DeviceAuthMiddleware` treats loopback as the local authority: loopback requests need no device token and are assigned the `local-host` identity with every `DevicePermission`. Non-loopback `/api` requests require a valid bearer device token; when an endpoint declares `RequiredPermission`, the middleware checks that the device holds it. Source: [authorization middleware](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L113), [Host binding and middleware registration](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/CriHostApplication.cs#L145).

这意味着 loopback 是“同机可信”边界，而非按操作系统进程身份逐个认证。按 endpoint 定义，`GET /api/health` 没有附加 `RequiredPermission`；非回环设备仍须通过全局 Bearer 认证，但该健康路由没有额外的权限级别。其响应包含 `stateRoot`、URL、实例/互斥体信息、引擎失败详情及会话/运行计数。对已配对设备暴露这些运维元数据是当前实现行为，可能带来主机路径和内部运行状态的信息暴露；本轮没有执行远端请求验证此行为。源码：[健康路由](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiEndpoints.cs#L38)、[健康响应字段](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/HealthReport.cs#L57)、[路由权限检查](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L163)。
This makes loopback a “trusted on this machine” boundary, not per-process identity authentication. By endpoint definition, `GET /api/health` has no additional `RequiredPermission`. Non-loopback devices still pass global bearer authentication, but the health route has no extra permission tier. Its response includes `stateRoot`, URL, instance/mutex information, engine failure details, and conversation/run counts. Exposing this operational metadata to paired devices is current implementation behavior and may disclose host paths and runtime state; this review did not exercise a remote request. Source: [health route](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiEndpoints.cs#L38), [health response fields](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/HealthReport.cs#L57), and [route permission check](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/blob/7ceeeb6c0862d3285839a0a17e4dad6d4081875f/src/Celestial.CRI.Host/Api/ApiErrors.cs#L163).

后续可考虑把状态存储路径和实例内部标识移出普通健康响应，或为远程诊断增加单独权限；回环访问则应按整台主机是信任域来配置与部署。
Potential follow-up: remove state-storage paths and internal instance identifiers from the ordinary health response, or require a dedicated permission for remote diagnostics. Configure and deploy loopback access with the whole host treated as the trust domain.

## 本次未验证事项
## Not verified in this review

- 本次隔离运行未安装或启动 Ollama，因此未完成模型驱动的端到端研究闭环。
- Ollama was not installed or started in this isolated run, so a model-driven end-to-end research loop was not completed.
- 未调用真实供应商 API、未做 Android 真机同步、LAN 暴露或负载/渗透测试。
- No real provider API, Android-device sync, LAN exposure, load test, or penetration test was exercised.
- 脱敏策略正确性不能仅凭单元测试证明；真实部署需按数据类别、具体供应商和威胁模型验证。
- Sanitization correctness cannot be established by unit tests alone; a real deployment must be validated by data class, provider, and threat model.
- JSON 持久化和本地路径保护不构成备份、高可用或多主并发保证。
- JSON persistence and local path protection do not provide backup, high availability, or multi-writer concurrency guarantees.
- 本轮仅通过源码核对了非回环令牌/权限逻辑；没有运行配对设备权限矩阵、撤销后的请求或 LAN 网络验证。
- This round checked non-loopback token/permission logic in source only; it did not run a paired-device permission matrix, post-revocation requests, or LAN network validation.

截图使用空工作区和演示状态目录，不含用户问题、账户信息或原始内部运行记录。不得将较新 revision 的研究问题截图误标为本次固定版本。
The screenshot uses an empty workspace and demo state directory and contains no user question, account information, or raw internal run record. Screenshots of research questions from later revisions must not be labeled as evidence for this pinned version.
