# 技术评审问答
# Technical review Q&A

审阅基线：[`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)。回答描述源码和本次观察，不把推断写成已验收事实。
Review baseline: [`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0). Answers describe source and observations from this review without presenting inferences as accepted facts.

## 1. 系统解决什么问题？
## 1. What problem does the system address?

它让一个本地 City 汇聚多设备控制端、执行节点、任务状态和事件。源码包含 Web/Android apps、Gateway、Reference Node 和 contracts；这并不证明任意设备/网络都能无缝组网。见[系统设计](system-design.md)。
It brings multi-device control clients, execution nodes, task state, and events together in one local City. Source contains Web/Android apps, Gateway, Reference Node, and contracts; this does not prove seamless operation across arbitrary devices/networks. See [system design](system-design.md).

## 2. 哪个组件负责任务状态？
## 2. Which component owns task state?

City Gateway 与 `Store` 是权威任务/节点/事件来源；客户端显示投影，节点上报执行结果。SQLite event `seq` 由数据库递增。其他服务的状态/持久化并非都享有与 City 主存储相同保证。
City Gateway and `Store` are authoritative for tasks/nodes/events; clients display projections and nodes report execution results. SQLite increments event `seq`. Other services’ state/persistence does not necessarily have the same guarantees as City’s primary store.

## 3. 为什么用 SQLite？
## 3. Why use SQLite?

本地单主机场景可用事务和唯一键持久化，不需独立数据库服务；Store 对不可用/损坏拒绝启动。代价是单机可用性与扩展边界，不承诺数据库集群。
For a local single-host setup, transactions and unique keys provide persistence without a separate database service; Store refuses to start when unavailable/corrupt. The trade-off is single-host availability and scale limits, with no database-cluster guarantee.

## 4. Gateway 与客户端如何协商版本？
## 4. How do Gateway and clients negotiate versions?

控制请求携带 API/schema 版本头，不匹配会拒绝；事件 WS 同样校验版本并认证。契约位于 `contracts/city-control-v0`，中文说明在 `docs/zh-CN/CONTROL_PROTOCOL_V0.md`。本次未测试全部版本错误矩阵。
Control requests carry API/schema version headers and mismatches are rejected; event WebSockets also validate version and authenticate. Contracts are in `contracts/city-control-v0`, with Chinese protocol notes at `docs/zh-CN/CONTROL_PROTOCOL_V0.md`. This review did not test the full version-error matrix.

## 5. 节点如何领取工作？
## 5. How does a node claim work?

Reference Node 注册/心跳后轮询 `node/claim`，执行并报告状态；无法访问时下一轮重试。此方式可穿越常见入站网络限制，但发现任务存在轮询延迟。
After registration/heartbeat, Reference Node polls `node/claim`, executes work, and reports state; it retries on the next cycle if unreachable. This works across common inbound-network restrictions but introduces polling delay.

## 6. 文件演示任务在哪里产生副作用？
## 6. Where do file-demo side effects occur?

`FilesystemAdapter` 在节点 workspace 创建临时产物、记录 checkpoint/hash 并清理。workspace 应配置为专用目录；此 adapter 不是任意主机文件沙箱。
`FilesystemAdapter` creates temporary artifacts in the node workspace, records checkpoints/hashes, and cleans up. Configure a dedicated workspace; this adapter is not a general host-filesystem sandbox.

## 7. 远程程序执行如何设限？
## 7. How is remote program execution constrained?

owner 单独启用并配置程序/目录范围；参考节点要求 `shell:false`、argv 数组、超时/输出上限并回报收据。它仍会在节点主机运行真实程序，不是 OS 级隔离。
An owner must explicitly enable and scope programs/directories; Reference Node requires `shell:false`, argv arrays, timeout/output limits, and returns a receipt. It still runs real programs on the node host and is not OS-level isolation.

## 8. 如何防止空状态冒充正常恢复？
## 8. How is an empty state prevented from masquerading as recovery?

canonical City 数据库打开或 schema 初始化失败时拒绝启动；已有 City 身份也会校验。此策略优先保护权威状态一致性，存储故障时牺牲可用性。
Startup is rejected if the canonical City database cannot open or initialize its schema; existing City identity is also checked. This prioritizes authoritative-state consistency at the cost of availability during storage failure.

## 9. 仓库验证覆盖什么？
## 9. What does repository verification cover?

2,057 项既有 Node 测试覆盖契约、权限、服务、Web/Android 对齐和回归；本次为 2,042 pass、3 fail、12 skipped。详见[测试记录](testing-and-reliability.md)，不能称为全绿。
The 2,057 existing Node tests cover contracts, authorization, services, Web/Android alignment, and regressions; this run had 2,042 pass, 3 fail, and 12 skipped. See the [test record](testing-and-reliability.md); the suite cannot be called all-green.

## 10. 本次是否现场运行？
## 10. Was it run in this review?

是。Node 24.14.0 启动 Gateway 后，health 返回 HTTP 200、`status=degraded`；进程退出且临时目录已清理。未完成浏览器 UI 验证，也无截图。
Yes. Gateway was started under Node 24.14.0; health returned HTTP 200 with `status=degraded`. The process exited and the temporary directory was removed. Browser UI verification was not completed and no screenshot is available.

## 11. 能证明哪些跨设备成果？
## 11. What cross-device outcomes are supported?

固定源码附带的最终验收报告记录一台 Windows 主机和一台实体 Android 设备上的有限 V0.2 测试及源版本/制品关系。它不是当前 checkout 的复验，也不能推广到所有网络与硬件。
The final acceptance report bundled with the pinned source records limited V0.2 testing on one Windows host and one physical Android device, including source-version/artifact relationships. It is not a rerun of the current checkout and does not generalize to all networks or hardware.

## 12. 当前主要风险和后续项？
## 12. What are the main current risks and follow-ups?

锁文件 `ws@8.18.3` 命中一项高危 advisory；固定复验有 3 项失败；Gateway 为 degraded；Chromium 缺失所以没有 UI 截图。还未完成节点断连/重复领取、WS cursor 重同步、远程进程部分副作用及 Store 故障注入。建议先保留失败并取得完整日志找根因，再补依赖解析、定位 degraded 子系统、执行故障矩阵和 clean-room Web/Android 验收；每次结果固定对应新 SHA/环境。详情见[可靠性矩阵](reliability-matrix.md)。
Locked `ws@8.18.3` has one high-severity advisory; the pinned rerun had 3 failures; Gateway was degraded; and no UI screenshot exists because Chromium was missing. Node-disconnect/duplicate-claim, WS cursor resynchronization, partial side effects of remote processes, and Store fault injection also remain unverified. Preserve the failures and obtain full logs for root-cause analysis first, then repair dependency resolution, isolate the degraded subsystem, run the fault matrix, and complete clean-room Web/Android acceptance; bind each result to its SHA/environment. See the [reliability matrix](reliability-matrix.md).
