<div align="center">

# Face Filters

![Unity](https://img.shields.io/badge/Unity-2019.2.0f1-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Scripts-239120?style=for-the-badge&logo=csharp&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Unity-5C3EE8?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Desktop%20%7C%20Mobile-lightgrey?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Computer%20Vision-FF6B6B?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)

<br/>

*Real-time face detection, live filters, OCR, and document scanning inside Unity — powered by OpenCV.*

</div>

---

## Overview

A computer vision pipeline built in Unity using the **OpenCV for Unity** plugin. Access the device camera and run multiple real-time processing modes: face detection and tracking, document scanning, marker detection, optical character recognition, and live sketch effects. A hands-on exploration of how CV algorithms can be integrated into interactive applications.

---

## Features

| Module | Description |
|---|---|
| **Face Detection** | Detects and tracks faces in the live camera feed |
| **Face Recognition** | Identifies and labels recognized faces |
| **Face Tracking** | Continuous landmark tracking across frames |
| **Document Scanner** | Detects document edges and perspective-corrects the image |
| **OCR** | Extracts text from camera-captured documents |
| **Marker Detection** | Detects ArUco / fiducial markers |
| **Grayscale / Sketch** | Real-time live sketch and grayscale filter effects |
| **Contour Detection** | Highlights object outlines in the video stream |

---

## Architecture

```mermaid
graph LR
    CAM[Webcam / Device Camera] --> FRAME[Frame Capture<br/>WebcamTexture]
    FRAME --> PROC{Processing Mode}
    PROC --> FACE[Face Detection<br/>& Recognition]
    PROC --> DOC[Document Scanner<br/>+ OCR]
    PROC --> MARK[Marker Detection]
    PROC --> FX[Live Effects<br/>Sketch / Grayscale / Contour]
    FACE --> OUT[Rendered Output<br/>on RawImage]
    DOC --> OUT
    MARK --> OUT
    FX --> OUT
```

---

## How to Open

1. Install **Unity 2019.2.0f1** (via Unity Hub)
2. Clone this repo and open the `FaceFilters` folder as a Unity project
3. Import **OpenCV for Unity** from the Asset Store
4. Open `Assets/Scenes/SampleScene.unity`

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Unity 2019.2.0f1 | Engine & rendering |
| OpenCV for Unity | Computer vision processing |
| C# | All scripting |

---

<div align="center">

Built by [Akhila Susarla](https://github.com/Akhila-Susarla)

</div>
