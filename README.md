# 🔫 AstraNaari — Real-Time Weapon Detection System

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green.svg)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Object%20Detection-red.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B.svg)

A real-time weapon detection application that uses a custom-trained YOLOv8 model to identify threats from live camera feeds. Built as a safety & surveillance tool with a Streamlit-based dashboard.

> **Note:** This is a learning project built to understand computer vision pipelines, custom model training, and real-time video processing. Not intended for production deployment.

## 🚀 What It Does

- **Detects weapons** (knives, etc.) in real-time using a custom-trained YOLOv8 model
- **Displays live bounding boxes** with confidence scores overlaid on the camera feed
- **Logs threat alerts** with timestamps and location labels into an alert history
- **Streamlit Dashboard** with live FPS counter, threat status, and alert history tab
- **Threaded Camera Capture** to ensure the UI never freezes during detection

## 📘 What I Learned

This project pushed me well beyond basic tutorials into real production-adjacent challenges:

- **Custom Object Detection:** How to train a YOLO model on a domain-specific dataset (weapon detection), including data annotation and class configuration.
- **Threaded Video Capture:** The camera feed must run on a separate thread from the UI, otherwise the Streamlit UI becomes unresponsive. This was a key architectural lesson in concurrency.
- **Confidence Thresholding:** I learned why raw model predictions are unreliable—you need to tune the confidence threshold carefully to balance false positives (scary false alarms) vs. false negatives (missed detections).
- **Real-time System Design:** Keeping FPS stable while running inference, updating the UI, and logging alerts simultaneously requires careful resource management.

## 🛠️ Tech Stack

- **Detection Model:** YOLOv8 (Ultralytics)
- **Vision Library:** OpenCV (`cv2`) for frame processing and bounding box drawing
- **UI:** Streamlit + `streamlit-option-menu`
- **Camera Capture:** Custom threaded camera class for non-blocking video feeds

## ⚡ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Krispymarty/AstraNaari.git
   cd AstraNaari
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   streamlit run app.py
   ```

4. Toggle the **"Start Camera"** button in the dashboard to begin real-time detection.

## 📁 Project Structure

```
AstraNaari/
├── app.py              # Main Streamlit dashboard UI
├── config.py           # Location and configuration settings
├── train.py            # Model training script
├── detection/          # Weapon detection logic & YOLO wrapper
├── video/              # Threaded camera capture module
├── alert/              # Alert logging utilities
├── utils/              # Shared helper functions
└── assets/             # Static assets
```

---
*Built while learning Computer Vision fundamentals. Feedback and suggestions welcome!*