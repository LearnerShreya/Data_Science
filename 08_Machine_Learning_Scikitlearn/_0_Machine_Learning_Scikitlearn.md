# Machine Learning (Scikit-learn)

## Content Structure

Scikit-learn (sklearn)
│
├── Introduction
│   ├── What is Scikit-learn and Why it is used
│   ├── ML workflow in sklearn
│   ├── Datasets → Features, Labels, Target
│   ├── Supervised vs Unsupervised Support
│   ├── API Design → Fit, Predict, Transform, Score
│   └── sklearn modules overview
│
├── Data Loading & Built-in Datasets
│   ├── sklearn.datasets.load_* (Iris, Diabetes, Wine, Digits, etc.)
│   ├── fetch_* datasets (20newsgroups, etc.)
│   ├── make_* synthetic datasets (classification, regression, blobs, moons)
│   └── Converting to NumPy / Pandas
│
├── Data Preprocessing & Transformation
│   ├── Scaling & Normalization → StandardScaler, MinMaxScaler, RobustScaler
│   ├── Encoding → OneHotEncoder, LabelEncoder, OrdinalEncoder
│   ├── Binarizer, PolynomialFeatures
│   ├── Imputation → SimpleImputer, KNNImputer
│   ├── Discretization
│   ├── PowerTransformer & QuantileTransformer
│   ├── ColumnTransformer
│   ├── FunctionTransformer
│   └── Pipelines & FeatureUnion
│
├── Feature Selection & Dimensionality Reduction
│   ├── VarianceThreshold
│   ├── SelectKBest & SelectPercentile
│   ├── Recursive Feature Elimination → RFE & RFECV
│   ├── SelectFromModel
│   ├── L1-based selection (LASSO)
│   ├── PCA
│   ├── Kernel PCA
│   ├── TruncatedSVD
│   ├── LDA (for classification)
│   └── t-SNE & UMAP (via integration)
│
├── Supervised Learning Algorithms
│   ├── Linear Regression & Polynomial Regression
│   ├── Logistic Regression
│   ├── K-Nearest Neighbors
│   ├── Naive Bayes → Gaussian, Multinomial, Bernoulli
│   ├── Support Vector Machines → SVC, SVR
│   ├── Decision Tree → Classifier/Regressor
│   ├── Random Forest
│   ├── Gradient Boosting
│   ├── XGBoost / LightGBM / CatBoost Integration
│   ├── Extra Trees
│   └── Ensemble Techniques → Bagging, Boosting, Stacking, Voting
│
├── Unsupervised Learning Algorithms
│   ├── K-Means
│   ├── Hierarchical Clustering (Agglomerative)
│   ├── DBSCAN
│   ├── Gaussian Mixture Models
│   ├── Isolation Forest (Anomaly Detection)
│   ├── One-Class SVM
│   ├── PCA-based Anomaly Detection
│   └── Association Rules (via mlxtend)
│
├── Time Series & Sequential Models
│   ├── Rolling Window Split
│   ├── TimeSeriesSplit Cross-Validation
│   ├── Feature Engineering for Time Series
│   ├── Forecasting model integration
│   └── sklearn vs statsmodels comparison
│
├── Model Training & Evaluation
│   ├── Train-test split
│   ├── K-Fold & Stratified K-Fold
│   ├── Cross_val_score
│   ├── Classification Metrics → Precision, Recall, F1, Confusion Matrix, ROC-AUC
│   ├── Regression Metrics → RMSE, MAE, R²
│   ├── Learning Curves
│   ├── Validation Curves
│   └── Calibration Curves
│
├── Hyperparameter Tuning
│   ├── GridSearchCV
│   ├── RandomizedSearchCV
│   ├── BayesSearchCV (skopt)
│   ├── HalvingGridSearch & HalvingRandomSearch
│   ├── Hyperband
│   └── Optuna Integration
│
├── Pipelines (ML Automation)
│   ├── Pipeline
│   ├── make_pipeline
│   ├── ColumnTransformer inside Pipeline
│   ├── FeatureUnion
│   ├── Nested Pipelines
│   └── Full ML Production Pipeline
│
├── Deployment & Model Persistence
│   ├── Dump / Load → joblib, pickle
│   ├── Exporting Pipelines
│   ├── ONNX conversion
│   ├── Flask / FastAPI Deployment
│   └── Versioning & Monitoring Overview
│
├── Interpretability
│   ├── feature_importances_
│   ├── permutation importance
│   ├── partial dependence plots
│   ├── SHAP
│   └── LIME
│
├── Imbalanced Learning
│   ├── SMOTE / ADASYN
│   ├── Random undersampling
│   ├── stratified splitting
│   ├── class_weight tricks
│   └── integration with imbalanced-learn library
│
├── Performance Optimization
│   ├── Parallel processing via n_jobs
│   ├── Memory efficiency
│   ├── Sparse matrices support
│   ├── Mini-batch algorithms
│   └── Large-scale sklearn alternatives (Dask-ML, cuML)
│
└── Advanced Topics
    ├── Custom Estimators & Transformers
    ├── Meta-estimators
    ├── Multi-output learning
    ├── Probabilistic Predictions & Decision Functions
    ├── Threshold tuning
    ├── Model streaming & partial_fit
    ├── sklearn in MLOps
    └── Debugging common sklearn warnings & errors
