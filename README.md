# Multiple Linear Regression - Sales Prediction

## Project Overview

This project focuses on predicting sales using Multiple Linear Regression, a supervised machine learning algorithm.

The model uses multiple independent variables to predict the dependent variable (Sales). The project is implemented using Python and Scikit-learn.

## Dataset

Dataset: Sample - Superstore.csv

The dataset contains sales-related information about products and customer orders.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## Libraries Used

- pandas - Data manipulation and analysis
- numpy - Numerical operations
- scikit-learn - Machine learning model development
- matplotlib - Visualization library imported but not used in this project
- seaborn - Visualization library imported but not used in this project

## Project Workflow

1. Import Required Libraries
2. Load the Dataset
3. Explore the Dataset
4. Check Dataset Information
5. Check Missing Values
6. Select Independent and Dependent Variables
7. Split the Dataset into Training and Testing Sets
8. Create Multiple Linear Regression Model
9. Train the Model
10. Calculate Intercept and Coefficients
11. Predict Sales
12. Evaluate Model Performance

## Feature Selection

### Independent Variables (X)
- Quantity
- Discount

### Dependent Variable (Y)
- Sales

## Algorithm Used

Multiple Linear Regression

The regression model uses the following equation:

Sales = b0 + b1(Quantity) + b2(Discount)

Where:
- b0 represents the intercept
- b1 represents the coefficient of Quantity
- b2 represents the coefficient of Discount

## Model Training

The dataset is divided into training and testing sets using the train_test_split() function.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

The model is trained using the LinearRegression() algorithm from Scikit-learn.

## Model Evaluation

The model performance is evaluated using the following metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help measure the prediction errors and evaluate how well the model explains the variation in sales.

## Conclusion

This project demonstrates the implementation of Multiple Linear Regression for sales prediction using Python.

By using Quantity and Discount as independent variables, the model predicts Sales as the dependent variable.

The project provides practical experience in data preprocessing, feature selection, model training, prediction, and model evaluation using Scikit-learn.

## Author

Nandhini
