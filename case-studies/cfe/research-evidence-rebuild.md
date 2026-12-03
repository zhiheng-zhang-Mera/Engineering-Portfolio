# CFE `rebuild` 严格时点与因子研究记录
# CFE `rebuild` strict point-in-time and factor-research record

本页记录 CFE 私有仓库 `rebuild` 分支中的最新严格双时钟研究路径，源码固定于 [`6ff35096ce5626a76b5c6b07b313b258daed9a63`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/6ff35096ce5626a76b5c6b07b313b258daed9a63)。主线与旧 `research-quality` 快照仍按各自原有证据解释；旧全 A IC 数值没有用此路径重新计算。
This page records the latest strict dual-clock research path on the private CFE repository’s `rebuild` branch, pinned at [`6ff35096ce5626a76b5c6b07b313b258daed9a63`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/6ff35096ce5626a76b5c6b07b313b258daed9a63). Main and older `research-quality` snapshots retain their original evidence interpretation; the historical full-universe IC values were not recomputed through this path.

## 设计与数据时钟
## Design and data clocks

严格 PIT 是显式 opt-in 模式，要求固定历史证券池 ID、财务来源、成员来源、市场时区、session cutoff 和评估日。财务查询同时要求 `period <= effective_asof`、`published_at <= known_asof`、`vendor_available_at <= known_asof`、`known_at <= known_asof`，并固定一个来源；成员查询按 `effective_at` 和 `known_at` 双时钟过滤并固定成员数据来源。每个评估日的成员集合用于横截面和前瞻样本筛选，财务快照也逐日 as-of。缺少要求的来源、日期、时钟或成员记录时拒绝运行，不会静默改用 legacy。
Strict PIT is an explicit opt-in mode requiring a pinned historical-universe ID, financial source, membership source, market timezone, session cutoff, and evaluation dates. Financial queries require `period <= effective_asof`, `published_at <= known_asof`, `vendor_available_at <= known_asof`, and `known_at <= known_asof`, while pinning one source. Membership queries filter by the separate `effective_at` and `known_at` clocks and pin the membership-data source. Each date’s constituent set filters both cross-sections and forward samples, and financial snapshots are resolved as of each date. Missing required sources, dates, clocks, or member records cause refusal; the code does not silently use legacy data.

输出分别报告 PIT 财务时钟、历史成员时钟、日线 bar 时点、复权/公司行动四项质量维度。真实 bar 发布/可得时刻和完整公司行动、复权历史没有数据证明，因而即使双时钟字段覆盖完整，整体状态仍为 `EXPLORATORY_NOT_PIT_CERTIFIED`。旧 `ann_date` 不是供应商可得时钟，旧数据也不会自动升级。
Output reports four quality dimensions separately: PIT financial clocks, historical-membership clocks, daily-bar timing, and adjustment/corporate-action coverage. There is no evidence for real bar publication/availability times or complete corporate-action/adjustment history; therefore, even when dual-clock fields are covered, the overall status remains `EXPLORATORY_NOT_PIT_CERTIFIED`. Legacy `ann_date` is not a vendor-availability clock, and old data are not upgraded automatically.

## 严格时点研究流程图
## Strict point-in-time research flow

```mermaid
flowchart LR
  U[用户选择模式与行情库 / User selects mode and store] --> UI[研究页面校验窗口与 cutoff / UI validates window and cutoff]
  UI --> W[冻结因子族并提交命令 / Freeze family and dispatch command]
  W --> R[只读行情适配器 / Read-only market adapter]
  R --> S[(ResearchStore / SQLite)]
  S --> C{必需时点/覆盖可用? / Required clocks and coverage available?}
  C -->|是 / yes| F[逐评估日财务 as-of 快照 / Per-date financial as-of snapshot]
  C -->|是 / yes| M[逐评估日历史成员快照 / Per-date historical membership snapshot]
  C -->|否 / no| G[拒绝或不可判定 / Refusal or indeterminate]
  F --> P[Panel 按时钟构造截面 / Panel builds clock-filtered cross-sections]
  M --> P
  P --> E[逐期因子 IC / Per-period factor IC]
  E --> B[移动块 Bootstrap 与家族 BH / Moving-block bootstrap and family BH]
  B --> Q[分维质量状态 / Dimensioned quality status]
  Q --> X[结果 JSON、运行 ID 与摘要 / Result JSON, run ID, and digest]
  G --> Q
```

图中的日线时点和复权/公司行动仅作为质量维度展示；这些合成运行并没有历史市场数据来验证它们。最终状态保持 `EXPLORATORY_NOT_PIT_CERTIFIED`。
Daily-bar timing and adjustment/corporate-action coverage are shown as quality dimensions only; the synthetic run does not contain historical market data that would verify them. The final status remains `EXPLORATORY_NOT_PIT_CERTIFIED`.

## 合成运行与核验
## Synthetic run and verification

真实 CFE 桌面界面运行 ID `run_071231a16551e24270e30233` 使用 1,520 根合成日线、4 个合成标的和 380 个日期。19 个评估日覆盖 228/228 个所需财务字段单元、19 个成员快照（每快照 4 个成员）；财务与成员时钟为 `ENFORCED`，日线时点和复权为 `UNVERIFIED`，BH 校正已计算。结果文件 SHA-256 为 `F01659E78DFD2489B402A0881067BE142AD5D0CF6433CAE44C660A7A23949A63`。不披露合成因子 IC 值，不把它解释为真实市场表现。
Real CFE desktop run `run_071231a16551e24270e30233` used 1,520 synthetic daily bars, 4 synthetic instruments, and 380 dates. Nineteen evaluation dates covered 228/228 required financial cells and 19 membership snapshots (4 constituents each); financial and membership clocks were `ENFORCED`, daily-bar timing and adjustments were `UNVERIFIED`, and BH correction was computed. Result-file SHA-256 is `F01659E78DFD2489B402A0881067BE142AD5D0CF6433CAE44C660A7A23949A63`. No synthetic factor IC values are disclosed or interpreted as real-market performance.

2026-12-03 全量复核：CFE Python **547 passed**、Electron Node **55 passed**（PIT cutoff 专项 **8/8**）；Backtrader 仍有 1,594 条既存 `datetime.utcnow()` 弃用警告。CRI 官方 .NET 10.0.401 脚本 **165 passed**，CRI exporter Node 合同 **7/7**。CFE 源码/UI 改动提交为上述 SHA；CRI 研究导出功能固定于 [`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611)，位于 `rebuild` 分支。CRI 的候选发现输出需要手工导入 CFE；本地 API 提供可选状态/提交接缝，不共享数据库，也没有成功的真实 CRI 模型研究结果。本轮 GUI 成功冒烟未持久化为视频，正式 GUI 视频验收仍为 `NOT_RUN`。
Full rerun on 2026-12-03: CFE Python **547 passed**, Electron Node **55 passed** (PIT-cutoff subset **8/8**); Backtrader still emits 1,594 existing `datetime.utcnow()` deprecation warnings. CRI’s official .NET 10.0.401 script passed **165 tests**, and CRI exporter Node contracts passed **7/7**. CFE source/UI changes are pinned at the SHA above; CRI research-export functionality is pinned at [`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611) on `rebuild`. CRI candidate-discovery output requires manual import into CFE; the optional local API is a status/submission seam, not a shared database. No successful real CRI model-research run is established. This round’s successful GUI smoke was not retained as video, so formal GUI video acceptance remains `NOT_RUN`.

## 适用范围与边界
## Scope and limits

本实现证明的是可重复的研究编排、严格拒绝不完整输入、显式因子族冻结、统计校正与数据质量披露。它尚不证明 PIT 行情完整、幸存者偏差消除、公司行动复权正确、真实成本可执行、样本外稳定性、策略盈利或可投资性；不得据此宣称量化收益。
This implementation demonstrates reproducible research orchestration, refusal of incomplete inputs, explicit factor-family freezing, statistical correction, and data-quality disclosure. It does not establish complete PIT prices, survivor-bias removal, correct corporate-action adjustments, executable real costs, out-of-sample stability, strategy profitability, or investability; it does not support a return claim.

该 CFE 仓库为私有，公开读者无法独立检查源代码、行情库或原始运行文件。此页面为脱敏摘要，不等于第三方审计。Portfolio 作为通用个人介绍，不据此表达特定岗位专精或免试录用概率。
The CFE repository is private, so public readers cannot independently inspect its source, market database, or raw run files. This page is a redacted summary, not a third-party audit. The Portfolio remains a general personal introduction and does not use this evidence to signal role specialization or interview-free hiring probability.
