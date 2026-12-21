# Pure Pursuit · 前瞻距离与切弯

用 Nav2 Regulated Pure Pursuit 跟踪同一条 S 弯，比较前瞻距离改变时的转向与切弯。

[English](rpp.en.md) · [返回项目首页](README.md) · [运行记录](evidence/rpp/summary.json)

## 背景

Pure Pursuit 根据车体坐标系内的前瞻点 (xL, yL) 计算曲率 κ，再计算角速度指令 ω。此处使用 Nav2 Jazzy 的 RPP，速度还会随距离和曲率等因素调节。

**核心公式**

$$
L_d^2=x_L^2+y_L^2,\qquad
\kappa=\frac{2y_L}{x_L^2+y_L^2}
$$

$$
\omega=v\kappa
$$

Ld 是机器人到前瞻点的实际距离，v 是线速度，ω 是角速度。L 是选取前瞻点时使用的前瞻距离参数。

## 演示与波形

![Pure Pursuit · 前瞻距离与切弯的轨迹和波形对照](assets/rpp.png)

**颜色与参数**　蓝色 L = 0.30 m · 绿色 L = 0.60 m · 橙色 L = 1.20 m。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 航向误差 | 时间 [s]、实际车头方向减去路径切向角 [°]。0° 表示方向一致，正负表示偏转方向。 |
| F · 前进速度指令 | 时间 [s]、指令速度 [m/s]。和 C 对照，观察实测速度对指令的响应。 |

短前瞻距离产生更及时的方向修正，蓝线贴近参考路线。橙线在弯内切得更多，图 B 最大偏差接近 40 cm。

**Gazebo 窗口实录 — L = 0.60 m**

<video src="demo/rpp-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp-gazebo-live.png"></video>

[![录像动态预览](demo/previews/rpp-gazebo-live.gif)](demo/rpp-gazebo-live.mp4)

[播放完整录像（MP4）](demo/rpp-gazebo-live.mp4) · [本次配置](evidence/rpp/gazebo-live/run.json) · [本次指标](evidence/rpp/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/rpp-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp.png"></video>

[![录像动态预览](demo/previews/rpp-gazebo-replay.gif)](demo/rpp-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/rpp-gazebo-replay.mp4)

<video src="demo/rpp-rviz.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp-rviz.png"></video>

[![录像动态预览](demo/previews/rpp-rviz.gif)](demo/rpp-rviz.mp4)

[前瞻 0.60 m 的现场 RViz 录像](demo/rpp-rviz.mp4) · [录屏预览](demo/previews/rpp-rviz.png) · [该次配置](evidence/rpp/rviz-demo/run.json)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
./lab track rpp --path sine --speed 0.30 --lookahead 0.3 --headless
./lab track rpp --path sine --speed 0.30 --lookahead 0.6 --headless
./lab track rpp --path sine --speed 0.30 --lookahead 1.2 --headless
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch rpp --lookahead 0.6`，按终端提示回车开始。

## 实验结果与排错

| 前瞻距离 [m] | 仿真用时 [s] | 横向 RMSE [mm] | 最大横向误差 [mm] | 单次波形和配置 |
| ---: | ---: | ---: | ---: | --- |
| 0.30 m | 17.28 | 14.04 | 47.27 | [波形](evidence/rpp/0p3-r1/tracking.png) · [配置](evidence/rpp/0p3-r1/run.json) · [指标](evidence/rpp/0p3-r1/metrics.json) |
| 0.60 m | 16.76 | 53.28 | 104.06 | [波形](evidence/rpp/0p6-r1/tracking.png) · [配置](evidence/rpp/0p6-r1/run.json) · [指标](evidence/rpp/0p6-r1/metrics.json) |
| 1.20 m | 15.18 | 210.44 | 399.14 | [波形](evidence/rpp/1p2-r1/tracking.png) · [配置](evidence/rpp/1p2-r1/run.json) · [指标](evidence/rpp/1p2-r1/metrics.json) |

- 先看图 A。1.20 m 的曲线明显越过两处弯的内侧，本次最大横向偏差约 39.9 cm。它较早到达终点，但行驶路径明显缩短。
- 再看图 D。0.30 m 组在弯道需要更大的转向指令，横向 RMSE 则由 0.60 m 基线的 53.28 mm 降为 14.04 mm。

RViz 中前瞻点跟着车移动。若曲线几乎重合，先核对各组的 `run.json` 中 `lookahead`，再确认所选路径为 `sine`。

## 参考资料

- [Nav2 RPP 源码（Jazzy）](https://github.com/ros-navigation/navigation2/tree/jazzy/nav2_regulated_pure_pursuit_controller)
