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

## 研究记录：ECQ v37 论文修订证据包
## Research record: ECQ v37 paper-revision evidence package

本节描述固定源码提交 [`d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f) 下的项目研究记录。可核对入口包括 [ECQ v37 说明](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/artifacts/paper-revision/ecq-v37/README.md)、[机器可读结果](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/artifacts/paper-revision/ecq-v37/RESULTS.json)与[冻结方法清单](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/docs/paper-material/revision-v37/FREEZE.json)。方法冻结提交为 `58d9f19808e3b009f8b19dc86ff6aa1f750e01f1`，成本口径另固定于 `65ae0b25f75c9d3dc1e7de97b3a8c69b83917141`。
This section records project research at pinned source revision [`d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f). Verifiable entry points are the [ECQ v37 overview](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/artifacts/paper-revision/ecq-v37/README.md), [machine-readable results](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/artifacts/paper-revision/ecq-v37/RESULTS.json), and [frozen-method manifest](https://github.com/zhiheng-zhang-Mera/DS-Hns/blob/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f/docs/paper-material/revision-v37/FREEZE.json). The method freeze is `58d9f19808e3b009f8b19dc86ff6aa1f750e01f1`; the cost definition is separately pinned at `65ae0b25f75c9d3dc1e7de97b3a8c69b83917141`.

**challenge-v2：** 900 个案例、60 个簇、3,600 个输出；授权准确率 900/900，误授权 0/780，误拒绝 0/60，0 次失败；结果与 B2 基线相同。
**Challenge-v2:** 900 cases, 60 clusters, and 3,600 outputs; authorization accuracy 900/900, false authorizations 0/780, false rejections 0/60, and zero failures; the result ties the B2 baseline.

**external-v2：** 240 个案例、40 次 CI 源运行、40 个原始案例与 200 个变换，共 960 个输出；准确率 240/240，误授权 0/200，误拒绝 0/20，0 次失败；结果与 B2 基线相同。
**External-v2:** 240 cases, 40 CI source runs, 40 originals and 200 transformations, with 960 outputs; accuracy 240/240, false authorizations 0/200, false rejections 0/20, and zero failures; the result ties the B2 baseline.

**ablation-v2：** 900 个案例、60 个基础簇、8 个家族移除，共 7,200 个方法输出；这是组件移除实验，与 challenge 重用基础案例，不合并成独立样本。
**Ablation-v2:** 900 cases, 60 base clusters, 8 family removals, and 7,200 method outputs; this component-removal experiment reuses challenge base cases and is not pooled as independent samples.

V1/V2 对应执行间有 11,760 个语义输出一致；这是成对重跑的一致性检查，不是 11,760 次独立观察。V2 结果文件另含 12 个历史辅助输出，不计入上述主要分母。原始归档 SHA-256：challenge `6bb38dfc32cff142348e266bfd286d4edef931ea7d085bb9726ae7e2d9bc4dc7`；external `3964e892ab805443dbf3e773dbaed5ee7bac82d1efb6aa2948a10f0376bf3cc9`；ablation `e5bcde103d51781dd0d23d4e4694cab8bb12d1c3d2215fb89225c485e787af93`。
Across corresponding V1/V2 executions, 11,760 semantic outputs agree; this is a paired-rerun consistency check, not 11,760 independent observations. The V2 results file also contains 12 historical auxiliary outputs outside the primary denominators above. Raw archive SHA-256 values: challenge `6bb38dfc32cff142348e266bfd286d4edef931ea7d085bb9726ae7e2d9bc4dc7`; external `3964e892ab805443dbf3e773dbaed5ee7bac82d1efb6aa2948a10f0376bf3cc9`; ablation `e5bcde103d51781dd0d23d4e4694cab8bb12d1c3d2215fb89225c485e787af93`.

复现入口是固定提交 README 中的 verifier 命令：`python scripts/ecq/verify-campaign.py --campaign artifacts/paper-revision/ecq-v37/challenge-v2 --freeze docs/paper-material/revision-v37/FREEZE.json`。结果仅支持该固定方法、样本与冻结输入下的项目内授权判定评估；challenge/external 与 B2 打平，不支持优于该基线或其他基线的主张，也不外推到金融因子、收益或因果效果。
The reproduction entry is the verifier command in the pinned README: `python scripts/ecq/verify-campaign.py --campaign artifacts/paper-revision/ecq-v37/challenge-v2 --freeze docs/paper-material/revision-v37/FREEZE.json`. Results support only the project authorization-decision evaluation under this frozen method, sample, and inputs. Challenge/external tie B2, so they do not support a superiority claim over that or other baselines and do not generalize to financial factors, returns, or causal effects.

现有固定材料没有 DOI、期刊/会议接收证明或同行评审记录，因此本页称为“项目研究记录/论文修订证据包”，不能证明已发表论文或个人论文作者身份。材料也未提供可审计的逐项贡献权重；不据此计算个人贡献比例。
The pinned materials contain no DOI, journal/conference acceptance proof, or peer-review record. This is therefore a “project research record / paper-revision evidence package,” not evidence of a published paper or individual authorship. The materials also provide no auditable itemized contribution weights, so no personal-contribution percentage is inferred.
