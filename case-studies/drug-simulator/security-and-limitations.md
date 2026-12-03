# 安全、科学与适用性限制
# Safety, science, and applicability limitations

## 产品用途
## Intended use

本项目是离线研究工具，不是医疗器械或临床决策支持。不得将演示曲线用于选药、剂量调整或患者管理。界面和报告中的示例状态不是患者数据，也不提供医学建议。
This project is an offline research tool, not a medical device or clinical decision-support system. Demonstration curves must not be used for drug selection, dose adjustment, or patient management. Example states in the UI and reports are not patient data and do not constitute medical advice.

## 输入与证据限制
## Input and evidence limitations

- 合成一室静脉推注模型只说明代码按给定公式运行，不证明真实人体药代动力学。
- The synthetic one-compartment IV-bolus model shows only that code runs a specified formula; it does not establish human pharmacokinetics.
- 路线、参数和药物数量校验是软件输入边界，不是安全剂量或临床禁忌判定。
- Route, parameter, and drug-count validation are software input boundaries, not safe-dose or clinical-contraindication determinations.
- 缺乏直接证据、来源不匹配或未支持上下文时保留缺口或人工复核状态；不得据此推断不存在相互作用。
- Missing direct evidence, mismatched sources, or unsupported contexts remain gaps or require human review; they must not be interpreted as proof that no interaction exists.
- 数据来源、适用性和不确定性元数据仍需由合格人员核验和维护；本次未作系统药理学验证。
- Data sources, applicability, and uncertainty metadata still require qualified review and maintenance; no systematic pharmacological validation was performed here.

## 软件安全与验证限制
## Software safety and verification limits

本次运行和单元测试为本地验证；没有测试恶意导入内容、外部服务、分发安装包或临床用户流程。可选 WebView 是额外渲染路径，相关 Node 测试本次未运行。截图显示空工作区，不应解读成完整流程演示。
The run and unit tests were local verification; malicious imports, external services, distributed packages, and clinical user workflows were not tested. Optional WebView is an additional rendering path, and its Node tests were not run. The screenshot shows an empty workspace and should not be interpreted as a complete workflow demonstration.
