# 测试与可靠性记录
# Testing and Reliability Record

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
