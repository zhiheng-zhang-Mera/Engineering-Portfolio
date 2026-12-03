# 关键设计决策
# Key design decisions

| 问题<br>Question | 选择<br>Decision | 依据与代价<br>Rationale and trade-off |
|---|---|---|
| 多设备谁拥有持久状态？ | 本机 Host 是权威，客户端按事件序号同步 | 断网后可恢复一致状态；Host 成为可用性边界，必须明确备份与恢复责任。 |
| Who owns persistent state across devices? | The local Host is authoritative; clients synchronize by event sequence. | Supports consistent recovery after disconnection; the Host becomes an availability boundary, so backup and recovery responsibilities must be defined. |
| 谁决定隐私边界？ | 确定性策略先过滤，选择器只在允许集合内排序/选择 | 复杂决策无法放宽权限；代价是策略/供应商能力元数据必须准确维护。 |
| Who determines privacy boundaries? | Deterministic policy filters first; the selector ranks or chooses only within the allowed set. | Complex selection cannot widen permissions; policy and provider-capability metadata must be maintained accurately. |
| 外部服务拿到什么？ | 脱敏后的子任务，而不是原始研究会话 | 降低外发数据范围；脱敏检测仍存在漏检风险，因此拒绝和残留检查是必要门槛。 |
| What does an external service receive? | A sanitized subtask rather than the original research conversation. | Narrows outbound data; sanitization can still miss sensitive content, so blocking and residual checks remain necessary gates. |
| 如何处理超时？ | 记录 attempt 与外部审计；不确定时标记 `OUTCOME_UNKNOWN` | 防止有副作用的重复提交；恢复可能需要人工确认。 |
| How are timeouts handled? | Record the attempt and external audit; mark uncertain outcomes as `OUTCOME_UNKNOWN`. | Prevents duplicate submissions with side effects; recovery may require human confirmation. |
| 如何保存研究状态？ | JSON 本地持久化、临时文件原子替换，产物附哈希/长度 | 结构简单且易检查；不等同于多进程数据库事务或高可用存储。 |
| How is research state stored? | Local JSON persistence with atomic replacement from temporary files; artifacts carry hashes and lengths. | Simple and inspectable, but not equivalent to multi-process database transactions or highly available storage. |
| 运行级状态如何关联底层执行？ | `ResearchRun` 与 `TaskId` / `AttemptId` / receipt 分层 | 保留研究语义与实际尝试的追踪关系，避免把一次运行等同于一次网络请求。 |
| How does run-level state relate to lower-level execution? | `ResearchRun` is layered over `TaskId`, `AttemptId`, and receipts. | Preserves traceability between research semantics and actual attempts instead of treating one run as one network request. |

这些决策来自固定提交 `7ceeeb6c0862d3285839a0a17e4dad6d4081875f` 的实现与架构文档，不代表本次审阅已经验证分布式负载或故障恢复演练。
These decisions are based on the implementation and architecture documents at pinned revision `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`. This review did not validate distributed load or conduct a failure-recovery exercise.
