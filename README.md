# Face Recognition Attendance System

A Python and OpenCV app I made in August 2025. It recognizes enrolled people from a webcam or a video file and logs their attendance to a daily CSV file and a local SQLite database. You can run it from the command line or from a Tkinter control panel.

## How it works

1. **Detect.** Each frame goes through OpenCV's ResNet-10 SSD face detector (the default) or a Haar cascade. If the SSD model fails while running, the app falls back to Haar.
2. **Align and filter.** Faces are aligned on the eyes with OpenCV's Facemark LBF landmarks. Faces that are blurry, too dark, too bright or too small are skipped, and an overlay counts the skips.
3. **Recognize.** An LBPH recognizer (`opencv-contrib`) trained on the enrolled images predicts a name. The first match is logged straight away, and the same person isn't logged again for 60 seconds. Once a face has been read three times in the same spot, the app goes by the name it got most often in the last five readings.
4. **Log.** Each recognition is appended to `attendance/attendance_YYYYMMDD.csv` and to `attendance/attendance.db`.

Enrolling a person saves face crops under `dataset/<name>/` and retrains the recognizer automatically. The strangers' faces it can keep for review are left out of the training. `dataset/`, `attendance/` and the trained model are ignored by git, so nobody's face ends up in a commit.

## Setup

Python 3.10 or newer with Tkinter is required (the standard installers include it).

```bash
python -m venv .venv
source .venv/bin/activate        # Git Bash on Windows: source .venv/Scripts/activate
pip install -r requirements.txt
```

The LBF landmark model is in the repo. The SSD detector weights (about 10 MB) are not: the app downloads them from OpenCV's model repository the first time the default detector runs, so that first run needs an internet connection. To work offline, use the Haar detector by setting `FACE_DETECTOR=haar`.

## Usage

### Control panel

```bash
python app.py
```

The panel has tabs to enroll people (camera or image files), run attendance, browse history with date and person filters and charts, and review saved unknown faces (assign them to a new or existing person and retrain). It also exports all attendance to one CSV or an XLSX file with a per-person summary. The detector choice and camera index are saved in `ui_settings.json`. The panel defaults to the Haar detector.

### Command line

Enroll a person, then run attendance. Press `q` to quit a camera window.

```bash
# Capture 30 images from camera 0 automatically
python enroll.py --name "Jane Doe" --num-images 30 --camera 0 --auto-snap
# Without --auto-snap, press s to capture each image
# Enroll from image files instead
python enroll.py --name "Jane Doe" --mode images --images "photos/jane/*.jpg"

python run_attendance.py --camera 0
python run_attendance.py --video path/to/video.mp4
```

Useful flags for `run_attendance.py`: `--once-per-day` logs each person at most once a day, `--save-unknown` saves unrecognized faces to `dataset/_unknown/` for review, `--threshold` sets the LBPH confidence cutoff (lower is stricter, default 60), and `--frame-skip N` processes every Nth frame.

Set the detector with an environment variable, for example `export FACE_DETECTOR=haar` (or `set FACE_DETECTOR=haar` in Command Prompt).

## Configuration

`config.py` holds the tuning values: the recognition threshold, frame skip, quality thresholds (blur, exposure, minimum face size), smoothing window and hits required, cooldown in seconds, and whether to draw the overlay.

## Troubleshooting

- `cv2.face` is missing: install `opencv-contrib-python`, not `opencv-python`.
- NumPy or OpenCV import errors on Windows: on Python 3.12 or older, install `numpy==1.26.4` and `opencv-contrib-python==4.7.0.72`.
- `_unknown` is logged as a person: the model was trained by an older version, and enrolling anyone retrains it without that folder.
- Camera not found: try another index (`--camera 1`) or close other apps using the camera.

## Limitations

LBPH is a classical method. It works for a small group enrolled under similar lighting and camera conditions, and it is less accurate than deep-learning face embeddings. At the default threshold it can log a stranger as somebody who's enrolled, so don't rely on it where that matters. The system does no liveness check, so a photo of an enrolled person can be recognized as that person.

## License

[MIT](LICENSE)
