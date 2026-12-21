# Pure Pursuit · Lookahead and corner cutting

Track one S-shaped path with Nav2 Regulated Pure Pursuit and compare how lookahead changes steering and corner cutting.

[简体中文](rpp.md) · [Project overview](README.en.md) · [Run records](evidence/rpp/summary.json)

## Background

Pure Pursuit computes curvature κ from the lookahead point (xL, yL) in the vehicle frame and derives the angular-velocity command ω. These runs use Nav2 Jazzy RPP, which also regulates speed according to path and goal conditions.

**Key equations**

$$
L_d^2=x_L^2+y_L^2,\qquad
\kappa=\frac{2y_L}{x_L^2+y_L^2}
$$

$$
\omega=v\kappa
$$

Ld is the actual distance to the target point, v is forward speed and ω is turn rate. L is the configured lookahead used to select that point.

## Demonstration and waveforms

![Trajectory and waveform comparison for Pure Pursuit · Lookahead and corner cutting](assets/rpp.png)

**Colors and settings** — Blue L = 0.30 m · Green L = 0.60 m · Orange L = 1.20 m. The dark dashed trace in A is the reference path. Each setting uses the same color in all panels.

**How to read A–F**

| Panel | Axes and interpretation |
| --- | --- |
| A · XY position | Both axes in m. Solid lines are Gazebo ground-truth positions. Closer to the dashed reference means more accurate path tracking. |
| B · Cross-track error | Simulation time [s] and signed distance to the nearest path segment [cm]. Positive is left of the path in its forward direction, negative is right. Smaller absolute error is better. |
| C · Measured forward speed | Time [s] and speed [m/s]. Inspect acceleration, cruise and deceleration against the 0.30 m/s limit. |
| D · Commanded turn rate | Time [s] and angular velocity [rad/s]. Positive turns left, negative turns right. Faster changes indicate more abrupt corrections. |
| E · Heading error | Time [s] and the vehicle heading minus the nearest path tangent [deg]. Zero indicates alignment. |
| F · Commanded forward speed | Time [s] and requested speed [m/s]. Compare against C to inspect the speed response. |

The short lookahead corrects direction sooner. The blue trajectory closely follows the reference. The orange curve cuts the bends, reaching nearly 40 cm deviation in panel B.

**Live Gazebo window recording — L = 0.60 m**

<video src="demo/rpp-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp-gazebo-live.png"></video>

[![Animated recording preview](demo/previews/rpp-gazebo-live.gif)](demo/rpp-gazebo-live.mp4)

[Play the full recording (MP4)](demo/rpp-gazebo-live.mp4) · [Run settings](evidence/rpp/gazebo-live/run.json) · [Run metrics](evidence/rpp/gazebo-live/metrics.json)

This video captures a separate GUI-enabled run with the representative settings. The grid view shows the simulated vehicle moving. The replay below uses poses saved during the original comparison.

<video src="demo/rpp-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp.png"></video>

[![Animated recording preview](demo/previews/rpp-gazebo-replay.gif)](demo/rpp-gazebo-replay.mp4)

[Representative Gazebo trajectory replay (MP4)](demo/rpp-gazebo-replay.mp4)

<video src="demo/rpp-rviz.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/rpp-rviz.png"></video>

[![Animated recording preview](demo/previews/rpp-rviz.gif)](demo/rpp-rviz.mp4)

[Live 0.60 m lookahead RViz recording](demo/rpp-rviz.mp4) · [Video preview](demo/previews/rpp-rviz.png) · [Recording configuration](evidence/rpp/rviz-demo/run.json)

## Run the experiment

In Ubuntu, open a terminal at `~/桌面/project/tracking_control_lab`. Run each group in order from the same directory. Let the previous run finish before starting the next one. The comparison keeps the S-shaped route and the 0.30 m/s speed cap fixed.

```bash
./lab track rpp --path sine --speed 0.30 --lookahead 0.3 --headless
./lab track rpp --path sine --speed 0.30 --lookahead 0.6 --headless
./lab track rpp --path sine --speed 0.30 --lookahead 1.2 --headless
```

A completed tracking run reports `status: succeeded` in `metrics.json`. Open `tracking.png` in the same run directory. To watch the simulation in Gazebo and RViz, use `./lab watch rpp --lookahead 0.6` in the same terminal and press Enter when prompted.

## Results and troubleshooting

| Lookahead [m] | Simulated time [s] | Cross-track RMSE [mm] | Peak cross-track error [mm] | Run evidence |
| ---: | ---: | ---: | ---: | --- |
| 0.30 m | 17.28 | 14.04 | 47.27 | [Plot](evidence/rpp/0p3-r1/tracking.png) · [Config](evidence/rpp/0p3-r1/run.json) · [Metrics](evidence/rpp/0p3-r1/metrics.json) |
| 0.60 m | 16.76 | 53.28 | 104.06 | [Plot](evidence/rpp/0p6-r1/tracking.png) · [Config](evidence/rpp/0p6-r1/run.json) · [Metrics](evidence/rpp/0p6-r1/metrics.json) |
| 1.20 m | 15.18 | 210.44 | 399.14 | [Plot](evidence/rpp/1p2-r1/tracking.png) · [Config](evidence/rpp/1p2-r1/run.json) · [Metrics](evidence/rpp/1p2-r1/metrics.json) |

- Panel A shows pronounced corner cutting at 1.20 m. This run reached the goal sooner and deviated from the reference by up to 39.9 cm.
- Panel D shows the stronger turn-rate command with 0.30 m lookahead. The cross-track RMSE was 14.04 mm, compared with 53.28 mm for the 0.60 m baseline.

Track the lookahead point in RViz. If the traces are nearly identical, check the saved `lookahead` value in `run.json` and confirm that the route is `sine`.

## References

- [Nav2 RPP source for Jazzy](https://github.com/ros-navigation/navigation2/tree/jazzy/nav2_regulated_pure_pursuit_controller)
