README.md

# 🔥 Wildfire Prediction Using Machine Learning

This project builds a machine learning pipeline to predict the occurrence of wildfires using meteorological and fire weather index data. The system leverages multiple fire risk indices such as **FWI, KBDI, FFDI, and MDF** along with weather features to classify whether a fire is likely to occur.

The project handles **large-scale data**, **class imbalance**, performs **feature engineering**, and evaluates multiple ML models including **Random Forest** and **XGBoost**.

---

## 📌 Problem Statement

Wildfires cause massive environmental and economic damage every year. Early prediction using weather and fire index data can help authorities take preventive action.

Goal:
> Predict whether a wildfire will occur based on meteorological conditions and fire risk indices.

---

## 📊 Dataset

- Merged weather and fire dataset (~200,000 sampled rows)
- Features include:
  - Temperature, humidity, wind, etc.
  - Fire indices:
    - **FWI** (Fire Weather Index)
    - **KBDI** (Keetch–Byram Drought Index)
    - **FFDI** (Forest Fire Danger Index)
    - **MDF** (Modified Drought Factor)

Target variable:
- `Fire_Binary` (0 = No fire, 1 = Fire)

---

## 🧠 ML Pipeline

1. Data loading and sampling
2. Data cleaning and preprocessing
3. Feature engineering
4. Handling class imbalance using **SMOTE**
5. Train-test split
6. Feature scaling
7. Model training:
   - Random Forest Classifier
   - Random Forest Regressor
   - XGBoost
8. Threshold optimization for indices (FWI, KBDI, FFDI, MDF)
9. Evaluation using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - MAE, MSE

---

## 🏗️ Models Used

- RandomForestClassifier
- RandomForestRegressor
- XGBoost

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

---

## 📊 Visualizations

- Correlation heatmaps
- Feature distributions
- Model performance plots
- Threshold analysis plots

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Matplotlib, Seaborn, Plotly

---
## Results Summary

- Random Forest Classifier — Accuracy: 0.81  
- XGBoost — F1 Score: 0.75
   
---
## ▶️ How to Run

### Option 1: Google Colab (Recommended)
1. Upload the notebook
2. Upload the dataset file
3. Run all cells

### Option 2: Local

```bash
pip install -r requirements.txt
jupyter notebook
