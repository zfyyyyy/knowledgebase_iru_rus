# LQR · Lateral error weight

Hold the error model and timed reference fixed, then change the lateral tracking weight Qy.

[简体中文](lqr.md) · [Project overview](README.en.md) · [Run records](evidence/lqr/summary.json)

## Background

LQR solves a discrete Riccati equation for a fixed gain K using a model linearized at the nominal forward speed. The reference input is corrected by feedback from longitudinal, lateral and heading errors. This test changes the second entry of Q.

**Key equations**

$$
e_{k+1}\simeq Ae_k+B\delta u_k,\qquad u_k=u_{d,k}-Ke_k
$$

$$
J=\sum_{k=0}^{\infty}\left(e_k^{\mathsf T}Qe_k+\delta u_k^{\mathsf T}R\delta u_k\right)
$$

$$
Q=\operatorname{diag}(18,Q_y,10),\qquad R=\operatorname{diag}(0.9,0.55)
$$

Q penalizes state errors, R penalizes input corrections, and Qy is the lateral-error weight.

## Demonstration and waveforms

![Trajectory and waveform comparison for LQR · Lateral error weight](assets/lqr.png)

**Colors and settings** — Blue Qy = 15 · Green Qy = 75 · Orange Qy = 300. The dark dashed trace in A is the reference path. Each setting uses the same color in all panels.

**How to read A–F**

| Panel | Axes and interpretation |
| --- | --- |
| A · XY position | Both axes in m. Solid lines are Gazebo ground-truth positions. Closer to the dashed reference means more accurate path tracking. |
| B · Cross-track error | Simulation time [s] and signed distance to the nearest path segment [cm]. Positive is left of the path in its forward direction, negative is right. Smaller absolute error is better. |
| C · Measured forward speed | Time [s] and speed [m/s]. Inspect acceleration, cruise and deceleration against the 0.30 m/s limit. |
| D · Commanded turn rate | Time [s] and angular velocity [rad/s]. Positive turns left, negative turns right. Faster changes indicate more abrupt corrections. |
| E · Scheduled-position error | Reference trajectory time [s] and the magnitude of position error at the scheduled time [cm]. Smaller values mean better timed tracking. |
| F · Commanded forward speed | Time [s] and requested speed [m/s]. Compare against C to inspect the speed response. |

The XY trajectories nearly overlap. Read B and E at their smaller error scales, and inspect D to see how much turn-rate correction is needed.

**Live Gazebo window recording — Qy = 75**

<video src="demo/lqr-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/lqr-gazebo-live.png"></video>

[![Animated recording preview](demo/previews/lqr-gazebo-live.gif)](demo/lqr-gazebo-live.mp4)

[Play the full recording (MP4)](demo/lqr-gazebo-live.mp4) · [Run settings](evidence/lqr/gazebo-live/run.json) · [Run metrics](evidence/lqr/gazebo-live/metrics.json)

This video captures a separate GUI-enabled run with the representative settings. The grid view shows the simulated vehicle moving. The replay below uses poses saved during the original comparison.

<video src="demo/lqr-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/lqr.png"></video>

[![Animated recording preview](demo/previews/lqr-gazebo-replay.gif)](demo/lqr-gazebo-replay.mp4)

[Representative Gazebo trajectory replay (MP4)](demo/lqr-gazebo-replay.mp4)

## Run the experiment

In Ubuntu, open a terminal at `~/桌面/project/tracking_control_lab`. Run each group in order from the same directory. Let the previous run finish before starting the next one. The comparison keeps the S-shaped route and the 0.30 m/s speed cap fixed.

```bash
./lab track lqr --path sine --speed 0.30 --lateral-weight 15 --headless
./lab track lqr --path sine --speed 0.30 --lateral-weight 75 --headless
./lab track lqr --path sine --speed 0.30 --lateral-weight 300 --headless
```

A completed tracking run reports `status: succeeded` in `metrics.json`. Open `tracking.png` in the same run directory. To watch the simulation in Gazebo and RViz, use `./lab watch lqr --lateral-weight 75` in the same terminal and press Enter when prompted.

## Results and troubleshooting

| Lateral weight Qy | Simulated time [s] | Cross-track RMSE [mm] | Peak cross-track error [mm] | Scheduled-position RMSE [mm] | Run evidence |
| ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 19.04 | 2.49 | 5.11 | 3.04 | [Plot](evidence/lqr/15-r1/tracking.png) · [Config](evidence/lqr/15-r1/run.json) · [Metrics](evidence/lqr/15-r1/metrics.json) |
| 75 | 19.04 | 1.51 | 4.80 | 2.51 | [Plot](evidence/lqr/75-r1/tracking.png) · [Config](evidence/lqr/75-r1/run.json) · [Metrics](evidence/lqr/75-r1/metrics.json) |
| 300 | 19.02 | 0.88 | 4.48 | 1.77 | [Plot](evidence/lqr/300-r1/tracking.png) · [Config](evidence/lqr/300-r1/run.json) · [Metrics](evidence/lqr/300-r1/metrics.json) |

- The XY traces in panel A nearly overlap. Panel B reveals how the cross-track RMSE fell from 2.49 mm to 0.88 mm as the weight increased from 15 to 300.
- The scheduled-position RMSE also fell. Peak turn-rate commands remained close, so inspect the waveform as well when discussing how the controller corrected the error.

Use panel E for position error relative to the time schedule. A run's `trajectory_errors.png` also separates longitudinal, lateral and heading error.

## References

- [MIT notes on discrete LQR](https://underactuated.mit.edu/lqr.html)
