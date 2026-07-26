# Gesture-Controlled Virtual Mouse

A real-time, gesture-based mouse control system built using computer vision — no physical mouse required.

## Overview
This project uses MediaPipe's 21-point hand landmark model to detect hand gestures via webcam and translate them into mouse actions in real time.

## Features
- Cursor movement via hand tracking
- Left click, right click via gesture recognition
- Drag-and-drop support
- Scroll gesture
- Sub-100ms response latency on consumer hardware
- Stable 30 FPS performance across varied lighting conditions

## Tech Stack
- **Python**
- **MediaPipe** — 21-point hand landmark detection
- **OpenCV** — frame capture, pre-processing, and overlay rendering

## How It Works
Custom landmark classification maps specific hand positions and movements to five distinct gesture commands, eliminating the need for physical input peripherals entirely.

## Demo
This project was showcased at Plutonia Exhibition 2025— https://www.linkedin.com/posts/sachutha-j-4a3b21287_python-computervision-mediapipe-ugcPost-7430280389211930624-JV3E?utm_source=share&utm_medium=member_android&rcm=ACoAAE0LbXABfxbYet2-n1t58DaClQUVazyQukg

## Status
Code is currently being refactored and will be re-uploaded here shortly.

## Author
Shalini Devraj
[LinkedIn](https://linkedin.com/in/shalini-devraj)
