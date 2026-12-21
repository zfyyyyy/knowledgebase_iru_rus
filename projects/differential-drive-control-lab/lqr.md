# LQR · 横向误差权重

固定误差模型和参考时间表，改变横向权重 Qy，观察横向误差与转向修正。

[English](lqr.en.md) · [返回项目首页](README.md) · [运行记录](evidence/lqr/summary.json)

## 背景

LQR 根据在标称直行速度处线性化得到的模型，通过离散 Riccati 方程求固定增益 K。控制输入由参考输入加上误差反馈得到，e 包括纵向、横向和航向误差。本节只改变 Q 的第二项。

**核心公式**

$$
e_{k+1}\simeq Ae_k+B\delta u_k,\qquad u_k=u_{d,k}-Ke_k
$$

$$
J=\sum_{k=0}^{\infty}\left(e_k^{\mathsf T}Qe_k+\delta u_k^{\mathsf T}R\delta u_k\right)
$$

$$
Q=\operatorname{diag}(18,Q_y,10),\qquad R=\operatorname{diag}(0.9,0.55)
$$

Q 惩罚状态误差，R 惩罚输入修正量。Qy 是横向误差的权重，数值越大表示代价函数越重视横向偏差。

## 演示与波形

![LQR · 横向误差权重的轨迹和波形对照](assets/lqr.png)

**颜色与参数**　蓝色 Qy = 15 · 绿色 Qy = 75 · 橙色 Qy = 300。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 时间位置误差 | 以参考轨迹时间 [s] 为横轴、计划时刻的位置误差模长 [cm] 为纵轴。越小表示越能按时到达计划位置。 |
| F · 前进速度指令 | 时间 [s]、指令速度 [m/s]。和 C 对照，观察实测速度对指令的响应。 |

三条位置轨迹几乎重合时，放大图 B、E。比较 Qy 增大后横向修正效果，并检查 D 中转向指令是否过激。

**Gazebo 窗口实录 — Qy = 75**

<video src="demo/lqr-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/lqr-gazebo-live.png"></video>

[![录像动态预览](demo/previews/lqr-gazebo-live.gif)](demo/lqr-gazebo-live.mp4)

[播放完整录像（MP4）](demo/lqr-gazebo-live.mp4) · [本次配置](evidence/lqr/gazebo-live/run.json) · [本次指标](evidence/lqr/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/lqr-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/lqr.png"></video>

[![录像动态预览](demo/previews/lqr-gazebo-replay.gif)](demo/lqr-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/lqr-gazebo-replay.mp4)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
./lab track lqr --path sine --speed 0.30 --lateral-weight 15 --headless
./lab track lqr --path sine --speed 0.30 --lateral-weight 75 --headless
./lab track lqr --path sine --speed 0.30 --lateral-weight 300 --headless
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch lqr --lateral-weight 75`，按终端提示回车开始。

## 实验结果与排错

| 横向权重 Qy | 仿真用时 [s] | 横向 RMSE [mm] | 最大横向误差 [mm] | 时间位置 RMSE [mm] | 单次波形和配置 |
| ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 19.04 | 2.49 | 5.11 | 3.04 | [波形](evidence/lqr/15-r1/tracking.png) · [配置](evidence/lqr/15-r1/run.json) · [指标](evidence/lqr/15-r1/metrics.json) |
| 75 | 19.04 | 1.51 | 4.80 | 2.51 | [波形](evidence/lqr/75-r1/tracking.png) · [配置](evidence/lqr/75-r1/run.json) · [指标](evidence/lqr/75-r1/metrics.json) |
| 300 | 19.02 | 0.88 | 4.48 | 1.77 | [波形](evidence/lqr/300-r1/tracking.png) · [配置](evidence/lqr/300-r1/run.json) · [指标](evidence/lqr/300-r1/metrics.json) |

- 图 A 的路线近乎重合，切到图 B 的厘米尺度，才能看清 15、75、300 三档的误差差异。横向 RMSE 从 2.49 mm 降到 0.88 mm。
- 三组全程时长接近。按时刻比较的位置 RMSE 也下降，但图 D 的角速度峰值接近。用这些波形讨论权重，别用转向峰值单独判断修正强弱。

关注相同时刻的位置误差时用图 E，或打开单组的 `trajectory_errors.png` 看纵向、横向和航向分量。

## 参考资料

- [MIT 离散 LQR 讲义](https://underactuated.mit.edu/lqr.html)
