# 招聘方常见问题
Recruiter FAQ

## 候选人的教育与技术方向是什么？
## What is the candidate's educational background and technical focus?

作品集可核验的教育背景为英属哥伦比亚大学计算机科学学士，以及墨尔本大学计算机科学研究生阶段学习。项目主题包括桌面平台、运行时/进程边界、本地 AI 系统、Agent 工具、研究工程与科学软件。该仓库是通用型个人介绍，不以单一目标职位筛选。
The portfolio states a BSc in Computer Science from the University of British Columbia and postgraduate Computer Science study at the University of Melbourne. Project themes include desktop platforms, runtime/process boundaries, local AI systems, agent tooling, research engineering, and scientific software. This is a general personal introduction, not filtered for one target role.

## 3 分钟内应先看哪些材料？
## What should I read first in three minutes?

先看[首页](README.md)的六个案例结果，再看[项目索引](PROJECT-INDEX.md)和[技能与证据矩阵](SKILL-MATRIX.md)。首页列出了固定提交的已通过、失败、跳过和降级情况，可据此挑选值得深读的案例。
Start with the six case snapshots on the [home page](README.md), then the [project index](PROJECT-INDEX.md) and [skills/evidence matrix](SKILL-MATRIX.md). The home page lists passed, failed, skipped, and degraded results at pinned revisions so you can select cases for deeper review.

## 测试与运行结果如何核验？
## How can I verify test and runtime results?

每个重点案例链接到固定源码 SHA、验证记录和证据登记。请以案例页为准；不同 SHA、不同机器或 CI 的结果不会合并。跳过、失败、未运行与环境限制均需单独阅读。重点入口：[Celestial Throne](case-studies/celestial/evidence.md)、[CRI](case-studies/cri/evidence.md)、[Codex Boss](case-studies/boss/evidence.md)、[Utopia](case-studies/utopia/evidence.md)、[DS-Hns](case-studies/ds-hns/evidence.md)、[Drug Simulator](case-studies/drug-simulator/evidence.md)。
Each featured case links to a pinned source SHA, verification record, and evidence register. Use the case page as the source of truth; results from different SHAs, machines, or CI runs are not combined. Read skipped, failed, unrun checks and environment limits separately. Key registers: [Celestial Throne](case-studies/celestial/evidence.md), [CRI](case-studies/cri/evidence.md), [Codex Boss](case-studies/boss/evidence.md), [Utopia](case-studies/utopia/evidence.md), [DS-Hns](case-studies/ds-hns/evidence.md), and [Drug Simulator](case-studies/drug-simulator/evidence.md).

## 哪些成果可归于候选人本人？
## Which outcomes are attributable to the candidate?

候选人于 2026-12-03 声明，其 GitHub 账号下所有仓库和项目均由本人所有并交付，例外为 `machine-learning-health` 与 `310database`。当前索引中前者对应 [Machine-Learning-for-Health-Group-Project](https://github.com/zhiheng-zhang-Mera/Machine-Learning-for-Health-Group-Project)；`310database` 与现有 [301DataBaseProject](https://github.com/zhiheng-zhang-Mera/301DataBaseProject) 是否为同一项目尚待确认。此为候选人自述，不等于逐项提交/工时/影响独立审计。Throne Git author 字段有 169 次记录，其中 166 次使用公开仓库账号名；该比例仍不等于工作量、代码量或成果影响。Throne 还有一条 `Celestial Agent` 标签的文档提交，与 AI 授权说明的关系待核。详见[个人贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)。
On 2026-12-03, the candidate stated that they personally own and delivered every repository/project under their GitHub account, except `machine-learning-health` and `310database`. The first currently maps to [Machine-Learning-for-Health-Group-Project](https://github.com/zhiheng-zhang-Mera/Machine-Learning-for-Health-Group-Project); whether `310database` is the same as the existing [301DataBaseProject](https://github.com/zhiheng-zhang-Mera/301DataBaseProject) remains unconfirmed. This is a candidate self-report, not an independent audit of individual commits, effort, or impact. Throne's Git author field has 169 records, 166 using the public account handle; this still does not measure effort, code share, or outcome impact. One Throne documentation commit uses a `Celestial Agent` label whose relationship to the stated AI authorization remains unresolved. See the [personal contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md).

六案中人工/Agent 角色陈述、旧材料冲突和外部贡献未知项集中见[个人贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)。特别是 Boss 与 DS-Hns 的旧文档曾把自验收/匿名审查归给 Agent，与后来明确的 Agent 授权范围不一致；Throne 另有一条 Agent author 标签文档提交。它们均保留为待核历史差异，而不是强行归类。
See the [personal contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md) for human/Agent role statements, conflicts in older materials, and unknown external contributions across the six cases. In particular, older Boss and DS-Hns documents assigned self-acceptance/anonymous review to Agents, outside the later explicit Agent authorization; Throne also has one Agent-author-labeled documentation commit. These remain unresolved historical discrepancies rather than being forced into an attribution category.

## 使用了 AI 吗？决策由谁负责？
## Was AI used, and who made the decisions?

项目负责人说明 AI agent 的授权范围是编码、列举可行选择和自动化测试；产品/架构取舍由人工决定。但 Throne Git 历史中有一条本地 `Celestial Agent` author 标签的文档提交，标签是否对应 AI、是否经人工审批尚未核验。案例按固定版本披露；如需判断个人熟练度，应通过工作样本和技能评估确认，不能从 AI 协助本身推断独立性。
The project owner states that AI agents are authorized for coding, enumerating feasible options, and automated testing, while humans decide product/architecture trade-offs. However, Throne's Git history has one documentation commit under a local `Celestial Agent` author label; whether that label maps to AI and whether a human approved the change are unverified. Cases disclose pinned revisions. Assess individual proficiency through work samples and skills evaluation; do not infer independence from AI use alone.

## 哪些项目还存在风险或未验证项？
## Which projects have remaining risks or unverified areas?

首页摘要已列出目前最显著的失败、跳过和 degraded 状态。Throne 发布 payload 的历史全量记录有 2 项失败、7 项跳过；当前代码 HEAD 后续两次全量复跑各有 537 项通过、7 项跳过、0 项失败。旧时序/清理失败没有代码修复，因此竞态仍可能重现。聚焦测试原始日志显示 18/18，证据 README 另报 24/24，但日志未保存命令/筛选条件，不能确认两者范围是否相同。详见[复跑记录](case-studies/celestial/verification-rerun-2026-12-03.md)。其他显著项包括 Codex Boss 的 5 项失败及执行授权门风险、Utopia 的 3 项失败和 degraded 网关、DS-Hns 在 Node 24 的 1 项失败及依赖安全告警、CRI 本机模型缺失导致 degraded。案例验证页说明是否在其他环境复核；不能把这些状态理解为已解决。
The home page surfaces the most visible failures, skips, and degraded states. Throne's published payload has a historical record of two failures and seven skips; two later full-suite runs at current code HEAD each had 537 passes, seven skips, and zero failures. The old timing/cleanup failures have no code fix, so they could recur. The focused-test raw log shows 18/18, while the evidence README separately reports 24/24; because the log lacks its command/filter, it is unclear whether both cover the same scope. See the [rerun record](case-studies/celestial/verification-rerun-2026-12-03.md). Other significant items include five failures and an execution-authorization-gate risk in Codex Boss; three failures and a degraded gateway in Utopia; one Node 24 failure and dependency advisories in DS-Hns; and CRI degradation because the local model was unavailable. Case verification pages state whether another environment was checked; these issues should not be assumed resolved.

## 如何比较六个案例的工程证据？
## How should I compare evidence across the six cases?

请查看[跨项目工程分析](CROSS-PROJECT-ENGINEERING-ANALYSIS.md)：它按系统边界、固定验证、未闭环风险、仓库可见性和个人归属并列比较。不同语言、测试套件和运行环境的计数不能相加或作为统一质量排名；通过测试也不等于端到端可用、科学有效或由候选人独立完成。
See the [cross-project engineering analysis](CROSS-PROJECT-ENGINEERING-ANALYSIS.md), which compares system boundaries, pinned verification, open risks, repository visibility, and attribution. Counts from different languages, test suites, and runtime environments cannot be summed or treated as a common quality ranking. Passing tests also do not establish end-to-end usability, scientific validity, or independent candidate ownership.

## Drug Simulator 的暴露曲线代表真实药代预测吗？
## Does the Drug Simulator exposure curve represent a real pharmacokinetic prediction?

不代表。固定版本使用合成一室静脉推注公式，给药时刻按给药后语义计入新一剂；它与真实药物证据和交互效应预测分开。超过 2048 个显示采样点时会降采样，可能丢失给药边界，因此图表也不用于峰值检测。详见[数值核技术问答](case-studies/drug-simulator/technical-qa.md)。
No. The pinned version uses a synthetic one-compartment IV-bolus formula and includes a new dose at the dose event under post-dose semantics; it is separate from real-drug evidence and interaction-effect prediction. More than 2048 display points trigger downsampling that may lose dose boundaries, so the chart is not for peak detection. See the [numerical-kernel technical Q&A](case-studies/drug-simulator/technical-qa.md).

## Drug Simulator 报告的哈希可以认证来源或代码版本吗？
## Can Drug Simulator report hashes authenticate sources or the code version?

不能。它们指纹化输入与目录数据，但没有签名，也没有记录生成报告的源码提交或发行二进制哈希。schema/simulator 版本字段不是唯一构建标识；审计复现还需要固定代码提交、依赖和运行命令。详见[技术问答](case-studies/drug-simulator/technical-qa.md)。
No. They fingerprint inputs and catalog data, but are unsigned and do not record the source commit or release-binary hash that generated the report. Schema/simulator version fields are not unique build identifiers; auditable reproduction also requires a pinned code revision, dependencies, and run command. See the [technical Q&A](case-studies/drug-simulator/technical-qa.md).

## Drug Simulator 的 PGx 研究页会发送个人输入吗，能给出个体预测吗？
## Does the Drug Simulator PGx research view send personal inputs or produce an individual prediction?

固定实现中的刷新按钮请求预设公共来源并保存本机快照；估算参数不进入来源 URL。该模块只计算限定域内的研究性组均值，范围外输入/未实现表型会拒绝，输出明示未验证临床预测且没有个人区间。它不是患者风险、疗效或剂量建议。快照检查也不认证来源真实性或授权状态。见[技术问答](case-studies/drug-simulator/technical-qa.md)。
In the pinned implementation, the refresh button requests predefined public sources and stores a local snapshot; estimate inputs are not placed in source URLs. The module computes only a research group mean within a constrained domain, rejects out-of-domain inputs/unimplemented phenotypes, and states that clinical prediction is unvalidated with no individual interval. It is not patient risk, efficacy, or dosing advice. Snapshot checks also do not authenticate source authenticity or licensing status. See the [technical Q&A](case-studies/drug-simulator/technical-qa.md).

## Throne、CRI 与 Drug Simulator 是一个集成系统吗？
## Are Throne, CRI, and Drug Simulator one integrated system?

不是。Throne 有静态子项目目录，能发现并启动 CRI、Drug Simulator 等独立安装产品；第二轮在本机观察到这两个产品的真实启动/健康结果。现有证据不证明它们共享数据库、会话、任务协议或科学数据流。查看[Celestial 系列导览](case-studies/celestial/series-overview.md)及三个独立案例的固定版本。
No. Throne has a static subproject registry that discovers and launches independently installed products such as CRI and Drug Simulator; the second round observed actual local launches/health results for these products. Available evidence does not show shared databases, sessions, task protocols, or scientific-data flows. See the [Celestial Series Overview](case-studies/celestial/series-overview.md) and the pinned revision for each separate case.

## Throne 显示 `HEALTHY` 或 `RUNNING`，分别能说明什么？
## What do Throne's `HEALTHY` and `RUNNING` statuses establish?

它们是启动后有界观察器的结果。CRI 的 `HEALTHY` 是固定 loopback URL 返回 HTTP 2xx；该探测没有绑定本次启动的进程 ID。`RUNNING` 表示观察到期限结束仍无退出/窗口信号且无成功健康响应，观察器不因此杀掉进程。源码和测试范围见[技术问答](case-studies/celestial/technical-qa.md)。
They are results from a bounded post-launch observer. CRI's `HEALTHY` means a fixed loopback URL returned HTTP 2xx; the probe is not tied to this launch's process ID. `RUNNING` means the observation window ended without an exit/window signal or successful health response, and the observer does not kill the process. See the [technical Q&A](case-studies/celestial/technical-qa.md) for source and test scope.

## 招聘方能否公开访问并复核所有 Celestial 源码？
## Can recruiters publicly inspect all Celestial source code?

不能。核查于 2026-12-03，Celestial Throne 与 CRI 源仓库为私有，需所有者授权；Celestial Drug Simulator 源仓库为公开。作品集公开脱敏架构、结果和截图摘要，不包含 Throne/CRI 原始测试日志。请勿把私有仓库的 SHA 链接理解为公开可访问。
No. As checked on 2026-12-03, the Celestial Throne and CRI source repositories are private and require owner-granted access; the Celestial Drug Simulator repository is public. The portfolio publishes redacted architecture, result, and screenshot summaries, not raw Throne/CRI test logs. SHA links to private repositories should not be mistaken for public access.

## 会跳过面试立刻录用吗？
## Would I hire immediately without an interview?

目前愿意，主观意愿约 52%。候选人声明账号下几乎所有项目均由本人所有并交付；Throne 当前代码 HEAD 的全量测试在正确配置下两次各有 537 项通过、7 项跳过、0 项失败，且已有桌面与 Android 运行记录。这些材料足以让我接受免面试 offer 的工程风险；仍会做常规身份和工作资格核验。实时沟通与协作表现未被作品集证明，因此意愿只略高于门槛。内部推荐和岗位专精不作为门槛。
Yes, with subjective willingness of about 52%. The candidate states that they personally own and delivered nearly every project on the account; the full suite at Throne current code HEAD passed twice with 537 tests, 7 skips, and 0 failures per run under the correct configuration, alongside recorded desktop/Android runtime evidence. I consider this sufficient to accept the engineering risk of an interview-free offer, subject to routine identity and work-eligibility checks. The portfolio does not prove live communication or collaboration, so willingness only narrowly clears the threshold. Role specialization and internal referral are not gates.

## 即使没有岗位专精，是否愿意按培养型岗位发 offer？
## Would I offer a training-oriented role without requiring prior specialization?

是，培养路径的主观意愿为 100%。候选人不需要预先达到某个单一岗位专精标准；我愿意在常规双向沟通确认职责与培养安排、并完成法定资格核验后发出培养型 offer。候选人的跨领域项目广度及其账号级所有权/交付自述，为培养路径提供了足够依据；`machine-learning-health` 与 `310database` 两项例外及数据库项目名映射仍按自述边界记录。可参照[通用 30/60/90 天培养方案](DEVELOPMENT-PLAN.md)，由团队结合真实职责选定任务和指标。100%表示在该培养路径定义下确定愿意发 offer，不是录用概率，也不代表已有具体职位或已发 offer；内部推荐不作为条件。
Yes: subjective willingness for the training path is 100%. The candidate need not already meet a single role-specialization standard; I am willing to make a training-oriented offer after ordinary two-way discussion confirms responsibilities and training arrangements and required eligibility checks are complete. The breadth of cross-domain projects and the account-level ownership/delivery statement provide sufficient basis for that path; the `machine-learning-health` and `310database` exceptions and unresolved database-project name mapping remain documented as stated. The [general 30/60/90-day development plan](DEVELOPMENT-PLAN.md) can guide tasks and measures chosen by the team for the actual responsibilities. 100% means definite willingness to make an offer under this path, not a hiring probability, and does not imply a specific opening exists or an offer has already been made; internal referral is not a condition.

## 内部推荐会影响这项评估吗？
## Does an internal referral affect this assessment?

不会。是否愿意进入培养型 offer 流程根据公开项目、候选人自述和培养可行性判断；内部推荐不是评估标准。身份与工作资格仍属于实际雇佣流程中的常规核验。
No. Willingness to consider a training-oriented offer is based on public projects, the candidate's statement, and training feasibility; internal referral is not an evaluation criterion. Identity and work eligibility remain routine employment checks.

## 如何联系候选人或索取补充材料？
## How can I contact the candidate or request additional material?

可以先查看公开 [GitHub 账号 @zhiheng-zhang-Mera](https://github.com/zhiheng-zhang-Mera) 及其公开项目。该账号与本作品集链接的源仓库 owner/author handle 相符，可用于找到公开账号，但本身不是法律身份核验，也不保证 GitHub 私信可用。个人邮箱、电话和候选人确认的职业联系方式仍未提供；不要从提交元数据推断这些信息。
You can start from the public [GitHub account @zhiheng-zhang-Mera](https://github.com/zhiheng-zhang-Mera) and its public projects. The account matches the owner/author handle of the source repositories linked here and can locate the public account, but it is not legal-identity verification and does not guarantee GitHub direct messaging. A personal email, phone number, or candidate-confirmed professional contact remains unavailable; do not infer such details from commit metadata.
