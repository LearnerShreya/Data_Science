# Deep Learning - TensorFlow

## Content Structure

Deep Learning
│
├── Introduction
│   ├── What is Deep Learning and why it matters
│   ├── Deep Learning vs Machine Learning vs AI
│   ├── Where Deep Learning is used (industry applications)
│   ├── GPUs, TPUs and parallel computing
│   └── Challenges & limitations of Deep Learning
│
├── Mathematical Foundations (DL-oriented)
│   ├── Linear Algebra (vectors, matrices, dot product)
│   ├── Calculus (gradients, partial derivatives)
│   ├── Probability (distributions, likelihood)
│   ├── Statistics (mean, variance, covariance)
│   ├── Optimization (gradient descent and variants)
│   └── Loss landscapes & convergence intuition
│
├── Core Concepts
│   ├── Neuron & Perceptron
│   ├── Multi-layer Perceptron (MLP)
│   ├── Feedforward Networks
│   ├── Forward & Backward Propagation
│   ├── Loss Functions (cross entropy, MSE, etc.)
│   ├── Activation Functions (ReLU, Sigmoid, Softmax, etc.)
│   ├── Weight Initialization (Xavier, He)
│   └── Gradient problems — Vanishing & Exploding
│
├── Regularization & Optimization Techniques
│   ├── Dropout
│   ├── Batch Normalization / Layer Normalization
│   ├── Early Stopping
│   ├── L1, L2 Regularization
│   ├── Data Augmentation
│   ├── Learning Rate Schedulers
│   ├── Gradient Clipping
│   └── Label Smoothing
│
├── Deep Learning Frameworks
│   ├── TensorFlow / Keras
│   ├── PyTorch
│   ├── JAX (introduction)
│   ├── FastAI
│   └── Model zoo / pretrained model usage
│
├── CNN – Convolution-based Models (Computer Vision)
│   ├── Convolution Layers
│   ├── Padding, Stride, Dilation
│   ├── Pooling (Max, Avg, Global)
│   ├── BatchNorm2D, Dropout2D
│   ├── Transfer Learning & Fine-tuning
│   ├── Popular Architectures → LeNet, AlexNet, VGG, ResNet, Inception, DenseNet, MobileNet, EfficientNet
│   └── Vision Transformers (ViT introduction)
│
├── RNN / LSTM / GRU – Sequence Models (NLP & Time Series)
│   ├── RNN intuition & limitations
│   ├── LSTM – gates & memory
│   ├── GRU – simplest alternative
│   ├── Bidirectional models
│   ├── Seq2Seq (Encoder–Decoder)
│   ├── Attention mechanism
│   └── Beam search decoding
│
├── Transformers & Modern Deep Learning
│   ├── Self-attention & scaled dot-product attention
│   ├── Multi-head attention
│   ├── Positional encoding
│   ├── Encoder / Decoder / Decoder-only architecture
│   ├── Training huge models — pre-training vs fine-tuning
│   ├── LLMs (BERT, GPT, T5, LLaMA — conceptual)
│   └── Prompting & instruction fine-tuning basics
│
├── GANs & Generative Models
│   ├── Autoencoders (AE, VAE)
│   ├── GANs — Generator vs Discriminator
│   ├── DCGAN, WGAN, CycleGAN
│   ├── Style Transfer
│   └── Diffusion Models (concepts — Stable Diffusion, Imagen)
│
├── Reinforcement Learning (Deep RL intro)
│   ├── Agent, Environment, Reward
│   ├── Q-learning
│   ├── Deep Q-Networks (DQN)
│   ├── Policy-based methods
│   ├── Actor-Critic
│   └── RLHF (high-level understanding)
│
├── Training, Monitoring & Debugging
│   ├── Train/Val/Test split
│   ├── Overfitting vs Underfitting
│   ├── Evaluation metrics (classification, regression)
│   ├── TensorBoard & Weights & Biases
│   ├── Hyperparameter tuning (Grid/Random/Bayes/Optuna)
│   ├── Handling class imbalance
│   └── Debugging training failures (instability, divergence)
│
├── Deployment & Model Optimization
│   ├── Exporting models → SavedModel, H5, ONNX checkpoints
│   ├── Quantization & Pruning
│   ├── Distillation (teacher–student models)
│   ├── Fast inference — TensorRT, OpenVINO
│   ├── Edge/embedded deployment → TFLite, PyTorch Mobile, Jetson
│   ├── REST API deployment → Flask / FastAPI
│   └── Production monitoring – drift & shadow testing
│
├── Distributed & Large-Scale Training
│   ├── DataParallel & DistributedDataParallel (DDP)
│   ├── Mixed precision training (AMP)
│   ├── Multi-GPU & Multi-node setups
│   ├── Gradient accumulation for large batches
│   ├── ZeRO optimizer concept (large model training)
│   └── Checkpointing and resume strategies
│
├── Deep Learning for Different Domains
│   ├── Computer Vision
│   ├── Natural Language Processing
│   ├── Speech Recognition & Audio DL
│   ├── Time Series Forecasting
│   ├── Recommender Systems
│   ├── Healthcare & Medical Imaging
│   ├── Autonomous Systems (Driving, Robotics)
│   └── Finance & Trading
│
└── Ethics, Safety & Responsible Deep Learning
    ├── Dataset bias & fairness
    ├── Model interpretability vs black-box risks
    ├── Adversarial attacks & robustness
    ├── Data privacy & PII safety
    ├── Deepfake misuse & generative model concerns
    └── AI safety in critical systems
