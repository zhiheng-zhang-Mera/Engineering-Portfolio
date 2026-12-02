# CRI 证据登记

## 固定源码

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/tree/7ceeeb6c0862d3285839a0a17e4dad6d4081875f)
- Host 版本 `3.0.0`；策略 `cel-policy-20261009-v1`；脱敏 `cri.sanitize.v1`；提示模板 `cri.prompt.20261112.1`。
- SDK 10.0.401；`net10.0`；`win-x64`。

## 本次固定版本验证

- `scripts/Test-All.ps1`：**165 通过，0 失败，0 跳过**。
- Release Host 构建：**0 警告、0 错误**。
- 隔离回环启动：`GET /api/health` 返回 HTTP 200，Host 报告固定 SHA；状态 `degraded`，因为 Ollama / `qwen3:8b` 不可用。
- 未提交研究任务、未调用外部服务；[浏览器截图](screenshot-runtime.png)展示空白演示工作区。

## 证据边界

源码附带的 `round2` 材料涉及后续提交及已运行的本地模型流程，不能当作此处固定 SHA 的运行记录。它们报告的 Android 真机、外部 API、性能/负载项目本次均未验证。本登记只引用当前固定 SHA 的新鲜测试、Release 构建与隔离 UI 启动。
