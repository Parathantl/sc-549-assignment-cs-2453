# SC-549 Assignment 03 — Player Tracking in Sports Videos

A complete player tracking pipeline for sports videos using computer vision. This project covers player detection, pose estimation, and multi-object tracking using state-of-the-art models.

## Project Structure

```
sc-549-assignment-03/
├── videos/                  # Downloaded sports clips (auto-downloaded by notebooks)
├── outputs/                 # Annotated videos, screenshots, metrics
├── notebooks/
│   ├── 01_player_detection.ipynb      # YOLOv8 detection + model comparison
│   ├── 02_keypoint_detection.ipynb    # Pose estimation (YOLOv8-pose + MediaPipe)
│   └── 03_tracking.ipynb             # Multi-object tracking (ByteTrack)
├── REPORT.md                # Performance comparison, discussion, limitations
├── requirements.txt
└── README.md
```

## Dataset

6 sports video clips (5–10 seconds each) downloaded from YouTube:

| Sport | YouTube Link |
|-------|-------------|
| Cricket | https://www.youtube.com/watch?v=PImGfI5yaVY |
| Tennis | https://youtube.com/shorts/9W43ZOgS1Ds |
| Rugby | https://youtube.com/shorts/8jUc9xHJsiU |
| Football | https://youtube.com/shorts/x45N8Ar-0hA |
| Volleyball | https://youtube.com/shorts/eK7FI26zvFE |
| Netball | https://youtube.com/shorts/v6GorXDAfqA |

Videos are placed in the `videos/` directory as `.mp4` files named by sport.

## Setup

### Local (Mac/Linux)

```bash
# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook notebooks/
```

### Google Colab

Each notebook auto-detects Colab and installs dependencies. Simply upload the notebooks to Colab and run all cells.

## Notebooks

### 01 — Player Detection (`01_player_detection.ipynb`)
- Loads 6 sports clips (5–10s each) from the `videos/` folder
- Runs YOLOv8n and YOLOv8s person detection
- Compares models on inference time, detection count, and confidence
- Computes precision/recall with manual annotations
- Saves annotated frames to `outputs/`

### 02 — Keypoint Detection (`02_keypoint_detection.ipynb`)
- Runs YOLOv8n-pose for 17 COCO keypoint estimation
- Runs MediaPipe Pose for 33-landmark estimation
- Side-by-side visual comparison of both approaches
- Discusses tradeoffs between the two methods
- Saves annotated pose frames to `outputs/`

### 03 — Player Tracking (`03_tracking.ipynb`)
- Uses YOLOv8 `model.track()` with ByteTrack tracker
- Assigns persistent player IDs across frames
- Visualizes tracking with colored trails/trajectories
- Analyzes track continuity through occlusions
- Computes tracking metrics (track length, ID switches, fragmentation)
- Saves annotated tracking videos to `outputs/`

## Report

See **[REPORT.md](REPORT.md)** for:
- Performance comparison of models (accuracy, precision, recall, loss curve discussion)
- Discussion on model performance and limitations
- Possible improvements

## Models Used

| Model | Task | Keypoints | Speed |
|-------|------|-----------|-------|
| YOLOv8n | Detection | — | Fastest |
| YOLOv8s | Detection | — | Fast |
| YOLOv8n-pose | Pose | 17 (COCO) | Fast |
| MediaPipe Pose | Pose | 33 (BlazePose) | CPU-friendly |
| ByteTrack | Tracking | — | Real-time |

## Requirements

- Python 3.8+
- See `requirements.txt` for full dependency list
- `yt-dlp` for downloading sample videos
- GPU recommended but not required (CPU works for all notebooks)

## Outputs

After running all notebooks, the `outputs/` directory will contain:
- `detection_*.png` — Annotated detection frames per sport
- `model_comparison.png` — YOLOv8n vs YOLOv8s comparison charts
- `precision_recall.png` — Precision/recall evaluation
- `pose_yolo_*.png` — YOLOv8-pose annotated frames
- `pose_mediapipe_*.png` — MediaPipe annotated crops
- `pose_comparison_*.png` — Side-by-side pose comparisons
- `tracking_*.mp4` — Annotated tracking videos
- `tracking_*.png` — Tracking visualization snapshots
- `track_timeline_*.png` — Track continuity timelines
- `tracking_metrics_*.png` — Tracking quality metrics
