# House Price Predictor - Linear Regression

This project implements a **Linear Regression** model to predict house sale prices based on various residential features. It includes a comprehensive data cleaning pipeline, feature engineering through one-hot encoding, and visual performance analysis.

---

## 🚀 Project Overview
The goal is to predict the `SalePrice` of homes using the Ames Housing dataset (commonly used in Kaggle competitions). The project focuses on handling missing data, aligning features between training and testing sets, and evaluating model residuals.

### Key Features:
*   **Data Imputation:** Custom logic for categorical (None) and numerical (0) missing values.
*   **Feature Engineering:** Neighborhood-based median imputation for `LotFrontage` and one-hot encoding for categorical variables.
*   **Model:** Linear Regression with feature alignment to ensure training/testing consistency.
*   **Evaluation:** Performance measured using Root Mean Squared Error (RMSE) and residual analysis.

---

## 🛠️ Tech Stack
*   **Language:** Python 3.x
*   **Libraries:** 
    *   `pandas` & `numpy` (Data manipulation)
    *   `scikit-learn` (Modeling and Preprocessing)
    *   `matplotlib` & `seaborn` (Visualization)

---

## 📊 Model Performance
The model was evaluated using an 80/20 train-validation split:
*   **Validation RMSE:** ~65,427.11
*   **Prediction Range:** $9,344 to $704,858
*   **Mean Predicted Price:** ~$181,382

---

## 🏗️ Workflow

### 1. Data Cleaning
*   **Categorical:** Features like `PoolQC` and `Alley` filled with "None".
*   **Numerical:** Features like `GarageArea` and `MasVnrArea` filled with 0.
*   **Special Logic:** `LotFrontage` filled based on the median of its specific `Neighborhood`.

### 2. Feature Alignment
Since one-hot encoding creates many columns, the `X.align()` method is used to ensure the `test` set has the exact same columns as the `train` set, preventing errors during prediction.

### 3. Visualizations Included
*   **Actual vs. Predicted Plot:** To check for linear correlation.
*   **Residual Distribution:** To check if errors are normally distributed.
*   **Residuals vs. Predicted:** To identify patterns in prediction errors (homoscedasticity).

---

## 📂 Project Structure
```text
├── train.csv           # Training data with SalePrice
├── test.csv            # Test data for predictions
├── house_pricing.ipynb # Main analysis and modeling script
├── submission.csv      # Final predicted prices
└── README.md           # Project documentation
