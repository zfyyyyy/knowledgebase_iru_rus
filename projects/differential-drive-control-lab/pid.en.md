# Wheel-speed PID · Load, saturation and noise

Compare P, PI, PID and the maximum slider gains on the same motor model. Read wheel speed, voltage and the integrated two-wheel motion together.

[简体中文](pid.md) · [Project overview](README.en.md) · [Results CSV](evidence/pid/summary.csv)

## Background

The error is the target wheel speed minus the measured speed. P uses the current error, I accumulates it, and the implementation uses a filtered derivative of wheel speed for D. The model limits the applied voltage to ±12 V and uses anti-windup. A target of 8 rad/s is applied at 1 s, and the right wheel receives an additional 0.60 N·m load at 6 s. Each run lasts 12 s with a 1 ms numerical integration step. The straight-line plot uses no-slip kinematic integration of the two wheel speeds.

**Key equations**

$$
e(t)=\omega_d(t)-\omega_m(t)
$$

$$
u_{\mathrm{PID}}=K_p e+K_i\int e\,dt-K_d\dot{\omega}_{m,f}
$$

$$
u=\mathrm{clip}(u_{\mathrm{PID}},-12,12)
$$

Here e is target wheel speed minus measured wheel speed. Applied voltage is limited to ±12 V.

## Demonstration and waveforms

![Wheel speed, voltage and integrated straight-line motion for four noiseless settings](assets/pid-quiet.png)

Noiseless comparison: blue P = (1.4, 0, 0), green PI = (1.4, 3, 0), orange PID = (1.4, 3, 0.08), purple maximum gains = (8, 15, 0.5). Each tuple lists Kp, Ki, Kd.

![Wheel speed and applied voltage for three settings with shared measurement noise](assets/pid-noise.png)

Noise SD 0.10 rad/s: blue PI = (1.4, 3, 0), green PID = (1.4, 3, 0.08), orange maximum gains = (8, 15, 0.5).

For both figures, top left shows wheel speed (overshoot, steady error, recovery at 6 s), top right shows voltage (saturation and ripple), bottom left shows integrated XY motion (distance from y=0), and bottom right magnifies voltage.

The [saved PID panel](assets/pid-panel.png) displays the maximum-gain run alongside its PI reference. The lower-right panel of the first comparison highlights the first 350 ms after the step. Its dashed trace is the voltage request before clipping. The corresponding panel of the second comparison shows 200 ms near the end. The noise standard deviation and seeds are identical across the three noisy cases.

## Run the experiment

Open a terminal at `~/桌面/project/tracking_control_lab` in Ubuntu. Run the cases below and note the output directory reported by each command.

```bash
./lab pid --headless --gains 1.4 0 0 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0.08 --load 0.6 --noise 0
./lab pid --headless --gains 8 15 0.5 --load 0.6 --noise 0
./lab pid --headless --gains 1.4 3 0 --load 0.6 --noise 0.10
./lab pid --headless --gains 1.4 3 0.08 --load 0.6 --noise 0.10
./lab pid --headless --gains 8 15 0.5 --load 0.6 --noise 0.10
```

For interactive tuning, run `./lab pid`. Pin P as the reference, add integral action, then change only D. Set the same noise level when comparing gains under noise. The maximum slider case illustrates the effect of hard actuator limits.

## Results and troubleshooting

| Condition | Gains Kp / Ki / Kd | Overshoot | Start settling time [s] | Final wheel-rate MAE [rad/s] | Final voltage SD [V] | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| No noise | 1.4 / 0 / 0 | 0.00% | Did not settle | 2.889 | <0.001 | [P](evidence/pid/p/metrics.json) |
| No noise | 1.4 / 3 / 0 | 9.47% | 0.597 | <0.001 | <0.001 | [PI](evidence/pid/pi/metrics.json) |
| No noise | 1.4 / 3 / 0.08 | 5.10% | 1.201 | <0.001 | <0.001 | [PID](evidence/pid/pid/metrics.json) |
| No noise | 8 / 15 / 0.5 | 1.68% | 0.390 | <0.001 | <0.001 | [Max slider gains](evidence/pid/max/metrics.json) |
| Noise 0.10 rad/s | 1.4 / 3 / 0 | 9.51% | 0.599 | 0.0053 | 0.141 | [PI with noise](evidence/pid/pi-noise/metrics.json) |
| Noise 0.10 rad/s | 1.4 / 3 / 0.08 | 5.24% | 1.202 | 0.0054 | 0.336 | [PID with noise](evidence/pid/pid-noise/metrics.json) |
| Noise 0.10 rad/s | 8 / 15 / 0.5 | 1.97% | 0.394 | 0.0141 | 2.038 | [Max gains with noise](evidence/pid/max-noise/metrics.json) |

- P has zero overshoot in the noiseless run, yet leaves about 2.89 rad/s mean absolute error after the load. Check the target tolerance band alongside the overshoot.
- In the noiseless comparison, adding D lowered overshoot from 9.47% to 5.10% and increased the start settling time.
- The noiseless maximum-gain case requested 64 V at startup, applied 12 V and spent about 139 ms at the limit after the step. With noise, the maximum-gain case had about 14.5 times the final voltage standard deviation of the noisy PI case.
- If the response does not settle, check whether it enters and stays within ±2% of 8 rad/s. If applied voltage reaches the limit, check the gains and the load.

The [motor time series](evidence/pid/max/motor.csv) and [integrated motion time series](evidence/pid/max/drive.csv) show the raw results for the maximum-gain case. PID figures here come from the teaching motor model. The Gazebo sections work through the differential-drive velocity interface.
