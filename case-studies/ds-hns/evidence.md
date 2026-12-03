# DS-Hns 证据登记
# DS-Hns evidence register

## 来源与架构
## Source and architecture

审阅固定版本 [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f)，应用版本 `1.0.0-alien-rebuild`，DSH package `0.1.5-rc.1`，Electron `43.4.0`。插件锁定版本均为 `1.0.0`，Health Scheduler `2.0.1`、Restart Supervisor `1.0.1` 除外。审阅覆盖 README 架构契约、runtime/UI 分离、插件 adapter 契约、安装/运行入口、单元测试和架构语法门。
Reviewed pinned revision [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f), application version `1.0.0-alien-rebuild`, DSH package `0.1.5-rc.1`, and Electron `43.4.0`. Plugin lock entries are version `1.0.0` except Health Scheduler `2.0.1` and Restart Supervisor `1.0.1`. Review covered the README architecture contract, runtime/UI separation, plugin-adapter contract, installer/run entry points, unit suite, and architecture syntax gate.

实现通过 instance-scoped IPC client 将独立纯 Node Runtime Host 与 Electron Desktop Client 分离。官方 DSH renderer 不接收自定义 preload、DOM 注入或导航 bridge。可选 Mega 功能在官方 UI 加载后挂载。Health Scheduler 观察状态并请求重启；Restart Supervisor 持有重启权，验证请求并协调安全边界、重启就绪及检查点连续性。
The implementation separates a detached plain Node Runtime Host from the Electron Desktop Client through an instance-scoped IPC client. The official DSH renderer receives no custom preload, DOM injection, or navigation bridge. Optional Mega features mount after the official UI loads. Health Scheduler observes and requests a restart; Restart Supervisor owns restart authority, validates requests, and coordinates the safe boundary, restart readiness, and checkpoint continuity.

## Windows 验证
## Windows verification

- `node ../scripts/check-syntax.cjs` 通过，检查 307/307 个源码文件。
- `node ../scripts/check-syntax.cjs` passed and checked 307/307 source files.
- Node.js `v24.14.0` 下运行既有 `npm test` 两次。每次共 2,125 项：2,122 通过、2 跳过、1 失败。`tests/unit/runtime-client-contract.test.js` 期待子 runtime 被杀后 in-flight 请求拒绝，该断言两次均失败。CI 固定使用 Node.js 22，因此本机 Node 24 结果不等同 CI 环境。
- Existing `npm test` was run twice on Node.js `v24.14.0`. Each run had 2,125 tests: 2,122 passed, 2 skipped, and 1 failed. `tests/unit/runtime-client-contract.test.js` expects an in-flight request to reject after the child runtime is killed; the assertion failed both times. CI pins Node.js 22, so this local Node 24 result is not equivalent to CI.
- `npm ci --ignore-scripts --prefer-offline` 安装依赖。audit 在解析依赖树中报告 14 项公告（含 3 项 critical）。安装未完成 Electron postinstall 下载。之后运行桌面入口时下载了 Electron binary 并启动 detached runtime；二进制版本为 43.4.0。
- `npm ci --ignore-scripts --prefer-offline` installed dependencies. Audit reported 14 advisories, including 3 critical, in the resolved tree. Installation did not complete the Electron postinstall download. Running the desktop entry later fetched the Electron binary and started the detached runtime; the binary was version 43.4.0.
- `npm run desktop:alien` 使用 `DSH_DISABLE_MEGA=1` 启动应用。桌面进程与 runtime-host 日志记录启动和插件初始化。新截图尝试捕获了无关的前台桌面，因此纳入的 `artifacts/qualification/visual/task5-home.png` 是既有资格验证截图，不声称是本次新截。其配套 `task5-ui-acceptance.md` 将证据标为构建阶段，并要求最终 clean-room 验收。
- `npm run desktop:alien` launched the app with `DSH_DISABLE_MEGA=1`. Desktop and runtime-host logs recorded startup and plugin initialization. A fresh screenshot attempt captured an unrelated foreground desktop, so `artifacts/qualification/visual/task5-home.png` is included as a previously recorded qualification screenshot, not a fresh capture from this run. Its companion `task5-ui-acceptance.md` labels the evidence construction-phase and requires final clean-room acceptance.

## 贡献说明
## Contribution statement

项目资料称系统结构、UI 调整、功能选择和交互设计由人工负责；按当前明确的 AI agent 边界，Agent 仅编码、枚举可行选项并运行自动化测试。该仓库的旧材料还把自验收/匿名视角审查列作 Agent 工作，未有历史授权/session 证据说明差异，不作为当前确认职责。没有可核验工时或加权交付数据，不提供贡献比例。见[贡献记录](contribution.md)及[全局贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。
Project materials say humans own system structure, UI changes, feature choices, and interaction design; under the current explicit AI-agent boundary, Agents only code, enumerate feasible choices, and run automated tests. Older repository materials also list self-acceptance/anonymous perspective review as Agent work; historical authorization/session evidence explaining this discrepancy is unavailable, so it is not treated as currently confirmed responsibility. No auditable time or weighted-deliverable data exists, so no contribution share is reported. See the [contribution statement](contribution.md) and [global contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md).

## CI 记录
## CI record

[Windows verify workflow](https://github.com/zhiheng-zhang-Mera/DS-Hns/actions/runs/40478293097) 在该固定版本成功。工作流固定 Node.js 22 并运行语法门、单元测试和架构测试。
The [Windows verify workflow](https://github.com/zhiheng-zhang-Mera/DS-Hns/actions/runs/40478293097) succeeded at this pinned revision. It pins Node.js 22 and runs the syntax gate, unit tests, and architecture tests.
