# 两轮差速车控制实验 · 调参与轨迹对照

用同一条 S 弯比较 Pure Pursuit、LQR、TVLQR、MPC、MPPI 和 MTTP + TVLQR，保留原始 24 次 Gazebo 跟踪记录及新增的 30 次 LQR / TVLQR 权重实验，并附 7 组轮速 PID、3 组 MTTP 离线规划的波形与复现命令。

[English](README.en.md)

## 背景

这组实验用于学习轮速控制、几何路径跟踪和按时间的轨迹跟踪。仿真底盘采用两轮差速模型，空场地、同一路线、相同的 0.30 m/s 车速上限。Gazebo 提供真值位姿反馈。轮速 PID 单独使用教学电机模型，绘制的双轮运动由轮速积分得到。MTTP 先单独计算参考时间表，再由 TVLQR 在 Gazebo 中跟踪。

每节覆盖一个可解释的参数。MPPI 每档运行三次，其余 Gazebo 每档在本批运行一次。参数间比较优先用同一节的结果。各跟踪方法的参考速度、起步对齐和终点判定细节不同，单看完成时间不适合用于跨算法排名。

## 快速开始

运行环境为 Ubuntu 24.04.4、ROS 2 Jazzy、Gazebo Sim 8.11.0、Nav2 Jazzy、NumPy、SciPy 与 Matplotlib。以下是在已经部署好的 **tracking_control_lab 源码目录**运行的命令。源码目录与知识库是两个目录。Windows 侧可直接阅读本页和小节文档。

```bash
cd ~/桌面/project/tracking_control_lab
./lab check
./lab menu
```

检查通过后会出现实验菜单。选择算法、参数并点 **启动 Gazebo 实验**。想分步观察时，在同一终端用对应小节的 `./lab watch ...` 命令，按回车发车，结束后再按回车看图。默认实例一次运行一个实验。如果已经打开同项目仿真，先在它原来的窗口结束那次实验。结果目录由终端的 `Results:` 一行给出。

## 参考轨迹和数据

- 跟踪实验使用约 4.665 m 的 S 弯。虚线是参考路径，实线是依据 Gazebo 位姿日志绘出的实际路线。
- **横向 RMSE** 反映在几何路径旁偏了多远。**时间位置 RMSE** 还考虑每个时刻是否在计划的位置，适用于有时间表的实验。二者分别看图 B 和 E。
- `run.json` 和 `controllers.yaml` 保留运行参数，`tracking.csv` 记录位置、航向、速度指令和误差。单组的 `tracking.png` 可用来检查指令与运动响应。
- 每种跟踪算法都有一段 Gazebo 窗口实录和一段依据真值位姿制作的轨迹回放。六段实录均来自另外的 GUI 仿真实验，均成功到达终点。Pure Pursuit 另有一次 RViz 窗口录像。

## 控制器实验

每节使用标准 LaTeX 数学块，Typora 可直接渲染。对照图旁标注各色曲线的具体参数以及每张子图的横纵轴和读法。GitHub 中可直接查看 GIF 动态预览，Typora 中可直接点击内嵌 MP4 的播放键，普通 MP4 文件链接可按住 Ctrl 点击打开。

| 小节 | 代表性参数 | 留下的证据 |
| --- | --- | --- |
| [轮速 PID](pid.md) | 纯 P、PI、PID、滑块上限；测速噪声 0 和 0.10 rad/s | 7 组数据、轮速/电压波形、双轮直行图、面板 |
| [Pure Pursuit](rpp.md) | 前瞻 0.30、0.60、1.20 m | 3 次 Gazebo 跟踪、轨迹和角速度、[Gazebo 实录](demo/rpp-gazebo-live.mp4) · [RViz 实录](demo/rpp-rviz.mp4) |
| [LQR](lqr.md) | Qx、Qy、Qθ、Rv、Rω 与两种倍率 | [7 组对照，15 段实录](lqr.md#七组权重对照) · [CSV](evidence/lqr/weights/summary.csv) · [原轨迹回放](demo/lqr-gazebo-replay.mp4) |
| [TVLQR](tvlqr.md) | Qx、Qy、Qθ、Rv、Rω 与两种倍率 | [7 组对照，15 段实录](tvlqr.md#七组权重对照) · [CSV](evidence/tvlqr/weights/summary.csv) · [原轨迹回放](demo/tvlqr-gazebo-replay.mp4) |
| [MPC](mpc.md) | 预测 10、20、30 步 | 3 次 Gazebo 跟踪、误差与计算耗时、[Gazebo 实录](demo/mpc-gazebo-live.mp4) · [轨迹回放](demo/mpc-gazebo-replay.mp4) |
| [MPPI](mppi.md) | 每轮 400、1000、2000 个样本 | 9 次 Gazebo 跟踪，重复数据和[Gazebo 实录](demo/mppi-gazebo-live.mp4) · [轨迹回放](demo/mppi-gazebo-replay.mp4) |
| [MTTP](mttp.md) | 计划轮速上限 4、5、8 rad/s | 3 次离线规划、3 次 Gazebo 跟踪、[Gazebo 实录](demo/mttp-gazebo-live.mp4) · [轨迹回放](demo/mttp-gazebo-replay.mp4) |

## 实验结果与排错

| 测试条件 | 成功判据 | 实际结果与证据 |
| --- | --- | --- |
| LQR / TVLQR | 每档完成跟踪，录屏可解码并与反馈日志对应 | 30/30 · [LQR](evidence/lqr/weights/summary.csv) · [TVLQR](evidence/tvlqr/weights/summary.csv) |
| Gazebo 空场地 S 弯 | `status` 为 `succeeded`，并产出路线和时序数据 | 24/24 成功，每档见[总表 CSV](evidence/gazebo-summary.csv) |
| MTTP 离线规划 | 有完整从起点到终点的参考速度和时间 | 3 组 [离线计划](evidence/mttp-offline/summary.json) |
| PID 电机模型 | 记录起步、扰动及饱和，保留轮速、电压与直行数据 | 7 组 [PID 数据](evidence/pid/summary.csv) |
| RPP 的 RViz 展示 | 能看到参考线与车实际走过的路线，并抵达目标 | [窗口录像](demo/rpp-rviz.mp4) · [该次运行指标](evidence/rpp/rviz-demo/metrics.json) |

- **跑完后找不到图**。先核对终端输出的 `Results:`，再到对应目录打开 PNG。同一算法的多轮结果各有独立目录。
- **到达成功，但轨迹看起来偏得多**。用横向误差图定位弯道。到达判定核对终点，路径误差用全段采样评价。
- **MPC 计算时间变化**。P95 来自控制器逐次计算的实际时间。本批部分仿真并行执行，计时用于观察这批样本。要评估实时性，可在负载可控的同一环境重复运行。MPPI 的运动耗时不等于优化器求解时间。
- **按时间误差图缺失**。Pure Pursuit 和 MPPI 的本组接口输入为几何路径，读 XY、横向误差与航向误差；其余跟踪实验还有时间索引参考。

## 参考资料

- [该批运行环境](evidence/environment.json) · [Nav2 与 Gazebo 包版本](evidence/rpp/0p6-r1/versions.txt) · [源码文件 SHA-256](evidence/source-sha256.txt)
- [知识库项目模板](../../templates/project.md) · [知识库写作规范](../../AGENTS.md)
