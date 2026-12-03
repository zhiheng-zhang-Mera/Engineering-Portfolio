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

截图使用空工作区和演示状态目录，不含用户问题、账户信息或原始内部运行记录。不得将较新 revision 的研究问题截图误标为本次固定版本。
The screenshot uses an empty workspace and demo state directory and contains no user question, account information, or raw internal run record. Screenshots of research questions from later revisions must not be labeled as evidence for this pinned version.
