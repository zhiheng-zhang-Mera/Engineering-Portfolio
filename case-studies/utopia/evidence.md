# Utopia 证据登记

## 固定来源

- 源仓库：[`zhiheng-zhang-Mera/utopia`](https://github.com/zhiheng-zhang-Mera/utopia)
- 审阅 SHA：[`2ce57e0134565b4080a427ff33008bc38a1af8f0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)
- package：`0.2.0`；Node.js `>=24`；脚本 `test = node --test tests/*.test.mjs`。
- 主要核对文件：`services/dev-gateway/{main,server,store}.mjs`、`agents/reference-node/{agent,runner}.mjs`、`contracts/`、`apps/`、`services/capability-bridge/`、`services/personal-compute-fabric/`。

## 本次复验清单

| 项目 | 环境/记录 | 结果与边界 |
|---|---|---|
| 依赖安装 | Windows；Node `v24.14.0`；npm `11.9.0`；按锁文件 `npm ci` | 安装 38 个包；npm audit 报 1 项高危 ws；安装仅发生在忽略的本地源码副本 |
| 原有全量测试 | `npm test`，源仓库原命令 | 2,057 项：2,042 通过、3 失败、12 skipped；退出码 1。失败为 2 个能力桥接输入拒绝、1 个库存测试缺 `yaml`；未修改项目测试 |
| Gateway 烟测 | `CITY_DATA` 使用独立临时目录；`CITY_PORT=14310`；关闭附属服务 | `/api/v0/health` HTTP 200，body `status=degraded`。只验证 API 响应，不表示各组件健康 |
| 浏览器截图 | Playwright `1.55.1` 已安装 | 启动失败：Chromium executable 不存在；无截图可发布 |
| 服务清理 | 发送中断并检查本地实例 | Gateway 已停止；临时数据库/本次测试日志已清除 |

## 仓库历史证据

- [V0.2 final acceptance report](https://github.com/zhiheng-zhang-Mera/utopia/blob/2ce57e0134565b4080a427ff33008bc38a1af8f0/evidence/en/ACCEPTANCE_V0_2_FINAL.md)：报告称单台 Windows 主机与单台实体 Android 设备上的有限工程验收；研究主张为 PILOT。报告数据绑定集成提交 `937e1dc`，制品包源码 SHA 为 `25f1ec0`。
- [GitHub Actions V0.2 checks](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311973) 与 [City linkage check](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311977)：原有记录在 `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00` 成功；与本次审阅 HEAD 不同。
- `npm audit --omit=dev` 对锁定依赖 `ws@8.18.3` 报高危公告，范围 `8.0.0–8.22.2`；npm 建议的 `8.23.1` 超出当前锁定声明。该检查是依赖公告匹配，不是利用验证或完整安全审计。

## 尚无的证据

本次没有 Web/Android 真机端到端运行、UI 截图、性能基准、生产环境测试或完整个人作者归属分析。上述内容不得推断自测试数量或既有验收报告。
