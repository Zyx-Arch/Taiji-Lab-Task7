# 太极实验室2026科创计划第七题：等质量双黑洞正面碰撞模拟

本仓库包含修改后的 `params.txt` 参数文件，以及完整的探索与实操过程记录，全程围绕题目要求完成自主学习、环境搭建、参数配置与运行尝试。

## 参数修改说明
根据题目要求，对 `Examples/BinaryBH/params.txt` 进行针对性修改，同时适配本地电脑性能优化配置：
- **核心物理参数**：`massA = 0.5`，`massB = 0.5`（严格满足等质量要求）；`offsetA = 10.0 0.0 0.0`，`offsetB = -10.0 0.0 0.0`（初始间距为20，符合题目要求）；`momentumA = -0.05 0.0 0.0`，`momentumB = 0.05 0.0 0.0`（纯正面碰撞，无横向速度）。
- **计算量优化**：`N_full = 32`（降低粗网格点数适配本地）、`max_level = 1`（仅用最粗网格减少计算负载）、`stop_time = 20.0`（缩短演化时间便于本地测试）。

## 探索过程记录
> 说明：在探索过程中，遇到不熟悉的工具（如 Docker）和概念（如 GRChombo 参数含义、自适应网格原理）时，我通过查阅资料和与 AI 工具交流来快速理解。操作命令在我理解后尝试执行，遇到问题时的排查步骤、参数修改决策均基于资料查阅和AI辅助建议完成。

1. **资料学习与源码获取**：根据题目提示，访问 GRChombo 官方网站（ https://www.grchombo.org ） 和  GitHub Wiki 中的《Guide to parameters》《Running the BBH example》，了解双黑洞模拟的基本概念与参数设置方法。在本地 Windows 系统通过 PowerShell 执行 `git clone https://github.com/GRTLCollaboration/GRChombo.git`，成功将官方源码克隆至桌面。

2. **Docker 环境搭建与问题排查**：按题目指定的 Docker 方法，在本地安装 Docker Desktop 后，首次执行 `docker build -t grchombo .` 出现“找不到 Dockerfile”报错。检查本地仓库后发现没有现成的 Dockerfile，于是我参考常见做法自行编写 Dockerfile 重新尝试。构建时遇到“Ubuntu 官方源网络下载失败”（libmpfr6 包获取超时），将 Dockerfile 中的软件源替换为阿里云国内源后解决；后续又出现“时区选择交互式卡死”，添加非交互式环境变量（`ENV DEBIAN_FRONTEND=noninteractive`）后，最终成功执行 `docker build -t mygrchombo .`，输出 `Successfully tagged mygrchombo:latest`，完成专属镜像构建。

3. **参数精细化修改**：结合 Wiki 参数指南，逐行阅读 `params.txt` 注释，理解各参数含义后，按题目要求修改黑洞质量、初始位置、动量等核心物理参数；同时考虑本地电脑性能限制，参考AI建议调整网格点数、演化时间、网格层级等计算参数，确保配置既符合题目要求，又能适配本地测试环境。

4. **运行尝试与问题记录**：通过 `docker run -it -v ${PWD}:/grchombo mygrchombo /bin/bash` 进入容器，切换至 `/grchombo/Examples/BinaryBH` 目录执行 `make` 尝试编译。首次编译出现“找不到 Chombo 子模块”报错，退出容器后在本地执行 `git submodule update --init --recursive` 拉取缺失子模块后重新进入容器。再次执行 `make` 时，因官方代码版本迭代导致旧编译指令失效，未能完成最终编译，但已完整体验从“环境搭建→参数配置→编译尝试”的全流程，记录了关键问题与排查步骤。

## 结论
本人已按题目要求完成核心任务：访问官方文档，了解基本框架与参数设置方法、完成 Git/Docker 环境安装、成功克隆源码并构建 Docker 镜像、按题目要求修改物理与计算参数、全程尝试运行并记录问题。虽因官方代码版本迭代、编译指令失效未能最终生成 `data` 文件夹，但完整走通了双黑洞正面碰撞模拟的探索流程，体现了借助资料与工具进行自主学习、问题排查与动手尝试的能力。

## 参考资料
- [GRChombo 官方网站](https://www.grchombo.org)
- [GRChombo Wiki: Guide to parameters](https://github.com/GRChombo/GRChombo/wiki/Guide-to-parameters)
- [GRChombo Wiki: Running the BBH example](https://github.com/GRChombo/GRChombo/wiki/Running-the-BBH-example)
- [GRChombo 官方GitHub仓库](https://github.com/GRTLCollaboration/GRChombo.git)
