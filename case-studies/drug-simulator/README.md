# Celestial Drug Simulator

**领域：** 科学软件、证据追溯与桌面交互

**审阅提交：** [`a2d2be8151cc962228bb6e3d86ad1bcabe511e76`](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)

## 项目边界

这是离线研究工具，将本地药物资料、解剖区域参考、方案编辑和证据报告放在 Tk 桌面界面中。项目不是临床决策支持系统。合成的一室静脉推注暴露核与相互作用证据检查分离；缺少证据、上下文不匹配或未经验证的组合不会被曲线计算替代，而是保留缺口或人工复核状态。

## 架构与设计

- `src/app.py` 组合桌面工作区；`src/regimen_ui.py` 提供方案编辑。
- `src/exposure.py` 提供不可变 `Regimen` 和合成 IV bolus 数值核；`src/simulation.py` 校验参数、路线、数量与采样网格并检查配对证据。
- `src/report_model.py` 将本地来源、schema、适用性、证据等级、不确定性和复核状态写入 JSON 报告。
- 解剖资料和 `src/web_anatomy.py` 提供区域浏览；PySide6/WebView 是可选渲染依赖，核心 Tk 桌面可独立启动。

详见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程图](system-flow.mmd)。

## 可复核验证

- Windows / Python 3.14.3：`python -m unittest discover -s tests -v`，**109 项通过，0 失败，约 0.385 秒**。
- `python -m src.app` 启动并渲染工作区；见[真实运行截图](screenshot-runtime.png)。
- 报告模型标识为 schema `1.1`、simulator `0.3`；它们不是发行版标签。没有单独发布包版本。
- Node 测试 `tests/web_anatomy.test.mjs` 本次未运行；测试和启动均不证明药理或临床准确性。

## 贡献与限制

系统方向、交互与功能定义、最终取舍由人工负责；AI agent 仅用于编码、枚举可行选择、自动化测试。无可核验工时或逐任务归属数据，故不估算贡献百分比。详见[贡献记录](contribution.md)、[测试记录](testing-and-reliability.md)、[安全与限制](security-and-limitations.md)、[证据登记](evidence.md)和[技术问答](technical-qa.md)。
