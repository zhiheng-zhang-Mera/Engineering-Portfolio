# 技术评审问答

审阅基线：[`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)。回答描述源码和本次观察，不把推断写成已验收事实。

## 1. 系统解决什么问题？

为一个本地 City 汇聚多设备控制端、执行节点、任务状态和事件。源码事实：Web/Android apps、Gateway、Reference Node、contracts 并存。边界：不是证明任意设备/网络均可无缝组网。参见[系统设计](system-design.md)。

## 2. 哪个组件对任务状态负责？

City Gateway 与 `Store` 是权威任务/节点/事件来源，客户端显示投影，节点报告执行结果。SQLite event `seq` 由数据库递增。边界：其他服务的状态/持久化并非都与 City 主存储同等级保证。

## 3. 为什么使用 SQLite？

本地单主机场景可用事务和唯一键持久化，不需要独立数据库服务；Store 对不可用/损坏拒绝启动。代价是单机可用性/扩展边界，未提供数据库集群承诺。

## 4. Gateway 和客户端怎样协商版本？

控制请求携带 API/schema 版本头；不匹配会拒绝。事件 WS 同样校验版本并认证。契约在 `contracts/city-control-v0`，中文协议说明在 `docs/zh-CN/CONTROL_PROTOCOL_V0.md`。本次未另行测试全部版本错误矩阵。

## 5. 节点如何领取工作？

Reference Node 注册/心跳后轮询 `node/claim`，执行并报告状态；无法访问时下一轮重试。取舍是容易穿越常见入站网络限制，但发现不是推送式瞬时响应。

## 6. 文件演示任务会在哪里产生副作用？

`FilesystemAdapter` 使用节点的工作目录创建临时产物、记录 checkpoint、哈希并清理。应将 workspace 配置为专用目录；此适配器不是任意主机文件沙箱。

## 7. 远程程序执行如何设限？

owner 单独开启并配置程序/目录范围；参考节点要求 `shell:false`、数组 argv、限定超时/输出，并回报收据。它仍是在节点主机执行真实程序，不能宣称具备 OS 级隔离。

## 8. 如何防止空状态冒充正常恢复？

canonical City 数据库打开或 schema 初始化失败时拒绝启动；已有 City 身份也会校验。该策略优先保护权威状态一致性，存储故障时牺牲可用性。

## 9. 仓库验证覆盖哪些层？

2,057 项现有 Node 测试涉及契约、权限、服务、Web/Android 对齐和回归；此次运行是 2,042 pass / 3 fail / 12 skipped。失败详见[测试记录](testing-and-reliability.md)，不能称全绿。

## 10. 本次是否现场运行？

是。Node 24.14.0 启动 Gateway 后 health 返回 HTTP 200、`status=degraded`；进程已退出且临时目录已清理。未完成 UI 浏览器验证，截图缺失。

## 11. 能证明哪些跨设备成果？

固定源码内的最终验收报告记录一台 Windows 主机、一台实体 Android 设备上的有限 V0.2 测试及源版本/制品关系。它不等于当前 checkout 的复验，也不能推广到所有网络和硬件。

## 12. 当前最直接的风险和后续项？

锁文件的 `ws@8.18.3` 命中 1 项高危 advisory；测试里有 3 个失败；健康状态 degraded；Chromium 未安装所以没有截图。优先验证依赖修复兼容性、补齐测试脚本依赖与输入、排查 degraded 组件后再做 UI 验收。
