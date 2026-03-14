# Deep Learning - PyTorch

## Content Structure

PyTorch (Deep Learning Framework)
│
├── Introduction
│   ├── What is PyTorch and Why it is used
│   ├── PyTorch vs TensorFlow comparison
│   ├── CPU vs GPU (CUDA) execution
│   ├── Static graphs vs Dynamic computation graph
│   └── Installing PyTorch with/without GPU
│
├── Tensors & Basic Operations
│   ├── Tensor creation
│   ├── Indexing, slicing, resizing
│   ├── GPU tensors → .to(device), .cuda()
│   ├── Tensor math operations
│   ├── Broadcasting
│   └── Tensor datatypes & conversions
│
├── Autograd (Automatic Differentiation)
│   ├── Computational graph basics
│   ├── requires_grad
│   ├── backward propagation
│   ├── Accessing gradients
│   ├── Gradient clearing → zero_grad
│   └── Disable gradient tracking → torch.no_grad
│
├── Optimization
│   ├── torch.optim module
│   ├── SGD, Adam, RMSprop, Adagrad
│   ├── Learning rate scheduler
│   ├── Gradient clipping
│   ├── Weight decay / L2 regularization
│   └── Custom optimization loops
│
├── Data Loading & Preprocessing
│   ├── Dataset and DataLoader classes
│   ├── Custom Dataset creation
│   ├── Transforms (torchvision.transforms)
│   ├── Train/test split
│   ├── Batch, shuffle, num_workers
│   ├── Collate functions for variable-length data
│   └── TFRecords / CSV / Images / Text pipelines
│
├── Neural Network Module
│   ├── torch.nn module overview
│   ├── nn.Module class
│   ├── Forward pass implementation
│   ├── Sequential API
│   ├── Loss functions (cross entropy, MSE, BCE, etc.)
│   ├── Parameter initialization
│   └── Custom layers
│
├── CNN (Computer Vision)
│   ├── Conv2D, MaxPool2D, AvgPool2D
│   ├── Padding, stride, dilation
│   ├── BatchNorm2D
│   ├── Dropout2D
│   ├── Transfer Learning using torchvision models
│   ├── Fine-tuning vs feature extraction
│   ├── Common architectures overview → VGG, ResNet, EfficientNet
│   └── Image augmentation pipelines
│
├── RNN / LSTM / GRU (Sequence Models)
│   ├── RNN, LSTM, GRU implementation
│   ├── Packed sequences & masking
│   ├── Decoder, Encoder–Decoder models
│   ├── Attention mechanism intro
│   ├── Time-series forecasting
│   └── Text classification pipelines
│
├── NLP (Natural Language Processing)
│   ├── Tokenization (TorchText & custom)
│   ├── Embedding layer
│   ├── Word2Vec, GloVe integration
│   ├── Transformers (overview)
│   ├── BERT / GPT via HuggingFace
│   └── Sequence labeling and sentiment analysis models
│
├── Training & Evaluation
│   ├── Train vs eval modes
│   ├── mini-batch training step
│   ├── metrics and logging
│   ├── Early stopping (manual)
│   ├── TensorBoard integration
│   └── Learning rate finder / warmup
│
├── Model Serialization & Deployment
│   ├── Saving model state_dict
│   ├── Loading & resuming training
│   ├── JIT tracing & scripting
│   ├── TorchScript deployment
│   ├── ONNX export
│   ├── Serving with FastAPI / Flask
│   └── Mobile deployment via PyTorch Mobile
│
├── Distributed & High-Performance Training
│   ├── DataParallel
│   ├── DistributedDataParallel (DDP)
│   ├── Mixed precision training (AMP)
│   ├── Gradient accumulation for large batches
│   ├── Multi-GPU and Multi-node training
│   └── Performance profiling
│
├── Reinforcement Learning (Intro)
│   ├── Policy gradients
│   ├── Q-learning variants
│   ├── REINFORCE algorithm
│   ├── Deep Q-Networks (DQN)
│   └── PyTorch + Stable Baselines3 overview
│
└── Advanced & Real-World Topics
    ├── Autoencoders (AE, VAE, DAE)
    ├── GANs (DCGAN, WGAN, CycleGAN)
    ├── Contrastive learning & Siamese networks
    ├── Vision Transformers (ViT overview)
    ├── Self-supervised learning basics
    ├── Multimodal learning (image + text)
    ├── MLOps with PyTorch Lightning
    ├── Integrating PyTorch with MLflow / Weights & Biases
    ├── Debugging exploding/vanishing gradients
    └── Reproducibility & deterministic training
