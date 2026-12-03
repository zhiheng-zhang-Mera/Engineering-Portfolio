# 技能与证据矩阵
# Skills and Evidence Matrix

本表映射“案例中可观察到的工程证据”，不等同于候选人已经通过独立技能认证。成熟度标签描述案例证据而非人的能力评级；所有结论仅绑定表中固定版本，**个人归属仍需逐项核验**。
This matrix maps observable engineering evidence in the cases; it is not an independent certification of candidate skills. Maturity labels describe case evidence, not a rating of the person. Claims are bound to the pinned revisions listed here; **individual ownership still requires itemized verification**.

| 证据成熟度标签 | 使用规则 |
|---|---|
| **已展示（产物）** | 有可检查的源码/文档/运行结果直接呈现该特定工程能力，但不自动证明个人独立完成。 |
| **部分展示** | 有固定版本、测试或运行观察，但覆盖有限、存在失败，或未包含端到端/安全/真实性验证。 |
| **概念/设计** | 只有计划、设计描述或架构目标，缺少足够实施与运行证据。 |
| **尚无证据** | 当前案例材料没有足以支持该能力的具体证据。 |

| Evidence maturity label | Rule |
|---|---|
| **Demonstrated (artifact)** | Inspectable source/document/runtime evidence directly shows that specific engineering capability, but does not prove individual unaided ownership. |
| **Partially demonstrated** | A pinned revision, test, or runtime observation exists, but coverage is limited, failures remain, or end-to-end/security/validity checks are absent. |
| **Conceptual/design** | Only a plan, design description, or architecture objective exists, without sufficient implementation/runtime evidence. |
| **Not yet evidenced** | Current case materials contain no concrete evidence sufficient to support the competency. |

| 能力主题 | 主要案例与固定证据 | 案例证据成熟度 | 可支持的判断与限制 |
|---|---|---|---|
| 桌面与 Runtime 架构 | [Codex Boss](case-studies/boss/evidence.md) `8df428e`；[DS-Hns](case-studies/ds-hns/evidence.md) `d3ac693`；[Throne](case-studies/celestial/evidence.md) payload `f297825` | **部分展示** | 多个真实/源码架构边界可审阅；Boss gate 注入问题、DS-Hns Node 24 失败；Throne 源私有且测试失败。个人归属未审计 |
| 任务编排与失败恢复 | [Boss](case-studies/boss/testing-and-reliability.md)；[DS-Hns](case-studies/ds-hns/testing-and-reliability.md)；[CRI](case-studies/cri/testing-and-reliability.md) | **部分展示** | 有状态/恢复设计证据，但多个恢复路径未故障注入；CRI 未实际提交研究任务，不能据设计证明个人主导实现 |
| 隐私与授权策略 | [CRI](case-studies/cri/security-and-limitations.md) `7ceeeb6`；[Utopia](case-studies/utopia/security-and-limitations.md) `2ce57e0` | **部分展示** | 固定版本有策略/契约拒绝路径；CRI 源私有且 health degraded，Utopia 有失败；无端到端威胁模型验证 |
| 跨客户端/节点系统 | [Utopia](case-studies/utopia/system-design.md)；[Throne](case-studies/celestial/system-design.md) | **部分展示** | Gateway/客户端/节点和桌面/Runtime/子产品边界有记录；Utopia degraded、无浏览器验收；Throne LAN/TLS 未测 |
| 科学软件与证据溯源 | [Drug Simulator](case-studies/drug-simulator/evidence.md) `a2d2be8` | **已展示（产物）** | 固定源码、109 项测试与桌面运行支持软件工程能力讨论；无外部模型验证/科学基准/临床验证，不构成医学能力认证 |
| 研究/AI 编排 | [DS-Hns](case-studies/ds-hns/evidence.md)；[CRI](case-studies/cri/evidence.md)；[Boss](case-studies/boss/evidence.md) | **部分展示** | 有 Runtime/provider/候选边界和控制设计；DS-Hns 测试失败/公告、CRI 无真实研究闭环且源私有、Boss 授权门有限制 |
| 自动化测试与证据治理 | 六案 `evidence.md` 与 `testing-and-reliability.md` | **已展示（作品集产物）** | 作品集固定 SHA、环境、通过/失败/跳过和未运行项；测试套件不可跨仓库比较，两案源私有，个别原始日志/命令不完整 |
| 个人交付与量化影响 | 各案例 `contribution.md`、[工程简介](PROFILE.md) | **尚无证据** | 缺本人确认的交付清单、时间线、用户/业务影响、推荐和岗位匹配数据；不可推出贡献比例 |
| HCI/可穿戴研究设计 | [Celestial Smart Glass 固定版本筛查](CANDIDATE-REVIEWS.md) `a6147945` | **概念/设计** | 仓库属于研究计划；材料明示无原型、硬件兼容、参与者数据或伦理批准，不能称为 HCI/嵌入式交付经验 |
| 嵌入式设备实现与硬件验证 | [ESP32 Health / VR Glove 固定版本筛查](CANDIDATE-REVIEWS.md) | **尚无证据** | 候选仓库有接口/固件源码描述，但未找到自动测试或可核验硬件运行；需额外案例审阅 |

| Competency theme | Primary cases and pinned evidence | Case evidence maturity | Supported judgment and limits |
|---|---|---|---|
| Desktop and Runtime architecture | [Codex Boss](case-studies/boss/evidence.md) `8df428e`; [DS-Hns](case-studies/ds-hns/evidence.md) `d3ac693`; [Throne](case-studies/celestial/evidence.md) payload `f297825` | **Partially demonstrated** | Several source/runtime boundaries are inspectable; Boss gate-injection gap, DS-Hns Node 24 failure; Throne private source and failed tests. Ownership unaudited |
| Task orchestration and recovery | [Boss](case-studies/boss/testing-and-reliability.md); [DS-Hns](case-studies/ds-hns/testing-and-reliability.md); [CRI](case-studies/cri/testing-and-reliability.md) | **Partially demonstrated** | State/recovery designs exist, but many paths lack fault injection; no actual CRI research task; design does not prove personal implementation ownership |
| Privacy and authorization policy | [CRI](case-studies/cri/security-and-limitations.md) `7ceeeb6`; [Utopia](case-studies/utopia/security-and-limitations.md) `2ce57e0` | **Partially demonstrated** | Pinned revisions show policy/contract rejection paths; CRI source private/health degraded and Utopia has failures; no end-to-end threat-model validation |
| Cross-client/node systems | [Utopia](case-studies/utopia/system-design.md); [Throne](case-studies/celestial/system-design.md) | **Partially demonstrated** | Gateway/client/node and desktop/Runtime/subproduct boundaries are documented; Utopia degraded/no browser acceptance; Throne LAN/TLS untested |
| Scientific software and provenance | [Drug Simulator](case-studies/drug-simulator/evidence.md) `a2d2be8` | **Demonstrated (artifact)** | Pinned source, 109 tests, and desktop run support software-engineering discussion; no external model validation/scientific benchmark/clinical validation |
| Research/AI orchestration | [DS-Hns](case-studies/ds-hns/evidence.md); [CRI](case-studies/cri/evidence.md); [Boss](case-studies/boss/evidence.md) | **Partially demonstrated** | Runtime/provider/candidate-boundary designs exist; DS-Hns failures/advisories, no real CRI loop/private source, and Boss authorizer limit |
| Automated testing and evidence governance | `evidence.md` and `testing-and-reliability.md` across six featured cases | **Demonstrated (portfolio artifact)** | Portfolio pins SHAs/environments/pass/fail/skip/unrun checks; suites are incomparable, two source repos are private, and some raw commands/logs are incomplete |
| Individual delivery and quantified impact | Each case's `contribution.md`; [profile](PROFILE.md) | **Not yet evidenced** | No candidate-confirmed deliverable list, timeline, user/business impact, references, or role match; no contribution share can be inferred |
| HCI/wearable research design | [Celestial Smart Glass pinned-revision triage](CANDIDATE-REVIEWS.md) `a6147945` | **Conceptual/design** | Repository is a research plan; it states there is no prototype, hardware compatibility, participant data, or ethics approval, so this is not HCI/embedded delivery experience |
| Embedded-device implementation and hardware verification | [ESP32 Health / VR Glove pinned-revision triage](CANDIDATE-REVIEWS.md) | **Not yet evidenced** | Candidate repositories describe interface/firmware source, but no automated tests or verifiable hardware run were found; a separate case review is needed |

招聘方阅读建议：先选目标岗位对应案例，再查看失败项和限制，最后核对本人负责的具体交付。没有岗位描述和候选人确认材料时，本矩阵仅作技术主题导航。
Recruiter guidance: choose cases relevant to the target role, inspect failures and limits, then verify the candidate's specific owned deliverables. Without a role description and candidate-confirmed materials, this matrix is only a guide to technical topics.
