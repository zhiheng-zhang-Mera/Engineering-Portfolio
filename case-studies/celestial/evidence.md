# Celestial Throne 证据登记
# Celestial Throne evidence register

## 来源与版本
## Source and version

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)
- [Public repository at the pinned revision](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)
- SDK 10.0.401；`net10.0`；`win-x64`；仓库 README 标记为开发候选。
- SDK 10.0.401; `net10.0`; `win-x64`; the repository README labels this a development candidate.

## 固定提交验证
## Verification at the pinned revision

- Debug 测试：`CELESTIAL_TEST_NODE` 指向仓库指定 Node 可执行文件；**537 通过、0 失败、7 跳过（544 项）**。
- Debug tests: `CELESTIAL_TEST_NODE` pointed to the Node executable required by the repository; **537 passed, 0 failed, 7 skipped (544 total)**.
- Desktop Release 构建：**0 警告、0 错误**。
- Desktop Release build: **0 warnings, 0 errors**.
- 隔离桌面与 Runtime 启动：Mobile Console `/api/status` 为 `ONLINE`，含固定 SHA，`loopbackOnly=true`。
- Isolated Desktop and Runtime launch: Mobile Console `/api/status` reported `ONLINE`, the pinned SHA, and `loopbackOnly=true`.
- [真实运行截图](screenshot-runtime.png)：当前版本桌面总览与空任务列表。
- [Actual runtime screenshot](screenshot-runtime.png): desktop overview and empty task list at this revision.

## 其他仓库记录的区别
## Distinguishing other repository records

仓库公开 CI 的 [runner identity check](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028696738) 通过于 `1c04ec95f6ecba63a422d2cb7abe73a116603c82`；另一 [CI run](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028660062) 在别的提交失败。这两者均非本页固定 SHA。其他内部报告使用 `f297…`、`6196…` 等不同提交，也未移植到这里。
The public repository’s [runner identity check](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028696738) passed at `1c04ec95f6ecba63a422d2cb7abe73a116603c82`; another [CI run](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028660062) failed on a different commit. Neither is the pinned SHA used here. Other internal reports use different revisions such as `f297…` and `6196…` and were not carried over.

## 证据边界
## Evidence boundaries

本次验证的是构建、自动化测试和隔离桌面/Runtime 的本地启动。未运行远程设备、peer 配对、子项目任务、负载/安全评估。测试中 7 项跳过保持原统计，不宣称全套 544 项全部执行。
This review verified the build, automated tests, and local startup of an isolated Desktop/Runtime. It did not run remote devices, peer pairing, subproject tasks, or load/security assessments. The 7 skipped tests remain skipped; this is not described as all 544 tests having executed.
