# TVLQR · Tuning Q and R

Compare tracking errors, gains and speed corrections across 15 recorded Gazebo runs on the same S-curve, varying five weights and two scale factors.

[简体中文](tvlqr.md) · [Project overview](README.en.md) · [Original logs](evidence/tvlqr/summary.json) · [Weight comparisons](#seven-weight-comparisons)

## Background

TVLQR linearizes at each reference speed and turn rate and computes time-varying gains Kk by backward Riccati recursion. The original experiment keeps Qy = 75 fixed and scales R.

**Key equations**

$$
e_{k+1}\simeq A_ke_k+B_k\delta u_k,\qquad u_k=u_{d,k}-K_ke_k
$$

$$
K_k=(R+B_k^{\mathsf T}P_{k+1}B_k)^{-1}B_k^{\mathsf T}P_{k+1}A_k
$$

$$
R=c_R\mathrm{diag}(0.9,0.55)
$$

Kk changes along the reference. Larger R multipliers put a higher cost on input corrections.

The diagonal entries below are the defaults. The R multiplier scales R alone. The common multiplier scales both Q and R. The terminal matrix is 8Q and scales with Q.

$$
Q_0=\mathrm{diag}(18,75,10),\qquad R_0=\mathrm{diag}(0.9,0.55)
$$

## Seven weight comparisons

[Qx](#qx) · [Qy](#qy) · [Qθ](#q%CE%B8) · [Rv](#rv) · [Rω](#r%CF%89) · [R](#r) · [QR](#qr) · [All results (CSV)](evidence/tvlqr/weights/summary.csv) · [Reference (CSV)](evidence/tvlqr/weights/trajectory.csv)

**Start with Qy and Rω.** Qy penalizes lateral displacement. Rω penalizes corrections to the reference turn rate. Finish with QR to test whether the gain changes when all relative weights stay fixed.

Each plot varies one parameter. Blue solid, green dashed and orange dotted lines show low, default and high settings. The seven comparisons share one default run, giving 15 distinct Gazebo trials. Each row links the recording, plots and logs from the same run. Videos use wall time and plots use simulation time.

**Reading the new plots**　A–C show along-track, lateral and heading errors against the scheduled pose. D shows one gain entry, indexed by control output and error component. E–F show the limited command minus the reference speed and turn rate. Errors and corrections in the tables are RMS values over controller updates. The earlier experiment measures distance to the nearest path segment separately.

All runs use the default R to score the mean input correction cost C. This measures correction size and does not estimate motor energy.

$$
C=\frac{1}{N}\sum_{k=1}^{N}\left(0.9\,\delta v_k^2+0.55\,\delta\omega_k^2\right)
$$

![TVLQR · RMS / C](assets/tvlqr/overview.png)

The last row gives a sense of run-to-run variation. All three settings produce the same gain to numerical precision. Check this spread before interpreting small differences in other rows.

**Reproduce**　In an Ubuntu terminal with the updated lab installed, run the two lines below. Replace the last option and value with the flag and setting from any section. Alternatively, run `./lab menu`, choose the controller, reset defaults and edit one field.

```bash
cd ~/桌面/project/tracking_control_lab
./lab track tvlqr --path sine --speed 0.30 --turn-weight 0.055
```

All runs use Gazebo ground truth and a nominal 50 ms control interval. Each setting ran once, with some simulations running concurrently. Scheduling and sample times vary, so small differences do not establish a ranking.

## Qx

**Along-track error** · `--along-weight`

The initial speed gain on along-track error in D is 1.75 → 4.00 → 8.12. Along-track RMS error in A is 5.06 → 2.38 → 1.41 mm. Check E for the speed correction used to catch up.

![TVLQR · Qx · Along-track error](assets/tvlqr/qx.png)

| Qx | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 3 | 5.06 | 1.05 | 0.257 | 7.71 | 0.0216 | 3.105 | [MP4](demo/tvlqr/qx-lo.mp4) · [XY](evidence/tvlqr/weights/qx-lo/tracking.png) · [Errors](evidence/tvlqr/weights/qx-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qx-lo/run.json) · [CSV](evidence/tvlqr/weights/qx-lo/feedback.csv) |
| 18 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 100 | 1.41 | 1.40 | 0.152 | 11.14 | 0.0193 | 3.176 | [MP4](demo/tvlqr/qx-hi.mp4) · [XY](evidence/tvlqr/weights/qx-hi/tracking.png) · [Errors](evidence/tvlqr/weights/qx-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qx-hi/run.json) · [CSV](evidence/tvlqr/weights/qx-hi/feedback.csv) |

## Qy

**Lateral error** · `--lateral-weight`

Lateral RMS error in B is 2.47 → 1.28 → 0.69 mm. Compare D and F. A larger gain can still give a small correction once the error shrinks.

![TVLQR · Qy · Lateral error](assets/tvlqr/qy.png)

| Qy | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 15 | 3.34 | 2.47 | 0.252 | 12.42 | 0.0216 | 3.965 | [MP4](demo/tvlqr/qy-lo.mp4) · [XY](evidence/tvlqr/weights/qy-lo/tracking.png) · [Errors](evidence/tvlqr/weights/qy-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qy-lo/run.json) · [CSV](evidence/tvlqr/weights/qy-lo/feedback.csv) |
| 75 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 300 | 3.37 | 0.69 | 0.188 | 11.95 | 0.0206 | 3.623 | [MP4](demo/tvlqr/qy-hi.mp4) · [XY](evidence/tvlqr/weights/qy-hi/tracking.png) · [Errors](evidence/tvlqr/weights/qy-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qy-hi/run.json) · [CSV](evidence/tvlqr/weights/qy-hi/feedback.csv) |

## Qθ

**Heading error** · `--heading-weight`

The initial heading gains in D are 1.79 → 3.90 → 9.69. Heading RMS error in C is 0.219 → 0.188 → 0.164°. Check B as well. A robot can point along the route and still be off it.

![TVLQR · Qθ · Heading error](assets/tvlqr/qh.png)

| Qθ | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 2.10 | 1.55 | 0.219 | 7.16 | 0.0204 | 2.742 | [MP4](demo/tvlqr/qh-lo.mp4) · [XY](evidence/tvlqr/weights/qh-lo/tracking.png) · [Errors](evidence/tvlqr/weights/qh-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qh-lo/run.json) · [CSV](evidence/tvlqr/weights/qh-lo/feedback.csv) |
| 10 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 100 | 3.33 | 0.84 | 0.164 | 12.42 | 0.0271 | 5.420 | [MP4](demo/tvlqr/qh-hi.mp4) · [XY](evidence/tvlqr/weights/qh-hi/tracking.png) · [Errors](evidence/tvlqr/weights/qh-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qh-hi/run.json) · [CSV](evidence/tvlqr/weights/qh-hi/feedback.csv) |

## Rv

**Forward speed correction** · `--speed-weight`

Speed correction in E is 17.91 → 8.14 → 3.15 mm/s RMS. Read A alongside it to see whether smaller corrections leave more along-track error.

![TVLQR · Rv · Forward speed correction](assets/tvlqr/rv.png)

| Rv | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.09 | 2.88 | 1.19 | 0.198 | 17.91 | 0.0198 | 5.048 | [MP4](demo/tvlqr/rv-lo.mp4) · [XY](evidence/tvlqr/weights/rv-lo/tracking.png) · [Errors](evidence/tvlqr/weights/rv-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/rv-lo/run.json) · [CSV](evidence/tvlqr/weights/rv-lo/feedback.csv) |
| 0.9 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 9 | 2.60 | 1.42 | 0.178 | 3.15 | 0.0208 | 2.464 | [MP4](demo/tvlqr/rv-hi.mp4) · [XY](evidence/tvlqr/weights/rv-hi/tracking.png) · [Errors](evidence/tvlqr/weights/rv-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/rv-hi/run.json) · [CSV](evidence/tvlqr/weights/rv-hi/feedback.csv) |

## Rω

**Turn rate correction** · `--turn-weight`

Lateral RMS error in B is 0.53 → 1.28 → 3.52 mm. Follow the steering gain in D as Rω increases. F excludes the reference turn rate required by the bend.

![TVLQR · Rω · Turn rate correction](assets/tvlqr/rw.png)

| Rω | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.055 | 3.41 | 0.53 | 0.158 | 12.94 | 0.0278 | 5.745 | [MP4](demo/tvlqr/rw-lo.mp4) · [XY](evidence/tvlqr/weights/rw-lo/tracking.png) · [Errors](evidence/tvlqr/weights/rw-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/rw-lo/run.json) · [CSV](evidence/tvlqr/weights/rw-lo/feedback.csv) |
| 0.55 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 5.5 | 5.66 | 3.52 | 0.518 | 11.55 | 0.0208 | 3.590 | [MP4](demo/tvlqr/rw-hi.mp4) · [XY](evidence/tvlqr/weights/rw-hi/tracking.png) · [Errors](evidence/tvlqr/weights/rw-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/rw-hi/run.json) · [CSV](evidence/tvlqr/weights/rw-hi/feedback.csv) |

## R

**Scale both input penalties** · `--effort-scale` · multiplier

Both input penalties scale together with Q fixed. RMS errors are 1.59 → 2.38 → 4.53 mm along the route and 0.65 → 1.28 → 2.55 mm laterally. Check both correction channels in E and F.

![TVLQR · R · Scale both input penalties](assets/tvlqr/r.png)

| R | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.25 | 1.59 | 0.65 | 0.118 | 10.49 | 0.0201 | 3.217 | [MP4](demo/tvlqr/r-lo.mp4) · [XY](evidence/tvlqr/weights/r-lo/tracking.png) · [Errors](evidence/tvlqr/weights/r-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/r-lo/run.json) · [CSV](evidence/tvlqr/weights/r-lo/feedback.csv) |
| 1 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 4 | 4.53 | 2.55 | 0.339 | 7.70 | 0.0212 | 3.005 | [MP4](demo/tvlqr/r-hi.mp4) · [XY](evidence/tvlqr/weights/r-hi/tracking.png) · [Errors](evidence/tvlqr/weights/r-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/r-hi/run.json) · [CSV](evidence/tvlqr/weights/r-hi/feedback.csv) |

## QR

**Scale Q and R together** · `--cost-scale` · multiplier

Multiplying all costs by a positive constant preserves the optimal gain. The maximum absolute entrywise gain difference from baseline on a common time grid is 1.42e-14. All three lines overlap in D. Differences elsewhere illustrate run-to-run variation.

![TVLQR · QR · Scale Q and R together](assets/tvlqr/qr.png)

| QR | ex (mm) | ey (mm) | eθ (°) | δv (mm/s) | δω (rad/s) | C × 10⁴ | Run files |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.1 | 3.10 | 1.29 | 0.207 | 10.48 | 0.0214 | 3.497 | [MP4](demo/tvlqr/qr-lo.mp4) · [XY](evidence/tvlqr/weights/qr-lo/tracking.png) · [Errors](evidence/tvlqr/weights/qr-lo/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qr-lo/run.json) · [CSV](evidence/tvlqr/weights/qr-lo/feedback.csv) |
| 1 | 2.38 | 1.28 | 0.188 | 8.14 | 0.0204 | 2.885 | [MP4](demo/tvlqr/base.mp4) · [XY](evidence/tvlqr/weights/base/tracking.png) · [Errors](evidence/tvlqr/weights/base/trajectory_errors.png) · [Config](evidence/tvlqr/weights/base/run.json) · [CSV](evidence/tvlqr/weights/base/feedback.csv) |
| 10 | 2.14 | 1.29 | 0.185 | 6.98 | 0.0204 | 2.735 | [MP4](demo/tvlqr/qr-hi.mp4) · [XY](evidence/tvlqr/weights/qr-hi/tracking.png) · [Errors](evidence/tvlqr/weights/qr-hi/trajectory_errors.png) · [Config](evidence/tvlqr/weights/qr-hi/run.json) · [CSV](evidence/tvlqr/weights/qr-hi/feedback.csv) |

## Original experiment · TVLQR · Input penalty and feedback effort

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
