# 招聘方常见问题
Recruiter FAQ

## 候选人的教育与技术方向是什么？
## What is the candidate's educational background and technical focus?

作品集可核验的教育背景为英属哥伦比亚大学计算机科学学士，以及墨尔本大学计算机科学研究生阶段学习。项目主题包括桌面平台、运行时/进程边界、本地 AI 系统、Agent 工具、研究工程与科学软件。作品集没有说明毕业日期或目标职位。
The portfolio states a BSc in Computer Science from the University of British Columbia and postgraduate Computer Science study at the University of Melbourne. Project themes include desktop platforms, runtime/process boundaries, local AI systems, agent tooling, research engineering, and scientific software. Graduation dates and target role are not stated.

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

当前资料没有能支持个人代码份额或量化业务影响的项目级审计记录。各案例的贡献页给出可陈述的范围和未知项；不能把测试总数、提交数或仓库作者标签当作个人成果。AI agent 只承担编码、可行选择枚举、自动化测试；方案选择和最终决策由人工负责。请从[项目索引](PROJECT-INDEX.md)进入六个案例的贡献页。
The available materials do not include project-level audit records that support individual code shares or quantified business impact. Each case's contribution page states the supportable scope and unknowns; test counts, commit counts, or repository author labels are not personal outcomes. AI agents are limited to coding, enumerating feasible options, and automated testing; humans own solution choices and final decisions. Follow the [project index](PROJECT-INDEX.md) to the six case contribution pages.

## 使用了 AI 吗？决策由谁负责？
## Was AI used, and who made the decisions?

是。AI agent 的使用边界是编码、列举可行选择和自动化测试，不承担产品/架构取舍的最终决策。各案例按固定版本披露；如需判断个人熟练度，应通过工作样本讨论和技能评估验证，而不从 AI 协助这一事实推断能力或独立性。
Yes. AI agents were used for coding, enumerating feasible options, and automated testing, not for final product/architecture decisions. Cases disclose the pinned revision. To assess individual proficiency, use a work-sample discussion and skills evaluation rather than inferring ability or independence from AI use alone.

## 哪些项目还存在风险或未验证项？
## Which projects have remaining risks or unverified areas?

首页摘要已列出目前最显著的失败、跳过和 degraded 状态。更具体的范围包括 Codex Boss 的 5 项失败及执行授权门风险、Utopia 的 3 项失败和 degraded 网关、DS-Hns 在 Node 24 的 1 项失败和依赖安全告警、CRI 的本机模型缺失导致 degraded。案例验证页说明了是否在另一环境验证；不得把这些状态理解为已全部解决。
The home page surfaces the most visible failures, skips, and degraded states. Specific examples include five failures and an execution-authorization-gate risk in Codex Boss; three failures and a degraded gateway in Utopia; one Node 24 failure and dependency security advisories in DS-Hns; and CRI degradation because the local model was unavailable. Case verification pages state whether another environment was checked; these issues should not be assumed resolved.

## 作品集是否足以支持跳过面试直接录用？
## Is the portfolio sufficient to support a direct hire without interviews?

否。资料缺少目标职位、相关正式工作经历、经审计的个人交付归属、可量化业务成果、推荐人/身份核验信息、工作资格和联系方式；作品集本身也记录若干未解决测试/安全问题。它可以支持是否邀请候选人进入进一步评估的判断，不能独立支撑跳过面试录用。
No. The materials lack a target role, relevant formal employment history, audited individual attribution, quantified business outcomes, references/identity verification, work eligibility, and contact details; the portfolio also records unresolved test/security issues. It can inform whether to invite the candidate to further evaluation, but cannot independently support a hire that skips interviews.

## 如何联系候选人或索取补充材料？
## How can I contact the candidate or request additional material?

本公开仓库没有个人联系渠道。请由仓库所有者在发布前补充经本人确认的职业联系信息；不要尝试从项目元数据推断个人邮箱、身份或所在地。
This public repository does not include a personal contact channel. The repository owner should add contact information they have verified and chosen to publish; do not infer an email, identity, or location from project metadata.
