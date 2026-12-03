# 安全与已知限制
# Security and known limitations

## 能够从源码验证的保护
## Safeguards verifiable from source

- Gateway 默认 host 为回环地址；控制端需要 City token，加入端使用有界 session 交换。health probe 公开且只读。
- Gateway defaults to loopback; control clients require a City token, while joining clients use bounded session exchange. The health probe is public and read-only.
- 显式校验协议/API/schema 版本；事件传输使用认证 WebSocket 子协议，不把 bearer token 放进普通 URL 查询（见 `docs/zh-CN/CONTROL_PROTOCOL_V0.md`）。
- Protocol/API/schema versions are checked explicitly; event transport uses an authenticated WebSocket subprotocol and does not put bearer tokens in ordinary URL queries (see `docs/zh-CN/CONTROL_PROTOCOL_V0.md`).
- City canonical store 不可用时拒绝以空库启动；节点轮询失败时延迟重试。
- City refuses to start with an empty database when its canonical store is unavailable; node polling failures retry after a delay.
- 远程程序执行须 owner 启用并配置程序/目录范围；参考节点不启用 shell，argv、超时和输出均受限。
- Remote program execution requires owner opt-in and program/directory scope; reference nodes do not enable shell, and argv, timeout, and output are bounded.

## 安全注意事项
## Security notes

1. npm `11.9.0 audit --omit=dev` 在固定 lockfile 发现 **1 项高危：`ws@8.18.3`**，影响 `8.0.0–8.22.2`。npm 建议升级至锁文件声明之外的 `8.23.1`。作品集未改源依赖或解除告警；部署前应由维护者评估并验证更新。
1. `npm 11.9.0 audit --omit=dev` found **one high-severity advisory for `ws@8.18.3`** in the pinned lockfile, affecting `8.0.0–8.22.2`. npm recommends `8.23.1`, outside the lockfile declaration. This portfolio did not modify source dependencies or suppress the alert; maintainers should assess and verify an update before deployment.
2. 远程操作可在执行主机运行程序，属于高权限能力；开关、allowlist、工作目录和 owner 身份必须安全管理。输出上限不等于程序隔离，代码路径也不能替代 OS sandbox。
2. Remote operation can run programs on the execution host and is highly privileged. The switch, allowlist, working directory, and owner identity must be secured. Output limits do not isolate the program, and code paths do not replace an OS sandbox.
3. 默认回环绑定与本机 token/config 表明产品预期本地部署。暴露到不可信网络需审查 TLS、网络边界、令牌、备份与更新策略；本次未验证公网部署。
3. Default loopback binding and local tokens/config imply local deployment. Exposure to untrusted networks requires review of TLS, network boundaries, tokens, backups, and update policy; public deployment was not tested.
4. 使用 `yaml` 的 inventory 测试在固定 checkout 中无法加载；需进一步核查依赖/脚本闭包。
4. The inventory test requiring `yaml` could not load in the pinned checkout; dependency/script closure needs further review.
5. 本机 health 返回 `degraded`，且没有 UI 走查或 Playwright 截图；不能声称本次完整验收。
5. Local health returned `degraded`, and no UI walkthrough or Playwright screenshot was completed; this review cannot claim full acceptance.

## 信息披露
## Disclosure

本作品集仅描述公开仓库组件与边界，不复制永久 token、设备二维码、原始设备标识、用户数据或来源材料私有路径。架构图不包含部署密钥、端点或主机名。
This portfolio describes only components and boundaries of a public repository. It does not reproduce permanent tokens, device QR codes, raw device identifiers, user data, or private paths from source materials. Architecture diagrams omit deployment keys, endpoints, and hostnames.
