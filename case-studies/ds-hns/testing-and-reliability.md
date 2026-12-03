# 测试与可靠性
# Testing and Reliability

## 固定版本与工具链
## Pinned revision and toolchain

- 固定 SHA：`d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`；应用 `1.0.0-alien-rebuild`，DSH `0.1.5-rc.1`，Electron `43.4.0`。
- Pinned SHA: `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`; application `1.0.0-alien-rebuild`, DSH `0.1.5-rc.1`, Electron `43.4.0`.
- 本机 Windows / Node.js `v24.14.0`；CI Windows workflow 固定 Node.js 22。
- Local Windows / Node.js `v24.14.0`; CI Windows workflow pins Node.js 22.

## 既有验证记录
## Existing verification records

| 检查 | 结果 | 范围限制 |
|---|---|---|
| Syntax gate | 307/307 文件通过。 | 语法通过不代表行为正确。 |
| `npm test`，Node 24，本机，两次 | 每次 2,122 通过、2 跳过、1 失败，共 2,125。 | 两次相同失败：`tests/unit/runtime-client-contract.test.js` 的子 runtime 终止后 in-flight 请求拒绝断言。 |
| GitHub Actions Windows verify，Node 22 | 固定版本 workflow 成功。 | 不等同本机 Node 24 结果；没有本机 Node 22 对照运行。 |
| `npm run desktop:alien`，`DSH_DISABLE_MEGA=1` | 曾观察桌面与 detached Runtime Host 启动及插件初始化日志。 | 不代表 clean-room 安装、所有插件健康或长时间稳定。 |
| 依赖 audit | 解析快照报告 14 项公告，含 3 项 Critical。 | 没有逐项 reachability/exploitability 评估；不是当前依赖状态。 |
| GUI 截图 | 有较早 qualification screenshot。 | 不是本轮运行截图；更新版 clean-room UI 验收待完成。 |

| Check | Result | Scope limit |
|---|---|---|
| Syntax gate | 307/307 files passed. | Syntax success does not establish behavioral correctness. |
| `npm test`, Node 24, local, twice | 2,122 passed, 2 skipped, 1 failed per run; 2,125 total. | Same failure twice: in-flight request rejection assertion after child Runtime termination in `tests/unit/runtime-client-contract.test.js`. |
| GitHub Actions Windows verify, Node 22 | Pinned-revision workflow succeeded. | Not equivalent to local Node 24; no local Node 22 comparison run. |
| `npm run desktop:alien`, `DSH_DISABLE_MEGA=1` | Desktop and detached Runtime Host startup and plugin initialization logs were observed. | Does not establish clean-room installation, health of every plugin, or long-duration stability. |
| Dependency audit | Resolved snapshot reported 14 advisories, including 3 Critical. | No itemized reachability/exploitability assessment; not current dependency status. |
| GUI screenshot | An earlier qualification screenshot exists. | Not captured during this round; updated clean-room UI acceptance remains outstanding. |

## 失败分析与恢复风险
## Failure analysis and recovery risks

Runtime Client 契约测试的预期是：子 Runtime 被终止后，in-flight 请求应拒绝；本机 Node 24 两次运行均未满足断言。现有摘要没有保留 assertion diff、完整 stack trace 或根因，因此不能断言是实现回归、Node 行为差异还是测试时序问题。也没有该失败的修复提交或跨版本复验。
The Runtime Client contract test expects an in-flight request to reject after the child Runtime is terminated; both local Node 24 runs failed this assertion. The existing summary does not preserve the assertion diff, full stack trace, or root cause, so this cannot be classified as an implementation regression, Node behavior difference, or test-timing issue. No fix commit or cross-version retest is recorded.

Restart Supervisor 的职责说明涉及安全边界和 checkpoint continuity，但当前案例没有记录并发重启请求、活跃任务期间中断、Supervisor 终止、readiness 超时、checkpoint 损坏或恢复失败的注入结果。应补齐请求状态机、超时/重试/终止结果以及恢复后任务一致性验证，之后才能声称恢复可靠性。
Restart Supervisor's documented responsibilities include safe boundaries and checkpoint continuity, but this case has no recorded injection results for concurrent restart requests, interruption during active work, Supervisor termination, readiness timeout, checkpoint corruption, or recovery failure. Document request states, timeout/retry/termination outcomes, and post-recovery task-consistency checks before making reliability claims.

## 下一步验证
## Next verification work

1. 在 Node 22 与 Node 24 上使用同一锁文件复跑契约测试，并保存完整命令、运行器输出和堆栈。
2. 以最小复现定位子进程退出与 in-flight request settle 的竞争，修复后固定新 SHA 并执行完整测试。
3. 针对重启安全边界、重复请求、Supervisor 失败、readiness 超时、checkpoint 缺失/损坏和恢复后的任务状态建立故障注入矩阵。
4. 对依赖公告固定 lockfile、记录 advisory ID/受影响路径/修复版和兼容验证；不要只报告 severity 总数。
5. 在干净 Windows 环境完成安装、首次启动、禁用/启用扩展、UI 操作和清理验收，捕获本轮真实截图。

1. Rerun the contract test on Node 22 and Node 24 with the same lockfile, retaining the full command, runner output, and stack.
2. Minimize the child-exit/in-flight-request settling race, fix it, pin a new SHA, and run the full suite.
3. Build a fault-injection matrix for restart safe boundaries, duplicate requests, Supervisor failure, readiness timeout, missing/corrupt checkpoints, and post-recovery task state.
4. Pin the lockfile for advisory review and record advisory IDs, affected paths, fixed versions, and compatibility validation rather than severity totals alone.
5. Complete clean Windows installation, first launch, extension on/off, UI operation, and cleanup acceptance, capturing a genuine screenshot from that run.
