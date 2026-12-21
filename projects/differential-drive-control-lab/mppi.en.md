# MPPI · Sample count and repeated runs

Use Nav2 MPPI with the DiffDrive model and compare three repetitions at each sample count on the same S-shaped path.

[简体中文](mppi.md) · [Project overview](README.en.md) · [Run records](evidence/mppi/summary.json)

## Background

MPPI uses its motion model to roll out and score candidate control sequences, then updates the control sequence using weighted samples. This test changes `batch_size` and holds the prediction steps, route, speed cap and critic settings fixed.

**Key equations**

$$
w_i=\frac{\exp(-J_i/\lambda)}{\sum_j\exp(-J_j/\lambda)}
$$

$$
U_{\mathrm{new}}=U_{\mathrm{nominal}}+\sum_i w_i\varepsilon_i
$$

In this schematic, Ji is the candidate cost, wi its normalized weight and λ the temperature. Lower-cost candidates receive greater weight. The actual solver is the Nav2 MPPI plugin.

## Demonstration and waveforms

![Trajectory and waveform comparison for MPPI · Sample count and repeated runs](assets/mppi.png)

**Colors and settings** — Blue batch_size = 400 · Green batch_size = 1000 · Orange batch_size = 2000. The dark dashed trace in A is the reference path. Each setting uses the same color in all panels.

**How to read A–F**

| Panel | Axes and interpretation |
| --- | --- |
| A · XY position | Both axes in m. Solid lines are Gazebo ground-truth positions. Closer to the dashed reference means more accurate path tracking. |
| B · Cross-track error | Simulation time [s] and signed distance to the nearest path segment [cm]. Positive is left of the path in its forward direction, negative is right. Smaller absolute error is better. |
| C · Measured forward speed | Time [s] and speed [m/s]. Inspect acceleration, cruise and deceleration against the 0.30 m/s limit. |
| D · Commanded turn rate | Time [s] and angular velocity [rad/s]. Positive turns left, negative turns right. Faster changes indicate more abrupt corrections. |
| E · Heading error | Time [s] and the vehicle heading minus the nearest path tangent [deg]. Zero indicates alignment. |
| F · Commanded forward speed | Time [s] and requested speed [m/s]. Compare against C to inspect the speed response. |

Faint curves in B represent two additional runs at each setting. Each rollout uses 36 steps of 0.05 s (1.8 s).

**Live Gazebo window recording — batch_size = 1000**

<video src="demo/mppi-gazebo-live.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mppi-gazebo-live.png"></video>

[![Animated recording preview](demo/previews/mppi-gazebo-live.gif)](demo/mppi-gazebo-live.mp4)

[Play the full recording (MP4)](demo/mppi-gazebo-live.mp4) · [Run settings](evidence/mppi/gazebo-live/run.json) · [Run metrics](evidence/mppi/gazebo-live/metrics.json)

This video captures a separate GUI-enabled run with the representative settings. The grid view shows the simulated vehicle moving. The replay below uses poses saved during the original comparison.

<video src="demo/mppi-gazebo-replay.mp4" controls="controls" preload="metadata" width="720" poster="demo/previews/mppi.png"></video>

[![Animated recording preview](demo/previews/mppi-gazebo-replay.gif)](demo/mppi-gazebo-replay.mp4)

[Representative Gazebo trajectory replay (MP4)](demo/mppi-gazebo-replay.mp4)

## Run the experiment

In Ubuntu, open a terminal at `~/桌面/project/tracking_control_lab`. Run each group in order from the same directory. Let the previous run finish before starting the next one. The comparison keeps the S-shaped route and the 0.30 m/s speed cap fixed.

```bash
for rep in 1 2 3; do
    ./lab track mppi --path sine --speed 0.30 --batch-size 400 --headless
    ./lab track mppi --path sine --speed 0.30 --batch-size 1000 --headless
    ./lab track mppi --path sine --speed 0.30 --batch-size 2000 --headless
done
```

A completed tracking run reports `status: succeeded` in `metrics.json`. Open `tracking.png` in the same run directory. To watch the simulation in Gazebo and RViz, use `./lab watch mppi --batch-size 1000` in the same terminal and press Enter when prompted.

## Results and troubleshooting

| Samples per iteration | Completed | Mean run time [s] | Mean cross-track RMSE [mm] | RMSE range over 3 runs [mm] | Evidence by run |
| ---: | ---: | ---: | ---: | ---: | --- |
| 400 | 3/3 | 22.27 | 11.79 | 11.78–11.83 | [Run 1](evidence/mppi/400-r1/metrics.json) · [Run 2](evidence/mppi/400-r2/metrics.json) · [Run 3](evidence/mppi/400-r3/metrics.json) |
| 1000 | 3/3 | 18.98 | 15.87 | 15.81–15.91 | [Run 1](evidence/mppi/1000-r1/metrics.json) · [Run 2](evidence/mppi/1000-r2/metrics.json) · [Run 3](evidence/mppi/1000-r3/metrics.json) |
| 2000 | 3/3 | 19.71 | 20.87 | 20.79–20.94 | [Run 1](evidence/mppi/2000-r1/metrics.json) · [Run 2](evidence/mppi/2000-r2/metrics.json) · [Run 3](evidence/mppi/2000-r3/metrics.json) |

| Samples per iteration | Run 1 | Run 2 | Run 3 |
| ---: | --- | --- | --- |
| 400 | [Plot](evidence/mppi/400-r1/tracking.png) · [Config](evidence/mppi/400-r1/controllers.yaml) · [CSV](evidence/mppi/400-r1/tracking.csv) | [Plot](evidence/mppi/400-r2/tracking.png) · [Config](evidence/mppi/400-r2/controllers.yaml) · [CSV](evidence/mppi/400-r2/tracking.csv) | [Plot](evidence/mppi/400-r3/tracking.png) · [Config](evidence/mppi/400-r3/controllers.yaml) · [CSV](evidence/mppi/400-r3/tracking.csv) |
| 1000 | [Plot](evidence/mppi/1000-r1/tracking.png) · [Config](evidence/mppi/1000-r1/controllers.yaml) · [CSV](evidence/mppi/1000-r1/tracking.csv) | [Plot](evidence/mppi/1000-r2/tracking.png) · [Config](evidence/mppi/1000-r2/controllers.yaml) · [CSV](evidence/mppi/1000-r2/tracking.csv) | [Plot](evidence/mppi/1000-r3/tracking.png) · [Config](evidence/mppi/1000-r3/controllers.yaml) · [CSV](evidence/mppi/1000-r3/tracking.csv) |
| 2000 | [Plot](evidence/mppi/2000-r1/tracking.png) · [Config](evidence/mppi/2000-r1/controllers.yaml) · [CSV](evidence/mppi/2000-r1/tracking.csv) | [Plot](evidence/mppi/2000-r2/tracking.png) · [Config](evidence/mppi/2000-r2/controllers.yaml) · [CSV](evidence/mppi/2000-r2/tracking.csv) | [Plot](evidence/mppi/2000-r3/tracking.png) · [Config](evidence/mppi/2000-r3/controllers.yaml) · [CSV](evidence/mppi/2000-r3/tracking.csv) |

- The faint traces in panel B are the other two runs at each sample count. At 400 samples the robot had the lowest cross-track RMSE and took the longest to reach the goal. The 1000-sample configuration had the shortest mean time. At 2000 samples, this configuration had the largest cross-track deviation.
- The selected control sequences and measured speeds both affect these traces. The table reports driving time. This experiment did not record internal MPPI solve times.

Enable `MPPI samples` in RViz to inspect candidate paths. Preserve `--headless` and the critic configuration when reproducing the batch measurements.

## References

- [Nav2 MPPI source and reference for Jazzy](https://github.com/ros-navigation/navigation2/tree/jazzy/nav2_mppi_controller)
