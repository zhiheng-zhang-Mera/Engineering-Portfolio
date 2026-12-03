# Utopia 证据登记
# Utopia evidence register

## 固定来源
## Pinned source

- 源仓库：[zhiheng-zhang-Mera/utopia](https://github.com/zhiheng-zhang-Mera/utopia)
- Source repository: [zhiheng-zhang-Mera/utopia](https://github.com/zhiheng-zhang-Mera/utopia)
- 审阅 SHA：[`2ce57e0134565b4080a427ff33008bc38a1af8f0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)
- Reviewed SHA: [`2ce57e0134565b4080a427ff33008bc38a1af8f0`](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0)
- package `0.2.0`；Node.js `>=24`；脚本 `test = node --test tests/*.test.mjs`。
- Package `0.2.0`; Node.js `>=24`; test script `node --test tests/*.test.mjs`.
- 主要核对：`services/dev-gateway/{main,server,store}.mjs`、`agents/reference-node/{agent,runner}.mjs`、`contracts/`、`apps/`、`services/capability-bridge/` 和 `services/personal-compute-fabric/`。
- Main files reviewed: `services/dev-gateway/{main,server,store}.mjs`, `agents/reference-node/{agent,runner}.mjs`, `contracts/`, `apps/`, `services/capability-bridge/`, and `services/personal-compute-fabric/`.

## 本次复验清单
## Verification in this review

| 项目<br>Check | 环境/记录<br>Environment/record | 结果与边界<br>Result and boundary |
|---|---|---|
| 依赖安装 | Windows；Node `v24.14.0`；npm `11.9.0`；锁文件 `npm ci` | 安装 38 个包；npm audit 报 1 项高危 `ws`；仅在忽略的本地源码副本安装 |
| Dependency install | Windows; Node `v24.14.0`; npm `11.9.0`; lockfile `npm ci` | Installed 38 packages; npm audit reported one high-severity `ws` advisory; installed only in ignored local source copy |
| 原有全量测试 | `npm test`，仓库原命令 | 2,057 项：2,042 通过、3 失败、12 skipped；退出码 1。失败为两项 capability bridge 输入拒绝和一项 inventory 测试缺 `yaml`；未改项目测试 |
| Existing full test suite | Repository command `npm test` | 2,057 tests: 2,042 passed, 3 failed, 12 skipped; exit code 1. Failures were two capability-bridge input rejections and one inventory test missing `yaml`; project tests were not modified |
| Gateway 烟测 | `CITY_DATA` 独立临时目录；`CITY_PORT=14310`；关闭附属服务 | `/api/v0/health` HTTP 200，body `status=degraded`；只验证 API 响应，不证明所有组件健康 |
| Gateway smoke | Isolated temporary `CITY_DATA`; `CITY_PORT=14310`; auxiliary services disabled | `/api/v0/health` returned HTTP 200 with `status=degraded`; verifies only API response, not health of every component |
| 浏览器截图 | Playwright `1.55.1` | 启动失败：Chromium executable 缺失；没有可发布截图 |
| Browser screenshot | Playwright `1.55.1` | Launch failed because the Chromium executable was missing; no publishable screenshot |
| 服务清理 | 中断服务并检查本机实例 | Gateway 已停止；临时数据库/本次测试日志已清除 |
| Service cleanup | Interrupted service and checked local instances | Gateway stopped; temporary database and this run’s test logs were removed |

## 仓库历史证据
## Historical repository evidence

- [V0.2 final acceptance report](https://github.com/zhiheng-zhang-Mera/utopia/blob/2ce57e0134565b4080a427ff33008bc38a1af8f0/evidence/en/ACCEPTANCE_V0_2_FINAL.md)：报告描述一台 Windows 主机和一台实体 Android 设备上的有限工程验收；研究主张为 PILOT。报告数据绑定集成提交 `937e1dc`，制品包源码 SHA 为 `25f1ec0`。
- [V0.2 final acceptance report](https://github.com/zhiheng-zhang-Mera/utopia/blob/2ce57e0134565b4080a427ff33008bc38a1af8f0/evidence/en/ACCEPTANCE_V0_2_FINAL.md): reports limited engineering acceptance on one Windows host and one physical Android device; the research claim is PILOT. Report data is bound to integration commit `937e1dc`, and the artifact package source SHA is `25f1ec0`.
- [GitHub Actions V0.2 checks](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311973) 与 [City linkage check](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311977)：既有记录在 `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00` 成功，不是本次审阅 HEAD。
- [GitHub Actions V0.2 checks](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311973) and the [City linkage check](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311977): the existing record passed at `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00`, not the HEAD reviewed here.
- `npm audit --omit=dev` 对锁定依赖 `ws@8.18.3` 报高危公告，影响范围 `8.0.0–8.22.2`；建议 `8.23.1` 超出当前锁定声明。该检查匹配公告，不代表已验证可利用性或完整安全审计。
- `npm audit --omit=dev` reported a high-severity advisory for locked dependency `ws@8.18.3`, affecting `8.0.0–8.22.2`; suggested `8.23.1` is outside the current lock declaration. This check matches advisories; it is not exploit verification or a complete security audit.

## 尚无的证据
## Evidence not available

本次没有 Web/Android 真机端到端运行、UI 截图、性能基准、生产环境测试或完整个人作者归属分析。不能从测试数量或既有验收报告推断这些结论。
This review did not perform end-to-end runs on Web/Android devices, capture a UI screenshot, benchmark performance, test production deployment, or complete personal-authorship analysis. These claims must not be inferred from test counts or the existing acceptance report.
