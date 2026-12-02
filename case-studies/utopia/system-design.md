# Utopia 系统设计

## 边界与使用场景

系统让同一 City 中的 Web/Android 控制端发现节点并提交任务，节点周期性联系 Gateway 执行任务。City 是单一权威任务与事件来源；客户端展示投影，节点负责实际执行。服务还包含多设备成员/配对、Capability Bridge 内容读取、PCF 工作负载编排和研究工具，因此 V0.2 不应被简化为单一任务队列。

## 核心数据路径

1. Gateway 启动时通过 `reserveHostCity` 取得本机 City 所有权，验证已有 City 标识，建立配置与令牌；默认监听 `127.0.0.1`、端口 `4310`，房间服务默认端口 `4320`。多进程冲突会拒绝启动。
2. `Store` 使用 Node SQLite 建表并维护 schema version 0。关键记录存 JSON；`events` 用 SQLite 自增 `seq`；涉及多步持久化时可在 `BEGIN IMMEDIATE` 事务中提交。数据库无法打开/使用时以具路径和原因的 503 类错误拒绝服务，不创建“看起来正常”的空 City。
3. Web 与 Android 通过 API 版本头和认证访问 City。事件 WebSocket 有版本/认证校验。健康端点是公开只读端点。接口数量较多，权限依据 control token、成员 session 和本地 owner 路径各自裁决。
4. Reference Node 注册设备事实、能力与 agent 版本，随后心跳并领取任务。任务状态报告回 City；周期性轮询在网络短暂中断时延后重试，不开启紧密循环。
5. 演示文件任务使用 Windows `FilesystemAdapter` 在配置的 workspace 临时创建产物、检查点、哈希及清理文件。`WAIT` 为可控延迟工作；其他任务类型由 runner 分派。
6. `OWNER_REMOTE_OPERATION` 属单独分支：Gateway 端配置开关、程序 allowlist 和工作目录范围；节点再次检查 `shell:false`，以 argv 数组启动，不经 shell；输出字节数和超时有界，执行期间询问 City 是否仍处于 RUNNING 并返回摘要收据。

## 失效边界

- City canonical SQLite 不可用时拒绝启动；这是权威状态保护，代价是该 City 不可服务。
- WebSocket/HTTP 不可达时，节点在下次心跳重试；这不保证正在执行的普通任务能在断连期间被实时终止。
- 远程命令运行在节点所在主机，Gateway 可以撤销/检查任务状态，但终止进程还依赖节点轮询与本地 OS 行为。
- Rooms、discovery、研究记录及其他实验组件并非都与核心任务存储具有相同的可用性保证。不要由一个健康端点推断所有可选组件健康。
- 单机验收、单设备验证或模拟任务并不能证明跨网络普遍稳定，也不能证明具体业务负载性能。

## 可观测与可核验

代码包含事件序号、节点注册/心跳、任务状态与检查点；测试检查版本协议、状态约束、权限拒绝、断连重试、幂等/重放和数据完整性。公开 V0.2 验收报告保留设备、试验和制品来源。详见[测试与可靠性](testing-and-reliability.md)。
