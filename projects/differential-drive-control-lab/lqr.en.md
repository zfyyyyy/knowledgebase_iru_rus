# LQR · Tuning Q and R

Compare tracking errors, gains and speed corrections across 15 recorded Gazebo runs on the same S-curve, varying five weights and two scale factors.

[简体中文](lqr.md) · [Project overview](README.en.md) · [Original logs](evidence/lqr/summary.json) · [Weight comparisons](#seven-weight-comparisons)

## Background

LQR solves a discrete Riccati equation for a fixed gain K using a model linearized at the nominal forward speed. The reference input is corrected by feedback from longitudinal, lateral and heading errors. The original test changes the second entry of Q.

**Key equations**

$$
e_{k+1}\simeq Ae_k+B\delta u_k,\qquad u_k=u_{d,k}-Ke_k
$$

$$
J=\sum_{k=0}^{\infty}\left(e_k^{\mathsf T}Qe_k+\delta u_k^{\mathsf T}R\delta u_k\right)
$$

$$
Q=\mathrm{diag}(18,Q_y,10),\qquad R=\mathrm{diag}(0.9,0.55)
$$

Q penalizes state errors, R penalizes input corrections, and Qy is the lateral-error weight.

The diagonal entries below are the defaults. The R multiplier scales R alone. The common multiplier scales both Q and R. The fixed gain uses straight motion at 0.255 m/s.

$$
Q_0=\mathrm{diag}(18,75,10),\qquad R_0=\mathrm{diag}(0.9,0.55)
$$

## Seven weight comparisons

[Qx](#qx) · [Qy](#qy) · [Qθ](#q%CE%B8) · [Rv](#rv) · [Rω](#r%CF%89) · [R](#r) · [QR](#qr) · [All results (CSV)](evidence/lqr/weights/summary.csv) · [Reference (CSV)](evidence/lqr/weights/trajectory.csv)

**Start with Qy and Rω.** Qy penalizes lateral displacement. Rω penalizes corrections to the reference turn rate. Finish with QR to test whether the gain changes when all relative weights stay fixed.

Each plot varies one parameter. Blue solid, green dashed and orange dotted lines show low, default and high settings. The seven comparisons share one default run, giving 15 distinct Gazebo trials. Each row links the recording, plots and logs from the same run. Videos use wall time and plots use simulation time.

**Reading the new plots**　A–C show along-track, lateral and heading errors against the scheduled pose. D shows one gain entry, indexed by control output and error component. E–F show the limited command minus the reference speed and turn rate. Errors and corrections in the tables are RMS values over controller updates. The earlier experiment measures distance to the nearest path segment separately.

All runs use the default R to score the mean input correction cost C. This measures correction size and does not estimate motor energy.

$$
C=\frac{1}{N}\sum_{k=1}^{N}\left(0.9\,\delta v_k^2+0.55\,\delta\omega_k^2\right)
$$

![LQR · RMS / C](assets/lqr/overview.png)

The last row gives a sense of run-to-run variation. All three settings produce the same gain to numerical precision. Check this spread before interpreting small differences in other rows.

**Reproduce**　In an Ubuntu terminal with the updated lab installed, run the two lines below. Replace the last option and value with the flag and setting from any section. Alternatively, run `./lab menu`, choose the controller, reset defaults and edit one field.

```bash
cd ~/桌面/project/tracking_control_lab
./lab track lqr --path sine --speed 0.30 --turn-weight 0.055
```

All runs use Gazebo ground truth and a nominal 50 ms control interval. Each setting ran once, with some simulations running concurrently. Scheduling and sample times vary, so small differences do not establish a ranking.

## Qx

**Along-track error** · `--along-weight`

The initial speed gain on along-track error in D is 1.74 → 4.00 → 8.12. Along-track RMS error in A is 3.79 → 2.48 → 1.38 mm. Check E for the speed correction used to catch up.

![LQR · Qx · Along-track error](assets/lqr/qx.png)

| Qx | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 3 | 3.79 | 1.66 | 0.179 | 6.61 | 0.0223 | 3.131 | [MP4](demo/lqr/qx-lo.mp4) · [XY](evidence/lqr/weights/qx-lo/tracking.png) · [Errors](evidence/lqr/weights/qx-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/qx-lo/run.json) · [CSV](evidence/lqr/weights/qx-lo/feedback.csv) |
| 18 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 100 | 1.38 | 1.43 | 0.150 | 11.08 | 0.0195 | 3.193 | [MP4](demo/lqr/qx-hi.mp4) · [XY](evidence/lqr/weights/qx-hi/tracking.png) · [Errors](evidence/lqr/weights/qx-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/qx-hi/run.json) · [CSV](evidence/lqr/weights/qx-hi/feedback.csv) |

## Qy

**Lateral error** · `--lateral-weight`

Lateral RMS error in B is 2.56 → 1.53 → 0.84 mm. Compare D and F. A larger gain can still give a small correction once the error shrinks.

![LQR · Qy · Lateral error](assets/lqr/qy.png)

| Qy | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 2.97 | 2.56 | 0.236 | 10.94 | 0.0212 | 3.552 | [MP4](demo/lqr/qy-lo.mp4) · [XY](evidence/lqr/weights/qy-lo/tracking.png) · [Errors](evidence/lqr/weights/qy-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/qy-lo/run.json) · [CSV](evidence/lqr/weights/qy-lo/feedback.csv) |
| 75 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 300 | 3.31 | 0.84 | 0.155 | 12.04 | 0.0223 | 4.052 | [MP4](demo/lqr/qy-hi.mp4) · [XY](evidence/lqr/weights/qy-hi/tracking.png) · [Errors](evidence/lqr/weights/qy-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/qy-hi/run.json) · [CSV](evidence/lqr/weights/qy-hi/feedback.csv) |

## Qθ

**Heading error** · `--heading-weight`

The initial heading gains in D are 2.74 → 4.48 → 9.90. Heading RMS error in C is 0.184 → 0.167 → 0.196°. Check B as well. A robot can point along the route and still be off it.

![LQR · Qθ · Heading error](assets/lqr/qh.png)

| Qθ | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 1.76 | 1.63 | 0.184 | 7.02 | 0.0204 | 2.744 | [MP4](demo/lqr/qh-lo.mp4) · [XY](evidence/lqr/weights/qh-lo/tracking.png) · [Errors](evidence/lqr/weights/qh-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/qh-lo/run.json) · [CSV](evidence/lqr/weights/qh-lo/feedback.csv) |
| 10 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 100 | 3.65 | 1.20 | 0.196 | 13.17 | 0.0307 | 6.728 | [MP4](demo/lqr/qh-hi.mp4) · [XY](evidence/lqr/weights/qh-hi/tracking.png) · [Errors](evidence/lqr/weights/qh-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/qh-hi/run.json) · [CSV](evidence/lqr/weights/qh-hi/feedback.csv) |

## Rv

**Forward speed correction** · `--speed-weight`

Speed correction in E is 18.97 → 9.47 → 3.44 mm/s RMS. Read A alongside it to see whether smaller corrections leave more along-track error.

![LQR · Rv · Forward speed correction](assets/lqr/rv.png)

| Rv | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.09 | 2.94 | 1.40 | 0.166 | 18.97 | 0.0197 | 5.382 | [MP4](demo/lqr/rv-lo.mp4) · [XY](evidence/lqr/weights/rv-lo/tracking.png) · [Errors](evidence/lqr/weights/rv-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/rv-lo/run.json) · [CSV](evidence/lqr/weights/rv-lo/feedback.csv) |
| 0.9 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 9 | 2.52 | 1.53 | 0.158 | 3.44 | 0.0212 | 2.573 | [MP4](demo/lqr/rv-hi.mp4) · [XY](evidence/lqr/weights/rv-hi/tracking.png) · [Errors](evidence/lqr/weights/rv-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/rv-hi/run.json) · [CSV](evidence/lqr/weights/rv-hi/feedback.csv) |

## Rω

**Turn rate correction** · `--turn-weight`

Lateral RMS error in B is 0.56 → 1.53 → 4.49 mm. Follow the steering gain in D as Rω increases. F excludes the reference turn rate required by the bend.

![LQR · Rω · Turn rate correction](assets/lqr/rw.png)

| Rω | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.055 | 3.19 | 0.56 | 0.139 | 11.68 | 0.0277 | 5.462 | [MP4](demo/lqr/rw-lo.mp4) · [XY](evidence/lqr/weights/rw-lo/tracking.png) · [Errors](evidence/lqr/weights/rw-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/rw-lo/run.json) · [CSV](evidence/lqr/weights/rw-lo/feedback.csv) |
| 0.55 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 5.5 | 3.12 | 4.49 | 0.389 | 11.49 | 0.0209 | 3.594 | [MP4](demo/lqr/rw-hi.mp4) · [XY](evidence/lqr/weights/rw-hi/tracking.png) · [Errors](evidence/lqr/weights/rw-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/rw-hi/run.json) · [CSV](evidence/lqr/weights/rw-hi/feedback.csv) |

## R

**Scale both input penalties** · `--effort-scale` · multiplier

Both input penalties scale together with Q fixed. RMS errors are 1.45 → 2.48 → 3.88 mm along the route and 0.77 → 1.53 → 2.90 mm laterally. Check both correction channels in E and F.

![LQR · R · Scale both input penalties](assets/lqr/r.png)

| R | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.25 | 1.45 | 0.77 | 0.108 | 10.32 | 0.0204 | 3.257 | [MP4](demo/lqr/r-lo.mp4) · [XY](evidence/lqr/weights/r-lo/tracking.png) · [Errors](evidence/lqr/weights/r-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/r-lo/run.json) · [CSV](evidence/lqr/weights/r-lo/feedback.csv) |
| 1 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 4 | 3.88 | 2.90 | 0.287 | 8.15 | 0.0213 | 3.099 | [MP4](demo/lqr/r-hi.mp4) · [XY](evidence/lqr/weights/r-hi/tracking.png) · [Errors](evidence/lqr/weights/r-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/r-hi/run.json) · [CSV](evidence/lqr/weights/r-hi/feedback.csv) |

## QR

**Scale Q and R together** · `--cost-scale` · multiplier

Multiplying all costs by a positive constant preserves the optimal gain. The maximum absolute entrywise gain difference from baseline on a common time grid is 1.19e-13. All three lines overlap in D. Differences elsewhere illustrate run-to-run variation.

![LQR · QR · Scale Q and R together](assets/lqr/qr.png)

| QR | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.1 | 3.01 | 1.52 | 0.185 | 11.10 | 0.0220 | 3.768 | [MP4](demo/lqr/qr-lo.mp4) · [XY](evidence/lqr/weights/qr-lo/tracking.png) · [Errors](evidence/lqr/weights/qr-lo/trajectory_errors.png) · [Config](evidence/lqr/weights/qr-lo/run.json) · [CSV](evidence/lqr/weights/qr-lo/feedback.csv) |
| 1 | 2.48 | 1.53 | 0.167 | 9.47 | 0.0214 | 3.322 | [MP4](demo/lqr/base.mp4) · [XY](evidence/lqr/weights/base/tracking.png) · [Errors](evidence/lqr/weights/base/trajectory_errors.png) · [Config](evidence/lqr/weights/base/run.json) · [CSV](evidence/lqr/weights/base/feedback.csv) |
| 10 | 1.71 | 1.49 | 0.160 | 6.85 | 0.0208 | 2.798 | [MP4](demo/lqr/qr-hi.mp4) · [XY](evidence/lqr/weights/qr-hi/tracking.png) · [Errors](evidence/lqr/weights/qr-hi/trajectory_errors.png) · [Config](evidence/lqr/weights/qr-hi/run.json) · [CSV](evidence/lqr/weights/qr-hi/feedback.csv) |

## Original experiment · LQR · Lateral error weight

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
