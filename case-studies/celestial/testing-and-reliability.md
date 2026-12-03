# 测试与可靠性记录
# Testing and reliability record

## 固定版本
## Pinned version

- 源码：`5f167c200778fd83dcf39cede80d98fa2079abb1`
- Source revision: `5f167c200778fd83dcf39cede80d98fa2079abb1`.
- .NET SDK 10.0.401，目标 `net10.0` / `win-x64`
- .NET SDK 10.0.401; targets `net10.0` / `win-x64`.
- 源码 README 标注为开发候选。
- The source README labels this a development candidate.

## 验证命令与结果
## Verification commands and results

| 验证<br>Check | 环境/命令<br>Environment/command | 结果<br>Result |
|---|---|---|
| 全量 .NET 测试 | 设置 `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe`；`dotnet test tests\Celestial.Tests\Celestial.Tests.csproj -c Debug --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | **537 通过、0 失败、7 跳过，544 总计**，退出码 0 |
| Full .NET test suite | Set `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe`; run `dotnet test tests\Celestial.Tests\Celestial.Tests.csproj -c Debug --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | **537 passed, 0 failed, 7 skipped, 544 total**; exit code 0 |
| Desktop Release 构建 | `dotnet build src\Celestial.Desktop\Celestial.Desktop.csproj -c Release --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | 0 警告、0 错误 |
| Desktop Release build | `dotnet build src\Celestial.Desktop\Celestial.Desktop.csproj -c Release --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | 0 warnings, 0 errors |
| 隔离 UI + Runtime | 独立 state scope、演示目录、回环 Mobile Console | `/api/status` 报告 `ONLINE`、固定 SHA、`loopbackOnly=true` |
| Isolated UI + Runtime | Separate state scope, demo directory, loopback Mobile Console | `/api/status` reported `ONLINE`, the pinned SHA, and `loopbackOnly=true` |
| 截屏 | 真实桌面窗口捕获 | [screenshot-runtime.png](screenshot-runtime.png)，总览页运行中、任务为空 |
| Screenshot | Captured actual desktop window | [screenshot-runtime.png](screenshot-runtime.png), overview page running with no tasks |

测试最初一次 Release 配置使用了测试辅助代码的 Debug Runtime 路径；另一次未设置仓库要求的 `CELESTIAL_TEST_NODE`。上述不是最终有效结果；最终报告的是依照仓库构建约束在 Debug 配置并设置变量后的运行。7 项为测试框架明确跳过，未计入通过数。
An initial Release-config test used the test helper’s Debug Runtime path; another attempt omitted the repository-required `CELESTIAL_TEST_NODE`. Neither is the final result. The reported run used Debug configuration and set the required variable according to repository build constraints. Seven tests were explicitly skipped by the test framework and are not counted as passed.

## 可靠性实现观察和未测事项
## Reliability observations and untested areas

源码有 Runtime 单实例互斥、状态目录锁、串行任务门、校验失败拒绝策略、审计 JSONL、独立 worker 和协议/哈希握手。此次未执行真实子项目任务、远程配对、断电恢复、压力、渗透或多设备兼容性测试。其他提交上的 CI/evidence 记录保留在[证据登记](evidence.md)，不并入固定 SHA 结果。
The source includes Runtime single-instance mutexing, state-directory locks, a serial task gate, rejection of invalid state, JSONL auditing, isolated workers, and protocol/hash handshakes. This review did not run real subproject tasks, remote pairing, power-loss recovery, stress tests, penetration tests, or multi-device compatibility tests. CI/evidence records from other revisions are kept in the [evidence register](evidence.md) and are not included in the pinned-SHA results.
