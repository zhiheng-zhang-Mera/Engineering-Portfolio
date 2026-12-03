# Celestial Throne 证据登记
Celestial Throne Evidence Register

## 来源与版本
## Source and revision

- 源仓库 [Celestial-Throne](https://github.com/zhiheng-zhang-Mera/Celestial-Throne) 当前为私有（核查日期：2026-12-03）；未获授权者无法公开访问或独立复现。作品集仅公开脱敏摘要，不含原始日志。
- 本轮测试 payload 源码 SHA：[`f297825536cb097379a1a74d2751e9dfc66dc21a`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/f297825536cb097379a1a74d2751e9dfc66dc21a)，日期 2026-11-13。
- Source repository [Celestial-Throne](https://github.com/zhiheng-zhang-Mera/Celestial-Throne) is private as of 2026-12-03; unauthorized readers cannot inspect or independently reproduce it. The portfolio publishes redacted summaries, not raw logs.
- Source SHA for the tested payload: [`f297825536cb097379a1a74d2751e9dfc66dc21a`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/f297825536cb097379a1a74d2751e9dfc66dc21a), dated 2026-11-13.
- 设备历史页帮助浮标代码提交：[`d11e7cb2e12bc5c1c242c2d0e6618a1905b03212`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/d11e7cb2e12bc5c1c242c2d0e6618a1905b03212)。
- Device-history help-bubble code commit: [`d11e7cb2e12bc5c1c242c2d0e6618a1905b03212`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/d11e7cb2e12bc5c1c242c2d0e6618a1905b03212).
- 后续文档/证据 HEAD：[`77306834c6f2b7f0d20febf4b6e57d1753341289`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/77306834c6f2b7f0d20febf4b6e57d1753341289)。此版本源码于 2026-12-03 完整复跑两次；命令和摘要见[复跑记录](verification-rerun-2026-12-03.md)，原始日志留在私有仓库 `_evidence/round2/`。
- Later documentation/evidence HEAD: [`77306834c6f2b7f0d20febf4b6e57d1753341289`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/77306834c6f2b7f0d20febf4b7f0d20febf4b6e57d1753341289). The source was rerun twice in full on 2026-12-03; see the [rerun record](verification-rerun-2026-12-03.md) for commands and summary. The raw log remains in private repository `_evidence/round2/`.
- 运行环境：Windows x64、.NET SDK 10.0.401、`net10.0`；Android 真机 API 31；APK `0.1.0-local`，min SDK 26 / target SDK 36。
- Runtime environment: Windows x64, .NET SDK 10.0.401, `net10.0`; physical Android device API 31; APK `0.1.0-local`, min SDK 26 / target SDK 36.

## 可核验命令与结果
## Commands and results

| 检查 | 原始证据 | 结果 |
|---|---|---|
| Debug 测试项目构建 | `_evidence/round2/dotnet-build.log` | 0 警告、0 错误。 |
| Debug test-project build | `_evidence/round2/dotnet-build.log` | 0 warnings, 0 errors. |
| 全量 .NET 测试，带 `-p:CelestialSourceSha=f297825536cb097379a1a74d2751e9dfc66dc21a` | `_evidence/round2/dotnet-test-full-final.log` | 544 项：535 通过、2 失败、7 跳过；7m20s；退出码 1。 |
| Full .NET suite with `-p:CelestialSourceSha=f297825536cb097379a1a74d2751e9dfc66dc21a` | `_evidence/round2/dotnet-test-full-final.log` | 544 total: 535 passed, 2 failed, 7 skipped; 7m20s; exit code 1. |
| 当前源码全量复跑（两次，2026-12-03） | [复跑记录](verification-rerun-2026-12-03.md)；第二次原始日志在私有源仓库 `_evidence/round2/dotnet-test-full-rerun-2026-12-03.log` | 每次 544 项：537 通过、7 跳过、0 失败；约 3 分 25 秒；退出码 0。 |
| Current-source full-suite reruns (two, 2026-12-03) | [Rerun record](verification-rerun-2026-12-03.md); run-two raw log in the private source repo at `_evidence/round2/dotnet-test-full-rerun-2026-12-03.log` | Each run: 544 total, 537 passed, 7 skipped, 0 failed; about 3m25s; exit code 0. |
| 新增功能定向测试（HelpCatalog / Subproject / MobileConsole / Presentation） | `_evidence/round2/dotnet-test-new-features.log` | 原始日志为 18/18 通过，2 秒。证据 README 另报 24/24；日志没有命令/筛选条件，无法确认是否覆盖同一范围。本登记采用原始日志，并保留范围/计数差异。 |
| Focused tests for HelpCatalog / Subproject / MobileConsole / Presentation | `_evidence/round2/dotnet-test-new-features.log` | Raw log shows 18/18 passed in 2 seconds. The evidence README separately reports 24/24; without the command/filter, it is unclear whether they cover the same scope. This register follows the raw log and records the scope/count discrepancy. |
| 自包含 payload 发布 | `_evidence/round2/payload-publish.log` | 657 个文件；携带源码 SHA `f297825…`；人工执行与仓库发布脚本同一 dotnet publish 命令；没有运行会被全量测试失败阻断的 `Build.ps1`。 |
| Self-contained payload publish | `_evidence/round2/payload-publish.log` | 657 files, stamped with source SHA `f297825…`; the matching `dotnet publish` command was run manually; `Build.ps1` was not used because its full-suite gate would stop on the observed failures. |
| 安装器检查、临时根安装与卸载 | `installer-checkonly.log`, `installer-install.json` | CheckOnly、安装与卸载退出码均为 0；快捷方式目标路径和图标路径回读一致。 |
| Installer check, temporary-root install, and uninstall | `installer-checkonly.log`, `installer-install.json` | CheckOnly, install, and uninstall all returned exit code 0; shortcut target and icon paths matched on read-back. |
| 真实启动五个已安装子产品 | `subprojects.json`, `subprojects-processes.json` | CRI HTTP 200/HEALTHY；Butler、Finance、CFE、Drug Simulator 观察到实际进程或窗口。验证后关闭本轮启动的进程。 |
| Actual launch of five installed subproducts | `subprojects.json`, `subprojects-processes.json` | CRI returned HTTP 200/HEALTHY; actual processes or windows were observed for Butler, Finance, CFE, and Drug Simulator. Processes started for the run were closed afterward. |
| 移动 Console API | `_evidence/round2/README.md` | `/api/status` 为 ONLINE、`loopbackOnly=true`；目录 5/5 已安装；金融摘要仅返回文件元数据。 |
| Mobile Console API | `_evidence/round2/README.md` | `/api/status` reported ONLINE and `loopbackOnly=true`; catalog showed 5/5 installed; finance summary returned file metadata only. |
| Android 原生安装与入口 | `android-install.log`, `android-console.png` | 真机 API 31 安装成功；APK `0.1.0-local`，SHA-256 `D36CFF0D439F7E8D5AAFB1D3DE6367774C49D49F8CF0AF86257D1550AAB48C17`；通过 USB `adb reverse tcp:5390 tcp:5390` 打开 Console。不是 LAN 发现验证。设备序列号不在作品集公开。 |
| Android installation and entry | `android-install.log`, `android-console.png` | Install succeeded on a physical API 31 device; APK `0.1.0-local`, SHA-256 `D36CFF0D439F7E8D5AAFB1D3DE6367774C49D49F8CF0AF86257D1550AAB48C17`; Console opened via USB `adb reverse tcp:5390 tcp:5390`. This is not LAN discovery verification. Device serial is not published in the portfolio. |
| Console 截图 | [脱敏截图](screenshot-mobile-console.png) | 390×844 真实视口；实例 UUID 已遮蔽，不包含系统路径或浏览器身份信息。 |
| Console screenshot | [redacted screenshot](screenshot-mobile-console.png) | Actual 390×844 viewport; instance UUID redacted; no system path or browser identity information. |

## 子项目启动器源码核验
## Subproject-launcher source review

- 固定 payload 的 `Subprojects.Launch` 默认观察 8 秒；Mobile Console 传入 6 秒。窗口结束后，若存在配置的 `HealthUrl` 才发起 HTTP GET，`2xx` 记为 `HEALTHY`，否则记为 `RUNNING`。CRI 是唯一配置了健康 URL 的静态子项目。
- At the pinned payload, `Subprojects.Launch` observes for 8 seconds by default; Mobile Console passes 6 seconds. After observation, it issues an HTTP GET only when a `HealthUrl` is configured: `2xx` becomes `HEALTHY`, otherwise `RUNNING`. CRI is the only static subproject with a health URL.
- 源码注释明确观察超时不会杀死已启动进程；`Process` 包装器在 `finally` 中释放。固定健康 URL 的响应没有关联该进程 PID。本页将“已有服务响应时可能错归属”标为代码推导风险，不是已复现实例。
- A source comment explicitly says observation timeout does not kill the started process; the `Process` wrapper is disposed in `finally`. The fixed health URL response is not correlated with that process's PID. This register treats possible misattribution when another service responds as an inferred code risk, not a reproduced incident.
- `SubprojectTests` 覆盖目录缺失、成功/失败退出码与仍运行进程；未覆盖健康 URL 归属、重入/重复启动或长期进程清理。本轮只做固定源码静态复核，未重跑 .NET 测试或健康冲突实验。
- `SubprojectTests` covers a missing directory, successful/failed exit codes, and an ongoing process; it does not cover health-URL attribution, re-entry/duplicate launch, or long-lived process cleanup. This iteration performed static review of pinned source only; .NET tests and health-conflict experiments were not rerun.

关键固定行：[产品目录/CRI 健康 URL](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L63-L70)、[Subprojects.Launch](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L99-L180)、[Mobile Console 启动调用](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/MobileConsoleServer.cs#L130)、[子项目测试](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/tests/Celestial.Tests/SubprojectTests.cs#L75-L95)。源仓库为私有，外部读者需授权。
Key pinned lines: [product registry/CRI health URL](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L63-L70), [Subprojects.Launch](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/Subprojects.cs#L99-L180), [Mobile Console launch call](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/src/Celestial.Platform/MobileConsoleServer.cs#L130), and [subproject tests](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/f297825536cb097379a1a74d2751e9dfc66dc21a/tests/Celestial.Tests/SubprojectTests.cs#L75-L95). The source repository is private; external readers need access.

## 全量测试失败与跳过项
## Full-suite failures and skips

证据包摘要没有保留完整测试命令及筛选条件，原始日志从 runner 输出开始。因而本页提供固定 SHA、SDK/OS、日志文件名和结果，但不是一键可复制的完整复现命令；未从不完整记录反推未留存的参数。
The evidence summary does not retain the full test command or filter, and the raw log begins at test-runner output. This page therefore provides the pinned SHA, SDK/OS, log name, and result but not a fully copyable reproduction command; missing arguments are not inferred from incomplete records.

- `AssistantWorkspaceTests.SyntheticCliProposalPinsConfiguredModelRevisionAndProducesRealArtifact`：fixture Dispose 删除 `provider-home` 时仍被进程占用，抛 `IOException`。
- `AssistantWorkspaceTests.SyntheticCliProposalPinsConfiguredModelRevisionAndProducesRealArtifact`: fixture disposal raised `IOException` because a process still held `provider-home` while cleanup attempted to remove it.
- `ProviderProcessBoundaryTests.WrapperExitCannotLeaveItsDescendantRunning`：嵌套 PowerShell 启动超过该测试 3 秒超时，抛 `TaskCanceledException`。
- `ProviderProcessBoundaryTests.WrapperExitCannotLeaveItsDescendantRunning`: nested PowerShell startup exceeded the test's 3-second timeout and raised `TaskCanceledException`.
- 7 项测试由测试框架标记 Skip，具体能力包括 Linux 原生凭据/文件围栏、真实组播发现和需物理设备的 Peer 场景；不折算为通过。
- Seven tests were marked Skip by the runner, covering Linux-native credential/file-fence tests, real multicast discovery, and peer scenarios requiring physical devices; they are not counted as passed.

## 作者字段统计与范围
## Git author-field counts and scope

对 payload SHA 可达历史执行 `git log`，共 169 次提交：公开仓库所有者账号署名 166 次（98.2%），本地 `lead` 标签 2 次，本地 `Celestial Agent` 标签 1 次。最后一项是对 `installer/README.md` 的单行文档调整。此为仓库作者字段计数；未验证签名、账号控制、提交内的人工/Agent 劳动比例，故不能解释为个人代码份额或影响比例。相关协作范围与身份差异见[贡献记录](contribution.md)。
Running `git log` on history reachable from the payload SHA gives 169 commits: 166 attributed to the public repository owner account (98.2%), two to the local `lead` label, and one to the local `Celestial Agent` label. The latter changes one line in `installer/README.md`. These are Git author-field counts; signatures, account control, and the human/agent labor within commits were not verified, so they cannot be interpreted as individual code share or impact. See the [contribution record](contribution.md) for the collaboration-scope and identity discrepancy.

## 明确未验证
## Explicitly unverified

外部/付费模型 Provider、正式双机 TLS、Android LAN 发现、macOS/Linux、无 .NET 新主机的在线自动安装、性能/渗透测试与 GUI 视频验收均未运行或未实现。没有把不同 SHA 的历史 CI 或测试并入本次结果。
External/paid model providers, formal two-host TLS, Android LAN discovery, macOS/Linux, online automatic installation on a fresh host without .NET, performance/penetration tests, and GUI video acceptance were not run or not implemented. Historical CI and tests from other SHAs are not merged into these results.
