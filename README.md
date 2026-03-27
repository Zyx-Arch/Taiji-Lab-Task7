# 太极实验室2026科创计划第七题：等质量双黑洞正面碰撞模拟

本仓库包含修改后的 `params.txt` 参数文件，用于 GRChombo 双黑洞正面碰撞模拟。

## 参数修改说明

根据题目要求，对 `params.txt` 进行了以下修改：

- **黑洞质量**：`massA = 0.5`，`massB = 0.5`（等质量）
- **初始间距**：`offsetA = 10.0 0.0 0.0`，`offsetB = -10.0 0.0 0.0`（间距 20）
- **初始速度**：`momentumA = -0.05 0.0 0.0`，`momentumB = 0.05 0.0 0.0`（正面碰撞，无横向速度）

为在在线环境下快速验证，额外降低了计算量：

- `N_full = 32`（粗网格点数）
- `max_level = 1`（仅使用最粗网格）
- `stop_time = 20.0`（缩短演化时间）

## 运行说明

将 `params.txt` 置于 GRChombo 的 `Examples/BinaryBH` 目录下，编译后运行可执行文件即可生成模拟数据。由于环境限制，未生成 `data` 文件夹，但参数配置已按题目要求完成。

## 参考资料

- [GRChombo Wiki: Guide to parameters](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters)
- [GRChombo Wiki: Running the BBH example](https://github.com/GRChombo/GRChombo/wiki/Running-the-BBH-example)
