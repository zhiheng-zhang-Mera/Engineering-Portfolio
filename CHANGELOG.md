# Changelog

## v0.1 — Foundation
- Public documentation structure, six initial project summaries, six career tracks, technical review prompts and disclosure controls.
- Project-specific evidence, contribution records and implementation status remain to be verified.

## v0.3 — Technical deep dive (in progress)
- Celestial Drug Simulator、CRI、Celestial Throne 三个案例完成中文源码架构/设计说明、系统流程图、设计决策、安全边界、贡献说明与技术问答。
- CRI 固定提交 `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`：165/165 测试通过，Release 构建无警告/错误；隔离 Host 健康 API 200，但本机模型不可用且未提交研究任务。
- Throne 固定提交 `5f167c200778fd83dcf39cede80d98fa2079abb1`：537 通过、7 跳过、0 失败；Desktop Release 构建无警告/错误，隔离运行时在线。
- Drug Simulator 固定提交 `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`：保留已执行的 109 项 Python 测试及桌面运行记录；新增不夸大科学有效性的系统说明和限制。
- 三项目新增脱敏真实运行截图；贡献记录限定为人工决策、agent 编码/可行选择枚举/自动化测试，不以无依据的责任标签计数推断比例。
- Codex Boss case expanded in Chinese with source-pinned system design, decisions, task lifecycle, reliability/failure analysis, security limits, contribution statement and 12 answered technical questions.
- Re-ran the pinned Boss unit suite and recorded its 5 current failures separately from an earlier 9-failure summary; typecheck, build and native smoke evidence remain tied to their actual reviewed commit.
- Utopia case expanded in Chinese with architecture and task flow diagrams, source-pinned design, test/runtime records, dependency advisory, contribution limits and 12 answered technical questions.
- Utopia pinned-source verification: 2,042/2,057 tests passed, 3 failed, 12 skipped; Gateway health returned HTTP 200 with `degraded`; no browser screenshot because Chromium is unavailable.
- Four additional case studies and global assessment documents remain in progress.
