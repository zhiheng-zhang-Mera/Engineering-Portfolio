# 修订历史
# Changelog

## v2.6 — 固定研究案例与严格时点研究链
## v2.6 — Pinned research cases and strict point-in-time workflow

- 分别补充 DS-Hns ECQ v37 与 Codex Boss Phase 0 Architecture Observatory 的固定版本研究记录、可复现入口、定量结果和方法边界。HNS challenge/external 与 B2 打平；Boss 的 1,671 条观测是静态源码引用边，不是运行时依赖。两案均未有可核验发表/同行评审证明，也不推算个人论文作者身份或贡献比例。
- Added separate pinned-revision research records, reproduction entries, quantitative results, and method limits for DS-Hns ECQ v37 and Codex Boss Phase 0 Architecture Observatory. HNS challenge/external results tie B2; Boss’s 1,671 observations are static source-reference edges, not runtime dependencies. Neither case has verifiable publication/peer-review evidence, and neither is used to infer individual paper authorship or contribution share.
- CFE `rebuild` 提交 [`6ff35096ce5626a76b5c6b07b313b258daed9a63`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/6ff35096ce5626a76b5c6b07b313b258daed9a63) 增加显式 opt-in 严格双时钟 PIT 因子研究族评估、按日历史成员/财务快照、四维质量标记、session cutoff 范围校验与合成运行记录。CRI `rebuild` 提交 [`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611) 固定来源验证证据导出契约。
- CFE `rebuild` commit [`6ff35096ce5626a76b5c6b07b313b258daed9a63`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/6ff35096ce5626a76b5c6b07b313b258daed9a63) adds opt-in strict dual-clock PIT family evaluation, date-specific financial/membership snapshots, four-dimensional quality labels, session-cutoff range validation, and a synthetic-run record. CRI `rebuild` commit [`faa66ff9e24465667527a1da17584d3472599611`](https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/commit/faa66ff9e24465667527a1da17584d3472599611) pins the validated-source evidence export contract.
- 复核结果：CFE Python 547 passed、Electron Node 55 passed（Python 保留 1,594 条 Backtrader 弃用警告）；CRI .NET 官方套件 165 passed、exporter Node 7 passed。CFE 合成 GUI smoke 完成但无持久化录像，正式 GUI 视频验收仍为 `NOT_RUN`。全 A 历史数据未用严格 PIT 重跑；所有研究输出仍是探索性证据，不是收益或 alpha 结论。
- Verification: CFE Python 547 passed and Electron Node 55 passed (with 1,594 Backtrader deprecation warnings retained); CRI’s official .NET suite passed 165 and exporter Node tests passed 7. CFE synthetic GUI smoke completed without a persisted recording, so formal GUI video acceptance remains `NOT_RUN`. Historical full-universe data were not rerun under strict PIT; all research outputs remain exploratory evidence, not return or alpha claims.
- 增加通用研究案例索引，中文在前英文随后；保持 Portfolio 的通用个人介绍定位。
- Added a general research-case index with Chinese followed by English, preserving the Portfolio’s general-purpose personal introduction.

## v2.5 — CRI-CFE 实际联调与 HTTP 错误分类
## v2.5 — Live CRI-CFE smoke and HTTP error classification

- 推送 CFE `rebuild` 修复提交 [`bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab)：CRI 的 HTTP 错误现在返回 `E_CRI_HTTP`，真实 loopback 回归测试覆盖 503 与禁止重定向；CFE Python 522 项、Electron 47 项通过。
- Pushed CFE `rebuild` fix [`bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`](https://github.com/zhiheng-zhang-Mera/Celestial-Finance-Engine-CFE/commit/bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab): CRI HTTP failures now return `E_CRI_HTTP`; real loopback regression tests cover 503 responses and redirect blocking. CFE passed 522 Python and 47 Electron tests.
- 真实 API 冒烟使用 CFE 集成提交 `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc` 连接固定 SHA 的隔离 CRI Host，成功提交/查询 `LocalOnly` 任务；当前 HTTP 错误分类修复单独位于 `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`。任务因本机 Ollama/model 服务不可用而失败。导出器生成的合成候选文件通过 CFE 导入校验，但不代表研究成功或真实因子。截图/GUI 验收仍待完成；Portfolio 继续保持通用介绍，不将本轮用于岗位特化。
- A live API smoke using CFE integration commit `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc` connected to an isolated CRI Host at the pinned SHA and submitted/queried a `LocalOnly` task; the current HTTP error-classification fix is separately pinned at `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`. The task failed because the local Ollama/model service was unavailable. A synthetic exporter candidate passed CFE import validation, but this is not a successful research run or real factor. Screenshot/GUI acceptance remains pending; the Portfolio remains general-purpose and does not specialize this round toward a role.

## v2.4 — CRI 与 CFE 因子研究交接
## v2.4 — CRI and CFE factor-research handoff

- 固定并推送 CFE `rebuild` 提交 `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc` 与 CRI `V4` 提交 `1b96886cbf2c084ed9af49613429b877e08eaf43`；CRI 原有失败归组/人工交接改动一并纳入该提交。
- Pinned and pushed CFE `rebuild` commit `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc` and CRI `V4` commit `1b96886cbf2c084ed9af49613429b877e08eaf43`; the commit also includes CRI's existing failure-grouping and human-handoff changes.
- 增加 CRI 候选文件格式、CFE 手工导入/审核/多因子评估架构图与流程图；记录 CFE 520 Python/47 Electron、CRI 165 官方/2 契约测试结果。
- Added the CRI candidate-file contract, CFE manual import/review/multi-factor architecture and flow diagrams, and test results: 520 CFE Python/47 Electron and 165 official CRI/2 contract tests.
- 明确 CRI Host 实时联调为 `NOT_RUN`、新 CFE 页 GUI 视频/截图未留存，正式 GUI 验收待完成；保持 Portfolio 通用定位，不更新免试或录用意愿评分。
- Explicitly records live CRI Host integration as `NOT_RUN`, no retained GUI video/screenshot for the new CFE page, and formal GUI acceptance as pending; keeps the Portfolio general-purpose and does not revise interview-free or offer-willingness scores.

## v2.3 — CFE 研究证据质量增强
## v2.3 — CFE research-evidence quality enhancement

- 更新 CFE 脱敏案例的架构图、研究流程图和说明，区分既有策略 verdict 流程与独立因子 IC 诊断；明确新时点 API 尚未接入 IC Panel。
- Updated the redacted CFE case architecture, research-flow diagrams, and notes to distinguish the strategy-verdict path from the separate factor-IC diagnostic; clarified that the new temporal APIs are not yet wired into the IC Panel.
- 记录功能分支 `7a2aece3ac405f71960036ed68a6cf37dbaaf283` 的 510 项 Python/47 项 JavaScript 测试、质量边界及未重跑全 A 数据事实。
- Recorded 510 Python and 47 JavaScript test passes at feature-branch revision `7a2aece3ac405f71960036ed68a6cf37dbaaf283`, along with quality limits and the fact that full-universe data were not rerun.
- 保持 Portfolio 通用定位；新增内容描述数据与研究工程，不表达岗位特化意向。全局模拟免面试意愿只作主观评分，并将私有仓库与未独立复核纳入限制。
- Kept the Portfolio general-purpose; new material describes data and research engineering without signaling a role specialization. The global simulated interview-free willingness remains a subjective score and retains private-source/independent-review limits.

## v2.2 — CFE 研究工作流与跨项目证据
## v2.2 — CFE research workflow and cross-project evidence

- 新增固定版本 CFE 案例页，补充架构/研究流程图、真实因子 IC 快照及限制、2026-12-03 本机 Python/JS 测试复跑、界面截图和贡献边界；清楚标注 CFE 源码仓库为私有。
- Added a pinned-revision CFE case with architecture/research-flow diagrams, the observed factor-IC snapshot and caveats, 2026-12-03 local Python/JS test reruns, a UI screenshot, and contribution boundaries; the private source repository is clearly identified.
- 在跨项目分析中加入 CFE 与 CRI、Drug Simulator 的研究证据主题对照，明确它们没有已验证的共享数据流、代码复用或统一审计链。
- Added a comparison of research-evidence themes across CFE, CRI, and Drug Simulator, explicitly stating that no shared data flow, code reuse, or unified audit chain has been verified.
- 保持作品集通用定位；本轮没有将金融软件材料包装为任何岗位专精或求职意向。
- Kept the portfolio general-purpose; this round does not frame the financial-software material as a role specialization or job-seeking intent.
- 综合新增证据，将通用免面试意愿的主观模拟从 54% 微调至 55%；培养路径意愿保持 100%。CFE 私有仓库、未合主线和没有全 A 重跑限制了本轮增幅。
- Based on the added evidence, edged general simulated interview-free willingness from 54% to 55%; training-path willingness remains 100%. CFE's private source, unmerged branch, and lack of a full-universe rerun limit the increase.

## v2.1 — Throne 当前源码全量复跑证据
## v2.1 — Throne current-source full-suite rerun evidence

- 在当前源码 HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` 正确设置 Node 测试变量后，两次全量测试均为 537 通过、7 跳过、0 失败；保留旧 payload 失败记录并明确竞态没有代码修复。
- With the Node test-host variable set at current source HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289`, two full-suite runs each had 537 passes, 7 skips, and 0 failures; the old payload failure record remains, and the races are explicitly not claimed as code-fixed.
- 免面试 offer 的模拟意愿更新至 52%；培养路径意愿保持 100%，并保留真实沟通、身份与工作资格等边界。
- Simulated interview-free offer willingness rises to 52%; training-path willingness remains 100%, with live communication, identity, and work-eligibility limits retained.

## v2.0 — 通用培养路径与新评估门槛
## v2.0 — General development path and revised review threshold

- 新增通用 30/60/90 天培养方案，列明导师支持和可观察检查点，并标记为建议而非候选人既往经历。
- Added a general 30/60/90-day development plan with mentor support and observable checkpoints, explicitly labeled as a proposal rather than candidate history.
- 更新首页与 FAQ；评审从第 20 轮起按“免面试意愿 >50% 或培养型 offer 意愿 =100%”复核。培养路径评为 100% 主观意愿，免面试录用维持约 35%。
- Updated the home page and FAQ; from iteration 20, review follows “interview-free willingness >50% or training-offer willingness =100%.” Training-path willingness is assessed at 100% subjectively; interview-free hire remains about 35%.

## v1.9 — 通用型个人介绍与培养型录用评估
## v1.9 — General personal introduction and training-oriented offer review

- 明确作品集面向通用个人介绍，不要求目标职位；增加候选人关于账号下项目所有权与交付的自述，并显式标注两项例外及 `310database`/`301DataBaseProject` 映射待确认。
- Clarified that the portfolio is a general personal introduction with no target-role requirement; added the candidate's account-level project ownership/delivery statement, its two exceptions, and the unresolved `310database`/`301DataBaseProject` mapping.
- 将模拟评估拆分为免面试立即录用与无岗位专精前提的培养型 offer；后者意愿约 82%，前者约 35%。评分是主观估计，内部推荐不作为评估标准。
- Split simulated review into immediate interview-free hire and a training-oriented offer without prior role specialization; subjective willingness is about 82% for the latter and 35% for the former. Internal referral is not an evaluation criterion.
- 修复招聘复核文档重复的第 16 轮尾段；第 1–18 轮保留为旧口径历史记录。
- Removed the duplicated trailing iteration 16 section from recruiter review; iterations 1–18 remain as historical records under the prior framing.

## v1.8 — Drug Simulator 来源刷新与 PGx 适用域
## v1.8 — Drug Simulator source refresh and PGx domain

- 纠正“完全离线”表述：常规分析使用本地资料，PGx 研究页可由用户触发固定 CPIC/Mayo 公共来源刷新并缓存本机快照。
- Clarified the “fully offline” description: routine analysis uses local data, while the PGx research view supports user-triggered refresh of fixed public CPIC/Mayo sources into a local snapshot.
- 补充快照 host/大小/过期/字段校验、失败不静默复用旧快照、许可复核待定，以及 PGx 模型受限输入/表型/未验证临床预测等真实边界。
- Documented host/size/expiry/field checks, no silent reuse of old snapshots after refresh failure, pending licensing review, and PGx input/phenotype limits and unvalidated clinical-prediction status.
- 第十八轮招聘自审仍将免面试录用意愿评为约 5%，候选人级材料与外部独立审阅缺失。
- Iteration 18 recruiter review keeps interview-free hire intent at about 5%; candidate-level evidence and external independent review remain absent.

## v1.7 — Drug Simulator 报告哈希与代码身份边界
## v1.7 — Drug Simulator report-hash and code-identity boundary

- 固定版本 `simulation.py` 记录输入和本地目录哈希以及 schema/simulator 字段，但不包含生成代码 commit 或构建二进制哈希；测试只验证输入变化影响哈希及目录哈希长度。
- Pinned `simulation.py` records input/catalog hashes and schema/simulator fields, but no generating code commit or build-binary hash; tests only check that changed input changes the hash and that the catalog hash has the expected length.
- 新增报告指纹说明到技术问答、证据登记、案例首页、FAQ 和 Celestial 系列导览，明确哈希不提供签名/真实性验证。
- Added report-fingerprint notes to technical Q&A, evidence register, case README, FAQ, and Celestial overview, clarifying that hashes do not provide signature/authenticity verification.
- 第十七轮招聘复核仍认为免面试录用意愿约 5%；缺少候选人级证据与独立审阅。
- Iteration 17 recruiter review keeps interview-free hire intent at about 5%; candidate-level evidence and independent review remain absent.

## v1.6 — Throne 子产品健康归属与进程生命周期审阅
## v1.6 — Throne subproject health attribution and process-lifecycle review

- 固定版本源码显示 `HEALTHY` 仅对应 CRI loopback URL 的 HTTP 2xx，未绑定新 PID；观察超时返回 `RUNNING` 不会终止进程。测试覆盖仍运行状态，但清理由测试自身显式杀进程。
- Pinned source shows that `HEALTHY` reflects HTTP 2xx from the CRI loopback URL and is not bound to the new PID; returning `RUNNING` after observation timeout does not terminate the process. Tests cover the still-running state, but test cleanup explicitly kills the process.
- 将上述区分补入 Throne 技术问答、系统设计、架构图与流程图、证据登记、系列导览和 FAQ；健康归属/重复启动实验未运行。
- Added these distinctions to Throne technical Q&A, system design, architecture and flow diagrams, evidence register, series overview, and FAQ; health-attribution/duplicate-launch experiments were not run.
- 第十六轮 HR 自审将免面试录用意愿调整为约 5%；独立审阅和候选人级交付/影响证据仍缺。
- Iteration 16 recruiter self-review lowers interview-free hire intent to about 5%; independent review and candidate-level deliverable/impact evidence remain missing.

## v1.6 — Throne 子产品健康归属与进程生命周期审阅
## v1.6 — Throne subproduct health attribution and process-lifecycle review

- 固定版本源码显示 `HEALTHY` 仅对应 CRI loopback URL 的 HTTP 2xx，未绑定新 PID；观察超时返回 `RUNNING` 不会终止进程。测试覆盖仍运行状态，但清理由测试自身显式杀进程。
- Pinned source shows that `HEALTHY` reflects HTTP 2xx from the CRI loopback URL and is not bound to the new PID; returning `RUNNING` after observation timeout does not terminate the process. Tests cover the still-running state, but test cleanup explicitly kills the process.
- 将上述区分补入 Throne 技术问答、系统设计、流程图、证据登记、系列导览与 FAQ，并标记重复启动/健康归属实验未运行。
- Added these distinctions to Throne technical Q&A, system design, flow diagram, evidence register, series overview, and FAQ; duplicate-launch and health-attribution experiments remain unrun.
- 第十六轮 HR 自审将免面试录用意愿调整为约 5%；独立审阅和候选人级交付/影响证据仍缺。
- Iteration 16 recruiter self-review lowers interview-free hire intent to about 5%; independent review and candidate-level deliverable/impact evidence remain missing.

## v1.5 — Drug Simulator 数值核与采样边界核验
## v1.5 — Drug Simulator kernel and sampling-boundary review

- 对固定公开提交 `a2d2be8151cc962228bb6e3d86ad1bcabe511e76` 静态审阅 `exposure.py`、`simulation.py` 与暴露单测；补充合成有限几何级数公式、给药后边界测试向量、输入/时间/采样上限和降采样可能遗漏给药边界的说明。
- Performed static review of `exposure.py`, `simulation.py`, and exposure unit tests at public revision `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`; documented the synthetic finite-geometric-series formula, post-dose boundary vectors, input/time/sample limits, and possible loss of dose boundaries during downsampling.
- 以上仅为源码和既有测试记录核对；本轮未重跑项目测试、未执行运行复测或药理/临床验证。
- This was a source and existing-test-record review only; project tests, runtime retesting, and pharmacological/clinical validation were not performed this iteration.
- 第十五轮招聘方自审：技术追问更具体，免面试录用意愿仍为约 8%，低于 80% 继续迭代门槛。
- Iteration 15 recruiter self-review: technical follow-up is more concrete, while interview-free hire intent remains about 8%, below the 80% continuation threshold.

## v0.1 — 基础版
## v0.1 — Foundation

- 建立公开文档结构，包含六个初始项目摘要、六个职业方向、技术评审问题及披露控制。
- Established the public documentation structure with six initial project summaries, six career tracks, technical review prompts, and disclosure controls.
- 各项目证据、贡献记录和实现状态仍需核验。
- Project-specific evidence, contribution records, and implementation status remain to be verified.

## v0.3 — 技术深入审阅（进行中）
## v0.3 — Technical deep dive (in progress)

- Celestial Drug Simulator、CRI 与 Celestial Throne 三个案例已补充中文源码架构/设计说明、系统流程图、设计决策、安全边界、贡献说明和技术问答。
- Chinese source-based architecture and design notes, system-flow diagrams, design decisions, security boundaries, contribution statements, and technical Q&A have been added for Celestial Drug Simulator, CRI, and Celestial Throne.
- CRI 固定提交 `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`：165/165 项测试通过，Release 构建无警告/错误；隔离 Host 健康 API 返回 200，但本机模型不可用且未提交研究任务。
- CRI pinned revision `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`: all 165 tests passed and the Release build had no warnings or errors. The isolated Host health API returned 200, but the local model was unavailable and no research task was submitted.
- 此前作品集草案曾将 Throne `5f167c2…` 写为 537 通过、7 跳过；该 SHA 当前不在本机原始仓库可达历史中，相关结论已被新证据轮替代，不再作为现行项目结果引用。
- An earlier portfolio draft reported 537 passes and 7 skips for Throne `5f167c2…`; this SHA is no longer reachable in the local original-repository history. That claim has been superseded by a new evidence round and is no longer cited as the current project result.
- Drug Simulator 固定提交 `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`：保留已执行的 109 项 Python 测试和桌面运行记录；新增系统说明与限制，不夸大科学有效性。
- Drug Simulator pinned revision `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`: the 109 executed Python tests and desktop run record are retained; system notes and limitations were added without overstating scientific validity.
- 三个案例均新增脱敏的真实运行截图；贡献记录限定为人工决策、agent 编码/可行选择枚举/自动化测试，不根据责任标签数量推断比例。
- Redacted screenshots of actual runs were added for all three cases. Contribution statements limit the agent role to coding, enumerating feasible choices, and automated testing, and do not infer percentages from counts of responsibility labels.
- Codex Boss 案例已用中文扩充，包含固定源码的系统设计、决策、任务生命周期、可靠性/故障分析、安全限制、贡献说明及 12 个已回答的技术问题。
- The Codex Boss case was expanded in Chinese with source-pinned system design, decisions, task lifecycle, reliability and failure analysis, security limits, contribution statements, and 12 answered technical questions.
- 在固定 Boss 提交上重跑单元测试，并将当前 5 项失败与先前 9 项失败摘要分别记录；类型检查、构建和原生 smoke 证据仍绑定各自实际审阅提交。
- The pinned Boss unit suite was rerun, and the current 5 failures were recorded separately from an earlier 9-failure summary. Typecheck, build, and native smoke evidence remain tied to their actual reviewed commits.
- Utopia 案例已用中文扩充架构与任务流程图、固定源码设计、测试/运行记录、依赖安全公告、贡献限制及 12 个已回答的技术问题。
- The Utopia case was expanded in Chinese with architecture and task-flow diagrams, source-pinned design, test and runtime records, a dependency advisory, contribution limits, and 12 answered technical questions.
- Utopia 固定源码验证：2,057 项中 2,042 项通过、3 项失败、12 项跳过；Gateway health 返回 HTTP 200、状态为 `degraded`；因 Chromium 不可用，没有浏览器截图。
- Utopia pinned-source verification: 2,042 of 2,057 tests passed, 3 failed, and 12 were skipped. Gateway health returned HTTP 200 with status `degraded`; no browser screenshot was captured because Chromium was unavailable.
- 本次将其余案例、全局评估与治理文档统一整理为中文在前、英文紧随的双语格式。
- In this update, the remaining cases, global assessment, and governance documents were formatted with Chinese first and English immediately after.

## v0.4 — 中英双语版
## v0.4 — Chinese-English edition

- 全部 67 份 Markdown 文档与 10 张 Mermaid 图均已整理为中文在前、英文紧随的双语内容；保留代码、标识符、命令、版本和证据原值。
- All 67 Markdown documents and 10 Mermaid diagrams are now bilingual, with Chinese first and English immediately after; code, identifiers, commands, versions, and evidence values are preserved.

## v0.5 — Celestial Throne 第二轮证据整理
## v0.5 — Celestial Throne round-two evidence update

- Throne 案例对齐 payload `f297825536cb097379a1a74d2751e9dfc66dc21a`：544 项中 535 通过、2 失败、7 跳过；Debug 构建 0 警告/错误；五个子产品实启、Android API 31 经 `adb reverse` 访问回环 Console。报告与原始日志的聚焦测试数 24/24 vs 18/18 明确标为待核对。
- The Throne case is aligned to payload `f297825536cb097379a1a74d2751e9dfc66dc21a`: 535 passed, 2 failed, 7 skipped of 544; Debug build had 0 warnings/errors; five subproducts launched and Android API 31 reached the loopback Console through `adb reverse`. The focused-test count mismatch (24/24 in report vs 18/18 in raw log) is explicitly left for reconciliation.
- 更新架构/系统流程图、脱敏实机截图、系统设计、贡献作者字段统计及技术问答；未将作者字段百分比表述为个人代码份额。
- Updated architecture/system-flow diagrams, a redacted physical-device screenshot, system design, Git author-field contribution counts, and technical Q&A; author-field percentages are not presented as personal code share.
- 第三轮招聘视角自审：继续阅读 92%、深入技术沟通 86%、FAQ 92%、跳过面试直接录用 12%（否）；免面试录用门槛 80% 未达到。
- Third recruiter-view iteration: 92% would continue reading, 86% would consider a technical discussion, 92% FAQ coverage, and 12% willingness to hire without interviews (no); the 80% interview-free-hire threshold is not met.
- 第四轮 HR 复核已同步修正首页、FAQ 与修订历史中的 Throne 版本/测试记录；评分为扫读 92%、技术沟通 86%、FAQ 95%、免面试录用 12%（否），继续迭代。
- The fourth recruiter review synchronized Throne revision/test records across the home page, FAQ, and changelog; scores are 92% quick-scan continuation, 86% technical-discussion interest, 95% FAQ coverage, and 12% interview-free hire intent (no), so iteration continues.
- 第五轮新增 Celestial 系列导览，区分 Throne、CRI、Drug Simulator 的职责、独立版本与真实集成边界；FAQ 增加对应说明。HR 自审为扫读 94%、深入沟通 88%、FAQ 96%、免面试录用 12%（否）。
- The fifth round adds a Celestial series guide distinguishing Throne, CRI, and Drug Simulator roles, separate revisions, and verified integration boundaries; the FAQ adds the same clarification. Recruiter self-review scores are 94% quick-scan continuation, 88% deeper-discussion interest, 96% FAQ coverage, and 12% interview-free hire intent (no).

## v0.6 — Celestial 源可见性校准
## v0.6 — Celestial source-visibility calibration

- 依据已认证 GitHub 仓库元数据确认 Throne/CRI 为私有、Drug Simulator 为公开；修正此前 CRI “公开 main”措辞，并在案例、系列导览、首页和 FAQ 显示访问限制。
- Authenticated GitHub repository metadata confirms Throne/CRI are private and Drug Simulator is public; the prior “public main” wording for CRI was corrected, and access limits are shown in the cases, series guide, home page, and FAQ.
- 第六轮 HR 自审：扫读 94%、深入沟通 85%、FAQ 97%、免面试录用 8%（否）；低于 80% 门槛，继续迭代。
- Sixth recruiter review: 94% quick-scan continuation, 85% deeper-discussion interest, 97% FAQ coverage, and 8% interview-free hire intent (no); below the 80% threshold, so iteration continues.

## v0.7 — DS-Hns 深入案例补充
## v0.7 — DS-Hns case-study expansion

- 为 DS-Hns 增加系统设计、设计决策、测试/可靠性、安全/限制、贡献记录和 12 项实质技术问答；将 Node 22 CI 与 Node 24 本机失败、依赖公告、旧截图及源码未直接可读的边界并列说明。
- Added DS-Hns system design, decision records, testing/reliability, security/limitations, contribution, and 12 substantive technical answers; documented Node 22 CI versus local Node 24 failure, dependency advisories, the older screenshot, and the limit that source was not directly readable this round.
- 对齐现行 Agent 授权范围：旧项目说明中的“自验收/匿名视角审查”列为历史归属待核项；当前作品集 HR/匿名审阅明确归入文档维护，不伪装成产品开发贡献。
- Aligned the current Agent authorization boundary: earlier project notes listing self-acceptance/anonymous review are marked as an unresolved historical-attribution item; current portfolio recruiter/anonymous reviews are classified as documentation maintenance, not product-development contribution.

## v0.8 — 跨项目与招聘导航
## v0.8 — Cross-project and recruiter navigation

- 新增六案跨项目工程分析，按系统边界、固定验证、失败/未测项、源码可见性和个人归属比较；替换技能矩阵为逐案证据状态映射，并增加首页职业方向/横向分析入口及 FAQ。
- Added a six-case engineering comparison across system boundaries, pinned verification, failures/unrun checks, source visibility, and attribution; replaced the skills matrix with case-level evidence mapping and added home-page career-track/cross-analysis links and an FAQ entry.
- 第八轮 HR 自审：扫读 96%、深入沟通 88%、FAQ 98%、免面试录用 8%（否）；低于 80% 门槛，继续迭代。
- Eighth recruiter review: 96% quick-scan continuation, 88% deeper-discussion interest, 98% FAQ coverage, and 8% interview-free hire intent (no); below the 80% threshold, so iteration continues.

## v0.9 — Utopia 可靠性审阅
## v0.9 — Utopia reliability review

- 新增 Utopia 可靠性/失败模式矩阵，分别记录 SQLite、协议版本、节点离线与领取、事件 WS、文件系统/远程程序、Capability Bridge、依赖解析和 degraded health 的处理、当前证据与未知项，并链接到案例、QA 和跨项目比较。
- Added a Utopia reliability/failure-mode matrix covering SQLite, protocol versions, node disconnection/claims, event WebSockets, filesystem/remote execution, Capability Bridge, dependency resolution, and degraded health, with mechanisms, current evidence, unknowns, and links from the case, Q&A, and cross-project comparison.
- 第九轮 HR 自审：扫读 96%、深入沟通 89%、FAQ 98%、免面试录用 8%（否）；可靠性透明度提高，但未验证恢复和候选人归属缺口仍在。
- Ninth recruiter review: 96% quick-scan continuation, 89% deeper-discussion interest, 98% FAQ coverage, and 8% interview-free hire intent (no); reliability transparency improved, but recovery and candidate-attribution gaps remain.

## v1.0 — 跨项目个人归属对账
## v1.0 — Cross-project contribution reconciliation

- 新增个人贡献矩阵，逐案区分项目资料陈述、当前 AI agent 授权边界、人工审阅证据、外部贡献和未知归属；明确作品集维护不计入历史产品开发。
- Added a personal-contribution matrix distinguishing project statements, current AI-agent authorization, human-review evidence, external contributions, and unknown attribution for each case; portfolio maintenance is explicitly separated from historical product development.
- 修正 Boss 与 DS-Hns 案例入口/证据中旧的 Agent 自验收与匿名审查描述，保留为历史授权/审批差异待核；统一公开贡献范围，不填未经审计的比例。
- Corrected stale Boss/DS-Hns Agent self-acceptance and anonymous-review descriptions in case/evidence pages, retaining them as unresolved historical authorization/approval discrepancies; aligned the published scope without inventing unaudited percentages.
- 第十轮 HR 自审：扫读 97%、深入沟通 90%、FAQ 98%、免面试录用 8%（否）；历史归属透明度提高，个人成果证据缺口仍需本人和项目记录补齐。
- Tenth recruiter review: 97% quick-scan continuation, 90% deeper-discussion interest, 98% FAQ coverage, and 8% interview-free hire intent (no); historical attribution is clearer, while personal-outcome evidence still requires candidate and project records.

## v1.1 — 架构变体与技能证据等级
## v1.1 — Architectural variations and evidence maturity

- 跨项目工程分析新增任务编排、Runtime 隔离、证据追溯、人工授权、本地/外部执行和失败表达的跨案变体，明确这些对照不能证明代码 lineage 或候选人时间性成长。
- Expanded cross-project analysis with variations in task orchestration, Runtime isolation, evidence traceability, human authorization, local/external execution, and failure representation; clarified these comparisons do not prove code lineage or a chronological candidate growth path.
- 技能矩阵增加已展示、部分展示、概念/设计、尚无证据四级案例证据成熟度，特别标明 HCI 计划与未验证嵌入式硬件经历。
- Added four case-evidence maturity levels—demonstrated, partial, conceptual/design, not yet evidenced—to the skills matrix, explicitly marking the HCI plan and unverified embedded-hardware experience.
- 首页补充工程原则和异步技术评审入口。第十一轮 HR 自审：扫读 97%、深入沟通 90%、FAQ 98%、免面试录用 8%（否）。
- Added engineering principles and an asynchronous technical-review entry to the home page. Eleventh recruiter review: 97% quick-scan continuation, 90% deeper-discussion interest, 98% FAQ coverage, and 8% interview-free hire intent (no).

## v1.2 — Boss 授权边界与验收跟踪
## v1.2 — Boss authorization boundary and acceptance tracking

- 复核 Boss 固定提交的 capability boundary inventory、`main.ts` 注入点及 ExecutionGate 授权逻辑。区分清单 `mapped` 状态和默认主流程未注入 authorizer 的事实，并在 Boss 案例文档加入行级源码链接。
- Reviewed the capability boundary inventory, `main.ts` wiring, and ExecutionGate authorization logic at the pinned Boss revision. Distinguished the inventory's `mapped` status from the fact that the default main flow does not inject an authorizer, and added line-level source links to the case documents.
- 新增计划书十项验收状态页，明确文档层面已满足项、部分满足项、未完成的独立审阅，以及需要候选人/项目负责人提供的证据。
- Added a ten-item plan acceptance tracker distinguishing criteria met at the documentation level, partial criteria, the missing independent review, and evidence needed from the candidate/project owner.
- 第十二轮 HR 自审：扫读 97%、深入沟通 91%、FAQ 98%、免面试录用 8%（否）；证据边界更精确，但独立技术审阅与候选人级交付影响证据仍缺。
- Twelfth recruiter self-review: 97% quick-scan continuation, 91% deeper-discussion interest, 98% FAQ coverage, and 8% interview-free hire intent (no); evidence boundaries are more precise, while independent review and candidate-level deliverable/impact evidence remain missing.

## v1.3 — CRI 本机信任域与健康信息披露
## v1.3 — CRI loopback trust domain and health metadata disclosure

- 按固定私有源码 SHA 读取 CRI Host API、DeviceAuthMiddleware、listener composition 与 HealthReport。记录 loopback 直接获得本机身份及全部权限；配对设备需要 Bearer token；`/api/health` 无路由级权限元数据并返回状态路径、实例与运行元数据。
- Read the CRI Host API, DeviceAuthMiddleware, listener composition, and HealthReport at the pinned private-source SHA. Documented that loopback receives the local identity and all permissions, paired devices require bearer tokens, and `/api/health` has no route-level permission metadata while returning state-path, instance, and runtime metadata.
- CRI 架构图增加授权中间件；补充安全边界、README、证据登记、技术问答第 13 题及 Celestial 系列对 loopback 信任语义差异的比较。远端调用/渗透行为仍未实测。
- Added the authorization middleware to the CRI architecture diagram and updated security boundaries, README, evidence register, thirteenth technical Q&A item, and the Celestial comparison of loopback trust models. Remote-call/penetration behavior remains untested.
- 关键决策页记录该权限边界的可观察效果及权衡，并标明源码没有给出原始设计理由，避免把审阅推断写成作者意图。
- The design-decision page records the observable effects and trade-offs of this permission boundary and notes that the source does not state its original rationale, avoiding presentation of review inference as author intent.
- 第十三轮 HR 自审：扫读 97%、深入沟通 92%、FAQ 99%、免面试录用 8%（否）；案例安全模型解释更具体，独立技术审阅和候选人级个人成果仍缺。
- Thirteenth recruiter self-review: 97% quick-scan continuation, 92% deeper-discussion interest, 99% FAQ coverage, and 8% interview-free hire intent (no); the case's security model is clearer, while independent review and candidate-level outcomes remain missing.

## v1.4 — 公开账号联系入口与招聘判断拆分
## v1.4 — Public account discovery and separate hiring decisions

- 核验公开 GitHub profile `@zhiheng-zhang-Mera` 后，在 Profile、首页与 FAQ 增加账号入口；明确它可用于定位公开账号，但不等于身份核验，也不保证可私信。未公开连接器返回的私密邮箱。
- After checking the public GitHub profile `@zhiheng-zhang-Mera`, added an account link to the Profile, home page, and FAQ. Clarified that it locates the public account but does not verify identity or guarantee messaging. The connector-returned private email was not published.
- 第十四轮 HR 自审将“愿意进一步联系评估”与“跳过面试直接录用”分开回答；后者仍为 8%，低于 80% 门槛。
- The fourteenth recruiter review separates willingness to contact for further assessment from willingness to hire without an interview; the latter remains 8%, below the 80% threshold.
