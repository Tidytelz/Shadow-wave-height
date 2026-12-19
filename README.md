# Shadow-wave-height (TIDIVIEWS)

MATLAB tool for estimating significant wave height (Hs) of non-breaking waves from oblique UAV or fixed-camera imagery, using wave-induced shadows. No solar-geometry inputs or ground control points are needed.

## Requirements

MATLAB R2021a or later, Image Processing Toolbox.

## Usage

Keep the `+tidiviews` folder next to the `run_*.m` scripts. Edit the settings at the top of each script, then run:

| Step | Script | Input | Output |

| 1 | `run_setup.m` | Frame folder; pick ROI and horizon | `tidiviews_configs/<name>.json` |
| 2 | `run_heights.m` | Altitude (m), focal length `fy` (px), calibration | `tidiviews_results/<name>/` |
| 3 | `run_validation.m` (optional) | Reference Hs | `validation_log.csv` |

## What you enter

| Step | Required | Optional |

| 1 Setup | Frame folder, config `name`; on screen: ROI centre and two horizon points | ROI size `boxSize` (adjust on screen with Larger/Smaller), `enclosureThreshold` (default 60%), `interval` between checked frames (default 2 s) |
| 2 Heights | UAV `altitude` (m); camera `fy` (px), or `focal_mm` + `sensorHeight_mm`, or `vfov_deg` | `calibration` (`"default"`, `"mira"`, `"manual"` with `k`), `takeoffElevation` and `waterLevel` (m, same datum), `fps`, `tRange` (s), `step`, `hMin`/`hMax` (m) |
| 3 Validation | Reference Hs `refHs` (m) from your own instrument, same time window | `sensorLatLon` for the co-location check, `refLabel` |

Missing required values in step 2 are asked for in a dialog. Type `help tidiviews.<function>` in MATLAB for all options.

Frame names should contain the video time (e.g. `frame00481_t240.000s.jpg`); otherwise 2 frames per second is assumed (`fps=`).

## Method

For each frame, the shadow is segmented in the ROI and its minor axis converted to metres using the horizon-based depression angle, the camera height and `fy`. The raw height is scaled by a factor k, and Hs is the mean of the highest third of the per-frame heights (frame-wise estimator).

**Enclosure** (the percentage of frames in which the shadow sits fully inside the ROI) is reported for each record. Above 60% is recommended; below it, move or resize the ROI.

## Calibration factor k

| Option | k |

| `"default"` | 1 below 2°, 2/3 from 2° to 3.9°, 1/3 above 3.9° (depression angle) |
| `"mira"` | 0.25 above 3.9° (calibrated at Praia de Mira, Portugal; held-out MAPE 14.0%), default otherwise |
| `"manual"` | Your own value, e.g. `k=0.30` |

The default factors are empirical and might require site-specific calibration.

## Citation

Ngene, T. C. et al. (2026).
