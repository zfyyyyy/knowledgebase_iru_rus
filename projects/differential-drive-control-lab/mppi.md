# MPPI · 采样条数与重复运行

用 Nav2 MPPI 的 DiffDrive 模型重复运行同一 S 弯，观察采样条数改变时的实测轨迹和耗时。

[English](mppi.en.md) · [返回项目首页](README.md) · [运行记录](evidence/mppi/summary.json)

## 背景

MPPI 对一批候选控制序列按模型前推、打分，加权更新控制序列。这里改变每轮的 `batch_size`，固定预测步数、路径、速度上限和评分参数。每档独立运行 3 次。

**核心公式**

$$
w_i=\frac{\exp(-J_i/\lambda)}{\sum_j\exp(-J_j/\lambda)}
$$

$$
U_{\mathrm{new}}=U_{\mathrm{nominal}}+\sum_i w_i\varepsilon_i
$$

示意式中 Ji 为候选轨迹代价，wi 为归一化权重，λ 为温度参数，较低代价候选获得较大权重。实际求解由 Nav2 MPPI 插件完成。

## 演示与波形

![MPPI · 采样条数与重复运行的轨迹和波形对照](assets/mppi.png)

**颜色与参数**　蓝色 batch_size = 400 · 绿色 batch_size = 1000 · 橙色 batch_size = 2000。A 图深灰虚线为参考轨迹，同组颜色贯穿各子图。

**怎么看 A–F**

| 子图 | 横轴、纵轴及读法 |
| --- | --- |
| A · XY 位置 | 横纵轴均为 m，实线是 Gazebo 真值位置。离虚线越近，几何跟踪越准。 |
| B · 横向误差 | 横轴为仿真时间 [s]，纵轴为相对最近路径线段的有符号距离 [cm]。沿路径方向左侧为正、右侧为负，绝对值越小越好。 |
| C · 实测前进速度 | 时间 [s]、速度 [m/s]。看起步、巡航和降速，0.30 m/s 是本实验的车速上限。 |
| D · 角速度指令 | 时间 [s]、角速度 [rad/s]。正值向左转，负值向右转，接近 0 表示少转向。快速变化反映较激烈的修正。 |
| E · 航向误差 | 时间 [s]、实际车头方向减去路径切向角 [°]。0° 表示方向一致，正负表示偏转方向。 |
| F · 前进速度指令 | 时间 [s]、指令速度 [m/s]。和 C 对照，观察实测速度对指令的响应。 |

图 B 淡色线代表相同参数另外两次独立运行。每轮固定预测 36 步、每步 0.05 s（共 1.8 s）。

**Gazebo 窗口实录 — batch_size = 1000**

<video src="demo/mppi-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mppi-gazebo-live.png"></video>

[![录像动态预览](demo/previews/mppi-gazebo-live.gif)](demo/mppi-gazebo-live.mp4)

[播放完整录像（MP4）](demo/mppi-gazebo-live.mp4) · [本次配置](evidence/mppi/gazebo-live/run.json) · [本次指标](evidence/mppi/gazebo-live/metrics.json)

录像来自另一次带 GUI 的同参数仿真，网格视图显示实际车体运动。下方回放根据原对照实验保存的位姿绘制。

<video src="demo/mppi-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mppi.png"></video>

[![录像动态预览](demo/previews/mppi-gazebo-replay.gif)](demo/mppi-gazebo-replay.mp4)

[代表参数的 Gazebo 轨迹回放（MP4）](demo/mppi-gazebo-replay.mp4)

## 运行步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。进入目录后逐行执行，一次运行结束后再开始下一次。这里固定为 S 弯、车速上限 0.30 m/s。

```bash
for rep in 1 2 3; do
    ./lab track mppi --path sine --speed 0.30 --batch-size 400 --headless
    ./lab track mppi --path sine --speed 0.30 --batch-size 1000 --headless
    ./lab track mppi --path sine --speed 0.30 --batch-size 2000 --headless
done
```

完成后检查 `metrics.json` 中的 `status` 为 `succeeded`，再打开同一结果目录中的 `tracking.png`。若要开 Gazebo 与 RViz 现场观察，在原目录运行 `./lab watch mppi --batch-size 1000`，按终端提示回车开始。

## 实验结果与排错

| 采样条数 | 到达 | 平均用时 [s] | 横向 RMSE 均值 [mm] | 三次 RMSE 范围 [mm] | 每次证据 |
| ---: | ---: | ---: | ---: | ---: | --- |
| 400 | 3/3 | 22.27 | 11.79 | 11.78–11.83 | [第 1 次](evidence/mppi/400-r1/metrics.json) · [第 2 次](evidence/mppi/400-r2/metrics.json) · [第 3 次](evidence/mppi/400-r3/metrics.json) |
| 1000 | 3/3 | 18.98 | 15.87 | 15.81–15.91 | [第 1 次](evidence/mppi/1000-r1/metrics.json) · [第 2 次](evidence/mppi/1000-r2/metrics.json) · [第 3 次](evidence/mppi/1000-r3/metrics.json) |
| 2000 | 3/3 | 19.71 | 20.87 | 20.79–20.94 | [第 1 次](evidence/mppi/2000-r1/metrics.json) · [第 2 次](evidence/mppi/2000-r2/metrics.json) · [第 3 次](evidence/mppi/2000-r3/metrics.json) |

| 采样条数 | 第 1 次 | 第 2 次 | 第 3 次 |
| ---: | --- | --- | --- |
| 400 | [波形](evidence/mppi/400-r1/tracking.png) · [配置](evidence/mppi/400-r1/controllers.yaml) · [CSV](evidence/mppi/400-r1/tracking.csv) | [波形](evidence/mppi/400-r2/tracking.png) · [配置](evidence/mppi/400-r2/controllers.yaml) · [CSV](evidence/mppi/400-r2/tracking.csv) | [波形](evidence/mppi/400-r3/tracking.png) · [配置](evidence/mppi/400-r3/controllers.yaml) · [CSV](evidence/mppi/400-r3/tracking.csv) |
| 1000 | [波形](evidence/mppi/1000-r1/tracking.png) · [配置](evidence/mppi/1000-r1/controllers.yaml) · [CSV](evidence/mppi/1000-r1/tracking.csv) | [波形](evidence/mppi/1000-r2/tracking.png) · [配置](evidence/mppi/1000-r2/controllers.yaml) · [CSV](evidence/mppi/1000-r2/tracking.csv) | [波形](evidence/mppi/1000-r3/tracking.png) · [配置](evidence/mppi/1000-r3/controllers.yaml) · [CSV](evidence/mppi/1000-r3/tracking.csv) |
| 2000 | [波形](evidence/mppi/2000-r1/tracking.png) · [配置](evidence/mppi/2000-r1/controllers.yaml) · [CSV](evidence/mppi/2000-r1/tracking.csv) | [波形](evidence/mppi/2000-r2/tracking.png) · [配置](evidence/mppi/2000-r2/controllers.yaml) · [CSV](evidence/mppi/2000-r2/tracking.csv) | [波形](evidence/mppi/2000-r3/tracking.png) · [配置](evidence/mppi/2000-r3/controllers.yaml) · [CSV](evidence/mppi/2000-r3/tracking.csv) |

- 图 B 的淡线是同档另外两次重复运行。400 样本组的横向 RMSE 最小，但通过较慢；1000 样本组平均用时最短。2000 样本组在此配置下横向偏差最大。
- 这些曲线同时受到所选控制序列和实际车速影响。本次未记录 MPPI 插件内部每周期计算耗时。表格的运动时间不能用于推算单次计算耗时。

想看算法内部的候选轨迹时，在 RViz 勾选 `MPPI samples`。要重复这张表的实验，保留 `--headless` 和原评分参数。

## 参考资料

- [Nav2 MPPI 源码与说明（Jazzy）](https://github.com/ros-navigation/navigation2/tree/jazzy/nav2_mppi_controller)
