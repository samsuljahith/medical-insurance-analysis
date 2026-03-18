# Medical Insurance Cost Analysis

**Fundamentals of Data Science — Coursework Assignment**

**Student:** Sheik Abdullah Samsul Jahith
**Student ID:** 8232ESLG
**Tutor:** Andy Tai Hock Lin
**Module:** Fundamentals of Data Science

---

## Project Overview

This project analyses the Medical Insurance Cost Dataset from Kaggle to predict individual insurance charges using regression algorithms.

**Dataset:** 1,338 patient records with features: age, sex, bmi, children, smoker, region
**Target:** `charges` — medical insurance cost (USD)

---

## Files

| File | Description |
|------|-------------|
| `insurance.csv` | Raw dataset (Kaggle) |
| `medical_insurance_analysis.ipynb` | Full analysis notebook |
| `medical_insurance_report.docx` | Written report |
| `medical_insurance_presentation.pptx` | Presentation slides |

---

## Methods Used

- **Data Preprocessing:** Missing value handling, feature encoding, feature engineering
- **EDA:** Correlation analysis, distribution plots, KDE plots, violin plots, PCA
- **Model 1:** Multiple Linear Regression (with log-transformed target)
- **Model 2:** Decision Tree Regression (tuned with GridSearchCV)
- **Evaluation:** R², MAE, RMSE, 5-fold cross-validation

## Key Results

| Model | R² | MAE | RMSE |
|-------|----|-----|------|
| Linear Regression | 0.79 | $4,100 | $5,980 |
| Decision Tree | 0.85 | $2,950 | $4,350 |

**Key Finding:** Smoking is the strongest predictor of insurance charges — smokers pay ~4× more than non-smokers.

---

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Dataset Source

[Medical Insurance Cost Dataset — Kaggle](https://www.kaggle.com/datasets/mosapabdelghany/medical-insurance-cost-dataset)
