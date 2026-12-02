# Codex Boss 证据登记

## 固定源码与版本

- 仓库：[zhiheng-zhang-Mera/Codex-Boss](https://github.com/zhiheng-zhang-Mera/Codex-Boss)
- 本地审查提交：[`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)
- 应用 package version：`1.0.0`；包管理器：pnpm `11.19.0`
- 验证环境：Windows；Node 与 Electron 依赖由该提交锁定文件安装；SQLite 使用 Node 实验性 SQLite 能力时出现运行时 warning。

## 源码审查范围

审阅了 Electron 主进程与 bootstrap module、renderer/preload 类型化桥、`MainCommander`、任务状态机、dispatch/task lifecycle IPC、Scheduler、runtime adapter/registry、provider session/view、StateStore/TaskLedger、TaskFinalizer、执行 gate 与相关测试配置。源代码的详细解释见[系统设计](system-design.md)、[设计决策](design-decisions.md)、[可靠性](testing-and-reliability.md)和[安全边界](security-and-limitations.md)。

## 本机命令与观测

| 检查 | 命令/行为 | 结果 |
|---|---|---|
| 类型检查 | `pnpm typecheck` | PASS（既有执行记录；三个 TypeScript project 均通过） |
| 构建 | `pnpm build` | PASS（既有执行记录；renderer 和 Electron 输出生成） |
| 单测复核 | `pnpm test --reporter=json --outputFile=...` | 本次：3,678 total，3,673 passed，5 failed；详见[失败分类](testing-and-reliability.md) |
| Electron smoke | native smoke mode，隔离 data root | PASS：rendererLoaded、nativeCompleted、completionVisible 均为 true；未开启 provider session |
| 截图 | smoke run 捕获，已目视复核 | [本地 smoke 截图](screenshot-smoke.png)，仅含本机 workspace 列表/完成状态，不含 provider 会话内容 |

此前同 SHA 的简要记录为 9 failed、2 skipped；本次复核为 5 failed、0 pending。旧运行的逐测试机器报告未保留，两个摘要不一致，故以本次可查询 JSON 逐项分类，同时保留旧摘要作历史差异说明。没有把失败移除或改写成通过。

本机单测结构化报告仅留在忽略的 source checkout 下作审查笔记，不发布原始运行日志或 source repo 的临时文件。

## 外部 CI

[GitHub Actions Desktop CI run 36492659490](https://github.com/zhiheng-zhang-Mera/Codex-Boss/actions/runs/36492659490) 为成功状态，运行提交为 `06d423c171cacf5cd7ab741616fa58e57b3003dd`。该提交和当前审查提交 `8df428e...` 不同，因此此 CI 只能作为相邻版本记录，不是本次固定 revision 的 CI 证据。

## 贡献记录

项目负责人定义的分工为：人工负责系统结构、UI、功能与交互体验；agent 在人工选定方案后负责编码、自动化测试、可行选择枚举、自验收与匿名换位验收，实际选项由人工决策。没有经核验的工时/加权交付数据，故不提供百分数。见[贡献说明](contribution.md)。

## 公开边界

本登记只描述对固定公开仓库提交的审查和本机验证。截图未开启外部会话；不表示用户 provider 登录成功或回答质量达到某标准。未运行的测试层、跨平台构建、完整历史验收、第三方 provider 兼容和真实工程任务复现均标为未验证。
