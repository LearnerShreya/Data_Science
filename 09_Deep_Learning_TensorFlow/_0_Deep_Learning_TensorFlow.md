# Deep Learning - TensorFlow

## Content Structure

TensorFlow (Deep Learning Framework)
│
├── Introduction
│   ├── What is TensorFlow and Why it is used
│   ├── TensorFlow vs PyTorch vs Keras
│   ├── CPU vs GPU vs TPU overview
│   ├── TensorFlow 1.x vs 2.x differences
│   └── Static Graph vs Eager Execution
│
├── Tensors & Basic Operations
│   ├── Tensor creation
│   ├── tf.constant, tf.Variable
│   ├── Tensor datatypes & shapes
│   ├── Indexing & slicing
│   ├── Mathematical operations
│   └── Broadcasting
│
├── Automatic Differentiation & Gradients
│   ├── tf.GradientTape
│   ├── Forward vs backward pass
│   ├── Custom training loops
│   └── Gradient clipping
│
├── Data Input Pipelines
│   ├── tf.data.Dataset API
│   ├── Creating datasets from arrays, generators, TFRecords
│   ├── Batch, shuffle, prefetch, cache, repeat
│   ├── Data augmentation pipelines
│   ├── Using map, filter, window
│   └── Performance optimization for large datasets
│
├── Keras API (High-level Deep Learning API)
│   ├── Sequential model
│   ├── Functional API
│   ├── Model subclassing
│   ├── Compile → Optimizer, Loss, Metrics
│   ├── Fit, evaluate, predict
│   ├── Callbacks → EarlyStopping, ModelCheckpoint, ReduceLROnPlateau
│   └── Plot model summary & architecture
│
├── Layers & Initializers
│   ├── Dense layer
│   ├── Activation functions
│   ├── Dropout, BatchNorm, LayerNorm
│   ├── Weight initializers (Xavier, He, uniform, normal)
│   └── Custom layers
│
├── Computer Vision Models (CNN)
│   ├── Conv2D, MaxPooling2D
│   ├── Padding, Stride, Dilation
│   ├── Flatten & GlobalPooling layers
│   ├── CNN Architectures → VGG, ResNet, Inception, MobileNet basics
│   ├── Transfer Learning
│   ├── Fine-tuning
│   └── ImageDataGenerator & tf.data pipelines
│
├── Sequence Models (RNN)
│   ├── SimpleRNN, LSTM, GRU
│   ├── Bidirectional layers
│   ├── Encoder–Decoder architecture
│   ├── Time-distributed layers
│   ├── Attention introduction
│   └── Sequence padding & masking
│
├── NLP Models
│   ├── Tokenization → Keras text & TF Text
│   ├── Embedding layers
│   ├── Word2Vec, GloVe integration
│   ├── Transformers (overview)
│   ├── BERT / GPT usage with TensorFlow Hub
│   └── Text classification & sentiment models
│
├── Regression & Classification (tabular models)
│   ├── Feedforward networks (DNN)
│   ├── Handling categorical & numerical data
│   ├── Feature columns
│   ├── Regularization → L1, L2, ElasticNet
│   └── Mixed inputs → text + numeric + image
│
├── Custom Training Workflows
│   ├── Custom loss functions
│   ├── Custom metrics
│   ├── Custom training step
│   ├── Writing training loops
│   └── tf.function compilation for speed
│
├── Model Evaluation & Tuning
│   ├── Metrics → accuracy, precision, recall, F1, AUC
│   ├── Confusion matrix & classification report
│   ├── Learning rate scheduling
│   ├── TensorBoard
│   ├── KerasTuner
│   └── Cross-validation for DL
│
├── Serialization & Deployment
│   ├── Saving models → SavedModel, H5
│   ├── Loading and reusing models
│   ├── Model optimization → quantization, pruning
│   ├── TensorFlow Lite for mobile
│   ├── TensorFlow.js for browser
│   ├── TensorFlow Serving for REST APIs
│   └── Deployment in Flask / FastAPI
│
├── Distributed Training & Performance
│   ├── tf.distribute strategies (Mirrored, MultiWorker, TPU)
│   ├── Mixed precision training
│   ├── Gradient accumulation
│   ├── Input pipeline optimization
│   └── Profiling with TensorBoard
│
├── Reinforcement Learning (Intro)
│   ├── Policy networks
│   ├── Value networks
│   ├── REINFORCE algorithm
│   ├── TF Agents library overview
│   └── Environment interaction loop
│
└── Advanced & Real-World Topics
    ├── Autoencoders (AE, VAE, DAE)
    ├── GANs (Generator–Discriminator training)
    ├── Siamese networks and contrastive learning
    ├── Vision Transformers (ViT overview)
    ├── Multimodal learning (image + text)
    ├── Self-supervised learning concepts
    ├── MLOps integration with TensorFlow Extended (TFX)
    └── Debugging & avoiding deep learning training failures
