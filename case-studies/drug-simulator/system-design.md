# 系统设计
# System design

## 目标与边界
## Goals and boundaries

Celestial Drug Simulator 是本机优先的研究/资料浏览工具，把解剖区域参考、药物本地目录、方案编辑和结构化证据报告放在 Tk 桌面应用中。常规目录/方案分析使用本地数据；基因研究页另提供用户主动触发的固定公共来源刷新，会联网读取 CPIC / Mayo 资料并保存缓存。数值核是合成的一室静脉推注演示模型。它不提供临床决策，也不会把“没有资料”转换成药物相互作用预测。
Celestial Drug Simulator is a local-first research/reference-browsing tool that combines anatomical-region references, a local drug catalog, regimen editing, and structured evidence reports in a Tk desktop application. Routine catalog/regimen analysis uses local data; a separate user-triggered refresh in the PGx research view fetches fixed public CPIC/Mayo sources over the network and stores a local cache. Its numerical kernel is a synthetic one-compartment IV-bolus demonstration model. It does not provide clinical decisions or convert “no data” into a drug-interaction prediction.

## 主要组件
## Main components

- `src/app.py`：主窗口、页面组合与应用入口。
- `src/app.py`: Main window, page composition, and application entry point.
- `src/body_ui.py` 及相关数据：解剖/生理区域导航和本地参考资料。
- `src/body_ui.py` and related data: Anatomical/physiological region navigation and local references.
- `src/regimen_ui.py`：多药方案的交互编辑。
- `src/regimen_ui.py`: Interactive editing of multi-drug regimens.
- `src/exposure.py`：不可变 `Regimen` 输入和合成的一室 IV bolus 暴露计算核。
- `src/exposure.py`: Immutable `Regimen` input and a synthetic one-compartment IV-bolus exposure kernel.
- `src/simulation.py`：字段、剂量/参数/路线、药物数量与采样网格边界校验，检查配对证据覆盖，构建模拟结果。
- `src/simulation.py`: Validates fields, dose/parameters/route, drug count, and sampling-grid bounds; checks paired-evidence coverage and builds simulation results.
- `src/report_model.py`：将来源、schema、适用性、证据等级、不确定性和复核状态写进本地 JSON。
- `src/report_model.py`: Writes sources, schema, applicability, evidence grade, uncertainty, and review status to local JSON.
- `src/sources.py`、`src/pgx.py` 与 `src/pgx_dialog.py`：用户触发固定来源刷新，将 CPIC 数据及 Mayo 提取事实缓存至本机；通过快照校验后，PGx 模块仅计算声明范围内的条件化人群研究估算。
- `src/sources.py`, `src/pgx.py`, and `src/pgx_dialog.py`: A user-triggered refresh caches CPIC data and extracted Mayo facts locally; after snapshot checks, the PGx module only computes a conditional population research estimate within its declared domain.
- `data/catalog.json`：离线药物/资料目录。
- `data/catalog.json`: Offline drug/reference catalog.
- `src/web_anatomy.py`：可选解剖 Web 视图桥接；核心 Tk 界面不依赖可选 PySide6。
- `src/web_anatomy.py`: Optional bridge to the anatomical web view; the core Tk interface does not require optional PySide6.

## 计算与证据分离
## Separation of computation and evidence

数值暴露核只对其声明的输入和合成假设计算浓度曲线；它不代表真实人体药代动力学有效性。相互作用结果另由目录资料与适用性决定。缺少直接证据、来源冲突、不适用情境或未支持路线会进入缺口/`HOLD_FOR_REVIEW`，不能用计算曲线填补。报告保留来源与不确定性信息，以便用户追溯。
The numerical exposure kernel calculates concentration curves only for its declared inputs and synthetic assumptions; this does not establish validity for human pharmacokinetics. Interaction results are determined separately from catalog evidence and applicability. Missing direct evidence, conflicting sources, inapplicable contexts, or unsupported routes remain gaps / `HOLD_FOR_REVIEW` and are not filled by a calculated curve. Reports retain sources and uncertainty for traceability.

## 文件与运行边界
## File and runtime boundaries

本地 JSON 报告和数据都在用户运行环境处理。测试中的 GUI 启动只证明桌面启动与渲染路径可用；不等同于安装包测试、药理验证或患者场景验证。
Local JSON reports and data are processed in the user’s runtime environment. Launching the GUI during testing shows only that desktop startup and rendering work; it is not package testing, pharmacological validation, or patient-scenario validation.

来源刷新使用固定 URL、限制响应体大小、检查重定向 host，并拒绝超过 30 天或结构/摘要校验失败的来源快照；刷新失败不会静默回退到旧成功结果。资料状态仍含 `license_review: PENDING`，SHA-256 不认证上游来源。PGx 代码只覆盖 atomoxetine 口服、无合并用药、声明的体重/年龄范围与部分表型类别；它明示未验证临床预测，没有个体预测区间。以上是软件实现约束，不是适用患者的治疗建议。
Source refresh uses fixed URLs, caps response size, checks redirect hosts, and rejects snapshots older than 30 days or with invalid structure/digests; failed refreshes do not silently fall back to an older successful result. Source metadata still has `license_review: PENDING`, and SHA-256 does not authenticate upstream sources. PGx code is limited to oral atomoxetine, no concomitant medicines, declared weight/age ranges, and only some phenotype categories; it explicitly marks clinical prediction as unvalidated and provides no individual prediction interval. These are software implementation constraints, not treatment advice for any patient.
