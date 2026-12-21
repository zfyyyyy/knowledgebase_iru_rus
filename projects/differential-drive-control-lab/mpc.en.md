# MPC · Prediction horizon and computation time

Compare prediction windows of 0.5, 1.0 and 1.5 s under the same constraints and tracking weights.

[简体中文](mpc.md) · [Project overview](README.en.md) · [Run records](evidence/mpc/summary.json)

## Background

Every 50 ms the controller predicts the motion of the discrete differential-drive error model, optimizes a sequence of linear and angular velocities, and applies its first pair. The experiment holds Qy = 75 and the R multiplier at 1, with limits on speed, turn rate and input changes.

**Key equations**

$$
T_p=NT_s,\qquad T_s=0.05\,\mathrm{s}
$$

$$
\min_U \left(\sum_{i=1}^{N}e_i^{\mathsf T}Q_i e_i+\sum_{i=0}^{N-1}\delta u_i^{\mathsf T}R\delta u_i\right)
$$

$$
u_{\min}\leq u_i\leq u_{\max},\qquad |\Delta u_i|\leq T_s a_{\max}
$$

N is the horizon in steps, Ts the control period and Tp the prediction window. The objective penalizes tracking error and input corrections.

## Demonstration and waveforms

![Trajectory and waveform comparison for MPC · Prediction horizon and computation time](assets/mpc.png)

**Colors and settings** — Blue N = 10 (0.50 s) · Green N = 20 (1.00 s) · Orange N = 30 (1.50 s). The dark dashed trace in A is the reference path. Each setting uses the same color in all panels.

**How to read A–F**

| Panel | Axes and interpretation |
| --- | --- |
| A · XY position | Both axes in m. Solid lines are Gazebo ground-truth positions. Closer to the dashed reference means more accurate path tracking. |
| B · Cross-track error | Simulation time [s] and signed distance to the nearest path segment [cm]. Positive is left of the path in its forward direction, negative is right. Smaller absolute error is better. |
| C · Measured forward speed | Time [s] and speed [m/s]. Inspect acceleration, cruise and deceleration against the 0.30 m/s limit. |
| D · Commanded turn rate | Time [s] and angular velocity [rad/s]. Positive turns left, negative turns right. Faster changes indicate more abrupt corrections. |
| E · Scheduled-position error | Reference trajectory time [s] and the magnitude of position error at the scheduled time [cm]. Smaller values mean better timed tracking. |
| F · Computation time | Computation time [ms] and cumulative distribution. Read the x value at 95% as P95 and compare with the 50 ms control period. |

Read B and E alongside F. The longest horizon yields smaller cross-track RMSE in these runs and a higher computation time.

**Live Gazebo window recording — N = 20**

<video src="demo/mpc-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mpc-gazebo-live.png"></video>

[![Animated recording preview](demo/previews/mpc-gazebo-live.gif)](demo/mpc-gazebo-live.mp4)

[Play the full recording (MP4)](demo/mpc-gazebo-live.mp4) · [Run settings](evidence/mpc/gazebo-live/run.json) · [Run metrics](evidence/mpc/gazebo-live/metrics.json)

This video captures a separate GUI-enabled run with the representative settings. The grid view shows the simulated vehicle moving. The replay below uses poses saved during the original comparison.

<video src="demo/mpc-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mpc.png"></video>

[![Animated recording preview](demo/previews/mpc-gazebo-replay.gif)](demo/mpc-gazebo-replay.mp4)

[Representative Gazebo trajectory replay (MP4)](demo/mpc-gazebo-replay.mp4)

## Run the experiment

In Ubuntu, open a terminal at `~/桌面/project/tracking_control_lab`. Run each group in order from the same directory. Let the previous run finish before starting the next one. The comparison keeps the S-shaped route and the 0.30 m/s speed cap fixed.

```bash
./lab track mpc --path sine --speed 0.30 --horizon 10 --headless
./lab track mpc --path sine --speed 0.30 --horizon 20 --headless
./lab track mpc --path sine --speed 0.30 --horizon 30 --headless
```

A completed tracking run reports `status: succeeded` in `metrics.json`. Open `tracking.png` in the same run directory. To watch the simulation in Gazebo and RViz, use `./lab watch mpc --horizon 20` in the same terminal and press Enter when prompted.

## Results and troubleshooting

| Prediction steps N | Simulated time [s] | Cross-track RMSE [mm] | Peak cross-track error [mm] | Scheduled-position RMSE [mm] | P95 [ms] | Solve failures | Run evidence |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 10 | 19.04 | 2.37 | 5.14 | 3.11 | 2.74 | 0 | [Plot](evidence/mpc/10-r1/tracking.png) · [Config](evidence/mpc/10-r1/run.json) · [Metrics](evidence/mpc/10-r1/metrics.json) |
| 20 | 19.00 | 1.69 | 5.05 | 2.99 | 4.86 | 0 | [Plot](evidence/mpc/20-r1/tracking.png) · [Config](evidence/mpc/20-r1/run.json) · [Metrics](evidence/mpc/20-r1/metrics.json) |
| 30 | 19.04 | 1.48 | 5.10 | 3.94 | 10.14 | 0 | [Plot](evidence/mpc/30-r1/tracking.png) · [Config](evidence/mpc/30-r1/run.json) · [Metrics](evidence/mpc/30-r1/metrics.json) |

- Cross-track RMSE decreased from 2.37 mm to 1.48 mm between the 10- and 30-step runs. The 20-step run had the lowest scheduled-position RMSE in this batch.
- Panel F shows the cumulative distribution of controller computation time. The P95 values were 2.74, 4.86 and 10.14 ms, and all three runs reported zero solve failures. The measurements exclude ROS communication and simulator scheduling.

When the XY plot hides small differences, compare panels B and E. Use `controller_ms.csv` to inspect computation times against the control period.

## References

- [Linear MPC example formulated as a quadratic program](https://osqp.org/docs/examples/mpc.html)
