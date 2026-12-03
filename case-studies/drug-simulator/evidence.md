# Celestial Drug Simulator 证据登记
# Celestial Drug Simulator evidence register

## 固定源码与版本
## Pinned source and version

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)
- [Public repository at the pinned revision](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)
- 运行环境：Windows / Python 3.14.3。
- Runtime environment: Windows / Python 3.14.3.
- 报告 schema `1.1`、`simulator_version 0.3`；无独立发行包版本。
- Report schema `1.1`, `simulator_version 0.3`; no separate package release version.

## 实际验证
## Executed verification

- `python -m unittest discover -s tests -v`：**109 项通过，0 失败，0.385 秒**。
- `python -m unittest discover -s tests -v`: **109 passed, 0 failed, 0.385 seconds**.
- `python -m src.app`：桌面窗口启动并渲染解剖/证据工作区。
- `python -m src.app`: the desktop window started and rendered the anatomy/evidence workspace.
- [窗口截图](screenshot-runtime.png)：空项目选择、无患者专属资料；只证明当前 UI 可见状态。
- [Window screenshot](screenshot-runtime.png): no item was selected and no patient-specific information was present; it demonstrates only the visible UI state.
- `tests/web_anatomy.test.mjs` 未运行，不能宣称 WebView Node 测试通过。
- `tests/web_anatomy.test.mjs` was not run; the WebView Node tests are not claimed to have passed.

## 数值核源码核验
## Numerical-kernel source review

- 固定提交中的 `src/exposure.py` 采用有限几何级数闭式计算；`Regimen` 对有限正值、次数 `1..1000`、数值溢出和总时间轴溢出做软件校验。
- At the pinned revision, `src/exposure.py` uses a closed-form finite geometric sum. `Regimen` checks finite positive values, count `1..1000`, numeric overflow, and total time-axis overflow.
- `tests/test_exposure.py` 覆盖半衰期点、给药边界前后、有限疗程衰减以及若干无效输入。它验证实现向量，不验证临床模型。
- `tests/test_exposure.py` covers a half-life point, both sides of a dose boundary, finite-course decay, and several invalid inputs. It verifies implementation vectors, not a clinical model.
- `src/simulation.py` 对一次方案最多 32 项、总显示采样点最多 2048、以及仿真时间范围不超过 8760 小时设置软件边界；超过采样上限会降采样，可能漏掉边界点。
- `src/simulation.py` bounds a scenario to 32 items, displayed samples to 2048, and the simulation horizon to 8760 hours. Exceeding the sample cap triggers downsampling that may omit boundary points.
- 上述为固定源码静态复核；本轮未重新执行项目测试，也未做科学验证或运行时复测。
- This is static review of the pinned source; project tests were not rerun this iteration, and no scientific validation or runtime retest was performed.

## 证据边界
## Evidence boundaries

通过软件测试不代表公式具有临床效度。没有运行科学/临床验证、真实药物组合、安装包矩阵或用户研究。模型验证字段中较高等级仍为 `NOT_RUN`；配对资料不足时为 `HOLD_FOR_REVIEW`。
Passing software tests does not establish clinical validity of the formula. No scientific/clinical validation, real drug combinations, package matrix, or user study was run. Higher model-validation fields remain `NOT_RUN`; insufficient paired evidence is marked `HOLD_FOR_REVIEW`.

## 贡献
## Contribution

人工负责产品方向、系统/交互设计、功能选择和最终决策；agent 范围是编码、可行选择枚举、自动化测试。无工时或逐项归属记录，不发布贡献比例。完整说明见[贡献记录](contribution.md)。
Humans own product direction, system/interaction design, feature selection, and final decisions; the agent scope is coding, feasible-option enumeration, and automated testing. No time or item-level attribution data exists, so no contribution percentage is published. See the full [contribution statement](contribution.md).
