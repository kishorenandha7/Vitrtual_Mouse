# Vitrtual_Mouse
This Python project implements a virtual mouse controlled by hand gestures using computer vision. It leverages MediaPipe for hand landmark detection and pyautogui for mouse and keyboard automation, allowing gesture-based cursor movement, clicking, scrolling, volume/brightness control, and more

The application features a simple Tkinter GUI to launch the webcam-based controller.
​

Key Features
Cursor Control: Move mouse with palm gesture (VGEST).
​

Clicking: Middle finger (MID) for left-click, index for right-click, two-finger closed for double-click.
​

Drag: Fist gesture to hold and drag.
​

Scrolling: Pinch minor gesture for vertical/horizontal scroll.
​

Media Controls: Pinch major gesture adjusts system volume and brightness.
​

Supports both hands, with dominant hand configurable.
​

Tech Stack
OpenCV (cv2) for video capture and processing.
​

MediaPipe Hands for real-time hand tracking.
​

pyautogui for mouse/keyboard simulation.
​

pycaw for Windows audio control.
​

screenbrightnesscontrol for brightness adjustment.
​

Tkinter and PIL for GUI.
​

Gestures
Gesture	Binary Encoding	Action
FIST	0	Drag/hold mouse button
​
MID (3 fingers)	4	Left click
​
INDEX	8	Right click
​
VGEST (V shape)	33	Move cursor
​
PINCHMINOR	36	Scroll
​
PINCHMAJOR	35	Volume/brightness
​
Gestures are detected via finger states (open/closed) and distances between landmarks.
​

Quick Start
Install dependencies: pip install opencv-python mediapipe pyautogui pycaw screenbrightnesscontrol pillow (pycaw is Windows-specific).
​

Run python Virtual_Mouse.py.
​

Click "Track Mouse" in the GUI to start webcam capture.
​

Position hand in frame; use gestures to control.
​

Note: Requires webcam. Tested on Windows due to pycaw. Disable pyautogui failsafe for full control.
​

Controls and Tuning
Pinch threshold: 0.3 (adjust for sensitivity).
​

Cursor damping reduces jitter for small/large movements.
​

Frame stability: Gestures require 4-5 consistent frames.
​

For issues, check camera access and hand visibility. Exit with Enter key.
​
