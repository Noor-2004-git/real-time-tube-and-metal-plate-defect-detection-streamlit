# Tube and Metal Plate Defect Detection using YOLOv8

## Overview

This project presents an AI-powered industrial quality inspection system capable of detecting defects in both metal plates and cylindrical tubes moving on a conveyor belt. The system utilizes YOLOv8-based object detection and segmentation techniques to identify manufacturing defects in real time.

The project was developed to automate visual inspection processes commonly used in manufacturing industries, reducing manual effort and improving defect detection accuracy.

---

## Features

* Real-time defect detection on conveyor belt videos
* Detection of defects in both metal plates and tubes
* Streamlit-based interactive dashboard
* SQLite database integration for storing detections
* Confidence threshold adjustment
* Live statistics and defect monitoring
* CSV export of detection logs
* Support for uploaded videos and webcam streams

---

## Project Structure

```text
DEFECT_DETECTOR/
│
├── app.py                 # Streamlit application
├── detector.py            # YOLO inference pipeline
├── database.py            # SQLite database operations
├── defects.db             # Detection records database
├── requirements.txt       # Dependencies
│
├── model/
│   └── best.pt           https://drive.google.com/file/d/1f1xwSbLYRiGX9wpSJYtq3JJYMb9LxYKG/view?usp=drive_link
│
│
└── README.md
```

---

## Dataset https://drive.google.com/drive/folders/12uTqf_euy4JmoB3_xzsuM4ZcQiPr1EiX?usp=sharing

The dataset consists of:

### Tube Images

* Normal tubes
* Defective tubes
* Multiple tube arrangements
* Conveyor belt scenarios

### Metal Plate Images

* Normal metal plates
* Defective metal plates
* Surface defects
* Industrial inspection scenes

### Annotation Format

* YOLOv8 Segmentation / OBB annotations
* Annotated using Roboflow

---

## Model

### Architecture

* YOLOv8n
* Oriented Bounding Box (OBB) Detection
* Real-time inference optimized for industrial environments

### Training Parameters

```python
epochs = 100
imgsz = 640
batch = 16
optimizer = AdamW
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd DEFECT_DETECTOR
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Streamlit dashboard:

```bash
streamlit run app.py
```

The application will open in your browser.

---

## Usage

### Video Upload

1. Select "Upload a video file"
2. Upload an MP4, AVI, or MOV file
3. Click Start Detection

### Webcam

1. Select "Use Webcam"
2. Click Start Detection
3. Live detections will appear on screen

---

## Database Logging

Every detection is stored with:

* Timestamp
* Frame Number
* Defect Type
* Confidence Score
* Bounding Box Coordinates

The database is automatically created on startup.

---

## Technologies Used

* Python
* YOLOv8
* OpenCV
* Streamlit
* SQLite
* NumPy
* Pandas
* Roboflow

---

## Results

The system successfully performs:

* Real-time defect localization
* Multi-object inspection
* Conveyor belt monitoring
* Automated quality control

---

## Future Improvements

* Multi-camera support
* Edge deployment using NVIDIA Jetson
* Defect severity classification
* Automated rejection mechanism
* Production line analytics dashboard

---

## Author

Noor Tandon

Computer Engineering 
Thapar Institute of Engineering and Technology

Industrial Defect Detection | Computer Vision | Deep Learning
