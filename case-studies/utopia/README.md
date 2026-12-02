# Utopia：Digital City 多设备工作台

**仓库版本：** `0.2.0`　**审阅源码：** [`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)　**运行时：** Node.js 24+

Utopia 是一个本地优先的多设备工作环境：Web 和 Android 控制端连接 City Gateway，参考节点执行受约束的工作；City 持有任务、设备和事件的权威状态。仓库还包含版本化契约、能力桥接与个人计算编排服务，不能只用 Gateway 示意全部实现。

## 真实架构

- **Gateway / City：** HTTP API、认证、配对与成员会话、任务/动作协调、事件流、服务探测和研究接口。默认本机回环监听；外部连接需显式部署配置。
- **权威持久层：** `node:sqlite` 同步数据库，表以 JSON 记录任务、节点、事件、动作、设备与会话；事件序号单调追加。City 数据库不可用时拒绝以空状态启动。
- **参考节点：** 定期注册/心跳、领取任务、上报状态。通用演示任务经 Windows 文件系统适配器在工作目录创建与清理临时产物；远程操作分支要求 `shell:false`，限制输出与时限，并由节点回报收据。
- **契约与策略：** `contracts/` 下版本化、机器可执行的协议/状态/策略；测试大量直接验证拒绝路径、权限不变量、幂等与重放语义。
- **客户端和附加服务：** `apps/` 包含 Web、Android 与 Rooms 等表面；`services/capability-bridge` 适配内容能力，`services/personal-compute-fabric` 负责工作负载、放置、执行、流控与恢复等 PCF 模块。

系统图见 [architecture.mmd](architecture.mmd)，任务数据流见 [system-flow.mmd](system-flow.mmd)；细节与取舍见[系统设计](system-design.md)和[设计决策](design-decisions.md)。

## 验证结果

在 Windows、Node.js `v24.14.0` 下执行仓库现有 `npm test`：**2,042 通过、3 失败、12 跳过，共 2,057 项**。失败包含两项能力桥接输入/文档读取失败，以及一项库存检查未解析 `yaml`；详见[证据登记](evidence.md)。本机 Gateway 的 `/api/v0/health` 返回 HTTP 200、状态为 `degraded`。Playwright Chromium 未安装，未获得浏览器运行截图。锁文件依赖审计发现 `ws@8.18.3` 对应 1 项高危 advisory。

仓库自身的 V0.2 最终验收报告记载其在**一台 Windows 主机和一台实体 Android 设备**上的有限范围验收。它不是本次本机测试的结果，也不代表普遍可靠性。

## 成果与贡献

本案例聚焦能够从固定源码和现有证据核验的系统设计、边界和测试事实。个人贡献与 AI agent 角色按“编码、可行选项枚举、自动化测试”记录；没有经版本历史逐提交核验的量化归属，所以不虚构个人代码占比。详见[贡献说明](contribution.md)。

## 项目运行截图

本次只确认 Gateway API 健康响应；因环境没有 Playwright 浏览器二进制，尚无可发布的运行截图。避免用静态设计图替代真实运行画面。

## 进一步审阅

[技术问答](technical-qa.md) · [测试与可靠性](testing-and-reliability.md) · [安全与限制](security-and-limitations.md) · [证据登记](evidence.md)
