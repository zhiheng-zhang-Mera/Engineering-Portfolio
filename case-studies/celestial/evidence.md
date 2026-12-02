# Celestial Throne 证据登记

## 来源与版本

- [公开仓库固定提交](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/tree/5f167c200778fd83dcf39cede80d98fa2079abb1)
- SDK 10.0.401；`net10.0`；`win-x64`；仓库 README 标记为开发候选。

## 固定提交验证

- Debug 测试：`CELESTIAL_TEST_NODE` 指向仓库指定 Node 可执行文件；**537 通过、0 失败、7 跳过（544 项）**。
- Desktop Release 构建：**0 警告、0 错误**。
- 隔离桌面与 Runtime 启动：Mobile Console `/api/status` 为 `ONLINE`，含固定 SHA，`loopbackOnly=true`。
- [真实运行截图](screenshot-runtime.png)：当前版本桌面总览与空任务列表。

## 其他仓库记录的区别

仓库公开 CI 的 [runner identity check](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028696738) 通过于 `1c04ec95f6ecba63a422d2cb7abe73a116603c82`；另一 [CI run](https://github.com/zhiheng-zhang-Mera/Celestial-Throne/actions/runs/38028660062) 在别的提交失败。这两者均非本页固定 SHA。其他内部报告使用 `f297…`、`6196…` 等不同提交，也未移植到这里。

## 证据边界

本次验证的是构建、自动化测试和隔离桌面/Runtime 的本地启动。未运行远程设备、peer 配对、子项目任务、负载/安全评估。测试中 7 项跳过保持原统计，不宣称全套 544 项全部执行。
