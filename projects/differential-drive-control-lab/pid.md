# 轮速 PID · 加载、饱和与噪声

用同一电机模型比较 P、PI、PID 和滑块上限。读图时同时看轮速、电压和双轮直行偏移。

[English](pid.en.md) · [返回项目首页](README.md) · [结果 CSV](evidence/pid/summary.csv)

## 背景

误差为目标轮速减去测得的轮速。P 根据当前误差算电压，I 积累误差，D 在项目中根据滤波后的轮速变化产生反馈。实际输出限在 ±12 V，模型还做了抗积分饱和。右轮在 1 s 接到 8 rad/s 的目标，6 s 增加 0.60 N·m 负载，左轮无额外负载。单次仿真 12 s，积分步长 1 ms。直行图由两轮速度和无滑移运动学积分得到。

**核心公式**

$$
e(t)=\omega_d(t)-\omega_m(t)
$$

$$
u_{\mathrm{PID}}=K_p e+K_i\int e\,dt-K_d\dot{\omega}_{m,f}
$$

$$
u=\mathrm{clip}(u_{\mathrm{PID}},-12,12)
$$

公式中 e 为目标轮速减去测量轮速，实际电压受到 ±12 V 限制。

## 演示与波形

![无测量噪声时的四组轮速、电压和直行轨迹](assets/pid-quiet.png)

上图无噪声，蓝色 P = (1.4, 0, 0)，绿色 PI = (1.4, 3, 0)，橙色 PID = (1.4, 3, 0.08)，紫色为滑块上限 (8, 15, 0.5)。括号内依次是 Kp、Ki、Kd。

![共同噪声下的三组轮速与控制电压](assets/pid-noise.png)

下图噪声标准差为 0.10 rad/s，蓝色 PI = (1.4, 3, 0)，绿色 PID = (1.4, 3, 0.08)，橙色为上限 (8, 15, 0.5)。

两个对照图均按左上轮速（看超调、稳态误差和 6 s 扰动后的恢复）、右上电压（看 ±12 V 饱和和电压振荡）、左下 XY 直行轨迹（看偏离 y=0 的程度）、右下电压局部放大来读。

[原实验面板截图](assets/pid-panel.png)显示拉满增益时的轮速与电压，右侧保留了 PI 对照。

上图右下角放大起步的 350 ms，虚线显示增益拉满时限幅前的请求。下图右下角放大末段 200 ms 的电压。噪声对照中，三组使用相同的测量噪声标准差和随机种子。

## 调参步骤

在 Ubuntu 的 `~/桌面/project/tracking_control_lab` 打开终端。以下命令可重复运行，每组输出目录会在终端显示。

```bash
./lab pid --headless --gains 1.4 0 0 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0.08 --load 0.6 --noise 0
./lab pid --headless --gains 8 15 0.5 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0 --load 0.6 --noise 0.10
./lab pid --headless --gains 1.4 3 0.08 --load 0.6 --noise 0.10
./lab pid --headless --gains 8 15 0.5 --load 0.6 --noise 0.10
```

也可运行 `./lab pid` 打开滑块。先用 P 组当对照，再加 I，然后只加 D。比较噪声时，把整个面板的噪声调到同一档，再切换参数。三个增益全拉满用于观察边界情况。

## 实验结果与排错

| 工况 | 参数 Kp / Ki / Kd | 超调 | 起步稳定时间 [s] | 末段轮速 MAE [rad/s] | 末段电压标准差 [V] | 数据 |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 无噪声 | 1.4 / 0 / 0 | 0.00% | 未达标 | 2.889 | <0.001 | [P](evidence/pid/p/metrics.json) |
| 无噪声 | 1.4 / 3 / 0 | 9.47% | 0.597 | <0.001 | <0.001 | [PI](evidence/pid/pi/metrics.json) |
| 无噪声 | 1.4 / 3 / 0.08 | 5.10% | 1.201 | <0.001 | <0.001 | [PID](evidence/pid/pid/metrics.json) |
| 无噪声 | 8 / 15 / 0.5 | 1.68% | 0.390 | <0.001 | <0.001 | [滑块上限](evidence/pid/max/metrics.json) |
| 噪声 0.10 rad/s | 1.4 / 3 / 0 | 9.51% | 0.599 | 0.0053 | 0.141 | [PI 加噪声](evidence/pid/pi-noise/metrics.json) |
| 噪声 0.10 rad/s | 1.4 / 3 / 0.08 | 5.24% | 1.202 | 0.0054 | 0.336 | [PID 加噪声](evidence/pid/pid-noise/metrics.json) |
| 噪声 0.10 rad/s | 8 / 15 / 0.5 | 1.97% | 0.394 | 0.0141 | 2.038 | [滑块上限加噪声](evidence/pid/max-noise/metrics.json) |

- 纯 P 的超调为零，加载后却保留约 2.89 rad/s 的末段误差。先看能否进入目标容差带，再评估超调。
- 无噪声时，加入 D 后超调从 9.47% 降到 5.10%，起步稳定时间延长。两项指标要一起读。
- 无噪声的上限组起步请求 64 V，实际电压限在 12 V，起步约有 139 ms 饱和。加入噪声后，这组的末段电压波动约是 PI 的 14.5 倍。
- 看到稳定时间“未达标”时，先检查轮速能否持续进入 8 rad/s 的 ±2% 容差带。看到电压贴住限幅线时，再查增益和负载。

复查时打开同目录中的电机 [时序 CSV](evidence/pid/max/motor.csv) 和 [双轮运动 CSV](evidence/pid/max/drive.csv)。本节指标来自独立的轮速教学模型。Gazebo 各节使用差速速度接口。
