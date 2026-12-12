### Deep Learning-Based Computer Vision for Infrastructure Defect Detection : An Experimental Study of Classification, Segmentation and Object Detection

Project Overview

This research explores the application of Deep Learning and Computer Vision techniques for automated civil infrastructure defect detection and analysis. It investigates three complementary computer vision tasks: image classification, semantic segmentation, and object detection to identify, analyse, and localise infrastructure defects.
The project implements three deep learning architectures: ResNet50 for binary crack classification, U-Net with a ResNet34 encoder for pixel-level crack segmentation, and YOLOv8n for multi-class infrastructure defect detection and localisation.
Using independently prepared datasets, the research examines different approaches to automated defect analysis and their potential applications in civil infrastructure inspection.

Key Features

Binary Defect Classification: Identify crack and no-crack images using ResNet50.
Semantic Segmentation: Perform pixel-level crack identification and delineation using U-Net with a ResNet34 encoder.
Multi-Class Object Detection: Detect and localise 13 infrastructure defect categories using YOLOv8n.
Transfer Learning: Utilise pretrained weights to enhance feature extraction and model learning.
Image Processing: Apply image preprocessing, resizing, augmentation, and annotation handling.
Model Evaluation: Implement task-specific evaluation metrics for classification, segmentation, and object detection.
Comparative Analysis: Investigate the capabilities and limitations of different deep learning architectures for infrastructure defect analysis.

Deep Learning Models

Task	                 Architecture               DataSize           Objective   
Classification	       ResNet50	                  40,000 images	     Crack / No-Crack classification
Segmentation	         U-Net + ResNet34	          10,995 images	     Pixel-level crack segmentation
Object Detection	     YOLOv8n	                  14,411 images	     Detection and localisation of 13 defect classes

Technology Stack

Technology	Purpose
Python 3.12.3	Core programming language
PyTorch	Deep learning framework
Torchvision	Pretrained ResNet architectures
OpenCV	Image processing
Ultralytics	YOLOv8 object detection
NumPy	Numerical computations
Matplotlib	Data visualisation
Scikit-learn	Model evaluation
CUDA	GPU acceleration

Model Configuration

1. ResNet50 – Classification

Architecture: ResNet50
Pretrained weights: ImageNet-1K (IMAGENET1K_V2)
Input size: 224 × 224
Number of classes: 2
Optimizer: AdamW
Batch size: 32
Maximum epochs: 30
Loss function: Cross-Entropy Loss
Learning rate: 1 × 10⁻⁴ (Stage 1), 1 × 10⁻⁵ backbone / 1 × 10⁻⁴ classifier (Stage 2)
Learning rate scheduler: ReduceLROnPlateau
Early stopping: Enabled

2. U-Net with ResNet34 – Segmentation

Architecture: U-Net with ResNet34 encoder
Pretrained encoder: Yes
Input size: 256 × 256
Number of output channels: 1
Optimizer: AdamW
Batch size: 8
Maximum epochs: 50
Loss function: Combined BCE + Dice Loss
Learning rate: 1 × 10⁻⁴
Learning rate scheduler: ReduceLROnPlateau
Early stopping: Enabled

3. YOLOv8n – Object Detection

Architecture: YOLOv8n (Nano)
Pretrained weights: yolov8n.pt
Input size: 640 × 640
Number of classes: 13
Optimizer: MuSGD (automatic selection)
Batch size: 16
Maximum epochs: 100
Confidence threshold: 0.25
IoU threshold: 0.50
Data augmentation: Ultralytics default augmentation

Future Improvements

Develop an integrated classification, segmentation, and object detection pipeline.
Expand datasets with diverse infrastructure images and environmental conditions.
Improve detection and localisation through advanced model architectures and optimisation.
Investigate additional deep learning architectures for defect analysis.
Perform external validation using real-world infrastructure inspection imagery.
Explore deployment opportunities for AI-assisted civil infrastructure assessment.

Project Objectives

The primary objective of this research is to investigate how different deep learning-based computer vision approaches can contribute to automated civil infrastructure defect analysis.

The study focuses on three complementary capabilities: identifying defect presence through classification, estimating defect geometry through segmentation, and determining defect locations through object detection. It provides an experimental foundation for developing integrated AI-powered infrastructure inspection systems.

Research Focus: Deep Learning | Computer Vision | Infrastructure Defect Detection | Image Classification | Semantic Segmentation | Object Detection | Artificial Intelligence
