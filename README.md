# Predicting Student Academic Performance Using Machine Learning

## Project Overview

This project applies supervised machine learning techniques to predict student academic performance using demographic, family, social, and academic-related factors. The goal is to classify students as either **Pass** or **Fail** based on their final academic outcome.

The project follows a complete machine learning workflow including data preprocessing, feature engineering, model development, hyperparameter tuning, model evaluation, and feature importance analysis.

Three classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest

The study identifies the most effective model for student performance prediction and provides insights into the factors that most strongly influence academic success.

---

## Problem Statement

Educational institutions often struggle to identify students who are at risk of poor academic performance before final examinations occur.

The objective of this project is to develop predictive models capable of identifying students likely to pass or fail using information available before the final examination. Such predictions can support early intervention strategies and improve student outcomes.

---

## Dataset

### Source

UCI Machine Learning Repository

Dataset: Student Performance Dataset

Reference:

https://archive.ics.uci.edu/ml/datasets/Student+Performance

### Dataset Characteristics

| Attribute | Value |
|------------|---------|
| Records | 395 Students |
| Original Features | 33 |
| Target Variable | G3 (Final Grade) |
| Learning Type | Supervised Learning |
| Task | Binary Classification |

### Target Transformation

The original final grade variable (G3) was converted into a binary target variable:

- Pass (1): G3 ≥ 10
- Fail (0): G3 < 10

Class Distribution:

| Class | Count |
|---------|---------:|
| Pass | 265 |
| Fail | 130 |

---

## Machine Learning Workflow

```text
Dataset
   ↓
Data Exploration
   ↓
Data Preprocessing
   ↓
Feature Engineering
   ↓
Train-Test Split
   ↓
Model Training
   ↓
Hyperparameter Tuning
   ↓
Performance Evaluation
   ↓
Feature Importance Analysis
```

---

## Data Preprocessing

The following preprocessing steps were performed:

- Missing value inspection
- Label Encoding of categorical variables
- Feature scaling using StandardScaler
- Target variable transformation
- Stratified train-test split (80:20)

### Feature Engineering

A new feature was created:

```python
ParentEduScore = (Medu + Fedu) / 2
```

This feature represents the combined educational background of both parents.

---

## Models Implemented

### 1. Logistic Regression

Used as a baseline classification model because of its simplicity, efficiency, and interpretability.

### 2. Decision Tree

Selected to capture nonlinear relationships and generate interpretable decision rules.

### 3. Random Forest

Selected as an ensemble learning approach to reduce overfitting and improve predictive performance.

---

## Hyperparameter Optimization

GridSearchCV with 5-Fold Cross Validation was used for model optimization.

### Best Decision Tree Parameters

```python
{
    'criterion': 'entropy',
    'max_depth': 5,
    'min_samples_split': 2
}
```

### Best Random Forest Parameters

```python
{
    'n_estimators': 100,
    'max_depth': 15,
    'min_samples_split': 5,
    'min_samples_leaf': 2
}
```

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Multiple metrics were used because accuracy alone may not fully capture model performance.

---

## Results

### Baseline Models

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|---------:|---------:|---------:|---------:|
| Logistic Regression | 86.08% | 95.65% | 83.02% | 88.89% |
| Decision Tree | 84.81% | 93.62% | 83.02% | 88.00% |
| Random Forest | 86.08% | 93.75% | 84.91% | 89.11% |

### Optimized Models

| Model | Accuracy | Precision | Recall | F1 Score |
|---------|---------:|---------:|---------:|---------:|
| Tuned Decision Tree | 83.54% | 93.48% | 81.13% | 86.87% |
| Tuned Random Forest | 87.34% | 95.74% | 84.91% | 90.00% |

### Best Performing Model

🏆 Tuned Random Forest

- Accuracy: 87.34%
- Precision: 95.74%
- Recall: 84.91%
- F1 Score: 90.00%

---

## Feature Importance

The Random Forest model identified the following as the most influential predictors:

| Feature | Importance |
|---------|---------:|
| G2 | 0.386 |
| G1 | 0.237 |
| failures | 0.053 |
| absences | 0.038 |
| age | 0.023 |
| ParentEduScore | 0.020 |
| goout | 0.020 |

Key observation:

Previous academic performance (G1 and G2) contributed more than 62% of the model's predictive capability.

---

## Project Structure

```text
student-performance-prediction-ml/
│
├── data/
│   └── student-mat.csv
│
├── notebooks/
│   └── Student_Performance_Prediction.ipynb
│
│
├── requirements.txt
│
├── README.md
│

```

---

## Software Requirements

- Python 3.x
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/student-performance-prediction-ml.git
```

Move into the project directory:

```bash
cd student-performance-prediction-ml
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Student_Performance_Prediction.ipynb
```

Run all cells sequentially.

---

## Key Findings

- Random Forest achieved the best overall performance.
- Previous academic performance was the strongest predictor of student success.
- Student absences and previous failures significantly influenced outcomes.
- Ensemble learning reduced overfitting observed in the Decision Tree model.
- Machine learning can effectively support educational decision-making and early intervention strategies.

---

## Limitations

- Small dataset size (395 students)
- Moderate class imbalance
- Limited educational variables
- Results may not generalize to all educational environments

---

## Future Work

Future improvements may include:

- Larger educational datasets
- XGBoost and LightGBM models
- Deep Learning approaches
- Explainable AI (SHAP, LIME)
- Real-time educational monitoring systems

---

## Author

Bilal Hassan Sulaiman

COEN807 Machine Learning Term Project

Department of Computer Engineering