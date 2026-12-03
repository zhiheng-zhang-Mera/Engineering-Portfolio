# Celestial Throne 当前源码复跑记录（2026-12-03）
# Celestial Throne Current-Source Rerun Record (2026-12-03)

## 版本与环境
## Revision and environment

测试在私有源仓库 `Celestial-Throne` 的 `main` 提交 `77306834c6f2b7f0d20febf4b6e57d1753341289` 上执行。Windows x64、.NET SDK `10.0.401`、Node.js `v24.14.0`。已发布 payload 仍固定在 `f297825536cb097379a1a74d2751e9dfc66dc21a`；两版本之间的测试树相同，源代码差异仅为 `src/Celestial.Desktop/PeerHistoryPanel.cs` 的设备历史页帮助浮标。本次结果不是对旧 payload 的重新构建或实机验收。
Tests ran on `main` at `77306834c6f2b7f0d20febf4b6e57d1753341289` in the private `Celestial-Throne` source repository. Environment: Windows x64, .NET SDK `10.0.401`, Node.js `v24.14.0`. The published payload remains pinned to `f297825536cb097379a1a74d2751e9dfc66dc21a`; the test tree is unchanged between the revisions, and the only source difference is the device-history help bubble in `src/Celestial.Desktop/PeerHistoryPanel.cs`. This result is not a rebuild or physical-device acceptance of the older payload.

## 命令与结果
## Command and results

两次完整运行均设置 `CELESTIAL_TEST_NODE`，使用相同命令：
Both full runs set `CELESTIAL_TEST_NODE` and used the same command:

```powershell
$env:CELESTIAL_TEST_NODE='D:\Node_JS\node.exe'
dotnet test tests/Celestial.Tests/Celestial.Tests.csproj --no-restore `
  -p:CelestialSourceSha=77306834c6f2b7f0d20febf4b6e57d1753341289 `
  --logger "console;verbosity=minimal"
```

两次均退出码 0：**544 项中 537 通过、7 跳过、0 失败**，各用时约 3 分 25 秒。此前记录的 `SyntheticCliProposalPinsConfiguredModelRevisionAndProducesRealArtifact` 与 `WrapperExitCannotLeaveItsDescendantRunning` 聚焦复跑也通过（2/2）。第二次完整运行原始日志保存在私有源仓库 [`_evidence/round2/dotnet-test-full-rerun-2026-12-03.log`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/290974d/_evidence/round2/dotnet-test-full-rerun-2026-12-03.log)，并于后续证据提交 `290974d` 归档；公开作品集只发布经脱敏的命令与结果摘要。
Both runs exited 0: **537 passed, 7 skipped, 0 failed out of 544**, each taking about 3m25s. The previously reported focused cases, `SyntheticCliProposalPinsConfiguredModelRevisionAndProducesRealArtifact` and `WrapperExitCannotLeaveItsDescendantRunning`, also passed (2/2). The raw log from the second full run is archived in the private source repository at [`_evidence/round2/dotnet-test-full-rerun-2026-12-03.log`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/blob/290974d/_evidence/round2/dotnet-test-full-rerun-2026-12-03.log), in evidence commit `290974d`; the public portfolio publishes only the redacted command/result summary.

## 解释边界
## Interpretation limits

七项跳过涉及 Linux 原生能力、真实组播和需要物理设备的 Peer 场景，不能据此声称这些场景通过。一次未设置 `CELESTIAL_TEST_NODE` 的运行中，七项 HnsConnector 用例因缺少测试环境变量而失败；按仓库要求设置 Node 路径后，两次完整运行均通过。旧 payload 日志中的两项时序/清理失败没有对应代码修复；本次重复通过降低了在该执行环境中的担忧，但不能证明竞态不会再次出现。未据此声称 Release 构建、在线供应商、LAN、多机或安全渗透验证。
The seven skips cover Linux-native capabilities, real multicast, and Peer scenarios requiring physical devices; they do not establish those scenarios as passing. A run without `CELESTIAL_TEST_NODE` had seven HnsConnector failures because the required test environment variable was missing; after setting the Node path required by the repository, two full runs passed. No code fix addressed the timing/cleanup failures in the old payload log. Repeated passes reduce concern in this execution environment but do not prove the races cannot recur. No Release build, live provider, LAN, multi-machine, or security-penetration verification is claimed.
