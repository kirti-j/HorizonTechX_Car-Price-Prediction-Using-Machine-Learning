#  Car Price Prediction Using Machine Learning

## 📌 Project Overview

This project aims to predict the selling price of cars using Machine Learning techniques. The model is trained on various automobile features such as engine size, horsepower, mileage, fuel type, car dimensions, and brand information to estimate vehicle prices accurately.

The project follows a complete Data Science workflow including Data Cleaning, Exploratory Data Analysis (EDA), Feature Engineering, Model Building, and Model Evaluation.

---

## 🎯 Objective

Develop a regression-based machine learning model capable of predicting car prices based on vehicle specifications and characteristics.

---

## 📂 Dataset Information

**Dataset:** Car Price Prediction Dataset

**Target Variable:**

* `price`

**Features Include:**

* Brand
* Fuel Type
* Aspiration
* Car Body Type
* Drive Wheel
* Engine Type
* Engine Size
* Horsepower
* Mileage (City MPG & Highway MPG)
* Wheelbase
* Car Dimensions
* Curb Weight
* Compression Ratio
* Fuel System
* And other automobile specifications

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* Git & GitHub

---

## 📊 Project Workflow

### 1. Data Cleaning

* Removed unnecessary columns
* Extracted car brand information
* Corrected brand name inconsistencies
* Checked for missing values
* Checked for duplicate records

### 2. Exploratory Data Analysis (EDA)

* Price distribution analysis
* Brand-wise price comparison
* Correlation analysis
* Outlier detection
* Relationship analysis between features and price

### 3. Feature Engineering

* Label encoding for categorical features
* Log transformation on target variable
* Multicollinearity analysis using VIF
* Feature scaling using StandardScaler
* Creation of machine-learning-ready dataset

### 4. Model Training

Implemented:

* Linear Regression
* Random Forest Regressor

### 5. Model Evaluation

Evaluated models using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 📈 Key Insights

* Engine Size is one of the strongest predictors of car price.
* Horsepower has a significant positive impact on vehicle price.
* Curb Weight strongly influences pricing.
* Fuel efficiency (MPG) generally has an inverse relationship with price.
* Premium brands command significantly higher prices than economy brands.

---

## 🤖 Machine Learning Models

### Linear Regression

Used as a baseline model to understand linear relationships between features and car prices.

### Random Forest Regressor

Selected as the final model due to its superior performance in capturing complex non-linear relationships.

---

## 📊 Model Performance

| Model                   | Evaluation Metric |
| ----------------------- | ----------------- |
| Linear Regression       | R² Score          |
| Random Forest Regressor | R² Score          |

*Random Forest achieved the best overall predictive performance.*

```

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/car-price-prediction.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open notebooks sequentially:

1. Data Cleaning
2. EDA
3. Feature Engineering
4. Model Training

---

## 🔮 Future Improvements

* Hyperparameter Tuning
* XGBoost Implementation
* Streamlit Web Application
* Model Deployment
* Real-time Price Prediction Interface
* Cross Validation
* Advanced Feature Selection Techniques

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Regression Modeling
* Model Evaluation
* Machine Learning Workflow
* Git & GitHub Version Control

---

## 👨‍💻 Author

**Kirti Jadhav**

BCA Student | Aspiring Data Analyst & Data Scientist

