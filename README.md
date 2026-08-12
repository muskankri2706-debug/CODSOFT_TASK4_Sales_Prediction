# Sales Prediction Using Python

## Project Overview

Sales prediction is the process of forecasting sales based on factors that influence customer purchasing behavior.

In this project, Machine Learning is used to predict sales based on advertising expenditure on TV, Radio, and Newspaper.

A Linear Regression model is trained on historical advertising data and evaluated using different regression metrics.

## Objectives

- Analyze the relationship between advertising expenditure and sales.
- Build a Machine Learning model to predict sales.
- Evaluate the performance of the model.
- Analyze the impact of different advertising channels on sales.
- Predict sales for new advertising budgets.

## Dataset

The dataset contains advertising expenditure and corresponding sales information.

### Features

| Feature | Description |
|---|---|
| TV | Advertising expenditure on TV |
| Radio | Advertising expenditure on Radio |
| Newspaper | Advertising expenditure on Newspaper |
| Sales | Target variable representing sales |

Target Variable: `Sales`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
- VS Code

## Project Structure

```text
Sales_Prediction_CODSOFT_TASK4/
│
├── Sales_Prediction.ipynb
├── sales_prediction_model.pkl
├── README.md
└── advertising.csv


## Project Workflow

```text
Dataset
   ↓
Data Exploration
   ↓
Data Visualization
   ↓
Feature and Target Selection
   ↓
Train-Test Split
   ↓
Linear Regression
   ↓
Predictions
   ↓
Model Evaluation
   ↓
New Data Prediction
   ↓
Model Saving