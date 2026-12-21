# TVLQR · 输入代价与反馈动作

沿同一条带时间参考轨迹求时变反馈增益，比较输入代价倍率对误差和控制动作的影响。

[English](tvlqr.en.md) · [返回项目首页](README.md) · [运行记录](evidence/tvlqr/summary.json)

## 背景

TVLQR 在参考轨迹每个时刻使用相应的速度和转向线性化，向后做 Riccati 递推，求时变增益 Kk。实验固定 Qy = 75，只按倍率缩放 R。

**核心公式**

$$
e_{k+1}\simeq A_ke_k+B_k\delta u_k,\qquad u_k=u_{d,k}-K_ke_k
$$

$$
K_k=(R+B_k^{\mathsf T}P_{k+1}B_k)^{-1}B_k^{\mathsf T}P_{k+1}A_k
$$

$$
R=c_R\operatorname{diag}(0.9,0.55)
$$

Kk 随参考轨迹变化。R 的倍率越大，代价函数越重视限制对参考控制输入的修正。

## 演示与波形

![TVLQR · 输入代价与反馈动作的轨迹和波形对照](assets/tvlqr.png)

**颜色与参数**　蓝色 R × 0.25 · 绿色 R × 1 · 橙色 R × 4。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 时间位置误差 | 以参考轨迹时间 [s] 为横轴、计划时刻的位置误差模长 [cm] 为纵轴。越小表示越能按时到达计划位置。 |
| F · 前进速度指令 | 时间 [s]、指令速度 [m/s]。和 C 对照，观察实测速度对指令的响应。 |

重点比较 B、E 与 D。蓝线允许较强的误差修正，橙线对输入修正惩罚更大。

**Gazebo 窗口实录 — R × 1**

<video src="demo/tvlqr-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/tvlqr-gazebo-live.png"></video>

[![录像动态预览](demo/previews/tvlqr-gazebo-live.gif)](demo/tvlqr-gazebo-live.mp4)

[播放完整录像（MP4）](demo/tvlqr-gazebo-live.mp4) · [本次配置](evidence/tvlqr/gazebo-live/run.json) · [本次指标](evidence/tvlqr/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/tvlqr-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/tvlqr.png"></video>

[![录像动态预览](demo/previews/tvlqr-gazebo-replay.gif)](demo/tvlqr-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/tvlqr-gazebo-replay.mp4)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
./lab track tvlqr --path sine --speed 0.30 --effort-scale 0.25 --headless
./lab track tvlqr --path sine --speed 0.30 --effort-scale 1 --headless
./lab track tvlqr --path sine --speed 0.30 --effort-scale 4 --headless
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch tvlqr --effort-scale 1`，按终端提示回车开始。

## 实验结果与排错

| R 倍率 | 仿真用时 [s] | 横向 RMSE [mm] | 最大横向误差 [mm] | 时间位置 RMSE [mm] | 单次波形和配置 |
| ---: | ---: | ---: | ---: | ---: | --- |
| 0.25× | 19.00 | 0.64 | 2.18 | 2.37 | [波形](evidence/tvlqr/0p25-r1/tracking.png) · [配置](evidence/tvlqr/0p25-r1/run.json) · [指标](evidence/tvlqr/0p25-r1/metrics.json) |
| 1× | 19.04 | 1.28 | 4.02 | 3.53 | [波形](evidence/tvlqr/1-r1/tracking.png) · [配置](evidence/tvlqr/1-r1/run.json) · [指标](evidence/tvlqr/1-r1/metrics.json) |
| 4× | 19.04 | 2.55 | 7.83 | 4.38 | [波形](evidence/tvlqr/4-r1/tracking.png) · [配置](evidence/tvlqr/4-r1/run.json) · [指标](evidence/tvlqr/4-r1/metrics.json) |

- R 倍率从 0.25 增到 4 时，本次横向 RMSE 从 0.64 mm 增到 2.55 mm。
- 用 `tracking.csv` 的 `cmd_w_rad_s` 算相邻采样之间角速度指令绝对差之和，三档为 3.77、2.27、1.53 rad/s。图 D 的峰值接近，所以想比较修正波动要看曲线细节或绝对差之和。这个值对应各次保存的采样分辨率。

在一次复验中只改 R 倍率。若对照 LQR 与 TVLQR，应使用相同的 Q、R、路径和参考速度。

## 参考资料

- [MIT 时变 LQR 讲义](https://underactuated.mit.edu/lqr.html#time-varying-lqr)
