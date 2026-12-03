# Celestial Finance Engine（CFE）
# Celestial Finance Engine (CFE)

**领域：** 本地金融数据、账本与研究工作流。
**Focus:** Local financial data, ledger, and research workflows.

**源码访问：** GitHub 将 [CFE 仓库](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE)标记为私有（2026-12-03 核验）。本页是固定版本的脱敏源码审阅摘要，外部读者无法从公开 Portfolio 独立检查原始源码、私有运行日志或输入数据。既有主线审阅基线为 `6718ac45c202b9e5d4aa918f2563085a1c435cfb`；研究质量分支为 `feature/research-quality-20261203`（`7a2aece3ac405f71960036ed68a6cf37dbaaf283`）；`rebuild` Rust 批处理基线为 `f391f3af86bc4abc65f29da307ca3afde43fedb1`。最新接入 CRI 候选流程的提交为 [`f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc)，仍位于 `rebuild` 分支，未合入 `main`。
**Source access:** GitHub marks the [CFE repository](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE) private (checked 2026-12-03). This page is a redacted source-review summary at pinned revisions; public Portfolio readers cannot independently inspect the source, private run logs, or input data. The prior main-branch review baseline is `6718ac45c202b9e5d4aa918f2563085a1c435cfb`; the research-quality branch is `feature/research-quality-20261203` (`7a2aece3ac405f71960036ed68a6cf37dbaaf283`); the Rust-batch baseline on `rebuild` is `f391f3af86bc4abc65f29da307ca3afde43fedb1`. The latest CRI-candidate integration is [`f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc), still on `rebuild` and not merged into `main`.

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
  STORE --> Q[数据版本、来源与质量标签 / data version, sources, quality labels]
  PITFIN[(显式财务版本：公告/供应商/已知时点 / explicit financial vintages)] --> PIT[双时钟 as-of API]
  PITMEM[(历史成分观察：有效/已知时点 / historical membership observations)] --> PIT
  PIT -. 当前 IC Panel 尚未自动读取 / not auto-loaded into current IC Panel .-> PANEL
  LEDGER --> STORE
  RESEARCH --> PANEL[时间序列与截面 Panel]
  STORE --> PANEL
  PANEL --> STRAT[策略与回测 / strategies and backtest]
  STRAT --> TRIAL[试验登记、滚动切分、留出期 / trial registry, walk-forward, holdout]
  TRIAL --> GATE[结论状态与限制 / verdict and limits]
  GATE --> REPORT[JSON · CSV · HTML · Markdown 报告]
  PANEL --> IC[逐期 Rank IC]
  IC -->|显式选择 --rank-ic-engine rust| RUST[Rust 批处理 worker / JSON over stdio]
  RUST -->|Rank IC 与协议版本 / IC results and protocol version| IC
  IC --> BOOT[循环移动块自助法：区间与 p 值 / moving-block bootstrap: CI and p-value]
  BOOT --> BH[Benjamini–Hochberg q 值]
  BOOT --> ICR[因子 IC 诊断 JSON]
  BH --> ICR
  Q --> ICR
  REPORT --> UI
  CRI[CRI 本机研究 / local CRI research] -->|人工整理公开来源候选 / manually curate cited candidate| FILE[factor-candidates.v1 JSON]
  FILE -->|用户选择文件导入 / user-selected file import| UI
  UI -->|候选摘要校验、PROPOSED 审核 / digest check and PROPOSED review| FACTORS[(本地因子候选与组合表 / local factor registry and combinations)]
  FACTORS -->|known_at keyed series / 时点序列| COMBO[多因子横截面评估 / multi-factor cross-sectional evaluation]
  UI -. 可选固定回环 HTTP / optional fixed loopback HTTP .-> CRI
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
  participant IC as 因子 IC 诊断 / Factor-IC diagnostic
  participant RS as 可选 Rust worker / Optional Rust worker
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
  opt 独立的因子 IC 诊断脚本 / Separate factor-IC diagnostic script
    U->>IC: 指定样本、持有期和输出路径 / Set sample, horizon, and output path
    IC->>D: 读取 bars、旧财务公告行与数据质量状态 / Read bars, legacy announcement rows, and quality status
    D-->>IC: 数据版本、来源统计与非认证标签 / Data version, source counts, and non-certified labels
    opt 显式选择 Rust 后端；一次批量进程调用 / Explicit Rust backend; one batched process call
      IC->>RS: JSON/stdio：已对齐的多日期、多周期截面 / JSON/stdio: aligned cross-sections for dates and horizons
      RS-->>IC: Rank IC 列表、协议与 worker 版本 / Rank IC results, protocol, and worker version
    end
    IC->>V: 逐期计算 Rank IC 并执行块自助法 / Compute per-period Rank IC and block bootstrap
    V-->>IC: 区间与双侧 p 值 / Interval and two-sided p-value
    IC->>V: 对可用因子 p 值执行 BH / Apply BH to available factor p-values
    V-->>IC: q 值与显著性标签 / q-values and evidence labels
    IC-->>U: IC 序列、哈希、参数和质量摘要 JSON / JSON with IC series, hashes, parameters, and quality summary
  end
```

`research.run` 是项目声明的唯一策略报告入口：先登记试验，再运行训练/滚动验证；访问留出区需要显式理由，并记录重复访问拒绝；样本家族不足或留出证据不完整时可返回 `INSUFFICIENT_TRIALS`。这些机制提高了审计和复现能力，但方法实现正确性、输入时点质量和统计解释仍需分别验证。
`research.run` is the project's declared sole strategy-reporting entry point: it registers a trial before training/rolling validation; holdout access requires an explicit reason and repeated access is logged as refused; insufficient trial families or incomplete holdout evidence can return `INSUFFICIENT_TRIALS`. These mechanisms improve auditability and reproducibility, while implementation correctness, input timing quality, and statistical interpretation still require separate validation.

因子 IC 使用独立诊断脚本，不等同 `research.run` 的策略 verdict。新版本保留逐期 Rank IC，以循环移动块自助法生成区间和 p 值，并对同次运行内可用因子执行 Benjamini–Hochberg 校正；JSON 同时附数据质量标签、输入版本、代码/脚本哈希及运行参数。
Factor IC is produced by a separate diagnostic script and is not a strategy verdict from `research.run`. The new revision retains per-period Rank IC, uses a circular moving-block bootstrap for intervals and p-values, and applies Benjamini–Hochberg correction to the available factors in the same run; JSON also includes data-quality labels, input version, code/script hashes, and run parameters.

## CRI 候选交接与多因子评估
## CRI candidate handoff and multi-factor evaluation

在 `rebuild` 最新提交中，CRI 可将人工整理且带 HTTPS 公开引用的候选封装为 `factor-candidates.v1` JSON，计算 SHA-256，并以 `PROPOSED` 状态导出。使用者在 CFE 页面手动选择文件导入，核验后再标记审核和激活。CFE 也允许建立手动因子、导入带 `known_at`、revision 和来源标识的不可变 keyed series，并定义多个已激活候选、手动因子或内置因子的加权组合；评估按 as-of 时点过滤观测，缺失数据不补零，并保留有效覆盖计数与组合指纹。
The latest `rebuild` revision lets CRI package a manually curated candidate with an HTTPS public citation as `factor-candidates.v1` JSON, calculate SHA-256, and export it in `PROPOSED` state. The user manually selects that file in CFE, checks it, then explicitly reviews and activates the candidate. CFE also supports manually defined factors, immutable keyed-series imports with `known_at`, revision, and source identifiers, and weighted combinations of activated candidates, manual factors, or built-ins. Evaluation filters observations as of a requested timestamp, does not zero-fill missing values, and records coverage and a combination fingerprint.

两程序同时运行时，CFE 可经固定 `127.0.0.1` HTTP 接口查询 CRI 状态、提交公开因子发现任务和读取运行状态；该接口禁用代理与重定向。CRI 导出的候选仍通过用户文件选择导入，不会自动共享数据库或研究产物。CFE 全量 520 项 Python 与 47 项 Electron 测试通过，CRI 官方测试 165 项及候选导出契约 2 项通过；本轮没有启动真实 CRI Host，也未验证两程序间的真实运行闭环。新增页面没有本轮运行截图或 GUI 视频证据，因此不以现有旧界面截图替代。
When both programs are running, CFE can use a fixed `127.0.0.1` HTTP interface to check CRI status, submit a public-factor discovery task, and read its run status; proxies and redirects are disabled. Candidate files exported by CRI still require user-selected import; the programs do not automatically share a database or research artifact. The CFE suite passed 520 Python tests and 47 Electron tests; CRI passed 165 official tests plus 2 candidate-export contract tests. This round did not start a real CRI Host or verify an end-to-end live run between the programs. No new page screenshot or GUI video was captured, so the older UI screenshot is not presented as evidence of the new page.

`rebuild` 基线 `f391f3a` 增加可选 Rust Rank IC 批处理 worker：默认保持 Python；显式选择 Rust 时，Python 将多日期/多周期的已对齐横截面一次性经 JSON/stdio 交给独立进程，统计汇总仍由 Python 完成。协议与 crate 版本、worker 源指纹、实际执行后端及回退原因进入研究记录；无 worker 或调用失败会回退 Python。后续提交 `f1d8f4c` 再增加 CRI 候选交接页面及受限 IPC 导入入口。
The `rebuild` baseline `f391f3a` adds an optional Rust Rank IC batch worker: Python remains the default; when Rust is explicitly selected, Python sends aligned cross-sections for multiple dates/horizons to one process through JSON/stdio, while Python retains statistical aggregation. The research record captures protocol/crate versions, worker source fingerprint, actual backend, and fallback reason; a missing worker or failed call falls back to Python. A later commit, `f1d8f4c`, adds the CRI candidate handoff page and bounded IPC import entry.

新 SQLite 接口可存储带公告时点、供应商可见时点、已知时点和修订号的财务版本，以及带有效/已知时点的历史证券池成员变更。旧公告日财务行不会被自动升级；当前 IC Panel 仍未自动读取这些双时钟表，且数据质量标签仍为非 PIT 认证。接口字段存在不代表历史数据已补齐或获得外部认证。
New SQLite interfaces can store financial vintages with publication, vendor-availability, knowledge timestamps, and revision numbers, plus historical-universe membership changes with effective and knowledge timestamps. Legacy announcement-date rows are not promoted automatically; the current IC Panel does not yet automatically consume these dual-clock tables, and its quality label remains non-PIT-certified. The presence of these fields does not mean historical data have been backfilled or externally certified.

## 可核验的结果与验证
## Verifiable results and verification

- 固定源码版本：`6718ac45c202b9e5d4aa918f2563085a1c435cfb`（2026-11-13）。2026-12-03 在该 checkout 上复跑：Python `pytest tests -q` 为 **505 passed**；Backtrader 输出 **1,594 条 `datetime.utcnow()` 弃用警告**。JavaScript `node --test apps/finance-ui/test/*.test.cjs` 为 **47 passed**。完整环境、命令和边界见[测试与可靠性记录](testing-and-reliability.md)。
- Fixed source revision: `6718ac45c202b9e5d4aa918f2563085a1c435cfb` (2026-11-13). Reruns on that checkout on 2026-12-03: Python `pytest tests -q` had **505 passed**; Backtrader emitted **1,594 `datetime.utcnow()` deprecation warnings**. JavaScript `node --test apps/finance-ui/test/*.test.cjs` had **47 passed**. See the [testing and reliability record](testing-and-reliability.md) for environment, commands, and limits.
- 本轮功能分支 `7a2aece3ac405f71960036ed68a6cf37dbaaf283`：Python **510 passed**、JavaScript **47 passed**；完整计数、环境、质量边界见[分支运行记录](evidence/research-quality-2026-12-03.json)。该提交已推送但尚未合入主线；全 A 因子脚本未在本轮重跑。
- Feature-branch revision `7a2aece3ac405f71960036ed68a6cf37dbaaf283`: **510 Python tests passed** and **47 JavaScript tests passed**; see the [branch run record](evidence/research-quality-2026-12-03.json) for full counts, environment, and quality boundaries. The commit is pushed but not merged into main; the full-universe factor script was not rerun in this round.
- `rebuild` commit `f391f3af86bc4abc65f29da307ca3afde43fedb1`：Python **515 passed**（含实际 Rust worker 与 Python 输出对照），Rust **2 passed**，Rustfmt 与 Clippy `-D warnings` 通过。合成基准为 100×5,000 项、3 次：Python 中位 0.7464s、Rust 批处理 0.4453s（1.68×），最大绝对误差 0.0；它只代表 IC 核心合成微基准，不代表真实全 A 研究端到端耗时。见[本轮运行记录](evidence/rebuild-2026-12-03.json)。
- `rebuild` commit `f391f3af86bc4abc65f29da307ca3afde43fedb1`: **515 Python tests passed** (including an actual Rust-worker/Python output comparison), **2 Rust tests passed**, and Rustfmt plus Clippy `-D warnings` passed. Synthetic benchmark, 100 × 5,000 observations over 3 runs: Python median 0.7464s, Rust batch 0.4453s (1.68×), maximum absolute error 0.0. This is a synthetic IC-kernel microbenchmark, not an end-to-end full-universe research runtime. See the [run record](evidence/rebuild-2026-12-03.json).
- 全 A 因子记录的输入快照摘要为 `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`：5,579 只标的、12,881,071 条 bar、60 个月度截面、20 日前瞻期。结果含方向相反、弱信号和子集/全量差异；详细数值及限制见[研究证据](research-evidence.md)。
- The full-universe factor record uses data snapshot digest `f687033b5ec53bd812a0f68274f4ddcbc046a8efe15a071e255967243b1db0ff`: 5,579 instruments, 12,881,071 bars, 60 monthly cross-sections, and a 20-day forward horizon. It includes opposite directions, weak signals, and subset/full-universe differences; see the [research evidence](research-evidence.md) for values and caveats.
- 窄屏界面来自 `_evidence/round2/ui/backtests-narrow.png`，显示本地研究回测入口和未填入个人数据的默认参数；它证明界面曾运行，不证明研究结果有效。
- The narrow-screen UI is from `_evidence/round2/ui/backtests-narrow.png`. It shows the local research/backtest entry with default parameters and no personal data; it proves the UI ran, not that research results are valid.

![CFE 本地研究回测界面 / CFE local research and backtest UI](screenshot-research.png)

## 跨项目关联素材
## Cross-project supporting material

CFE 体现的是数值研究的试验登记、时间切分、数据/代码指纹与结论门控；[Celestial Drug Simulator](../drug-simulator/README.md) 关注来源适用性、缺失与不确定性；[CRI](../cri/README.md) 则描述隐私/资格筛选、研究任务路由和产物审计。CFE 与 CRI 现在有候选文件契约和可选本机 API 接缝，但真实联动尚未验证；两者没有共享数据库或统一审计链。三者仍以不同领域模型呈现数据治理、失败表达和结果追溯。关联分析见[跨项目工程分析](../../CROSS-PROJECT-ENGINEERING-ANALYSIS.md)。
CFE demonstrates trial registration, temporal splits, data/code fingerprints, and verdict gating for numerical research; [Celestial Drug Simulator](../drug-simulator/README.md) focuses on source applicability, missingness, and uncertainty; [CRI](../cri/README.md) describes privacy/eligibility screening, research-task routing, and artifact audit. CFE and CRI now have a candidate-file contract and an optional local API seam, but live integration has not been verified; they do not share a database or unified audit chain. The three cases still use distinct domain models for data governance, failure representation, and result traceability. See the [cross-project engineering analysis](../../CROSS-PROJECT-ENGINEERING-ANALYSIS.md).

## 个人贡献与披露边界
## Individual contribution and disclosure boundaries

候选人关于账号项目所有权/交付的陈述，以及 AI agent 仅按人工选定方向编码、枚举可行选择、运行自动化测试的授权边界，汇总于[个人贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。本轮人工确定“CRI 发现候选、CFE 评估组合、手工文件导入并允许可选本机 API 联动”的边界；AI agent 在该范围内负责编码、枚举可行实现选择和自动化测试。Portfolio 源码审阅与文档整理单独披露。没有 CFE 专属模块 owner、逐项人工 review、工时/交付指标或独立作者映射，因此本页不把测试数量、提交数或因子覆盖数换算为候选人个人贡献百分比。源码仓库为私有，页面仅披露必要的脱敏结构和验证摘要。
The candidate's account-level ownership/delivery statement and the authorization boundary that AI agents only code to human-selected direction, enumerate feasible options, and run automated tests are summarized in the [personal-contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md). In this round the human set the boundary “CRI discovers candidates, CFE evaluates combinations, file import is manual, and local API linking is optional”; the AI agent handled coding, enumerating feasible implementation choices, and automated tests within that scope. Portfolio source review and documentation are disclosed separately. CFE-specific module owners, itemized human reviews, effort/delivery metrics, and independently verified author mapping are unavailable, so this page does not convert test counts, commits, or factor coverage into a candidate contribution percentage. The source repository is private; this page publishes only necessary redacted architecture and verification summaries.
The candidate's account-level ownership/delivery statement and the authorization boundary that AI agents only code to human-selected direction, enumerate feasible options, and run automated tests are summarized in the [personal-contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md). CFE-specific module ownership, itemized review records, effort/delivery metrics, and independently verified author mapping are unavailable, so this page does not convert test counts, commit counts, or factor coverage into a personal-contribution percentage. The source repository is private; this page publishes only necessary redacted architecture and verification summaries.

详见[研究证据](research-evidence.md)、[测试与可靠性](testing-and-reliability.md)和[贡献记录](contribution.md)。
See [research evidence](research-evidence.md), [testing and reliability](testing-and-reliability.md), and the [contribution record](contribution.md).
