# Codex Boss｜本地优先的 AI 执行控制台
# Codex Boss | Local-first AI execution console

**方向：** AI 系统工程、agent runtime 与桌面应用
**Focus:** AI systems engineering, agent runtime, and desktop applications

Codex Boss 关注一个实际工程问题：当多个网页 AI、API 与本地执行器共处一个工作台时，如何把“创建任务、调用执行通道、记录输出、验证结果、恢复失败”连成可审计工作流。它是 Windows/Electron 桌面控制台，任务和证据保存在本机；外部模型输出默认视为不可信输入。
Codex Boss addresses a practical engineering problem: how to connect task creation, execution-channel invocation, output capture, result verification, and failure recovery into an auditable workflow when multiple web AIs, APIs, and local executors share one workbench. It is a Windows/Electron desktop console; tasks and evidence are stored locally, and external-model output is treated as untrusted by default.

## 主要能力
## Main capabilities

- 在对话、工作任务和多模型评审路径间路由请求，并按复杂度编译任务计划。
- Routes requests across chat, work tasks, and multi-model review, compiling task plans according to complexity.
- 统一登记网页会话、Codex CLI、本机工具和 API runtime 的能力、健康状态与调用结果。
- Registers capabilities, health, and call results for web sessions, Codex CLI, local tools, and API runtimes.
- 以持久 task/run/artifact/evidence 记录区分“收到回答”和“经审阅、证据齐备的完成”。
- Uses durable task/run/artifact/evidence records to distinguish “a response was received” from “completion was reviewed and supported by evidence.”
- 用追加式事件、任务检查点、恢复调度和重试策略保留中断线索；无法安全重放的外部副作用交由人工协调。
- Append-only events, task checkpoints, recovery scheduling, and retry policies preserve interruption context; external side effects that are unsafe to replay require human reconciliation.
- 通过执行 gate、能力授权和证据复核保护高影响操作。当前实现仍有未完成边界，见[安全与限制](security-and-limitations.md)。
- Execution gates, capability authorization, and evidence review are intended to protect high-impact actions. Some boundaries remain incomplete; see [security and limitations](security-and-limitations.md).

## 系统如何协作
## How the system works

React/TypeScript renderer 只持有 preload 暴露的 `window.boss` 类型化方法。Electron 主进程注册分域 IPC handler，并组合状态存储、任务编排器、调度器和 runtime adapter。网页 provider 使用独立持久 session partition；Codex CLI 与 API adapter 使用各自运行边界。adapter 返回统一结果后，控制层保存 artifact 和状态，完成器再检查当前轮次、review、已提交 checkpoint 和证据争议。
The React/TypeScript renderer uses only typed methods exposed through preload as `window.boss`. The Electron main process registers domain-specific IPC handlers and composes state storage, task orchestration, scheduling, and runtime adapters. Web providers use separate persistent session partitions; Codex CLI and API adapters have their own runtime boundaries. After an adapter returns a normalized result, the control layer stores artifacts and state, and the finalizer checks the current round, review, committed checkpoints, and evidence disputes.

任务生命周期和实际边界见[系统设计](system-design.md)与[架构图](architecture.mmd)。主要取舍见[设计决策](design-decisions.md)，测试失败、恢复与剩余限制见[可靠性记录](testing-and-reliability.md)。
See [system design](system-design.md) and the [architecture diagram](architecture.mmd) for task lifecycle and actual boundaries. Key trade-offs are in [design decisions](design-decisions.md); test failures, recovery, and remaining limitations are in the [reliability record](testing-and-reliability.md).

## 验证摘要
## Verification summary

固定源码提交 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，package `1.0.0`，pnpm `11.19.0`。Windows 本机 `pnpm typecheck` 与 `pnpm build` 均通过。Native Electron smoke run 观察到 renderer 加载并完成一项本地任务，截图见下方。
Pinned source revision: [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080); package `1.0.0`; pnpm `11.19.0`. On Windows, `pnpm typecheck` and `pnpm build` both passed. A native Electron smoke run observed the renderer loading and a local task completing; see the screenshot below.

本轮完整单测复核共 3,678 项：3,673 通过、5 失败。此前保存的同提交摘要记录 9 项失败；两次结果不一致，最新失败断言及差异见[测试与可靠性](testing-and-reliability.md)。不能根据任何一次汇总声称全部测试通过。外部 CI 成功记录来自不同提交，不能替代固定提交结果。
The full unit-suite review in this round had 3,678 tests: 3,673 passed and 5 failed. An earlier same-revision summary recorded 9 failures; the results differ. See [testing and reliability](testing-and-reliability.md) for current failed assertions and the discrepancy. Neither summary supports claiming all tests passed. Successful external CI records are from a different commit and do not replace results for the pinned revision.

![Codex Boss 本机 Electron smoke 画面 / Codex Boss local Electron smoke screen](screenshot-smoke.png)

## 个人贡献与归属
## Personal contribution and attribution

项目资料称系统结构、UI、功能定义与人机交互由人工负责；AI agent 按人工选定方向编码、枚举可行方案并运行自动化测试。旧材料还把自验收/匿名换位验收归给 agent，与后来明确的授权边界有差异，尚无历史 session/审批证据解释。项目历史没有工时或加权交付记录，不推算个人贡献比例。详见[贡献说明](contribution.md)和[全局贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。
Project materials state that humans own system structure, UI, feature definition, and interaction. AI agents code to human-selected direction, enumerate feasible options, and run automated tests. Older materials also assign self/anonymous role-swapped acceptance to agents, conflicting with the later explicit authorization boundary; historical sessions/approvals to explain this are unavailable. No project time or weighted-deliverable audit exists, so no personal contribution share is inferred. See the [contribution statement](contribution.md) and [global contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md).

## 重要限制
## Important limitations

Smoke run 只证明应用可启动、renderer 可加载并显示本地完成状态；没有验证第三方登录、网页 DOM selector 持续兼容、模型回答质量或跨平台安装。安全审查还发现 execution gate 的能力授权器不是主流程默认注入配置，因此不能把它描述成覆盖所有 shell/文件/git/network 操作的统一强制边界。
The smoke run shows only that the application can start, load the renderer, and display local completion. It does not verify third-party login, continued compatibility of web DOM selectors, model-answer quality, or cross-platform installation. Security review also found that the execution gate’s capability authorizer is not injected by default in the main flow, so it cannot be described as a unified mandatory boundary covering all shell/file/git/network operations.

源码的 boundary inventory 将 `ExecutionGate` 与 execution-kind capability mapping 标为 `mapped`，表示该集成路径已纳入映射；但其注释同时说明接线通过 `ExecutionGateOptions.authorizer` 选择启用，而当前 `main.ts` 构造 `new ExecutionGate()` 未传该选项。因此“清单已映射”不等于“默认主流程已启用授权”。见[固定提交的边界清单](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44)、[默认构造点](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003)与[授权检查](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L106)。
The source boundary inventory marks `ExecutionGate` and execution-kind capability mapping as `mapped`, meaning the integration path is represented. Its comments also say wiring is opt-in through `ExecutionGateOptions.authorizer`, while the current `main.ts` constructs `new ExecutionGate()` without that option. “Mapped in the inventory” therefore does not mean “enabled in the default main flow.” See the [pinned boundary inventory](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44), [default construction site](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003), and [authorization check](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L106).

## 深入阅读
## Further reading

[系统设计](system-design.md) · [设计决策](design-decisions.md) · [测试与可靠性](testing-and-reliability.md) · [安全与限制](security-and-limitations.md) · [技术问答](technical-qa.md) · [证据登记](evidence.md)
[System design](system-design.md) · [Design decisions](design-decisions.md) · [Testing and reliability](testing-and-reliability.md) · [Security and limitations](security-and-limitations.md) · [Technical Q&A](technical-qa.md) · [Evidence register](evidence.md)

## 研究方法记录
## Research-method record

固定源码 revision 下的 Phase 0 Architecture Observatory 静态测量及其边界见[研究证据登记](evidence.md)。该案例是 Boss 项目中的源码分析记录，不是运行时依赖图、已发表论文或个人学术作者资格证明。
The Phase 0 Architecture Observatory static measurement and its limits at the pinned source revision are in the [research evidence register](evidence.md). This is a source-analysis record within the Boss project, not a runtime dependency graph, published paper, or proof of individual academic authorship.
