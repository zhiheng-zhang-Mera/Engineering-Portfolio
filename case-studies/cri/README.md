# Celestial Research Intelligence（CRI）
# Celestial Research Intelligence (CRI)

**领域：** 本地优先研究编排、隐私策略与可审计任务执行
**Focus:** Local-first research orchestration, privacy policy, and auditable task execution
**审阅源码：** 私有仓库 [Celestial-Research-Intelligence-CRI](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI)，固定 SHA `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`（2026-12-03 核查；公开读者需所有者授权，无法直接复现）。
**Reviewed source:** Private repository [Celestial-Research-Intelligence-CRI](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI), pinned SHA `7ceeeb6c0862d3285839a0a17e4dad6d4081875f` (checked 2026-12-03; public readers need owner-granted access and cannot reproduce directly).

## 项目概述
## Overview

CRI 是以本机 Host 为权威状态源的研究工作台。Host 保存会话、消息、运行、事件游标、幂等键和产物；浏览器及其他授权客户端通过 HTTP/SSE 与其同步。研究编排可调用本地模型处理原始问题与重构，外部候选服务只接收经隐私策略检查和脱敏后的子任务。
CRI is a research workbench whose local Host is the authority for state. The Host stores conversations, messages, runs, event cursors, idempotency keys, and artifacts; browsers and other authorized clients synchronize over HTTP/SSE. Research orchestration can use a local model for the original question and reconstruction, while external candidate services receive only subtasks checked by privacy policy and sanitized.

实现将权限判断与服务选择分开：确定性策略先解析数据级别、用户偏好、供应商能力、预算和健康状态；只有在合格集合内，决策器才选择候选。未知数据按 D2 处理，D3 阻断，`LOCAL_ONLY` 与 `D0_ONLY` 收窄范围。外部返回被视为不可信输入；派发前记录外部审计，结果不明确时可标为 `OUTCOME_UNKNOWN`，不会盲目重试。
The implementation separates authorization from service selection: deterministic policy first resolves data class, user preferences, provider capabilities, budget, and health; only then may a decision component choose within the eligible set. Unknown data is treated as D2, D3 is blocked, and `LOCAL_ONLY` / `D0_ONLY` narrow the scope. External responses are untrusted input; an external audit is recorded before dispatch, and an uncertain outcome may be marked `OUTCOME_UNKNOWN` rather than blindly retried.

## 架构与设计
## Architecture and design

见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[架构图](architecture.mmd)和[系统流程图](system-flow.mmd)。核心由 `Celestial.CRI.Host` 组合 `Intel`、`Policy`、`Platform`、`Contracts` 模块。研究工作区采用 JSON 持久化和临时文件原子替换；产物校验 SHA-256、长度及路径包含关系。研究运行状态与底层 `TaskId`、`AttemptId`、回执保持分层。
See [system design](system-design.md), [key decisions](design-decisions.md), the [architecture diagram](architecture.mmd), and the [system-flow diagram](system-flow.mmd). `Celestial.CRI.Host` composes the `Intel`, `Policy`, `Platform`, and `Contracts` modules. The research workspace persists JSON using temporary files and atomic replacement; artifacts are checked for SHA-256, length, and path containment. Research-run state remains layered above lower-level `TaskId`, `AttemptId`, and receipts.

## 验证摘要
## Verification summary

- 固定提交：`7ceeeb6c0862d3285839a0a17e4dad6d4081875f`；产品版本 `3.0.0`，协议/策略/脱敏版本分别为 `cri.schema.v1`、`cel-policy-20261009-v1`、`cri.sanitize.v1`。
- Pinned revision: `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`; product version `3.0.0`; protocol/policy/sanitization versions are `cri.schema.v1`, `cel-policy-20261009-v1`, and `cri.sanitize.v1`.
- .NET SDK 10.0.401，目标 `net10.0`，发布目标 `win-x64`。
- .NET SDK 10.0.401; target framework `net10.0`; publish target `win-x64`.
- 官方 `scripts/Test-All.ps1`：**165 项通过，0 失败，0 跳过**；Release 构建：0 警告、0 错误。
- Official `scripts/Test-All.ps1`: **165 passed, 0 failed, 0 skipped**; Release build: 0 warnings, 0 errors.
- 从固定提交启动隔离实例后，`GET /api/health` 返回 HTTP 200。状态为 `degraded`：本机 Ollama 与 `qwen3:8b` 不可用；没有提交研究任务，也没有调用外部供应商。
- An isolated instance launched from the pinned revision returned HTTP 200 for `GET /api/health`. Status was `degraded` because local Ollama and `qwen3:8b` were unavailable; no research task was submitted and no external provider was called.
- [运行截图](screenshot-runtime.png)是该版本空白工作区的真实浏览器截屏，展示健康状态和隔离演示路径，不含研究问题或个人路径。
- The [runtime screenshot](screenshot-runtime.png) is a genuine browser capture of the empty workspace at this revision. It shows health status and an isolated demo path, without research questions or personal paths.

## 贡献、边界与证据
## Contribution, scope, and evidence

本案例依据源码、可复现测试及隔离启动观察整理，不把仓库中的较新版本报告移植到固定提交。贡献说明见[贡献记录](contribution.md)；测试命令、版本和未运行项目见[验证记录](testing-and-reliability.md)与[证据登记](evidence.md)。AI agent 仅承担编码、可行选择枚举和自动化测试；产品方向、取舍与最终决策由人工负责。
This case is based on source review, reproducible tests, and an isolated launch; reports from newer repository revisions are not attributed to the pinned commit. See the [contribution record](contribution.md), [verification record](testing-and-reliability.md), and [evidence register](evidence.md). The AI agent’s role is limited to coding, enumerating feasible choices, and automated testing; product direction, trade-offs, and final decisions remain human-owned.

系统目前未在本次审阅中验证 Android 真机、真实外部 API、负载性能或本地模型研究闭环。详细边界见[安全与限制](security-and-limitations.md)；12 个技术问题的源码分析见[技术问答](technical-qa.md)。
This review did not verify a physical Android device, real external APIs, load performance, or a local-model research loop. See [security and limitations](security-and-limitations.md) for boundaries and the source-based analysis of 12 questions in [technical Q&A](technical-qa.md).
