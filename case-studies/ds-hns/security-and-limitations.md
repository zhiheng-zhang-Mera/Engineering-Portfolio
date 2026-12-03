# 安全与限制
# Security and Limitations

## 信任边界
## Trust boundaries

- **桌面 UI 与 Runtime：** 项目以独立 Node Runtime Host 和 instance-scoped client 分开进程。此设计形成边界，但现有记录未披露传输协议、认证、消息签名/权限校验或重放防护细节；不把“分进程”当成已证明的安全边界。
- **Desktop UI and Runtime:** The project separates processes using a detached Node Runtime Host and instance-scoped client. This creates a boundary, but available records do not specify transport, authentication, message signing/authorization, or replay defense; process separation alone is not treated as a proven security boundary.
- **官方网页与扩展：** 官方 Harness renderer 不接收自定义 preload 或 DOM 注入，扩展在页面加载后挂载。尚无扩展沙箱、权限清单、CSP 或上游导航防护证据。
- **Official page and extensions:** The official Harness renderer receives no custom preload or DOM injection, and extensions mount after page load. Evidence for extension sandboxing, permission manifests, CSP, or upstream navigation protection is absent.
- **Runtime 管理能力：** Runtime 管理 workers、工程/插件 host 与 Computer Use 核心。具体文件/网络/进程权限、凭据保存和命令授权模型没有在当前证据页列明，须源码核对后再说明。
- **Runtime management capabilities:** Runtime manages workers, engineering/plugin hosts, and the Computer Use core. Exact file/network/process permissions, credential storage, and command authorization are not specified in the current evidence register and require source review.

## 依赖与运行限制
## Dependency and runtime limitations

固定依赖审计快照报告 14 项 advisory，其中 3 项 Critical。没有保存逐条公告 ID、可达路径和 exploitability 判断，因此这只能作为待分诊安全发现；severity 数量不等同可利用漏洞数量。应以固定 lockfile 重做可达性与升级兼容评估。
The pinned dependency-audit snapshot reports 14 advisories, including 3 Critical. Individual advisory IDs, reachable paths, and exploitability assessments were not retained, so this is a triage finding; severity count is not the number of exploitable vulnerabilities. Reassess reachability and upgrade compatibility against the pinned lockfile.

Node 24 下有一项重复失败的 Runtime Client 契约测试。Node 22 CI 通过说明特定 workflow 上通过，不证明请求中断语义已跨版本闭合。旧资格截图也不能代表最终 UI 验收。项目当前证据不支持生产就绪、所有恢复路径安全或扩展相互隔离的结论。
One Runtime Client contract test repeatedly fails on Node 24. Node 22 CI passing establishes success on that workflow, not that interrupted-request semantics are closed across versions. The older qualification screenshot does not represent final UI acceptance. Current evidence does not support claims of production readiness, safety of all recovery paths, or isolation among extensions.

## 尚未验证
## Unverified

- Runtime IPC 认证与权限边界、消息重放/重连/幂等行为。
- Runtime IPC authentication/authorization boundary, replay/reconnect/idempotency behavior.
- Extension sandboxing、权限缩减、初始化失败隔离和上游 UI 兼容性。
- Extension sandboxing, least privilege, initialization-failure isolation, and compatibility with upstream UI updates.
- 重启竞争、活跃任务安全点、readiness timeout、checkpoint corruption 与恢复后任务一致性。
- Restart races, safe points during active tasks, readiness timeout, checkpoint corruption, and post-recovery task consistency.
- 依赖 advisory 的逐项利用路径与修复验证。
- Itemized exploit paths and fixes for dependency advisories.
- 干净机器上的安装、更新、卸载和完整 GUI 接受测试。
- Clean-machine installation, update, uninstall, and complete GUI acceptance.

## 使用限制
## Use limitations

本案例适合作为研究型桌面/runtime 架构的技术审阅材料。没有 clean-room 验收、恢复故障注入、依赖处置和 Node 版本差异根因前，不应将资格截图或架构描述用于宣称生产可靠性或安全认证。
This case is suitable for technical review of a research-oriented desktop/runtime architecture. Until clean-room acceptance, recovery fault injection, dependency disposition, and the Node-version discrepancy are addressed, the qualification screenshot and architecture description should not be used to claim production reliability or security certification.
