# EyeType — Smart Eye Typing Application

An accessibility-focused desktop application that lets a user compose text through eye-gaze interaction instead of a physical keyboard.

## Project overview

EyeType uses a webcam and MediaPipe Face Landmarker to detect facial landmarks, estimates relative eye position, and maps the gaze position to an on-screen QWERTY keyboard. A key is activated after the user keeps their gaze on it for approximately **1.3 seconds**.

This is an academic prototype demonstrating an alternative human-computer interaction method. It is not a medical or clinical assistive device.

## Features

- Live webcam preview with face-landmark tracking
- Four-direction gaze calibration (left, right, up, down)
- On-screen QWERTY keyboard
- Gaze-based key selection using dwell timing
- Message editing controls: Space, Backspace, Clear and Enter
- Text-to-speech using `pyttsx3`
- Tkinter desktop interface

## Technology stack

- Python
- Tkinter / ttk
- OpenCV
- MediaPipe Tasks (Face Landmarker)
- Pillow
- pyttsx3
- Python standard library

## Repository structure

```text
Smart_Eye_Typing/
├── README.md
└── SmartEyeTypeProj/
    ├── eye_typing.py
    └── face_landmarker.task
```

The MediaPipe model file is included in `SmartEyeTypeProj/` in this repository.

## Requirements

- Python 3.9 or newer (use a Python version supported by the installed MediaPipe release)
- A working webcam
- Adequate, even lighting
- Windows, macOS or Linux desktop session

## Setup and run

Clone the repository:

```bash
git clone https://github.com/Supriya-redd/Smart_Eye_Typing.git
cd Smart_Eye_Typing
```

Create and activate a virtual environment (recommended):

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install opencv-python mediapipe pillow pyttsx3
```

Run the application from the repository root:

```bash
python SmartEyeTypeProj/eye_typing.py
```

## How to use

1. Launch the application and choose **Start / Stop camera**.
2. Keep your face visible in the webcam preview with reasonably even lighting.
3. Choose **Calibrate gaze** and follow the left, right, up and down prompts.
4. Look at a key on the virtual keyboard. The key is highlighted as the gaze position is mapped to the keyboard.
5. Keep your gaze steady on the key for about 1.3 seconds to activate it.
6. Look toward another key to continue typing.
7. Use the editing controls as needed and choose **Speak message** to read the composed text aloud.

## How it works

1. OpenCV captures webcam frames.
2. MediaPipe Face Landmarker detects facial landmarks.
3. Eye landmark coordinates are used to estimate normalized horizontal and vertical eye position.
4. Four-direction calibration establishes gaze reference values.
5. The estimated gaze position is mapped to the nearest virtual keyboard key.
6. A dwell timer activates the selected key after the gaze remains on it long enough.

## Limitations

- Gaze estimates can be affected by webcam quality, lighting, head movement, camera placement and individual differences.
- The current calibration uses four directional samples and a simple coordinate mapping; it may not be accurate for every user or screen.
- This prototype is intended for learning and demonstration, not as a replacement for medically validated assistive technology.
- Camera and speech functionality depend on local device permissions and supported system audio components.

## Possible future improvements

- More robust calibration and gaze smoothing
- Adjustable dwell time and keyboard layouts
- Word prediction and text suggestions
- Better handling of head movement and varying lighting
- Accessibility settings and additional language support

## Author

**Alla Supriya**  
B.Tech, Computer Science and Engineering — GITAM University

## Project links

- [Source code](https://github.com/Supriya-redd/Smart_Eye_Typing)
- [Python entry point](https://github.com/Supriya-redd/Smart_Eye_Typing/blob/main/SmartEyeTypeProj/eye_typing.py)
