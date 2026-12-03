# 测试与可靠性
# Testing and reliability

## 本次固定源码复验
## Rerun at the pinned source revision

- 源码：`2ce57e0134565b4080a427ff33008bc38a1af8f0`；package `0.2.0`。
- Source: `2ce57e0134565b4080a427ff33008bc38a1af8f0`; package `0.2.0`.
- 环境：Windows，Node.js `v24.14.0`，npm `11.9.0`；按 `package-lock.json` 执行 `npm ci`。
- Environment: Windows, Node.js `v24.14.0`, npm `11.9.0`; ran `npm ci` using `package-lock.json`.
- 命令：仓库原有 `npm test`（`node --test tests/*.test.mjs`）。
- Command: existing repository `npm test` (`node --test tests/*.test.mjs`).
- 结果：2,057 项：**2,042 通过、3 失败、12 跳过**，退出码 1。
- Result: 2,057 tests: **2,042 passed, 3 failed, 12 skipped**; exit code 1.
- 失败项：`capability-adapters.test.mjs` 和 `city-roads.test.mjs` 的文档读取拒绝 `CORRUPT_INPUT`；`cex790-current-inventory.test.mjs` 因工具无法解析子目录 `city/package.json` 的 `yaml` 依赖失败。记录为真实失败，没有重新标为通过。运行日志留在本地 checkout，未公开私有路径或完整日志。
- Failures: document reads in `capability-adapters.test.mjs` and `city-roads.test.mjs` rejected `CORRUPT_INPUT`; `cex790-current-inventory.test.mjs` failed because the tool could not resolve the `yaml` dependency from `city/package.json`. These remain real failures, not reclassified as passes. Logs remain in the local checkout; private paths and full logs are not published.
- 初次执行前 checkout 缺少 `ws`/`playwright`，曾出现模块缺失失败。之后 `npm ci` 完成；上述统计来自依赖安装后的完整测试。
- Before the first run, the checkout lacked `ws`/`playwright`, causing module-missing failures. `npm ci` was later completed; the counts above are from the full suite after dependency installation.

## Gateway 烟测
## Gateway smoke test

在独立临时目录、端口 `14310` 启动固定源码 Gateway，并关闭自动管理的附属服务。`GET http://127.0.0.1:14310/api/v0/health` 返回 **HTTP 200** 和 JSON，但 `status` 为 **`degraded`**，因此只记为 API 有响应，不记为全部组件健康。服务随后停止，临时 City 数据已清理。
The pinned Gateway was started on port `14310` with an isolated temporary directory and automatic auxiliary-service management disabled. `GET http://127.0.0.1:14310/api/v0/health` returned **HTTP 200** and JSON, but `status` was **`degraded`**; this is recorded as an API response, not as health of all components. The service was stopped and temporary City data was removed.

浏览器截图尝试失败：Playwright 包存在，但 Chromium executable 未安装。没有真实浏览器画面可发布；不以架构图或设计 mockup 代替。
The browser-screenshot attempt failed: Playwright was installed, but the Chromium executable was not. No real browser capture is available; architecture diagrams or design mockups are not substituted.

## 仓库内既有验收
## Existing repository acceptance

固定源码附带 `evidence/en/ACCEPTANCE_V0_2_FINAL.md`：声明 V0.2 在一台 Windows 主机和一台实体 Android 设备上通过**有限工程验收**，研究主张等级为 PILOT。报告引用集成源码 `937e1dc`，打包源码 SHA 为 `25f1ec0`，并非本次复测 HEAD，也不能推及通用硬件、任意网络或生产负载。报告称 manifest 含 158 个文件哈希；这不是本次独立重验这些设备材料的结论。
The pinned source includes `evidence/en/ACCEPTANCE_V0_2_FINAL.md`, which reports **limited engineering acceptance** on one Windows host and one physical Android device; the research-claim level is PILOT. The report references integration source `937e1dc` and packaged-source SHA `25f1ec0`; neither is the HEAD rerun here, and neither generalizes to arbitrary hardware, networks, or production loads. The report states that the manifest contains hashes for 158 files; this review did not independently revalidate those device materials.

## CI 与跳过
## CI and skipped tests

源仓库 V0.2 CI 在 `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00` 成功，不是本次固定复核提交。12 个 skipped 按测试框架原样记录，不推断通过。详见[证据登记](evidence.md)。
Source-repository V0.2 CI passed at `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00`, not the revision rerun here. The 12 skipped tests are reported as the test framework reported them and are not counted as passes. See the [evidence register](evidence.md).

## 故障模式与验证边界
## Failure modes and verification boundaries

City 存储拒绝启动、客户端版本拒绝、节点轮询、远程程序限制及事件恢复未知项，按“已记录机制/当前证据/待补验证”列在[可靠性矩阵](reliability-matrix.md)。claim 幂等类测试存在不代表跨进程 crash-after-side-effect 一致性已验证；历史单 Windows+Android 验收不等于当前 SHA 的本轮复验；health HTTP 200 不等于组件健康。
City-store startup refusal, client-version rejection, node polling, remote-program limits, and unknown event-recovery semantics are listed in the [reliability matrix](reliability-matrix.md) with recorded mechanism/current evidence/follow-up. The existence of claim/idempotency tests does not verify consistency after cross-process crash-after-side-effect; historical one-Windows-plus-Android acceptance is not a rerun of the current SHA; health HTTP 200 does not equal component health.
