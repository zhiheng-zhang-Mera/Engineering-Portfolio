# Codex Boss｜本地优先的 AI 执行控制台

**方向：** AI 系统工程、agent runtime 与桌面应用

Codex Boss 试图解决一个实际工程问题：当多个网页 AI、API 和本地执行器被放在同一工作台中时，如何把“创建任务、调用执行通道、记录输出、验证结果和恢复失败”串成可审计的工作流。它是 Windows/Electron 桌面控制台，任务和证据保存在本地；外部模型的输出默认视为不可信输入。

## 主要能力

- 在对话、工作任务和多模型评审路径之间路由请求；根据复杂度编译任务计划。
- 统一登记网页会话、Codex CLI、本机工具和 API runtime 的能力、健康状态与调用结果。
- 通过持久 task/run/artifact/evidence 记录区分“有回答”与“已审阅、证据齐备的完成”。
- 用追加式事件、任务检查点、恢复调度和重试策略保留中断线索；不能安全重放的外部副作用进入人工协调。
- 通过执行 gate、能力授权和证据复核保护高影响动作。当前实现仍有边界未完成，详见[安全与限制](security-and-limitations.md)。

## 系统如何协作

React/TypeScript renderer 只持有 preload 暴露的 `window.boss` 类型化方法。Electron 主进程注册分域 IPC handler，组合状态存储、任务编排器、调度器和 runtime adapter。网页 provider 使用独立持久 session partition；Codex CLI 与 API adapter 走各自的运行边界。adapter 返回统一结果后，由控制层保存 artifact 和状态，完成器再检查当前轮次、review、已提交 checkpoint 与证据争议。

任务生命周期和实际边界见[系统设计](system-design.md)与[架构图](architecture.mmd)。主要取舍列于[设计决策](design-decisions.md)，测试失败、恢复和剩余限制见[可靠性记录](testing-and-reliability.md)。

## 验证摘要

固定源码提交 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)，package `1.0.0`，pnpm `11.19.0`。Windows 本地 `pnpm typecheck`、`pnpm build` 均通过。Native Electron smoke run 观察到 renderer 加载并完成一项本地任务，截图见下方。

完整 unit run 在本轮复核为 3,678 tests：3,673 通过、5 失败。此前保存的同提交摘要记录为 9 失败；两次结果不一致，最新失败具体断言及差异见[测试与可靠性](testing-and-reliability.md)。不能据任一汇总宣称全部测试通过。外部 CI 成功记录来自不同提交，不替代固定提交上的本地结果。

![Codex Boss 本机 Electron smoke 画面](screenshot-smoke.png)

## 个人贡献与归属

按项目负责人说明，系统结构、UI、功能定义与人机交互由人工负责；agent 负责人工选定方案后的编码、自动化测试、可行方案枚举、自验收及匿名换位验收，实际方案选择由人工完成。项目历史没有工时或加权交付记录，因此不以职责类别数冒充个人贡献工时百分比。细节见[贡献说明](contribution.md)。

## 重要限制

Smoke run 只证明应用能启动、加载 renderer 并显示本地完成状态；没有验证第三方登录、网页 DOM selector 的持续兼容、模型回答质量或跨平台安装。当前安全审查还发现 execution gate 的能力授权器不是主流程默认注入配置，不能把它描述成覆盖所有 shell/文件/git/network 操作的统一强制边界。

## 深入阅读

[系统设计](system-design.md) · [设计决策](design-decisions.md) · [测试与可靠性](testing-and-reliability.md) · [安全与限制](security-and-limitations.md) · [技术问答](technical-qa.md) · [证据登记](evidence.md)
