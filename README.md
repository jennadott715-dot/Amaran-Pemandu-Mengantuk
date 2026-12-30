# drowsy-driver-alert-system
Closed-eye and drowsiness alert system using MediaPipe and OpenCV with blink counter,beep alert and CSV log
# Drowsy Driver / Closed-Eye Detection (Project 11)

A real-time closed-eye and drowsiness detection project built in Jupyter Notebook using **MediaPipe FaceLandmarker** (`VIDEO` mode) and **OpenCV**.

## Features
- **Eye Closure Duration (`Closed Duration`):** Tracks continuous closed-eye time in seconds using `time.monotonic()`.
- **Blink Counter (`Blinks`):** Counts short eye closures as blinks.
- **Beep Alert:** Triggers an alert sound on Windows (`winsound.Beep`) with a cooldown when closed-eye duration exceeds `1.5` seconds.
- **CSV Logging (`amaran_log.csv`):** Logs timestamp, closed-eye duration (seconds), and blink count for each drowsiness alert episode.

## Notebook Structure
1. **Cell 1:** Environment setup and camera check.
2. **Cell 2:** Real-time closed-eye detection, blink counter, beep alert, and CSV logging (press `Q` to quit).
3. **Cell 3:** Read and display recorded rows from `amaran_log.csv`.

## Requirements
- Python
- `opencv-python`
- `mediapipe`
-
