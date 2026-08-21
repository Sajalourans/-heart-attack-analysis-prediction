# ❤️ Heart Attack Analysis & Prediction

> A Machine Learning project for predicting heart attack risk using health-related features.

---

## 📌 Project Overview

This project focuses on predicting whether an individual is at **low or high risk of a heart attack** using Machine Learning techniques.

The project includes:

- 🔍 Exploratory Data Analysis
- 🧹 Data Preprocessing
- 📊 Feature Analysis & Selection
- ⚙️ Feature Transformation
- 🤖 Machine Learning Model Development
- 🔄 Cross-Validation
- 🎯 Hyperparameter Tuning
- 📈 Model Evaluation

---

## 🎯 Objectives

- Explore and understand the dataset.
- Identify and handle data quality issues.
- Analyze relationships between features and the target variable.
- Apply appropriate preprocessing techniques.
- Build and compare different classification models.
- Evaluate model performance.
- Optimize the best-performing model.

---

## 📊 Dataset

The dataset initially contained:

| Information | Value |
|---|---:|
| Records | **303** |
| Features | **14** |

The dataset contains numerical and categorical health-related features used to predict the target variable.

---

## 🔎 Exploratory Data Analysis

The analysis included:

- Distribution analysis of numerical features.
- Analysis of categorical variables.
- Correlation analysis.
- Feature-target relationship analysis.
- Outlier detection.
- Feature distribution and skewness analysis.

---

## 🧹 Data Preprocessing

The following preprocessing techniques were applied:

- Data quality checks.
- Handling invalid values.
- Outlier detection and treatment.
- IQR, Z-score, and Winsorization approaches.
- Feature transformation.
- One-Hot Encoding.
- Robust Scaling.
- Feature selection.

### 📌 Feature Transformation

The `oldpeak` feature was transformed using a square-root transformation.

**Skewness:**

`0.996` → `0.109`

This significantly reduced the feature's skewness.

---

## 🤖 Machine Learning Models

Four classification models were implemented:

| Model | Type |
|---|---|
| Logistic Regression | Classification |
| Support Vector Machine (SVM) | Classification |
| Decision Tree | Classification |
| Random Forest | Classification |

---

## 📈 Model Performance

The models were compared based on their test-set accuracy:

| 🏆 Model | Accuracy |
|---|---:|
| 🥇 Logistic Regression | **84%** |
| 🥈 Random Forest | **81%** |
| SVM | **77%** |
| Decision Tree | **77%** |

### ⭐ Best Performing Model

**Logistic Regression** achieved the highest test accuracy of **84%**.

It also achieved approximately **84.09% accuracy through 10-fold cross-validation**.

---

## ⚙️ Hyperparameter Tuning

`GridSearchCV` was used to optimize the Logistic Regression model.

### Best Configuration

| Parameter | Value |
|---|---|
| Penalty | **L1** |
| Solver | **liblinear** |

The optimized model achieved approximately **84.11% cross-validation accuracy**.

---

## 🛠️ Technologies & Libraries

**Programming Language**

`Python`

**Data Analysis**

`Pandas` • `NumPy`

**Machine Learning**

`Scikit-learn`

**Data Visualization**

`Matplotlib` • `Seaborn`

**Environment**

`Jupyter Notebook`

---

## 🔄 Project Workflow

```text
Data Exploration
       ↓
Data Quality Checks
       ↓
Exploratory Data Analysis
       ↓
Outlier Detection & Treatment
       ↓
Feature Transformation
       ↓
Encoding & Scaling
       ↓
Feature Selection
       ↓
Model Training
       ↓
Cross-Validation
       ↓
Hyperparameter Tuning
       ↓
Model Evaluation
       ↓
Model Comparison