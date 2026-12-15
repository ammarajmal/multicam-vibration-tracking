# multicam-vibration-tracking

**Offline multi-camera fiducial tracking for vibration measurement — research library in development.**

A Python library (`shmtrack`) for recovering marker motion from **multi-camera ROS recordings**, built to handle the problems real recordings have: irregular frame timing, clock drift between cameras, and frames where a marker is blurred or hidden. It extends the methods of my PhD work; the code that produced the published results is in [bridge-deck-vibration-vision-analysis](https://github.com/ammarajmal/bridge-deck-vibration-vision-analysis).

<p align="center"><img src="docs/figures/pipeline_status.png" width="760" alt="Pipeline: ROS bags, export and checks, detection, synchronisation implemented; KLT fallback, multi-view fusion, RTS smoothing and analysis planned"></p>

## Status

| Stage | Module | Status |
|---|---|---|
| Read and export ROS1 bags, normalised timestamps | `io/rosbag_reader.py`, `io/export.py`, `scripts/bag_export.py` | ✅ implemented |
| Bag integrity: gaps, frame-rate drift | `integrity/bag_check.py`, `scripts/bag_check.py` | ✅ implemented |
| AprilTag detection + PnP pose per camera | `vision/apriltag_pupil.py`, `vision/pnp_pose.py`, `scripts/detect_baseline.py` | ✅ implemented |
| Clock-drift estimation, resampling, fractional-delay alignment | `sync/drift.py`, `sync/resample.py`, `sync/fractional_delay.py`, `scripts/sync_cameras.py` | ✅ implemented |
| KLT optical-flow fallback for lost tags | `vision/klt_fallback.py` | 🔜 planned |
| Multi-view fusion with a motion-consistency index | `fusion/` | 🔜 planned |
| RTS smoothing | `smoothing/rts.py` | 🔜 planned |
| Displacement, FFT, figures | `analysis/`, `viz/` | 🔜 planned |
| Unit tests | `tests/` | 🔜 planned |

## Install

```bash
git clone https://github.com/ammarajmal/multicam-vibration-tracking.git
cd multicam-vibration-tracking/offline
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
```

Reading bags needs the ROS 1 Python packages (`rosbag`); detection needs `pupil_apriltags`. ROS launch files for recording and replaying three cameras are in `ros/launch/`; design notes are in `docs/`.

## Author

**Ammar Ajmal**, PhD · Robotics Perception & Computer Vision Engineer
[LinkedIn](https://www.linkedin.com/in/ammarajmal) · [Google Scholar](https://scholar.google.com/citations?user=x70zFbcAAAAJ) · [GitHub](https://github.com/ammarajmal)
