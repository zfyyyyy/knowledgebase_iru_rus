# TVLQR · Input penalty and feedback effort

Compute time-varying feedback gains along the same scheduled reference and compare three input-penalty settings.

[简体中文](tvlqr.md) · [Project overview](README.en.md) · [Run records](evidence/tvlqr/summary.json)

## Background

TVLQR linearizes at each reference speed and turn rate and computes time-varying gains Kk by backward Riccati recursion. The experiment keeps Qy = 75 fixed and scales R.

**Key equations**

$$
e_{k+1}\simeq A_ke_k+B_k\delta u_k,\qquad u_k=u_{d,k}-K_ke_k
$$

$$
K_k=(R+B_k^{\mathsf T}P_{k+1}B_k)^{-1}B_k^{\mathsf T}P_{k+1}A_k
$$

$$
R=c_R\operatorname{diag}(0.9,0.55)
$$

Kk changes along the reference. Larger R multipliers put a higher cost on input corrections.

## Demonstration and waveforms

![Trajectory and waveform comparison for TVLQR · Input penalty and feedback effort](assets/tvlqr.png)

**Colors and settings** — Blue R × 0.25 · Green R × 1 · Orange R × 4. The dark dashed trace in A is the reference path. Each setting uses the same color in all panels.

**How to read A–F**

| Panel | Axes and interpretation |
| --- | --- |
| A · XY position | Both axes in m. Solid lines are Gazebo ground-truth positions. Closer to the dashed reference means more accurate path tracking. |
| B · Cross-track error | Simulation time [s] and signed distance to the nearest path segment [cm]. Positive is left of the path in its forward direction, negative is right. Smaller absolute error is better. |
| C · Measured forward speed | Time [s] and speed [m/s]. Inspect acceleration, cruise and deceleration against the 0.30 m/s limit. |
| D · Commanded turn rate | Time [s] and angular velocity [rad/s]. Positive turns left, negative turns right. Faster changes indicate more abrupt corrections. |
| E · Scheduled-position error | Reference trajectory time [s] and the magnitude of position error at the scheduled time [cm]. Smaller values mean better timed tracking. |
| F · Commanded forward speed | Time [s] and requested speed [m/s]. Compare against C to inspect the speed response. |

Read B and E alongside D. The blue configuration allows stronger error correction, while orange assigns higher cost to input corrections.

**Live Gazebo window recording — R × 1**

<video src="demo/tvlqr-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/tvlqr-gazebo-live.png"></video>

[![Animated recording preview](demo/previews/tvlqr-gazebo-live.gif)](demo/tvlqr-gazebo-live.mp4)

[Play the full recording (MP4)](demo/tvlqr-gazebo-live.mp4) · [Run settings](evidence/tvlqr/gazebo-live/run.json) · [Run metrics](evidence/tvlqr/gazebo-live/metrics.json)

This video captures a separate GUI-enabled run with the representative settings. The grid view shows the simulated vehicle moving. The replay below uses poses saved during the original comparison.

<video src="demo/tvlqr-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/tvlqr.png"></video>

[![Animated recording preview](demo/previews/tvlqr-gazebo-replay.gif)](demo/tvlqr-gazebo-replay.mp4)

[Representative Gazebo trajectory replay (MP4)](demo/tvlqr-gazebo-replay.mp4)

## Run the experiment

In Ubuntu, open a terminal at `~/桌面/project/tracking_control_lab`. Run each group in order from the same directory. Let the previous run finish before starting the next one. The comparison keeps the S-shaped route and the 0.30 m/s speed cap fixed.

```bash
./lab track tvlqr --path sine --speed 0.30 --effort-scale 0.25 --headless
./lab track tvlqr --path sine --speed 0.30 --effort-scale 1 --headless
./lab track tvlqr --path sine --speed 0.30 --effort-scale 4 --headless
```

A completed tracking run reports `status: succeeded` in `metrics.json`. Open `tracking.png` in the same run directory. To watch the simulation in Gazebo and RViz, use `./lab watch tvlqr --effort-scale 1` in the same terminal and press Enter when prompted.

## Results and troubleshooting

| R multiplier | Simulated time [s] | Cross-track RMSE [mm] | Peak cross-track error [mm] | Scheduled-position RMSE [mm] | Run evidence |
| ---: | ---: | ---: | ---: | ---: | --- |
| 0.25× | 19.00 | 0.64 | 2.18 | 2.37 | [Plot](evidence/tvlqr/0p25-r1/tracking.png) · [Config](evidence/tvlqr/0p25-r1/run.json) · [Metrics](evidence/tvlqr/0p25-r1/metrics.json) |
| 1× | 19.04 | 1.28 | 4.02 | 3.53 | [Plot](evidence/tvlqr/1-r1/tracking.png) · [Config](evidence/tvlqr/1-r1/run.json) · [Metrics](evidence/tvlqr/1-r1/metrics.json) |
| 4× | 19.04 | 2.55 | 7.83 | 4.38 | [Plot](evidence/tvlqr/4-r1/tracking.png) · [Config](evidence/tvlqr/4-r1/run.json) · [Metrics](evidence/tvlqr/4-r1/metrics.json) |

- The cross-track RMSE increased from 0.64 mm to 2.55 mm when the input-penalty multiplier rose from 0.25 to 4.
- Summing the absolute differences between adjacent logged `cmd_w_rad_s` samples yields 3.77, 2.27 and 1.53 rad/s in multiplier order. The peaks in panel D are close. The total variation captures other changes in the waveform and depends on the logging resolution.

Change only the R multiplier during reproduction. A separate comparison with LQR should keep Q, R, the path and reference speed fixed.

## References

- [MIT notes on time-varying LQR](https://underactuated.mit.edu/lqr.html#time-varying-lqr)
