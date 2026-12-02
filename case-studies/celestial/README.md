# Celestial Throne

**领域：** 桌面工作台、运行时权威、设备与子项目协调
**审阅源码：** [`5f167c200778fd83dcf39cede80d98fa2079abb1`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)

## 项目概述

Throne 是一套桌面工作台和本机运行时，不是会加载任意插件程序集的通用插件宿主。Avalonia 桌面壳、Presentation 客户端、Platform 服务、Runtime 执行权威和 Contracts 协议分层。桌面端经具名管道连接 Runtime，并校验产品/协议/安装/设备/工作区/source SHA 与产物哈希；Runtime 通过全局互斥和状态文件锁约束单实例。

本地任务由 Runtime 持久化输入、状态、尝试和回复，按串行调度门执行；损坏或不兼容状态会拒绝而非静默伪造。跨产品入口来自静态子项目定义表：对安装的独立产品检查并启动独立 OS 进程，显式传入参数并如实回报缺失、失败或退出状态。它不是动态模块扫描。Mobile Console 是回环绑定的只读状态 API 加受令牌保护的启动命令。

## 架构与设计

见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程](system-flow.mmd)。运行时负责持久任务和设备执行，桌面负责交互与请求；托盘关闭窗口只隐藏窗口，不停止后台工作。子项目、任务 worker 与 Runtime 以进程/协议边界隔离。

## 验证摘要

- 固定提交：`5f167c200778fd83dcf39cede80d98fa2079abb1`；SDK 10.0.401；目标 `net10.0`；平台 `win-x64`；源码 README 将其标为开发候选。
- 按仓库约束设置 `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe` 后执行 Debug 测试：**537 通过、0 失败、7 跳过（544 项）**。
- Desktop Release 构建：**0 警告、0 错误**。
- 隔离启动桌面与 Runtime，Mobile Console `/api/status` 报告 `ONLINE`、固定 SHA、`loopbackOnly=true`；无设备配对或远端 listener。
- [运行截图](screenshot-runtime.png)为当前固定版本桌面总览，显示运行中和空任务列表，不含个人路径或设备标识。

## 贡献、限制与证据

本次在固定 SHA 上执行验证；较新提交的仓库报告不混入此处结论。见[证据登记](evidence.md)、[验证记录](testing-and-reliability.md)、[贡献记录](contribution.md)及[安全与限制](security-and-limitations.md)。AI agent 的范围为编码实现、可行选择枚举、自动化测试；方案选择和最终决策由人工完成。未提供可核验工时或代码归属数据，因此不估算贡献百分比。

12 个源码级技术问答见[技术问答](technical-qa.md)。本次没有执行外部子项目、远端设备配对、网络暴露或性能测试；7 项跳过测试应按仓库测试条件理解，不折算为通过。
