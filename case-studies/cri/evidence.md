# CRI 证据登记
# CRI evidence register

## 固定源码
## Pinned source

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/tree/7ceeeb6c0862d3285839a0a17e4dad6d4081875f)
- [Public repository at the pinned revision](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/tree/7ceeeb6c0862d3285839a0a17e4dad6d4081875f)
- Host 版本 `3.0.0`；策略 `cel-policy-20261009-v1`；脱敏 `cri.sanitize.v1`；提示模板 `cri.prompt.20261112.1`。
- Host version `3.0.0`; policy `cel-policy-20261009-v1`; sanitization `cri.sanitize.v1`; prompt template `cri.prompt.20261112.1`.
- 工具链：SDK 10.0.401；`net10.0`；`win-x64`。
- Toolchain: SDK 10.0.401; `net10.0`; `win-x64`.

## 本次固定版本验证
## Verification at this pinned revision

- `scripts/Test-All.ps1`：**165 通过，0 失败，0 跳过**。
- `scripts/Test-All.ps1`: **165 passed, 0 failed, 0 skipped**.
- Release Host 构建：**0 警告、0 错误**。
- Release Host build: **0 warnings, 0 errors**.
- 隔离回环启动：`GET /api/health` 返回 HTTP 200，Host 报告固定 SHA；状态 `degraded`，因为 Ollama / `qwen3:8b` 不可用。
- Isolated loopback launch: `GET /api/health` returned HTTP 200 and the Host reported the pinned SHA; status was `degraded` because Ollama / `qwen3:8b` was unavailable.
- 未提交研究任务、未调用外部服务；[浏览器截图](screenshot-runtime.png)展示空白演示工作区。
- No research task was submitted and no external service was called; the [browser screenshot](screenshot-runtime.png) shows the empty demo workspace.

## 证据边界
## Evidence boundaries

源码附带的 `round2` 材料涉及后续提交及已运行的本地模型流程，不能当作此处固定 SHA 的运行记录。它们报告的 Android 真机、外部 API、性能/负载项目本次均未验证。本登记只引用当前固定 SHA 的新鲜测试、Release 构建与隔离 UI 启动。
The source repository’s `round2` materials concern later revisions and a local-model flow; they are not runtime records for the pinned SHA here. Android-device, external-API, and performance/load items reported there were not verified in this review. This register cites only fresh tests, a Release build, and an isolated UI launch at the pinned SHA.
