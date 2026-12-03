# 计划书验收跟踪
# Portfolio plan acceptance tracker

本页按《Engineering Portfolio v0.3》最终交付的十项标准逐条核对当前仓库。状态只描述作品集材料与本次可访问证据，不代表独立审计或项目本身已达到生产级。
This page checks the repository against the ten final-delivery criteria in *Engineering Portfolio v0.3*. Status describes the portfolio materials and evidence accessible in this review; it is not an independent audit or a claim that the projects are production-ready.

## 验收状态
## Acceptance status

| # | 计划书标准<br>Plan criterion | 状态<br>Status | 当前证据与差距<br>Evidence and gap |
|---|---|---|---|
| 1 | 六案均有实质技术文档<br>Substantive technical documentation for all six cases | **已满足（文档层面）**<br>Met (documentation) | 六个案例均提供系统设计、设计决策、限制、贡献与技术问答等材料。资料深度不能替代源代码可读性；Throne/CRI 源仓库仍为私有。<br>All six cases include system design, decisions, limitations, contribution, and technical Q&A. Documentation depth does not replace source access; the Throne/CRI repositories remain private. |
| 2 | 六案均有证据登记及清晰边界<br>Evidence registers and boundaries for all six cases | **已满足（现有记录范围）**<br>Met (available records) | 六案均有 `evidence.md`，记录固定版本、测试/运行情况和未验证项；部分原始运行日志与私有源不可公开复核。<br>All six have `evidence.md` pages recording pinned revisions, test/runtime results, and unverified areas; some raw logs and private source cannot be independently reviewed publicly. |
| 3 | 架构图与源码一致<br>Architecture diagrams consistent with source | **部分满足**<br>Partial | 六案均有架构图；部分案例另有流程图。本轮 CRI 首页新增可由 GitHub Markdown 渲染的 Mermaid 图，独立 `.mmd` 源稿同步更新；本机未安装 Mermaid CLI，尚未目视核对 GitHub 渲染效果，也没有独立工程师逐图签核。<br>All six have architecture diagrams and some also have flow diagrams. This round added Mermaid diagrams to the CRI README for GitHub Markdown rendering and updated the separate `.mmd` source; Mermaid CLI is not installed locally, so GitHub rendering has not been visually checked and no independent engineer has signed off every diagram. |
| 4 | 六案均有完整技术问答<br>Complete technical Q&A for all six cases | **已满足（作品集覆盖范围）**<br>Met (portfolio scope) | 各案有实质问答并说明取舍/限制；“完整”不代表能回答未公开的实现细节或候选人经历问题。<br>Each case has substantive answers explaining trade-offs and limits; “complete” does not mean unpublished implementation details or candidate-history questions are answered. |
| 5 | 个人贡献说明一致<br>Consistent contribution statements | **部分满足**<br>Partial | 全局贡献矩阵统一了已声明职责、AI agent 授权、外部贡献与未知项；Boss、DS-Hns 的历史验收归属矛盾仍缺 session/审批资料。<br>The global matrix aligns stated responsibilities, AI-agent authorization, external contributions, and unknowns. Historical acceptance-attribution discrepancies for Boss and DS-Hns still lack session/approval records. |
| 6 | 全局技能矩阵链接证据<br>Global skills matrix links to evidence | **已满足（案例证据映射）**<br>Met (case evidence mapping) | 技能矩阵链接至案例并标注成熟度；它不是候选人能力认证、雇佣履历或个人交付比例。<br>The matrix links to cases and labels evidence maturity; it is not a candidate competency certification, employment history, or personal-delivery percentage. |
| 7 | 跨项目分析完成<br>Cross-project analysis complete | **已满足（对照分析）**<br>Met (comparative analysis) | 已比较系统边界、编排、运行隔离、证据链、授权、失败表示和来源可见性；不据此推断代码继承或时间性成长。<br>The analysis compares system boundaries, orchestration, runtime isolation, evidence chains, authorization, failure representation, and source visibility; it does not infer code lineage or chronological growth. |
| 8 | 首页支持三条主要职业方向<br>Landing page supports three primary career tracks | **已满足（导航层面）**<br>Met (navigation) | 首页及职业方向索引提供六方向导航；页面不证明正式从业经历，也不提供职位匹配结论。<br>The home page and career-track index provide navigation across six tracks; they do not prove employment experience or role fit. |
| 9 | 链接与披露边界已审核<br>Links and disclosure boundaries reviewed | **部分满足**<br>Partial | 已明确公开/私有仓库、测试版本差异和贡献边界；本轮复核相关 Boss 链接及作品集相对链接，但没有对每个外链做全量可用性审计。<br>Public/private repositories, test-revision differences, and attribution boundaries are stated. This round checked relevant Boss links and portfolio-relative links, but did not audit every external URL. |
| 10 | 完成最终独立技术审阅<br>Final independent technical review completed | **未满足**<br>Not met | 当前为资料维护者的自审，不能冒充独立审阅。需要未参与材料编写的工程师按固定版本核对关键架构、测试与归属主张。<br>This is a maintainer self-review, not an independent review. An engineer who did not write the materials must check key architecture, test, and attribution claims against pinned revisions. |

## 本轮新增核对：Boss ExecutionGate
## New review this round: Boss ExecutionGate

固定提交的 capability boundary inventory 将 ExecutionGate 与 execution-kind 映射标为 `mapped`；该表同时说明 authorizer 是通过 `ExecutionGateOptions.authorizer` 选择性接线。主进程在 `main.ts` 用无参数 `new ExecutionGate()` 构造 `MainCommander`，故默认主流程没有启用这项 capability 检查。此判断有固定源码行链接，已同步到 Boss 安全说明、技术问答、证据登记和首页。
At the pinned revision, the capability boundary inventory marks ExecutionGate and execution-kind mapping as `mapped`; the same inventory says authorizer wiring is opt-in through `ExecutionGateOptions.authorizer`. The main process constructs `MainCommander` with `new ExecutionGate()` and no options, so the default main flow does not enable this capability check. This finding is linked to pinned source lines and is reflected in the Boss security page, technical Q&A, evidence register, and README.

该结论只针对默认注入状态，不表示 ExecutionGate 本身没有授权实现，也不表示清单中的其他 legacy / out-of-scope 边界均不安全。逐个副作用入口是否经过相应控制仍未全面验证。
This conclusion applies to the default dependency wiring. It does not mean ExecutionGate lacks authorization logic, nor does it mean every other legacy/out-of-scope boundary is unsafe. Whether each side-effect entry point passes through the relevant controls remains incompletely verified.

## 下一步所需的外部材料
## External material needed next

- 由未参与作品集编写的资深工程师独立复核，并记录具体提交、问题与结论。
- Independent review by a senior engineer who did not write the portfolio, recording the exact revisions, findings, and conclusions.
- Boss、DS-Hns 历史 Agent 验收职责对应的授权/session 记录，或项目负责人确认其无法提供。
- Authorization/session records for historical Boss and DS-Hns Agent acceptance responsibilities, or confirmation from the project owner that they cannot be supplied.
- 候选人级岗位目标、可核验个人交付与业务/用户影响数据；当前仓库没有足够材料推断这些信息。
- Candidate-level target roles, auditable personal deliverables, and business/user impact; the current repositories do not provide enough evidence to infer them.
- 候选人确认的职业联系信息。现已提供公开 GitHub 账号入口以定位账号，但没有公开邮箱/电话或保证可用的直接私信渠道。
- Candidate-confirmed professional contact details. A public GitHub account link is now available for account discovery, but no email/phone or guaranteed direct-messaging channel is published.
- 对所有架构图进行渲染、链接和披露边界的独立终检。
- Independent final check of diagram rendering, links, and disclosure boundaries across all cases.

## 本轮新增：CRI API 授权边界细读
## Added this round: focused review of CRI API authorization

固定源码显示：loopback 请求被赋予 `local-host` 身份及全部 `DevicePermission`；非回环 `/api` 请求需有效 Bearer 设备令牌，路由权限则由 endpoint metadata 决定。`/api/health` 未声明 route-specific `RequiredPermission`，但也没有匿名标记；任何非回环调用仍需全局设备令牌。健康响应包含 `stateRoot`、实例信息、引擎失败详情和计数。该发现已加入 CRI 架构图、安全说明、关键设计决策、README、证据登记和第 13 个技术问答；仅为源码核对，远端运行行为尚未实测。
Pinned source shows that loopback calls receive the `local-host` identity and all `DevicePermission` values; non-loopback `/api` requests need a valid bearer device token, and route permissions are determined by endpoint metadata. `/api/health` declares no route-specific `RequiredPermission` and is not anonymous; non-loopback callers still need the global device token. The health response contains `stateRoot`, instance details, engine failures, and counts. The finding is reflected in the CRI architecture diagram, security notes, key design decision, README, evidence register, and thirteenth technical Q&A; this is source review only, and remote runtime behavior was not exercised.
