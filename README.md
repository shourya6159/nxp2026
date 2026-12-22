# NXP Cup India 2026 – Autonomous Medical Response Buggy

\<p align="center">   \<img src="[https://img.shields.io/badge/NXP%20Cup%20India-2026-blue?style=for-the-badge](https://img.shields.io/badge/NXP%20Cup%20India-2026-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Result-National%20Winner-gold?style=for-the-badge](https://img.shields.io/badge/Result-National%20Winner-gold?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/ROS-2-22314E?style=for-the-badge&logo=ros](https://img.shields.io/badge/ROS-2-22314E?style=for-the-badge\&logo=ros)" />   \<img src="[https://img.shields.io/badge/Computer-Vision-green?style=for-the-badge](https://img.shields.io/badge/Computer-Vision-green?style=for-the-badge)" /> \</p>

\<p align="center">   \<b>1st Prize – NXP Cup India 2026 Grand Finale\</b>\<br>   Indian Institute of Technology Guwahati \</p>

An autonomous medical response buggy developed for the **NXP Cup India 2026**, designed to navigate a smart-city environment, detect road boundaries, recognize traffic signs, scan QR codes, avoid obstacles and transport patients to their assigned hospitals.

The project integrates computer vision, ROS 2, LiDAR-based perception, deep learning and autonomous vehicle control to accomplish a complete emergency medical response mission.

---

## 🏆 Achievement

**National Winners – 1st Prize**

NXP Cup India 2026 Grand Finale | 13 November 2026

Representing **Indian Institute of Technology Guwahati**, our team secured first place at the national-level Grand Finale.

**Team Members**

- Atul Raj
- Shourya Sharma
- Swarnava Pramanik
- Navdeep

---

## 🎥 Project Demonstration

[**Watch Our Testing and Demonstration Video**](https://lnkd.in/dgfBi34u)

[**LinkedIn Announcement – Atul Raj**](https://in.linkedin.com/in/hey-its-atul-raj)

---

## 🚑 Problem Statement

The NXP Cup India 2026 challenge focuses on developing an autonomous medical response vehicle capable of operating in a simulated smart city.

The buggy must autonomously:

1. Navigate city roads while maintaining lane discipline.
2. Identify road boundaries and follow the correct path.
3. Recognize directional signboards at intersections.
4. Locate patient buildings and scan their QR codes.
5. Communicate with the Municipality Server to receive hospital assignments.
6. Navigate to the assigned hospital.
7. Verify successful patient delivery using QR identification.
8. Avoid obstacles and complete all missions within the allotted time.
9. Exit the city and complete the bonus parking task.

**Official Problem Statement:**
[NXP-Robotics/NXP_CUP_INDIA_2026](https://github.com/NXP-Robotics/NXP_CUP_INDIA_2026)

---

## 🖥️ Simulation Environment

The project was developed and tested using the NXP B3RB platform and its ROS 2-based simulation environment.



*Reference simulation environment from the official NXP Cup India 2026 repository.*

---

## ⚙️ System Architecture

The autonomous system consists of multiple perception and control modules communicating through ROS 2 topics.

```mermaid
flowchart TD
    A[Camera Sensor] --> B[Edge Vector Detection]
    A --> C[Traffic Sign Recognition]
    A --> D[QR Code Detection]

    B --> E[/edge_vectors]
    C --> F[/sign_board_detection]
    D --> G[/qr_detection]

    H[LiDAR Sensor] --> I[Obstacle Detection]
    I --> J[Parking and Navigation]

    E --> K[ROS 2 Line Follower]
    F --> K
    G --> K
    J --> K

    K --> L[Mission Control]
    L --> M[Municipality Server]
    L --> N[Steering and Speed Commands]
```

### 1. Edge Vector Detection

**File:** `b3rb_ros_edge_vectors.py`

The edge vector detection module processes camera images to identify the black road boundaries and extract geometric vectors representing the left and right edges of the driving lane.

The processing pipeline includes:

- Grayscale conversion of incoming camera frames.
- Inverse binary thresholding to isolate dark road boundaries.
- Region of Interest (ROI) extraction using the bottom 25% of the image.
- Contour detection using OpenCV.
- Endpoint extraction and vector magnitude filtering.
- Distance-based sorting of detected vectors.
- Separation of left and right boundary candidates.
- Selection of the nearest valid vector on each side.

The extracted vectors are published through the ROS 2 `/edge_vectors` topic for downstream steering decisions.

Debug images are also published to:

- `/debug_images/thresh_image`
- `/debug_images/vector_image`

**My Contribution:** I worked on the edge vector detection component, focusing on extracting road boundary vectors from camera input and publishing the resulting geometric information for the autonomous line-following system.

### 2. Traffic Sign Recognition

**File:** `b3rb_ros_object_recog.py`

The traffic sign recognition module uses a YOLO-based object detection model to identify directional signboards.

Key functionality:

- Camera-based signboard detection.
- Green-region filtering to identify potential signboard visibility.
- YOLO-based recognition of directional arrows and building labels.
- Association of building identifiers with their corresponding directions.
- Publishing recognition results through `/sign_board_detection`.

### 3. QR Code Detection

**File:** `b3rb_ros_qr_detector.py`

The QR detection module identifies patient and hospital building identifiers using camera images.

Key functionality:

- QR decoding using Pyzbar and OpenCV.
- Image enhancement using CLAHE.
- Image upscaling for distant QR codes.
- Adaptive thresholding for difficult image conditions.
- Duplicate detection handling and reset logic.
- Filtering of known fake hospital QR codes.

Detected information is published through `/qr_detection`.

### 4. LiDAR-Based Perception and Parking

**Files:**

- `lidar_data_collector.py`
- `train_lidar.py`
- `lidar_parking_model.pth`

The LiDAR module provides distance information for obstacle-related navigation and parking.

The repository also contains a neural network-based parking model trained using collected LiDAR data.

### 5. Autonomous Line Following and Mission Control

**File:** `b3rb_ros_line_follower.py`

The central ROS 2 controller integrates the outputs of the perception modules.

It handles:

- Lane-following decisions using edge vectors.
- Steering and speed control.
- Directional navigation using signboard recognition.
- QR-based patient and hospital identification.
- Municipality Server communication.
- Obstacle avoidance.
- Parking and mission-state transitions.

---

## 🔬 Technologies Used

| Category            | Technologies                      |
| ------------------- | --------------------------------- |
| Robotics Middleware | ROS 2                             |
| Programming         | Python                            |
| Computer Vision     | OpenCV, NumPy                     |
| Object Detection    | YOLO, PyTorch                     |
| QR Recognition      | Pyzbar, OpenCV                    |
| Distance Perception | LiDAR                             |
| Simulation          | Gazebo                            |
| Autonomous Control  | ROS 2 topics, state-based control |
| Hardware Platform   | NXP MR-B3RB                       |

---

## 📁 Repository Structure

```text
nxp2026/
│
├── b3rb_ros_edge_vectors.py
│
├── b3rb_ros_line_follower.py
│
├── b3rb_ros_object_recog.py
│
├── b3rb_ros_qr_detector.py
│
├── lidar_data_collector.py
│
├── train.py
│
├── train_lidar.py
│
├── best.pt
│
├── lidar_parking_model.pth
│
├── __init__.py
│
└── 2586.zip
```

---

## 🛠️ Development Environment

The project was developed using the NXP-provided B3RB software stack.

The recommended environment follows the official competition setup:

- Ubuntu 22.04.5
- ROS 2 Humble
- CogniPilot AIRY
- Gazebo simulation environment
- Python
- OpenCV
- NumPy
- PyTorch
- Ultralytics

For complete installation instructions, dependencies, workspace configuration and simulation setup, refer to the [official NXP Cup India 2026 repository](https://github.com/NXP-Robotics/NXP_CUP_INDIA_2026).

---

## 👥 Team

Developed collaboratively by:

- **Atul Raj**
- **Shourya Sharma**
- **Swarnava Pramanik**
- **Navdeep**

Indian Institute of Technology Guwahati

Special thanks to Robotics Club IITG and the NXP team for their guidance and support throughout the competition.

---

## 🏁 Final Note

From learning ROS and working with simulation environments to testing an autonomous buggy on real hardware, this project was an opportunity to explore the practical challenges of autonomous robotics.

Securing **1st Prize at the NXP Cup India 2026 Grand Finale** was the result of teamwork, continuous experimentation, debugging and iterative development.

