# RCA-activity-1-AD3228
# Car Price Prediction Using Multiple Linear Regression

## 1. Project Overview

This project uses **Multiple Linear Regression** to estimate the selling price of a used car. It takes vehicle details such as car age, kilometers driven, present price, fuel type, transmission type, owner count, and seller type as input and predicts the estimated selling price.

The project is implemented in Python using a Jupyter Notebook / Google Colab.

## 2. Dataset

- **Dataset Name:** CarDekho Dataset
- **Initial Dataset Size:** 301 rows and 9 columns
- **Target Column:** `Selling_Price`
- **Dataset Source:** [CarDekho Dataset on GitHub](https://github.com/pujarisurakshashankar/car-market-trend-analysis)
- **CSV File:** [CarDekho_Dataset.csv](https://raw.githubusercontent.com/pujarisurakshashankar/car-market-trend-analysis/main/data/CarDekho_Dataset.csv)

Selling prices and present prices are represented in lakhs in the dataset.

## 3. Features Used

The model uses the following seven input features:

| Feature | Description |
|---|---|
| Car_Age | Age of the car in years |
| Kms_Driven | Total kilometers driven |
| Present_Price | Current/showroom price in lakhs |
| Fuel_Type | Fuel category of the car |
| Transmission | Transmission type |
| Owner | Number of previous owners |
| Seller_Type | Type of seller |

**Target Variable:** Selling_Price

## 4. Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- IPyWidgets
- Jupyter Notebook
- Google Colab

## 5. Project Workflow

1. Load the CarDekho dataset.
2. Inspect the dataset, columns, data types, missing values and duplicate rows.
3. Remove duplicate records.
4. Calculate car age using the manufacturing year.
5. Handle missing and invalid values.
6. Visualize the relationship between car age and selling price.
7. Visualize the relationship between kilometers driven and selling price.
8. Separate input features (X) and target variable (y).
9. Handle missing numerical and categorical values.
10. Apply OneHotEncoder to categorical features.
11. Split the dataset into training and testing sets using an 80:20
