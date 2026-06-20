# 🚗 Car Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the selling price of a used car using Machine Learning algorithms. The model is trained on historical car data and analyzes factors such as manufacturing year, present price, kilometers driven, fuel type, seller type, and transmission type to estimate the car's selling price.

The project implements and compares two regression algorithms:

- Linear Regression
- Lasso Regression

---

## 🎯 Objectives

- Analyze and preprocess car price data.
- Build predictive machine learning models.
- Compare the performance of Linear Regression and Lasso Regression.
- Predict the selling price of a car based on user input features.

---

## 📊 Dataset Features

The dataset contains the following attributes:

| Feature | Description |
|-----------|-------------|
| Year | Manufacturing year of the car |
| Present_Price | Current ex-showroom price |
| Kms_Driven | Total kilometers driven |
| Fuel_Type | Petrol, Diesel, or CNG |
| Seller_Type | Dealer or Individual |
| Transmission | Manual or Automatic |
| Owner | Number of previous owners |
| Selling_Price | Target variable |

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## 📂 Project Workflow

### 1. Data Collection
Load the car dataset using Pandas.

### 2. Data Preprocessing
- Handle missing values
- Encode categorical features
- Select input and target variables

### 3. Train-Test Split
Split data into:
- Training Set (90%)
- Testing Set (10%)

### 4. Model Training

#### Linear Regression
Train a Linear Regression model to predict car prices.

#### Lasso Regression
Train a Lasso Regression model and compare performance.

### 5. Model Evaluation
Evaluate models using:

- R² Score (Coefficient of Determination)

### 6. Prediction
Predict selling prices for new car data.

---

## 📈 Machine Learning Models

### Linear Regression

Linear Regression establishes a linear relationship between input features and the target variable.

### Lasso Regression

Lasso Regression performs feature selection and regularization, helping reduce overfitting.

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/anjith66/car-price-prediction.git
