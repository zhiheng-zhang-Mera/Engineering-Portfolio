# 研究证据与解释边界
# Research Evidence and Interpretation Boundaries

> 本页记录全 A 历史因子快照和早期 `research-quality`/`rebuild` 结果，相关 PIT 未接入陈述属于这些固定历史版本。严格双时钟路径现已进入更新后的 `rebuild`，见[最新研究记录](research-evidence-rebuild.md)；旧统计值未重算。
> This page records the historical full-universe snapshot and earlier `research-quality`/`rebuild` results; statements about PIT not being wired apply to those pinned historical revisions. A strict dual-clock path is now in the later `rebuild`; see the [latest research record](research-evidence-rebuild.md). Historical statistics were not recomputed.

## 固定全市场因子快照
## Pinned full-universe factor snapshot

源记录：CFE `docs/evidence/cfag-a/factor-ic-full-a.json` 与同目录 Markdown。数据摘要 `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`，代码摘要 `99bc0d176dc80c912411507d3a6df0aa805ed60b120fc099fb8efdd49baec680`；`limit=0`（全量），5,579 只标的，12,881,071 bars，60 个按月截面，持有前瞻期 20 日，日期范围 2021-11-17 至 2026-09-28。每行因子 IC 约基于 4,842–5,057 只标的。
Source record: CFE `docs/evidence/cfag-a/factor-ic-full-a.json` and its adjacent Markdown. Data digest `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`; code digest `99bc0d176dc80c912411507d3a6df0aa805ed60b120fc099fb8efdd49baec680`; `limit=0` (full universe), 5,579 instruments, 12,881,071 bars, 60 monthly cross-sections, 20-day forward horizon, and date range 2021-11-17 through 2026-09-28. Each factor IC row covers approximately 4,842–5,057 instruments.

| 因子 / Factor | 平均 Rank IC / Mean Rank IC | 原记录中的解读 / Reading in source record |
|---|---:|---|
| volatility | +0.0849 | 正向；未校正显著性 / Positive; significance unadjusted |
| liquidity | −0.0955 | 负向；未校正显著性 / Negative; significance unadjusted |
| size | −0.0681 | 负向；与 600 只子集强度不同 / Negative; differs from 600-name subset |
| bp | +0.0664 | 正向 / Positive |
| roe | −0.0618 | 负向，方向与常见先验不同 / Negative; differs from common prior |
| reversal | +0.0431 | 正向；子集版本符号相反 / Positive; subset version has opposite sign |
| momentum | −0.0298 | 弱负向；统计与分组检验需谨慎 / Weakly negative; interpret tests/groups cautiously |
| ep | +0.0068 | 接近零 / Near zero |

此表是历史记录的数值摘录，并非本轮重新下载/重新生成的统计结论；平均 IC 不等于策略收益、可交易 alpha、因果关系或未来表现。全量与 600 只子集在 reversal、size、roe 等因子上方向/强度不一致，说明样本覆盖会改变读数。
This table transcribes a historical record; the statistics were not freshly downloaded or regenerated in this review. Mean IC is not strategy return, tradable alpha, causality, or future performance. Full-universe and 600-name subset values differ in direction/strength for factors such as reversal, size, and ROE, showing that universe coverage changes the readings.

## 必须同时披露的限制
## Limitations that must accompany the results

## 研究证据质量增强分支
## Research-evidence quality enhancement branch

提交 `7a2aece3ac405f71960036ed68a6cf37dbaaf283` 增加了逐期 IC 保留、循环移动块自助法区间与双侧 p 值、同次运行可用因子的 BH q 值，以及机器可读的数据质量标签。数据层新增显式财务版本和历史成分股的双时钟导入/as-of 查询；旧公告日表没有被改写或自动升级。此提交仍在功能分支，统计实现与时点接口由本机合成样例/SQLite fixture 测试。
Commit `7a2aece3ac405f71960036ed68a6cf37dbaaf283` adds per-period IC retention, circular moving-block bootstrap intervals and two-sided p-values, BH q-values for available factors in a run, and machine-readable data-quality labels. The data layer adds explicit financial-vintage and historical-membership dual-clock ingestion/as-of queries; the legacy announcement-date table is neither rewritten nor promoted automatically. The commit remains on a feature branch, and the statistical implementation and temporal APIs were tested with local synthetic samples/SQLite fixtures.

## `rebuild`：可选 Rust 批处理后端
## `rebuild`: Optional Rust batch backend

`f391f3af86bc4abc65f29da307ca3afde43fedb1` 在研究 IC 路径增加可选的 Rust 子进程。Python 是默认实现；CLI 显式指定 `--rank-ic-engine rust` 后，Python 对齐多个日期/周期的截面并通过一次 JSON/stdio 调用批量计算，bootstrap 与 BH 仍在 Python 中执行。worker crate `0.1.0`、协议 `1`、Cargo lock 和源指纹进入记录。不存在/异常 worker 会触发 Python 回退；现有 Electron UI 和 IPC 未改动。
Commit `f391f3af86bc4abc65f29da307ca3afde43fedb1` adds an optional Rust subprocess to the research IC path. Python remains the default. With `--rank-ic-engine rust`, Python aligns cross-sections across dates/horizons and submits one JSON/stdio batch; bootstrap and BH remain in Python. The worker crate is `0.1.0`, protocol `1`, and Cargo lock/source fingerprint are recorded. Missing or failing workers fall back to Python; Electron UI and IPC were not changed.

本地合成基准（seed 1729，100 截面 × 5,000 项，3 次）最大绝对误差为 `0.0`；Python 中位 `0.7464s`，Rust 端到端批次（含启动与 JSON）中位 `0.4453s`，比值 `1.68×`。这只说明该合成 Rank IC 热点的差异，不表示全 A 研究脚本、回测或真实数据工作负载也提升 1.68×。详细逐次结果见[基准 JSON](evidence/rebuild-rank-ic-benchmark.json)。
The local synthetic benchmark (seed 1729, 100 cross-sections × 5,000 observations, 3 runs) had maximum absolute error `0.0`; Python median was `0.7464s`, versus `0.4453s` for the Rust end-to-end batch including startup and JSON, a `1.68×` ratio. This measures only this synthetic Rank IC hotspot; it does not imply a 1.68× improvement for the full-universe research script, backtests, or real-data workloads. See the [benchmark JSON](evidence/rebuild-rank-ic-benchmark.json) for each run.

本分支 Python 全套 515 项通过；Rust 单测 2 项通过；研究层 12 项通过，包含在本机实际调用 Rust worker 并比较 Python/Rust 的 IC 序列与衰减结果。测试不重跑全 A 历史统计，也不证明数据 PIT 完整性或策略预测有效性。见[脱敏运行记录](evidence/rebuild-2026-12-03.json)。
The branch passed all 515 Python tests and 2 Rust unit tests; 12 research tests passed, including an actual local Rust-worker run comparing Python/Rust IC series and decay. These tests did not recompute full-universe historical statistics and do not establish PIT completeness or predictive validity. See the [redacted run record](evidence/rebuild-2026-12-03.json).

以上方法**尚未应用到本页固定全 A 数值**：原快照没有新算出的区间、p/q 值或质量清单；全 A 脚本没有在本轮重跑。当前因子 Panel 仍读取旧财务数据，不会自动消费双时钟观察表；其 PIT 状态继续为未认证。功能分支测试摘要见[机器可读运行记录](evidence/research-quality-2026-12-03.json)。
These methods have **not been applied to the pinned full-universe values on this page**: the original snapshot has no newly computed intervals, p/q-values, or quality manifest, and the full-universe script was not rerun this round. The current factor Panel still reads legacy financial data and does not automatically consume the dual-clock observation tables; its PIT status remains uncertified. See the [machine-readable branch run record](evidence/research-quality-2026-12-03.json).

- 原数据记录注明非 point-in-time（PIT），行业分类为静态，复权因子与价格来自同一数据源；因此无法排除时点偏差、行业变化和来源相关偏差。
- The source record states that data are not point-in-time (PIT), industry classification is static, and adjustment factors and prices come from the same source; timing, industry-change, and source-correlated bias therefore remain possible.
- 该因子快照未做 PBO、Deflated Sharpe Ratio（DSR）或 Benjamini–Hochberg 多重检验校正；表内 t-stat 不可单独视作校正后显著性。
- The factor snapshot did not apply PBO, Deflated Sharpe Ratio (DSR), or Benjamini–Hochberg multiple-testing correction; its t-statistics alone are not adjusted significance.
- 八个单因子 IC 不构成组合策略测试；CFE 交付记录中的 `DIVIDEND_GROWTH_TOP_N` 判定为 `NOT_SUPPORTED`，应保留这一负面结果。
- Eight single-factor IC tests do not constitute a portfolio-strategy test; CFE's delivery record marks `DIVIDEND_GROWTH_TOP_N` as `NOT_SUPPORTED`, and that negative result should remain visible.
- 研究模块另有 purged walk-forward、PBO/DSR、留出期门控和 BH 实现，但“代码存在/单测通过”不表示这些方法已用于上述 IC 快照或已被外部审计。
- The research module separately implements purged walk-forward, PBO/DSR, a holdout gate, and BH, but code presence/unit-test success does not mean these methods were applied to the IC snapshot or externally audited.

因此，这组材料最适合证明数据规模处理、实验登记、反前视意识、负结果留存和报告边界；它不足以支持盈利性、实盘能力或稳健预测能力的主张。
This material best supports claims about data-scale handling, experiment registration, look-ahead awareness, retention of negative results, and reporting boundaries; it does not support profitability, live-trading ability, or robust predictive-power claims.
