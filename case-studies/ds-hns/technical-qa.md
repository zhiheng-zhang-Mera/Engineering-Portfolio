# 技术问答
# Technical Q&A

以下答复基于固定版本的既有架构说明与验证记录。由于本轮无法读取原始 checkout，凡证据未说明的协议细节都显式标记为未核实。
The answers below use existing architecture notes and verification records at the pinned revision. Because the source checkout could not be read in this round, protocol details absent from those records are explicitly marked unverified.

## 研究假设是什么？
## What is the research hypothesis?

项目资料将系统定位为官方 DeepSeek Harness、桌面壳、扩展和重启治理的组合。可评估的工程假设是：分离 UI 与 Runtime，并由专门 Supervisor 处理恢复，可提高生命周期可控性。现有材料没有对照实验、用户研究或量化成功指标，因此这是架构目标，不是研究结论。
The project materials position the system as a combination of the official DeepSeek Harness, desktop shell, extensions, and restart governance. The assessable engineering hypothesis is that separating UI and Runtime and assigning recovery to a dedicated Supervisor improves lifecycle control. The available materials contain no controlled experiment, user study, or quantitative success metric, so this is an architectural objective, not a research finding.

## 如何选择基线与实验控制？
## How are baselines and experimental controls selected?

固定版本验证环境包括 Windows、Node.js 24.14.0 本机测试与 Node.js 22 CI。两种环境结果应分别保留：Node 24 两次均有同一 Runtime Client 契约测试失败；Node 22 工作流通过。现有资料没有完整的实验基线、硬件矩阵或训练/推理测量，因此不能推断跨环境等价。
Pinned-revision verification includes local Windows/Node.js 24.14.0 tests and Node.js 22 CI. Keep the outcomes separate: Node 24 had the same Runtime Client contract test fail twice, while the Node 22 workflow passed. The available materials contain no complete experiment baseline, hardware matrix, or training/inference measurements, so cross-environment equivalence cannot be inferred.

## 哪些因素限制可复现性和外部效度？
## What limits reproducibility and external validity?

可重复性受 Node 版本、桌面运行环境、依赖解析与 GUI 验收条件影响。已有本机启动不是 clean-room 验收；纳入截图是早前资格记录，非本轮运行画面。外部效度也未通过用户规模、不同 Windows 主机或生产部署验证。证据登记列出版本和现存日志边界。
Reproducibility depends on Node version, desktop runtime, dependency resolution, and GUI acceptance conditions. The observed local startup is not a clean-room acceptance; the included screenshot is an earlier qualification record, not a capture from this run. External validity has not been established across users, different Windows hosts, or production deployments. The evidence register records the version and available-log boundaries.

## 为什么把 Electron Desktop 与 Runtime Host 分开？
## Why separate Electron Desktop and Runtime Host?

固定版本材料称 Runtime Host 是独立纯 Node 进程，桌面客户端经 instance-scoped runtime client 通信。这样可使 Harness/桌面窗口和后台 worker/健康治理拥有不同生命周期。代价是增加进程发现、启动顺序、通信失败和恢复协调问题。现有证据没有完整协议源码细节，不能断言 IPC 传输、安全令牌或重连实现。
Pinned-revision materials describe a detached plain Node Runtime Host and an Electron client communicating through an instance-scoped runtime client. This lets the Harness/desktop window and background workers/health governance have separate lifecycles. The cost is additional process discovery, startup ordering, communication failure, and recovery coordination. Available evidence lacks full protocol-source detail, so the IPC transport, security token, and reconnect implementation are not asserted.

## 官方 Harness UI 与自定义功能怎样划分？
## How are the official Harness UI and custom features separated?

记录的边界是官方网页 UI 不接收自定义 preload 或 DOM 注入，扩展在官方页面加载后挂载。这减少对上游 renderer 的直接侵入，但不证明扩展已由安全沙箱隔离；扩展权限模型和失败隔离强度仍需源码/运行验证。
The recorded boundary is that the official web UI receives no custom preload or DOM injection, while extensions mount after the official page loads. This reduces direct intrusion into the upstream renderer, but does not prove extensions are securely sandboxed; their permission model and failure-isolation strength still need source/runtime verification.

## Runtime client 如何与独立 Host 通信？
## How does the runtime client communicate with the detached Host?

固定版本架构材料只确认使用 instance-scoped runtime client。具体是何种 IPC/网络传输、如何发现端点、做何认证和协议兼容、超时或重连如何处理，现有证据没有写明。因而只能确认存在客户端/Host 通信抽象，不能给出传输安全或恢复语义保证。
Pinned-revision architecture materials only confirm an instance-scoped runtime client. The transport (IPC/network), endpoint discovery, authentication/protocol compatibility, timeout, and reconnect handling are not described in available evidence. We can confirm a client/Host communication abstraction, but not guarantee transport security or recovery semantics.

## 可选扩展初始化失败会怎样？
## What happens when an optional extension fails to initialize?

`DSH_DISABLE_MEGA=1` 让验证时可以不加载 Mega，并观察到桌面与 Runtime Host 启动；这证明有禁用入口，不证明启用时某扩展失败会被隔离，也不证明官方 Harness UI 始终可用。需要分别注入扩展加载异常并检查 UI、Runtime 与日志结果。
`DSH_DISABLE_MEGA=1` allowed verification to launch without Mega, with Desktop and Runtime Host startup observed. This proves a disable path, not isolation of a failing extension when enabled or continued availability of the official Harness UI. Inject extension-load failures and inspect UI, Runtime, and logs separately.

## 多个重启请求如何避免相互竞争？
## How are competing restart requests handled?

架构指定 Restart Supervisor 为唯一重启执行者，合理地将执行权集中；但现有证据没有记录合并/排队/丢弃策略、幂等键、并发锁或窗口期规则。不能据“单一执行者”就推断重复请求已去重或活跃任务不会被打断。
Architecture names Restart Supervisor as the sole restart executor, centralizing authority. Available evidence does not record coalescing/queue/drop policy, idempotency keys, concurrency locks, or timing windows. A single executor does not by itself prove duplicate requests are deduplicated or active tasks cannot be interrupted.

## 证据是否足以支持生产部署？
## Is the evidence sufficient for production deployment?

不足。当前有固定 SHA 的语法门、Node 22 CI、Node 24 本机重复失败、有限桌面启动观察和早前资格截图；缺少 Node 差异根因、重启/恢复故障注入、依赖公告处置、干净安装以及最终 GUI 验收。它支持技术沟通和下一步验证规划，不支持生产可靠性承诺。
No. Evidence includes the pinned syntax gate, Node 22 CI, repeated local Node 24 failure, limited desktop-startup observation, and an earlier qualification screenshot. It lacks the Node discrepancy root cause, restart/recovery fault injection, dependency-advisory disposition, clean installation, and final GUI acceptance. It supports technical discussion and planning further verification, not production reliability commitments.

## Health Scheduler 与 Restart Supervisor 分别做什么？
## What do Health Scheduler and Restart Supervisor do?

Health Scheduler 观测系统/队列压力并发出重启请求；Restart Supervisor 是唯一执行者，负责验证请求并协调安全边界、就绪检测和检查点连续性。分离观察/请求与执行/授权可集中重启权。具体阈值、请求去重、重启超时与恢复失败策略未在现有记录中展开，不能假设其覆盖所有故障。
Health Scheduler observes system/queue pressure and issues restart requests; Restart Supervisor is the sole executor, validating requests and coordinating safe boundaries, readiness checks, and checkpoint continuity. Separating observation/request from execution/authority centralizes restart control. Thresholds, request deduplication, restart timeouts, and recovery-failure policies are not detailed in the available record, so complete fault coverage is not assumed.

## Checkpoint 连续性证明了什么？
## What does checkpoint continuity establish?

架构资料将 checkpoint continuity 列为 Supervisor 协调的恢复能力。但案例没有展示持久化格式、校验规则、崩溃注入测试或恢复后任务语义。因此只能报告为架构设计边界，尚不能声称任意中断后任务恰好一次执行或状态无损恢复。
Architecture materials list checkpoint continuity as a recovery capability coordinated by the Supervisor. The case does not show persistence format, validation rules, crash-injection tests, or post-recovery task semantics. It can therefore be reported as an architectural boundary, not proof of exactly-once execution or lossless recovery after arbitrary interruption.

## 测试失败与 CI 通过是否矛盾？
## Do the local failure and CI pass conflict?

它们来自不同环境：本机 Node.js 24.14.0 两次全量测试均为 2,122/2,125 通过，且同一 Runtime Client in-flight 请求断言失败；CI 固定 Node.js 22 并通过其工作流门。这表明存在版本/环境敏感性或尚未解释的差异。没有 Node 22 本机复跑和失败根因分析，不能认定问题已被 CI 消除。
They come from different environments: both local Node.js 24.14.0 full runs passed 2,122/2,125 with the same Runtime Client in-flight request assertion failing; CI pins Node.js 22 and passed its workflow gates. This indicates version/environment sensitivity or an unexplained discrepancy. Without a local Node 22 rerun and root-cause analysis, CI cannot be said to have resolved the issue.

## 依赖审计中的 14 项公告代表什么？
## What do the 14 dependency advisories mean?

这是固定依赖解析快照中审计工具报告的公告数量（其中 3 项为 Critical），不等于 14 个已证实可利用漏洞，也不代表依赖当前状态。应在确定性锁文件和当前公告数据库下复审，再逐项检查可达代码、运行路径、修复版本与兼容性。
This is the count reported by an audit tool for a pinned dependency-resolution snapshot (including 3 Critical advisories). It does not mean 14 confirmed exploitable vulnerabilities or describe current dependency status. Re-review against a deterministic lockfile and current advisory database, then assess reachable code, runtime paths, fixed versions, and compatibility individually.

## 哪些验证仍缺失？
## What verification is still missing?

至少缺少：Node 22/24 对照复跑和契约测试根因；重启安全边界/请求竞争/超时/恢复失败故障注入；扩展权限与初始化失败隔离；干净机器安装和最终 GUI clean-room 验收；依赖公告逐项处置。现有截图不是本轮截图。上述项目完成前，不把构建期资格记录提升为生产就绪声明。
Gaps include: a Node 22/24 comparison rerun and contract-test root cause; fault injection for safe restart boundaries, request races, timeouts, and recovery failures; extension permissions and initialization-failure isolation; clean-machine installation and final GUI clean-room acceptance; and itemized dependency-advisory disposition. The screenshot is not from this round. Until these are completed, construction-phase qualification is not promoted to a production-readiness claim.
