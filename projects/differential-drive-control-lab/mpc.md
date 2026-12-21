# MPC · 预测时域与求解耗时

在约束和权重固定的情况下，把预测窗口设为 0.5、1.0、1.5 s，比较跟踪和计算耗时。

[English](mpc.en.md) · [返回项目首页](README.md) · [运行记录](evidence/mpc/summary.json)

## 背景

MPC 在每个 50 ms 控制周期用离散差速误差模型预测未来，再优化速度和角速度序列，只执行第一步。实验固定 Qy = 75、R 倍率 1，速度、转向和每步指令变化都受约束。

**核心公式**

$$
T_p=NT_s,\qquad T_s=0.05\,\mathrm{s}
$$

$$
\min_U \left(\sum_{i=1}^{N}e_i^{\mathsf T}Q_i e_i+\sum_{i=0}^{N-1}\delta u_i^{\mathsf T}R\delta u_i\right)
$$

$$
u_{\min}\leq u_i\leq u_{\max},\qquad |\Delta u_i|\leq T_s a_{\max}
$$

N 是预测步数，Ts 是控制周期，Tp 是预测时间。目标函数同时惩罚跟踪误差和控制修正。

## 演示与波形

![MPC · 预测时域与求解耗时的轨迹和波形对照](assets/mpc.png)

**颜色与参数**　蓝色 N = 10（0.50 s） · 绿色 N = 20（1.00 s） · 橙色 N = 30（1.50 s）。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 时间位置误差 | 以参考轨迹时间 [s] 为横轴、计划时刻的位置误差模长 [cm] 为纵轴。越小表示越能按时到达计划位置。 |
| F · 单周期计算耗时 | 横轴为计算时间 [ms]，纵轴为累计分布。曲线上 95% 对应的横坐标是 P95，与 50 ms 控制周期比较。 |

结合 B、E、F 判断预测步数是否值得增加。橙线横向误差更小，但单周期求解一般更久。

**Gazebo 窗口实录 — N = 20**

<video src="demo/mpc-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mpc-gazebo-live.png"></video>

[![录像动态预览](demo/previews/mpc-gazebo-live.gif)](demo/mpc-gazebo-live.mp4)

[播放完整录像（MP4）](demo/mpc-gazebo-live.mp4) · [本次配置](evidence/mpc/gazebo-live/run.json) · [本次指标](evidence/mpc/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/mpc-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mpc.png"></video>

[![录像动态预览](demo/previews/mpc-gazebo-replay.gif)](demo/mpc-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/mpc-gazebo-replay.mp4)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
./lab track mpc --path sine --speed 0.30 --horizon 10 --headless
./lab track mpc --path sine --speed 0.30 --horizon 20 --headless
./lab track mpc --path sine --speed 0.30 --horizon 30 --headless
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch mpc --horizon 20`，按终端提示回车开始。

## 实验结果与排错

| 预测步数 N | 仿真用时 [s] | 横向 RMSE [mm] | 最大横向误差 [mm] | 时间位置 RMSE [mm] | P95 [ms] | 求解失败 | 单次波形和配置 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 10 | 19.04 | 2.37 | 5.14 | 3.11 | 2.74 | 0 | [波形](evidence/mpc/10-r1/tracking.png) · [配置](evidence/mpc/10-r1/run.json) · [指标](evidence/mpc/10-r1/metrics.json) |
| 20 | 19.00 | 1.69 | 5.05 | 2.99 | 4.86 | 0 | [波形](evidence/mpc/20-r1/tracking.png) · [配置](evidence/mpc/20-r1/run.json) · [指标](evidence/mpc/20-r1/metrics.json) |
| 30 | 19.04 | 1.48 | 5.10 | 3.94 | 10.14 | 0 | [波形](evidence/mpc/30-r1/tracking.png) · [配置](evidence/mpc/30-r1/run.json) · [指标](evidence/mpc/30-r1/metrics.json) |

- 图 B 中本次将窗口从 10 步增至 30 步，横向 RMSE 从 2.37 mm 下降到 1.48 mm。按时间的位置 RMSE 最小的是 20 步组。
- 图 F 是每次控制计算耗时的累积分布。三档 P95 分别为 2.74、4.86、10.14 ms，三档优化失败次数均为零。耗时只反映控制计算，未计入 ROS 通信和整个仿真调度。

如果改变窗口后图 A 看不出差别，先比较 B 和 E 两种误差，再从 `controller_ms.csv` 核对求解计算是否跟得上控制周期。

## 参考资料

- [线性 MPC 二次规划示例](https://osqp.org/docs/examples/mpc.html)
