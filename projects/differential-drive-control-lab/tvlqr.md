# TVLQR · Q 与 R 调参实验

在同一条 S 弯上分别改变五个权重和两个倍率，用 15 段 Gazebo 实录对照跟踪误差、反馈增益与速度修正。

[English](tvlqr.en.md) · [返回项目首页](README.md) · [原实验记录](evidence/tvlqr/summary.json) · [七组对照](#七组权重对照)

## 背景

TVLQR 在参考轨迹每个时刻使用相应的速度和转向线性化，向后做 Riccati 递推，求时变增益 Kk。原实验固定 Qy = 75，只按倍率缩放 R。

**核心公式**

$$
e_{k+1}\simeq A_ke_k+B_k\delta u_k,\qquad u_k=u_{d,k}-K_ke_k
$$

$$
K_k=(R+B_k^{\mathsf T}P_{k+1}B_k)^{-1}B_k^{\mathsf T}P_{k+1}A_k
$$

$$
R=c_R\mathrm{diag}(0.9,0.55)
$$

Kk 随参考轨迹变化。R 的倍率越大，代价函数越重视限制对参考控制输入的修正。

默认对角权重如下。R 倍率只作用于 R，QR 共同倍率同时作用于 Q 和 R。终端代价矩阵取 8Q，并随 Q 一起缩放。

$$
Q_0=\mathrm{diag}(18,75,10),\qquad R_0=\mathrm{diag}(0.9,0.55)
$$

## 七组权重对照

[Qx](#qx) · [Qy](#qy) · [Qθ](#q%CE%B8) · [Rv](#rv) · [Rω](#r%CF%89) · [R](#r) · [QR](#qr) · [全部指标 (CSV)](evidence/tvlqr/weights/summary.csv) · [参考轨迹 (CSV)](evidence/tvlqr/weights/trajectory.csv)

**先看 Qy 和 Rω。** 前者提高偏离路线的代价，后者提高转向修正的代价。最后看 QR，检查相对权重保持不变时反馈增益会不会变。

每组只改一个参数。蓝色实线为低档，绿色虚线为默认档，橙色点线为高档。七组共用一次默认运行，合计 15 次独立 Gazebo 仿真。每行的 MP4、轨迹图和 CSV 均来自同一次运行。录像按实际录制时间播放，横轴使用仿真时间。

**读新图**　A、B、C 分别是相对同一时刻参考位姿的纵向、横向和航向误差。D 取反馈矩阵中的一项，第一下标为控制量，第二下标为误差。E、F 是限幅后指令减去参考线速度和角速度。表中误差和修正量均为控制更新点上的均方根值。原实验的横向误差按最近路径线段计算，两个口径分开比较。

为公平比较，所有档位都用默认 R 计算平均输入修正代价 C。它衡量修正量大小，不代表电机能耗。

$$
C=\frac{1}{N}\sum_{k=1}^{N}\left(0.9\,\delta v_k^2+0.55\,\delta\omega_k^2\right)
$$

![TVLQR · RMS / C](assets/tvlqr/overview.png)

先看总览最后一行。三档算出的增益在数值精度内一致，但独立运行仍有波动。判断其他行的小幅变化时，可以拿这一行作参考。

**复现**　在 Ubuntu 的新版实验目录打开终端，执行下面两行。重跑其他档位时，把示例中的最后一对参数和值换成对应小节给出的选项和表中数值。也可以用 `./lab menu` 选择算法，恢复默认值后再改一项。

```bash
cd ~/桌面/project/tracking_control_lab
./lab track tvlqr --path sine --speed 0.30 --turn-weight 0.055
```

所有运行均使用 Gazebo 真值反馈，控制周期目标为 50 ms。每档仅运行一次，部分仿真并行执行。调度和采样时刻有差异，细小差距不宜用来排名。

## Qx

**纵向误差** · `--along-weight`

先看 D 中纵向误差对速度修正的增益，起点依次为 1.75 → 4.00 → 8.12。A 的纵向误差为 5.06 → 2.38 → 1.41 mm，结合 E 看追赶参考点付出的速度修正。

![TVLQR · Qx · 纵向误差](assets/tvlqr/qx.png)

| Qx | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 3 | 5.06 | 1.05 | 0.257 | 7.71 | 0.0216 | 3.105 | [MP4](demo/tvlqr/qx-lo.mp4) · [轨迹](evidence/tvlqr/weights/qx-lo/tracking.png) · [误差](evidence/tvlqr/weights/qx-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qx-lo/run.json) · [CSV](evidence/tvlqr/weights/qx-lo/feedback.csv) |
| 18 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 100 | 1.41 | 1.40 | 0.152 | 11.14 | 0.0193 | 3.176 | [MP4](demo/tvlqr/qx-hi.mp4) · [轨迹](evidence/tvlqr/weights/qx-hi/tracking.png) · [误差](evidence/tvlqr/weights/qx-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qx-hi/run.json) · [CSV](evidence/tvlqr/weights/qx-hi/feedback.csv) |

## Qy

**横向误差** · `--lateral-weight`

B 的横向误差为 2.47 → 1.28 → 0.69 mm。对照 D 和 F，区分转向增益与实际修正量。误差变小后，较大的增益也可能只产生很小的修正。

![TVLQR · Qy · 横向误差](assets/tvlqr/qy.png)

| Qy | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 3.34 | 2.47 | 0.252 | 12.42 | 0.0216 | 3.965 | [MP4](demo/tvlqr/qy-lo.mp4) · [轨迹](evidence/tvlqr/weights/qy-lo/tracking.png) · [误差](evidence/tvlqr/weights/qy-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qy-lo/run.json) · [CSV](evidence/tvlqr/weights/qy-lo/feedback.csv) |
| 75 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 300 | 3.37 | 0.69 | 0.188 | 11.95 | 0.0206 | 3.623 | [MP4](demo/tvlqr/qy-hi.mp4) · [轨迹](evidence/tvlqr/weights/qy-hi/tracking.png) · [误差](evidence/tvlqr/weights/qy-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qy-hi/run.json) · [CSV](evidence/tvlqr/weights/qy-hi/feedback.csv) |

## Qθ

**航向误差** · `--heading-weight`

D 中航向反馈增益的初值为 1.79 → 3.90 → 9.69。C 的航向误差为 0.219 → 0.188 → 0.164°。再看 B，车头对齐时车体仍可能偏离参考位置。

![TVLQR · Qθ · 航向误差](assets/tvlqr/qh.png)

| Qθ | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 2.10 | 1.55 | 0.219 | 7.16 | 0.0204 | 2.742 | [MP4](demo/tvlqr/qh-lo.mp4) · [轨迹](evidence/tvlqr/weights/qh-lo/tracking.png) · [误差](evidence/tvlqr/weights/qh-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qh-lo/run.json) · [CSV](evidence/tvlqr/weights/qh-lo/feedback.csv) |
| 10 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 100 | 3.33 | 0.84 | 0.164 | 12.42 | 0.0271 | 5.420 | [MP4](demo/tvlqr/qh-hi.mp4) · [轨迹](evidence/tvlqr/weights/qh-hi/tracking.png) · [误差](evidence/tvlqr/weights/qh-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qh-hi/run.json) · [CSV](evidence/tvlqr/weights/qh-hi/feedback.csv) |

## Rv

**线速度修正** · `--speed-weight`

E 的线速度修正为 17.91 → 8.14 → 3.15 mm/s。和 A 一起看，判断减少速度修正后，纵向误差是否增大。

![TVLQR · Rv · 线速度修正](assets/tvlqr/rv.png)

| Rv | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.09 | 2.88 | 1.19 | 0.198 | 17.91 | 0.0198 | 5.048 | [MP4](demo/tvlqr/rv-lo.mp4) · [轨迹](evidence/tvlqr/weights/rv-lo/tracking.png) · [误差](evidence/tvlqr/weights/rv-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/rv-lo/run.json) · [CSV](evidence/tvlqr/weights/rv-lo/feedback.csv) |
| 0.9 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 9 | 2.60 | 1.42 | 0.178 | 3.15 | 0.0208 | 2.464 | [MP4](demo/tvlqr/rv-hi.mp4) · [轨迹](evidence/tvlqr/weights/rv-hi/tracking.png) · [误差](evidence/tvlqr/weights/rv-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/rv-hi/run.json) · [CSV](evidence/tvlqr/weights/rv-hi/feedback.csv) |

## Rω

**角速度修正** · `--turn-weight`

B 的横向误差为 0.53 → 1.28 → 3.52 mm。Rω 增大后，看 D 中横向偏差触发的转向增益如何变化。F 只显示修正量，转弯所需的参考角速度已扣除。

![TVLQR · Rω · 角速度修正](assets/tvlqr/rw.png)

| Rω | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.055 | 3.41 | 0.53 | 0.158 | 12.94 | 0.0278 | 5.745 | [MP4](demo/tvlqr/rw-lo.mp4) · [轨迹](evidence/tvlqr/weights/rw-lo/tracking.png) · [误差](evidence/tvlqr/weights/rw-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/rw-lo/run.json) · [CSV](evidence/tvlqr/weights/rw-lo/feedback.csv) |
| 0.55 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 5.5 | 5.66 | 3.52 | 0.518 | 11.55 | 0.0208 | 3.590 | [MP4](demo/tvlqr/rw-hi.mp4) · [轨迹](evidence/tvlqr/weights/rw-hi/tracking.png) · [误差](evidence/tvlqr/weights/rw-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/rw-hi/run.json) · [CSV](evidence/tvlqr/weights/rw-hi/feedback.csv) |

## R

**同时缩放两项输入代价** · `--effort-scale` · 倍率

两项输入权重同步乘以倍率，Q 保持不变。A 的纵向误差为 1.59 → 2.38 → 4.53 mm，B 的横向误差为 0.65 → 1.28 → 2.55 mm。对照 E、F 看两种修正如何变化。

![TVLQR · R · 同时缩放两项输入代价](assets/tvlqr/r.png)

| R | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.25 | 1.59 | 0.65 | 0.118 | 10.49 | 0.0201 | 3.217 | [MP4](demo/tvlqr/r-lo.mp4) · [轨迹](evidence/tvlqr/weights/r-lo/tracking.png) · [误差](evidence/tvlqr/weights/r-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/r-lo/run.json) · [CSV](evidence/tvlqr/weights/r-lo/feedback.csv) |
| 1 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 4 | 4.53 | 2.55 | 0.339 | 7.70 | 0.0212 | 3.005 | [MP4](demo/tvlqr/r-hi.mp4) · [轨迹](evidence/tvlqr/weights/r-hi/tracking.png) · [误差](evidence/tvlqr/weights/r-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/r-hi/run.json) · [CSV](evidence/tvlqr/weights/r-hi/feedback.csv) |

## QR

**等比例缩放 Q 和 R** · `--cost-scale` · 倍率

所有代价同乘正数，最优反馈不变。三档在相同时间网格上逐元素比较，增益最大绝对差为 1.42e-14。D 中三条线重合。其余波形来自独立仿真，差异可用来判断重复运行的波动。

![TVLQR · QR · 等比例缩放 Q 和 R](assets/tvlqr/qr.png)

| QR | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.1 | 3.10 | 1.29 | 0.207 | 10.48 | 0.0214 | 3.497 | [MP4](demo/tvlqr/qr-lo.mp4) · [轨迹](evidence/tvlqr/weights/qr-lo/tracking.png) · [误差](evidence/tvlqr/weights/qr-lo/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qr-lo/run.json) · [CSV](evidence/tvlqr/weights/qr-lo/feedback.csv) |
| 1 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [轨迹](evidence/tvlqr/weights/base/tracking.png) · [误差](evidence/tvlqr/weights/base/trajectory_errors.png) · [参数](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 10 | 2.14 | 1.29 | 0.185 | 6.98 | 0.0204 | 2.735 | [MP4](demo/tvlqr/qr-hi.mp4) · [轨迹](evidence/tvlqr/weights/qr-hi/tracking.png) · [误差](evidence/tvlqr/weights/qr-hi/trajectory_errors.png) · [参数](evidence/tvlqr/weights/qr-hi/run.json) · [CSV](evidence/tvlqr/weights/qr-hi/feedback.csv) |

## 原实验 · TVLQR · 输入代价与反馈动作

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
