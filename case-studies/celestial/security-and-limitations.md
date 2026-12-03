# 安全与验证边界
# Security and verification boundaries

## 已核验的边界
## Verified boundaries

- Desktop/Runtime 经具名管道通信，连接校验产品、协议、安装、设备、工作区及源码版本信息，并检查产物哈希。
- Desktop and Runtime communicate over named pipes; the connection checks product, protocol, installation, device, workspace, and source-version information and verifies artifact hashes.
- Runtime 使用 host-wide mutex 和状态目录文件锁；运行态损坏或不兼容时拒绝而不是伪造或静默删除。
- Runtime uses a host-wide mutex and a state-directory file lock; corrupt or incompatible runtime state is rejected rather than fabricated or silently deleted.
- 子产品及供应商执行通过独立进程，子项目启动使用显式参数、不经过 shell。
- Subproducts and provider work run in separate processes; subprojects launch with explicit arguments without invoking a shell.
- Mobile Console 在本次配置中只绑定 loopback；状态 GET 和带 token/Host 检查的启动 POST 权限分离。
- Mobile Console binds only to loopback in this configuration; read-only status GET and token/Host-checked launch POST have separate permissions.
- 子产品 ID 必须来自静态定义表，使用受支持的安装目录和显式 argv；缺失、启动失败、窗口/健康状态和退出码作为结果返回。
- Subproject IDs must come from a static definition table and use supported install directories with explicit argv; missing, launch failure, window/health state, and exit code are returned as results.
- Android Console Activity 标记为不导出，WebView 明文允许范围限于 `127.0.0.1` / `localhost`，本轮实机通过 USB `adb reverse` 访问。
- Android Console Activity is non-exported; WebView cleartext is limited to `127.0.0.1` / `localhost`, and the physical-device run accessed it over USB `adb reverse`.
- `HelpCatalog` 是静态内容，不发模型或网络请求；本轮登记 79 条，用自动化测试校验关键边界文案。
- `HelpCatalog` is static and makes no model or network requests; this round records 79 entries and automated checks for key boundary language.
- peer 发现依赖安全存储；本次空状态没有配对或远程 listener。
- Peer discovery depends on secure storage; this empty test state had no pairing or remote listener.

## 未验证事项
## Not verified

本次没有配置 peer 或启用远程 listener；子项目启动做了本机真实进程观察，但未运行供应商 worker、外部 Provider、令牌轮换、攻击面评审、性能或故障注入。Android 使用 USB `adb reverse`，没有做 LAN 发现。具名管道、进程分离、路径表和哈希校验并不等于完整 OS 沙箱或安全认证审计。发布 payload 的历史全量记录为 7 项跳过、2 项失败；当前源码两次复跑为 7 项跳过、0 项失败。聚焦日志显示 18 项通过，但证据 README 写 24 项，计数差异待核实。
No peer was configured and no remote listener was enabled. Subproject processes were observed locally, but no provider worker/external provider, token rotation, attack-surface review, performance test, or fault injection was run. Android used USB `adb reverse`; LAN discovery was not tested. Named pipes, process separation, path tables, and hash checks are not equivalent to a complete OS sandbox or security certification. The published payload has a historical full-suite record with seven skips and two failures; two current-source reruns had seven skips and zero failures. The focused new-feature log shows 18 passes while the evidence README says 24, leaving a count discrepancy to resolve.

发布的移动 Console 截图来自 payload SHA `f297825…`，遮蔽了实例 UUID；不公开桌面证据包中包含的系统路径、浏览器身份信息、设备序列号或原始 logcat。其它 revision 的截图和报告不代表本次 payload。
The published mobile Console screenshot comes from payload SHA `f297825…` and has its instance UUID redacted; system paths, browser identity, device serial, and raw logcat from the desktop evidence package are not published. Screenshots and reports from other revisions do not represent this payload.
