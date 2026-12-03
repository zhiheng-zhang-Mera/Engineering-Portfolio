# 贡献与协作边界
# Contribution and Collaboration Boundaries

候选人声明其账号下项目通常由本人所有并交付，例外项目见[个人贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。该账号级自述不能替代对 CFE 每个模块、提交、协作者或研究结果的独立归属审计。
The candidate states that projects under the account are generally personally owned and delivered, with exceptions listed in the [personal-contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md). This account-level statement does not replace an independent attribution audit of each CFE module, commit, collaborator, or research result.

当前说明的分工边界为：人工负责目标、约束、架构/设计决策、可行选择中的最终取舍和验收；AI agent 只在选定方向内编码、列举可行选择和编写/运行自动化测试。此前人工选择独立 Rust 进程批处理；本轮人工确定 CRI 负责发现候选、CFE 负责组合评估，手工文件导入为主并允许可选本机 API 联动。AI agent 在明确范围内负责编码和测试。公开 Portfolio 中的源码阅读、证据解释和文档更新单独披露，不计入历史产品贡献。
The stated responsibility split is: humans own goals, constraints, architecture/design decisions, final selection among feasible options, and acceptance; AI agents only code within the selected direction, enumerate feasible options, and write/run automated tests. The human previously selected the separate Rust-process batch design, and in this round set the boundary that CRI discovers candidates while CFE evaluates combinations, with manual file import as the primary handoff and optional local API linking. The AI agent handled coding and tests within that scope. Portfolio source reading, evidence interpretation, and documentation are disclosed separately and are not counted as historical product contribution.

缺少 CFE 专属的模块 owner、需求验收记录、逐项人工 review、完整 AI session/授权日志和业务/用户影响指标。因此本页不提供候选人个人百分比；520 项测试、基准速度比和仓库提交均是项目级工程证据，不是个人技能或影响的替代量。
No CFE-specific module owners, acceptance records, itemized human reviews, complete AI session/authorization logs, or business/user impact metrics are available. This page therefore gives no candidate-level percentage; 520 tests, benchmark ratios, and repository commits are project-level engineering evidence, not substitutes for individual skill or impact.
