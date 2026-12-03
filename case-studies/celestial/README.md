# Celestial Throne
Celestial Throne

**领域：** Windows 桌面工作台、本机 Runtime、Celestial 子产品编排与移动控制台。
**Focus:** Windows desktop workbench, local Runtime, Celestial subproduct orchestration, and a mobile console.

**源码访问：** GitHub 将 [Celestial-Throne 仓库](https://github.com/zhiheng-zhang-Mera/Celestial-Throne)标记为私有（2026-12-03 核验）；外部招聘者需要仓库所有者授予权限。已发布 payload 的源码 SHA 为 `f297825536cb097379a1a74d2751e9dfc66dc21a`；当前代码 HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` 于 2026-12-03 完成两次全量测试复跑，详见[当前源码复跑记录](verification-rerun-2026-12-03.md)。复跑不是对旧 payload 的重建或重新实机验收。代码差异仅涉及设备历史页标题帮助浮标；第二轮证据提交为 [`77306834c6f2b7f0d20febf4b6e57d1753341289`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/77306834c6f2b7f0d20febf4b6e57d1753341289)。GitHub `main` 后续在 2026-11-29 有仅修改根 README 的提交 [`5f167c200778fd83dcf39cede80d98fa2079abb1`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/5f167c200778fd83dcf39cede80d98fa2079abb1)。本页只公开脱敏摘要，不公开源代码或原始私人运行日志。
**Source access:** GitHub marks the [Celestial-Throne repository](https://github.com/zhiheng-zhang-Mera/Celestial-Throne) private (checked 2026-12-03); external recruiters need access granted by the owner. The published payload is pinned to source SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`; current code HEAD `77306834c6f2b7f0d20febf4b6e57d1753341289` completed two full-suite reruns on 2026-12-03, documented in the [current-source rerun record](verification-rerun-2026-12-03.md). The reruns are not a rebuild or repeated physical-device acceptance of the old payload. The only code difference is the device-history heading help bubble. The round-two evidence commit is [`77306834c6f2b7f0d20febf4b6e57d1753341289`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/77306834c6f2b7f0d20febf4b6e57d1753341289). GitHub `main` later received a README-only commit on 2026-11-29, [`5f167c200778fd83dcf39cede80d98fa2079abb1`](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/commit/5f167c200778fd83dcf39cede80d98fa2079abb1). This page publishes only a redacted summary, not source code or raw private run logs.

## 问题与设计
## Problem and design

Throne 把本机 AI/工程工具与多个独立 Celestial 产品放进一个可观测的桌面入口，同时让持久任务状态归属于后台 Runtime。它不是动态插件宿主：Avalonia Desktop 通过 Presentation/Platform 客户端和具名管道请求唯一 Runtime；静态产品表只启动安装目录中各自独立的 OS 进程，并在有界观察窗口内报告缺失、失败、退出、窗口、健康或仍运行状态。CRI 的健康 URL 响应未绑定刚启动的 PID；返回 `RUNNING` 也不会终止进程或托管其后续生命周期。
Throne brings local AI/engineering tools and multiple independent Celestial products into one observable desktop entry point while keeping durable task state in a background Runtime. It is not a dynamic plugin host: the Avalonia Desktop uses Presentation/Platform clients and named pipes to reach the single Runtime; a static product table launches separate OS processes from their install directories and reports missing, failed, exited, window, health, or still-running states within a bounded observation window. CRI's health URL response is not bound to the newly launched PID; `RUNNING` also does not terminate the process or manage its later lifecycle.

Celestial 项目仓库将它定位为冻结项目 Utopia 的独立后继重构与迭代，面向连接多设备、服务、Agent 和外部应用的个人工作台；当前仍标记为开发候选，独立 GUI 验收和其它发布门槛没有闭合。此关系说明项目背景，不代表 Utopia 已整体迁入或产品达到正式发布状态。
The Celestial repository describes this as an independent successor refactor/iteration of frozen project Utopia, intended as a personal workbench connecting devices, services, agents, and external applications. It remains a development candidate, with independent GUI acceptance and other release gates incomplete. This explains project context; it does not claim that Utopia was fully migrated or that the product is release-ready.

2026-11 的本轮扩展还包括 79 条静态帮助浮标、只绑定 `127.0.0.1:5390` 的移动控制台，以及通过 Android WebView 访问该回环控制台的入口。移动控制台能读运行/安装状态、读取金融账本文件元数据，并启动已安装子产品；不会返回账户/交易内容，也不开放 LAN/公网管理。实机 Android 路径经 `adb reverse`，不代表无线局域网可达。
The November 2026 round also added 79 static help bubbles, a mobile console bound only to `127.0.0.1:5390`, and an Android WebView entry to that loopback console. The console reads runtime/install status, reads local finance-ledger file metadata, and launches installed subproducts; it does not return account/transaction contents or expose LAN/public management. Android was connected through `adb reverse`, which does not establish wireless-LAN reachability.

## 架构图
## Architecture diagram

```mermaid
flowchart LR
  U[用户 / User] --> D[Desktop<br/>Avalonia 窗口与托盘 / window and tray]
  D --> P[Presentation<br/>ViewModels 与客户端 / ViewModels and clients]
  P -->|具名管道 / Named Pipes| R[Runtime<br/>持久任务与设备执行权威 / durable task and device authority]
  P --> L[Platform 服务 / Platform services]
  L --> R
  R --> S[(工作区状态 / workspace state)]
  R --> A[(JSONL 审计 / JSONL audit)]
  R --> W[隔离 Worker / isolated worker]
  W --> X[已授权 Provider / configured provider]
  D --> H[HelpCatalog<br/>79 条静态帮助 / static help]
  D --> SP[静态子产品目录 / static product registry]
  SP -->|显式 argv，独立 OS 进程 / explicit argv, separate OS process| C[CRI · Butler · Finance · CFE · Drug Simulator]
  SP -->|有界观察 / bounded observation| LR[EXITED · FAILED · WINDOW · RUNNING · HEALTHY]
  SP -.->|仅 CRI：HTTP 2xx，不关联 PID / CRI only: HTTP 2xx, not PID-bound| H[(127.0.0.1:5381 health URL)]
  L --> M[MobileConsoleServer<br/>127.0.0.1:5390]
  M -->|GET 状态/目录；受保护 POST 启动 / GET status/catalog; guarded POST launch| SP
  M --> F[只读金融文件元数据 / read-only finance file metadata]
  A11Y[Android WebView] -->|本机 adb reverse 验证 / locally verified via adb reverse| M
```

节点和边界来自固定源码；这张图描述代码结构，不表示外部 Provider、LAN peer 或所有子产品在同一轮均被验证。
Nodes and boundaries come from the pinned source. The diagram describes code structure; it does not imply that external providers, LAN peers, or all subproducts were verified in the same run.

## 系统运行流程
## System runtime flow

下图呈现持久任务调用与 Android 移动控制台启动子产品两条路径。可下载的 Mermaid 源文件：[system-flow.mmd](system-flow.mmd)。
The diagram below shows the durable-task path and the Android mobile-console subproject-launch path. Mermaid source: [system-flow.mmd](system-flow.mmd).

```mermaid
sequenceDiagram
  participant U as 用户 / User
  participant D as Desktop 桌面端 / Desktop
  participant R as Runtime 运行时 / Runtime
  participant S as 状态与审计 / State and audit
  participant W as 隔离 Worker / Isolated worker
  participant A as Android WebView
  participant M as Mobile Console 127.0.0.1:5390
  participant P as 静态子项目目录 / Static product registry
  participant C as 独立 Celestial 产品 / Separate Celestial product
  participant H as CRI 健康 URL 127.0.0.1:5381 / CRI health URL
  U->>D: 创建本地任务 / Create local task
  D->>R: 命名管道请求，校验协议/设备/工作区/SHA/哈希 / Named-pipe request with protocol/device/workspace/SHA/hash checks
  R->>S: 校验并持久化任务 / Validate and persist task
  R->>R: 串行调度并创建 Attempt / Schedule serially and create attempt
  R->>W: 启动独立执行进程 / Start isolated execution process
  W-->>R: 回复、失败或退出状态 / Reply, failure, or exit state
  R->>S: 保存结果与 JSONL 审计 / Persist result and JSONL audit
  R-->>D: 返回权威 Runtime 状态 / Return authoritative Runtime state
  D-->>U: 显示状态 / Display status
  A->>M: 本机 adb reverse 请求 / Local adb reverse request
  M->>M: 校验 loopback 地址、Host 与端口 / Validate loopback address, Host, and port
  A->>M: GET status/catalog / GET status/catalog
  M-->>A: ONLINE 与安装状态 / ONLINE and install status
  A->>M: POST launch + X-Celestial-Console: 1 / POST launch + X-Celestial-Console: 1
  M->>P: 校验产品 ID 与安装路径 / Validate product ID and install path
  P->>C: 显式 argv 启动独立 OS 进程 / Launch separate OS process with explicit argv
  loop 最多观察 6 秒（Mobile Console）/ 默认 8 秒 / Observe up to 6s (Mobile Console) / default 8s
    P->>C: 轮询进程退出与窗口句柄 / Poll process exit and window handle
  end
  alt 进程退出
    C-->>P: PID 与真实退出码 / PID and actual exit code
  else 检测到窗口
    C-->>P: PID 与窗口状态 / PID and window status
  else 观察窗口结束
    P->>H: 仅 CRI：GET 固定健康 URL / CRI only: GET fixed health URL
    H-->>P: HTTP 2xx，不携带已启动 PID 身份 / HTTP 2xx, no launched-PID identity
    P->>P: 2xx => HEALTHY，否则 RUNNING / 2xx => HEALTHY, otherwise RUNNING
    Note over P,C: 健康响应未绑定 PID；RUNNING 不会终止子进程 / Health is not PID-bound; RUNNING does not terminate the child
  end
  P-->>M: 结构化启动结果 / Structured launch result
  M-->>A: 显示成功或真实失败原因 / Display success or actual failure reason
  Note over A,M: 非回环请求拒绝；Android 经 USB adb reverse 实测，未测试 LAN / Non-loopback requests are rejected; Android was tested over USB adb reverse, not LAN
```

## 核心工程选择
## Key engineering choices

- **Runtime 为状态权威：** Desktop 隐藏或重启不应让持久任务状态依附窗口进程；代价是 Runtime 成为本机关键服务。
  **Runtime owns state:** durable task state should not depend on the Desktop window process; the trade-off is that Runtime becomes a critical local service.
- **固定产品目录、进程隔离：** 子产品经显式定义、路径检查和参数启动；不扫描或加载任意插件代码，换来需手动登记产品。
  **Fixed product registry and process isolation:** subproducts use explicit definitions, path checks, and arguments; arbitrary plugin code is neither scanned nor loaded, at the cost of manual registration.
- **子项目结果是有界观测：** 退出/窗口优先；CRI 在观察窗口后对固定 URL 做 HTTP 探测。HTTP 状态不关联本次 PID，且 `RUNNING` 观察结束后进程仍存活，不等价于就绪确认或生命周期管理。
  **Subproject results are bounded observations:** exit/window checks take priority; CRI gets an HTTP probe to a fixed URL after the observation window. HTTP status is not correlated with this invocation's PID, and a timed-out `RUNNING` process remains alive; this is not readiness confirmation or lifecycle management.
- **移动入口回环优先：** HTTP server 只绑定 IPv4 loopback；Android 通过 `adb reverse` 访问。这样缩小网络面，但不提供远程或 LAN 控制。
  **Loopback-first mobile entry:** the HTTP server binds only IPv4 loopback; Android accesses it through `adb reverse`. This narrows the network surface but provides no remote or LAN control.
- **帮助文本静态化：** 每个关键输入/输出附近给出本机数据去向和授权说明，不调用模型或网络；文本需随功能改动维护。
  **Static help content:** key inputs/outputs have nearby explanations of local data flow and authorization, with no model/network call; the text must be maintained as features change.

## 可核验证据（固定 payload）
## Verifiable evidence (pinned payload)

- 环境：Windows x64、.NET SDK `10.0.401`、目标 `net10.0`；payload SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`，自包含产物 657 个文件。
  Environment: Windows x64, .NET SDK `10.0.401`, target `net10.0`; payload SHA `f297825536cb097379a1a74d2751e9dfc66dc21a`, with 657 files in the self-contained artifact.
- Debug 构建日志：0 警告、0 错误。发布 payload `f297…` 的历史全量记录为 544 项中 535 通过、2 失败、7 跳过；2026-12-03 当前代码 HEAD `773…` 在设置 Node 测试运行变量后连续两次全量复跑均为 537 通过、7 跳过、0 失败（每次约 3 分 25 秒）。旧记录两项时序/清理失败没有代码修复，不能宣称竞态已根除。详见[复跑记录](verification-rerun-2026-12-03.md)。
  Debug build log: 0 warnings and 0 errors. The historical full-suite record for payload `f297…` had 535 passed, 2 failed, and 7 skipped of 544. On 2026-12-03, two full-suite reruns on current code HEAD `773…`, with the required Node test-host variable set, each had 537 passed, 7 skipped, and 0 failed (about 3m25s each). No code fix addressed the two timing/cleanup failures in the old record, so the race is not claimed to be eliminated. See the [rerun record](verification-rerun-2026-12-03.md).
- 新增功能定向测试的随附原始日志显示 **18/18 通过**。证据包 README 另报 24/24；日志未包含命令/筛选条件，因此无法确认两项数字是否覆盖同一范围。本作品集引用原始日志的 18/18，并将范围/计数差异列为证据缺口。
- The attached raw log for focused new-feature tests shows **18/18 passed**. The evidence README separately reports 24/24; the log does not include its command/filter, so it is unclear whether the two counts cover the same scope. This portfolio uses 18/18 from the raw output and records the scope/count discrepancy as an evidence gap.
- 真实本机运行：桌面和移动 Console 返回 `ONLINE`；五个已安装子产品均真实启动（CRI HTTP 200，其余通过窗口/运行进程观察）；临时根安装、快捷方式回读和卸载均成功。
  Actual local run: Desktop and mobile Console reported `ONLINE`; all five installed subproducts launched (CRI returned HTTP 200; the others were observed through windows/running processes); temporary-root installation, shortcut read-back, and uninstall succeeded.
- Android：API 31 实机通过 USB `adb reverse` 打开 Console；APK `0.1.0-local`，`minSdk 26` / `targetSdk 36`。仅证明该实机回环入口，不证明 LAN、签名发布或其他 Android 版本。
  Android: a physical API 31 device opened the Console through USB `adb reverse`; APK `0.1.0-local`, `minSdk 26` / `targetSdk 36`. This verifies only the device's loopback entry, not LAN, signed release, or other Android versions.
- 79 条静态帮助条目；功能定向 UI/Platform 测试原始日志 18/18。安装器 CheckOnly、安装和卸载均返回成功；产物声明 self-contained。
  79 static help entries; raw focused UI/Platform test log 18/18. Installer CheckOnly, install, and uninstall returned success; the artifact is marked self-contained.

### 脱敏运行截图
### Redacted runtime screenshot

实例 UUID 已遮蔽；截图保留移动控制台状态、五个子项目和固定源码短 SHA。画面来自 390×844 视口实测，不是设计稿。
The instance UUID has been redacted; the mobile-console status, five subprojects, and short pinned source SHA remain visible. This is a captured 390×844 viewport, not a mockup.

![Celestial Throne 移动控制台脱敏截图](screenshot-mobile-console.png)

## 个人贡献与边界
## Individual contribution and boundaries

固定历史中 Git 作者字段记录 169 次提交：166 次署名为公开仓库所有者账号（98.2%），另有 2 次 `lead` 本地标签、1 次 `Celestial Agent` 本地标签。该数字是提交记录计数，不是代码量、工时、设计影响或个人产出占比；签名和其他标签的身份映射也未逐项验证。尤其 `Celestial Agent` 标签的一次提交只改安装器文档，与当前“AI 仅编码、枚举可行选择和自动化测试”的协作范围说法不完全一致，历史身份/审批记录不足，故单独披露为待核实项。
The pinned history records 169 commits by Git author field: 166 under the public repository owner's account (98.2%), two under a local `lead` label, and one under a local `Celestial Agent` label. This is a commit-record count, not code share, hours, design influence, or individual output. Signatures and identity mappings for the other labels have not been verified item by item. In particular, the one commit under `Celestial Agent` changes installer documentation and does not fully align with the stated collaboration scope of AI limited to coding, feasible-option enumeration, and automated testing; historical identity/approval records are insufficient, so this is disclosed as unresolved.

项目负责人陈述的职责边界是：人负责产品方向、架构/UI 取舍、需求优先级、最终选择与验收；AI agent 仅编码、枚举可行方案、编写/运行自动化测试。本作品集的源码复核、验证归纳和文档写作属于当前作品集维护，不计作原项目历史开发成果。详见[贡献记录](contribution.md)。
The project owner's stated responsibility split is: humans own product direction, architecture/UI trade-offs, priorities, final choices, and acceptance; AI agents only code, enumerate feasible options, and write/run automated tests. This portfolio's source review, evidence synthesis, and documentation are current portfolio maintenance, not historical project implementation. See the [contribution record](contribution.md).

## 限制与尚未验证
## Limits and unverified work

发布 payload 的历史全量测试记录有 2 项失败、7 项跳过；当前源码两次复跑为 0 失败、7 项跳过。旧时序/清理失败尚无代码修复，平台与硬件跳过项仍未验证。构建为 Debug 日志，并未证明 Release 构建。未运行外部/付费模型、正式双机 TLS、Android LAN 发现、macOS/Linux、性能/渗透、GUI 录像验收，或新主机在线下载安装。项目 README 将产品标为开发候选；没有正式发布签名或生产运行证据。
The published payload has a historical full-suite record with two failures and seven skips; two current-source reruns had zero failures and seven skips. The old timing/cleanup failures have no code fix, and platform/hardware skips remain unverified. The captured build is Debug and does not prove a Release build. External/paid models, formal two-host TLS, Android LAN discovery, macOS/Linux, performance/penetration testing, GUI video acceptance, and online installation on a clean host were not run. The project README labels the product a development candidate; no signed release or production-operation evidence is provided.

详见[系统设计](system-design.md)、[关键决策](design-decisions.md)、[验证记录](testing-and-reliability.md)、[安全与限制](security-and-limitations.md)、[证据登记](evidence.md)和[源码级技术问答](technical-qa.md)。
See [system design](system-design.md), [key decisions](design-decisions.md), [verification record](testing-and-reliability.md), [security and limitations](security-and-limitations.md), [evidence register](evidence.md), and [source-level technical Q&A](technical-qa.md).
