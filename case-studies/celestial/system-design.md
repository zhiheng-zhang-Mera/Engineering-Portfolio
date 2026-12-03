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

## 移动控制台请求与子产品启动
## Mobile console requests and subproject launch

Desktop 启动时由 Platform 启动 `MobileConsoleServer`，默认只注册 `http://127.0.0.1:5390/`。请求校验本机 loopback endpoint、loopback Host 与端口；`GET /api/status` 返回运行实例和源码 SHA，`GET /api/subprojects` 返回静态定义对应的安装状态，`GET /api/finance/summary` 只回传本机金融文件元数据。写操作仅支持定义表中的 `/api/subprojects/{id}/launch`，且要求 `X-Celestial-Console: 1`；未知 ID 返回 404，未授权/非回环请求拒绝。Android WebView 通过 USB `adb reverse` 到宿主回环地址，Activity 不导出，明文许可范围限于 localhost/127.0.0.1。
At Desktop startup, Platform starts `MobileConsoleServer`, which registers only `http://127.0.0.1:5390/` by default. Requests validate local loopback endpoints, loopback Host, and port. `GET /api/status` returns runtime instance and source SHA; `GET /api/subprojects` returns install state from static definitions; `GET /api/finance/summary` returns only local finance-file metadata. The only write route is `/api/subprojects/{id}/launch` for a defined product and it requires `X-Celestial-Console: 1`; unknown IDs return 404, while unauthorized/non-loopback requests are rejected. Android WebView reaches host loopback through USB `adb reverse`; its Activity is not exported, and cleartext is limited to localhost/127.0.0.1.

`Subprojects.Launch` 检查受支持产品安装目录中的候选可执行文件，设定工作目录和显式参数，清理会污染 Electron 子进程的 `ELECTRON_RUN_AS_NODE` 环境变量，并启动独立进程。它在有界窗口内观察退出码和窗口；CRI 超时后另以固定 URL 的 HTTP 2xx 作为 `HEALTHY`。该健康响应未与刚创建的 PID 绑定。无窗口/无退出信号时返回 `RUNNING`，观察函数不会因此终止进程，父级也不接管其后续生命周期。源码有五个产品定义；此轮五个均已实机/本机启动，但这不证明健康状态归属于新 PID、任意路径安全、所有版本兼容或异常进程已被沙箱隔离。
`Subprojects.Launch` checks candidate executables under supported product install directories, sets working directory and explicit arguments, clears the `ELECTRON_RUN_AS_NODE` environment variable that can contaminate Electron child processes, and starts a separate process. It observes exit code and window state for a bounded period; after timeout, CRI additionally maps an HTTP 2xx from its fixed URL to `HEALTHY`. That health response is not bound to the newly created PID. With no window or exit signal, the result is `RUNNING`; the observer does not terminate the process, and the parent does not manage its later lifecycle. The source defines five products and all five launched locally in this round; this does not establish that health belongs to the new PID, arbitrary-path safety, compatibility across all versions, or sandboxing of faulty processes.

## 帮助目录
## Help catalog

`HelpCatalog.cs` 将静态说明绑定到具体输入、提交和结果区。本轮证据登记 79 条；文本解释要输入什么、为何需要、数据是否本机/外发、需何种授权及结果如何理解。Avalonia flyout 支持键盘聚焦/打开/关闭；测试检查必要条目与“本机、不外发、授权、TLS、loopback”等边界表达。静态帮助降低数据外发和模型误答风险，但内容正确性仍依赖人工随功能一起更新。
`HelpCatalog.cs` binds static explanations to specific inputs, submit actions, and result areas. This round records 79 entries explaining what to enter, why it is needed, whether data stays local or is sent externally, required authorization, and how to interpret results. Avalonia flyouts support keyboard focus/open/close; tests check required entries and boundary language such as local-only, no external send, authorization, TLS, and loopback. Static help reduces data-egress and model-misanswer risk, but correctness still depends on humans updating it with features.

本轮事实与图示均以 payload SHA `f297825536cb097379a1a74d2751e9dfc66dc21a` 源码为基线。其后代码 HEAD `d11e7cb…` 的一处标题帮助浮标没有被全量测试覆盖；对应测试/版本差异见[验证记录](testing-and-reliability.md)。
This round's facts and diagrams use payload SHA `f297825536cb097379a1a74d2751e9dfc66dc21a` as the source baseline. The subsequent code HEAD `d11e7cb…` adds one heading help bubble not covered by the full suite; see the [verification record](testing-and-reliability.md) for the test/revision distinction.
