# 测试与可靠性记录
Testing and Reliability Record

## 被测版本与环境
## Tested revision and environment

发布 payload 与历史全量测试绑定源码 SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`；Windows x64、.NET SDK 10.0.401、目标 `net10.0`。2026-12-03 又在代码 HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` 连续两次复跑；命令、结果及旧失败边界见[复跑记录](verification-rerun-2026-12-03.md)。
The published payload and historical full-suite run are bound to source SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`; Windows x64, .NET SDK `10.0.401`, target `net10.0`. Two full-suite reruns were performed at code HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` on 2026-12-03; see the [rerun record](verification-rerun-2026-12-03.md).

## 自动化检查
## Automated checks

| 层级 | 命令/日志 | 结果 |
|---|---|---|
| Build | `dotnet build tests/Celestial.Tests/Celestial.Tests.csproj`；`_evidence/round2/dotnet-build.log` | Debug 构建成功，0 warning、0 error。 |
| Build | `dotnet build tests/Celestial.Tests/Celestial.Tests.csproj`; `_evidence/round2/dotnet-build.log` | Debug build succeeded with 0 warnings and 0 errors. |
| 全量自动测试 | `dotnet test ... -p:CelestialSourceSha=<payload SHA>`；`dotnet-test-full-final.log` | 544 项：535 通过、2 失败、7 跳过；7m20s，exit 1。 |
| Full automated suite | `dotnet test ... -p:CelestialSourceSha=<payload SHA>`; `dotnet-test-full-final.log` | 544 total: 535 passed, 2 failed, 7 skipped; 7m20s, exit 1. |
| 当前源码全量复跑（两次，2026-12-03） | [复跑记录](verification-rerun-2026-12-03.md)；原始日志已存入私有源仓库。 | 每次 544 项：537 通过、7 跳过、0 失败；约 3 分 25 秒。 |
| Current-source full-suite reruns (two, 2026-12-03) | See [rerun record](verification-rerun-2026-12-03.md); the raw log is stored in the private source repo. | Each run: 537 passed, 7 skipped, 0 failed of 544; ~3m25s. |
| 新功能聚焦测试 | `dotnet-test-new-features.log` | 原始输出 18/18 通过。证据 README 另报 24/24；原始日志没有命令/筛选条件，故暂时无法确认两次计数的测试范围是否一致。后续应保存命令、筛选条件与测试清单。 |
| Focused new-feature tests | `dotnet-test-new-features.log` | Raw output shows 18/18 passed. The evidence README separately reports 24/24; without the command/filter in the raw log, it is not possible to tell whether both counts cover the same tests. Preserve the command, filter, and test list in future runs. |

旧记录中的两项失败没有源代码修复：一个是清理时目录仍被进程占用，一个是 3 秒子进程超时与 PowerShell 启动时间冲突。2026-12-03 在正确设置 Node 运行变量后完整测试两次均通过，两个旧失败用例也分别通过；这证明当前环境两次复跑成功，不证明竞态已从代码中消除。
The two failures in the old record have no source-code fix: one involved a process retaining a directory during cleanup, and one involved a 3-second subprocess timeout versus PowerShell startup latency. On 2026-12-03, two full runs passed with the required Node test-host variable set, and both old failing cases also passed individually. This establishes two successful runs in the current environment, not elimination of the races in code.

7 项 Skip 包含 Linux 原生能力、真实组播和需物理设备的 Peer 场景。跳过项不证明这些平台/场景可用。
The seven skips include Linux-native capabilities, real multicast, and peer scenarios requiring physical devices. A skipped test does not establish platform/scenario support.

## 本机运行验证
## Local runtime verification

- 桌面 Runtime 与移动 Console：状态接口为 `ONLINE`；Console `loopbackOnly=true`。
- Desktop Runtime and mobile Console: status endpoint reported `ONLINE`; Console reported `loopbackOnly=true`.
- 静态子项目目录发现五个已安装产品并成功启动；CRI `127.0.0.1:5381` 返回 HTTP 200/HEALTHY；另外四个通过真实窗口/运行进程观察。
- Static subproject registry found five installed products and launched them; CRI returned HTTP 200/HEALTHY at `127.0.0.1:5381`; the other four were observed through actual windows/running processes.
- 390×844 浏览器视口和 API 有命令/截图记录；Android API 31 真机通过 USB `adb reverse tcp:5390 tcp:5390` 显示同一回环 Console。后者不是 LAN/远程验证。
- The 390×844 browser viewport and API have command/screenshot records; a physical Android API 31 device displayed the same loopback Console through USB `adb reverse tcp:5390 tcp:5390`. This is not LAN/remote verification.
- 安装器在隔离临时根完成 CheckOnly、真实文件安装、快捷方式回读和卸载；payload 声明 self-contained。
- Installer CheckOnly, file installation, shortcut read-back, and uninstall completed under an isolated temporary root; the payload is marked self-contained.

## 截图与复现材料
## Screenshots and reproduction artifacts

作品集内只发布已遮蔽实例 UUID 的[移动 Console 截图](screenshot-mobile-console.png)。原始测试/安装/Android 日志、子进程 JSON 与其他截图保留在源项目 `_evidence/round2/`，本作品集不复制含本机路径、浏览器身份或调试数据的原始文件。应在具备同等环境时以固定 SHA 重跑；该建议不是已完成的第二机复现。
Only the [mobile Console screenshot](screenshot-mobile-console.png) with its instance UUID redacted is published in this portfolio. Raw test/install/Android logs, subprocess JSON, and other screenshots remain in the source project's `_evidence/round2/`; this portfolio does not copy raw files containing local paths, browser identity, or debug data. Re-run at the pinned SHA in an equivalent environment; this recommendation is not evidence of a second-host reproduction.

## 可靠性边界与后续验证
## Reliability boundaries and follow-up verification

源码包含串行任务调度、状态目录锁、JSONL 审计、子进程边界、产品进程真实退出/健康结果和移动 Console 的 loopback/Host/请求头检查。尚无本轮压力测试、断电/磁盘损坏恢复、完整故障注入、安全渗透、外部 Provider 调用、LAN Peer、多机 TLS 或签名发行验证。单机冒烟与自动化通过不能替代这些证据。
The source includes serial task scheduling, state-directory locks, JSONL audit, subprocess boundaries, actual product-process exit/health results, and loopback/Host/request-header checks for the mobile Console. This round has no load tests, power-loss/disk-corruption recovery, full fault injection, penetration tests, external-provider calls, LAN peers, multi-host TLS, or signed-release verification. A local smoke test and automated passes do not replace those forms of evidence.
