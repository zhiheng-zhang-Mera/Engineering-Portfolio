# Celestial Drug Simulator 证据登记

## 固定源码与版本

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)
- Windows / Python 3.14.3。
- 报告 schema `1.1`、`simulator_version 0.3`；无独立发行包版本。

## 实际验证

- `python -m unittest discover -s tests -v`：**109 项通过，0 失败，0.385 秒**。
- `python -m src.app`：桌面窗口启动并渲染解剖/证据工作区。
- [窗口截图](screenshot-runtime.png)：空项目选择、无患者专属资料；只证明当前 UI 可见状态。
- `tests/web_anatomy.test.mjs` 未运行，不能宣称 WebView Node 测试通过。

## 证据边界

通过软件测试不代表公式具有临床效度。没有运行科学/临床验证、真实药物组合、安装包矩阵或用户研究。模型验证字段中较高等级仍为 `NOT_RUN`；配对资料不足时为 `HOLD_FOR_REVIEW`。

## 贡献

人工负责产品方向、系统/交互设计、功能选择和最终决策；agent 范围是编码、可行选择枚举、自动化测试。无工时或逐项归属记录，不发布贡献比例。完整说明见[贡献记录](contribution.md)。
