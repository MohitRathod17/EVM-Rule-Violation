# EVM Polling Booth Monitoring System

> Real-time AI-powered surveillance pipeline for electronic voting machine booths — detects unauthorized proximity, voter/officer classification, and fires instant alerts across hundreds of concurrent camera streams.

---

## What It Does

This system continuously monitors live CCTV feeds inside polling booths and automatically detects when a second person approaches a voter at the EVM (Electronic Voting Machine). It classifies every detected person (voter vs. polling officer vs. staff), enforces spatial safety zones around the booth, and fires webhook alerts with annotated frame images — all in real time, across up to hundreds of cameras simultaneously.

**Three alert types fired automatically:**
- **Breach** — unauthorized person enters the EVM proximity zone while a voter is present
- **Vacant** — booth is unattended beyond expected dwell time
- **Max person** — crowd threshold exceeded near a booth

---

## System Architecture

```
Camera CSV (RTSP/RTMP URLs)
        │
        ▼
Async Orchestrator (asyncio + uvloop)
  ├── CSV hot-reload (watchdog + 10-min periodic)
  ├── Cycle-synchronized camera add/remove
  └── Per-camera coroutines (staggered start, exponential backoff)
        │
        ▼
FFmpeg Frame Capture  ── ThreadPoolExecutor (500 workers)
  └── 3 frames sampled per 30 s poll cycle
        │
        ▼
Inference Engine  ── Shared GPU queue, 2 parallel workers
  ├── Booth model    (evm_detection.pt  · YOLO · conf 0.95)
  └── Person model   (yolo11m.pt        · YOLO · conf 0.20, NMS 0.45)
        │
        ▼
Spatial Analytics
  ├── Booth geometry   (ROI expansion · dead zone · proximity radius)
  ├── Person classifier (voter vs officer via aspect ratio, area, head clearance)
  └── Staff masking    (grid-based background learner, 10-frame burn-in)
        │
        ▼
Breach Detection  ── IoU + IoP overlap math · 180 s per-camera cooldown
        │
        ├──▶ Webhook alert   (REST POST, 3 analytics IDs)
        ├──▶ Azure Blob      (annotated alert frame upload)
        └──▶ Structured logs (pipeline.log · alerts.log · debug.log)
```

---

## Key Technical Highlights

### Multi-camera async pipeline
- Scales to hundreds of simultaneous RTSP/RTMP streams using Python `asyncio` + `uvloop`
- Camera tasks are staggered across the poll interval to prevent thundering-herd on the FFmpeg pool
- Hot-reload: cameras can be added/removed by editing the CSV — changes take effect at the next cycle boundary with zero dropped frames

### 3-frame sampling with any-triggers-alert semantics
- Each camera samples 3 frames spread across the 30-second poll window
- If **any** frame triggers a breach condition, the alert fires and per-camera cooldown begins
- Reduces false-negative rate from transient occlusion without flooding alerts

### Voter / officer classification (no training required)
Three geometry features are computed per person detection and must all agree before a label is assigned:
1. **Aspect ratio** — standing voters are taller relative to their width than seated/crouching officers
2. **Area relative to EVM** — voters (standing) occupy a larger pixel area than officers (further back)
3. **Head clearance above EVM top** — voters typically extend higher above the machine than booth officers

If all three features are unavailable or disagree, the system defaults to treating the person as a voter (fail-safe: better to over-alert than miss a breach).

### Spatial zone system
Four concentric zones are computed dynamically around each detected EVM:

| Zone | Purpose |
|---|---|
| EVM raw box | Ground-truth booth boundary from YOLO |
| Expanded ROI | +5% L/R/Top — primary detection zone |
| Dead zone | Central ~35% — suppresses alerts for people directly at the machine (the voter themselves) |
| Proximity radius | ~45% of booth dimension — secondary person proximity check |

### Staff masking
A 40×40 grid background model learns which cells are persistently occupied across the first 60 cycles. Persons whose centroid falls in a learned "staff cell" are suppressed from breach logic — handles stationary booth officers without any manual configuration.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.11+, asyncio, uvloop |
| Computer vision | OpenCV, FFmpeg (via subprocess) |
| Object detection | Ultralytics YOLO (PyTorch), Supervision |
| GPU inference | CUDA, batch size 256, dual-worker queue |
| Storage | Azure Blob Storage (alert frames) |
| Monitoring | Structured file logging (3 separate log streams) |
| Camera management | CSV hot-reload, Watchdog filesystem events |

---

## Configuration (key constants)

```python
POLL_INTERVAL_SEC      = 30      # Seconds between frame grabs per camera
FFMPEG_POOL_WORKERS    = 500     # Max concurrent FFmpeg subprocesses
INFERENCE_WORKERS      = 2       # GPU inference threads
INFERENCE_BATCH_SIZE   = 256     # Frames per GPU batch
BOOTH_CONFIDENCE       = 0.95    # YOLO confidence for EVM detection
PERSON_CONFIDENCE      = 0.20    # YOLO confidence for person detection
COOLDOWN_SECONDS       = 20      # Per-camera post-alert cooldown
ALERT_COOLDOWN_SEC     = 180     # Minimum seconds between alerts per camera
MAX_PERSON_THRESHOLD   = 10      # Crowd alert threshold
```

---

## Running

```bash
# Install dependencies
pip install ultralytics supervision opencv-python pandas watchdog azure-storage-blob uvloop

# Prepare camera list
echo "rtsp://user:pass@192.168.1.10/stream" > indoor1.csv

# Run
python evm.py

# Debug mode (draws ROI, dead-zone, proximity circle on saved frames)
python evm.py --debug
```

The `INPUT_PATH` constant in the script points to `indoor1.csv` by default. It also accepts a **folder path** for offline testing against local video files (`.mp4`, `.flv`, `.avi`, `.mkv`, `.mov`).

---

## Output

```
pipeline.log   — Full operational log (INFO+)
alerts.log     — Alert-only log (filtered)
debug.log      — Verbose debug log (DEBUG+)
alert/         — Saved alert frame images (when SAVE_ALERT_IMAGES = True)
inference/     — Optional per-camera inference output
```

Each webhook POST payload includes camera ID, timestamp, alert type, person count, bounding box coordinates, and the Azure Blob URL of the annotated frame.

---

## Project Status

Production-grade pipeline (v5). Deployed and tested across indoor polling booth environments with live RTSP streams.
