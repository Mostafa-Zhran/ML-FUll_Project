Machine Learning Models Description
This document provides detailed descriptions of the Four machine learning models implemented in the Breast cancer classification pipeline.

Decision Tree Classifier
#Overview

A Decision Tree is a tree-like model that makes decisions by splitting the data based on feature values. It creates a flowchart-like structure where each internal node represents a test on a feature, each branch represents the outcome of that test, and each leaf node represents a class prediction. Key Characteristics

#Parameters Used

max_depth=5: Limits tree depth to prevent overfitting criterion='entropy': Uses information gain for splitting decisions

random_state=42: Ensures reproducible results

#Advantages

Easy to understand and interpret

Requires little data preparation

Can handle both numerical and categorical data

Automatically performs feature selection

2. Logistic Regression
Overview Logistic Regression is a linear model used for binary classification. Despite its name, it's a classification algorithm that uses the logistic (sigmoid) function to model the probability of class membership. Key Characteristics

Parameters Used

max_iter=1000: Maximum iterations for convergence

random_state=42: Ensures reproducible results

Advantages

Fast and efficient

No tuning of hyperparameters required

Less prone to overfitting

Provides probability estimates

Works well with linearly separable data

3. Support Vector Machine (SVM)
Overview

SVM finds the optimal hyperplane that separates different classes by maximizing the margin between them. It can handle non-linear relationships using kernel functions. Key Characteristics

Parameters Used

kernel='rbf','poly','Sigmod','Linear': Radial Basis Function kernel for non-linear classification

random_state=42: Ensures reproducible results

Advantages

Effective in high-dimensional space

Memory efficient

Versatile (different kernels for different data)

Works well with small to medium datasets

4. Bagging Classifier (Bootstrap Aggregating)
Overview

Bagging is an ensemble method that trains multiple models on different subsets of the training data and combines their predictions. It uses bootstrap sampling to create diverse training sets.

Parameters Used

estimator=DecisionTreeClassifier: Base model for ensemble

n_estimators=10: Number of base models in ensemble

random_state=42: Ensures reproducible results

Advantages

Reduces overfitting compared to single models

Improves generalization

Can be parallelized

Works well with high-variance models (like Decision Trees)

Target Variable

diagnosis: The medical diagnosis result

M = Malignant (cancerous tumor) B = Benign (non-cancerous tumor)

Mean Features (10)

radius_mean - Average tumor size

texture_mean - Average surface roughness

perimeter_mean - Average boundary length

area_mean - Average tumor area

smoothness_mean - Average edge smoothness

compactness_mean - Average density

concavity_mean - Average inward curvature

concave_points_mean - Average number of curved spots

symmetry_mean - Average shape balance

fractal_dimension_mean - Average boundary complexity

`Standard Error Features (10)

radius_se - Size variability

texture_se - Roughness variability

perimeter_se - Boundary length variability

area_se - Area variability

smoothness_se - Smoothness variability

compactness_se - Density variability

concavity_se - Curvature variability

concave_points_se - Curved spots variability

symmetry_se - Balance variability

fractal_dimension_se - Complexity variability

Worst Features (10)

radius_worst - Largest tumor size

texture_worst - Most rough surface

perimeter_worst - Longest boundary

area_worst - Largest area

smoothness_worst - Most irregular edge

compactness_worst - Highest density

concavity_worst - Most inward curvature

concave_points_worst - Most curved spots

symmetry_worst - Most unbalanced shape

fractal_dimension_worst - Most complex boundary
