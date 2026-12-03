# 修订历史
# Changelog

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
- Throne 固定提交 `5f167c200778fd83dcf39cede80d98fa2079abb1`：537 项通过、7 项跳过、0 项失败；Desktop Release 构建无警告/错误，隔离运行时在线。
- Throne pinned revision `5f167c200778fd83dcf39cede80d98fa2079abb1`: 537 tests passed, 7 were skipped, and 0 failed. The Desktop Release build had no warnings or errors, and the isolated runtime was online.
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
