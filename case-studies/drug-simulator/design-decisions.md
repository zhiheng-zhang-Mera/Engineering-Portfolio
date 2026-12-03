# 关键设计决策
# Key design decisions

| 问题<br>Question | 选择<br>Decision | 依据与代价<br>Rationale and trade-off |
|---|---|---|
| 如何展示缺乏相互作用证据？ | 明确呈现 evidence gap / `HOLD_FOR_REVIEW`，不生成预测值 | 降低用户把“未知”误读为“无风险”的可能；覆盖度受本地目录质量限制。 |
| How are missing interaction data represented? | Show an evidence gap / `HOLD_FOR_REVIEW`; do not generate a prediction. | Reduces the chance that “unknown” is mistaken for “no risk”; coverage depends on local-catalog quality. |
| 暴露演示与相互作用证据是否混算？ | 数值核和证据覆盖/报告路径分离 | 可解释每类结果的来源；数值曲线不能证明药物组合效果。 |
| Are exposure demonstrations mixed with interaction evidence? | Keep the numerical kernel separate from evidence coverage and reporting. | Makes the source of each result explainable; a numerical curve cannot prove a drug-combination effect. |
| 方案输入如何受限？ | 校验字段范围、路线、项目数量和采样网格 | 保持离线计算有界并拒绝错误输入；允许范围不是临床安全边界。 |
| How are regimen inputs bounded? | Validate field ranges, route, item count, and sampling grid. | Keeps offline computation bounded and rejects invalid input; allowed ranges are not clinical safety limits. |
| 如何表达报告可信程度？ | 保存来源、证据等级、适用性、不确定性和复核状态 | 保留可追溯上下文；元数据仍需人工核对原始来源。 |
| How is report confidence represented? | Retain source, evidence grade, applicability, uncertainty, and review status. | Preserves traceable context; metadata still requires human verification against original sources. |
| 解剖浏览是否必须有 WebView？ | WebView 为可选，Tk 核心仍可启动 | 降低必需依赖；不同运行环境的渲染体验可能不同。 |
| Is WebView required for anatomical browsing? | WebView is optional; the Tk core can still start. | Reduces required dependencies; rendering may vary across environments. |
| 如何处理潜在冲突资料？ | 不将冲突默认为确定预测；通过来源/适用性结构暴露限制 | 防止静默合并造成虚假确定性；本地资料冲突仍需人工审查。 |
| How are potentially conflicting references handled? | Do not silently turn conflicts into a definite prediction; expose limits through source/applicability structure. | Avoids false certainty from silent merging; local reference conflicts still need human review. |
| 离散给药事件如何计算？ | 对 `kτ ≤ t` 的有限给药事件使用闭式几何级数，给药时刻计入新剂量 | 避免逐事件累加；边界语义有测试向量，但公式仅是合成 IV 演示模型。 |
| How are discrete dose events calculated? | Use a closed-form finite geometric sum over events with `kτ ≤ t`, including the new dose at the event time. | Avoids per-event accumulation; boundary vectors are tested, but the formula remains a synthetic IV demonstration model. |
| 采样图如何处理超大时间网格？ | 超过 2048 个唯一时间点时按索引等距降采样 | 限制展示数据规模；可能丢失给药边界点，图表不用于峰值检测。 |
| How are very large display grids handled? | Downsample by evenly spaced indices when there are more than 2048 unique time points. | Bounds display-data size; dose boundaries may be lost, so charts are not for peak detection. |
| 报告哈希与版本号承担何种溯源责任？ | 输入与目录分别记录 SHA-256，并保留 schema/simulator 字段 | 有助于核对数据指纹；没有签名，也没有生成代码 commit/二进制哈希，故外部运行记录仍是复现依据。 |
| What provenance role do report hashes and version fields serve? | Record separate SHA-256 fingerprints for inputs and catalog plus schema/simulator fields. | Helps compare data fingerprints; without signatures or a generating-code commit/binary hash, external run records remain necessary for reproduction. |
| 公共资料何时联网更新？ | 仅由 PGx 页面用户点击刷新固定来源，保存校验后的本地快照 | 常规分析仍可用本机数据；刷新失败标为失败并拒绝失效快照，但上游来源和授权状态仍需人工审查。 |
| When are public sources refreshed? | Only when a user triggers refresh from the PGx view; fixed sources are saved as a validated local snapshot. | Routine analysis can still use local data; failed refreshes remain failures and stale snapshots are rejected, while upstream-source and licensing status still need human review. |
| PGx 估算如何避免外推未覆盖群体？ | 固定药物/路线、限定输入范围并拒绝未配置表型类别 | 让边界失败显式可见；通过测试不证明组均值参数可预测个体临床结果。 |
| How does the PGx estimate avoid extrapolating to uncovered groups? | Fix the drug/route, bound inputs, and reject unconfigured phenotype categories. | Makes domain failures explicit; passing tests do not show that group-mean parameters predict individual clinical outcomes. |

以上根据审阅提交 `a2d2be8151cc962228bb6e3d86ad1bcabe511e76` 的源码整理，不构成药理学设计认可。
These decisions are summarized from source at reviewed revision `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`; they are not an endorsement of the pharmacological design.
