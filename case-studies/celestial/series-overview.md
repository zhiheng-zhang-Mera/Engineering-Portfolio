# Celestial 系列导览
Celestial Series Overview

Celestial 系列在本作品集中的三个重点案例分别是桌面平台 Celestial Throne、隐私优先研究编排系统 CRI，以及循证药物机制模拟器 Drug Simulator。它们共享“本机优先、可观察边界、明确失败/未验证状态”的工程关注点，但属于独立产品，不是同一进程中的微服务套件。
The three featured Celestial cases in this portfolio are the desktop platform Celestial Throne, the privacy-first research orchestration system CRI, and the evidence-governed Drug Simulator. They share engineering themes of local-first operation, observable boundaries, and explicit failure/unverified states, but remain separate products rather than a microservice suite in one process.

## 产品分工与固定证据
## Product roles and pinned evidence

| 产品 | 职责 | 固定证据与已核验结果 | 主要边界 |
|---|---|---|---|
| [Celestial Throne](README.md)（私有源） | Windows 桌面工作台与本机 Runtime；通过静态定义表发现、启动独立 Celestial 产品。 | 发布 payload `f297…`：535 通过、2 失败、7 跳过；2026-12-03 当前代码 HEAD 两次全量复跑各 537 通过、7 跳过、0 失败；本机五个已安装子产品实启。 | 源码私有，公开读者需授权；Android Console 经 `adb reverse` 回环访问，不代表 LAN；发布 payload 的旧测试记录有失败；两次当前源码复跑通过，但时序竞态尚无代码修复。 |
| [Celestial Throne](README.md) (private source) | Windows desktop workbench and local Runtime; discovers/launches standalone Celestial products through static definitions. | Published payload `f297…`: 535 passed, 2 failed, 7 skipped; two full-suite reruns on current code HEAD on 2026-12-03 each had 537 passed, 7 skipped, 0 failed; five installed subproducts launched locally. | Source is private and requires access; Android Console uses loopback through `adb reverse`, not LAN; the old payload record has failures; two current-source reruns passed, but the timing races have no code fix. |
| [Celestial Research Intelligence](../cri/README.md)（私有源） | 本机研究 Host、会话/运行状态与隐私策略；外部候选只收到经策略审核的子任务。 | `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`；165 项测试通过、Release 0 警告/错误；隔离健康 API HTTP 200 但 `degraded`，本机模型不可用，未提交研究任务。 | 源码私有，公开读者需授权；未验证真实外部 API、研究闭环或负载。 |
| [Celestial Research Intelligence](../cri/README.md) (private source) | Local research Host, conversation/run state, and privacy policy; external candidates receive only policy-checked subtasks. | `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`; 165 tests passed and Release had 0 warnings/errors; isolated health API returned HTTP 200 but `degraded` because the local model was unavailable, and no research task was submitted. | Source is private and requires access; real external APIs, full research loop, and load were not verified. |
| [Celestial Drug Simulator](../drug-simulator/README.md)（公开源） | 离线桌面研究工具；将本地药物/生理证据、模拟计算和报告追溯结合。 | `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`；Python 3.14.3 下 109 项测试通过；记录桌面 UI 运行。 | 公开源；不提供临床决策、剂量建议或真实药物联用预测；软件测试不证明药理正确性。 |
| [Celestial Drug Simulator](../drug-simulator/README.md) (public source) | Offline desktop research tool combining local drug/physiology evidence, simulation, and report provenance. | `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`; 109 tests passed on Python 3.14.3; desktop UI run recorded. | Public source; no clinical decisions, dose recommendations, or real drug-combination predictions; software tests do not establish pharmacological validity. |

上述各自固定 SHA 与测试结果不互相继承。CRI、Drug Simulator 的病例版本按各自 GitHub `main` 引用核对；CRI 仓库为私有、Drug Simulator 仓库为公开。Throne 第二轮“启动五个产品”验证的是当时安装在本机的产品 build，不应与三个独立案例的源码 SHA 等同。
Each pinned SHA and test result belongs to its own case. CRI and Drug Simulator were checked against their respective GitHub `main` refs; CRI is private and Drug Simulator is public. Throne's round-two launch of five products tested locally installed builds, not the source SHAs of the separate cases.

## 系列集成边界
## Series integration boundary

```mermaid
flowchart LR
  U[用户 / User] --> T[Celestial Throne<br/>桌面入口与本机 Runtime / desktop entry and local Runtime]
  T -->|静态产品发现 + 独立进程启动 / static discovery + separate-process launch| CRI[Celestial CRI<br/>研究 Host / research Host]
  T -->|静态产品发现 + 独立进程启动 / static discovery + separate-process launch| DS[Celestial Drug Simulator<br/>离线科学软件 / offline scientific software]
  T -.->|无已验证的共享数据库/API / no verified shared database/API| CRI
  T -.->|无已验证的研究数据互通 / no verified shared research data| DS
```

验证证明的是安装发现、真实独立进程启动和对 CRI 的本机健康探测，不证明 Throne 与 CRI/Drug Simulator 共享会话、任务协议、数据库或科学证据。细节见 [Throne 源码分析](README.md)、[CRI](../cri/README.md) 和 [Drug Simulator](../drug-simulator/README.md)。
Evidence establishes install discovery, actual separate-process launch, and a local CRI health probe. It does not establish shared sessions, task protocols, databases, or scientific evidence between Throne and CRI/Drug Simulator. See the [Throne source analysis](README.md), [CRI](../cri/README.md), and [Drug Simulator](../drug-simulator/README.md) for details.

## 系列视角下的工程主题
## Engineering themes across the series

- **权限和能力分离：** Throne 的进程启动目录表、CRI 的确定性隐私/供应商资格策略、Drug Simulator 的证据门控各自位于不同边界；不能因为同属 Celestial 就视为统一策略实现。
  **Separate permissions and capabilities:** Throne's process-launch registry, CRI's deterministic privacy/provider eligibility policy, and Drug Simulator's evidence gate live at different boundaries; a shared Celestial name does not imply a unified policy implementation.
- **本机优先但不等于离线全面验证：** Throne/CRI 的本地状态、Drug Simulator 的本地研究资料可缩小外发面，但本轮未验证全部网络、模型或科学场景。
  **Local-first does not mean fully offline-validated:** local state in Throne/CRI and local research data in Drug Simulator can reduce data egress, but this round did not verify every network, model, or scientific scenario.
- **Loopback 不是统一的权限语义：** CRI 把 loopback 进程置于本机信任域并授予完整设备权限；远端配对客户端需 Bearer 令牌，若路由声明了 `RequiredPermission` 再做细分检查。Throne 的 Android Console 则通过 `adb reverse` 访问回环服务，验证本身不代表 LAN 能力。相同的“本机优先”标签背后仍需分别审阅调用者信任模型。
  **Loopback does not imply a shared permission model:** CRI places loopback callers in the local trust domain with all device permissions. Paired remote clients need bearer tokens, with additional checks when a route declares `RequiredPermission`. Throne's Android Console reaches its loopback service through `adb reverse`, which does not establish LAN capability. The same “local-first” label still requires reviewing each caller trust model separately.
- **失败可见、结论有限：** Throne 已发布 payload 的历史记录有两项全量测试失败，但当前源码两次复跑通过；CRI 健康为 degraded，Drug Simulator 明示不具临床效度。阅读者应将历史失败、未修复的时序风险和其它负面结果纳入成熟度判断。
  **Visible failures and bounded claims:** Throne's published payload has a historical record of two full-suite failures, while two current-source reruns passed; CRI health is degraded, and Drug Simulator explicitly lacks clinical validity. Historical failures, the unfixed timing risk, and other negative results remain part of the maturity assessment.
- **模型输出与证据采样边界：** Drug Simulator 的合成暴露核用有限几何级数处理 `kτ ≤ t` 的给药事件；2048 点上限触发的抽样可能漏掉给药时刻，不能当峰值分析。该限制只属于 Drug Simulator 的计算/展示路径，不是 CRI 或 Throne 的共享数据契约。
  **Model-output and evidence-sampling boundaries:** The Drug Simulator's synthetic exposure kernel uses a finite geometric sum over dose events with `kτ ≤ t`; sampling above the 2048-point cap may omit dose times and is not peak analysis. This limitation belongs to the Drug Simulator's calculation/display path, not a shared data contract with CRI or Throne.
- **进程启动的健康归属与生命周期：** Throne 对 CRI 使用固定 loopback 健康 URL，HTTP 成功不与新启动 PID 关联；观察超时返回 `RUNNING` 时不终止产品进程。该启动观察器不是共享健康协议、单实例门或子进程 supervisor。
  **Health attribution and process lifecycle:** Throne uses a fixed loopback health URL for CRI, and HTTP success is not tied to the newly started PID; returning `RUNNING` after an observation timeout does not terminate the product process. This launch observer is not a shared health protocol, single-instance gate, or child-process supervisor.
- **资料指纹与执行代码身份分开：** Drug Simulator 的输入/目录 SHA-256 可比较数据快照，但报告未自带源码 commit 或构建散列；CRI、Throne 的固定源码案例同样不能仅由数据哈希替代运行记录。各案溯源层级须分别核验。
  **Data fingerprints are separate from executing-code identity:** Drug Simulator's input/catalog SHA-256 values can compare data snapshots, but its report omits a source commit or build hash. Data hashes likewise cannot replace run records for the pinned CRI/Throne cases; provenance layers must be assessed separately.
- **本机优先不等于没有联网路径：** Drug Simulator 的 PGx 研究页可按用户触发刷新固定 CPIC/Mayo 来源，随后以校验的本机快照做范围受限的组均值估算；来源许可复核与临床预测验证均未完成。
  **Local-first does not mean there is no network path:** The Drug Simulator PGx research view can refresh fixed CPIC/Mayo sources when triggered by a user, then use a validated local snapshot for a domain-limited group-mean estimate; source licensing review and clinical prediction validation remain incomplete.

## 贡献与系列归属
## Contribution and series attribution

三个项目有各自的源码历史与贡献记录，不把 Throne 的 Git 作者统计套用到 CRI 或 Drug Simulator，也不把项目之间的启动关系解释成同一作者完成全部系统。请分别查看 [Throne 贡献记录](contribution.md)、[CRI 贡献记录](../cri/contribution.md) 和 [Drug Simulator 贡献记录](../drug-simulator/contribution.md)。
The three projects have separate source histories and contribution records. Throne's Git author counts are not applied to CRI or Drug Simulator, and their launch relationship is not treated as proof that one author implemented every system. See [Throne contributions](contribution.md), [CRI contributions](../cri/contribution.md), and [Drug Simulator contributions](../drug-simulator/contribution.md) separately.
