# 工程作品集
Engineering Portfolio

**计算机科学背景，关注本地优先 AI 系统、桌面平台架构与研究工程。** 本作品集用固定版本的源码审阅、测试/构建记录和运行证据展示工程判断；每项结论同时说明尚未验证的部分。
**Computer Science background focused on local-first AI systems, desktop platform architecture, and research engineering.** This portfolio presents engineering judgment through pinned source reviews, test/build records, and runtime evidence, with unverified areas stated alongside each claim.

## 3 分钟了解
## A three-minute overview

- **背景：** 英属哥伦比亚大学计算机科学学士；墨尔本大学计算机科学研究生阶段学习。
  **Background:** BSc in Computer Science from the University of British Columbia; postgraduate Computer Science studies at the University of Melbourne.
- **作品集重点：** 六个深入案例，覆盖桌面平台、AI 系统、Agent 基础设施、软件产品、研究工程和科学软件。
  **Portfolio focus:** Six detailed cases spanning desktop platforms, AI systems, agent infrastructure, software products, research engineering, and scientific software.
- **证据标准：** 案例固定源码提交，区分测试通过、跳过、失败和未运行；不把项目存在等同于个人贡献，也不把 AI 辅助产出冒充为人工独立实现。
  **Evidence standard:** Each case pins a source revision and separates passed, skipped, failed, and unrun checks. Repository existence is not treated as proof of individual contribution, and AI-assisted work is not presented as unaided implementation.
- **工程原则：** 清楚划定系统/授权边界，固定证据版本，如实保留失败、未测和未知归属；不以测试数量或架构目标替代实际可靠性证明。
  **Engineering principles:** Make system/authorization boundaries explicit, pin evidence revisions, retain failures/unrun checks/unknown attribution, and do not use test counts or architecture goals as substitutes for reliability evidence.
- **适合继续阅读：** [项目索引](PROJECT-INDEX.md) → [技能与证据矩阵](SKILL-MATRIX.md) → [招聘 FAQ](FAQ.md)。
  **Continue with:** [Project index](PROJECT-INDEX.md) → [Skills and evidence matrix](SKILL-MATRIX.md) → [Recruiter FAQ](FAQ.md).
- **按岗位方向浏览：** [AI 系统](career-tracks/ai-systems.md) · [软件工程](career-tracks/software-engineering.md) · [研究工程](career-tracks/research-engineering.md)。完整的六方向列表见[职业方向索引](career-tracks/README.md)；不同方向页面只是案例导航，不代表已有相关正式工作经历。
  **Browse by role:** [AI systems](career-tracks/ai-systems.md) · [Software engineering](career-tracks/software-engineering.md) · [Research engineering](career-tracks/research-engineering.md). See the [career-track index](career-tracks/README.md) for all six tracks; these pages navigate project evidence and do not claim formal employment experience in those fields.

## 重点案例
## Featured case studies

Celestial Throne、CRI 与 Drug Simulator 的关系和独立证据边界见[Celestial 系列导览](case-studies/celestial/series-overview.md)。
See the [Celestial Series Overview](case-studies/celestial/series-overview.md) for how Throne, CRI, and Drug Simulator relate and where their evidence remains independent.

| 案例 | 核验结果摘要 | Case | Verification snapshot |
|---|---|---|---|
| [Celestial Throne](case-studies/celestial/README.md) | 固定 payload：544 项中 535 通过、2 失败、7 跳过；Debug 构建 0 警告/错误；五个子产品实启，Android API 31 回环 Console 实机显示。 | [Celestial Throne](case-studies/celestial/README.md) | Pinned payload: 535 passed, 2 failed, 7 skipped of 544; Debug build had 0 warnings/errors; five subproducts launched and the loopback Console was shown on physical Android API 31. |
| [Celestial Research Intelligence](case-studies/cri/README.md) | 固定版本 165 项通过、Release 构建无警告/错误；服务健康检查为 degraded（本机模型缺失）。 | [Celestial Research Intelligence](case-studies/cri/README.md) | 165 passed and Release build had no warnings/errors; health check was degraded because the local model was unavailable. |
| [Celestial Drug Simulator](case-studies/drug-simulator/README.md) | 固定版本 109 项 Python 测试通过，并记录 UI 运行；不构成临床验证。 | [Celestial Drug Simulator](case-studies/drug-simulator/README.md) | 109 Python tests passed and a UI run was recorded; this is not clinical validation. |
| [Codex Boss](case-studies/boss/README.md) | 类型检查、构建与原生冒烟通过；测试 3,673 通过、5 失败；执行授权门仍有风险。 | [Codex Boss](case-studies/boss/README.md) | Typecheck, build, and native smoke passed; 3,673 tests passed and 5 failed; the execution authorization gate remains a risk. |
| [Utopia](case-studies/utopia/README.md) | 固定版本 2,042 通过、3 失败、12 跳过；网关健康状态 degraded。 | [Utopia](case-studies/utopia/README.md) | 2,042 passed, 3 failed, 12 skipped at the pinned revision; gateway health was degraded. |
| [DS-Hns](case-studies/ds-hns/README.md) | 固定版本 Node 24 为 2,122 通过、1 失败、2 跳过；Node 22 CI 通过；依赖审计有高危项。 | [DS-Hns](case-studies/ds-hns/README.md) | 2,122 passed, 1 failed, 2 skipped locally on Node 24; Node 22 CI passed; dependency audit found high-severity advisories. |

以上是各案例固定提交的既有记录，不代表当前主分支的最新状态；完整命令、环境、日期和边界见案例验证页。结果不佳或未完成的检查同样保留。
These are existing records at each case's pinned revision, not claims about the latest default branch. See each verification page for commands, environment, date, and limits. Unfavorable and incomplete checks are retained as well.

## 个人简介与审阅入口
## Profile and review links

- [工程简介](PROFILE.md) · [项目索引](PROJECT-INDEX.md) · [技能与证据矩阵](SKILL-MATRIX.md)
- [Engineering profile](PROFILE.md) · [Project index](PROJECT-INDEX.md) · [Skills and evidence matrix](SKILL-MATRIX.md)
- [招聘 FAQ](FAQ.md) · [技术问答](technical-qa/README.md) · [项目贡献记录](PROJECT-INDEX.md) · [招聘视角自审](RECRUITER-REVIEW.md)
- [Recruiter FAQ](FAQ.md) · [Technical Q&A](technical-qa/README.md) · [Project contribution records](PROJECT-INDEX.md) · [Recruiter-view self-review](RECRUITER-REVIEW.md)
- [异步技术评审入口](technical-qa/README.md) · [个人贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)
- [Asynchronous technical assessment](technical-qa/README.md) · [Personal-contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md)
- [跨项目工程分析](CROSS-PROJECT-ENGINEERING-ANALYSIS.md) · [按职业方向阅读](career-tracks/README.md)
- [Cross-project engineering analysis](CROSS-PROJECT-ENGINEERING-ANALYSIS.md) · [Browse career tracks](career-tracks/README.md)
- [计划书验收跟踪](PLAN-ACCEPTANCE-REVIEW.md)
- [Portfolio plan acceptance tracker](PLAN-ACCEPTANCE-REVIEW.md)
- [披露政策](DISCLOSURE.md) · [修订历史](CHANGELOG.md)
- [Disclosure policy](DISCLOSURE.md) · [Revision history](CHANGELOG.md)
- [跨项目个人贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)
- [Cross-project personal-contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md)

## 评审范围
## Review scope

这是通用型个人介绍，不以某一职位专精作为筛选前提。候选人自述其 GitHub 账号下仓库/项目均由本人所有和交付，`machine-learning-health` 与 `310database` 除外；具体声明及项目名对应关系见[个人资料](PROFILE.md)与[贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)。AI agent 的授权范围是编码、列举可行选择和自动化测试，方案决策由人工负责。该自述与逐项提交/业务影响的独立审计是不同证据层级。公开 [GitHub 账号 @zhiheng-zhang-Mera](https://github.com/zhiheng-zhang-Mera) 可帮助浏览项目，但不等于身份核验或保证可私信。详见[FAQ](FAQ.md)与[各案例贡献记录](PROJECT-INDEX.md)。
This is a general personal introduction, not a role-specialist application. The candidate states that they personally own and delivered the repositories/projects under their GitHub account, except `machine-learning-health` and `310database`; see the [profile](PROFILE.md) and [contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md) for the statement and project-name mapping. AI agents are authorized for coding, feasible-option enumeration, and automated testing; humans make solution decisions. This self-report is a different evidence level from an independent audit of individual commits or business impact. The public [GitHub account @zhiheng-zhang-Mera](https://github.com/zhiheng-zhang-Mera) helps browse projects but does not verify identity or guarantee direct messaging. See the [FAQ](FAQ.md) and [case contribution records](PROJECT-INDEX.md).

**源码可访问性：** 核查于 2026-12-03，Celestial Throne 与 CRI 原始仓库为私有，Drug Simulator 为公开。前两案源码复核需仓库所有者授权；公开作品集中的架构、截图和结果摘要不含原始日志。
**Source accessibility:** As checked on 2026-12-03, the original Celestial Throne and CRI repositories are private, while Drug Simulator is public. Source review for the first two cases requires owner-granted access; the public portfolio's architecture, screenshots, and result summaries do not include raw logs.

本资料分别评估“立即跳过面试录用”和“无需先有岗位专精、可按培养型路径发出 offer”；两者条件和判断见[招聘方自审](RECRUITER-REVIEW.md)。内部推荐不作为评估标准。
This material separately evaluates an immediate interview-free hire and a training-oriented offer that does not require prior role specialization; see the [recruiter review](RECRUITER-REVIEW.md) for the separate conditions and judgments. Internal referrals are not an evaluation criterion.
