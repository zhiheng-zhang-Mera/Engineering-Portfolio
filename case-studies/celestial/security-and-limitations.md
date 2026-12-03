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
- peer 发现依赖安全存储；本次空状态没有配对或远程 listener。
- Peer discovery depends on secure storage; this empty test state had no pairing or remote listener.

## 未验证事项
## Not verified

本次未启用 LAN、没有配置 peer、未运行子项目/供应商 worker、未测试令牌轮换与攻击面，也没有做性能或故障注入。具名管道、进程分离和哈希校验并不等于完整的沙箱或安全认证审计。7 个跳过测试表示该测试条件未执行。
LAN was not enabled, no peer was configured, no subproject/provider worker was run, token rotation and attack surface were not tested, and no performance or fault-injection testing was done. Named pipes, process separation, and hash checks are not equivalent to a complete sandbox or security certification. Seven skipped tests indicate those test conditions were not executed.

运行截图为固定提交的隔离桌面总览，没有设备标识或私有路径。仓库其他 revision 的截图和报告不代表本次运行。
The runtime screenshot is an isolated desktop overview at the pinned revision, with no device identifiers or private paths. Screenshots and reports from other repository revisions do not represent this run.
