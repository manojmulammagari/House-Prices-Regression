# 🏠 Real Estate Automated Valuation Model (AVM) Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

> **The Business Problem:** Real estate firms need accurate, automated property valuations to advise sellers on optimal listing prices and minimize time-on-market. This project builds an end-to-end Machine Learning regression pipeline to predict the final selling price of residential homes based on 70+ property features.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-Learn, LightGBM, XGBoost
* **Data Processing:** Pandas, NumPy
* **Visualization:** Seaborn, Matplotlib

## 🏗️ Engineering Highlights
To ensure the model is robust and ready for production, I implemented the following engineering decisions:

* 📈 **Target Variable Transformation:** Identified a heavy right-skew in property prices (luxury outliers). Applied a natural log transformation (`np.log1p`) to the target variable to normalize the distribution, significantly improving the performance of linear models.
* ⚙️ **Scalable Preprocessing Pipelines:** Built automated Scikit-Learn `Pipeline` and `ColumnTransformer` architectures. Routed numerical features through `SimpleImputer` (median) and `StandardScaler`, and categorical features through `SimpleImputer` (mode) and `OneHotEncoder`, ensuring consistent preprocessing for live data.
* 🔄 **Systematic Model Evaluation:** Engineered a custom cross-validation loop to test multiple algorithms (Ridge, Lasso, ElasticNet, LightGBM, XGBoost, Random Forest) against various scaler and encoder combinations simultaneously.
* 🎯 **Hyperparameter Tuning:** Utilized `GridSearchCV` to optimize the penalty term (alpha) for Ridge Regression across 5-fold cross-validation.

## 📊 Results & Error Analysis

| Category | Outcome |
| :--- | :--- |
| **Winning Model** | Ridge Regression |
| **Evaluation Metric** | Root Mean Squared Log Error (RMSLE) |

* 🔍 **Error Diagnostics:** Residual analysis (predicted vs. actual) confirmed the model's accuracy on average-priced homes. The residual distribution identified higher variance in the ultra-luxury segment, providing a clear roadmap for future model iteration and feature engineering.
