# Codex Boss 安全边界与限制

审查对象为 [`8df428eaa437a409368401e95194e40266b83080`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080)。这里只总结可见的边界，不发布密钥、真实用户会话或内部运行日志。

## 信任分区

1. **主进程：高权限本地协调层。** 拥有 IPC handler、文件系统、子进程、session 管理和持久化服务。
2. **本地 renderer：受限 UI。** 由 sandbox renderer + preload bridge 构成；不直接获得 Node Integration。
3. **外部 provider 页面/API：不可信外部输入。** 网页内容、API 输出和模型产物均可包含错误事实或恶意指令，不直接等于工具授权。
4. **工作区与本机资源：具有用户数据和代码的目标。** 路径来自 workspace/input 解析，执行影响必须按相应工具边界授权。

## 已观察到的保护

- 主窗口设置 `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true`，以 preload 暴露 `window.boss` 固定方法集合。
- IPC handler 按 dispatch、task state、conversation、provider、settings、workspace 等模块拆分。拆分便于审查，但每个 handler 仍需正确校验参数和请求上下文。
- Provider `WebContentsView` 使用独立持久 partition 与隔离 webPreferences；新窗口动作由 handler 拦截并拒绝创建任意新窗口。网页会话不与 renderer cookie jar 共用。
- API settings 的敏感配置通过 Electron `safeStorage` 封装加密/解密；公开 snapshot 不放明文 API key。
- Codex CLI adapter 使用 `spawn` 参数数组而非拼接 shell 命令，并以 `--ephemeral`、`--sandbox read-only` 限制其 CLI 工作目录；本机工作区编辑另有专门工程执行路径，不能套用 CLI adapter 的限制。
- 成功 artifact 仍作为外部不可信内容进入 review/evidence 流程；未决争议会停在用户审查，不按多数票自动认定事实。

## 重要未完成边界

### ExecutionGate 并非全局已强制的 capability enforcement

`ExecutionGate` 提供 proposal → validation → approval → authorization → execute 流程；传入 authorizer 时，拒绝或 authorizer 抛错均阻止执行。当前主进程构造处使用 `new ExecutionGate()`，没有传 authorizer；`MainCommander` 可提出 execution proposal，但审查没有确认所有实际 shell、filesystem、git、network 副作用都只从该 gate 进入。因此，**不能声称该 capability authorizer 已保护全部操作**。这是需要逐入口盘点并接线的真实安全差距。

### IPC 类型安全不等于调用者认证

`BossBridge` 的静态类型限制正常 renderer 代码的调用形状，但类型在运行时会消失。主进程必须对用户可控字符串、路径、数组、枚举、附件尺寸与副作用再次校验。本次源码审查未确认每个 handler 都检查 `event.sender` / origin，因此不将 sender 来源校验写成已证实能力。

### 持久会话与本地数据

网页 provider 使用持久 session，历史文件/附件/生成文件、state snapshot 与任务检查点可包含用户内容。safeStorage 保护 API settings 中的密钥，不代表全部 state/history 自动加密。拥有本机账户权限的其他软件仍可能读取这些文件；备份、工作区 ACL、日志留存与安全删除需要部署配置和额外验证。

### Provider 与软件供应链

网页 DOM selector 会随 provider 更新变化；第三方页面可能改登录、验证码或下载路径。插件与 provider adapter 的版本兼容声明能帮助 fail fast，但不等价于恶意代码沙箱。依赖安装审计、签名发布包、更新通道和跨平台安全评估并未由本次 smoke 覆盖。

## 不支持的结论

- 不宣称 provider 生成内容可信或经过事实核验。
- 不宣称每条本机代码/文件/网络动作均经过统一授权 gate。
- 不宣称全部持久数据加密、远端页面操作原子可回滚或存在端到端防篡改。
- 不宣称真实第三方登录、API key 生命周期、安装包签名或跨平台加固已由本轮验证。
