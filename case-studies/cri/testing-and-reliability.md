# 测试与可靠性记录

## 固定版本与环境

- 源码提交：`7ceeeb6c0862d3285839a0a17e4dad6d4081875f`
- 产品版本：`Celestial.CRI.Host 3.0.0`；协议 `cri.schema.v1`
- SDK：.NET 10.0.401；目标 `net10.0` / `win-x64`
- 本次构建注入的 `CelestialSourceSha` 与审阅提交一致。

## 实际执行结果

| 验证 | 执行 | 结果 |
|---|---|---|
| 官方测试脚本 | `scripts/Test-All.ps1` | 4 个测试程序集合计 **165 通过、0 失败、0 跳过**，退出码 0 |
| Release 构建 | `dotnet build src/Celestial.CRI.Host/Celestial.CRI.Host.csproj -c Release --no-restore -p:CelestialSourceSha=7ceeeb6c0862d3285839a0a17e4dad6d4081875f --nologo` | 0 警告、0 错误 |
| 隔离启动 | Release Host，`127.0.0.1:15381`，独立状态目录 | `GET /api/health` HTTP 200；服务返回版本和固定 SHA |
| UI 检查 | Edge 打开本机页面 | 截图成功，无页面脚本错误；见 [截图](screenshot-runtime.png) |

健康端点的 `status=degraded` 是预期观察结果：本机 Ollama 未运行，`qwen3:8b` 不可用。此隔离运行没有提交真实研究、安装模型或访问外部供应商。

## 可靠性实现观察

源码包含事件序号/游标同步、幂等键、原子替换存储、产物完整性校验、外部审计和 attempt 回执。这些是代码结构观察；本次没有执行断电恢复、并发压力、故障注入或跨设备真机验证。仓库附带较新提交的记录仅作为其自身版本证据，不并入本次固定 SHA 的测试结论。
