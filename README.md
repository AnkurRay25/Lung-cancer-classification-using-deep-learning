# Lung Cancer Classification Using Deep Learning and Graph Neural Networks

> An AI-driven medical imaging framework for automated lung cancer classification from chest CT scan images using image enhancement, transfer learning, and graph neural networks.

---

## Overview

Lung cancer remains one of the leading causes of cancer-related deaths worldwide. Early and accurate diagnosis is essential for improving patient outcomes and reducing mortality rates.

This project presents an intelligent computer-aided diagnostic (CAD) system that leverages Deep Learning and Graph Neural Networks (GNNs) for automated lung cancer classification from chest CT scan images. The framework integrates image preprocessing, enhancement techniques, transfer learning, and graph-based learning to improve classification performance across multiple lung cancer categories.

---

## Research Objectives

* Develop an automated lung cancer classification system using chest CT scan images.
* Investigate the effectiveness of image enhancement techniques in medical image analysis.
* Evaluate transfer learning models for cancer classification.
* Explore Graph Neural Networks for capturing structural relationships between image features.
* Support AI-assisted clinical decision-making through intelligent diagnostics.

---

## Dataset

### Chest CT Scan Image Dataset

The dataset contains CT scan images categorized into four diagnostic classes:

| Class                   | Description                             |
| ----------------------- | --------------------------------------- |
| Adenocarcinoma          | Lung adenocarcinoma cancer images       |
| Large Cell Carcinoma    | Large cell carcinoma lung cancer images |
| Squamous Cell Carcinoma | Squamous cell carcinoma images          |
| Normal                  | Healthy lung CT images                  |

### Dataset Characteristics

* Multi-Class Medical Image Classification
* CT Scan Imaging Data
* Cancer and Normal Cases
* Suitable for Deep Learning and Medical AI Research

---

## Methodology

### 1. Image Preprocessing

The following preprocessing techniques were applied to improve image quality and feature representation:

* Image Resizing
* Noise Reduction
* Morphological Transformations
* Contrast Enhancement
* Histogram Equalization

### 2. Data Augmentation

To improve model generalization and reduce overfitting:

* Rotation
* Flipping
* Zooming
* Translation
* Scaling

### 3. Feature Extraction

Deep feature representations were extracted using state-of-the-art transfer learning architectures.

---

## Deep Learning Architecture

### Transfer Learning Model

#### InceptionV3

InceptionV3 was utilized as a pre-trained feature extractor for lung cancer classification.

Advantages:

* Reduced Training Time
* Improved Feature Learning
* Better Generalization
* High Classification Performance

---

## Graph Neural Network (GNN)

To capture complex relationships among extracted image features, Graph Neural Networks were incorporated into the framework.

### GNN Components

* Graph Construction
* Node Feature Extraction
* Graph Convolution Operations
* Feature Aggregation
* Graph-Level Classification

### Framework

```text
CT Scan Images
       │
       ▼
Image Preprocessing
       │
       ▼
Feature Extraction (InceptionV3)
       │
       ▼
Graph Construction
       │
       ▼
Graph Neural Network
       │
       ▼
Lung Cancer Classification
```

---

## Technologies Used

### Programming Language

* Python

### Deep Learning Frameworks

* TensorFlow
* Keras
* PyTorch
* PyTorch Geometric

### Computer Vision

* OpenCV
* Pillow

### Data Science Libraries

* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Evaluation Metrics

Model performance was assessed using:

* Accuracy
* Precision
* Recall
* F1-Score
* Specificity
* ROC Curve
* Area Under Curve (AUC)
* Confusion Matrix

---

## Experimental Workflow

1. Dataset Collection
2. Image Preprocessing
3. Image Enhancement
4. Data Augmentation
5. Transfer Learning Feature Extraction
6. Graph Construction
7. Graph Neural Network Training
8. Performance Evaluation
9. Comparative Analysis

---

## Results

The proposed framework demonstrates the effectiveness of combining:

* Medical Image Processing
* Transfer Learning
* Deep Learning
* Graph Neural Networks

for automated lung cancer diagnosis and classification.

The experimental findings indicate that advanced AI techniques can significantly support healthcare professionals in early lung cancer detection and diagnostic decision-making.

---

## Applications

### Healthcare AI

* Computer-Aided Diagnosis (CAD)
* Clinical Decision Support Systems
* Medical Image Analysis
* Cancer Detection Systems

### Research Applications

* Medical Imaging Research
* Deep Learning Research
* Graph Neural Network Research
* Explainable Healthcare AI

---

## Repository Structure

```text
lung-cancer-classification-using-deep-learning/

├── Lung_Cancer_Classification.ipynb
├── README.md
├── requirements.txt
│
├── images/
│   ├── sample_ct_scan.png
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   ├── model_architecture.png
│   └── training_curves.png
│
└── dataset/
```

---

## Future Work

* Explainable AI (XAI) Integration
* Attention-Based Deep Learning Models
* Vision Transformers (ViT)
* Real-Time Clinical Deployment
* Multi-Modal Medical Diagnosis
* Federated Learning for Healthcare AI

---

## Author

### Ankur Ray Chayan

 Machine Learning Researcher | Embedded Systems Researcher

### Research Interests

* Artificial Intelligence
* Deep Learning
* Computer Vision
* Medical Image Analysis
* Healthcare AI
* Graph Neural Networks
* Explainable AI

GitHub:
https://github.com/AnkurRay25


---

## License

This project is licensed under the MIT License.

---



⭐ If you find this project useful, consider giving it a star.

