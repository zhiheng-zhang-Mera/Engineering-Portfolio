# Utopia 系统设计
# Utopia system design

## 边界与使用场景
## Boundaries and use case

系统让同一 City 中的 Web/Android 控制端发现节点并提交任务，节点周期性联系 Gateway 执行工作。City 是单一权威任务/事件来源；客户端展示投影，节点负责实际执行。服务还包含多设备成员/配对、Capability Bridge 内容读取、PCF 工作负载编排和研究工具，因此 V0.2 不能简化为单一任务队列。
The system lets Web/Android clients in one City discover nodes and submit tasks; nodes periodically contact Gateway to perform work. City is the single authoritative source for tasks/events, clients display projections, and nodes execute work. The service also includes multi-device membership/pairing, Capability Bridge content reading, PCF workload orchestration, and research tools, so V0.2 should not be reduced to a single task queue.

## 核心数据路径
## Core data path

1. Gateway 启动时通过 `reserveHostCity` 取得本机 City 所有权，验证已有 City 标识并建立配置/令牌；默认监听 `127.0.0.1:4310`，Rooms 默认端口 `4320`。多进程冲突会拒绝启动。
1. At startup, Gateway uses `reserveHostCity` to acquire local City ownership, validates existing City identity, and establishes configuration/tokens. It listens on `127.0.0.1:4310` by default; Rooms defaults to port `4320`. Multi-process conflicts are rejected.
2. `Store` 使用 Node SQLite 建表并维护 schema version 0。关键记录以 JSON 保存；`events` 使用 SQLite 自增 `seq`；多步持久化可在 `BEGIN IMMEDIATE` 事务中提交。数据库不可用时以含路径/原因的 503 类错误拒绝服务，不创建伪健康空 City。
2. `Store` creates tables using Node SQLite and maintains schema version 0. Key records are JSON; `events` use SQLite auto-increment `seq`; multi-step persistence may use `BEGIN IMMEDIATE`. If the database cannot be opened/used, service returns a 503-class error with path/reason instead of creating an apparently healthy empty City.
3. Web/Android 通过 API 版本头和认证访问 City；事件 WebSocket 也校验版本/认证。健康端点公开只读。权限根据 control token、member session 和本地 owner 路径分别判定。
3. Web/Android clients access City with API-version headers and authentication; event WebSockets also validate version/authentication. The health endpoint is public and read-only. Authorization is determined separately by control token, member session, and local-owner paths.
4. Reference Node 注册设备事实、能力与 agent 版本，随后心跳并领取任务。任务状态回报 City；网络短暂中断时周期轮询延后重试，不进入紧密循环。
4. Reference Node registers device facts, capabilities, and agent version, then heartbeats and claims tasks. It reports task state to City; transient network failures delay the next poll rather than creating a tight loop.
5. 演示文件任务使用 Windows `FilesystemAdapter` 在配置 workspace 中创建临时产物、checkpoint、哈希并清理文件。`WAIT` 是可控延迟工作；其他任务类型由 runner 分派。
5. Demo file tasks use Windows `FilesystemAdapter` to create temporary artifacts/checkpoints, hash them, and clean files in a configured workspace. `WAIT` is controlled-delay work; the runner dispatches other task types.
6. `OWNER_REMOTE_OPERATION` 为单独分支：Gateway 配置开关、程序 allowlist 和工作目录范围；节点再次检查 `shell:false`，以 argv 数组启动；输出字节数和超时有界，执行期间检查 City 是否仍为 RUNNING 并返回摘要收据。
6. `OWNER_REMOTE_OPERATION` is a separate branch: Gateway requires a configuration switch, program allowlist, and working-directory scope; the node rechecks `shell:false`, launches an argv array, bounds output bytes and timeout, checks whether City remains RUNNING during execution, and returns a summary receipt.

## 失效边界
## Failure boundaries

- City canonical SQLite 不可用时拒绝启动；保护权威状态，但该 City 不可服务。
- If canonical City SQLite is unavailable, startup is rejected. This protects authoritative state but makes that City unavailable.
- WebSocket/HTTP 不可达时，节点下次心跳再重试；不能保证普通任务在断连时实时终止。
- When WebSocket/HTTP is unreachable, the node retries on its next heartbeat; ordinary tasks are not guaranteed to stop immediately during disconnection.
- 远程命令运行在节点主机；Gateway 可撤销/检查任务状态，但进程终止仍依赖节点轮询和本机 OS 行为。
- Remote commands run on the node host. Gateway can revoke/check task state, but process termination still depends on node polling and local OS behavior.
- Rooms、discovery、研究记录等实验组件并非都与核心任务存储具有相同可用性保证；不能由单一 health endpoint 推断全部可选组件健康。
- Experimental Rooms, discovery, and research-record components do not all share the core task store’s availability guarantees; one health endpoint does not prove all optional components healthy.
- 单机/单设备验收或模拟任务不能证明跨网络普遍稳定，也不能证明业务负载性能。
- Single-host/single-device acceptance or simulated tasks do not prove general cross-network stability or business-load performance.

## 可观测与可核验
## Observability and verifiability

代码包含事件序号、节点注册/心跳、任务状态与 checkpoint；测试检查版本协议、状态约束、权限拒绝、断连重试、幂等/重放与数据完整性。公开 V0.2 验收报告保留设备、试验和制品来源。详见[测试与可靠性](testing-and-reliability.md)。
The code includes event sequences, node registration/heartbeats, task state, and checkpoints; tests check version protocols, state constraints, authorization rejection, reconnect retries, idempotency/replay, and data integrity. The public V0.2 acceptance report preserves device, test, and artifact provenance. See [testing and reliability](testing-and-reliability.md).
