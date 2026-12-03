# 测试与运行记录
# Testing and runtime record

## 来源版本
## Source version

- 仓库提交：`a2d2be8151cc962228bb6e3d86ad1bcabe511e76`
- Repository revision: `a2d2be8151cc962228bb6e3d86ad1bcabe511e76`.
- 环境：Windows、Python 3.14.3。
- Environment: Windows, Python 3.14.3.
- 报告 `schema_version=1.1`、`simulator_version=0.3`；它们是报告字段，不是发行包版本。
- Report fields are `schema_version=1.1` and `simulator_version=0.3`; they are report identifiers, not package-release versions.

## 已执行验证
## Executed verification

| 验证<br>Check | 命令/动作<br>Command/action | 结果<br>Result |
|---|---|---|
| Python 单元测试 | `python -m unittest discover -s tests -v` | **109 项通过，0 失败，约 0.385 秒** |
| Python unit tests | `python -m unittest discover -s tests -v` | **109 passed, 0 failed, about 0.385 seconds** |
| 桌面运行 | `python -m src.app` | 启动窗口并渲染解剖/证据工作区；见[运行截图](screenshot-runtime.png) |
| Desktop run | `python -m src.app` | Window started and rendered the anatomy/evidence workspace; see [runtime screenshot](screenshot-runtime.png) |
| 运行界面观察 | 空选择、无个体资料，本地数据界面 | 仅证明该状态可渲染，不证明模型数值或药理正确性 |
| UI observation | No selection or individual data; local-data interface | Demonstrates only that this state renders, not model values or pharmacological correctness |

仓库包含 `tests/web_anatomy.test.mjs`，本次没有运行 Node/WebView 套件；没有验证安装包、完整平台矩阵或临床/药理模型。截图 UI 中的状态提示不表示本地药物数据或外部网络实际已验证。
The repository includes `tests/web_anatomy.test.mjs`, but the Node/WebView suite was not run. Packages, the full platform matrix, and clinical/pharmacological models were not validated. Status text in the screenshot does not prove that local drug data or external networking was actually verified.

## 可复现边界
## Reproducibility boundaries

上述计数仅属于固定 SHA 和指定 unittest 命令。报告中更高等级科学验证字段保持 `NOT_RUN`；不将自动化软件测试解释为科学或临床验证。
The counts above apply only to the pinned SHA and specified unittest command. Higher-level scientific-validation fields remain `NOT_RUN`; automated software tests are not treated as scientific or clinical validation.
