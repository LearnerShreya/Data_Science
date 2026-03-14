# Mathematics for Data Science

## Content Structure

Mathematics for Data Science & Machine Learning
│
├── Introduction
│   ├── Why math is important in ML/AI
│   ├── Numerical vs analytical solutions
│   ├── Discrete vs continuous mathematics
│   └── Notation foundations (vectors, matrices, sets)
│
├── Linear Algebra (Core for ML & Deep Learning)
│   ├── Scalars, Vectors, Matrices, Tensors
│   ├── Matrix operations → addition, transpose, inverse
│   ├── Dot product, cross product
│   ├── Determinant & rank
│   ├── Systems of linear equations
│   ├── Eigenvalues & Eigenvectors
│   ├── Diagonalization & SVD (Singular Value Decomposition)
│   ├── Orthonormal vectors & basis
│   └── Applications in ML → PCA, embeddings, transformations
│
├── Calculus (for optimization & model training)
│   ├── Limits & continuity
│   ├── Differentiation → rules, gradient, Jacobian
│   ├── Partial derivatives & chain rule
│   ├── Higher-order derivatives → Hessian
│   ├── Integration basics (intuitive)
│   ├── Gradient Descent → cost minimization
│   ├── Learning rate & convergence analysis
│   └── Applications in DL → backpropagation, activation curves
│
├── Probability Theory (for prediction & uncertainty)
│   ├── Experiments, outcomes, sample spaces
│   ├── Conditional probability
│   ├── Bayes’ theorem & applications
│   ├── Random variables (discrete & continuous)
│   ├── Probability distributions → Bernoulli, Binomial, Poisson, Uniform, Normal, Exponential, Gamma
│   ├── Joint, marginal & conditional distributions
│   ├── Expectation, variance, covariance
│   ├── Independence & correlation
│   └── Law of large numbers, Central limit theorem
│
├── Statistics (exploratory data analysis & inference)
│   ├── Descriptive → mean, median, mode, skewness, kurtosis
│   ├── Sampling → simple, stratified, systematic
│   ├── Hypothesis testing
│   │   ├── Null vs alternative hypothesis
│   │   ├── p-value, significance level (α)
│   │   ├── Confidence intervals
│   │   ├── Z-test / t-test / Chi-square test / ANOVA
│   ├── Correlation vs Causation
│   ├── Outliers & IQR method
│   ├── A/B Testing & experimentation
│   └── Bootstrapping & resampling
│
├── Optimization (foundation for ML/DL training)
│   ├── Loss/Criterion functions → MSE, Cross-entropy, Hinge
│   ├── Gradient Descent
│   │   ├── Batch, Stochastic, Mini-batch
│   ├── Advanced optimizers → Momentum, Adam, RMSProp, Adagrad
│   ├── Saddle points & global/local minima
│   ├── Regularization → L1, L2, ElasticNet
│   └── Bias-variance tradeoff & generalization
│
├── Graph Theory (useful for networks & algorithms)
│   ├── Graphs, nodes, edges
│   ├── BFS & DFS intuition
│   ├── Shortest paths (Dijkstra)
│   ├── Adjacency matrix representation
│   └── Applications → social networks, knowledge graphs
│
├── Information Theory (core for deep learning & NLP)
│   ├── Entropy
│   ├── Cross-entropy & KL divergence
│   ├── Mutual information
│   └── Applications in ML → loss functions, regularization
│
├── Numerical Methods
│   ├── Numerical stability & precision
│   ├── Floating-point arithmetic issues
│   ├── Root finding → Newton method
│   ├── Matrix decompositions → LU, QR
│   ├── Vector norms
│   └── Condition number & error propagation
│
├── Time Series Mathematics
│   ├── Stationarity & ACF/PACF
│   ├── Trend vs seasonality
│   ├── AR, MA, ARIMA parameter intuition
│   └── Lag features & smoothing
│
└── Practical Application Mapping
    ├── Which math topic is used where
    │   ├── Linear Regression → Linear algebra + calculus
    │   ├── Logistic Regression → Stats + optimization
    │   ├── PCA → Eigenvalues & covariance
    │   ├── SVM → Optimization + geometry
    │   ├── Naive Bayes → Probability
    │   ├── Neural Networks → Calculus + optimization
    │   ├── CNN → Linear algebra + matrix operations
    │   ├── LSTM/Transformers → Calculus + linear algebra
    │   └── Clustering → Distance functions + statistics
    ├── Math intuition for feature engineering
    └── Math intuition for evaluation metrics & confidence
