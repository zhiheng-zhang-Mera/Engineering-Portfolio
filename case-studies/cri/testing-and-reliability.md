# 测试与可靠性记录
# Testing and reliability record

## `rebuild` 校验来源证据导出复跑（2026-12-03）
## `rebuild` validated-evidence export rerun (2026-12-03)

- 固定源码提交：[`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611)，分支 `rebuild`；该分支现在跟踪 `origin/rebuild`。
- Pinned source commit: [`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611), branch `rebuild`; the branch now tracks `origin/rebuild`.
- 官方完整命令：`$env:CELESTIAL_DOTNET='D:\Celestial-Host\dotnet\dotnet.exe'; ./scripts/Test-All.ps1`；4 个测试程序集共 **165 passed，0 failed**。Node 合同：`node --test tests/cri-factor-candidates.test.cjs`，**7 passed，0 failed**。
- Official full command: `$env:CELESTIAL_DOTNET='D:\Celestial-Host\dotnet\dotnet.exe'; ./scripts/Test-All.ps1`; **165 passed, 0 failed** across four test assemblies. Node contract: `node --test tests/cri-factor-candidates.test.cjs`, **7 passed, 0 failed**.
- 本轮通过本机合成 exporter envelope 路径核验候选格式；无成功真实模型研究结果。新增 UI 无持久化截图/录像，正式 GUI 视频验收保持 `NOT_RUN`。
- The local synthetic exporter-envelope path was verified; no successful real model-research result was produced. No persistent screenshot/video exists for the new UI, so formal GUI video acceptance remains `NOT_RUN`.

## V4 候选导出与研究交接补充（2026-12-03）
## V4 candidate export and research handoff supplement (2026-12-03)

- 固定提交：[`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43)，`V4` 分支；本次提交已推送。它包含研究失败分组/人工交接 UI 和 `factor-candidates.v1` 导出契约。
- Pinned revision: [`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43) on branch `V4`; this commit has been pushed. It contains research-failure grouping/human-handoff UI and the `factor-candidates.v1` export contract.
- 本地官方 `scripts/Test-All.ps1`：四个测试程序集共 **165 passed、0 failed、0 skipped**；`node --test tests/cri-factor-candidates.test.cjs`：**2 passed、0 failed**；新增 JavaScript 文件通过 `node --check`。
- Local official `scripts/Test-All.ps1`: **165 passed, 0 failed, 0 skipped** across four test assemblies; `node --test tests/cri-factor-candidates.test.cjs`: **2 passed, 0 failed**; new JavaScript files passed `node --check`.
- 固定 SHA 的隔离 CRI Host 已启动并由 CFE Worker 实际调用：状态连接成功，`LocalOnly` 发现任务被接受且状态可读；研究任务以 `FAILED / CRI_LOCAL_MODEL_UNAVAILABLE` 结束（本机 Ollama/model 服务不可用），没有完成研究执行。CRI exporter 生成的合成候选由 CFE 导入器校验通过。没有为新增 CRI/CFE 界面留存独立截图或视频，GUI 验收仍待完成。
- An isolated CRI Host at the pinned SHA was started and called by the CFE Worker: status connected, a `LocalOnly` discovery task was accepted and its status was readable; the research task ended `FAILED / CRI_LOCAL_MODEL_UNAVAILABLE` because Ollama/the local model service was unavailable, so research did not execute. The CFE importer validated a synthetic candidate produced by the CRI exporter. No separate screenshots/videos were retained for the new CRI/CFE interfaces, so GUI acceptance remains pending.

## 固定版本与环境
## Pinned version and environment

- 源码提交：`7ceeeb6c0862d3285839a0a17e4dad6d4081875f`
- Source revision: `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`.
- 产品版本：`Celestial.CRI.Host 3.0.0`；协议 `cri.schema.v1`
- Product version: `Celestial.CRI.Host 3.0.0`; protocol `cri.schema.v1`.
- SDK：.NET 10.0.401；目标 `net10.0` / `win-x64`
- SDK: .NET 10.0.401; targets `net10.0` / `win-x64`.
- 本次构建注入的 `CelestialSourceSha` 与审阅提交一致。
- The `CelestialSourceSha` injected into this build matches the reviewed revision.

## 实际执行结果
## Executed checks

| 验证<br>Check | 执行<br>Command/action | 结果<br>Result |
|---|---|---|
| 官方测试脚本 | `scripts/Test-All.ps1` | 4 个测试程序集合计 **165 通过、0 失败、0 跳过**，退出码 0 |
| Official test script | `scripts/Test-All.ps1` | Across four test assemblies: **165 passed, 0 failed, 0 skipped**; exit code 0 |
| Release 构建 | `dotnet build src/Celestial.CRI.Host/Celestial.CRI.Host.csproj -c Release --no-restore -p:CelestialSourceSha=7ceeeb6c0862d3285839a0a17e4dad6d4081875f --nologo` | 0 警告、0 错误 |
| Release build | `dotnet build src/Celestial.CRI.Host/Celestial.CRI.Host.csproj -c Release --no-restore -p:CelestialSourceSha=7ceeeb6c0862d3285839a0a17e4dad6d4081875f --nologo` | 0 warnings, 0 errors |
| 隔离启动 | Release Host，`127.0.0.1:15381`，独立状态目录 | `GET /api/health` HTTP 200；服务返回版本和固定 SHA |
| Isolated launch | Release Host at `127.0.0.1:15381` with an isolated state directory | `GET /api/health` returned HTTP 200; the service reported its version and pinned SHA |
| UI 检查 | Edge 打开本机页面 | 截图成功，无页面脚本错误；见 [截图](screenshot-runtime.png) |
| UI check | Opened the local page in Edge | Screenshot captured without page-script errors; see [screenshot](screenshot-runtime.png) |

健康端点的 `status=degraded` 是预期观察结果：本机 Ollama 未运行，`qwen3:8b` 不可用。此隔离运行没有提交真实研究、安装模型或访问外部供应商。
The health endpoint’s `status=degraded` was expected: local Ollama was not running and `qwen3:8b` was unavailable. This isolated run did not submit research, install a model, or contact an external provider.

## 可靠性实现观察
## Reliability implementation observations

源码包含事件序号/游标同步、幂等键、原子替换存储、产物完整性校验、外部审计和 attempt 回执。这些是代码结构观察；本次没有执行断电恢复、并发压力、故障注入或跨设备真机验证。仓库附带较新提交的记录仅作为其自身版本证据，不并入本次固定 SHA 的测试结论。
The source includes event-sequence/cursor synchronization, idempotency keys, atomic-replacement storage, artifact-integrity checks, external audits, and attempt receipts. These are code-structure observations; this review did not perform power-loss recovery, concurrent-load testing, fault injection, or cross-device testing on hardware. Records attached to newer revisions remain evidence for those revisions and are not included in the test conclusion for this pinned SHA.
