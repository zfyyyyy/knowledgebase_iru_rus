# Differential-drive control experiments

Compare Pure Pursuit, LQR, TVLQR, MPC, MPPI and MTTP with TVLQR on one S-shaped path. The project preserves the original 24 Gazebo runs and 30 additional LQR / TVLQR trials, seven wheel-speed PID cases and three offline MTTP schedules, together with plots, videos and commands.

[简体中文](README.md) · [Run summary CSV](evidence/gazebo-summary.csv)

## Background

The lab covers wheel-speed feedback, geometric path following and timed trajectory tracking. The Gazebo trials use a two-wheel differential-drive model, an obstacle-free scene, the same route and a 0.30 m/s speed cap. Gazebo pose truth feeds the controller. The PID lesson uses a separate teaching motor model and integrates its wheel rates to obtain the straight-line motion figure. MTTP estimates a timed reference, then TVLQR tracks that reference in Gazebo.

Each section varies one parameter. The MPPI cases have three repetitions per setting. The other Gazebo cases have one run per setting in this batch. Compare settings within a section first. The methods use different speed schedules, initial alignment procedures and goal checks, all of which affect recorded completion time.

## Quick start

The deployed lab uses Ubuntu 24.04.4, ROS 2 Jazzy, Gazebo Sim 8.11.0, Nav2 Jazzy, NumPy, SciPy and Matplotlib. Run the following commands from the **tracking_control_lab source directory** in Ubuntu. The knowledge-base checkout is a separate directory. You can read this entry from Windows.

```bash
cd ~/桌面/project/tracking_control_lab
./lab check
./lab menu
```

Choose a controller and parameter in the menu and click **Run Gazebo**. The same terminal can launch `./lab watch` with the parameters shown in each section. Press Enter to start and press it again at the finish to inspect the plots. Finish an active default-instance experiment in its original terminal before launching another one. The new output directory appears after `Results:` in the terminal.

## Reference trajectory and data

- The S-shaped reference path is about 4.665 m long. In the comparison figures, the dashed line is the reference and the solid traces come from recorded Gazebo poses.
- Cross-track RMSE measures deviation from the geometric path. Scheduled-position RMSE measures position error at the planned time and is available for the timed tracking experiments.
- `run.json` and `controllers.yaml` preserve run settings. `tracking.csv` contains positions, headings, commands and tracking errors. `tracking.png` shows the response in each run.
- Each tracking controller has a live Gazebo window recording and a replay from the saved ground-truth poses. The six supplementary GUI runs all reached the goal. Pure Pursuit also has an RViz window recording.

## Controller experiments

Each lesson includes standard LaTeX math blocks, exact color-to-parameter mappings, and a guide to the axes and curves. GitHub displays the animated GIF previews. In Typora, use the embedded MP4 player controls or Ctrl-click a separate MP4 link.

| Section | Representative settings | Evidence |
| --- | --- | --- |
| [Wheel-speed PID](pid.en.md) | P, PI, PID and maximum slider gains; noise SD of 0 or 0.10 rad/s | 7 cases, speed and voltage waveforms, integrated straight-line motion and panel |
| [Pure Pursuit](rpp.en.md) | 0.30, 0.60 and 1.20 m lookahead | 3 runs, XY and turn-rate plots, [live Gazebo recording](demo/rpp-gazebo-live.mp4) · [live RViz recording](demo/rpp-rviz.mp4) |
| [LQR](lqr.en.md) | Qx, Qy, Qθ, Rv, Rω and two scales | [7 comparisons and 15 recordings](lqr.en.md#seven-weight-comparisons) · [CSV](evidence/lqr/weights/summary.csv) · [Original replay](demo/lqr-gazebo-replay.mp4) |
| [TVLQR](tvlqr.en.md) | Qx, Qy, Qθ, Rv, Rω and two scales | [7 comparisons and 15 recordings](tvlqr.en.md#seven-weight-comparisons) · [CSV](evidence/tvlqr/weights/summary.csv) · [Original replay](demo/tvlqr-gazebo-replay.mp4) |
| [MPC](mpc.en.md) | Prediction horizons of 10, 20 and 30 steps | 3 runs, tracking errors and computation time, [live Gazebo recording](demo/mpc-gazebo-live.mp4) · [trajectory replay](demo/mpc-gazebo-replay.mp4) |
| [MPPI](mppi.en.md) | 400, 1000 and 2000 samples per iteration | 9 runs, repeated trial data and [live Gazebo recording](demo/mppi-gazebo-live.mp4) · [trajectory replay](demo/mppi-gazebo-replay.mp4) |
| [MTTP](mttp.en.md) | Reference wheel-rate caps of 4, 5 and 8 rad/s | 3 offline schedules, 3 Gazebo runs and [live Gazebo recording](demo/mttp-gazebo-live.mp4) · [trajectory replay](demo/mttp-gazebo-replay.mp4) |

## Results and troubleshooting

| Test | Completion criterion | Evidence |
| --- | --- | --- |
| LQR / TVLQR | Tracking succeeded with matching screen capture and feedback log | 30/30 · [LQR](evidence/lqr/weights/summary.csv) · [TVLQR](evidence/tvlqr/weights/summary.csv) |
| Gazebo S-shaped route | Each run reports `succeeded` and writes trajectory and time series | 24 of 24 runs completed. See [results CSV](evidence/gazebo-summary.csv). |
| Offline MTTP | The speed and time references cover the full route | 3 [offline plans](evidence/mttp-offline/summary.json) |
| Motor PID | The run records the reference step, load response and voltage limits | 7 [wheel-speed experiments](evidence/pid/summary.csv) |
| RPP in RViz | The robot reaches the goal and leaves a visible actual path alongside the reference | [Live video](demo/rpp-rviz.mp4) · [Run metrics](evidence/rpp/rviz-demo/metrics.json) |

- **Missing plots.** Use the run directory shown after `Results:` in the terminal. Every run gets a separate directory.
- **Goal reached with a large deviation.** The goal check uses the terminal condition. Inspect the cross-track error plot to locate deviations along the route.
- **Different MPC computation times.** P95 is computed from recorded controller steps. Some runs in this batch were concurrent. Repeat the test under a controlled machine load for timing comparisons. The MPPI tables report driving time.
- **Missing timed-error plot.** The RPP and MPPI runs use geometric reference paths. Use XY, cross-track and heading error for those controllers. The other tracking experiments also use timed references.

## References

- [Runtime environment](evidence/environment.json) · [Nav2 and Gazebo package versions](evidence/rpp/0p6-r1/versions.txt) · [Source file SHA-256 record](evidence/source-sha256.txt)
- [Knowledge-base project template](../../templates/project.md) · [Knowledge-base writing guidelines](../../AGENTS.md)
