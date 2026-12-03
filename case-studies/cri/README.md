# Celestial Research Intelligence（CRI）
# Celestial Research Intelligence (CRI)

**领域：** 本地优先研究编排、隐私策略与可审计任务执行
**Focus:** Local-first research orchestration, privacy policy, and auditable task execution
**审阅源码：** 私有仓库 [Celestial-Research-Intelligence-CRI](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI)，固定 SHA `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`（2026-12-03 核查；公开读者需所有者授权，无法直接复现）。
**Reviewed source:** Private repository [Celestial-Research-Intelligence-CRI](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI), pinned SHA `7ceeeb6c0862d3285839a0a17e4dad6d4081875f` (checked 2026-12-03; public readers need owner-granted access and cannot reproduce directly).

## V4 后续功能提交（独立于上述固定审阅版本）
## V4 follow-up feature commit (separate from the pinned review above)

最新 `V4` 分支提交 [`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43) 已推送。该版本加入研究失败分组与人工交接清单，以及将人工整理、带 HTTPS 公共来源的因子候选导出为带 SHA-256 的 `factor-candidates.v1` JSON；它没有改变 ResearchRun 状态机或权限模型。CRI 官方 165 项测试及新导出契约 2 项 Node 测试通过。
The latest `V4` branch commit [`1b96886cbf2c084ed9af49613429b877e08eaf43`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/1b96886cbf2c084ed9af49613429b877e08eaf43) has been pushed. It adds research-failure grouping and a human handoff list, plus SHA-256 `factor-candidates.v1` JSON export for manually curated candidates with HTTPS public citations; it does not change the ResearchRun state machine or permission model. The 165 official CRI tests and 2 new Node export-contract tests passed.

候选文件由用户在 CFE 手动导入；CFE 的可选 `127.0.0.1` API 接口尚未对运行中的 CRI Host 实测，跨程序真实闭环 `NOT_RUN`。该新版本与本页开头固定的 CRI 主线审阅版本必须分开理解；旧截图也不代表新导出入口已完成 GUI 验收。
The user manually imports candidate files into CFE; CFE's optional `127.0.0.1` API has not been tested against a running CRI Host, so live cross-program closure is `NOT_RUN`. Keep this newer revision separate from the pinned mainline review stated above; the older screenshot does not verify GUI acceptance of the new export flow.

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

## 架构图
## Architecture diagram

```mermaid
flowchart LR
  C[浏览器/授权客户端<br/>Browser/authorized client] -->|HTTP + SSE| A[设备授权中间件<br/>DeviceAuthMiddleware]
  A -->|回环：local-host + 全部权限<br/>Loopback: local-host + all permissions| H[CRI Host 本机权威<br/>CRI Host local authority]
  A -->|非回环：Bearer；路由声明权限时再检查<br/>Non-loopback: Bearer; check permission when declared by route| H
  H --> Health[健康接口 /api/health<br/>健康状态与运行元数据<br/>Health and runtime metadata]
  H --> W[(本机工作区<br/>Local workspace)]
  H --> O[研究编排器<br/>Research orchestrator]
  O --> L[本地模型<br/>Local model]
  O --> P[隐私/资格确定性策略<br/>Deterministic privacy/eligibility policy]
  P -->|已脱敏、获准子任务<br/>Sanitized and eligible subtask| X[外部 Provider Worker<br/>External provider worker]
  X -->|结果作为不可信输入<br/>Treat result as untrusted input| H
```

## 关键请求流程
## Critical request flow

```mermaid
sequenceDiagram
  participant U as 用户客户端 / User client
  participant A as 设备授权中间件 / Device authorization middleware
  participant H as 本机 Host / Local Host
  participant P as 隐私策略 / Privacy policy
  participant E as 合格候选与外部 Worker / Eligible candidate and external worker
  participant S as 状态与审计 / State and audit
  U->>A: 提交研究请求 / POST research request
  A->>A: 信任回环或校验 peer Bearer；路由声明权限时再检查 / Trust loopback or validate peer Bearer; check route permission when declared
  A->>H: 放行授权请求 / Forward authorized request
  H->>S: 创建 Run 与幂等记录 / Create run and idempotency record
  H->>P: 解析数据级别、用户偏好并脱敏 / Resolve data class, preference, and sanitize
  P-->>H: 阻断或返回受限子任务 / Block or return restricted subtask
  H->>E: 只向合格候选派发 / Dispatch only to eligible candidates
  E-->>H: 返回结果/尝试回执 / Return result and attempt receipt
  H->>S: 保存事件、产物与外部审计 / Persist events, artifacts, and external audit
  H-->>U: HTTP/SSE 更新 / HTTP/SSE update
```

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

本机回环访问按“同机即信任域”处理：源码中的授权中间件不要求本地进程提供设备令牌，并赋予本机身份全部设备权限；远端配对请求使用 Bearer 令牌，路由声明权限时再做细分检查。`/api/health` 对远端设备没有额外权限等级，响应包含状态目录路径及实例/运行元数据。详见[安全边界](security-and-limitations.md)和带行级固定源码链接的[技术问答](technical-qa.md)。
Loopback access uses the whole host as its trust domain: the source authorization middleware requires no device token from local processes and grants the local identity all device permissions; paired remote requests use bearer tokens, with additional checks when a route declares a permission. `/api/health` has no additional permission tier for remote devices and returns the state-directory path plus instance/runtime metadata. See [security boundaries](security-and-limitations.md) and the [technical Q&A](technical-qa.md) with pinned line-level source links.

## 贡献、边界与证据
## Contribution, scope, and evidence

本案例依据源码、可复现测试及隔离启动观察整理，不把仓库中的较新版本报告移植到固定提交。贡献说明见[贡献记录](contribution.md)；测试命令、版本和未运行项目见[验证记录](testing-and-reliability.md)与[证据登记](evidence.md)。AI agent 仅承担编码、可行选择枚举和自动化测试；产品方向、取舍与最终决策由人工负责。
This case is based on source review, reproducible tests, and an isolated launch; reports from newer repository revisions are not attributed to the pinned commit. See the [contribution record](contribution.md), [verification record](testing-and-reliability.md), and [evidence register](evidence.md). The AI agent’s role is limited to coding, enumerating feasible choices, and automated testing; product direction, trade-offs, and final decisions remain human-owned.

系统目前未在本次审阅中验证 Android 真机、真实外部 API、负载性能或本地模型研究闭环。详细边界见[安全与限制](security-and-limitations.md)；13 个技术问题的源码分析见[技术问答](technical-qa.md)。
This review did not verify a physical Android device, real external APIs, load performance, or a local-model research loop. See [security and limitations](security-and-limitations.md) for boundaries and the source-based analysis of 13 questions in [technical Q&A](technical-qa.md).
