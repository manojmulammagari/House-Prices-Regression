<div align="center">

# 🏠 Real Estate Automated Valuation Model (AVM) Pipeline
**An End-to-End Machine Learning Regression Architecture**

[![Python Version](https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-F7931E.svg?style=for-the-badge&logo=scikit-learn)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/Model-XGBoost-blue.svg?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![Pandas](https://img.shields.io/badge/Data-Pandas-150458.svg?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)

*Predicting residential property prices with high-dimensional feature engineering and robust regression pipelines.*

[**View Code**](https://github.com/manojmulammagari/House-Prices-Regression) • [**Report Bug**](https://github.com/manojmulammagari/House-Prices-Regression/issues) • [**Request Feature**](https://github.com/manojmulammagari/House-Prices-Regression/issues)

</div>

---

## 📖 Table of Contents
- [Business Problem](#-business-problem)
- [System Architecture](#-system-architecture)
- [Engineering Highlights](#-engineering-highlights)
- [Model Performance & Diagnostics](#-model-performance--diagnostics)
- [Tech Stack](#-tech-stack)
- [Future Roadmap](#-future-roadmap)

---

## 🎯 Business Problem
Real estate firms require accurate, automated property valuations to advise sellers on optimal listing prices, maximize ROI, and minimize time-on-market. 

This project builds an end-to-end Machine Learning regression pipeline capable of predicting the final selling price of residential homes by evaluating **70+ complex property features**—ranging from square footage and neighborhood zoning to granular details like masonry veneer types and basement quality.

---

## ⚙️ System Architecture

The pipeline is designed for scalability and production readiness, seamlessly handling missing values, categorical encoding, and feature scaling automatically via Scikit-Learn `ColumnTransformer` and `Pipeline` objects.

1. **Data Ingestion:** Loading 70+ numerical and categorical features.
2. **Target Transformation:** Normalizing the highly right-skewed price distribution.
3. **Automated Preprocessing:**
   - *Numerical Data:* `SimpleImputer` (median) $\rightarrow$ `StandardScaler`
   - *Categorical Data:* `SimpleImputer` (mode) $\rightarrow$ `OneHotEncoder` (handling unknown categories)
4. **Model Training & Tuning:** Evaluating multiple algorithms (Ridge, Lasso, ElasticNet, LightGBM, XGBoost, Random Forest) simultaneously using custom cross-validation loops.
5. **Evaluation:** Scoring performance via Root Mean Squared Log Error (RMSLE).

---

## 🧠 Engineering Highlights

### 📈 Target Variable Transformation
Real estate pricing data is historically heavily right-skewed due to luxury property outliers. To normalize the distribution and satisfy the foundational assumptions of linear models, a natural log transformation was applied to the target variable:
    
$$ y_{trans} = \ln(1 + y) $$

*   **Impact:** This stabilization significantly improved the predictive accuracy and residual spread of the linear regression models.

### 🎯 Hyperparameter Optimization
Utilized `GridSearchCV` to systematically hunt for the optimal penalty term ($\alpha$) for Ridge Regression across 5-fold cross-validation, ensuring the model generalizes effectively to unseen properties without overfitting the high-dimensional feature space.

---

## 📊 Model Performance & Diagnostics

Extensive cross-validation determined the best performing model architecture:

| Category | Outcome |
| :--- | :--- |
| **Winning Model** | **Ridge Regression** |
| **Evaluation Metric** | Root Mean Squared Log Error (RMSLE) |

### 🔍 Error Diagnostics & Residual Analysis
Residual analysis (Predicted vs. Actual) confirmed tight model accuracy on average-priced and mid-tier homes. The residual distribution identified higher variance specifically in the ultra-luxury segment, providing a clear and actionable roadmap for future model iteration and targeted feature engineering.

---

## 🛠️ Tech Stack

| Category | Technologies Used |
| :--- | :--- |
| **Language** | Python |
| **Machine Learning** | Scikit-Learn, LightGBM, XGBoost |
| **Data Engineering** | Pandas, NumPy |
| **Visualization** | Seaborn, Matplotlib |

---

## 🚀 Future Roadmap
- [ ] **Advanced Feature Engineering:** Create polynomial features to capture non-linear relationships (e.g., `OverallQual * GrLivArea`).
- [ ] **Ensemble Methods:** Develop a Stacking Regressor combining Ridge, LightGBM, and XGBoost to tackle the variance identified in the ultra-luxury housing segment.
- [ ] **API Deployment:** Wrap the Scikit-Learn inference pipeline in a FastAPI application for real-time property valuation serving.

---
<div align="center">
<i>Engineered by Manoj</i>
</div>
