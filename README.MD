#  House Price Prediction using Machine Learning

## Project Overview

This project aims to predict house sale prices using machine learning techniques. The workflow includes data exploration, preprocessing, exploratory data analysis (EDA), feature engineering, model training, and performance evaluation.

The dataset used is the **House Prices: Advanced Regression Techniques** dataset from Kaggle.

---

## Dataset

- **Source:** Kaggle – House Prices: Advanced Regression Techniques
- **Target Variable:** `SalePrice`
- **Number of Features:** 81
- **Task:** Regression

---

## Objectives

- Explore and understand the dataset.
- Handle missing values.
- Perform Exploratory Data Analysis (EDA).
- Encode categorical variables.
- Normalize numerical features.
- Train multiple regression models.
- Compare model performance using RMSE.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Understanding

- Dataset overview
- Data types
- Statistical summary
- Duplicate values
- Missing values
- Target variable distribution

### 2. Data Preparation

- Missing value imputation
- Feature scaling using Min-Max Scaler
- One-Hot Encoding
- Train/Test split

### 3. Exploratory Data Analysis (EDA)

#### Univariate Analysis

- SalePrice Distribution
- Overall Quality Distribution
- Living Area Distribution
- Lot Area Distribution

#### Bivariate Analysis

- SalePrice vs OverallQual
- SalePrice vs GrLivArea
- SalePrice vs GarageCars
- SalePrice vs YearBuilt

#### Correlation Analysis

- Correlation Matrix
- Most Correlated Features

#### Outlier Detection

- SalePrice
- GrLivArea
- LotArea

### 4. Machine Learning Models

- Linear Regression
- Support Vector Regression (SVR)
- Random Forest Regressor

### 5. Model Evaluation

Performance was evaluated using **Root Mean Squared Error (RMSE)**.

---

## Results

The RMSE values of the different models were compared to identify the best-performing algorithm.

Random Forest achieved the best predictive performance among the tested models.

---

## Key Insights

- House quality (OverallQual) has the strongest impact on house prices.
- Living area (GrLivArea) is highly correlated with SalePrice.
- Garage capacity also positively influences house prices.
- Some variables contain significant outliers.
- Most houses are sold within a moderate price range, while only a few luxury properties have very high prices.

---

## Author

**Salma**
