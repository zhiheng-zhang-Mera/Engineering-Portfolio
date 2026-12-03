# 关键设计决策
# Key design decisions

| 问题<br>Question | 选择<br>Decision | 依据与代价<br>Rationale and trade-off |
|---|---|---|
| 桌面客户端能否自行持有任务真相？ | 由 Runtime 保存任务与设备执行状态 | 窗口重启/隐藏时后台状态仍连续；Runtime 成为本机可用性边界。 |
| Can the desktop client own task truth? | Runtime stores task and device-execution state. | Background state remains continuous when the window restarts or hides; Runtime becomes a local availability boundary. |
| 进程间如何防止错连？ | 具名管道并验证产品/协议/安装/设备/工作区/SHA/产物哈希 | 避免不同工作区或版本误通；增加升级与握手兼容维护成本。 |
| How are cross-process misconnections prevented? | Named pipes validate product, protocol, installation, device, workspace, SHA, and artifact hashes. | Reduces accidental connections across workspaces or versions; requires compatibility maintenance during upgrades and handshakes. |
| 多种传输如何并发执行任务？ | Runtime 内串行调度门 | 避免并行传输同时推进单一状态；吞吐受序列化限制。 |
| How do multiple transports execute tasks? | A serial scheduling gate inside Runtime. | Prevents concurrent transports from advancing one state at once, at the cost of throughput. |
| 是否动态加载子项目代码？ | 静态产品定义表，启动独立 OS 进程 | 降低核心进程耦合并便于真实报告子进程退出；扩展需显式登记与发布。 |
| Is subproject code loaded dynamically? | A static product-definition table launches separate OS processes. | Reduces coupling to the core and reports subprocess exits truthfully; extensions require explicit registration and release. |
| 错误状态如何恢复？ | 校验并明确拒绝损坏/不兼容状态 | 不静默伪造或丢弃数据；恢复需人工或受控迁移。 |
| How are invalid states recovered? | Validate and explicitly reject corrupt/incompatible state. | Avoids silently fabricating or discarding data; recovery requires human intervention or controlled migration. |
| 桌面关闭是否停止 Runtime？ | 关闭窗口仅隐藏，后台 Runtime 继续 | 支持托盘与持续任务；需要用户能辨识并控制后台服务状态。 |
| Does closing the desktop stop Runtime? | Closing the window only hides it; Runtime continues in the background. | Supports tray use and persistent tasks; users must be able to identify and control background-service state. |
| Console 是否可被局域网调用？ | 本次路径仅监听回环，POST 需要令牌和 Host 检查 | 降低远程攻击面；本次未测试启用远程 Peer 的部署配置。 |
| Is Console available over LAN? | This run listens only on loopback; POST requires a token and Host check. | Reduces remote exposure; a deployment with remote Peer enabled was not tested here. |
| Android 如何访问移动控制台？ | Android WebView 仅经 `adb reverse` 访问 `127.0.0.1`；公共网络仍禁止明文 | 复用桌面本机服务，不新增网络监听；依赖 USB/ADB 调试通道，不构成 LAN 产品能力。 |
| How does Android access the mobile console? | Android WebView reaches `127.0.0.1` only through `adb reverse`; cleartext remains disabled on public networks. | Reuses the local desktop service without adding a network listener; depends on USB/ADB debugging and is not LAN product capability. |
| 多个子产品从何处启动？ | 固定定义表配合显式安装路径/参数，独立 OS 进程运行 | 可检查真实缺失、健康或退出状态，避免动态加载耦合；新产品需登记，且子进程不等于安全沙箱。 |
| How are multiple subproducts launched? | A fixed definition table with explicit install paths/arguments starts separate OS processes. | Reports actual missing, health, or exit states and avoids dynamic-loading coupling; new products need registration, and subprocesses are not a security sandbox. |
| 帮助如何避免把本机数据边界说错？ | 静态 HelpCatalog 条目，经测试检查存在性和敏感边界词 | 不调用模型/网络，降低运行依赖；功能/数据流变化时需同步维护帮助内容。 |
| How does help avoid misrepresenting local-data boundaries? | Static HelpCatalog entries are tested for required presence and boundary language. | Avoids model/network calls and their runtime dependencies; help must be updated alongside feature/data-flow changes. |
| 子项目启动结果表示什么？ | 有界观察窗口中的退出码、窗口或可选 URL 健康响应 | 快速向 UI 报告进程状态；健康响应未绑定到本次 PID，超时进程会继续运行，故不是就绪证明或生命周期托管。 |
| What does a subproject launch result represent? | Exit code, window, or optional URL health response observed within a bounded window. | Reports process state to the UI promptly; health is not tied to this invocation's PID and timed-out processes continue running, so this is neither a readiness proof nor lifecycle supervision. |

以上是以 payload 源码 SHA `f297825536cb097379a1a74d2751e9dfc66dc21a` 为基准的实现观察，不推断未运行的远端设备或生产部署行为。最终代码 HEAD `d11e7cb…` 比此 payload 多一个帮助浮标；不将 payload 验证结果直接移植到该 HEAD。
These implementation observations are based on payload source SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`; they do not imply behavior on untested remote devices or in production deployments. Final code HEAD `d11e7cb…` adds one help bubble beyond this payload; payload verification is not directly transferred to that HEAD.
