# Predict House Prices - Boston Housing Dataset

## Project Overview

This project aims to predict house prices using the Boston Housing Dataset, a classic dataset in machine learning. The goal is to build regression models that accurately estimate housing prices based on various features such as crime rate, number of rooms, accessibility to highways, and more.

## Dataset

The Boston Housing Dataset contains information collected by the U.S Census Service concerning housing in the area of Boston Mass. It includes 506 instances with 13 features and a target variable representing the median value of owner-occupied homes.

## Features

Some of the key features include:

- CRIM: Per capita crime rate by town
- ZN: Proportion of residential land zoned for lots over 25,000 sq.ft.
- INDUS: Proportion of non-retail business acres per town
- RM: Average number of rooms per dwelling
- AGE: Proportion of owner-occupied units built prior to 1940
- DIS: Weighted distances to five Boston employment centers
- TAX: Property tax rate per $10,000
- MEDV: Median value of owner-occupied homes in $1000s (target variable)

## Approach

1. **Data Preprocessing:** Handling missing values, feature scaling, and data cleaning.
2. **Exploratory Data Analysis (EDA):** Visualizing relationships between features and the target.
3. **Modeling:** Implemented regression models including:
   - Linear Regression
   - Random Forest Regressor
4. **Evaluation:** Used metrics such as Mean Squared Error (MSE) and R-squared (R²) to evaluate model performance.
5. **Insights:** Analyzed feature importance and model predictions.

## Technologies & Libraries Used

- Python  
- Pandas  
- NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  

## How to Run

1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/Predict-House-Prices-Boston-Dataset.git
Install dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Run the Jupyter notebook or Python scripts to reproduce the analysis and model training.

Results
Achieved an R² score of XX (replace with your score) on the test dataset.

The Random Forest model outperformed Linear Regression in predicting house prices.

Future Work
Experiment with other regression algorithms like Gradient Boosting, XGBoost.

Hyperparameter tuning for better accuracy.

Deploy the model as a web app for real-time prediction
