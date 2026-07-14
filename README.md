# Salary Prediction Using Machine Learning

## Overview

This project demonstrates the use of supervised machine learning algorithms to predict employee salaries based on various input features. The workflow includes data preprocessing, model training, hyperparameter tuning, and performance evaluation using regression techniques.

The project compares the performance of two machine learning models:

* Linear Regression
* Decision Tree Regression (with Hyperparameter Tuning using GridSearchCV)

## Features

* Data preprocessing and categorical feature encoding
* Train-test data splitting
* Linear Regression model implementation
* Decision Tree Regression model implementation
* Hyperparameter optimization using GridSearchCV
* Model evaluation using multiple regression metrics
* Performance comparison between models

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Dataset

The project uses a salary dataset (`Salaries.csv`) containing employee-related information and salary values.

**Target Variable:**

* Salary

**Input Features:**

* Various employee attributes available in the dataset

## Project Workflow

### 1. Data Loading

The dataset is loaded using Pandas and inspected for analysis.

### 2. Data Preprocessing

* Categorical features are encoded using LabelEncoder.
* Features and target variables are separated.

### 3. Train-Test Split

The dataset is divided into:

* 80% Training Data
* 20% Testing Data

### 4. Linear Regression

A Linear Regression model is trained and evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

### 5. Decision Tree Regression

A Decision Tree Regressor is trained with hyperparameter tuning using GridSearchCV to find the optimal:

* Maximum Depth
* Minimum Samples Split
* Minimum Samples Leaf

### 6. Model Evaluation

Both models are evaluated and compared using:

* MAE (Mean Absolute Error)
* MSE (Mean Squared Error)
* R² Score

## Evaluation Metrics

### Mean Absolute Error (MAE)

Measures the average magnitude of prediction errors.

### Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted values.

### R² Score

Represents how well the model explains the variance in salary data.

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/salary-prediction-ml.git
```

Navigate to the project directory:

```bash
cd salary-prediction-ml
```

Install the required dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## Usage

1. Place the `Salaries.csv` file in the project directory.
2. Open the Jupyter Notebook.
3. Run all cells sequentially.
4. Review the evaluation metrics and compare model performance.

## Project Structure

```text
Salary-Prediction-ML/
│
├── Salaries.csv
├── Salary_Prediction.ipynb
├── README.md
└── requirements.txt
```

## Future Improvements

* Implement Random Forest Regression
* Add XGBoost and Gradient Boosting models
* Perform feature selection and feature engineering
* Deploy the model using Streamlit or Flask
* Create interactive visualizations and dashboards

## Learning Outcomes

Through this project, you will learn:

* Data preprocessing techniques
* Regression-based machine learning
* Hyperparameter tuning with GridSearchCV
* Model evaluation and comparison
* End-to-end machine learning workflow

## Author

**Enakshy Mondal**

Machine Learning and AI Enthusiast | Exploring Data Science, Deep Learning, and AI Engineering Projects.
