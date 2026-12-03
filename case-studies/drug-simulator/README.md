# Celestial Drug Simulator
# Celestial Drug Simulator

**领域：** 科学软件、证据追溯与桌面交互
**Focus:** Scientific software, evidence provenance, and desktop interaction
**审阅提交：** [`a2d2be8151cc962228bb6e3d86ad1bcabe511e76`](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)
**Reviewed revision:** [`a2d2be8151cc962228bb6e3d86ad1bcabe511e76`](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)

## 项目边界
## Project scope

这是本机优先研究工具，将本地药物资料、解剖区域参考、方案编辑和证据报告放在 Tk 桌面界面中。基因研究页提供用户主动触发的 CPIC/Mayo 公共资料联网刷新并保存本机快照。项目不是临床决策支持系统。合成的一室静脉推注暴露核与相互作用证据检查分离；缺少证据、上下文不匹配或未经验证的组合不会被曲线计算替代，而是保留缺口或人工复核状态。
This is a local-first research tool that brings local drug references, anatomical-region references, regimen editing, and evidence reports into a Tk desktop interface. The PGx research view offers a user-triggered network refresh of public CPIC/Mayo sources and stores a local snapshot. The project is not a clinical decision-support system. Its synthetic one-compartment IV-bolus exposure kernel is separate from interaction-evidence checks; missing evidence, mismatched contexts, or unvalidated combinations remain gaps or require review rather than being replaced by a calculated curve.

## 架构与设计
## Architecture and design

- `src/app.py` 组合桌面工作区；`src/regimen_ui.py` 提供方案编辑。
- `src/app.py` composes the desktop workspace; `src/regimen_ui.py` provides regimen editing.
- `src/exposure.py` 提供不可变 `Regimen` 和合成 IV bolus 数值核；`src/simulation.py` 校验参数、路线、数量与采样网格并检查配对证据。
- `src/exposure.py` provides an immutable `Regimen` and a synthetic IV-bolus numerical kernel; `src/simulation.py` validates parameters, routes, item counts, and sampling grids and checks paired evidence.
- 数值核在给药时刻计入新剂量；显示采样上限为 2048 点，超限降采样可能漏掉给药边界，不用于峰值检测。详见[技术问答](technical-qa.md)。
- The numerical kernel includes the new dose at a dose event. Display sampling is capped at 2048 points; downsampling may omit dose boundaries and is not for peak detection. See [technical Q&A](technical-qa.md).
- 结果对象记录输入和本地目录的 SHA-256 指纹，但未记录生成代码提交/二进制哈希，也不对结果签名；版本与哈希的审计边界见[技术问答](technical-qa.md)。
- The result object records SHA-256 fingerprints of inputs and the local catalog, but omits the generating code commit/binary hash and does not sign the result; see [technical Q&A](technical-qa.md) for provenance limits.
- `src/report_model.py` 将本地来源、schema、适用性、证据等级、不确定性和复核状态写入 JSON 报告。
- `src/report_model.py` writes local sources, schema, applicability, evidence grade, uncertainty, and review status into JSON reports.
- 解剖资料和 `src/web_anatomy.py` 提供区域浏览；PySide6/WebView 是可选渲染依赖，核心 Tk 桌面可独立启动。
- Anatomical references and `src/web_anatomy.py` provide region browsing; PySide6/WebView is an optional rendering dependency, and the core Tk desktop can launch independently.

详见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程图](system-flow.mmd)。
See [system design](system-design.md), [key decisions](design-decisions.md), the [architecture diagram](architecture.mmd), and the [system-flow diagram](system-flow.mmd).

## 可复核验证
## Reproducible verification

- Windows / Python 3.14.3：`python -m unittest discover -s tests -v`，**109 项通过，0 失败，约 0.385 秒**。
- Windows / Python 3.14.3: `python -m unittest discover -s tests -v`; **109 passed, 0 failed, about 0.385 seconds**.
- `python -m src.app` 启动并渲染工作区；见[真实运行截图](screenshot-runtime.png)。
- `python -m src.app` launched and rendered the workspace; see the [actual runtime screenshot](screenshot-runtime.png).
- 报告模型标识为 schema `1.1`、simulator `0.3`；它们不是发行版标签。没有单独发布包版本。
- The report model identifies schema `1.1` and simulator `0.3`; these are not release labels. There is no separate package release version.
- Node 测试 `tests/web_anatomy.test.mjs` 本次未运行；测试和启动均不证明药理或临床准确性。
- The Node test `tests/web_anatomy.test.mjs` was not run here; tests and startup do not establish pharmacological or clinical accuracy.

## 贡献与限制
## Contribution and limitations

系统方向、交互与功能定义、最终取舍由人工负责；AI agent 仅用于编码、枚举可行选择、自动化测试。无可核验工时或逐任务归属数据，故不估算贡献百分比。详见[贡献记录](contribution.md)、[测试记录](testing-and-reliability.md)、[安全与限制](security-and-limitations.md)、[证据登记](evidence.md)和[技术问答](technical-qa.md)。
Humans own system direction, interaction and feature definition, and final trade-offs. The AI agent is limited to coding, enumerating feasible choices, and automated testing. Auditable time or task-level attribution data is unavailable, so no contribution percentage is estimated. See the [contribution record](contribution.md), [test record](testing-and-reliability.md), [security and limitations](security-and-limitations.md), [evidence register](evidence.md), and [technical Q&A](technical-qa.md).
