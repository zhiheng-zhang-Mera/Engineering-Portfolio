# 技能与证据矩阵
# Skills and Evidence Matrix

本表映射“案例中可观察到的工程证据”，不等同于候选人已经通过独立技能认证。所有结论仅绑定表中固定版本；**个人归属仍需逐项核验**。
This matrix maps observable engineering evidence in the cases; it is not an independent certification of candidate skills. Claims are bound to the pinned revisions listed here; **individual ownership still requires itemized verification**.

| 能力主题 | 主要案例与固定证据 | 可支持的判断 | 证据限制 |
|---|---|---|---|
| 桌面与 Runtime 架构 | [Codex Boss](case-studies/boss/evidence.md) `8df428e`；[DS-Hns](case-studies/ds-hns/evidence.md) `d3ac693`；[Throne](case-studies/celestial/evidence.md) payload `f297825` | 能阅读 renderer/main/Host 边界、进程生命周期与桌面运行记录 | Boss gate 注入问题；DS-Hns Node 24 测试失败；Throne 源私有且测试失败。归属未审计 |
| 任务编排与失败恢复 | [Boss](case-studies/boss/testing-and-reliability.md)；[DS-Hns](case-studies/ds-hns/testing-and-reliability.md)；[CRI](case-studies/cri/testing-and-reliability.md) | 能分析状态、重试/中断/恢复及证据门的设计意图 | 多个恢复路径未故障注入；CRI 未实际提交研究任务；不能据设计描述证明个人主导实现 |
| 隐私与授权策略 | [CRI](case-studies/cri/security-and-limitations.md) `7ceeeb6`；[Utopia](case-studies/utopia/security-and-limitations.md) `2ce57e0` | 固定版本可见确定性策略/契约拒绝路径及限制分析 | CRI 源私有、健康为 degraded；Utopia 测试失败；策略存在不等于端到端威胁模型验证 |
| 跨客户端/节点系统 | [Utopia](case-studies/utopia/system-design.md)；[Throne](case-studies/celestial/system-design.md) | 案例呈现 Gateway/客户端/节点和桌面/Runtime/子产品边界 | Utopia 有 degraded 状态且未完成浏览器验收；Throne 源私有，LAN/TLS 未测 |
| 科学软件与证据溯源 | [Drug Simulator](case-studies/drug-simulator/evidence.md) `a2d2be8` | 109 项软件测试、桌面运行、输入/证据/报告边界可核验 | 无外部模型验证、科学基准或临床验证；不得视为医学能力认证 |
| 研究/AI 编排 | [DS-Hns](case-studies/ds-hns/evidence.md)；[CRI](case-studies/cri/evidence.md)；[Boss](case-studies/boss/evidence.md) | 可讨论 Runtime、Provider/候选边界、隐私与任务控制 | DS-Hns 失败和审计公告；CRI 没有真实研究闭环且源私有；Boss 授权门存在限制 |
| 自动化测试与证据治理 | 六个重点案例的 `evidence.md` 与 `testing-and-reliability.md` | 档案保留固定 SHA、环境、通过/失败/跳过及未运行项 | 结果跨不同代码库不可直接比较；两案私有；个别测试命令/日志不完整 |
| 个人交付与量化影响 | 各案例 `contribution.md`、[工程简介](PROFILE.md) | 可见职责边界、Agent 限定、已知归属差异 | 没有经审计的本人交付清单、时间线、用户/业务影响、推荐或岗位匹配数据；不可推出贡献百分比 |

| Competency theme | Primary cases and pinned evidence | What the evidence can support | Evidence limits |
|---|---|---|---|
| Desktop and Runtime architecture | [Codex Boss](case-studies/boss/evidence.md) `8df428e`; [DS-Hns](case-studies/ds-hns/evidence.md) `d3ac693`; [Throne](case-studies/celestial/evidence.md) payload `f297825` | Review of renderer/main/Host boundaries, process lifecycle, and desktop run records | Boss gate-injection gap; DS-Hns Node 24 test failure; Throne source private and tests failing. Ownership unaudited |
| Task orchestration and recovery | [Boss](case-studies/boss/testing-and-reliability.md); [DS-Hns](case-studies/ds-hns/testing-and-reliability.md); [CRI](case-studies/cri/testing-and-reliability.md) | Analysis of state, retry/interruption/recovery, and evidence-gate design intent | Multiple paths lack fault injection; no actual CRI research task; design notes do not prove personal implementation ownership |
| Privacy and authorization policy | [CRI](case-studies/cri/security-and-limitations.md) `7ceeeb6`; [Utopia](case-studies/utopia/security-and-limitations.md) `2ce57e0` | Deterministic policy/contract rejection paths and limitation analysis are visible at pinned revisions | CRI source private and health degraded; Utopia tests fail; a policy's existence is not end-to-end threat-model verification |
| Cross-client/node systems | [Utopia](case-studies/utopia/system-design.md); [Throne](case-studies/celestial/system-design.md) | Cases present Gateway/client/node and desktop/Runtime/subproduct boundaries | Utopia degraded without browser acceptance; Throne source private, LAN/TLS untested |
| Scientific software and provenance | [Drug Simulator](case-studies/drug-simulator/evidence.md) `a2d2be8` | 109 software tests, desktop run, and input/evidence/report boundaries are inspectable | No external model validation, scientific benchmark, or clinical validation; not a medical qualification |
| Research/AI orchestration | [DS-Hns](case-studies/ds-hns/evidence.md); [CRI](case-studies/cri/evidence.md); [Boss](case-studies/boss/evidence.md) | Discussion of Runtime, provider/candidate boundaries, privacy, and task control | DS-Hns failure/advisories; no real CRI research loop and private source; Boss authorization-gate limitation |
| Automated testing and evidence governance | `evidence.md` and `testing-and-reliability.md` across six featured cases | Portfolio retains pinned SHAs, environments, pass/fail/skip, and unrun checks | Results across repositories are not directly comparable; two repositories are private; some commands/logs are incomplete |
| Individual delivery and quantified impact | Each case's `contribution.md`; [profile](PROFILE.md) | Role boundaries, Agent limits, and known attribution discrepancies are visible | No audited personal deliverable list, timeline, user/business impact, references, or role match; no contribution percentage can be inferred |

招聘方阅读建议：先选目标岗位对应案例，再查看失败项和限制，最后核对本人负责的具体交付。没有岗位描述和候选人确认材料时，本矩阵仅作技术主题导航。
Recruiter guidance: choose cases relevant to the target role, inspect failures and limits, then verify the candidate's specific owned deliverables. Without a role description and candidate-confirmed materials, this matrix is only a guide to technical topics.
