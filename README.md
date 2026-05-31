# Object Detection and Tracking using YOLOv8

## Overview

This project implements real-time object detection and tracking using YOLOv8 and OpenCV. The system can detect multiple objects in a video stream or webcam feed and track them across consecutive frames.

## Features

* Real-time object detection using YOLOv8
* Multi-object tracking
* Supports webcam input
* Supports video file input
* Draws bounding boxes around detected objects
* Tracks objects across frames with unique IDs
* Option to save processed output as a video file

## Technologies Used

* Python
* OpenCV
* YOLOv8 (Ultralytics)
* NumPy

## Project Structure

object_tracker.py  - Main application script

requirements.txt  - Required dependencies

README.md         - Project documentation

## Installation

1. Clone the repository:

```bash
git clone https://github.com/swapna-nair/codealpha_objdetetction.git
cd codealpha_objdetetction
```

2. Create a virtual environment:

```bash
python -m venv venv
```

3. Activate the virtual environment:

Windows:

```bash
.\venv\Scripts\Activate.ps1
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### Run with Webcam

```bash
python object_tracker.py
```

### Run with a Video File

```bash
python object_tracker.py input.mp4
```

### Save Output Video

```bash
python object_tracker.py input.mp4 --output output.mp4
```

## How It Works

1. The YOLOv8 model is loaded using the Ultralytics library.
2. Video frames are captured from a webcam or video file.
3. YOLOv8 detects objects in each frame.
4. The tracking algorithm assigns IDs to detected objects.
5. Bounding boxes and labels are drawn on the frame.
6. The processed frames are displayed or saved as a video.

## Output

The application identifies and tracks objects such as:

* Person
* Car
* Bicycle
* Motorcycle
* Bus
* Truck
* And other objects supported by the YOLOv8 model.

## Future Enhancements

* Object counting
* Speed estimation
* Custom-trained models
* Zone-based monitoring
* Real-time analytics dashboard

## Author

Swapna Nair

## Internship

Submitted as part of the CodeAlpha Internship Program.
