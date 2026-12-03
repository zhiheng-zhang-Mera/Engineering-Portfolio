# Celestial Throne
# Celestial Throne

**领域：** 桌面工作台、运行时权威、设备与子项目协调
**Focus:** Desktop workbench, runtime authority, and coordination of devices and subprojects
**审阅源码：** [`5f167c200778fd83dcf39cede80d98fa2079abb1`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)
**Reviewed source:** [`5f167c200778fd83dcf39cede80d98fa2079abb1`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)

## 项目概述
## Overview

Throne 是一套桌面工作台和本机运行时，不是会加载任意插件程序集的通用插件宿主。Avalonia 桌面壳、Presentation 客户端、Platform 服务、Runtime 执行权威和 Contracts 协议分层。桌面端经具名管道连接 Runtime，并校验产品/协议/安装/设备/工作区/source SHA 与产物哈希；Runtime 通过全局互斥和状态文件锁约束单实例。
Throne is a desktop workbench with a local runtime, not a generic plugin host that loads arbitrary plugin assemblies. The Avalonia desktop shell, Presentation client, Platform services, Runtime execution authority, and Contracts protocol are separated. Desktop connects to Runtime over named pipes and checks product/protocol/installation/device/workspace/source SHA and artifact hashes; Runtime enforces a single instance with a global mutex and state-file lock.

本地任务由 Runtime 持久化输入、状态、尝试和回复，按串行调度门执行；损坏或不兼容状态会拒绝而非静默伪造。跨产品入口来自静态子项目定义表：对安装的独立产品检查并启动独立 OS 进程，显式传入参数并如实回报缺失、失败或退出状态。它不是动态模块扫描。Mobile Console 是回环绑定的只读状态 API 加受令牌保护的启动命令。
Runtime persists local task input, state, attempts, and replies, and executes them through a serial scheduling gate; corrupt or incompatible state is rejected rather than silently fabricated. Cross-product entry points come from a static subproject-definition table: installed standalone products are checked and launched as separate OS processes with explicit arguments, and missing, failed, or exited states are reported truthfully. This is not dynamic module scanning. Mobile Console combines a loopback-bound read-only status API with a token-protected launch command.

## 架构与设计
## Architecture and design

见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程](system-flow.mmd)。运行时负责持久任务和设备执行，桌面负责交互与请求；托盘关闭窗口只隐藏窗口，不停止后台工作。子项目、任务 worker 与 Runtime 以进程/协议边界隔离。
See [system design](system-design.md), [key decisions](design-decisions.md), the [architecture diagram](architecture.mmd), and the [system flow](system-flow.mmd). Runtime owns durable tasks and device execution, while desktop handles interaction and requests; closing the tray window hides it without stopping background work. Subprojects and task workers are isolated from Runtime by process/protocol boundaries.

## 验证摘要
## Verification summary

- 固定提交：`5f167c200778fd83dcf39cede80d98fa2079abb1`；SDK 10.0.401；目标 `net10.0`；平台 `win-x64`；源码 README 将其标为开发候选。
- Pinned revision: `5f167c200778fd83dcf39cede80d98fa2079abb1`; SDK 10.0.401; target `net10.0`; platform `win-x64`; the source README labels it a development candidate.
- 按仓库约束设置 `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe` 后执行 Debug 测试：**537 通过、0 失败、7 跳过（544 项）**。
- Debug tests were run after setting the repository-required `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe`: **537 passed, 0 failed, 7 skipped (544 total)**.
- Desktop Release 构建：**0 警告、0 错误**。
- Desktop Release build: **0 warnings, 0 errors**.
- 隔离启动桌面与 Runtime，Mobile Console `/api/status` 报告 `ONLINE`、固定 SHA、`loopbackOnly=true`。
- In an isolated desktop and Runtime launch, Mobile Console `/api/status` reported `ONLINE`, the pinned SHA, and `loopbackOnly=true`.
- [运行截图](screenshot-runtime.png)为当前固定版本桌面总览，显示运行中和空任务列表，不含个人路径或设备标识。
- The [runtime screenshot](screenshot-runtime.png) shows the desktop overview at this pinned revision, running with an empty task list and no personal paths or device identifiers.

## 贡献、限制与证据
## Contribution, limitations, and evidence

本次在固定 SHA 上执行验证；较新提交的仓库报告不混入此处结论。见[证据登记](evidence.md)、[验证记录](testing-and-reliability.md)、[贡献记录](contribution.md)及[安全与限制](security-and-limitations.md)。AI agent 的范围为编码实现、可行选择枚举、自动化测试；方案选择和最终决策由人工完成。未提供可核验工时或代码归属数据，因此不估算贡献百分比。
Verification was performed at the pinned SHA; reports for newer commits are not mixed into these conclusions. See the [evidence register](evidence.md), [verification record](testing-and-reliability.md), [contribution record](contribution.md), and [security and limitations](security-and-limitations.md). The AI agent’s scope is coding, enumerating feasible choices, and automated testing; humans make the solution and final decisions. Auditable time or code-attribution data is unavailable, so no contribution percentage is estimated.

12 个源码级技术问答见[技术问答](technical-qa.md)。本次没有执行外部子项目、远端设备配对、网络暴露或性能测试；7 项跳过测试应按仓库测试条件理解，不折算为通过。
See [technical Q&A](technical-qa.md) for 12 source-level questions. This review did not run external subprojects, pair remote devices, expose the network, or test performance. The 7 skipped tests are reported according to the test runner and are not counted as passes.
