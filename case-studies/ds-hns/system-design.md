# 系统设计
# System Design

## 范围与边界
## Scope and boundaries

本案例固定于 DS-Hns `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`（应用 `1.0.0-alien-rebuild`）。公开材料描述四类边界：Electron 桌面壳、官方 DeepSeek Harness 网页 UI、独立 Node Runtime Host、可选 Mega/内建插件。功能结构按已记录架构概述呈现；本轮无法访问完整本地源码 checkout，因此不会补写未被证据登记和项目资料确立的类/函数级细节。
This case is pinned to DS-Hns `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f` (application `1.0.0-alien-rebuild`). Public materials describe four boundaries: Electron desktop shell, official DeepSeek Harness web UI, detached Node Runtime Host, and optional Mega/built-in plugins. The functional structure follows the documented architecture; the complete local source checkout was unavailable this round, so unsupported class/function-level detail is not added.

## 组件职责
## Component responsibilities

| 组件 | 已记录职责 | 证据边界 |
|---|---|---|
| Electron Desktop | 提供桌面应用入口并连接 runtime client；加载官方 Harness 页面。 | 本机启动被观察；本轮没有独立截图或 clean-room 验收。 |
| Official Harness UI | 保留上游网页体验；不注入自定义 preload、DOM 或导航 bridge。 | 这是项目架构说明；未做安全隔离测试。 |
| Runtime Host | 独立纯 Node 进程，管理 Harness、workers、工程/插件 host、Computer Use 核心及健康/恢复状态。 | 观察到进程启动；没有证明所有子系统在同轮可用。 |
| Health Scheduler | 观察系统与队列压力并请求重启。 | 未留存阈值与去抖策略。 |
| Restart Supervisor | 唯一重启执行者，验证请求并协调安全边界、readiness 与 checkpoint continuity。 | 设计/功能描述有记载；完整故障恢复矩阵未验证。 |
| Mega / 可选扩展 | 官方页面加载后挂载扩展功能。 | 可通过 `DSH_DISABLE_MEGA=1` 禁用 Mega 启动；安全沙箱强度未建立。 |

| Component | Recorded responsibility | Evidence boundary |
|---|---|---|
| Electron Desktop | Provides the desktop entry and connects through the runtime client; loads the official Harness page. | Local startup was observed; no independent screenshot or clean-room acceptance this round. |
| Official Harness UI | Preserves the upstream web experience; receives no custom preload, DOM, or navigation bridge. | This is the project architecture description; no security-isolation test was performed. |
| Runtime Host | Detached plain Node process managing Harness, workers, engineering/plugin hosts, Computer Use core, and health/recovery state. | Process startup was observed; availability of every subsystem in one run was not established. |
| Health Scheduler | Observes system and queue pressure and requests restarts. | Thresholds and debounce policy were not retained. |
| Restart Supervisor | Sole restart executor; validates requests and coordinates safe boundaries, readiness, and checkpoint continuity. | The design/behavior is documented; the full fault-recovery matrix is unverified. |
| Mega / optional extensions | Mounts extension features after the official page loads. | Mega can be disabled with `DSH_DISABLE_MEGA=1`; sandbox strength is unestablished. |

## 生命周期与恢复流程
## Lifecycle and recovery flow

```mermaid
sequenceDiagram
  participant User as 用户 / User
  participant Desktop as Electron Desktop
  participant Harness as 官方 Harness UI / Official Harness UI
  participant Client as Instance-scoped runtime client
  participant Runtime as 独立 Node Runtime Host / Detached Node Runtime Host
  participant Health as Health Scheduler
  participant Supervisor as Restart Supervisor
  User->>Desktop: 启动桌面应用 / Launch desktop app
  Desktop->>Runtime: 建立实例专属 Runtime 通信 / Connect through instance-scoped runtime client
  Desktop->>Harness: 加载官方 UI / Load official UI
  opt 启用可选扩展 / Optional extensions enabled
    Desktop->>Harness: 官方页面加载后挂载扩展 / Mount extensions after page load
  end
  Health->>Runtime: 观察系统/队列健康 / Observe system/queue health
  Health->>Supervisor: 提交重启请求 / Submit restart request
  Supervisor->>Supervisor: 验证请求并等待安全边界 / Validate request and coordinate safe boundary
  Supervisor->>Runtime: 协调重启 / Coordinate restart
  Supervisor->>Runtime: 检测 readiness 与 checkpoint continuity / Check readiness and checkpoint continuity
```

图示反映已记录组件职责，不是完整协议跟踪。重连、请求去重、Supervisor 崩溃、超时策略、checkpoint 内容/验证及恢复后任务语义需额外源码与故障注入验证。
The diagram reflects recorded component responsibilities, not a full protocol trace. Reconnection, request deduplication, Supervisor failure, timeout policy, checkpoint contents/validation, and post-recovery task semantics need additional source and fault-injection verification.

## 设计目标与代价
## Design goals and costs

- **隔离生命周期：** Runtime 不依附桌面窗口进程，利于后台管理；增加进程发现与客户端/Host 同步复杂度。
- **Separate lifecycles:** Runtime is not tied to the desktop window process, supporting background management; this adds process discovery and client/Host synchronization complexity.
- **官方 UI 边界：** 避免自定义 preload/DOM 注入，减少对上游页面的侵入；页面后挂载扩展仍需额外验证权限与失败隔离。
- **Official UI boundary:** Avoiding custom preload/DOM injection reduces intrusion into the upstream page; post-load extensions still need permission and failure-isolation verification.
- **集中重启执行权：** Scheduler 请求、Supervisor 执行，避免多个观察者直接并发重启；请求竞争与安全边界需用故障注入确认。
- **Centralized restart authority:** Scheduler requests while Supervisor executes, avoiding direct concurrent restarts from multiple observers; request races and safe boundaries need fault-injection confirmation.
- **Checkpoint continuity：** 目标是在 Runtime 生命周期变化时延续任务上下文；现有资料未提供足够细节判定持久性/恰好一次保证。
- **Checkpoint continuity:** The goal is to preserve task context across Runtime lifecycle changes; available materials lack detail to establish durability or exactly-once guarantees.

## 当前未建立的系统属性
## System properties not established

目前没有可引用的协议规范、扩展威胁模型、恢复一致性证明、吞吐/延迟容量数据、长时间稳定性结果或 clean-room GUI 验收。相关能力应保持为设计目标或未验证项。
No protocol specification, extension threat model, recovery-consistency proof, throughput/latency capacity data, long-duration stability results, or clean-room GUI acceptance is available for citation. These capabilities remain design goals or unverified items.
