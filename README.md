# 🫀 Heart Disease Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-green.svg)
![Dataset](https://img.shields.io/badge/Dataset-UCI%20Heart%20Disease-red.svg)

A machine learning project that predicts the presence of heart disease in patients using clinical features from the UCI Heart Disease dataset. Two classification models — **Random Forest** and **Logistic Regression** — are trained, evaluated, and compared.

---


## Overview

Heart disease is one of the leading causes of death worldwide. Early and accurate prediction can save lives by enabling timely medical intervention. This project applies supervised machine learning to clinical patient data to classify whether a patient has heart disease or not.

**Goal:** Build a binary classifier that predicts heart disease presence (`target = 1`) or absence (`target = 0`) from 13 clinical features.

---

## Dataset

**Source:** [UCI Machine Learning Repository — Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)

**File used:** `heart.csv` (Cleveland subset)

**Shape:** 303 rows × 14 columns

### Column Descriptions

| Column | Description |
|--------|-------------|
| `age` | Age of the patient (years) |
| `sex` | Sex (1 = male, 0 = female) |
| `cp` | Chest pain type (0–3) |
| `trestbps` | Resting blood pressure (mmHg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl (1 = true, 0 = false) |
| `restecg` | Resting ECG results (0–2) |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina (1 = yes, 0 = no) |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of peak exercise ST segment (0–2) |
| `ca` | Number of major vessels colored by fluoroscopy (0–3) |
| `thal` | Thalassemia type (1 = normal, 2 = fixed defect, 3 = reversible defect) |
| `target` | **Diagnosis** (1 = Heart Disease, 0 = No Heart Disease) |

---

## Project Structure

```
heart-disease-prediction/
│
├── heart.csv                    # Dataset
├── heart_disease_prediction.ipynb  # Main Jupyter Notebook
├── README.md                    # Project documentation
```

---

## Workflow

```
| Step | Stage | Details |
|:----:|-------|---------|
| 1 | 📂 **Load Dataset** | `heart.csv` — 303 rows × 14 columns |
| 2 | 🔍 **Exploratory Data Analysis** | Correlation Heatmap |
| 3 | ✂️ **Feature & Target Split** | 80/20 Train-Test, Stratified |
| 4 | ⚖️ **Feature Scaling** | StandardScaler |
| 5 | 🤖 **Train Models** | Random Forest + Logistic Regression |
| 6 | 📊 **Evaluate Models** | Accuracy · Sensitivity · Specificity · ROC-AUC |
| 7 | 🔎 **Feature Importance** | Pearson + RF Importances + LR Coefficients |
```

---

## Results

### Model Comparison

| Metric | Random Forest | Logistic Regression |
|--------|:---:|:---:|
| **Accuracy** | 83.6% | 86.9% |
| **Sensitivity (Recall)** | 82.8% | 87.9% |
| **Specificity** | 78.6% | 85.7% |
| **True Positives** | 29 | 29 |
| **False Negatives** | 4 | 4 |
| **False Positives** | 6 | 4 |
| **True Negatives** | 22 | 24 |

> ✅ **Logistic Regression outperforms Random Forest** on this dataset across all key metrics despite being a simpler model — likely due to the small dataset size and the linear separability of features.

---

### Confusion Matrices

**Random Forest**
```
              Predicted
              No Disease   Disease
Actual  No Disease  [ 22      6 ]
        Disease     [  4     29 ]
```

**Logistic Regression**
```
              Predicted
              No Disease   Disease
Actual  No Disease  [ 24      4 ]
        Disease     [  4     29 ]
```

---

## Feature Importance

### Pearson Correlation with Target (Top Features)

| Feature | Correlation | Direction |
|---------|:-----------:|:---------:|
| `cp` (Chest Pain) | 0.434 | Positive |
| `thalach` (Max Heart Rate) | 0.422 | Positive |
| `slope` | 0.346 | Positive |
| `exang` (Exercise Angina) | -0.437 | Negative |
| `oldpeak` (ST Depression) | -0.431 | Negative |
| `ca` (Major Vessels) | -0.392 | Negative |

### Random Forest Feature Importance (Top 5)

| Rank | Feature | Importance Score |
|------|---------|:---:|
| 1 | `thalach` | 0.118 |
| 2 | `cp` | 0.117 |
| 3 | `oldpeak` | 0.110 |
| 4 | `thal` | 0.109 |
| 5 | `ca` | 0.103 |

### Logistic Regression Coefficients (Top 5 by Magnitude)

| Rank | Feature | Coefficient |
|------|---------|:-----------:|
| 1 | `cp` | +0.896 |
| 2 | `ca` | -0.706 |
| 3 | `oldpeak` | -0.658 |
| 4 | `exang` | -0.640 |
| 5 | `sex` | -0.636 |

> **Note:** Negative coefficients in Logistic Regression indicate the feature *reduces* the probability of heart disease prediction.

---

## Key Findings

- **Chest pain type (`cp`)** is the single strongest predictor across all methods — patients with atypical or asymptomatic chest pain patterns show higher disease rates
- **Exercise-induced angina (`exang`)** and **ST depression (`oldpeak`)** are strong negative predictors, meaning their presence correlates with disease
- **Maximum heart rate (`thalach`)** — a lower max heart rate is associated with heart disease presence
- **Fasting blood sugar (`fbs`)** and **resting ECG (`restecg`)** are the weakest predictors in this dataset
- **Logistic Regression with `class_weight='balanced'`** outperforms Random Forest, suggesting the features have a reasonably linear relationship with the target

---

## Technologies Used

- **Python 3.8+**
- **pandas** — data loading and manipulation
- **numpy** — numerical operations
- **matplotlib / seaborn** — data visualization
- **scikit-learn** — machine learning models and evaluation metrics

---

## Limitations

- Dataset is relatively small (303 samples), which limits generalizability
- The Cleveland subset may not represent all demographics
- No hyperparameter tuning was performed on either model
- This project is for **educational purposes only** and should **not** be used for actual medical diagnosis

---

> ⚠️ **Disclaimer:** This model is a student project built for learning purposes. It is not a substitute for professional medical advice, diagnosis, or treatment.
  


    
  
