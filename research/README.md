# 研究作品集
# Research portfolio

本页按项目分列研究记录与工程证据。各案例使用自己的方法、数据和适用边界；跨领域案例不合并成金融结果，也不代表论文发表或同行评审。
This page lists research records and engineering evidence by project. Each case retains its own methods, data, and scope. Cross-domain cases are not aggregated into financial results and do not imply publication or peer review.

## 项目研究方法案例
## Project research-method cases

### DS-Hns：ECQ v37 论文修订证据包

固定公开源码版本的授权决策评估记录。challenge 与 external 均与 B2 基线结果相同；主要样本、逐组计数、重复输出和发表状态边界见[DS-Hns 研究证据](../case-studies/ds-hns/evidence.md)。
An authorization-decision evaluation at a pinned public source revision. Challenge and external results tie the B2 baseline; see the [DS-Hns research evidence](../case-studies/ds-hns/evidence.md) for sample counts, per-campaign metrics, rerun treatment, and publication-status limits.

### Codex Boss：Phase 0 Architecture Observatory

固定源码版本上的静态引用扫描研究记录，报告扫描范围、引用计数、重跑哈希和解析限制，不将源码引用边解释为运行时依赖。详见[Boss 研究证据](../case-studies/boss/evidence.md)。
A static-reference scanning record at a pinned source revision. It reports scan scope, reference counts, rerun hash, and parser limits without interpreting source-reference edges as runtime dependencies. See the [Boss research evidence](../case-studies/boss/evidence.md).

## 金融研究工程流程
## Financial research-engineering workflow

[Celestial Research Intelligence（CRI）](../case-studies/cri/README.md)可从已验证研究运行中导出带来源等级的候选文件；[Celestial Finance Engine（CFE）](../case-studies/cfe/README.md)支持人工导入、审阅、组合因子并运行时序评估。CFE `rebuild` 的严格 PIT 路径现按显式财务来源与证券池成员双时钟筛选数据；当前合成运行的结果仍标为 `EXPLORATORY_NOT_PIT_CERTIFIED`，实际市场数据的覆盖完整性、复权/公司行动与独立复现尚未证明。
[Celestial Research Intelligence (CRI)](../case-studies/cri/README.md) can export candidate files with source grades from validated research runs. [Celestial Finance Engine (CFE)](../case-studies/cfe/README.md) supports manual import, review, factor combination, and time-series evaluation. The strict PIT path on CFE `rebuild` now filters data using explicit financial-source and constituent-membership dual clocks; the current synthetic run remains `EXPLORATORY_NOT_PIT_CERTIFIED`. Coverage completeness on real market data, adjustment/corporate-action history, and independent reproduction remain unproven.

### 如何阅读
### How to read the evidence

- 先看每案固定源码 SHA、运行命令和原始项目记录，再看本页摘要。
- Start with each case’s pinned source SHA, reproduction command, and project record, then read this summary.
- “测试通过”只适用于列明的版本、环境与测试层；它不是有效性、可部署性或外部复核的替代。
- “Tests passed” applies only to the listed revision, environment, and test layer; it does not replace validity, deployability, or external review.
- 不存在可审计逐项贡献数据时，不从仓库所有权、提交数或运行结果推算个人贡献比例。
- Without auditable itemized contribution data, personal contribution shares are not inferred from repository ownership, commit counts, or run results.
- 发表、同行评审、金融表现和个人学术署名状态均以各自独立证据为准；未核实的保持未知。
- Publication, peer review, financial performance, and individual academic authorship each require separate evidence; unverified status remains unknown.
