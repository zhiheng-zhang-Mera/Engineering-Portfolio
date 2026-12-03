# 系统设计
# System design

## 责任边界
## Responsibility boundaries

- `Celestial.Desktop`：Avalonia 桌面 shell、窗口与托盘体验。
- `Celestial.Desktop`: Avalonia desktop shell, windows, and tray experience.
- `Celestial.Presentation`：视图模型和面向 Runtime 的客户端契约。
- `Celestial.Presentation`: View models and client contracts for Runtime.
- `Celestial.Platform`：身份、Runtime 客户端、本地任务引擎、包/Peer/安全/Console/子项目服务。
- `Celestial.Platform`: Identity, Runtime client, local task engine, package/Peer/security/Console/subproject services.
- `Celestial.Runtime`：唯一持久任务及设备执行权威。
- `Celestial.Runtime`: The sole authority for durable tasks and device execution.
- `Celestial.Contracts`：跨进程协议类型。
- `Celestial.Contracts`: Cross-process protocol types.

桌面通过具名管道访问 Runtime，连接时核验产品与协议版本、安装、设备、工作区、源码 SHA 和产物哈希。Runtime 使用 host 级互斥和每状态目录文件锁；桌面有单实例约束。用户关闭主窗口时只隐藏窗口，Runtime 后台可持续工作。
Desktop accesses Runtime over named pipes, verifying product and protocol versions, installation, device, workspace, source SHA, and artifact hashes on connection. Runtime uses a host-level mutex and per-state-directory file lock; Desktop is also single-instance. Closing the main window only hides it, allowing Runtime to continue in the background.

## 任务生命周期与恢复
## Task lifecycle and recovery

本地 `LocalTaskEngine` 在不同工作区目录保存任务输入、状态、attempt 与回复 JSON。入口检查大小、标识及能力约束；损坏或版本不兼容数据会显式拒绝，避免自动删库或构造成功结果。多个传输入口经 Runtime 串行调度门。任务执行写 JSONL 审计；供应商工作由子 worker 进程隔离。
The local `LocalTaskEngine` stores task input, state, attempts, and replies as JSON in separate workspace directories. Entry points validate size, identifiers, and capability constraints; corrupt or version-incompatible data is explicitly rejected rather than automatically deleted or turned into a fabricated success. Multiple transports pass through Runtime’s serial scheduling gate. Task execution writes JSONL audit records; provider work is isolated in child worker processes.

## 子项目与安装包
## Subprojects and packages

子项目来源是静态 `Subprojects.Definitions` 表，按配置查找独立产品并以 `UseShellExecute=false`、显式 argv 启动。缺失、启动失败和退出码作为结果回传。这保持了进程隔离和可观察性，但不支持任意插件动态发现或加载。包存储在升级/降级之前核验 manifest 和状态/功能兼容性；不兼容候选被拒绝。
Subprojects come from a static `Subprojects.Definitions` table. Configured standalone products are located and launched with `UseShellExecute=false` and explicit argv. Missing products, launch failures, and exit codes are returned as results. This preserves process isolation and observability but does not support dynamic discovery or loading of arbitrary plugins. Before upgrades or downgrades, package storage checks the manifest and state/feature compatibility; incompatible candidates are rejected.

## 设备与本地 Console
## Devices and local Console

Peer 身份、授权、配对历史和安全远程传输由 Platform/Runtime 相关服务处理；发现能力依赖安全存储配置。Mobile Console 提供本机状态读取和受令牌保护的启动 POST，绑定 `127.0.0.1` 并检查 Host。当前验证使用无 peer 配置的隔离状态，因此没有启动远程 listener。
Peer identity, authorization, pairing history, and secure remote transport are handled by related Platform/Runtime services; discovery depends on secure-storage configuration. Mobile Console provides local status reads and a token-protected launch POST, binds to `127.0.0.1`, and checks Host. The isolated state used for this verification had no peer configuration, so no remote listener was started.
