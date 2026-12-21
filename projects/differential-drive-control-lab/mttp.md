# MTTP · 轮速约束与计划执行

在同一路线上单独比较最短时间参考，再用 TVLQR 执行三份参考，核对计划时间和实际轨迹。

[English](mttp.en.md) · [返回项目首页](README.md) · [运行记录](evidence/mttp/summary.json)

## 背景

MTTP 沿固定几何路径安排车速和到达时刻。外轮必须转得更快，急弯可能先碰到轮速限制。离线阶段只计算时间表和计划轮速。Gazebo 阶段由 TVLQR 跟踪它。此处的 `--wheel-limit` 约束规划参考里的轮速，反馈执行使用原有速度和指令变化限制。

**核心公式**

$$
\omega_{L,R}(s)=\frac{v(s)}{r}\left(1\mp\frac{b\kappa(s)}{2}\right)
$$

$$
v(s)\leq\min\left(v_{\max},\frac{r\omega_{\max}}{1+b|\kappa(s)|/2}\right)
$$

$$
T=\int_0^{s_f}\frac{ds}{v(s)}
$$

r 为轮半径、b 为轮距、κ 为路径曲率、v 为车身线速度、ωmax 为规划轮速上限。积分计算参考路线的时间。

## 演示与波形

![MTTP 离线规划曲线，比较 4、5 和 8 rad/s](assets/mttp-offline.png)

从上到下是路径曲率、计划车速和左右轮速较大值。横轴为累计路径长度。蓝、绿、橙对应 4、5、8 rad/s，点线是各自轮速上限。

| 轮速上限 [rad/s] | 逐段限速计划 [s] | 全程统一限速计划 [s] | 数据 |
| ---: | ---: | ---: | --- |
| 4 | 20.24 | 22.44 | [单组曲线](evidence/mttp-offline/wheel-4/mttp.png) · [时间表](evidence/mttp-offline/wheel-4/reference.csv) · [配置](evidence/mttp-offline/wheel-4/plan.json) |
| 5 | 16.66 | 18.11 | [单组曲线](evidence/mttp-offline/wheel-5/mttp.png) · [时间表](evidence/mttp-offline/wheel-5/reference.csv) · [配置](evidence/mttp-offline/wheel-5/plan.json) |
| 8 | 16.05 | 16.05 | [单组曲线](evidence/mttp-offline/wheel-8/mttp.png) · [时间表](evidence/mttp-offline/wheel-8/reference.csv) · [配置](evidence/mttp-offline/wheel-8/plan.json) |

以下是 TVLQR 执行时间表的 Gazebo 跟踪结果。

![MTTP · 轮速约束与计划执行的轨迹和波形对照](assets/mttp.png)

**颜色与参数**　蓝色 轮速上限 4 rad/s · 绿色 轮速上限 5 rad/s · 橙色 轮速上限 8 rad/s。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 时间位置误差 | 以参考轨迹时间 [s] 为横轴、计划时刻的位置误差模长 [cm] 为纵轴。越小表示越能按时到达计划位置。 |
| F · 前进速度指令 | 时间 [s]、指令速度 [m/s]。和 C 对照，观察实测速度对指令的响应。 |

重点看 C 的速度变化、E 的按时刻误差以及计划时间。轮速上限约束的是时间表中的参考轮速。

**Gazebo 窗口实录 — 轮速上限 5 rad/s**

<video src="demo/mttp-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mttp-gazebo-live.png"></video>

[![录像动态预览](demo/previews/mttp-gazebo-live.gif)](demo/mttp-gazebo-live.mp4)

[播放完整录像（MP4）](demo/mttp-gazebo-live.mp4) · [本次配置](evidence/mttp/gazebo-live/run.json) · [本次指标](evidence/mttp/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/mttp-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mttp.png"></video>

[![录像动态预览](demo/previews/mttp-gazebo-replay.gif)](demo/mttp-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/mttp-gazebo-replay.mp4)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
./lab mttp --path sine --speed 0.30 --accel 0.60 --wheel-limit 4 --headless
./lab mttp --path sine --speed 0.30 --accel 0.60 --wheel-limit 5 --headless
./lab mttp --path sine --speed 0.30 --accel 0.60 --wheel-limit 8 --headless
```

离线运行会生成 `plan.json`、`reference.csv` 和 `mttp.png`。再在同一目录运行 Gazebo。

```bash
./lab track mttp --path sine --speed 0.30 --wheel-limit 4 --headless
./lab track mttp --path sine --speed 0.30 --wheel-limit 5 --headless
./lab track mttp --path sine --speed 0.30 --wheel-limit 8 --headless
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch mttp --wheel-limit 5`，按终端提示回车开始。

## 实验结果与排错

| 参考轮速上限 [rad/s] | 仿真用时 [s] | 横向 RMSE [mm] | 最大横向误差 [mm] | 时间位置 RMSE [mm] | 计划用时 [s] | 单次波形和配置 |
| ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 4 rad/s | 20.38 | 1.21 | 6.07 | 3.78 | 20.38 | [波形](evidence/mttp/4-r1/tracking.png) · [配置](evidence/mttp/4-r1/run.json) · [指标](evidence/mttp/4-r1/metrics.json) |
| 5 rad/s | 16.82 | 1.60 | 6.08 | 3.11 | 16.83 | [波形](evidence/mttp/5-r1/tracking.png) · [配置](evidence/mttp/5-r1/run.json) · [指标](evidence/mttp/5-r1/metrics.json) |
| 8 rad/s | 16.20 | 2.63 | 6.23 | 3.25 | 16.22 | [波形](evidence/mttp/8-r1/tracking.png) · [配置](evidence/mttp/8-r1/run.json) · [指标](evidence/mttp/8-r1/metrics.json) |

- 离线图中，4 rad/s 在很长一段路上约束车速，5 rad/s 主要影响弯顶，8 rad/s 时车身速度上限 0.30 m/s 主导。
- Gazebo 中参考轮速上限从 4 增到 8 rad/s，本次行驶用时从 20.38 s 缩至 16.20 s，横向 RMSE 从 1.21 mm 增至 2.63 mm。分别读计划用时和仿真结果。

离线默认纵向加减速度上限为 0.60 m/s²。Gazebo 时间表用 0.45 m/s²，为反馈留出调节空间。只在各自入口内做同条件对比。

## 参考资料

- [Modern Robotics 时间最优参数化](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-2-of-3/)
