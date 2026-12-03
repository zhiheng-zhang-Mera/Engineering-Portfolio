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

以上是固定提交 `5f167c200778fd83dcf39cede80d98fa2079abb1` 的实现观察，不推断未运行的远端设备或生产部署行为。
These are implementation observations from pinned revision `5f167c200778fd83dcf39cede80d98fa2079abb1`; they do not imply behavior on untested remote devices or in production deployments.
