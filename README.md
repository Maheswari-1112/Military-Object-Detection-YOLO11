# Military Object Detection Using YOLO11

## Project Overview

Military Object Detection is a deep learning-based computer vision project developed to detect and identify military-related objects in images and videos using the YOLO11 object detection model.

The project uses the KIIT-MiTA dataset to train and evaluate the object detection model. It also incorporates explainable AI techniques such as SHAP and EigenCAM to explore and interpret model predictions.

## Objectives

- Develop a deep learning model for military-related object detection.
- Train and evaluate a custom YOLO11 model using the KIIT-MiTA dataset.
- Perform object detection on images and videos.
- Explore explainable AI techniques to interpret model predictions.
- Evaluate model performance using standard object detection metrics.

## Technologies Used

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Object Detection Model:** YOLO11
- **Computer Vision Library:** OpenCV
- **Dataset:** KIIT-MiTA
- **Explainable AI:** SHAP, EigenCAM
- **Development Environment:** Google Colab

## Dataset

This project uses the KIIT-MiTA dataset for military object detection.

The dataset is organized into:

- Training dataset
- Validation dataset
- Testing dataset
- YAML configuration file (`KIIT-MiTA.yml`)

The YAML configuration file contains the dataset paths and class information required for model training.

## Model Architecture

YOLO11 is used as the object detection architecture.

The model predicts:
- Object bounding boxes
- Class labels
- Confidence scores

The trained model is used for image and video inference.

## Project Workflow

1. Dataset preparation and organization.
2. Dataset configuration using the YAML file.
3. Loading the YOLO11 model.
4. Model training using the prepared dataset.
5. Model evaluation using object detection metrics.
6. Image and video inference.
7. Explainability analysis using SHAP and EigenCAM.

## Key Features

### 1. Military Object Detection

Uses a trained YOLO11 model to detect and identify military-related objects.

### 2. Image Detection

Performs object detection on individual images and displays predicted bounding boxes, class labels, and confidence scores.

### 3. Video Detection

Applies the trained model to video input for frame-by-frame object detection.

### 4. SHAP Explainability

Uses SHAP (SHapley Additive exPlanations) to help interpret model predictions and understand feature contributions.

### 5. EigenCAM Visualization

Uses EigenCAM to generate visual explanations that highlight image regions influencing model predictions.

## Model Performance

The trained model was evaluated using the following metrics:

| Evaluation Metric | Score |
|---|---:|
| Precision | 77.93% |
| Recall | 62.61% |
| mAP@50 | 69.82% |
| mAP@50–95 | 47.60% |

### Performance Analysis

- **Precision (77.93%):** Measures how many predicted detections are correct.
- **Recall (62.61%):** Measures how many actual objects are detected.
- **mAP@50 (69.82%):** Evaluates detection performance at an Intersection over Union (IoU) threshold of 0.50.
- **mAP@50–95 (47.60%):** Evaluates detection performance across multiple IoU thresholds, from 0.50 to 0.95.

**Key Observation:** High confidence scores do not necessarily mean high mAP. Confidence scores represent the model's certainty about individual predictions, whereas mAP evaluates overall detection performance across confidence thresholds and IoU requirements.

## Project Structure

```text
Military-Object-Detection/
│
├── README.md
├── requirements.txt
├── Military_Object_Detection.ipynb
│
└── screenshots/
    ├── image_detection.png
    ├── video_detection.png
    ├── shap_output.png
    └── eigencam_output.png
```

*Note: This is a suggested structure. Include only the notebook, files, and screenshots that are actually available in your repository. The screenshots folder is optional.*

## Installation

Clone the repository:

```bash
git clone https://github.com/Maheswari-1112/Military-Object-Detection-YOLO11.git

cd Military-Object-Detection-YOLO11

pip install -r requirements.txt
```

Navigate to the project directory:

```bash
cd Military-Object-Detection
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Applications

- Military-related object detection research.
- Computer vision-based image analysis.
- Video-based object detection.
- Explainable AI research.
- Deep learning model evaluation.

## Future Enhancements

- Improve detection performance through dataset expansion and model tuning.
- Explore real-time object detection.
- Optimize model inference speed.
- Improve explainability and visualization techniques.
- Evaluate performance on additional datasets.

  
 ## Project Results and Visualizations

### Object Detection Outputs

 ![Detection Output 1](detection_output_1.png.jpeg)

![Detection Output 2](detection_output_2.png.jpeg)

![Detection Output 3](detection_output_3.png.jpeg)

![Detection Output 4](detection_output_4.png.jpeg)

![Detection Output 5](detection_output_5.png.jpeg)

![Detection Output 6](detection_output_6.png.jpeg)

![Detection Output 7](detection_output_7.png.jpeg)

![Detection Output 8](detection_output_8.png.jpeg)

![Detection Output 9](detection_output_9.png.jpeg)

![Detection Output 10](detection_output_10.png.jpeg)

![Detection Output 11](detection_output_11.png.jpeg)

![Detection Output 12](detection_output_12.png.jpeg)

![Detection Output 13](detection_output_13.png.jpeg)

![Detection Output 14](detection_output_14.png.jpeg)

![Detection Output 15](detection_output_15.png.jpeg)

![Detection Output 16](detection_output_16.png.jpeg)

![Detection Output 17](detection_output_17.png.jpeg)

![Detection Output 18](detection_output_18.png.jpeg)

![Detection Output 19](detection_output_19.png.jpeg)

## Conclusion

This project demonstrates the application of deep learning and computer vision for military-related object detection using YOLO11. It combines image and video detection with explainable AI techniques such as SHAP and EigenCAM to explore model performance and interpretability.

## Author

**Maheswari R**

B.Tech – Artificial Intelligence and Data Science

Interested in Artificial Intelligence, Deep Learning, Computer Vision, and Explainable AI.
