# Celestial Drug Simulator

**领域：** 科学软件、证据追溯与桌面交互

## 项目边界

这是离线研究工具，把本地药物资料、解剖区域参考、方案编辑和证据报告放在一个 Tk 桌面界面中。它不是临床决策支持系统；代码明确将缺证据、上下文不匹配和未经验证的组合预测保持为缺口或人工复核状态。

## 架构审查

- `src/app.py` 组合主窗口与工作区页面；`src/regimen_ui.py` 负责多药方案交互。
- `src/exposure.py` 将合成的单室静脉推注浓度核与 `Regimen` 数据模型隔离；`src/simulation.py` 校验方案、枚举成对资料覆盖并生成有界的离线报告。
- `src/report_model.py` 汇总本地来源、结构校验、适用性和不确定性；没有可适用的直接证据时不产生预测值。
- 解剖/生理资料及 `src/web_anatomy.py` 提供区域导航数据；可选嵌入式 Web 视图负责展示解剖资源。桌面 UI 仍可在未安装可选 PySide6 时运行。
- 当前合成核与证据模式分开。报告代码标注 schema `1.1`、simulator `0.3`；这些是报告模型标识，不是发行版标签。审查固定在 [源仓库提交 `a2d2be8`](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)。

## 可复核验证

- Windows 本地运行：Python 3.14.3；`python -m src.app` 启动桌面窗口并完成解剖视图渲染。窗口截图：[运行截图](screenshot-runtime.png)。
- 在该提交运行 `python -m unittest discover -s tests -v`：**109 tests，全部通过**（0.385 秒）。仓库还含一个 Node 测试文件；上述 Python 命令只覆盖 unittest 套件，不代表 Node/WebView 测试已运行。
- 无单独应用包管理器发行版本；可核验版本为 Git SHA、报告 schema 与 simulator 标识。未声称临床、性能或真实药物组合模型验证。

## 贡献与分工

此作品的系统结构、交互设计、UI 调整和功能定义归人工；AI agent 的授权范围是按人工选择的方案编码、自动化测试、枚举可行选择、自验收与匿名换位验收。报告中的技术审查、证据整理和文档编写属于本次组合审阅，不能当作原项目开发工时。

原始资料未提供按工时或提交数计量的人工/agent明细，因此不能推出工时百分比。按[项目所有者描述的 9 个责任域等权计数](../../CANDIDATE-REVIEWS.md#contribution-accounting)，4 项由人工定义/决策、5 项由 agent 执行，责任域口径为 **人工 44.4% / agent 55.6%**。这只表示职责覆盖数，不代表投入工时、代码行或开发成果占比；人类仍做最终方案选择。

详见[证据登记](evidence.md)、[架构图](architecture.mmd)与[技术审查问题](technical-qa.md)。

## 安全边界

项目 README 明确说明它是研究工具，不应作为医疗建议。这里记录的单元测试和 UI 启动不能证明药理准确性、临床适用性或患者安全。
