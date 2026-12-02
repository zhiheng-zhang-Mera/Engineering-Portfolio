# Celestial Research Intelligence（CRI）

**领域：** 本地优先研究编排、隐私策略与可审计任务执行
**审阅源码：** [`7ceeeb6c0862d3285839a0a17e4dad6d4081875f`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/tree/7ceeeb6c0862d3285839a0a17e4dad6d4081875f)

## 项目概述

CRI 是以本机 Host 为权威状态源的研究工作台。Host 保存会话、消息、运行、事件游标、幂等键和产物；浏览器及其他授权客户端通过 HTTP/SSE 与其同步。研究编排可调用本地模型处理原始问题与重构，外部候选服务只接收经隐私策略检查和脱敏后的子任务。

实现将权限判断与服务选择分开：确定性策略先解析数据级别、用户偏好、供应商能力、预算和健康状态；只有在合格集合内，决策器才选择候选。未知数据按 D2 处理，D3 阻断，`LOCAL_ONLY` 与 `D0_ONLY` 收窄范围。外部返回被视为不可信输入；派发前记录外部审计，结果不明确时可标为 `OUTCOME_UNKNOWN`，不会盲目重试。

## 架构与设计

见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程图](system-flow.mmd)。核心由 `Celestial.CRI.Host` 组合 `Intel`、`Policy`、`Platform`、`Contracts` 模块。研究工作区采用 JSON 持久化和临时文件原子替换；产物校验 SHA-256、长度及路径包含关系。研究运行状态与底层 `TaskId`、`AttemptId`、回执保持分层。

## 验证摘要

- 固定提交：`7ceeeb6c0862d3285839a0a17e4dad6d4081875f`；产品版本 `3.0.0`，协议/策略/脱敏版本分别为 `cri.schema.v1`、`cel-policy-20261009-v1`、`cri.sanitize.v1`。
- .NET SDK 10.0.401，目标 `net10.0`，发布目标 `win-x64`。
- 官方 `scripts/Test-All.ps1`：**165 项通过，0 失败，0 跳过**；Release 构建：0 警告、0 错误。
- 从固定提交启动隔离实例后，`GET /api/health` 返回 HTTP 200。状态为 `degraded`：本机 Ollama 与 `qwen3:8b` 不可用；没有提交研究任务，也没有调用外部供应商。
- [运行截图](screenshot-runtime.png)是该版本空白工作区的真实浏览器截屏，展示健康状态和隔离演示路径，不含研究问题或个人路径。

## 贡献、边界与证据

本案例依据源码、可复现测试及隔离启动观察整理，不把仓库中的较新版本报告移植到固定提交。贡献说明见[贡献记录](contribution.md)；测试命令、版本和未运行项目见[验证记录](testing-and-reliability.md)与[证据登记](evidence.md)。AI agent 仅承担编码、可行选择枚举和自动化测试；产品方向、取舍与最终决策由人工负责。

系统目前未在本次审阅中验证 Android 真机、真实外部 API、负载性能或本地模型研究闭环。详细边界见[安全与限制](security-and-limitations.md)；12 个技术问题的源码分析见[技术问答](technical-qa.md)。
