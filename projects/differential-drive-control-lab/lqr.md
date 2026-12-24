# LQR · Q 与 R 调参实验

在同一条 S 弯上分别改变五个权重和两个倍率，用 15 段 Gazebo 实录对照跟踪误差、反馈增益与速度修正。

[English](lqr.en.md) · [返回项目首页](README.md) · [原实验记录](evidence/lqr/summary.json) · [七组对照](#七组权重对照)

## 背景

LQR 根据在标称直行速度处线性化得到的模型，通过离散 Riccati 方程求固定增益 K。控制输入由参考输入加上误差反馈得到，e 包括纵向、横向和航向误差。原实验只改变 Q 的第二项。

**核心公式**

$$
e_{k+1}\simeq Ae_k+B\delta u_k,\qquad u_k=u_{d,k}-Ke_k
$$

$$
J=\sum_{k=0}^{\infty}\left(e_k^{\mathsf T}Qe_k+\delta u_k^{\mathsf T}R\delta u_k\right)
$$

$$
Q=\mathrm{diag}(18,Q_y,10),\qquad R=\mathrm{diag}(0.9,0.55)
$$

Q 惩罚状态误差，R 惩罚输入修正量。Qy 是横向误差的权重，数值越大表示代价函数越重视横向偏差。

默认对角权重如下。R 倍率只作用于 R，QR 共同倍率同时作用于 Q 和 R。固定增益在 0.255 m/s 直行模型上求得。

$$
Q_0=\mathrm{diag}(18,75,10),\qquad R_0=\mathrm{diag}(0.9,0.55)
$$

## 七组权重对照

[Qx](#qx) · [Qy](#qy) · [Qθ](#q%CE%B8) · [Rv](#rv) · [Rω](#r%CF%89) · [R](#r) · [QR](#qr) · [全部指标 (CSV)](evidence/lqr/weights/summary.csv) · [参考轨迹 (CSV)](evidence/lqr/weights/trajectory.csv)

**先看 Qy 和 Rω。** 前者提高偏离路线的代价，后者提高转向修正的代价。最后看 QR，检查相对权重保持不变时反馈增益会不会变。

每组只改一个参数。蓝色实线为低档，绿色虚线为默认档，橙色点线为高档。七组共用一次默认运行，合计 15 次独立 Gazebo 仿真。每行的 MP4、轨迹图和 CSV 均来自同一次运行。录像按实际录制时间播放，横轴使用仿真时间。

**读新图**　A、B、C 分别是相对同一时刻参考位姿的纵向、横向和航向误差。D 取反馈矩阵中的一项，第一下标为控制量，第二下标为误差。E、F 是限幅后指令减去参考线速度和角速度。表中误差和修正量均为控制更新点上的均方根值。原实验的横向误差按最近路径线段计算，两个口径分开比较。

为公平比较，所有档位都用默认 R 计算平均输入修正代价 C。它衡量修正量大小，不代表电机能耗。

$$
C=\frac{1}{N}\sum_{k=1}^{N}\left(0.9\,\delta v_k^2+0.55\,\delta\omega_k^2\right)
$$

![LQR · RMS / C](assets/lqr/overview.png)

先看总览最后一行。三档算出的增益在数值精度内一致，但独立运行仍有波动。判断其他行的小幅变化时，可以拿这一行作参考。

**复现**　在 Ubuntu 的新版实验目录打开终端，执行下面两行。重跑其他档位时，把示例中的最后一对参数和值换成对应小节给出的选项和表中数值。也可以用 `./lab menu` 选择算法，恢复默认值后再改一项。

```bash
cd ~/桌面/project/tracking_control_lab
./lab track lqr --path sine --speed 0.30 --turn-weight 0.055
```

所有运行均使用 Gazebo 真值反馈，控制周期目标为 50 ms。每档仅运行一次，部分仿真并行执行。调度和采样时刻有差异，细小差距不宜用来排名。

## Qx

**纵向误差** · `--along-weight`

先看 D 中纵向误差对速度修正的增益，起点依次为 1.74 → 4.00 → 8.12。A 的纵向误差为 3.79 → 2.48 → 1.38 mm，结合 E 看追赶参考点付出的速度修正。

![LQR · Qx · 纵向误差](assets/lqr/qx.png)

| Qx | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 3 | 3.79 | 1.66 | 0.179 | 6.61 | 0.0223 | 3.131 | [MP4](demo/lqr/qx-lo.mp4) · [轨迹](evidence/lqr/weights/qx-lo/tracking.png) · [误差](evidence/lqr/weights/qx-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/qx-lo/run.json) · [CSV](evidence/lqr/weights/qx-lo/feedback.csv) |
| 18 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 100 | 1.38 | 1.43 | 0.150 | 11.08 | 0.0195 | 3.193 | [MP4](demo/lqr/qx-hi.mp4) · [轨迹](evidence/lqr/weights/qx-hi/tracking.png) · [误差](evidence/lqr/weights/qx-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/qx-hi/run.json) · [CSV](evidence/lqr/weights/qx-hi/feedback.csv) |

## Qy

**横向误差** · `--lateral-weight`

B 的横向误差为 2.56 → 1.53 → 0.84 mm。对照 D 和 F，区分转向增益与实际修正量。误差变小后，较大的增益也可能只产生很小的修正。

![LQR · Qy · 横向误差](assets/lqr/qy.png)

| Qy | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 2.97 | 2.56 | 0.236 | 10.94 | 0.0212 | 3.552 | [MP4](demo/lqr/qy-lo.mp4) · [轨迹](evidence/lqr/weights/qy-lo/tracking.png) · [误差](evidence/lqr/weights/qy-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/qy-lo/run.json) · [CSV](evidence/lqr/weights/qy-lo/feedback.csv) |
| 75 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 300 | 3.31 | 0.84 | 0.155 | 12.04 | 0.0223 | 4.052 | [MP4](demo/lqr/qy-hi.mp4) · [轨迹](evidence/lqr/weights/qy-hi/tracking.png) · [误差](evidence/lqr/weights/qy-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/qy-hi/run.json) · [CSV](evidence/lqr/weights/qy-hi/feedback.csv) |

## Qθ

**航向误差** · `--heading-weight`

D 中航向反馈增益的初值为 2.74 → 4.48 → 9.90。C 的航向误差为 0.184 → 0.167 → 0.196°。再看 B，车头对齐时车体仍可能偏离参考位置。

![LQR · Qθ · 航向误差](assets/lqr/qh.png)

| Qθ | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 1.76 | 1.63 | 0.184 | 7.02 | 0.0204 | 2.744 | [MP4](demo/lqr/qh-lo.mp4) · [轨迹](evidence/lqr/weights/qh-lo/tracking.png) · [误差](evidence/lqr/weights/qh-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/qh-lo/run.json) · [CSV](evidence/lqr/weights/qh-lo/feedback.csv) |
| 10 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 100 | 3.65 | 1.20 | 0.196 | 13.17 | 0.0307 | 6.728 | [MP4](demo/lqr/qh-hi.mp4) · [轨迹](evidence/lqr/weights/qh-hi/tracking.png) · [误差](evidence/lqr/weights/qh-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/qh-hi/run.json) · [CSV](evidence/lqr/weights/qh-hi/feedback.csv) |

## Rv

**线速度修正** · `--speed-weight`

E 的线速度修正为 18.97 → 9.47 → 3.44 mm/s。和 A 一起看，判断减少速度修正后，纵向误差是否增大。

![LQR · Rv · 线速度修正](assets/lqr/rv.png)

| Rv | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.09 | 2.94 | 1.40 | 0.166 | 18.97 | 0.0197 | 5.382 | [MP4](demo/lqr/rv-lo.mp4) · [轨迹](evidence/lqr/weights/rv-lo/tracking.png) · [误差](evidence/lqr/weights/rv-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/rv-lo/run.json) · [CSV](evidence/lqr/weights/rv-lo/feedback.csv) |
| 0.9 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 9 | 2.52 | 1.53 | 0.158 | 3.44 | 0.0212 | 2.573 | [MP4](demo/lqr/rv-hi.mp4) · [轨迹](evidence/lqr/weights/rv-hi/tracking.png) · [误差](evidence/lqr/weights/rv-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/rv-hi/run.json) · [CSV](evidence/lqr/weights/rv-hi/feedback.csv) |

## Rω

**角速度修正** · `--turn-weight`

B 的横向误差为 0.56 → 1.53 → 4.49 mm。Rω 增大后，看 D 中横向偏差触发的转向增益如何变化。F 只显示修正量，转弯所需的参考角速度已扣除。

![LQR · Rω · 角速度修正](assets/lqr/rw.png)

| Rω | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.055 | 3.19 | 0.56 | 0.139 | 11.68 | 0.0277 | 5.462 | [MP4](demo/lqr/rw-lo.mp4) · [轨迹](evidence/lqr/weights/rw-lo/tracking.png) · [误差](evidence/lqr/weights/rw-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/rw-lo/run.json) · [CSV](evidence/lqr/weights/rw-lo/feedback.csv) |
| 0.55 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 5.5 | 3.12 | 4.49 | 0.389 | 11.49 | 0.0209 | 3.594 | [MP4](demo/lqr/rw-hi.mp4) · [轨迹](evidence/lqr/weights/rw-hi/tracking.png) · [误差](evidence/lqr/weights/rw-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/rw-hi/run.json) · [CSV](evidence/lqr/weights/rw-hi/feedback.csv) |

## R

**同时缩放两项输入代价** · `--effort-scale` · 倍率

两项输入权重同步乘以倍率，Q 保持不变。A 的纵向误差为 1.45 → 2.48 → 3.88 mm，B 的横向误差为 0.77 → 1.53 → 2.90 mm。对照 E、F 看两种修正如何变化。

![LQR · R · 同时缩放两项输入代价](assets/lqr/r.png)

| R | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.25 | 1.45 | 0.77 | 0.108 | 10.32 | 0.0204 | 3.257 | [MP4](demo/lqr/r-lo.mp4) · [轨迹](evidence/lqr/weights/r-lo/tracking.png) · [误差](evidence/lqr/weights/r-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/r-lo/run.json) · [CSV](evidence/lqr/weights/r-lo/feedback.csv) |
| 1 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 4 | 3.88 | 2.90 | 0.287 | 8.15 | 0.0213 | 3.099 | [MP4](demo/lqr/r-hi.mp4) · [轨迹](evidence/lqr/weights/r-hi/tracking.png) · [误差](evidence/lqr/weights/r-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/r-hi/run.json) · [CSV](evidence/lqr/weights/r-hi/feedback.csv) |

## QR

**等比例缩放 Q 和 R** · `--cost-scale` · 倍率

所有代价同乘正数，最优反馈不变。三档在相同时间网格上逐元素比较，增益最大绝对差为 1.19e-13。D 中三条线重合。其余波形来自独立仿真，差异可用来判断重复运行的波动。

![LQR · QR · 等比例缩放 Q 和 R](assets/lqr/qr.png)

| QR | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | 同次运行 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.1 | 3.01 | 1.52 | 0.185 | 11.10 | 0.0220 | 3.768 | [MP4](demo/lqr/qr-lo.mp4) · [轨迹](evidence/lqr/weights/qr-lo/tracking.png) · [误差](evidence/lqr/weights/qr-lo/trajectory_errors.png) · [参数](evidence/lqr/weights/qr-lo/run.json) · [CSV](evidence/lqr/weights/qr-lo/feedback.csv) |
| 1 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [轨迹](evidence/lqr/weights/base/tracking.png) · [误差](evidence/lqr/weights/base/trajectory_errors.png) · [参数](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 10 | 1.71 | 1.49 | 0.160 | 6.85 | 0.0208 | 2.798 | [MP4](demo/lqr/qr-hi.mp4) · [轨迹](evidence/lqr/weights/qr-hi/tracking.png) · [误差](evidence/lqr/weights/qr-hi/trajectory_errors.png) · [参数](evidence/lqr/weights/qr-hi/run.json) · [CSV](evidence/lqr/weights/qr-hi/feedback.csv) |

## 原实验 · LQR · 横向误差权重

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
