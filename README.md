# Custom Helmet Detection Using YOLOv8

## Project Overview

This project implements a custom object detection system to identify construction workers wearing helmets and workers without helmets using **YOLOv8**.

The model was trained using transfer learning with a pretrained YOLOv8 Nano model and a publicly available construction site safety dataset.

The objective is to demonstrate how computer vision and deep learning can support workplace safety monitoring.

## Project Objectives

- Detect workers wearing helmets.
- Identify workers without helmets.
- Train a custom object detection model using YOLOv8.
- Evaluate model performance using validation and test datasets.
- Demonstrate detection on images and video footage.

## Dataset

**Dataset:** Construction Site Safety Image Dataset

**Source:** [Kaggle – Construction Site Safety Dataset](https://www.kaggle.com/datasets/snehilsanyal/construction-site-safety-image-dataset-roboflow)

The original dataset contains 10 object classes. For this project, the annotations were filtered to retain two target classes:

| Class ID | Class Name |
|---|---|
| 0 | With_Helmet |
| 1 | Without_Helmet |

### Dataset Split

| Split | Images |
|---|---:|
| Training | 2,605 |
| Validation | 114 |
| Testing | 82 |
| **Total** | **2,801** |

The dataset itself is not included in this repository. Please obtain it from the original Kaggle source and follow the preprocessing steps in the notebook.

## Technology Stack

- Python
- YOLOv8
- Ultralytics
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Kaggle Notebooks
- NVIDIA Tesla T4 GPU

## Model Training

The project uses the pretrained `yolov8n.pt` model with transfer learning.

| Parameter | Configuration |
|---|---|
| Model | YOLOv8 Nano |
| Input Image Size | 640 × 640 |
| Batch Size | 16 |
| Maximum Epochs | 50 |
| Early Stopping Patience | 10 |
| Optimizer | Auto |
| Hardware | NVIDIA Tesla T4 |

Training stopped early at epoch 30, with the best checkpoint from epoch 20.

## Test Results

The trained model was evaluated on a separate test dataset.

| Metric | Overall Result |
|---|---:|
| Precision | 85.03% |
| Recall | 66.93% |
| mAP@50 | 69.14% |
| mAP@50–95 | 35.15% |

## Model Performance Visualizations

### Training Results
![Training Results](results/training_results.png)

### Test Confusion Matrix
![Test Confusion Matrix](results/test_confusion_matrix.png)

### Class-wise Test Performance

| Class | Precision | Recall | mAP@50 | mAP@50–95 |
|---|---:|---:|---:|---:|
| With_Helmet | 96.7% | 80.2% | 88.5% | 48.5% |
| Without_Helmet | 73.3% | 53.7% | 49.8% | 21.8% |

The model performs better at detecting workers wearing helmets than workers without helmets. Improving the detection of workers without helmets is an important opportunity for future development.

## Project Demonstration

An annotated video demonstration generated using the trained model is available here:

[`Helmet Detection Demo`](videos/Helmet_Detection_Demo.mp4)

## Repository Structure

```text
custom-helmet-detection-yolov8/
│
├── notebooks/
│   └── helmet_detection.ipynb
│
├── models/
│   └── best.pt
│
├── results/
│   └── Training and evaluation graphs
│
├── videos/
│   └── Helmet_Detection_Demo.mp4
│
└── README.md
```

## Key Learnings

- Preparing and filtering a custom object detection dataset.
- Working with YOLO annotation formats.
- Applying transfer learning using pretrained YOLOv8 weights.
- Training and evaluating an object detection model.
- Analysing precision, recall and mAP metrics.
- Running inference on images and video footage.
- Packaging an end-to-end computer vision project for GitHub.

## Limitations and Future Improvements

This project is an educational prototype and is not a certified workplace safety monitoring system.

Potential improvements include:

- Increasing the number and diversity of training images.
- Improving detection of workers without helmets.
- Experimenting with larger YOLO models.
- Testing under different lighting conditions and camera angles.
- Evaluating performance on independent real-world construction footage.
- Exploring real-time CCTV integration.

## Author

**John Kennedy**  
AI Business Consultant | Computer Vision & AI Solutions

https://github.com/johnkennedy-ai-consultant

---

*This project was developed as part of practical learning in custom object detection and computer vision.*
