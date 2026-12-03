# Utopia：Digital City 多设备工作台
# Utopia: Digital City multi-device workbench

**仓库版本：** `0.2.0`　**审阅源码：** [`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)　**运行时：** Node.js 24+
**Repository version:** `0.2.0`　**Reviewed source:** [`2ce57e0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)　**Runtime:** Node.js 24+

Utopia 是本地优先的多设备工作环境：Web 和 Android 控制端连接 City Gateway，参考节点执行受约束的工作；City 持有任务、设备与事件的权威状态。仓库还包含版本化契约、能力桥接和个人计算编排服务，不能只用 Gateway 示意全部实现。
Utopia is a local-first multi-device environment: Web and Android control clients connect to City Gateway, reference nodes execute constrained work, and City owns authoritative task, device, and event state. The repository also includes versioned contracts, a capability bridge, and personal-compute orchestration services, so a Gateway-only sketch would omit significant implementation.

## 真实架构
## Actual architecture

- **Gateway / City：** HTTP API、认证、配对与成员 session、任务/动作协调、事件流、服务探测和研究接口。默认只监听本机回环；外部连接需显式部署配置。
- **Gateway / City:** HTTP API, authentication, pairing/member sessions, task/action coordination, event streams, service probes, and research interfaces. It listens on loopback by default; external connections require explicit deployment configuration.
- **权威持久层：** 同步 `node:sqlite` 数据库；任务、节点、事件、动作、设备与 session 以 JSON 记录；事件序号单调追加。City 数据库不可用时拒绝以空状态启动。
- **Authoritative persistence:** A synchronous `node:sqlite` database stores tasks, nodes, events, actions, devices, and sessions as JSON records; event sequence numbers append monotonically. City refuses to start in an empty state when its database is unavailable.
- **参考节点：** 定期注册/心跳并领取任务、报告状态。通用演示任务经 Windows 文件系统 adapter 在工作目录创建和清理临时产物；远程操作要求 `shell:false`，限制输出/时限，并由节点回报收据。
- **Reference nodes:** Register/heartbeat periodically, claim tasks, and report status. Generic demo tasks create/clean temporary artifacts through a Windows filesystem adapter; remote operations require `shell:false`, bounded output/time, and node-reported receipts.
- **契约与策略：** `contracts/` 含版本化、可执行的协议/状态/策略；测试大量验证拒绝路径、权限不变量、幂等与重放语义。
- **Contracts and policy:** `contracts/` contains versioned, executable protocol/state/policy definitions; many tests verify rejection paths, authorization invariants, idempotency, and replay semantics.
- **客户端与附加服务：** `apps/` 包含 Web、Android、Rooms；`services/capability-bridge` 适配内容能力；`services/personal-compute-fabric` 负责工作负载、放置、执行、流控与恢复等 PCF 模块。
- **Clients and additional services:** `apps/` contains Web, Android, and Rooms; `services/capability-bridge` adapts content capabilities; `services/personal-compute-fabric` handles PCF modules for workloads, placement, execution, flow control, and recovery.

系统图见 [architecture.mmd](architecture.mmd)，任务数据流见 [system-flow.mmd](system-flow.mmd)；细节与取舍见[系统设计](system-design.md)和[设计决策](design-decisions.md)。
See [architecture.mmd](architecture.mmd) for the system diagram and [system-flow.mmd](system-flow.mmd) for task flow; details and trade-offs are in [system design](system-design.md) and [design decisions](design-decisions.md).

失败场景按已知机制、当前观察和待验证项逐项对照，见[可靠性矩阵](reliability-matrix.md)。
See the [reliability matrix](reliability-matrix.md) for a case-by-case comparison of known mechanisms, current observations, and unverified behavior.

## 验证结果
## Verification results

在 Windows、Node.js `v24.14.0` 下执行仓库现有 `npm test`：**2,042 通过、3 失败、12 跳过，共 2,057 项**。失败包含两项 capability bridge 输入/文档读取失败，以及一项 inventory 检查未解析 `yaml`；详见[证据登记](evidence.md)。本机 Gateway `/api/v0/health` 返回 HTTP 200、状态 `degraded`。Playwright Chromium 未安装，没有浏览器截图。锁文件依赖审计发现 `ws@8.18.3` 对应一项高危 advisory。
The repository’s existing `npm test` was run on Windows with Node.js `v24.14.0`: **2,042 passed, 3 failed, and 12 skipped, 2,057 total**. Failures include two capability-bridge input/document-read failures and one inventory check unable to resolve `yaml`; see the [evidence register](evidence.md). Local Gateway `/api/v0/health` returned HTTP 200 with status `degraded`. Playwright Chromium was not installed, so no browser screenshot was captured. Dependency audit of the lockfile found one high-severity advisory affecting `ws@8.18.3`.

仓库自带的 V0.2 最终验收报告记载：一台 Windows 主机和一台实体 Android 设备上的有限范围验收。该报告不是本次本机测试结果，也不代表普遍可靠性。
The repository’s V0.2 final acceptance report describes limited acceptance on one Windows host and one physical Android device. That report is not the result of the local tests in this review and does not establish general reliability.

## 成果与贡献
## Outcomes and contribution

本案例聚焦固定源码和现有证据可核验的系统设计、边界与测试事实。个人贡献与 AI agent 角色按“编码、可行选项枚举、自动化测试”记录；没有逐提交核验的量化归属，因此不虚构个人代码占比。详见[贡献说明](contribution.md)。
This case focuses on system-design, boundary, and test facts verifiable from pinned source and existing evidence. The AI-agent role is recorded as coding, feasible-option enumeration, and automated testing; without quantitative attribution verified commit by commit, no personal code-share percentage is invented. See the [contribution statement](contribution.md).

## 项目运行截图
## Runtime screenshot

本次只确认 Gateway API 健康响应。由于环境没有 Playwright 浏览器二进制，未取得可发布运行截图；不以架构图或设计 mockup 代替真实运行画面。
This review confirmed only the Gateway API health response. Because the environment lacked a Playwright browser binary, no publishable runtime screenshot was obtained; architecture diagrams or design mockups are not presented as real runtime captures.

## 进一步审阅
## Further review

[技术问答](technical-qa.md) · [测试与可靠性](testing-and-reliability.md) · [可靠性矩阵](reliability-matrix.md) · [安全与限制](security-and-limitations.md) · [证据登记](evidence.md)
[Technical Q&A](technical-qa.md) · [Testing and reliability](testing-and-reliability.md) · [Reliability matrix](reliability-matrix.md) · [Security and limitations](security-and-limitations.md) · [Evidence register](evidence.md)
