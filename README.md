Leaf classification

Dataset: 3 types of leaves: Chinar, Lemon, Basil. Around 180 total images (60 for each type).

Feature extraction: total 13 handcrafted features

1. 6 First order features (mean, variance for each RBG channel)
2. 4 Second order features (Gray-level co-matrix correlation props with distances 1 & 2 and directions: horizontal & vertical)
3. 3 Additional features (Similarity scores from template matching)

Hyperparameter tuning with StratifiedKFold Cross-Validation, GridSearchCV

Pipeline for all classifiers: StandardScaler → Classifier

RidgeRegression:
  Regularization strength: alpha = [0.001, 0.01, 0.1, 1.0]

RandomForest
  n_estimators from 100 to 300 (step size 50), max_features = ['sqrt', 'log2', None]

Multi-Layer Perceptron
  Number of neurons: 15–40 (step size 5), Activation functions: tanh, ReLU, Solvers: SGD, Adam, Validation fraction: 0.1, 0.3, L2 regularization strength: alpha = [0.01, 0.1, 1]


Model performance estimation with nested cross-validation

  Inner loop: 5-fold Stratified K-Fold (model selection)
  Outer loop: 4-fold Stratified K-Fold (performance estimation)

All outer fold accuracy scores ranging from 0.875 to 0.923
