# Codex Boss 安全边界与限制
# Codex Boss security boundaries and limitations

审阅对象为 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。这里只总结可见边界，不发布密钥、真实用户会话或内部运行日志。
Reviewed revision: [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080). This page summarizes visible boundaries only; it does not publish keys, real user sessions, or internal runtime logs.

## 信任分区
## Trust zones

1. **主进程：高权限本地协调层。** 拥有 IPC handler、文件系统、子进程、session 管理和持久化服务。
1. **Main process: privileged local coordination layer.** Owns IPC handlers, filesystem, child processes, session management, and persistence services.
2. **本地 renderer：受限 UI。** 由 sandbox renderer 与 preload bridge 构成，不直接获得 Node Integration。
2. **Local renderer: restricted UI.** Composed of a sandboxed renderer and preload bridge, without direct Node Integration.
3. **外部 provider 页面/API：不可信输入。** 网页内容、API 输出和模型产物可能含错误事实或恶意指令，不能直接视为工具授权。
3. **External provider pages/APIs: untrusted input.** Web content, API output, and model artifacts may contain false claims or malicious instructions and do not grant tool authorization.
4. **工作区与本机资源：用户数据和代码所在目标。** 路径来自 workspace/input 解析，执行影响必须按相应工具边界授权。
4. **Workspaces and local resources: targets containing user data and code.** Paths come from workspace/input resolution, and execution effects must be authorized at the relevant tool boundary.

## 已观察到的保护
## Observed safeguards

- 主窗口启用 `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`，preload 只暴露固定的 `window.boss` 方法集合。
- The main window sets `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`; preload exposes only a fixed set of `window.boss` methods.
- IPC handler 按 dispatch、task state、conversation、provider、settings、workspace 等模块拆分。拆分方便审查，但 handler 仍需校验参数和请求上下文。
- IPC handlers are divided into dispatch, task-state, conversation, provider, settings, workspace, and other modules. This helps review, but handlers must still validate parameters and request context.
- Provider `WebContentsView` 使用独立持久 partition 与隔离 webPreferences；handler 拦截新窗口动作并拒绝任意新窗口。网页 session 不与 renderer cookie jar 共用。
- Provider `WebContentsView` uses a separate persistent partition and isolated webPreferences; handlers intercept and reject arbitrary new windows. Web sessions do not share the renderer cookie jar.
- API settings 的敏感配置通过 Electron `safeStorage` 加/解密；公开 snapshot 不包含明文 API key。
- Sensitive API settings are encrypted/decrypted through Electron `safeStorage`; public snapshots do not contain plaintext API keys.
- Codex CLI adapter 以 `spawn` 参数数组而不是 shell 拼接执行，并使用 `--ephemeral`、`--sandbox read-only` 限制 CLI 工作目录；本机工作区编辑另走专门工程执行路径，不适用 CLI adapter 限制。
- The Codex CLI adapter uses `spawn` argument arrays rather than shell-string construction and uses `--ephemeral` / `--sandbox read-only` to constrain the CLI workspace. Local workspace editing uses a separate engineering execution path and does not inherit these CLI-adapter limits.
- 成功 artifact 仍作为外部不可信内容进入 review/evidence 流程；未决争议会等待人工审查，不按多数票自动认定事实。
- Successful artifacts still enter review/evidence flows as untrusted external content; unresolved disputes wait for human review rather than being decided by majority vote.

## 重要未完成边界
## Important incomplete boundaries

### ExecutionGate 尚未全局强制 capability enforcement
### ExecutionGate does not yet enforce capability checks globally

`ExecutionGate` 在批准后、调用 executor 前执行 capability authorizer；authorizer 拒绝或抛错都会阻止本次执行。边界清单将 gate 与 execution-kind 映射列为 `mapped`，但清单说明 authorizer 是通过 `ExecutionGateOptions.authorizer` 可选接入的。固定提交的 `main.ts` 在 `MainCommander` 构造时使用 `new ExecutionGate()`，没有传入 authorizer，故默认主流程的 gate 不执行该 capability 判断。清单中其他边界还包含 legacy 与 out-of-scope 路由；不能把 `mapped` 标签理解为所有高影响副作用已统一受保护。源码证据：[清单](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44)、[主流程构造点](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003)、[ExecutionGate 选项与检查](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L77)。因此**不能声称默认主流程中的 capability authorizer 已保护全部操作**；shell、filesystem、git、network 入口覆盖范围仍未被完整验证。
`ExecutionGate` runs a capability authorizer after approval and before calling the executor; a denial or exception blocks that execution. The boundary inventory lists the gate and execution-kind mapping as `mapped`, but says the authorizer is optionally wired through `ExecutionGateOptions.authorizer`. In the pinned revision, `main.ts` constructs `MainCommander` with `new ExecutionGate()` and supplies no authorizer, so the gate in the default main flow does not perform that capability check. Other inventory entries use legacy and out-of-scope routes; the `mapped` label does not mean all high-impact side effects are uniformly protected. Source evidence: [inventory](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/capability/integration/boundary-inventory.ts#L44), [main-flow construction](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/main.ts#L1003), and [ExecutionGate option/check](https://github.com/zhiheng-zhang-Mera/Codex-Boss/blob/8df428eaa437a409368401e95194e40266b83080/electron/commander/execution-gate.ts#L77). Therefore **the capability authorizer cannot be claimed to protect every operation in the default main flow**; coverage of shell, filesystem, git, and network entry points remains unverified.

### IPC 类型安全不等于调用者认证
### IPC type safety is not caller authentication

`BossBridge` 静态类型约束正常 renderer 调用形状，但类型在运行时消失。主进程必须再次校验用户可控字符串、路径、数组、枚举、附件大小与副作用。本次未确认每个 handler 都检查 `event.sender` / origin，因此不将 sender 校验写为已证实能力。
Static types in `BossBridge` constrain normal renderer call shapes, but types disappear at runtime. The main process must revalidate user-controlled strings, paths, arrays, enums, attachment sizes, and side effects. This review did not confirm that every handler checks `event.sender` / origin, so sender validation is not claimed as established.

### 持久会话与本地数据
### Persistent sessions and local data

网页 provider 使用持久 session；历史文件/附件/生成文件、state snapshot 和任务 checkpoint 可能含用户内容。`safeStorage` 保护 API settings 密钥，不表示全部 state/history 均自动加密。拥有本机账户权限的软件仍可能读取这些文件；备份、workspace ACL、日志留存和安全删除需另行配置/验证。
Web providers use persistent sessions; history files, attachments, generated files, state snapshots, and task checkpoints may contain user content. `safeStorage` protects API-settings secrets, not all state/history automatically. Software with access to the local account may still read these files; backups, workspace ACLs, log retention, and secure deletion require separate configuration and verification.

### Provider 与软件供应链
### Providers and software supply chain

网页 DOM selector 会随 provider 更新变化；登录、验证码或下载路径也可能改变。版本兼容声明有助于快速失败，但不等同恶意代码沙箱。依赖安装审计、签名发布包、更新通道和跨平台安全评估未由本次 smoke 覆盖。
Web DOM selectors can change with provider updates, as can login, CAPTCHA, and download flows. Version-compatibility declarations help fail fast but are not a sandbox for malicious code. Dependency-install audits, signed release packages, update channels, and cross-platform security assessments were not covered by this smoke run.

## 不支持的结论
## Claims not supported

- 不宣称 provider 生成内容可信或已事实核验。
- Do not claim that provider-generated content is trustworthy or fact-checked.
- 不宣称每条本机代码/文件/网络动作均经统一授权 gate。
- Do not claim that every local code/file/network action passes through a unified authorization gate.
- 不宣称所有持久数据均加密、远端网页操作可原子回滚或具备端到端防篡改。
- Do not claim that all persistent data is encrypted, remote web actions can be rolled back atomically, or end-to-end tamper protection exists.
- 不宣称真实第三方登录、API key 生命周期、安装包签名或跨平台加固已由本轮验证。
- Do not claim that real third-party login, API-key lifecycle, package signing, or cross-platform hardening was verified in this review.
