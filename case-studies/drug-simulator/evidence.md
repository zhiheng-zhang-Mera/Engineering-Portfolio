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

## 报告指纹与实现版本边界
## Report fingerprints and implementation-version boundary

- `simulation.py` 将输入项与规范化上下文的 SHA-256 写入 `input_sha256`，将运行时载入目录的 SHA-256 写入 `snapshot_sha256`；结果仅包含 `schema_version=1.1` 与 `simulator_version=0.3`，不包含 Git commit、源码树或发行二进制散列。
- `simulation.py` writes SHA-256 values for input items plus normalized context (`input_sha256`) and the runtime-loaded catalog (`snapshot_sha256`); the result contains `schema_version=1.1` and `simulator_version=0.3`, but no Git commit, source-tree, or release-binary hash.
- 固定版本 `test_source_snapshot_and_request_hash` 验证剂量改变时输入哈希改变，并只检查快照哈希为 64 字符；没有签名/来源真实性测试，也没有生成报告的实现版本重放测试。
- At the pinned revision, `test_source_snapshot_and_request_hash` checks that changing the dose changes the input hash and only checks for a 64-character snapshot hash; it does not test signatures/source authenticity or replay the implementation version that generated a report.
- 因而这两项哈希是输入/目录指纹，不是来源可信性、结果不可篡改性或执行代码身份凭证。版本和哈希字段与具体源码提交的关系仍需由外部运行记录补齐。
- These hashes are therefore input/catalog fingerprints, not credentials for trusted sources, immutable results, or executing-code identity. External run records are still needed to connect the version/hash fields to a specific source commit.

固定源码锚点：[结果哈希与版本字段](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/simulation.py#L102-L105)、[哈希测试断言](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/tests/test_simulation.py#L68-L73)。
Pinned source anchors: [result hashes and version fields](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/simulation.py#L102-L105) and [hash-test assertions](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/tests/test_simulation.py#L68-L73).

## 公共来源与 PGx 功能源码核验
## Public-source and PGx feature review

- 固定版本另含 `sources.py` / `pgx.py` / `pgx_dialog.py`：来源刷新由用户主动触发，随后从本地缓存加载快照计算；刷新请求采用固定公开 URL。
- The pinned version also includes `sources.py`, `pgx.py`, and `pgx_dialog.py`: the user initiates source refresh, and estimate calculation then loads the snapshot locally; refresh requests use fixed public URLs.
- 既有测试覆盖快照过期/关键 CPIC 映射篡改拒绝、刷新失败、HTML 事实解析和超域/合并用药输入拒绝。它们是软件行为测试，不是当前外部来源可用性、资料授权或 PGx 参数临床效度证明；本轮未重新执行。
- Existing tests cover stale snapshots/tampered key CPIC mapping rejection, refresh failure, HTML-fact parsing, and rejection of out-of-domain/concomitant-medication inputs. These are software-behavior tests, not proof of current external-source availability, data licensing, or clinical validity of PGx parameters; they were not rerun this iteration.

固定源码入口：[来源刷新与快照校验](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/sources.py)、[PGx 估算边界](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/pgx.py)、[用户刷新/计算入口](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/pgx_dialog.py)、[测试](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/tests/test_pgx.py)。
Pinned source entry points: [source refresh and snapshot validation](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/sources.py), [PGx estimate bounds](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/pgx.py), [user refresh/calculation entry](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src/pgx_dialog.py), and [tests](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/blob/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/tests/test_pgx.py).

## 证据边界
## Evidence boundaries

通过软件测试不代表公式具有临床效度。没有运行科学/临床验证、真实药物组合、安装包矩阵或用户研究。模型验证字段中较高等级仍为 `NOT_RUN`；配对资料不足时为 `HOLD_FOR_REVIEW`。
Passing software tests does not establish clinical validity of the formula. No scientific/clinical validation, real drug combinations, package matrix, or user study was run. Higher model-validation fields remain `NOT_RUN`; insufficient paired evidence is marked `HOLD_FOR_REVIEW`.

## 贡献
## Contribution

人工负责产品方向、系统/交互设计、功能选择和最终决策；agent 范围是编码、可行选择枚举、自动化测试。无工时或逐项归属记录，不发布贡献比例。完整说明见[贡献记录](contribution.md)。
Humans own product direction, system/interaction design, feature selection, and final decisions; the agent scope is coding, feasible-option enumeration, and automated testing. No time or item-level attribution data exists, so no contribution percentage is published. See the full [contribution statement](contribution.md).
