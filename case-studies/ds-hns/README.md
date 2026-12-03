# DS-Hns
# DS-Hns

**方向：** 研究工程与 agent runtime
**Focus:** Research engineering and agent runtime
**审阅版本：** [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f)。应用版本 `1.0.0-alien-rebuild`。
**Reviewed revision:** [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f). Application version `1.0.0-alien-rebuild`.

**源码访问：** DS-Hns 为公开仓库；本案例固定于 `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`，且该 SHA 当前仍是 GitHub `main`。以下架构说明综合既有固定版本证据登记与项目文档；本轮无法从旧本机目录读取完整源码，因此不增加未被这些材料支持的低层实现细节。
**Source access:** DS-Hns is a public repository; this case is pinned to `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`, which remains GitHub `main`. The architecture summary below synthesizes the existing pinned-revision evidence register and project documentation. The previous local source checkout is unavailable in this round, so no unsupported low-level implementation detail is added.

## 问题与架构
## Problem and architecture

DS-Hns 将官方 DeepSeek Harness 网页界面与源自 Alien 的 Electron 桌面壳及可选 Mega 扩展结合。独立的纯 Node Runtime Host 管理 Harness 进程、workers、工程与插件 host、Computer Use 核心，以及任务健康与恢复状态。Electron 客户端通过实例专属 runtime client 与其通信。官方网页界面不接收自定义 preload 或 DOM 注入。可选扩展在官方页面加载后挂载。
DS-Hns combines the official DeepSeek Harness web UI with an Alien-derived Electron shell and optional Mega extensions. A detached plain Node Runtime Host owns the Harness process, workers, engineering and plugin hosts, Computer Use core, and task health/recovery state. The Electron client communicates through an instance-specific runtime client. The official web UI receives no custom preload or DOM injection. Optional extensions mount after the official page loads.

内置 Health Scheduler 监视系统和队列压力，可提出重启请求。Restart Supervisor 是唯一的重启执行者，负责协调请求验证、安全边界、就绪状态与检查点连续性。见[架构图](architecture.mmd)和[证据登记](evidence.md)。
The built-in Health Scheduler observes system and queue pressure and may request a restart. Restart Supervisor is the sole restart executor and coordinates request validation, safe boundaries, readiness, and checkpoint continuity. See the [architecture diagram](architecture.mmd) and [evidence register](evidence.md).

## 运行与恢复边界
## Runtime and recovery boundaries

桌面壳和 Runtime Host 分属进程，使官方 Harness 页面生命周期与后台管理逻辑分开。证据材料确认桌面端使用 instance-scoped runtime client；当前公开案例未记载其完整 IPC 握手、重连退避、协议版本协商或消息幂等语义，因此不据此声称这些行为已经验证。Runtime 内的 Health Scheduler 负责观测并提出请求，Restart Supervisor 单独持有重启执行权；检查点连续性和就绪检测属于恢复流程，但本页不扩大为断电/崩溃场景已端到端验证。
Separating the desktop shell and Runtime Host keeps the official Harness page lifecycle apart from background management. The evidence confirms an instance-scoped runtime client; the public case record does not specify the full IPC handshake, reconnect backoff, protocol-version negotiation, or message-idempotency semantics, so these behaviors are not claimed as verified. Within the runtime, Health Scheduler observes and requests, while Restart Supervisor alone owns restart execution. Checkpoint continuity and readiness detection belong to recovery, but this is not expanded into a claim of end-to-end power-loss/crash validation.

## 固定版本的验证摘要
## Pinned-revision verification summary

固定版本语法检查覆盖 307/307 个源码文件。Node.js 24.14.0 下既有 `npm test` 连续两次均为 2,122 通过、2 跳过、1 失败（共 2,125）；失败落在 Runtime Client 子进程终止后的 in-flight 请求契约断言。Node 22 的 GitHub Actions workflow 在同一固定提交通过，但不能替代本机 Node 24 的失败记录。依赖审计曾报告 14 项公告（3 项 Critical）；该快照不是可利用性评估，也不能代表公告当前状态。桌面启动和 Runtime Host 启动曾观察到；现有图像是早前资格截图，并非本轮新截屏。详见[验证与可靠性](testing-and-reliability.md)。
At the pinned revision, syntax validation covered 307/307 source files. Two existing `npm test` runs on Node.js 24.14.0 each reported 2,122 passed, 2 skipped, and 1 failed (2,125 total); the failure was the in-flight request contract assertion after terminating the Runtime Client child process. The GitHub Actions workflow passed on Node 22 at the same pinned commit, but does not replace the local Node 24 failure record. A dependency audit snapshot reported 14 advisories (3 Critical); this is not an exploitability assessment or a statement of current advisory status. Desktop and Runtime Host startup were observed; the available image is an earlier qualification screenshot, not a fresh capture from this round. See [testing and reliability](testing-and-reliability.md).

## 贡献说明
## Contribution statement

项目资料记录人工主导系统结构、UI 改动、功能选择与交互设计，最终决策由人工负责。既有材料曾将 Agent 的“自验收”和“匿名视角审查”列为参与事项；与当前明确的 Agent 权限边界（只编码、枚举可行选择、自动化测试）相比，这两项归类尚未有逐项历史记录支持。本作品集的 HR 复核与匿名阅读属于当前文档审阅，不归入原产品实现；项目历史 Agent 的具体活动应以项目负责人确认的记录为准。没有加权交付审计，不报告个人贡献百分比。详见[贡献记录](contribution.md)。
Project materials say humans led system structure, UI changes, feature selection, and interaction design, with humans retaining final decisions. Earlier materials listed “self-acceptance” and “anonymous perspective review” as Agent activities; compared with the current explicit Agent boundary (coding, feasible-option enumeration, automated testing only), those classifications lack itemized historical records. This portfolio's recruiter review and anonymous reading are current documentation work, not original product implementation. Specific historical Agent activity should be confirmed from project-owner records. No weighted-deliverable audit exists, so no personal contribution percentage is reported. See [contribution record](contribution.md).

## 深入技术文档
## Detailed technical documents

- [系统设计](system-design.md) · [设计决策](design-decisions.md) · [验证与可靠性](testing-and-reliability.md)
- [System design](system-design.md) · [Design decisions](design-decisions.md) · [Testing and reliability](testing-and-reliability.md)
- [安全与限制](security-and-limitations.md) · [贡献记录](contribution.md) · [技术问答](technical-qa.md)
- [Security and limitations](security-and-limitations.md) · [Contribution record](contribution.md) · [Technical Q&A](technical-qa.md)

## 深入技术文档
## Detailed technical documents

- [系统设计](system-design.md) · [设计决策](design-decisions.md) · [验证与可靠性](testing-and-reliability.md)
- [System design](system-design.md) · [Design decisions](design-decisions.md) · [Testing and reliability](testing-and-reliability.md)
- [安全与限制](security-and-limitations.md) · [贡献记录](contribution.md) · [技术问答](technical-qa.md) · [证据登记](evidence.md)
- [Security and limitations](security-and-limitations.md) · [Contribution record](contribution.md) · [Technical Q&A](technical-qa.md) · [Evidence register](evidence.md)

## 截图
## Screenshot

![DS-Hns 资格验证截图 / DS-Hns qualification screenshot](screenshot-runtime.png)

上图是既有资格验证截图，不是证据登记中所述本机运行的截图。
The image above is an existing qualification capture, not a screenshot from the local run documented in the evidence register.

## 个人贡献
## Personal contribution

项目资料称人工主导系统结构、UI、功能选择与交互设计；AI agent 的现行授权边界为按人选方向编码、枚举可行选项和自动化测试。旧 README/evidence 还把自验收和匿名视角审查归为 Agent 工作，与该边界不一致，历史 session/审批记录未提供，故标作待核差异。无量化分配依据，不报告贡献比例。见[贡献记录](contribution.md)和[全局贡献矩阵](../../PERSONAL-CONTRIBUTION-MATRIX.md)。
Project materials say humans led system structure, UI, feature choices, and interaction design; the current AI-agent authorization is coding to human-selected direction, feasible-option enumeration, and automated testing. Older README/evidence also assign self-acceptance and anonymous perspective review to Agents, conflicting with this boundary; historical sessions/approvals are unavailable, so this remains unresolved. No quantitative allocation is available. See the [contribution statement](contribution.md) and [global contribution matrix](../../PERSONAL-CONTRIBUTION-MATRIX.md).

## 研究方法与修订记录
## Research method and revision record

固定版本还包含 ECQ v37 项目研究记录和论文修订证据包；challenge/external 与 B2 结果相同，样本、重复执行和发表状态边界见[证据登记](evidence.md)。该记录描述的是授权决策评估，不是金融研究或个人论文署名证明。
The pinned revision also contains the ECQ v37 project research record and paper-revision evidence package. Challenge/external results tie B2; sample, rerun, and publication-status boundaries are in the [evidence register](evidence.md). This record evaluates authorization decisions; it is not financial research or proof of personal paper authorship.
