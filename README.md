# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting house prices using Machine Learning techniques. The objective is to build regression models that estimate the price of a house based on various property features such as area, number of bedrooms, bathrooms, parking availability, air conditioning, furnishing status, and location-related factors.

The project includes data exploration, preprocessing, visualization, model training, performance evaluation, and interpretation of results.

---

## 🎯 Objectives

* Analyze a real-world housing dataset.
* Clean and preprocess the data.
* Convert categorical data into numerical format.
* Train Machine Learning regression models.
* Compare model performance.
* Identify the most important factors influencing house prices.
* Visualize relationships between features and house prices.

---

## 📊 Dataset Information

The dataset contains **545 records** and **13 attributes** describing different house characteristics.

### Features

* Area
* Bedrooms
* Bathrooms
* Stories
* Main Road Access
* Guest Room
* Basement
* Hot Water Heating
* Air Conditioning
* Parking
* Preferred Area
* Furnishing Status

### Target Variable

* **Price** (House Price)

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## 🔄 Project Workflow

### 1. Data Loading and Exploration

* Loaded the housing dataset using Pandas.
* Examined rows, columns, and data types.
* Identified features and target variable.
* Checked for missing values.

### 2. Data Cleaning and Preprocessing

* Removed duplicate records.
* Handled categorical variables using One-Hot Encoding.
* Prepared the dataset for machine learning models.

### 3. Model Building

Two regression models were trained and evaluated:

#### Linear Regression

A simple and efficient algorithm that establishes a linear relationship between input features and house prices.

#### Random Forest Regressor

An ensemble learning model that combines multiple decision trees to improve prediction accuracy.

### 4. Model Evaluation

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

### 5. Data Visualization

The following visualizations were created:

* Histogram of House Prices
* Correlation Heatmap
* Actual vs Predicted Price Scatter Plot

---

## 📈 Results

| Model                   | R² Score |
| ----------------------- | -------- |
| Linear Regression       | ~0.65    |
| Random Forest Regressor | ~0.61    |

**Linear Regression performed slightly better than Random Forest for this dataset.**

---

## 🔍 Key Insights

* Property area is the most influential factor affecting house prices.
* Houses with more bathrooms generally have higher prices.
* Air conditioning positively impacts house value.
* Parking availability contributes to higher property prices.
* Houses located in preferred areas tend to be more expensive.
* Modern amenities significantly influence pricing decisions.

---

## ✅ Conclusion

This project demonstrates the application of Machine Learning in real estate price prediction. By analyzing housing data and training regression models, it was possible to predict house prices with reasonable accuracy. The findings highlight that property size, amenities, and location-related features play a significant role in determining house value.

---

## 📂 Repository Structure

```text
HousePricePredication_Navyasree.M/
│
├── Housing.csv
├── analysis.ipynb
├── summary.docx
├── charts/
└── README.md
```

---

## 👩‍💻 Author

**Navyasree M**

Machine Learning Mini Project – House Price Prediction
