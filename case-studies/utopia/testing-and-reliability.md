# 测试与可靠性

## 本次固定源码复验

- 源码：`2ce57e0134565b4080a427ff33008bc38a1af8f0`，package 版本 `0.2.0`。
- 环境：Windows，Node.js `v24.14.0`，npm `11.9.0`；依 `package-lock.json` 执行 `npm ci`。
- 命令：仓库原有 `npm test`（`node --test tests/*.test.mjs`）。
- 结果：2,057 项：**2,042 通过、3 失败、12 跳过**，退出码 1。
- 失败项：`capability-adapters.test.mjs` 和 `city-roads.test.mjs` 的文档读取拒绝 `CORRUPT_INPUT`；`cex790-current-inventory.test.mjs` 因工具无法解析子目录 `city/package.json` 依赖 `yaml` 失败。第三项不是重新分类为通过；记录为固定版本的真实测试失败。测试日志仅留在本地 checkout 中，未公开内部路径/完整运行日志。
- 初次执行前 checkout 缺少 `ws`/`playwright`，因此曾出现模块缺失失败。之后 `npm ci` 完成，最终上述统计来自依赖安装后的完整测试。

## Gateway 烟测

用独立临时目录和端口 `14310` 启动固定源码 Gateway，关闭其自动管理附属服务。`GET http://127.0.0.1:14310/api/v0/health` 返回 **HTTP 200** 和 JSON，但 `status` 是 **`degraded`**，故只记为 API 能响应，不记为组件全健康。服务随后已停止，临时 City 数据已清理。

浏览器截图尝试未成功：Playwright 包已安装，但 Chromium executable 未安装。没有真实浏览器画面可供发布；不以架构图或设计 mockup 代替。

## 仓库内既有验收

固定源码随附 `evidence/en/ACCEPTANCE_V0_2_FINAL.md`：声明 V0.2 在一台 Windows 主机和一台实体 Android 设备的**有限工程验收**；列出 Android/节点任务一致性、Gateway 重启、配对和恢复等受限观察，并明确研究主张为 PILOT。报告引用集成源版本 `937e1dc`，而打包源码 SHA `25f1ec0`；不等于此处复测 HEAD，也不可推及通用硬件、任意网络或生产负载。报告还称清单含 158 个文件哈希；这不是本次独立重验这些设备材料的结论。

## CI 与跳过

源码仓库所连的 V0.2 CI 记录成功于 `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00`，不是此处固定复核提交。12 个 skipped 按测试框架报告原样记载；不推断其通过。见[证据登记](evidence.md)。
