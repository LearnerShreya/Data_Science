# Computer Vision

## Content Structure

Computer Vision (CV)
│
├── Introduction
│   ├── What is Computer Vision and real-world applications
│   ├── CV vs Image Processing vs Deep Learning
│   ├── Image representation (Pixels, Channels, Resolution)
│   ├── Color spaces → RGB, BGR, HSV, LAB, Grayscale
│   └── Digital image fundamentals → Histograms, Bit depth
│
├── Image Processing Basics
│   ├── Smoothing & Blurring (Gaussian, Median, Bilateral)
│   ├── Sharpening
│   ├── Thresholding (Binary, Adaptive, Otsu)
│   ├── Edge Detection (Sobel, Canny, Laplacian)
│   ├── Morphological Operations (Erosion, Dilation, Opening, Closing)
│   ├── Contours & Shape detection
│   └── Histogram Equalization
│
├── Geometric Transformations
│   ├── Resizing
│   ├── Rotation
│   ├── Cropping
│   ├── Flipping
│   ├── Perspective Transform
│   ├── Affine Transform
│   └── Image Warping & Geometric distortion
│
├── Feature Detection & Matching
│   ├── Harris Corner Detection
│   ├── SIFT, SURF (concepts)
│   ├── ORB, FAST, BRIEF
│   ├── Keypoints & Descriptors
│   ├── FLANN & BFMatcher
│   ├── Homography
│   └── RANSAC
│
├── Object Detection & Recognition (Classical)
│   ├── HOG (Histogram of Oriented Gradients)
│   ├── Sliding Window + Regions
│   ├── Selective Search
│   ├── Haar Cascades
│   └── Classical ML pipelines for CV
│
├── Deep Learning for CV
│   ├── Artificial Neural Networks basics
│   ├── Convolution Layer
│   ├── Pooling → Max, Avg, Global
│   ├── Activation functions
│   ├── Dropout, BatchNorm
│   ├── Fully Connected layers
│   └── Softmax & Multiclass classification
│
├── CNN Architectures
│   ├── LeNet
│   ├── AlexNet
│   ├── VGG
│   ├── GoogLeNet / Inception
│   ├── ResNet
│   ├── DenseNet
│   ├── MobileNet
│   ├── EfficientNet
│   └── Vision Transformers (ViT — overview)
│
├── Image Classification
│   ├── Single-label classification
│   ├── Multi-label classification
│   ├── Transfer learning
│   ├── Fine-tuning
│   └── Data augmentation pipelines
│
├── Object Detection (Modern)
│   ├── RCNN, Fast RCNN, Faster RCNN
│   ├── YOLO family (YOLOv3 → YOLOv8 concepts)
│   ├── SSD (Single Shot Detector)
│   ├── RetinaNet & Focal Loss
│   ├── CenterNet
│   └── Non-Max Suppression (NMS)
│
├── Semantic & Instance Segmentation
│   ├── FCN (Fully Convolutional Networks)
│   ├── U-Net
│   ├── SegNet
│   ├── Mask RCNN
│   ├── DeepLab
│   └── Panoptic segmentation
│
├── Pose & Keypoint Estimation
│   ├── Human Pose Estimation
│   ├── Facial Landmark Detection
│   ├── OpenPose concept
│   └── Hand tracking & skeleton models
│
├── Facial Analysis
│   ├── Face Detection
│   ├── Face Recognition & Embeddings
│   ├── Siamese Networks
│   ├── Anti-spoofing / Deepfake Detection
│   └── Emotion Recognition
│
├── Video & Action Recognition
│   ├── Frame extraction & FPS concepts
│   ├── 3D CNN
│   ├── ConvLSTM
│   ├── Two-Stream Networks
│   ├── Optical Flow
│   └── Action detection & tracking
│
├── Tracking
│   ├── Kalman Filter
│   ├── Optical Flow Tracking
│   ├── SORT / DeepSORT
│   └── Multi-object tracking (MOT)
│
├── GANs & Generative Vision Models
│   ├── Autoencoders (AE, VAE)
│   ├── GANs → DCGAN, WGAN, CycleGAN
│   ├── Style Transfer
│   └── Image-to-Image Translation
│
├── Vision + NLP / Multimodal
│   ├── Image Captioning
│   ├── VQA (Visual Question Answering)
│   ├── CLIP (Contrastive Image–Text models)
│   └── Multimodal transformers
│
├── Robotics & AR/VR Applications
│   ├── Depth Estimation (Mono / Stereo)
│   ├── SLAM (Simultaneous Localization & Mapping)
│   ├── Object grasping via CV
│   ├── Scene Understanding
│   └── Gesture Recognition
│
├── Evaluation Metrics
│   ├── Accuracy, Precision, Recall, F1
│   ├── IoU (Intersection over Union)
│   ├── mAP (mean Average Precision)
│   ├── Dice Score / Jaccard Index
│   ├── Confusion matrix
│   └── FPS & latency for real-time CV
│
├── Frameworks & Tools
│   ├── OpenCV
│   ├── TensorFlow / Keras
│   ├── PyTorch
│   ├── YOLO / Detectron2 / MMDetection
│   ├── MediaPipe
│   └── ONNX models for deployment
│
├── Deployment & Optimization
│   ├── Model conversion → ONNX, TFLite, TensorRT
│   ├── Quantization, Pruning
│   ├── Real-time inference on edge (Jetson Nano, Raspberry Pi)
│   ├── Multi-threaded image pipelines
│   ├── CV inside Flask / FastAPI apps
│   └── CV in Web (WebRTC, TF.js)
│
└── Ethics & Challenges in CV
    ├── Dataset bias & fairness
    ├── Privacy & surveillance risks
    ├── Deepfake misuse
    ├── Adversarial attacks on CV models
    └── Safety for critical applications (Healthcare, Automotive)
