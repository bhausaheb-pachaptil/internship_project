# internship_project
# Real-Time Traffic Density Estimation from CCTV Video Using YOLOv11

## Project Overview

This project aims to develop an intelligent traffic monitoring system that analyzes CCTV video streams using Deep Learning and Computer Vision techniques. The system detects and tracks vehicles in real time using **YOLOv11** and **ByteTrack**, providing the foundation for future modules such as vehicle counting, traffic density estimation, speed estimation, and adaptive traffic signal control.

Currently, the project implements the following stages:

* Video Input
* Image Enhancement
* Vehicle Detection using YOLOv11
* Multi-Object Tracking using ByteTrack
* Processed Video Generation

Drive Link 
**https://drive.google.com/file/d/1SfCph0_pf86-wUKes2PEr3tH1PDrHN5c/view?usp=sharing**
---

# Objectives

* Improve the quality of CCTV video frames.
* Detect vehicles accurately using YOLOv11.
* Track each vehicle with a unique ID using ByteTrack.
* Generate an annotated output video.
* Build a modular framework for intelligent traffic monitoring.

---

# Technologies Used

| Technology          | Purpose                 |
| ------------------- | ----------------------- |
| Python              | Programming Language    |
| OpenCV              | Video Processing        |
| Ultralytics YOLOv11 | Vehicle Detection       |
| ByteTrack           | Multi-Object Tracking   |
| Google Colab        | Development Environment |
| NumPy               | Numerical Operations    |

---

# Project Structure

```
Traffic_Density/
│
├── input/
│     └── traffic.mp4
│
├── output/
│     └── result.mp4
│
├── models/
│     └── yolo11s.pt
│
├── config.py
├── enhancement.py
├── detector.py
├── tracker.py
├── main.py
│
└── README.md
```

---

# Workflow

```
Input CCTV Video
        │
        ▼
Read Video using OpenCV
        │
        ▼
Image Enhancement
(CLAHE + Denoising)
        │
        ▼
YOLOv11 Vehicle Detection
        │
        ▼
ByteTrack Multi-Object Tracking
        │
        ▼
Output Video with Vehicle IDs
```

---

# Image Enhancement

The preprocessing stage improves the quality of CCTV footage before object detection.

Techniques used:

* Contrast Limited Adaptive Histogram Equalization (CLAHE)
* Noise Reduction

Benefits:

* Improves visibility in low-light videos.
* Enhances object boundaries.
* Increases detection accuracy.

---

# Vehicle Detection

Vehicle detection is performed using the Ultralytics implementation of YOLOv11.

Detected vehicle classes:

* Car
* Motorcycle
* Bus
* Truck

Each detected vehicle is enclosed within a bounding box and assigned a confidence score.

---

# Vehicle Tracking

After detection, ByteTrack assigns a unique tracking ID to every detected vehicle.

Example:

```
Car ID: 5
Car ID: 12
Bus ID: 18
Truck ID: 24
```

Tracking IDs remain consistent across consecutive video frames, allowing the same vehicle to be followed throughout the video.

---

# Output

The processed output video contains:

* Enhanced video frames
* Vehicle bounding boxes
* Vehicle class labels
* Tracking IDs
* Total visible vehicle count per frame

---

# Installation

Install the required libraries:

```bash
pip install ultralytics
pip install opencv-python
pip install supervision
pip install filterpy
pip install lap
```

Or install them together:

```bash
pip install ultralytics supervision filterpy lap opencv-python
```

---

# Running the Project

1. Place the CCTV video inside the `input` folder.
2. Download the YOLOv11 model (`yolo11s.pt`) and place it inside the `models` folder.
3. Update the paths in `config.py` if necessary.
4. Run the main program.

```bash
python main.py
```

For Google Colab, execute each notebook cell sequentially.

---

# Current Features

* Read CCTV video
* Image enhancement
* Vehicle detection
* Vehicle tracking
* Vehicle ID assignment
* Output video generation

---

# Future Work

The following modules will be implemented in the next stages:

* Vehicle Counting
* Lane Detection
* Traffic Density Estimation
* Vehicle Speed Estimation
* Congestion Analysis
* Adaptive Traffic Signal Recommendation
* Real-Time Dashboard
* Data Visualization
* CSV Report Generation

---

# Applications

* Smart City Traffic Monitoring
* Intelligent Transportation Systems (ITS)
* Traffic Surveillance
* Adaptive Traffic Signal Control
* Urban Traffic Analysis
* Vehicle Flow Monitoring

---

# Author

**Bhausaheb Panjabrao Pachpatil**

M.Tech in AI in Signal Processing

COEP Technological University, Pune

---

# License

This project is developed for academic and research purposes.
