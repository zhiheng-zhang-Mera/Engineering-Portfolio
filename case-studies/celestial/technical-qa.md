# 技术问答：Celestial Throne
# Technical Q&A: Celestial Throne

源码级架构分析以验证 payload 固定提交 `f297825536cb097379a1a74d2751e9dfc66dc21a` 为基准；当前代码 HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` 另于 2026-12-03 完成两次全量测试复跑，见[复跑记录](verification-rerun-2026-12-03.md)。
Source-level architecture analysis is based on verified payload revision `f297825536cb097379a1a74d2751e9dfc66dc21a`; current code HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` received two full-suite reruns on 2026-12-03, recorded in the [rerun note](verification-rerun-2026-12-03.md).

## 1. 桌面与 Runtime 如何分工？
## 1. How are Desktop and Runtime responsibilities divided?

Desktop 负责交互和呈现，Runtime 是唯一持久任务/设备执行权威；Presentation 提供 VM 和客户端契约，Platform 放置本地运行与系统服务。该边界允许窗口关闭后后台状态继续，但 Runtime 成为本机运行状态的关键进程。
Desktop handles interaction and presentation; Runtime is the sole authority for durable tasks and device execution. Presentation provides view models and client contracts, while Platform hosts local runtime and system services. This lets background state continue after the window closes, but makes Runtime a critical local process.

## 2. 跨进程连接如何确认目标正确？
## 2. How does a cross-process connection confirm its target?

双方使用具名管道并核验产品、协议、安装、设备、工作区、源码 SHA 及产物哈希。握手拒绝不匹配的目标，减少错误实例之间串线；升级需要兼容协议并处理版本不一致。
The two sides use named pipes and verify product, protocol, installation, device, workspace, source SHA, and artifact hashes. The handshake rejects mismatched targets, reducing cross-instance confusion; upgrades must manage protocol compatibility and version mismatch.

## 3. 单实例和状态目录如何保护？
## 3. How are single-instance execution and state directories protected?

Runtime 使用 host 级 named mutex 和每状态目录文件锁，Desktop 也有单实例保护。不同 state scope 可在隔离验证中独立运行；这不是分布式锁，也不能协调不同机器上的副本。
Runtime uses a host-level named mutex and a per-state-directory file lock, while Desktop also enforces a single instance. Separate state scopes can run independently during isolated validation; these locks are not distributed and do not coordinate copies on different machines.

## 4. 并行传输会不会同时推进同一任务？
## 4. Can parallel transports advance the same task simultaneously?

多个入口经 Runtime 串行调度门，统一推进任务生命周期。实现以简化一致性换取并行吞吐；本次未进行负载测试。
Multiple entry points use Runtime’s serial scheduling gate to advance task lifecycles consistently. The implementation favors simpler consistency over parallel throughput; no load test was conducted here.

## 5. 任务如何持久化？
## 5. How are tasks persisted?

本地引擎把输入、状态、attempt 与回复保存为按工作区隔离的 JSON，运行审计写 JSONL。入口校验大小、ID 和能力约束。此次测试通过不代表磁盘损坏或断电恢复已验证。
The local engine stores input, state, attempts, and replies as workspace-isolated JSON, and writes runtime audits as JSONL. Entry points validate size, IDs, and capability constraints. Passing tests here does not verify recovery after disk corruption or power loss.

## 6. 状态文件无效时会怎样？
## 6. What happens when a state file is invalid?

对损坏或不兼容状态显式报错/拒绝，不自动删除，也不构造虚假的任务成功。这牺牲自动“修复”便利，保留数据并要求受控恢复。
Corrupt or incompatible state is explicitly reported/rejected; it is neither automatically deleted nor turned into a fictitious task success. This sacrifices automatic repair convenience to preserve data and require controlled recovery.

## 7. 子项目是动态插件吗？
## 7. Are subprojects dynamic plugins?

不是。`Subprojects.Definitions` 是静态定义清单；每个子项目作为独立 OS 进程被检查并启动，显式 argv、`UseShellExecute=false`，并返回缺失/失败/退出信息。该设计隔离产品故障，但扩展需要显式定义与集成。
No. `Subprojects.Definitions` is a static definition list; each subproject is checked and launched as a separate OS process with explicit argv and `UseShellExecute=false`, returning missing/failure/exit information. This isolates product failures, but extensions require explicit definition and integration.

## 8. 供应商 worker 如何隔离？
## 8. How are provider workers isolated?

供应商工作在子 worker 进程执行，Runtime 保持任务与回执权威。进程边界可以减少同进程故障耦合，但本次未证明它具有操作系统安全沙箱属性，也没有实测供应商操作。
Provider work runs in a child worker process, while Runtime remains authoritative for tasks and receipts. Process boundaries can reduce same-process failure coupling, but this review did not establish OS-level sandboxing or test provider operations.

## 9. 包更新如何避免旧状态不兼容？
## 9. How do package updates avoid incompatible old state?

PackageStore 在升级或降级前读取候选 manifest，并核对状态/功能兼容性；不匹配候选会被拒绝。此次没有执行真实升级、迁移或回滚流程。
Before upgrading or downgrading, PackageStore reads the candidate manifest and checks state/feature compatibility; incompatible candidates are rejected. No real upgrade, migration, or rollback was performed in this review.

## 10. Peer 设备与远程监听什么时候出现？
## 10. When are Peer devices and remote listeners enabled?

身份、授权、安全传输与配对历史由相关 Platform 服务管理；发现依赖安全存储。本次全新状态没有 peer 配置，所以没有启动远程 listener，也没有宣称设备连接通过。
Identity, authorization, secure transport, and pairing history are handled by related Platform services; discovery depends on secure storage. The fresh state used here had no peer configuration, so no remote listener started and no device connection is claimed.

## 11. Mobile Console 的网络保护是什么？
## 11. What network protections does Mobile Console use?

它只注册 `127.0.0.1:5390`。服务校验 request endpoint、Host 和端口；GET 提供状态/子项目清单/金融文件元数据，子项目 POST 还要求 `X-Celestial-Console: 1`，未知 ID 返回 404。本次 `/api/status` 实测 `loopbackOnly=true`；未测试 LAN、token 生命周期或远程调用。
It registers only `127.0.0.1:5390`. The server validates request endpoint, Host, and port; GET exposes status/subproject catalog/finance-file metadata, while subproject POST also requires `X-Celestial-Console: 1` and unknown IDs return 404. This run observed `loopbackOnly=true` at `/api/status`; LAN, token lifecycle, and remote calls were not tested.

## 12. Android 入口提供了什么网络能力？
## 12. What network capability does the Android entry provide?

Android WebView 访问宿主机的回环控制台，经 USB `adb reverse` 转发；Activity 不导出，明文网络配置仅为 `127.0.0.1` / `localhost`。API 31 实机显示了控制台。此方式不验证 Wi-Fi/LAN 发现、跨网访问或公网安全。
The Android WebView reaches the host's loopback console through USB `adb reverse`; the Activity is non-exported and cleartext configuration is limited to `127.0.0.1` / `localhost`. A physical API 31 device displayed the console. This does not verify Wi-Fi/LAN discovery, cross-network access, or public-network security.

## 13. 本次运行支持哪些成果结论？
## 13. Which outcome claims are supported by this run?

Debug 构建日志为 0 警告/错误。发布 payload 的历史全量测试为 544 项中 535 通过、2 失败、7 跳过；2026-12-03 当前代码 HEAD 两次全量复跑均为 537 通过、7 跳过、0 失败。旧失败未做代码修复，故复跑不证明竞态已消除。聚焦新功能原始日志为 18/18，证据 README 另报 24/24，但原始日志缺命令/筛选条件，无法确认二者范围是否相同。本机实启五个子产品、CRI HTTP 200、移动 Console ONLINE，Android API 31 实机经 `adb reverse` 显示界面。没有远程设备/LAN、性能、安全渗透或 Release 构建结论，发布 payload 的旧运行并非全通过；当前源码两次复跑中，所有未跳过的测试均通过。
The Debug build log has 0 warnings/errors. The historical full-suite run for the published payload had 535 passes, 2 failures, and 7 skips out of 544; two full reruns on current code HEAD on 2026-12-03 each had 537 passes, 7 skips, and 0 failures. No code fix was made for the old failures, so the reruns do not prove the races eliminated. The focused new-feature raw log shows 18/18 and the evidence README separately reports 24/24, but the raw log lacks its command/filter, so their scopes cannot be compared. Five subproducts were actually launched locally, CRI returned HTTP 200, the mobile Console was ONLINE, and an Android API 31 physical device displayed it through `adb reverse`. No conclusion is claimed for remote devices/LAN, performance, security penetration, or a Release build. The published-payload run was not all-pass; all non-skipped tests passed in the two current-source reruns.

## 14. HelpCatalog 有何可核验范围？
## 14. What is verifiable about HelpCatalog?

源码静态目录有 79 条帮助说明，覆盖输入/提交区域和主要输出；不调用模型或网络。测试检查条目存在及本机、授权、TLS、loopback 等安全边界文字。该验证不证明每条说明在所有产品版本中永远正确。
The static source catalog has 79 help entries covering inputs/submissions and key outputs; it makes no model/network calls. Tests check entry presence and boundary language around local use, authorization, TLS, and loopback. This does not prove that every entry remains correct across all product versions.

## 15. `HEALTHY` 是否证明刚启动的子进程提供了健康服务？
## 15. Does `HEALTHY` prove that the newly started child provides the health service?

不能。固定版本静态目录为 CRI 配置 `127.0.0.1:5381/`；`Subprojects.Launch` 在观察窗口结束后对该 URL 发起一次 HTTP GET，收到成功状态码即返回 `HEALTHY`。该探测没有把 HTTP 响应与本次创建的 PID、进程实例标识或源码版本绑定。因此，若端口已有其他服务响应，状态可能描述该 URL 的服务，而不是新启动进程；这是由代码结构推导出的误归属可能性，本次没有复现该场景。详见[固定目录定义](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L63-L70)和[启动/探测实现](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L130-L180)。
No. The pinned static registry configures CRI with `127.0.0.1:5381/`; after its observation window, `Subprojects.Launch` issues one HTTP GET to that URL and returns `HEALTHY` for a successful status. The probe does not bind the HTTP response to the PID created by this invocation, a process-instance identifier, or a source revision. If another service already responds on that port, the status could describe that URL's service rather than the newly started process. This is a code-derived attribution possibility, not a scenario reproduced in this review. See the [pinned registry definition](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L63-L70) and [launch/probe implementation](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L130-L180).

## 16. 观察超时后会终止子进程吗？
## 16. Is the child process terminated after the observation timeout?

不会。`Launch` 默认观察 8 秒；移动 Console 调用时传入 6 秒。若进程未退出、未检测到窗口，且没有成功的可选健康响应，调用返回 `RUNNING`，释放的是本次 .NET `Process` 包装器，不调用 `Kill`。测试也明确在断言长进程状态后由测试代码自行终止它。UI 的“启动结果”因此是有界观察结果，不是进程生命周期管理或就绪承诺；本次未测试重复点击、重启清理或长期孤儿进程行为。详见[固定版本源码](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L99-L165)和[子项目测试](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/tests/Celestial.Tests/SubprojectTests.cs#L75-L95)。
No. `Launch` observes by default for 8 seconds; the Mobile Console passes 6 seconds. If the process has not exited, no window was detected, and no optional health response succeeded, the call returns `RUNNING` and disposes its .NET `Process` wrapper without calling `Kill`. The test likewise terminates its long-running process in test cleanup after asserting the observed status. The UI's “launch result” is therefore a bounded observation, not process lifecycle management or a readiness guarantee. Repeated clicks, restart cleanup, and long-lived orphan-process behavior were not tested here. See the [pinned source](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L99-L165) and [subproject tests](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/tests/Celestial.Tests/SubprojectTests.cs#L75-L95).
