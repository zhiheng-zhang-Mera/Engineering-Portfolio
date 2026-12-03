# 研究证据与解释边界
# Research Evidence and Interpretation Boundaries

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
