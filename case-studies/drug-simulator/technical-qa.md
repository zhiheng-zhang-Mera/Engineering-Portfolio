# 技术问答：Celestial Drug Simulator
# Technical Q&A: Celestial Drug Simulator

分析限定于提交 `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`。
This analysis is limited to revision `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`.

## 1. 来源如何进入结果报告？
## 1. How does source provenance enter the result report?

`report_model.py` 将来源信息、报告 schema、证据等级、适用性、不确定性及复核状态结构化写入本地 JSON。用户可以追溯结果来自什么资料。字段结构本身不能保证来源真实性，仍需维护者核验。
`report_model.py` writes source information, report schema, evidence grade, applicability, uncertainty, and review status into local JSON. Users can trace which references informed a result. The field structure itself cannot guarantee source authenticity; maintainers must still verify it.

## 2. 冲突或不适用资料如何处理？
## 2. How are conflicting or inapplicable references handled?

仿真路径校验药物配对证据覆盖及上下文适用性；缺口不会自动转换为“无相互作用”或预测值。报告保留证据缺失/复核状态。此次未对目录所有潜在冲突做完整外部文献复核。
The simulation path checks paired-drug evidence coverage and contextual applicability; a gap is not automatically converted to “no interaction” or a prediction. The report preserves missing-evidence/review status. This review did not perform a full external-literature audit of every possible catalog conflict.

## 3. 数值核计算什么？
## 3. What does the numerical kernel calculate?

`exposure.py` 以 `Regimen` 参数计算合成的一室静脉推注暴露曲线。它是代码定义的演示模型，不是经验证的真实药代动力学模型，也不自行推断药物相互作用。
`exposure.py` calculates a synthetic one-compartment IV-bolus exposure curve from `Regimen` parameters. It is a code-defined demonstration model, not a validated real pharmacokinetic model, and it does not infer drug interactions by itself.

## 4. 为什么把 Regimen 作为独立模型？
## 4. Why is Regimen a separate model?

方案输入和暴露计算被组织为显式、不可变的数据对象及计算边界，便于校验、复用并用测试固定输入输出。不可变性不会自动保证用户输入的医学安全。
Regimen inputs and exposure calculations use explicit immutable data objects and a calculation boundary, making them easier to validate, reuse, and test with fixed inputs and outputs. Immutability does not ensure medical safety of user inputs.

## 5. 输入校验覆盖哪些边界？
## 5. Which boundaries do input checks cover?

`simulation.py` 对条目数（最多 32）、路线、参数、方案结构及采样网格做软件边界校验。限值用于避免不受控或无效输入，不是临床最大剂量判断。
`simulation.py` checks software bounds for item count (up to 32), route, parameters, regimen structure, and sampling grid. These limits prevent uncontrolled or invalid inputs; they do not define a clinical maximum dose.

## 6. 不支持的给药路线如何显示？
## 6. How are unsupported administration routes represented?

校验/适用性路径拒绝未支持的路线或将其保留为不适用证据状态，不应从 IV 核外推出同等结果。具体反馈来自软件实现，不能当作临床替代建议。
Validation/applicability logic rejects unsupported routes or leaves them as inapplicable-evidence states. Equivalent results must not be extrapolated from the IV kernel. Software feedback is not a substitute for clinical advice.

## 7. 如何表达科学不确定性？
## 7. How is scientific uncertainty represented?

报告分开保留来源、证据等级、适用性、结构检查和不确定性；尚未验证的组合会落在缺口或 `HOLD_FOR_REVIEW`。这比单一确定分数更可追溯，但不能消除目录或模型误差。
Reports separately retain sources, evidence grades, applicability, structural checks, and uncertainty; unvalidated combinations remain gaps or `HOLD_FOR_REVIEW`. This is more traceable than a single certainty score but cannot eliminate catalog or model error.

## 8. 怎样避免缺失证据时仍产生相互作用预测？
## 8. How does the system avoid producing interaction predictions when evidence is missing?

配对覆盖在 `simulation.py` 中检查，结果进入报告模型；未找到可用直接证据时不生成该项预测。此行为由源码/自动化测试支持，不代表已证明所有可能的缺证路径均正确。
Paired coverage is checked in `simulation.py` and passed to the report model; a prediction is not generated when usable direct evidence is absent. Source and automated tests support this behavior, but do not prove every possible missing-evidence path is correct.

## 9. 报告如何保持 provenance？
## 9. How does the report preserve provenance?

本地 JSON 记录 schema 和 simulator 标识以及来源与评估元数据。schema `1.1` 与 simulator `0.3` 是报告版本字段，仓库没有据此声称应用发行版。
Local JSON records schema and simulator identifiers along with source and assessment metadata. Schema `1.1` and simulator `0.3` are report-version fields; they are not claimed as application releases.

## 10. 软件测试和科学验证如何区分？
## 10. How are software tests distinguished from scientific validation?

本次执行 109 个 Python 单元测试并启动桌面 UI，验证软件行为和启动路径。代码/报告明确区分更高等级模型验证；本次没有药理学、临床或患者安全验证。
This review ran 109 Python unit tests and started the desktop UI, verifying software behavior and the startup path. Code/reports distinguish higher-level model validation; no pharmacological, clinical, or patient-safety validation was performed.

## 11. 解剖渲染器是核心依赖吗？
## 11. Is the anatomy renderer a core dependency?

不是。Tk 主应用可运行，PySide6/WebView 是可选解剖展示路径；`src/web_anatomy.py` 对接该路径。Node 测试 `tests/web_anatomy.test.mjs` 本次未执行。
No. The main Tk application can run, while PySide6/WebView is an optional anatomy-rendering path connected by `src/web_anatomy.py`. The Node test `tests/web_anatomy.test.mjs` was not run here.

## 12. 上线/使用前还需要什么验证？
## 12. What else should be validated before release or use?

至少需要药理专业人员核对来源和适用性、明确模型假设并用参考数据验证公式、补齐冲突/边界样本测试、执行可选 WebView 测试和目标系统打包验证，再进行有合规流程的用户研究。当前项目只支持离线研究软件级结论。
At minimum, pharmacology professionals should review sources and applicability; model assumptions should be explicit and formulas checked against reference data; conflict/boundary tests, optional WebView tests, and target-system packaging should be completed before compliant user research. The current project supports only software-level conclusions for offline research.

## 13. 合成暴露曲线的公式与给药边界是什么？
## 13. What formula and dose-event boundary does the synthetic exposure curve use?

固定版本 `src/exposure.py` 的 `Regimen` 保存剂量 `D`、表观容积 `V`、半衰期 `h`、给药间隔 `τ` 和有限给药次数 `n`。对有限非负时间 `t`，令已发生给药次数 `m(t)=min(n, floor(t/τ)+1)`，则 `C(t)=(D/V) × Σ[k=0..m(t)-1] 2^(-(t-kτ)/h)`；给药边界计入新一剂。实现以有限几何级数闭式计算，时间复杂度不随 `n` 逐项累加。该式属于源码定义的合成一室静脉推注演示，不代表经药理验证的临床公式。
At the pinned revision, `src/exposure.py` stores dose `D`, apparent volume `V`, half-life `h`, interval `τ`, and finite dose count `n` in `Regimen`. For finite nonnegative time `t`, let the administered dose count be `m(t)=min(n, floor(t/τ)+1)`. Then `C(t)=(D/V) × Σ[k=0..m(t)-1] 2^(-(t-kτ)/h)`; a dose event includes the new dose. The implementation evaluates the finite geometric sum in closed form rather than summing each event, so runtime does not grow with `n`. This is a source-defined synthetic one-compartment IV-bolus demonstration, not a pharmacologically validated clinical formula.

边界测试明确采用给药后时点语义：`D=100 mg, V=10 L, h=4 h, τ=8 h, n=2` 时，`t=8 h` 得到 `12.5 mg/L`（包含第二次给药）；`t=8 h` 前极限约为 `2.5 mg/L`。单次给药 `t=h=4 h` 为 `5 mg/L`，两次给药后 `t=16 h` 为 `3.125 mg/L`。这些是公式实现测试向量，不是患者剂量建议或临床预测。
Boundary tests use post-dose semantics: with `D=100 mg, V=10 L, h=4 h, τ=8 h, n=2`, the value at `t=8 h` is `12.5 mg/L` (including dose two), while the limit just before `8 h` is about `2.5 mg/L`. A single dose at `t=h=4 h` yields `5 mg/L`; after two doses at `t=16 h`, it yields `3.125 mg/L`. These are implementation test vectors, not patient dosing advice or clinical predictions.

## 14. 显示采样是否保证保留峰值和所有给药边界？
## 14. Does display sampling guarantee every peak and dose boundary is retained?

不保证。`simulation.py` 将统一时间网格与给药时刻合并；若唯一采样点超过 2048，会按索引等距抽样至 2048 点。源码也明确标注，大方案的降采样可能遗漏给药边界点，不能用于寻找峰值。因此图表是有限分辨率的展示序列，不能据此宣称峰浓度、准确峰时或安全阈值。
No. `simulation.py` combines a uniform time grid with dose-event times. If unique sample points exceed 2048, it downsamples by evenly spaced indices to 2048 points. The source explicitly notes that a large regimen may lose dose-boundary points and that the display is not for peak finding. The chart is therefore a finite-resolution display series; it cannot support claims about peak concentration, exact peak timing, or safety thresholds.
