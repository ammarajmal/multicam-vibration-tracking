# Offline Multi-Camera Fiducial Tracking for Vibration Measurement

A Python research library (`shmtrack`) and ROS tooling for recovering 3-D displacement and vibration from **multi-camera recordings** of AprilTag markers. It handles the problems seen in real recordings: dropped or irregular frames, motion blur, and tags lost for a few frames.

**Status:** research code. The library and tests are implemented. The method is an extension of the PhD work and is not the code that produced the published results; see [bridge-deck-vibration-vision-analysis](https://github.com/ammarajmal/bridge-deck-vibration-vision-analysis) for that.

## What it does

| Stage | Module | Method |
|---|---|---|
| Ingest | `io/`, `integrity/` | Export ROS1 bags to frames with normalised timestamps; check bags for gaps and frame-rate drift |
| Detect | `vision/` | AprilTag detection (`pupil_apriltags`) + PnP pose; KLT optical-flow fallback when a tag is blurred or occluded |
| Synchronise | `sync/` | Per-camera clock-drift estimation, resampling to a common time base, fractional-delay alignment |
| Fuse | `fusion/` | Multi-view pose fusion with per-observation confidence; a **Motion Consistency Index (MCI)** rejects physically implausible pose updates |
| Smooth | `smoothing/` | Rauch–Tung–Striebel (RTS) smoother |
| Analyse | `analysis/`, `viz/` | World-frame displacement, FFT/spectral analysis, publication figures |

Experiments are YAML-configured (`experiments/configs/`: static jitter, motion-blur/dropout stress test, wind-tunnel run) and run with `experiments/runner.py`.

## Install and test

```bash
git clone https://github.com/ammarajmal/multicam-vibration-tracking.git
cd multicam-vibration-tracking/offline
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
pytest -q          # resampling, rosbag I/O, RTS, fractional delay, MCI
```

ROS (Noetic) launch files for recording and replaying three cameras are in `ros/launch/`. Further documentation: `docs/pipeline_overview.md`, `docs/synchronization.md`, `docs/calibration.md`, `docs/data_schema.md`.

## Hardware used

3 × Sony RX10 IV (nominal 60 fps) via capture cards, recorded with ROS Noetic. Raw data is not included.

## Related publication

A. Ajmal, J. Won, C. Shim, "Camera-Based Vibration Measurement of a Wind-Tunnel Bridge-Deck Model: Acquisition Performance and Spectral Characterization," *Sensors*, 2026. [doi:10.3390/s26237647](https://doi.org/10.3390/s26237647)

## Author

**Ammar Ajmal**, PhD (Chung-Ang University, Seoul), Robotics Perception & Computer Vision Engineer
[LinkedIn](https://www.linkedin.com/in/ammarajmal) · [Google Scholar](https://scholar.google.com/citations?user=x70zFbcAAAAJ) · [GitHub](https://github.com/ammarajmal)
