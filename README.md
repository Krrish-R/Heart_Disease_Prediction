# Heart Disease Prediction using Support Vector Machine (SVM)

## Overview

This project focuses on predicting the presence of heart disease using Support Vector Machines (SVM).

The objective was to understand how different SVM kernels perform on a real-world healthcare dataset and to compare the performance of Linear and RBF kernels using various classification metrics.

This project was completed as part of my Machine Learning learning journey while studying Support Vector Machines.

---

## Dataset

The Heart Disease Dataset contains various medical attributes that may indicate the presence of heart disease.

Some of the features include:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Maximum Heart Rate Achieved
- Exercise Induced Angina
- ST Depression
- Thalassemia

### Target Classes

- 0 → No Heart Disease
- 1 → Heart Disease

---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Project Workflow

1. Load Dataset
2. Exploratory Data Analysis (EDA)
3. Check Missing Values
4. Analyze Target Distribution
5. Train-Test Split
6. Feature Scaling using StandardScaler
7. Train SVM with Linear Kernel
8. Evaluate Model Performance
9. Train SVM with RBF Kernel
10. Compare Model Performance
11. Plot ROC Curve
12. Calculate ROC-AUC Score

---

## Exploratory Data Analysis

Basic analysis was performed before training:

- Dataset shape and structure
- Data types
- Missing value check
- Statistical summary of features
- Target class distribution

The dataset contained no missing values and was ready for model training.

---

## Feature Scaling

Support Vector Machines are highly sensitive to feature scales.

Therefore, all features were standardized using:

```python
StandardScaler()
```

before training the models.

---

## Models Used

### Linear SVM

A linear decision boundary is used to separate the classes.

### RBF SVM

The Radial Basis Function (RBF) kernel allows SVM to learn non-linear decision boundaries and capture more complex relationships within the data.

---

## Linear Kernel Results

### Accuracy

```text
78.99%
```

### ROC-AUC

```text
0.9098
```

### Confusion Matrix

```text
[[86 44]
 [10 117]]
```

---

## RBF Kernel Results

### Accuracy

```text
89.88%
```

### ROC-AUC

```text
0.9729
```

### Confusion Matrix

```text
[[108  22]
 [  4 123]]
```

---

## Model Comparison

| Metric | Linear Kernel | RBF Kernel |
|----------|----------|----------|
| Accuracy | 78.99% | 89.88% |
| ROC-AUC | 0.9098 | 0.9729 |

---

## Observations

- Both SVM models performed well on the dataset.
- The RBF kernel significantly outperformed the Linear kernel.
- RBF achieved higher Accuracy, Recall, F1 Score, and ROC-AUC.
- The results suggest that the relationship between the medical features and heart disease is not completely linear.
- The RBF kernel was selected as the final model because it provided the best overall performance.

One important learning from this project was understanding how kernel selection can dramatically affect SVM performance.

---

## Key Concepts Practiced

- Support Vector Machines (SVM)
- Linear Kernel
- RBF Kernel
- Feature Scaling
- Binary Classification
- Train-Test Split
- StandardScaler
- Confusion Matrix
- Precision
- Recall
- F1 Score
- ROC Curve
- ROC-AUC Score
- Model Comparison

---

## Future Improvements

Some possible extensions include:

- Hyperparameter Tuning using GridSearchCV
- Comparison with Logistic Regression
- Comparison with KNN
- Comparison with Decision Trees
- Random Forest Implementation
- Model Deployment using Flask or Streamlit

---

## Author

**Krrish Rajput**

Machine Learning Learning Journey Project