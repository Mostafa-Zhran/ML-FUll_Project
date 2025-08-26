**Breast Cancer Classification – Machine Learning Models**

This project implements and compares four machine learning models for classifying breast cancer tumors as Malignant (M) or Benign (B) using the Breast Cancer Wisconsin (Diagnostic) Dataset.

📌 **Implemented Models**

1. **Decision Tree Classifier** 🌳

Overview
A Decision Tree is a tree-like model that splits data based on feature values. Internal nodes represent feature tests, branches represent outcomes, and leaf nodes represent class predictions.

Parameters Used

max_depth=5 → limits tree depth to prevent overfitting

criterion='entropy' → uses information gain for splits

random_state=42 → ensures reproducible results

Advantages

Easy to interpret and visualize

Minimal data preprocessing required

Handles both numerical and categorical data

Performs implicit feature selection

2. **Logistic Regression** 📈

Overview
Despite its name, Logistic Regression is a classification algorithm. It uses the logistic (sigmoid) function to estimate the probability of class membership.

Parameters Used

max_iter=1000 → ensures convergence

random_state=42 → reproducibility

Advantages

Fast and computationally efficient

Works well with linearly separable data

Provides probability estimates

Less prone to overfitting

Requires minimal hyperparameter tuning

3. **Support Vector Machine (SVM)**📈 

Overview
SVM finds the optimal hyperplane that separates classes by maximizing the margin. Non-linear decision boundaries are supported using kernel functions.

Parameters Used

kernel='rbf' | 'poly' | 'sigmoid' | 'linear' → kernel types tested

random_state=42 → reproducibility

Advantages

Effective in high-dimensional spaces

Memory efficient (uses support vectors)

Flexible with different kernels

Performs well on small to medium-sized datasets

4. **Bagging Classifier (Bootstrap Aggregating)** 📈

Overview
Bagging is an ensemble method that trains multiple models on bootstrapped subsets of data and aggregates their predictions to improve robustness.

Parameters Used

estimator=DecisionTreeClassifier → base learner

n_estimators=10 → number of trees in the ensemble

random_state=42 → reproducibility

Advantages

Reduces overfitting (variance reduction)

Improves generalization

Can be parallelized easily

Works especially well with high-variance models like decision trees

🎯 **Target Variable**

diagnosis → Medical diagnosis result

M = Malignant (cancerous tumor)

B = Benign (non-cancerous tumor)

📊 Feature Groups

The dataset provides 30 features, grouped into Mean, Standard Error (SE), and Worst (largest value) measurements for different tumor characteristics.

🔹 **Mean Features (10)**

radius_mean → average tumor size

texture_mean → average surface roughness

perimeter_mean → average boundary length

area_mean → average tumor area

smoothness_mean → average edge smoothness

compactness_mean → average density

concavity_mean → average inward curvature

concave_points_mean → average number of concave points

symmetry_mean → average shape symmetry

fractal_dimension_mean → average boundary complexity

🔹 **Standard Error Features (10)**

radius_se → size variability

texture_se → roughness variability

perimeter_se → boundary variability

area_se → area variability

smoothness_se → smoothness variability

compactness_se → density variability

concavity_se → curvature variability

concave_points_se → concave points variability

symmetry_se → symmetry variability

fractal_dimension_se → complexity variability

🔹 **Worst Features (10)**

radius_worst → largest tumor size

texture_worst → most rough texture

perimeter_worst → longest boundary

area_worst → largest tumor area

smoothness_worst → most irregular edge

compactness_worst → highest density

concavity_worst → most inward curvature

concave_points_worst → most concave points

symmetry_worst → most asymmetrical shape

fractal_dimension_worst → most complex boundary
