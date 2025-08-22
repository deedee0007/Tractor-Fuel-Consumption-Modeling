#  Tractor Fuel Consumption Modeling

##  Project Overview

This project analyzes operational and engine metrics from agricultural machinery to model and predict **fuel consumption (`LitersPerHour`)**. It combines statistical analysis and machine learning to deliver a reliable, interpretable solution for optimizing field fuel usage.

---

##  Objectives

- Understand which engine and environmental factors influence fuel consumption
- Build predictive models to estimate `LitersPerHour` based on real-world telemetry
- Evaluate model performance using regression metrics and cross-validation
- Visualize feature importance to support operational decision-making

---

##  Data Preparation

- Removed missing values from selected features
- Detected outliers using both **Z-score** and **IQR methods**
- Retained full dataset after confirming minimal impact of outliers on core features

---

##  Exploratory Analysis

- Built multiple **OLS regression models** to interpret relationships
- Found that:
  - `Power` and `EngineSpeed` are strong predictors
  - `Torque` has a negative correlation with fuel usage
  - `IdleRatio`, `DeltaSlope`, and `EnvTemp` have weaker or mixed effects
- Identified multicollinearity using **VIF scores**, leading to a shift toward ML models

---

##  Machine Learning Pipeline

### 🔹 Feature Engineering
- `EfficiencyIndex = Power / (Torque + 0.01)`
- `ActiveTime = (1 - IdleRatio) × Minutes`

### 🔹 Model Used
- **Random Forest Regressor**
  - Handles non-linear patterns and outliers effectively
  - Trained on 8 features (6 raw + 2 engineered)

### 🔹 Performance
- **RMSE ≈ 1.80–2.00**
- **R² ≈ 0.30–0.36**
- **K-Fold Cross Validation (5 splits):**
  - Average RMSE: `2.08`
  - Std Dev: `0.17` → Indicates consistent performance across data splits

### 🔹 Feature Importance
Top drivers of fuel usage:
- `Power`
- `EngineSpeed`
- `EfficiencyIndex`
- `EnvTemp`


## 📊 Visualizations

- Feature importance barplot using Seaborn
- Model performance metrics printed for each fold
- Optional: SHAP or PDP plots for interpretability (future scope)


