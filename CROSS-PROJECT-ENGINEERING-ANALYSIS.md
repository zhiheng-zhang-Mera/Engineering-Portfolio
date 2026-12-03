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

## 验证成熟度视图
## Verification maturity view

| 验证维度 | 相对较强的现有证据 | 主要缺口 |
|---|---|---|
| 自动化测试 | CRI 165 项和 Drug Simulator 109 项在各自固定版本通过；DS-Hns 有 Node 22 workflow | Boss/Throne/Utopia 有失败；DS-Hns Node 跨版本差异；不同套件不等价 |
| 实际运行 | Boss 本机 smoke；Throne 五个安装产品及 Android USB loopback；Drug Simulator UI | CRI 未跑研究任务；Utopia 无浏览器；DS-Hns 无 clean-room 最终 GUI |
| 安全/权限 | CRI 隐私策略与 D3 阻断设计；Utopia 契约拒绝路径；Drug Simulator 不提供临床输出 | Boss gate 注入缺口；DS-Hns 扩展/IPC 权限未充分验证；Throne LAN/TLS/渗透未测 |
| 来源可审阅性 | Boss、DS-Hns、Drug Simulator、Utopia 公开仓库 | CRI、Throne 私有；公开摘要不可替代源码/日志审计 |
| 个人归属 | 各案有职责声明和边界 | 缺逐任务 owner、时间/交付审计、独立推荐与个人量化成果；Throne 另有 author 标签待查 |

| Verification dimension | Relatively stronger existing evidence | Main gaps |
|---|---|---|
| Automated tests | CRI's 165 and Drug Simulator's 109 tests passed at their pinned revisions; DS-Hns has a Node 22 workflow | Boss/Throne/Utopia have failures; DS-Hns cross-version discrepancy; suites are not equivalent |
| Runtime operation | Boss local smoke; Throne launched five installed products and Android USB loopback; Drug Simulator UI | CRI research task not run; no Utopia browser; no DS-Hns final clean-room GUI |
| Security/authorization | CRI privacy policy/D3 block design; Utopia contract rejection paths; Drug Simulator excludes clinical outputs | Boss gate-injection gap; DS-Hns extension/IPC permissions insufficiently verified; Throne LAN/TLS/penetration untested |
| Source inspectability | Boss, DS-Hns, Drug Simulator, Utopia repositories are public | CRI and Throne are private; summaries do not replace source/log audit |
| Personal attribution | Each case has a role statement and boundary | No task-level owners, time/deliverable audit, independent references, or personal quantified outcomes; Throne also has an unresolved author-label discrepancy |

## 招聘方应如何解读
## How recruiters should interpret this portfolio

这些案例可用于选择技术面谈主题：桌面与 Runtime 生命周期、任务/执行授权、隐私策略、跨客户端状态、科学证据适用性。它们不能单独回答候选人是否在团队环境下独立交付、是否达到特定岗位级别或对业务产生何种影响。免面试直接录用需要候选人级经历、岗位要求、可审计所有权/结果、推荐/资格核验等证据；当前档案不具备这些条件。
These cases can help select technical-interview topics: desktop/Runtime lifecycle, task/execution authorization, privacy policy, cross-client state, and scientific-evidence applicability. They cannot alone establish independent delivery in a team, level fit for a specific role, or business impact. Hiring without interviews requires candidate-level experience, role requirements, auditable ownership/outcomes, references, and eligibility evidence; the current portfolio lacks these.
