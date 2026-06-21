# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting house prices using Machine Learning techniques. The objective is to build regression models that estimate house prices based on various property features such as area, number of bedrooms, bathrooms, parking availability, air conditioning, furnishing status, and location-related factors.

The project includes data exploration, preprocessing, visualization, model training, performance evaluation, and interpretation of results.

---

## 🎯 Objectives

* Analyze a real-world housing dataset.
* Clean and preprocess the data.
* Convert categorical data into numerical format.
* Train and compare multiple regression models.
* Evaluate model performance using standard metrics.
* Identify the most influential factors affecting house prices.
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
* Handled missing values where necessary.
* Converted categorical variables using One-Hot Encoding.
* Prepared the dataset for machine learning models.

### 3. Model Building

The dataset was split into **80% training data** and **20% testing data**.

The following regression models were trained and evaluated:

#### Linear Regression

A simple regression algorithm that models the relationship between input features and house prices using a linear equation.

#### Random Forest Regressor

An ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy.

#### Gradient Boosting Regressor

An advanced ensemble technique that builds models sequentially to reduce prediction errors and improve overall performance.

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

| Model                       | R² Score |
| --------------------------- | -------- |
| Linear Regression           | ~0.65    |
| Random Forest Regressor     | ~0.61    |
| Gradient Boosting Regressor | ~0.67    |

**Gradient Boosting Regressor achieved the highest R² score and provided the best predictive performance for this dataset.**

---

## 🔍 Key Insights

* Property area is the most influential factor affecting house prices.
* Houses with more bathrooms generally have higher prices.
* Air conditioning and parking availability positively impact house value.
* Houses located in preferred areas tend to be more expensive.
* Modern amenities significantly influence pricing decisions.
* Property size (area) showed the strongest relationship with house price.

---

## ✅ Conclusion

This project demonstrates the application of Machine Learning in house price prediction using a real-world housing dataset.

Among the evaluated models, **Gradient Boosting Regressor achieved the highest R² score of approximately 0.67**, followed by **Linear Regression (0.65)** and **Random Forest Regressor (0.61)**.

The analysis revealed that **area, bathrooms, air conditioning, parking availability, and number of stories** are the most important factors influencing house prices.

Model performance is highly dependent on the dataset. Since the dataset contains **545 records and a limited number of features**, the predictive accuracy is constrained by the available information. Therefore, the obtained results reflect the characteristics and limitations of the dataset rather than issues with model implementation.

These findings can help real estate businesses better estimate property values and focus on features that significantly influence pricing.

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

Machine Learning Internship Project – House Price Prediction
