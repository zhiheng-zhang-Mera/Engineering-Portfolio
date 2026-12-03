# DS-Hns
# DS-Hns

**方向：** 研究工程与 agent runtime
**Focus:** Research engineering and agent runtime
**审阅版本：** [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f)。应用版本 `1.0.0-alien-rebuild`。
**Reviewed revision:** [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f). Application version `1.0.0-alien-rebuild`.

## 问题与架构
## Problem and architecture

DS-Hns 将官方 DeepSeek Harness 网页界面与源自 Alien 的 Electron 桌面壳及可选 Mega 扩展结合。独立的纯 Node Runtime Host 管理 Harness 进程、workers、工程与插件 host、Computer Use 核心，以及任务健康与恢复状态。Electron 客户端通过实例专属 runtime client 与其通信。官方网页界面不接收自定义 preload 或 DOM 注入。可选扩展在官方页面加载后挂载。
DS-Hns combines the official DeepSeek Harness web UI with an Alien-derived Electron shell and optional Mega extensions. A detached plain Node Runtime Host owns the Harness process, workers, engineering and plugin hosts, Computer Use core, and task health/recovery state. The Electron client communicates through an instance-specific runtime client. The official web UI receives no custom preload or DOM injection. Optional extensions mount after the official page loads.

内置 Health Scheduler 监视系统和队列压力，可提出重启请求。Restart Supervisor 是唯一的重启执行者，负责协调请求验证、安全边界、就绪状态与检查点连续性。见[架构图](architecture.mmd)和[证据登记](evidence.md)。
The built-in Health Scheduler observes system and queue pressure and may request a restart. Restart Supervisor is the sole restart executor and coordinates request validation, safe boundaries, readiness, and checkpoint continuity. See the [architecture diagram](architecture.mmd) and [evidence register](evidence.md).

## 截图
## Screenshot

![DS-Hns 资格验证截图 / DS-Hns qualification screenshot](screenshot-runtime.png)

上图是既有资格验证截图，不是证据登记中所述本机运行的截图。
The image above is an existing qualification capture, not a screenshot from the local run documented in the evidence register.

## 个人贡献
## Personal contribution

人工主导系统结构、UI 变更、功能选择与交互设计。Agent 辅助编码、自动化测试、可行决策枚举、自验收与匿名视角切换审查。最终决策由人工作出。没有量化分配依据时不声明百分比。
Humans led system structure, UI changes, feature selection, and interaction design. Agent-assisted work included coding, automated tests, feasible-decision enumeration, self-acceptance, and anonymous perspective-shift review. Final decisions remained human-selected. No percentage is asserted without a quantitative allocation basis.
