# 测试与可靠性记录
# Testing and Reliability Record

## CRI 因子候选接入复跑（2026-12-03）
## CRI factor-candidate integration rerun (2026-12-03)

- CFE 固定提交：[`f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc)，`rebuild` 分支；CRI 固定提交：[`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43)，`V4` 分支。两个提交均已推送；CFE 尚未合入 `main`。
- Pinned revisions: CFE [`f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc) on `rebuild`, and CRI [`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43) on `V4`. Both commits have been pushed; CFE has not been merged into `main`.
- CFE Python：`PYTHONPATH=src`、`PYTHONUTF8=1`，仓库虚拟环境运行 `python -m pytest -q`，**520 passed、0 failed、0 skipped，1,594 条 Backtrader `datetime.utcnow()` 弃用警告，34.53s**。新增因子服务专项测试为 5 项，包含 schema 摘要、公开 HTTPS 来源、审核状态、手动时点序列、稀疏组合和 loopback 请求契约。
- CFE Python: with `PYTHONPATH=src` and `PYTHONUTF8=1`, repository-venv `python -m pytest -q` had **520 passed, 0 failed, 0 skipped, 1,594 Backtrader `datetime.utcnow()` deprecation warnings, 34.53s**. The five new factor-service tests cover schema digest, HTTPS citations, review states, manual point-in-time series, sparse combinations, and the loopback request contract.
- CFE Electron：`npm test`，**47 passed、0 failed、0 skipped**；本轮新增页面/主进程/preload JS 文件通过 `node --check`。
- CFE Electron: `npm test` had **47 passed, 0 failed, 0 skipped**; the new page, main-process, and preload JavaScript files passed `node --check`.
- CRI 官方脚本：设置 `CELESTIAL_DOTNET` 指向本机 .NET SDK 后运行 `scripts/Test-All.ps1`，**四个测试程序集共 165 passed、0 failed、0 skipped**。新增 CRI 导出契约 Node 测试 **2 passed**。
- CRI official script: after setting `CELESTIAL_DOTNET` to the local .NET SDK, `scripts/Test-All.ps1` had **165 passed, 0 failed, 0 skipped across four test assemblies**. The new CRI-export contract Node tests had **2 passed**.
- 实时接入：CRI Host 未启动，CFE↔CRI 真实 API/文件导入闭环 `NOT_RUN`；新 CFE 页面未留存本轮交互截图或视频，GUI 正式验收仍待完成。导出器/API fake 契约测试不代表真实运行联调。
- Live integration: CRI Host was not started; the real CFE↔CRI API/file-import path is `NOT_RUN`. No interaction screenshot or video was retained for the new CFE page, so formal GUI acceptance remains pending. Exporter/API fake-contract tests are not live integration evidence.

脱敏摘要见[CRI-CFE 交接记录](evidence/cri-cfe-handoff-2026-12-03.json)。
See the redacted [CRI-CFE handoff record](evidence/cri-cfe-handoff-2026-12-03.json).

## `rebuild` Rust 批处理分支复跑
## `rebuild` Rust batch branch rerun

- 固定提交：`f391f3af86bc4abc65f29da307ca3afde43fedb1`，分支 `rebuild`；以研究质量提交 `7a2aece3ac405f71960036ed68a6cf37dbaaf283` 为基线。已推送至私有 CFE 仓库，尚未合入 `main`。
- Pinned revision: `f391f3af86bc4abc65f29da307ca3afde43fedb1`, branch `rebuild`, based on research-quality commit `7a2aece3ac405f71960036ed68a6cf37dbaaf283`. Pushed to the private CFE repository; not merged into `main`.
- 环境：Windows 11、Python 3.14.3 / pytest 8.3.5、Rust crate 0.1.0、rustc 1.100.1、Cargo 1.100.1。Rustfmt 检查、`cargo test --locked`（2 passed）和 `cargo clippy --locked --all-targets -- -D warnings` 均通过。
- Environment: Windows 11, Python 3.14.3 / pytest 8.3.5, Rust crate 0.1.0, rustc 1.100.1, and Cargo 1.100.1. Rustfmt, `cargo test --locked` (2 passed), and `cargo clippy --locked --all-targets -- -D warnings` passed.
- Python 命令：`PYTHONPATH=src python -m pytest tests -q`；**515 passed、0 failed、0 skipped、1,594 warnings，31.41s**。研究因子子集 12 项通过，包括 Rust worker 与 Python 的实际数值对照。
- Python command: `PYTHONPATH=src python -m pytest tests -q`; **515 passed, 0 failed, 0 skipped, 1,594 warnings, 31.41s**. The 12 research-factor tests passed, including an actual numeric comparison with the Rust worker.
- JavaScript 测试本轮未运行，因为 UI/IPC 未更改；上一研究质量分支的 47 项结果不作为本次提交的复跑结果。完整 Python 输出见 CFE 仓库的 `docs/evidence/rebuild-python-tests.log`。
- JavaScript tests were not rerun because UI/IPC were unchanged; the prior 47-test result from the research-quality branch is not presented as a rerun for this commit. Full Python output is in `docs/evidence/rebuild-python-tests.log` in the CFE repository.
- 合成 Rank IC 批处理基准：100 个 5,000 项截面、3 次、中位 Python `0.7464s` / Rust `0.4453s`、`1.68×`、最大绝对误差 `0.0`；不外推为全流程加速。
- Synthetic Rank IC batch benchmark: 100 cross-sections of 5,000 observations, 3 runs, medians Python `0.7464s` / Rust `0.4453s`, `1.68×`, maximum absolute error `0.0`; this is not extrapolated to full-pipeline speedup.
- 脱敏机器可读摘要：[rebuild-2026-12-03.json](evidence/rebuild-2026-12-03.json)。
- Redacted machine-readable summary: [rebuild-2026-12-03.json](evidence/rebuild-2026-12-03.json).

## 研究证据增强分支复跑
## Research-evidence enhancement branch rerun

- 固定提交：`7a2aece3ac405f71960036ed68a6cf37dbaaf283`，分支 `feature/research-quality-20261203`；基于远端主线 `79b6f9d22ed14ffeba12d3914c74b57fcb35094a`。分支已推送到私有 CFE 仓库，但尚未合入 `main`。
- Pinned commit: `7a2aece3ac405f71960036ed68a6cf37dbaaf283`, branch `feature/research-quality-20261203`, based on remote main `79b6f9d22ed14ffeba12d3914c74b57fcb35094a`. The branch is pushed to the private CFE repository but has not been merged into `main`.
- 环境：Windows；Python 3.14.3、pytest 8.3.5；Node.js 24.14.0。Python 命令：`$env:PYTHONPATH='src'; .\.venv\Scripts\python.exe -m pytest -q`；结果 **510 passed，0 failed，0 skipped，1,594 warnings，30.72s**。
- Environment: Windows; Python 3.14.3, pytest 8.3.5, and Node.js 24.14.0. Python command: `$env:PYTHONPATH='src'; .\.venv\Scripts\python.exe -m pytest -q`; result: **510 passed, 0 failed, 0 skipped, 1,594 warnings, 30.72s**.
- JavaScript 命令：`npm --prefix apps/finance-ui test`；结果 **47 passed，0 failed，0 skipped，211.842ms**。Python 的 1,594 条警告仍来自 Backtrader 对 `datetime.datetime.utcnow()` 的弃用调用。
- JavaScript command: `npm --prefix apps/finance-ui test`; result: **47 passed, 0 failed, 0 skipped, 211.842ms**. The 1,594 Python warnings remain deprecations from Backtrader's use of `datetime.datetime.utcnow()`.
- 研究 IC 的全量数据库脚本没有重跑；旧全 A 数值没有新增区间、p 值或 q 值。新增统计算法和时点 API 的测试使用本地合成样例/SQLite fixture。
- The full-database IC script was not rerun; the old full-universe values have no newly computed intervals, p-values, or q-values. Tests for the new statistical methods and temporal APIs use local synthetic samples and SQLite fixtures.
- 本轮是研究层代码和数据契约改动，没有重新运行桌面 UI，因此不新增功能截图。既有截图仍是此前主线界面的运行记录。
- This round changes research code and data contracts, not the desktop UI; no new feature screenshot was captured. The existing screenshot remains a runtime record from the earlier main-branch interface.

机器可读摘要：[research-quality-2026-12-03.json](evidence/research-quality-2026-12-03.json)。
Machine-readable summary: [research-quality-2026-12-03.json](evidence/research-quality-2026-12-03.json).

## 本轮复跑
## Current rerun

- 固定提交：`6718ac45c202b9e5d4aa918f2563085a1c435cfb`，分支 `main`，本地与 `origin/main` 一致；运行日期：2026-12-03。
- Pinned commit: `6718ac45c202b9e5d4aa918f2563085a1c435cfb`, branch `main`, local checkout matched `origin/main`; run date: 2026-12-03.
- Python 环境：仓库 `.venv`；命令：`$env:PYTHONPATH='src'; .\.venv\Scripts\python.exe -m pytest tests -q --basetemp=.evidence\portfolio-20261203`。
- Python environment: repository `.venv`; command: `$env:PYTHONPATH='src'; .\.venv\Scripts\python.exe -m pytest tests -q --basetemp=.evidence\portfolio-20261203`.
- 结果：**505 passed，0 failed，1,594 warnings，36.52s**。警告为已安装 Backtrader 在 `cerebro.py` 使用 `datetime.datetime.utcnow()` 产生的弃用提示；警告分布于多个回测测试，不应从汇总中隐藏。
- Result: **505 passed, 0 failed, 1,594 warnings, 36.52s**. Warnings are deprecation notices from the installed Backtrader `cerebro.py` using `datetime.datetime.utcnow()` and are spread across backtest tests; they should not be hidden from the summary.
- JavaScript 命令：`node --test apps/finance-ui/test/*.test.cjs`。结果：**47 passed，0 failed，0 skipped，185.95ms**。
- JavaScript command: `node --test apps/finance-ui/test/*.test.cjs`. Result: **47 passed, 0 failed, 0 skipped, 185.95ms**.

本页来自本机复跑，尚未记录 GitHub Actions、干净主机或第二操作系统验证。测试通过只证明这些测试和本轮环境，不证明行情数据正确、模型有统计效力或软件适于真实交易。
This page reports local reruns; no GitHub Actions, clean-host, or second-OS validation is recorded here. Passing tests establish only the tested behaviors in this environment, not market-data correctness, statistical validity, or suitability for real trading.

本次脱敏机器可读摘要：[run-2026-12-03.json](evidence/run-2026-12-03.json)。它固定了提交、工具版本、命令、测试计数、警告类别与截图摘要；不包含本机绝对路径或原始私有日志。
Redacted machine-readable summary for this run: [run-2026-12-03.json](evidence/run-2026-12-03.json). It pins the revision, tool versions, commands, test counts, warning class, and screenshot digest; it excludes absolute local paths and private raw logs.

## 已覆盖的研究保证
## Research properties exercised by existing tests

源码测试包括因子值未来截断不变、purged split 的 embargo、holdout 缺失/衰减拒绝、更多试验时 DSR 惩罚、注册试验和重复运行不虚增计数、二次留出解锁拒绝、唯一报告入口约束等（见 `tests/research/`）。个人滚动回测路径另有因果扰动探针和下一 bar 执行测试。
Source tests include factor invariance under future truncation, purged-split embargoes, rejection of missing/decayed holdouts, DSR penalties as trial count grows, trial registration and repeat-count behavior, refusal of second holdout unlocks, and the single report-entry constraint (see `tests/research/`). The personal walk-forward path also has causality perturbation probes and next-bar execution tests.

## 尚未闭合
## Remaining gaps

- Backtrader 弃用警告尚未处理；本轮未将其改成错误，也未核验未来版本兼容性。
- Backtrader deprecation warnings remain unresolved; this run did not turn them into errors or check compatibility with future versions.
- 当前回测数据并非 PIT 认证数据，未对外部行情许可证、退市覆盖、历史财务可得时点做完整审计。
- Backtest inputs are not PIT-certified; external market-data licenses, delisted-security coverage, and point-in-time availability of historical financials have not been fully audited.
- 全 A 因子文件是已有的静态结果。此轮测试重跑没有重跑 12.9M bars 的研究脚本，也未用独立实现复算。
- The full-universe factor file is a pre-existing static result. This test rerun did not rerun the 12.9M-bar research script or recalculate it with an independent implementation.
- 未进行券商接入、真实订单、实盘或部署；预算为 0。这些属于产品边界，不是待通过的隐藏实测。
- No broker integration, real orders, live trading, or deployment was performed; the budget is zero. These are product boundaries, not hidden tests awaiting a pass.
