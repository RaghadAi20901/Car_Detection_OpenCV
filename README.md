# Car Detection using OpenCV

## Project Overview

This project implements the **Object Recognition** task using the OpenCV library. The program detects cars in a video using a Haar Cascade classifier, draws bounding boxes around each detected vehicle, and saves the processed video as a new output file.

This project was completed as part of an OpenCV assignment in which students were required to select and implement one computer vision task.

---

## Selected Task

Object Recognition

---

## Project Objective

The main objective of this project is to:

- Detect cars from a recorded video.
- Draw bounding boxes around detected vehicles.
- Save the processed video after detection.
- Demonstrate the use of OpenCV for object recognition.

---

## Technologies Used

- Python 3.12
- OpenCV (opencv-contrib-python 4.10.0)
- Haar Cascade Classifier
- Jupyter Notebook

---



## Demo

## Demo

### Input Video

[car.mp4](cars.mp4)

### Output Video

[output.mp4](output.mp4)

The output video contains detected cars highlighted with bounding boxes.

If the repository includes the processed video, it can be viewed directly from GitHub.

---


## Challenges Faced

### 1. Python Environment Conflict

The Jupyter Notebook was using a different Python environment than the one where OpenCV was installed.

**Problem**

```
AttributeError: module 'cv2' has no attribute 'CascadeClassifier'
```

**Solution**

Changed the Jupyter Notebook kernel to the correct Python environment and reinstalled OpenCV.

---

### 2. OpenCV Installation Issue

An incompatible version of OpenCV was initially installed, causing the CascadeClassifier class to be unavailable.

**Solution**

Installed the compatible version:

```bash
pip install opencv-contrib-python==4.10.0.84
```

---



### 4. Video Codec Compatibility

The generated output video could not be opened using QuickTime Player on macOS because of codec compatibility.

**Solution**

Used a compatible video codec and verified that the VideoWriter object was initialized correctly.

---

### 5. VideoWriter Configuration

Some output files were corrupted because the selected codec was not supported.

**Solution**

Tested different codecs until a compatible format was found.

---

## Future Improvements

Possible improvements include:

- Replace Haar Cascade with YOLO for higher detection accuracy.
- Detect multiple object categories.
- Count the number of detected vehicles.
- Perform real-time detection using a webcam.
- Improve detection accuracy under different lighting conditions.

---

## References

This project was developed for educational purposes.

The implementation was inspired by the following open-source project:

https://github.com/rchavezj/OpenCV_Projects

Some ideas and implementation details were adapted and modified to satisfy the assignment requirements.

---
