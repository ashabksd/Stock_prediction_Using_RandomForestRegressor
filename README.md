# 📈 Stock Prediction Using Random Forest Regressor

In this Python machine learning project, I delve into predicting the future price of a stock using a **Random Forest Regressor**.  
The primary goal is to build a model that can effectively forecast stock prices based on historical data.

---

## 🧠 Description

This project demonstrates how machine learning can be applied to **stock price prediction** using past trading data.  
The **Random Forest Regressor**, an ensemble learning method from scikit-learn, is used to model and predict future stock closing prices.

---

## 🧩 Steps Involved

### 1️⃣ Collect and Clean the Data  
- The stock data is collected from a CSV file named **`stock_data.csv`**.  
- The data is loaded into a **Pandas DataFrame**.  
- Missing values are identified and dropped to ensure dataset integrity and reliability.  

### 2️⃣ Look at the Data  
- A quick inspection of the dataset is performed to understand its structure, including features such as **Open**, **High**, **Low**, **Close**, and **Volume**.  
- Summary statistics and data types are checked to prepare for further analysis.

### 3️⃣ Show the Data Visually  
- The stock’s **closing prices** are plotted against the **date** using **Matplotlib**, providing a clear visualization of price trends over time.  
- This step helps in identifying general trends and potential volatility in the stock.

### 4️⃣ Create the Model  
- A **RandomForestRegressor** model is created using scikit-learn’s `ensemble` module.  
- This model leverages multiple decision trees to achieve robust predictions and reduce overfitting.

### 5️⃣ Train the Model  
- The model is trained using historical data.  
- Features (**Open**, **High**, **Low**, **Volume**) and the target variable (**Close**) are defined.  
- The training process fits the model to the data, allowing it to learn relationships between input variables and closing prices.

### 6️⃣ Test the Model  
- The trained model is tested on the dataset to evaluate its predictive performance.  
- The model’s **R² score** is computed, where a score closer to **1.0** indicates strong predictive capability.

### 7️⃣ Make the Predictions  
- Finally, the model predicts the stock’s **next closing price** based on the latest available data.  
- The predicted value is compared with the actual closing price to validate model accuracy.

---

## 📦 Libraries and Tools Used

| Library | Purpose |
|----------|----------|
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **scikit-learn** | Machine learning (RandomForestRegressor, model evaluation) |

---
### 7️⃣ Data
-Data Set included in **Data** file.
