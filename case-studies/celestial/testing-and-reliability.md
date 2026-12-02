# 测试与可靠性记录

## 固定版本

- 源码：`5f167c200778fd83dcf39cede80d98fa2079abb1`
- .NET SDK 10.0.401，目标 `net10.0` / `win-x64`
- 源码 README 标注为开发候选。

## 验证命令与结果

| 验证 | 环境/命令 | 结果 |
|---|---|---|
| 全量 .NET 测试 | 设置 `CELESTIAL_TEST_NODE=D:\Node_JS\node.exe`；`dotnet test tests\Celestial.Tests\Celestial.Tests.csproj -c Debug --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | **537 通过、0 失败、7 跳过，544 总计**，退出码 0 |
| Desktop Release 构建 | `dotnet build src\Celestial.Desktop\Celestial.Desktop.csproj -c Release --no-restore -p:CelestialSourceSha=5f167c200778fd83dcf39cede80d98fa2079abb1 --nologo` | 0 警告、0 错误 |
| 隔离 UI + Runtime | state scope、独立演示目录、回环 Mobile Console | `/api/status` 报告 `ONLINE`、固定 SHA、`loopbackOnly=true` |
| 截屏 | 真实桌面窗口捕获 | [screenshot-runtime.png](screenshot-runtime.png)，总览页运行中、任务为空 |

测试最初一次 Release 配置使用了测试辅助代码的 Debug Runtime 路径；另一次未设置仓库要求的 `CELESTIAL_TEST_NODE`。上述不是最终有效结果；最终报告的是依照仓库构建约束在 Debug 配置并设置变量后的运行。7 项为测试框架明确跳过，未计入通过数。

## 可靠性实现观察和未测事项

源码有 Runtime 单实例互斥、状态目录锁、串行任务门、校验失败拒绝策略、审计 JSONL、独立 worker 和协议/哈希握手。此次未执行真实子项目任务、远程配对、断电恢复、压力、渗透或多设备兼容性测试。其他提交上的 CI/evidence 记录保留在[证据登记](evidence.md)，不并入固定 SHA 结果。
