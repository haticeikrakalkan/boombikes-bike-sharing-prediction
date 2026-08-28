

## 📌 Project Workflow
1. **Data Understanding & Cleaning:** Inspected data structures, handled missing values, and dropped non-informative columns (`dteday`, `instant`).
2. **Exploratory Data Analysis (EDA):** Analyzed seasonal and monthly trends to understand peak rental periods.
3. **Feature Selection & Hygiene:** 
   - Dropped `atemp` due to extreme multicollinearity with `temp` ($r = 0.99$).
   - Excluded `casual` and `registered` columns to prevent **data leakage**.
4. **Data Prescaling:** Standardized features using `StandardScaler` (essential for SVR).
5. **Model Training & Optimization:** Built a Support Vector Regression (SVR) model with an RBF kernel and optimized hyperparameters (`C=1000`, `gamma=0.1`) using `GridSearchCV`.
6. **Model Evaluation & Error Analysis:** Evaluated performance via $R^2$ Score, MAE, RMSE, and visualized residuals.

---

## 📊 Model Performance Comparison

| Model | MAE | RMSE | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| Linear Regression | 691.65 | 949.41 | 0.7791 |
| **Support Vector Regression (SVR)** | **457.95** | **672.79** | **0.8891** |

---

## 📈 Key Insights & Visualizations
- **Temperature Impact:** `temp` is the strongest predictor for bike rentals; warmer weather significantly boosts demand.
- **Seasonal Trends:** Demand peaks heavily during summer and fall, while dropping noticeably in winter months.
- **Residual Analysis:** The error distribution is homoscedastic and centers around zero, confirming the stability and reliability of the SVR model.
