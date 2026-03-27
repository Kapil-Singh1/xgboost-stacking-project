# XGBoost Stacking Project 🚀

## 📌 Overview
This project demonstrates an end-to-end machine learning pipeline using:
- XGBoost
- Random Forest
- Linear Regression
- Optuna hyperparameter tuning
- Cross-validation
- Model stacking ensemble

The goal is to build a high-performance regression model using advanced ML techniques.

---

## 📊 Workflow

1. Data Loading
2. Data Preprocessing & Feature Engineering
3. Train-Validation Split
4. Hyperparameter Tuning (Optuna)
5. Cross-Validation
6. Model Stacking
7. Final Prediction
8. Submission File Generation

---

## 🧠 Models Used

- XGBoost Regressor
- Random Forest Regressor
- Linear Regression (Meta Model)

---

## ⚙️ Techniques Applied

- K-Fold Cross Validation
- Out-of-Fold Predictions
- Hyperparameter Optimization (Optuna)
- Early Stopping (XGBoost)
- Ensemble Learning (Stacking)

---

## 📁 Files in Repository

- `train.csv` → Training dataset  
- `test.csv` → Test dataset  
- `notebook.ipynb` → Full implementation  
- `submission.csv` → Final predictions  

---

## 🎯 Objective

To build a robust regression model by combining multiple models using stacking and optimizing them using Optuna.

---

## 🛠️ Requirements

```bash
pip install xgboost optuna scikit-learn pandas numpy
