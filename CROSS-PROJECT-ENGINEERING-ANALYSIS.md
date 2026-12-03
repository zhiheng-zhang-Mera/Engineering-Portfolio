# 跨项目工程分析
# Cross-Project Engineering Analysis

本文比较六个固定版本案例所呈现的系统问题、架构取舍、验证状态和招聘证据边界。各项目的版本、平台和测试套件不同，计数不可相加或横向解释为统一质量分数。项目仓库存在不等于个人独立实现；贡献范围见各案例页。
This document compares the system problems, architectural choices, verification states, and hiring-evidence boundaries across six pinned case studies. Revisions, platforms, and test suites differ, so counts must not be summed or interpreted as a common quality score. Repository existence does not establish individual authorship; see each case for contribution boundaries.

## 一页比较
## At-a-glance comparison

| 项目 | 主要系统边界 | 当前固定验证 | 最重要未闭环项 | 公开复核与归属边界 |
|---|---|---|---|---|
| [Codex Boss](case-studies/boss/README.md) | Electron renderer/preload/main、任务/执行 adapters 与本机持久状态 | 固定 SHA 本机 3,673 通过、5 失败；typecheck/build 与 smoke 通过 | execution gate 能力授权器并非主流程默认注入；失败数与旧摘要 9 项不一致 | 公开源码；作者审计/任务级个人归属未完整，Agent 范围需按记录理解 |
| [DS-Hns](case-studies/ds-hns/README.md) | Electron 桌面/官方 Harness UI、独立 Node Runtime、扩展和重启治理 | Node 24 两次各 2,122/2,125 通过、1 失败、2 跳过；Node 22 CI 通过；语法 307/307 | Runtime Client 进程终止后 in-flight 请求失败；重启恢复故障矩阵与依赖公告处理未完成 | 公开源码，固定 SHA 是 `main`；当前整理轮没有重新逐行读取源码 |
| [Celestial Drug Simulator](case-studies/drug-simulator/README.md) | Tk UI、方案/暴露计算、证据匹配、报告溯源、可选解剖 WebView | Python 3.14.3：109 项通过并观察 UI 运行 | Node WebView 测试未运行；没有模型验证、外部基准或临床验证 | 公开源码；科学效度与代码测试明确分离 |
| [Utopia](case-studies/utopia/README.md) | Web/Android clients、Gateway/City、SQLite、节点与能力服务 | 固定 SHA 本机 2,042 通过、3 失败、12 跳过；Gateway health 为 degraded | 两项 capability bridge 失败、一项 yaml inventory 失败；节点租约/重复副作用、WS 重同步和 Store 故障注入仍待验证，未获浏览器截图 | 固定仓库公开；部分旧验收报告是独立历史证据，不等同本机复验；详见[可靠性矩阵](case-studies/utopia/reliability-matrix.md) |
| [CRI](case-studies/cri/README.md) | 本机研究 Host、确定性隐私/资格策略、外部候选调度与结果 | 固定 SHA 165 项通过、Release 0 警告/错误；隔离 health HTTP 200 但 degraded | 本机模型缺失，未提交研究任务、未调用真实外部服务、负载未测 | 源仓库私有；公开读者无法检查实现或原始日志；归属比例未审计 |
| [Celestial Throne](case-studies/celestial/README.md) | Avalonia Desktop/Presentation、命名管道 Runtime、静态子产品启动、loopback Console | 固定 payload 535 通过、2 失败、7 跳过；Debug build 0 警告/错误；五个安装产品启动 | 两项失败未修复、焦点测试计数 18/24 不一致、Agent author 标签差异待核实 | 源仓库私有；Android 实测经 USB `adb reverse`，不证明 LAN；原始日志未公开 |

| Project | Primary system boundary | Current pinned verification | Most important open item | Public review and attribution boundary |
|---|---|---|---|---|
| [Codex Boss](case-studies/boss/README.md) | Electron renderer/preload/main, task/execution adapters, and local durable state | At pinned SHA: 3,673 local passes and 5 failures; typecheck/build and smoke passed | Execution-gate capability authorizer is not injected by default in the main flow; failure count differs from an older summary of 9 | Public source; author audit/task-level personal attribution is incomplete; interpret Agent scope per records |
| [DS-Hns](case-studies/ds-hns/README.md) | Electron desktop/official Harness UI, detached Node Runtime, extensions, restart governance | Node 24 twice: 2,122/2,125 passed, 1 failed, 2 skipped; Node 22 CI passed; syntax 307/307 | Runtime Client in-flight request fails after child termination; restart/recovery fault matrix and advisory disposition incomplete | Public source; pinned SHA is `main`; this documentation round did not reread source line by line |
| [Celestial Drug Simulator](case-studies/drug-simulator/README.md) | Tk UI, regimen/exposure calculation, evidence matching, provenance reports, optional anatomy WebView | Python 3.14.3: 109 passed and UI launch observed | Node WebView test unrun; no model validation, external benchmark, or clinical validation | Public source; scientific validity is separated from code tests |
| [Utopia](case-studies/utopia/README.md) | Web/Android clients, Gateway/City, SQLite, nodes, and capability services | Pinned SHA local: 2,042 passed, 3 failed, 12 skipped; Gateway health degraded | Two capability-bridge failures and one yaml inventory failure; node-lease/duplicate-side-effect, WS resynchronization, and Store fault injection remain unverified; no browser screenshot | Public pinned repository; older acceptance reports are separate historical evidence, not local reruns; see [reliability matrix](case-studies/utopia/reliability-matrix.md) |
| [CRI](case-studies/cri/README.md) | Local research Host, deterministic privacy/eligibility policy, external candidate scheduling, and results | Pinned SHA: 165 passed, Release 0 warnings/errors; isolated health HTTP 200 but degraded | Local model unavailable; no research task, real external service, or load test | Source repository private; public readers cannot inspect implementation/raw logs; attribution share unaudited |
| [Celestial Throne](case-studies/celestial/README.md) | Avalonia Desktop/Presentation, named-pipe Runtime, static subproduct launch, loopback Console | Pinned payload: 535 passed, 2 failed, 7 skipped; Debug build 0 warnings/errors; five installed products launched | Two failures unresolved, focused-test count discrepancy 18/24, Agent author-label discrepancy unresolved | Source repository private; Android run used USB `adb reverse`, not LAN; raw logs are not public |

## 共同的工程模式与不同实现
## Shared engineering patterns and distinct implementations

## AI 辅助开发工作流与可核验边界
## AI-assisted development workflow and evidence boundary

当前约定的产品开发协作序列为：人工定义目标与约束 → AI agent 列举可行选择 → 人工选定方案 → Agent 按选定方案编码并编写/运行自动化测试 → 人工审阅结果、决定接受或修改 → 人工授权发布。Agent 生成代码或测试结果本身不代表通过审查，更不代表发布；测试通过也只支持其覆盖的断言。公开案例没有统一的历史 session 日志或逐项审批记录，因此此流程描述当前授权边界，不追溯证明六个项目历史上每次开发都完全遵循。
The current product-development collaboration sequence is: human defines goals/constraints → AI agent enumerates feasible choices → human selects an approach → Agent codes to that approach and writes/runs automated tests → human reviews and accepts or requests changes → human authorizes release. Agent-generated code or test results do not themselves represent review or release; test passes support only the assertions they cover. Public cases do not provide a shared historical session log or itemized approval records, so this workflow describes the current authorization boundary and does not prove every historical development action across all six projects followed it.

项目级陈述和历史差异集中见[个人贡献矩阵](PERSONAL-CONTRIBUTION-MATRIX.md)。Boss/DS-Hns 旧材料包含超出当前范围的“自验收/匿名视角审查”，Throne 有一条 `Celestial Agent` author 标签文档提交；未有足够历史材料判断它们的具体操作者、授权和人工复核，不能据此推导 agent 自主决策，也不能宣称不存在归属矛盾。
Project-level statements and historical discrepancies are consolidated in the [personal contribution matrix](PERSONAL-CONTRIBUTION-MATRIX.md). Older Boss/DS-Hns materials include “self-acceptance/anonymous perspective review” beyond current scope, and Throne has one `Celestial Agent` author-labeled documentation commit. Available historical records do not establish the precise actor, authorization, and human review, so they cannot support a claim of autonomous Agent decisions or a claim that no attribution inconsistency exists.

### 状态权威与 UI/后台分离
### Authoritative state and UI/background separation

Boss、DS-Hns、CRI、Throne 和 Utopia 都把一部分权威状态放在 UI 之外或服务端组件中：Boss 的 Electron main/local store，DS-Hns 的 detached Runtime Host，CRI 的本机 Host，Throne 的后台 Runtime，Utopia 的 City/Gateway。分离降低 UI 生命周期对状态的耦合，却增加 IPC/API、生命周期协调、恢复和权限校验责任。项目各自的协议和数据模型不同，不能把它们视为同一个可复用实现。
Boss, DS-Hns, CRI, Throne, and Utopia place some authoritative state outside the UI or in a service component: Boss's Electron main/local store, DS-Hns's detached Runtime Host, CRI's local Host, Throne's background Runtime, and Utopia's City/Gateway. Separation reduces coupling between UI lifecycle and state, while adding IPC/API, lifecycle coordination, recovery, and authorization responsibilities. Their protocols and data models differ; they are not one shared implementation.

### 风险治理方式不同
### Different approaches to risk governance

Boss 将任务完成与证据/复核状态区分，但执行 gate 主流程授权器存在缺口；DS-Hns 将健康观察与重启执行拆开，但请求失败契约和重启故障矩阵未闭合；CRI 先执行隐私/候选资格筛选，但实际模型/外部研究闭环本次没有运行；Utopia 将权限策略和节点回执纳入契约，但本轮 Gateway degraded 且若干测试失败；Drug Simulator 用证据适用性和不确定状态避免缺失资料变成药物预测；Throne 用静态子产品目录与 loopback 控制面缩小集成面，但全量测试仍失败。相似的“显式边界”主题不代表同等安全或成熟度。
Boss separates task completion from evidence/review state, but its main-flow execution-gate authorizer has a gap. DS-Hns separates health observation from restart execution, but its request-failure contract and restart fault matrix remain open. CRI filters privacy/provider eligibility first, but the model/external research loop did not run this round. Utopia encodes authorization policies and node receipts in contracts, but its Gateway was degraded and tests failed. Drug Simulator uses evidence applicability and uncertainty states so missing data does not become a drug prediction. Throne narrows integration through a static product registry and loopback control plane, but its full test suite still has failures. A shared theme of explicit boundaries does not imply equal security or maturity.

### 验证强度不能用测试总数排名
### Test totals do not rank verification strength

测试数依赖仓库规模、测试粒度、环境和被测属性。Boss、Throne、Utopia 有明确失败；DS-Hns 的 Node 22 CI 与 Node 24 本机失败并存；CRI 的绿测试没有覆盖实际研究任务；Drug Simulator 的 109 项通过只建立软件行为证据，不能验证药理学。应阅读失败类型、未测路径和运行环境，而不是比较总数。
Test counts depend on repository size, test granularity, environment, and properties under test. Boss, Throne, and Utopia have explicit failures. DS-Hns has a passing Node 22 CI run and failing local Node 24 runs. CRI's passing suite did not cover an actual research task. Drug Simulator's 109 passing tests establish software-behavior evidence, not pharmacology. Read failure types, untested paths, and runtime environment rather than comparing totals.

## 跨项目架构思想的变体
## Variations of architectural ideas across projects

下表比较“同类工程问题如何在不同产品中落地”，不是项目演进时间线。现有证据不足以证明这些产品互相继承代码、模块或决策；除 Throne 与 Utopia 文档明确描述的关系外，不作直接衍生推断。
The table compares how different products address related engineering problems; it is not a project-evolution timeline. Available evidence does not establish code, module, or decision inheritance between these products. No direct derivation is inferred beyond relationships explicitly documented between Throne and Utopia.

| 工程思想 | 不同案例的实现形态 | 呈现的演进/变化 | 可下结论的边界 |
|---|---|---|---|
| 任务编排 | Utopia：Gateway/City 持有任务并由节点轮询领取；Boss：Main 组合 scheduler/adapters，task/run/artifact/evidence 持久化；DS-Hns：Runtime 管理 Harness/workers/健康恢复 | 从跨节点 claim/status 收据，到本机 task/run/evidence 闭环，再到 Runtime 级进程与 checkpoint 生命周期治理，复杂度和权威边界不同 | 这是架构形态对照；没有证据证明同一任务模型按时间从 Utopia 移植到其它项目 |
| Runtime 隔离 | Boss：Electron main 权威状态和隔离 adapters；DS-Hns：detached Node Host；Throne：桌面通过命名管道连接 .NET Runtime；Utopia：City 服务与执行节点分离 | 可见从应用进程内 authority，到独立后台 Host/Runtime 和跨节点服务边界的多种取舍 | 不构成安全等级排序；每种 IPC/网络授权、重连和故障恢复需分别验证 |
| 证据追溯 | Boss：artifact/review/checkpoint 与完成状态；Utopia：事件序号、节点 receipt/hash；CRI：研究产物元数据与审计；Drug Simulator：来源、适用性、不确定度、报告 schema | 证据从“任务是否完成”扩展为运行事件、外部执行审计或科学来源适用性，各域的证据对象不同 | 不同证据对象不能合并成一个跨产品审计链；CRI 源私有、Throne 日志不公开 |
| 人工授权与安全边界 | Boss 有执行 gate 但主流程默认未注入 authorizer；Utopia 对远程操作显式启用并限 shell/argv/workspace；CRI 先应用数据等级和 provider 资格策略；DS-Hns 将重启执行权集中到 Supervisor | 同一“人或策略控制高影响动作”问题分别落实为审批状态、节点 capability 配置、隐私策略或重启单一执行者 | 设计意图与强制运行时边界要区分；Boss、DS-Hns 的部分边界尤其未充分验证 |
| 本地与外部执行 | Drug Simulator 以本地参考资料与合成计算为主；Utopia 的 node work 在授权主机执行；CRI 设计本机模型与外部候选分流；Boss/DS-Hns 接多种本地/外部 runtime | 从完全本地科研工具到可选外部委派，再到分布式节点执行，数据最小化与可复现性问题随边界扩大 | CRI 本轮没有实际研究任务或真实外部 API 运行；不能把架构支持说成实证效能 |
| 缺失/失败的表示 | Drug Simulator 将缺失/不适用证据保留为不确定；Utopia 明示 degraded health 与拒绝状态；Throne/Boss/DS-Hns 的测试失败保留并绑定 SHA | 从领域模型中的 epistemic uncertainty 到运行健康/测试状态显式化，失败含义因领域而异 | 测试失败、degraded 和科学证据不足不是同一种质量度量 |

| Architectural idea | Different implementations across cases | Evolution/variation shown | Conclusion boundary |
|---|---|---|---|
| Task orchestration | Utopia: Gateway/City owns tasks and nodes poll claims; Boss: Main composes scheduler/adapters and persists task/run/artifact/evidence; DS-Hns: Runtime manages Harness/workers/health recovery | From cross-node claim/status receipts, to local task/run/evidence closure, to Runtime process/checkpoint lifecycle governance, with different complexity and authority boundaries | This is a comparison of forms; there is no evidence that one task model was chronologically ported from Utopia to another project |
| Runtime isolation | Boss: Electron main authority and isolated adapters; DS-Hns: detached Node Host; Throne: desktop connects to .NET Runtime over named pipes; Utopia: City service separated from execution nodes | Shows alternatives from in-process application authority to detached background Hosts/Runtimes and cross-node service boundaries | Not a security ranking; each IPC/network authorization, reconnect, and fault-recovery path needs separate verification |
| Evidence traceability | Boss: artifact/review/checkpoint and completion state; Utopia: event sequence and node receipt/hash; CRI: research-artifact metadata/audit; Drug Simulator: source, applicability, uncertainty, report schema | Evidence expands from “task completed” to runtime events, external-execution audit, or scientific-source applicability; evidence objects differ by domain | They do not form one cross-product audit chain; CRI source is private and Throne logs are unpublished |
| Human authorization and security boundary | Boss has an execution gate but the default main flow lacks an injected authorizer; Utopia explicitly enables and bounds remote operations by shell/argv/workspace; CRI applies data-class/provider eligibility first; DS-Hns centralizes restart authority in Supervisor | The same high-impact-action control problem appears as approval state, node capability configuration, privacy policy, or a sole restart executor | Separate design intent from enforced runtime boundary; some Boss/DS-Hns boundaries remain especially unverified |
| Local and external execution | Drug Simulator centers local references/synthetic calculation; Utopia executes node work on an authorized host; CRI designs local-model/external-candidate routing; Boss/DS-Hns connect multiple local/external runtimes | Ranges from fully local research software through optional external delegation to distributed-node execution, expanding data-minimization and reproducibility questions | CRI did not run an actual research task or real external API this round; architectural support is not measured effectiveness |
| Missing/failure representation | Drug Simulator preserves missing/inapplicable evidence as uncertainty; Utopia exposes degraded health and rejection states; Boss/Throne/DS-Hns retain failures bound to SHAs | Ranges from domain-level epistemic uncertainty to explicit runtime-health/test states, with different meanings | Test failure, degraded status, and insufficient scientific evidence are not one quality metric |

这些差异体现的是案例集合覆盖的设计空间，并非候选人的学习曲线或项目间代码传承。若要主张个人架构演进，需要决策日期、代码 lineage、项目 owner 和本人负责决策的可审计记录。
These differences show the design space covered by the cases, not a candidate learning curve or code lineage. A claim of personal architectural evolution would need dated decision records, code lineage, project ownership, and auditable evidence of decisions personally owned.

## 验证成熟度视图
## Verification maturity view

| 验证维度 | 相对较强的现有证据 | 主要缺口 |
|---|---|---|
| 自动化测试 | CRI 165 项和 Drug Simulator 109 项在各自固定版本通过；DS-Hns 有 Node 22 workflow | Boss/Throne/Utopia 有失败；DS-Hns Node 跨版本差异；不同套件不等价 |
| 实际运行 | Boss 本机 smoke；Throne 五个安装产品及 Android USB loopback；Drug Simulator UI | CRI API smoke 已跑、LocalOnly 研究任务因模型不可用而失败；Utopia 无浏览器；DS-Hns 无 clean-room 最终 GUI |
| 安全/权限 | CRI 隐私策略与 D3 阻断设计；Utopia 契约拒绝路径；Drug Simulator 不提供临床输出 | Boss gate 注入缺口；DS-Hns 扩展/IPC 权限未充分验证；Throne LAN/TLS/渗透未测 |
| 来源可审阅性 | Boss、DS-Hns、Drug Simulator、Utopia 公开仓库 | CRI、Throne 私有；公开摘要不可替代源码/日志审计 |
| 个人归属 | 各案有职责声明和边界 | 缺逐任务 owner、时间/交付审计、独立推荐与个人量化成果；Throne 另有 author 标签待查 |

| Verification dimension | Relatively stronger existing evidence | Main gaps |
|---|---|---|
| Automated tests | CRI's 165 and Drug Simulator's 109 tests passed at their pinned revisions; DS-Hns has a Node 22 workflow | Boss/Throne/Utopia have failures; DS-Hns cross-version discrepancy; suites are not equivalent |
| Runtime operation | Boss local smoke; Throne launched five installed products and Android USB loopback; Drug Simulator UI | CRI API smoke ran; LocalOnly research task failed because the model was unavailable; no Utopia browser; no DS-Hns final clean-room GUI |
| Security/authorization | CRI privacy policy/D3 block design; Utopia contract rejection paths; Drug Simulator excludes clinical outputs | Boss gate-injection gap; DS-Hns extension/IPC permissions insufficiently verified; Throne LAN/TLS/penetration untested |
| Source inspectability | Boss, DS-Hns, Drug Simulator, Utopia repositories are public | CRI and Throne are private; summaries do not replace source/log audit |
| Personal attribution | Each case has a role statement and boundary | No task-level owners, time/deliverable audit, independent references, or personal quantified outcomes; Throne also has an unresolved author-label discrepancy |

## 补充案例：本地金融研究工作流
## Supplementary case: local financial research workflow

[CFE 案例页](case-studies/cfe/README.md)补充了金融数据与本地研究工程证据，但不纳入上方六个重点案例的测试总览或成熟度比较。它的源码仓库为私有，故公开材料只能展示脱敏架构、固定版本结果和本机复跑摘要。
The [CFE case page](case-studies/cfe/README.md) adds evidence about financial data and local research engineering, but is not included in the six featured cases' test overview or maturity comparison above. Its source repository is private, so the public material is limited to redacted architecture, pinned-revision results, and local rerun summaries.

CFE `rebuild` 提交 `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab` 将 CRI 与本地多因子研究接入并修复 HTTP 错误分类：CRI 导出带 HTTPS 来源、摘要和 `PROPOSED` 状态的候选 JSON，CFE 由用户手动导入、审核，再将候选/手动/内置因子组合并按 `known_at` 时点评估。CRI `V4` 对应提交为 `1b96886cbf2c084ed9af49613429b877e08eaf43`。本轮 CFE 当前提交 522 Python/47 Electron、CRI 165 官方/2 导出契约测试通过；实时 smoke 使用前一 CFE 集成提交 `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`，HTTP 错误分类回归测试包含在当前提交 `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`。隔离 CRI Host 的 CFE 状态连接、LocalOnly 任务提交/查询成功，但研究任务因本机模型不可用而 `FAILED / CRI_LOCAL_MODEL_UNAVAILABLE`；合成候选文件导入校验通过。新 CFE 页面未留存 GUI 截图。CFE 分支尚未合入主线；该文件契约与可选本机 API 不构成共享数据库或统一审计链。
CFE `rebuild` commit `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab` links CRI to local multi-factor research and fixes HTTP error classification: CRI exports cited, digest-checked candidates in `PROPOSED` state; the user manually imports and reviews them in CFE before combining candidate, manual, and built-in factors for `known_at`-aware evaluation. The corresponding CRI `V4` commit is `1b96886cbf2c084ed9af49613429b877e08eaf43`. This round passed 522 CFE Python/47 Electron tests at the current commit and 165 official CRI/2 export-contract tests. The live smoke used the prior CFE integration commit `f1d8f4c1d7ab44f4070ffc8fd692058a6bc99bcc`, while HTTP error-classification regressions are covered by current commit `bacab34163af6c8f8b11fa96ae4a8dd3bf9263ab`. Against an isolated CRI Host, CFE status connected and a LocalOnly task could be submitted and queried, but research ended `FAILED / CRI_LOCAL_MODEL_UNAVAILABLE` because the local model was unavailable; synthetic candidate import validation passed. No GUI runtime screenshot was retained for the new CFE page. The CFE branch is not merged into main; this file contract and optional local API do not create a shared database or unified audit chain.

关联主题是“研究结果如何带着证据边界交付”：CFE 的试验登记、数据/代码摘要、时间切分与结论门控，和 [CRI](case-studies/cri/README.md) 的隐私/Provider 资格筛选、研究产物审计，以及 [Drug Simulator](case-studies/drug-simulator/README.md) 的来源适用性/不确定性表达，可以并排讨论数据来源、失败状态与结果可追溯性。它们采用不同领域模型；没有已验证的代码复用、共享数据或统一审计链。
The connecting theme is “delivering research results with their evidence boundaries”: CFE's trial registration, data/code digests, temporal splits, and verdict gates; [CRI](case-studies/cri/README.md)'s privacy/provider-eligibility screening and artifact audit; and [Drug Simulator](case-studies/drug-simulator/README.md)'s source-applicability and uncertainty handling can be compared around data provenance, failure states, and result traceability. They use different domain models; no verified code reuse, shared data, or unified audit chain is claimed.

这组材料提高了跨领域技术讨论的具体性，但仍没有替代外部复现、公开源代码访问、逐项个人归属审计或真实用户影响测量。
This material makes cross-domain technical discussion more concrete, but does not replace external reproduction, public source access, itemized personal-attribution review, or real user-impact measurement.

## 招聘方应如何解读
## How recruiters should interpret this portfolio

这些案例可用于选择技术面谈主题：桌面与 Runtime 生命周期、任务/执行授权、隐私策略、跨客户端状态、科学证据适用性。它们不能单独回答候选人是否在团队环境下独立交付、是否达到特定岗位级别或对业务产生何种影响。免面试直接录用需要候选人级经历、岗位要求、可审计所有权/结果、推荐/资格核验等证据；当前档案不具备这些条件。
These cases can help select technical-interview topics: desktop/Runtime lifecycle, task/execution authorization, privacy policy, cross-client state, and scientific-evidence applicability. They cannot alone establish independent delivery in a team, level fit for a specific role, or business impact. Hiring without interviews requires candidate-level experience, role requirements, auditable ownership/outcomes, references, and eligibility evidence; the current portfolio lacks these.
