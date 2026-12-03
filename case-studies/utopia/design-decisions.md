# 设计决策与权衡
# Design decisions and trade-offs

| 决策<br>Decision | 可行替代<br>Alternatives | 选择及理由<br>Choice and rationale | 成本与边界<br>Cost and boundary |
|---|---|---|---|
| City 是任务与事件权威 | 客户端/节点各自维护冲突状态；外部集中服务 | 本地 City 持久化并汇聚多个端，支持离线优先工作 | 单 City 存储成为可用性边界；需正确处理备份/恢复 |
| City is authoritative for tasks/events | Conflicting client/node state; external centralized service | Local City persistence aggregates clients and supports offline-first work. | One City store becomes an availability boundary; backup/recovery must be handled properly. |
| SQLite canonical store 与单调事件序号 | 内存状态或远端数据库 | 无外部服务依赖，可在单机使用事务、唯一键和顺序事件 | 本地同步数据库限制扩展；损坏时必须明确失败 |
| SQLite canonical store with monotonic event sequence | In-memory state or remote database | No external service dependency; transactions, unique keys, and ordered events on one host. | Local synchronous database limits scale; corruption must fail explicitly. |
| 版本化契约与协议头 | 仅依客户端版本约定；任意扩展 JSON | 显式传递 schema/API 版本，拒绝不兼容请求比静默误读安全 | 维护多份契约并承担升级兼容成本 |
| Versioned contracts and protocol headers | Client-version convention only; arbitrary JSON extensions | Explicit schema/API versions make rejecting incompatible requests safer than silent misinterpretation. | Multiple contracts and upgrade compatibility add maintenance cost. |
| Reference Node 轮询 Gateway | Gateway 向节点开放入站连接 | 对 NAT/家庭网络易部署，以心跳和领取循环协调 | 任务发现有轮询延迟；断连停止不是瞬时发生 |
| Reference Node polls Gateway | Gateway opens inbound connections to nodes | Easier deployment behind NAT/home networks, coordinated by heartbeat and claim loops. | Polling delays task discovery; stopping after disconnect is not instantaneous. |
| 普通工作任务与远程程序操作分离 | 统一任意 shell 入口 | 远程操作显式启用、限制 allowlist/workspace、`shell:false`、argv、超时和输出 | 仍是高敏感能力；配置错误或主机失陷仍有影响 |
| Separate ordinary tasks from remote program operations | One arbitrary-shell entry point | Remote operation is opt-in and bounded by allowlist/workspace, `shell:false`, argv, timeout, and output limits. | Still a high-sensitivity capability; bad configuration or host compromise remains impactful. |
| 显式保留错误状态和证据 | 将异常转为空/成功或删除失败尝试 | 便于审核与复盘，避免“无数据”伪装健康 | 报告更复杂，清理和隐私需单独治理 |
| Preserve error states and evidence explicitly | Convert exceptions to empty/success or delete failures | Supports audit/review and avoids presenting “no data” as health. | More complex reports; cleanup and privacy require separate governance. |
| PCF、Capability Bridge 通过服务模块与契约集成 | 将所有机制塞入 Gateway | 支持模块化演进与独立测试 | 仓库概念多；模块数量本身不证明充分解耦 |
| Integrate PCF and Capability Bridge through service modules/contracts | Put all mechanisms into Gateway | Enables modular evolution and independent testing. | More repository concepts; module count alone does not prove decoupling. |

以上是从固定源码可见的工程取舍归纳；不将其表述为产品团队未公开的正式 ADR。
These engineering trade-offs are inferred from the pinned source; they are not presented as unpublished formal ADRs from the product team.
