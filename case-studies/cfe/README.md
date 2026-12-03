# Celestial Finance Engine（CFE）
# Celestial Finance Engine (CFE)

**领域：** 本地金融数据、账本与研究工作流。
**Focus:** Local financial data, ledger, and research workflows.

**源码访问：** GitHub 将 [CFE 仓库](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE)标记为私有（2026-12-03 核验）。本页是固定版本的脱敏源码审阅摘要，外部读者无法从公开 Portfolio 独立检查原始源码、私有运行日志或输入数据。审阅版本为 `6718ac45c202b9e5d4aa918f2563085a1c435cfb`。
**Source access:** GitHub marks the [CFE repository](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE) private (checked 2026-12-03). This page is a redacted source-review summary at a pinned revision; public Portfolio readers cannot independently inspect the source, private run logs, or input data. Reviewed revision: `6718ac45c202b9e5d4aa918f2563085a1c435cfb`.

## 问题与系统边界
## Problem and system boundary

CFE 将本地账户/现金/持仓记录、行情和历史数据、策略研究、回测以及可导出报告放在同一桌面应用中。研究功能使用隔离的数据与结果流程；实际交易预算固定为 0，不连接券商执行真实订单，也不声称产生可投资业绩。
CFE brings local account/cash/holding records, market and historical data, strategy research, backtests, and exportable reports into one desktop application. Research uses a separated data/result flow; the real-trading budget is fixed at zero, there is no broker order execution, and no investable performance is claimed.

## 架构图
## Architecture diagram

可单独查看：[架构图源文件](architecture.mmd)。
Standalone diagram source: [architecture.mmd](architecture.mmd).

```mermaid
flowchart LR
  U[用户 / User] --> UI[Electron 本地界面 / local UI]
  UI --> IPC[受限 IPC 与 stdio / bounded IPC and stdio]
  IPC --> APP[Python 应用服务 / application services]
  APP --> LEDGER[账户与事件账本 / accounts and event ledger]
  APP --> RESEARCH[研究入口 research.run]
  SRC[公开价格与用户声明数据 / public prices and user-declared data] --> STORE[(本地 SQLite 数据库 / local SQLite store)]
  LEDGER --> STORE
  RESEARCH --> PANEL[时间序列与截面 Panel]
  STORE --> PANEL
  PANEL --> STRAT[策略与回测 / strategies and backtest]
  STRAT --> TRIAL[试验登记、滚动切分、留出期 / trial registry, walk-forward, holdout]
  TRIAL --> GATE[结论状态与限制 / verdict and limits]
  GATE --> REPORT[JSON · CSV · HTML · Markdown 报告]
  REPORT --> UI
```

架构图刻画代码路径，不表示所有数据源已配置、行情许可已核验，或任何回测已经过独立复现。
The diagram shows code paths; it does not imply every data source is configured, data licenses are verified, or any backtest has been independently reproduced.

## 研究运行流程
## Research run flow

可单独查看：[研究流程图源文件](system-flow.mmd)。
Standalone flow source: [system-flow.mmd](system-flow.mmd).

```mermaid
sequenceDiagram
  participant U as 操作者 / Operator
  participant D as 本地数据仓库 / Local store
  participant R as 研究入口 / Research runner
  participant V as 验证层 / Validation
  participant H as 留出期登记 / Holdout registry
  participant O as 报告 / Report
  U->>D: 导入或选择数据，并保留来源/版本标签 / Import or select data with source/version labels
  R->>D: 构建截面与时序 Panel / Build cross-sectional and time-series panel
  R->>D: 登记策略、参数、数据版本与代码哈希 / Register strategy, parameters, data version, code hash
  R->>V: 训练期 purged walk-forward 与成本模型 / Training-period purged walk-forward and cost model
  opt 明确理由后请求一次留出期访问 / Explicitly request one holdout access with a reason
    R->>H: 记录解锁；重复解锁拒绝并留痕 / Record unlock; refuse and log repeated unlock
    R->>V: 运行未见留出期 / Evaluate unseen holdout
  end
  V->>R: PBO/DSR、折数、留出门槛与证据充分度 / PBO/DSR, folds, holdout gate, evidence sufficiency
  R->>O: 输出 SUPPORTED / NOT_SUPPORTED / INSUFFICIENT_TRIALS 及原因
  O-->>U: 展示报告、数据/代码摘要和边界 / Show report, data/code digests, and limits
```

`research.run` 是项目声明的唯一策略报告入口：先登记试验，再运行训练/滚动验证；访问留出区需要显式理由，并记录重复访问拒绝；样本家族不足或留出证据不完整时可返回 `INSUFFICIENT_TRIALS`。这些机制提高了审计和复现能力，但方法实现正确性、输入时点质量和统计解释仍需分别验证。
`research.run` is the project's declared sole strategy-reporting entry point: it registers a trial before training/rolling validation; holdout access requires an explicit reason and repeated access is logged as refused; insufficient trial families or incomplete holdout evidence can return `INSUFFICIENT_TRIALS`. These mechanisms improve auditability and reproducibility, while implementation correctness, input timing quality, and statistical interpretation still require separate validation.

## 可核验的结果与验证
## Verifiable results and verification

- 固定源码版本：`6718ac45c202b9e5d4aa918f2563085a1c435cfb`（2026-11-13）。2026-12-03 在该 checkout 上复跑：Python `pytest tests -q` 为 **505 passed**；Backtrader 输出 **1,594 条 `datetime.utcnow()` 弃用警告**。JavaScript `node --test apps/finance-ui/test/*.test.cjs` 为 **47 passed**。完整环境、命令和边界见[测试与可靠性记录](testing-and-reliability.md)。
- Fixed source revision: `6718ac45c202b9e5d4aa918f2563085a1c435cfb` (2026-11-13). Reruns on that checkout on 2026-12-03: Python `pytest tests -q` had **505 passed**; Backtrader emitted **1,594 `datetime.utcnow()` deprecation warnings**. JavaScript `node --test apps/finance-ui/test/*.test.cjs` had **47 passed**. See the [testing and reliability record](testing-and-reliability.md) for environment, commands, and limits.
- Pinned source revision: `6718ac45c202b9e5d4aa918f2563085a1c435cfb` (2026-11-13). Reruns on that checkout on 2026-12-03: Python `pytest tests -q` had **505 passed**; Backtrader emitted **1,594 `datetime.utcnow()` deprecation warnings**. JavaScript `node --test apps/finance-ui/test/*.test.cjs` had **47 passed**. See the [testing and reliability record](testing-and-reliability.md) for environment, commands, and limits.
- 全 A 因子记录的输入快照摘要为 `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`：5,579 只标的、12,881,071 条 bar、60 个月度截面、20 日前瞻期。结果含方向相反、弱信号和子集/全量差异；详细数值及限制见[研究证据](research-evidence.md)。
- The full-universe factor record uses data snapshot digest `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`: 5,579 instruments, 12,881,071 bars, 60 monthly cross-sections, and a 20-day forward horizon. It includes opposite directions, weak signals, and subset/full-universe differences; see the [research evidence](research-evidence.md) for values and caveats.
- 窄屏界面来自 `_evidence/round2/ui/backtests-narrow.png`，显示本地研究回测入口和未填入个人数据的默认参数；它证明界面曾运行，不证明研究结果有效。
- The narrow-screen UI is from `_evidence/round2/ui/backtests-narrow.png`. It shows the local research/backtest entry with default parameters and no personal data; it proves the UI ran, not that research results are valid.

![CFE 本地研究回测界面 / CFE local research and backtest UI](screenshot-research.png)

## 跨项目关联素材
## Cross-project supporting material

CFE 体现的是数值研究的试验登记、时间切分、数据/代码指纹与结论门控；[Celestial Drug Simulator](../drug-simulator/README.md) 关注来源适用性、缺失与不确定性；[CRI](../cri/README.md) 则描述隐私/资格筛选、研究任务路由和产物审计。三者可用于对照数据治理、失败表达和结果追溯的不同实现，但**没有共同数据流、共享审计链或已验证产品集成**。关联分析见[跨项目工程分析](../../CROSS-PROJECT-ENGINEERING-ANALYSIS.md)。
CFE demonstrates trial registration, temporal splits, data/code fingerprints, and verdict gating for numerical research; [Celestial Drug Simulator](../drug-simulator/README.md) focuses on source applicability, missingness, and uncertainty; [CRI](../cri/README.md) describes privacy/eligibility screening, research-task routing, and artifact audit. The three cases can be compared for different implementations of data governance, failure representation, and result traceability, but they have **no shared data flow, shared audit chain, or verified product integration**. See the [cross-project engineering analysis](../../CROSS-PROJECT-ENGINEERING-ANALYSIS.md).

## 个人贡献与披露边界
## Individual contribution and disclosure boundaries

候选人关于账号项目所有权/交付的陈述，以及 AI agent 仅按人工选定方向编码、枚举可行选择、运行自动化测试的授权边界，汇总于[个人贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。没有 CFE 专属的模块 owner、逐项审阅记录、工时/交付指标或独立作者映射，因此本页不把测试数量、提交数或因子覆盖数换算为个人贡献百分比。源码仓库为私有，页面仅披露必要的脱敏结构和验证摘要。
The candidate's account-level ownership/delivery statement and the authorization boundary that AI agents only code to human-selected direction, enumerate feasible options, and run automated tests are summarized in the [personal-contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md). CFE-specific module ownership, itemized review records, effort/delivery metrics, and independently verified author mapping are unavailable, so this page does not convert test counts, commit counts, or factor coverage into a personal-contribution percentage. The source repository is private; this page publishes only necessary redacted architecture and verification summaries.

详见[研究证据](research-evidence.md)、[测试与可靠性](testing-and-reliability.md)和[贡献记录](contribution.md)。
See [research evidence](research-evidence.md), [testing and reliability](testing-and-reliability.md), and the [contribution record](contribution.md).
