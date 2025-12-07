# Superstore-Profit-Prediction-Using-Machine-Learning

Superstore Profit Prediction — Machine Learning Regression Project
This project applies multiple machine learning regression models to **predict Profit** from the Superstore dataset.
It includes end-to-end steps: data cleaning, feature engineering, EDA, model building, and evaluation.

Project Objective

To build a machine learning model that accurately **predicts the Profit** of an order using features such as
Sales, Quantity, Discount, Category, Region, Segment, and Sub-Category.

Dataset Overview

Target Variable:

* `Profit`

Features Used:

* Ship Mode
* Segment
* Region
* Category
* Sub-Category
* Sales
* Quantity
* Discount


 1. Data Cleaning & Preprocessing

* Checked for **missing values**
* Removed **duplicate records**
* Identified and analyzed **outliers**
* Created a log-transformed feature:
  `sales_log = log1p(Sales)` to reduce skewness
* Applied **One-Hot Encoding** for categorical features
* Dropped the original `Sales` column after transformation
* Ensured train & test sets have aligned feature columns


2. Exploratory Data Analysis (EDA)

* Univariate analysis to understand distributions
* Bivariate analysis to identify relationships
* Observed heavy skew in Sales & Profit
* Discount and Category had strong impact on Profit


3. Model Building

Trained the following regression models:

* Linear Regression**
* Decision Tree Regressor**
* Random Forest Regressor**
* Support Vector Regressor (SVR)**
* XGBoost Regressor**

Performed an 80-20 train-test split** for validation.


 4. Evaluation Metrics

Models were evaluated using:
RMSE (Root Mean Squared Error)
R² Score

5. Best Model

XGBoost Regressor
Why?
 Lowest RMSE
 Highest R² score (~0.89)
 Handles non-linearity, outliers, and high-dimensional encoded data better than other models
It provides the most accurate and stable Profit predictions.

6. Final Results Summary

| Model                   | RMSE      | R² Score   |
| ----------------------- | --------- | ---------- |
| Linear Regression       | 177.69    | -0.0112    |
| Decision Tree Regressor | 104.77    | 0.6485     |
| Random Forest Regressor | 83.08     | 0.7790     |
| SVR                     | 174.04    | 0.0299     |
| XGBoost Regressor       | 58.19     | 0.8916     |


 Future Improvements

* Hyperparameter tuning for better accuracy
* Feature selection to reduce model complexity
* Using cross-validation for more robust results
* Adding business insights from predicted profit

Tech Stack

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Matplotlib / Seaborn

Conclusion

This project demonstrates a complete regression workflow and shows that **XGBoost** is the best model for predicting store-level profit. It can help businesses optimize pricing, discount strategies, and product management decisions.
