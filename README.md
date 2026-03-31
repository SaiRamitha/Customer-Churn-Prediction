# 📊 Customer Churn Prediction & Analysis

## 🚀 Project Overview

This project focuses on analyzing customer churn behavior and building a machine learning model to predict customers who are likely to leave a telecom service.

The goal is to help businesses reduce customer loss by identifying high-risk customers and understanding key factors influencing churn.

---

## 🧠 Problem Statement

Customer churn is a major challenge for telecom companies. Retaining existing customers is more cost-effective than acquiring new ones. This project aims to:

* Analyze customer data
* Identify churn patterns
* Predict churn using machine learning
* Estimate revenue loss due to churn

---

## 🛠️ Tech Stack

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Scikit-learn**
* **Power BI**

---

## 📂 Project Structure

```
Customer-Churn-Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── dashboard/
│   ├── cleaned_churn_data.csv
│   └── churn_dashboard.pbix
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## 🔍 Key Steps Performed

### 1. Data Cleaning

* Handled missing values in `TotalCharges`
* Converted categorical variables to numerical
* Removed unnecessary columns

### 2. Exploratory Data Analysis (EDA)

* Churn distribution analysis
* Churn vs Contract type
* Churn vs Monthly Charges
* Churn vs Tenure

### 3. Feature Engineering

* One-hot encoding for categorical variables
* Train-test split

### 4. Model Building

* Logistic Regression
* Random Forest

---

## 📈 Model Performance

| Model               | Accuracy | Recall (Churn) |
| ------------------- | -------- | -------------- |
| Logistic Regression | 82%      | 0.60           |
| Random Forest       | 80%      | 0.49           |

👉 Logistic Regression performed better for identifying churn customers.

---

## 💡 Key Insights

* Customers with **month-to-month contracts** churn more
* **Higher monthly charges** lead to higher churn
* **New customers (low tenure)** are more likely to churn
* Dataset is **imbalanced** (more non-churn customers)

---

## 💰 Business Impact

* Identified **₹1.39 lakh monthly revenue loss** due to churn
* Built a model to help proactively target high-risk customers

---

## 📊 Power BI Dashboard

The dashboard provides:

* Churn distribution
* Churn by contract type
* Revenue loss KPI
* Churn rate KPI

![Dashboard](images/dashboard.png)

---

## 🎯 Conclusion

This project demonstrates how data analysis and machine learning can be used to reduce customer churn and improve business decision-making.

---

## 🚀 Future Improvements

* Hyperparameter tuning
* Use advanced models (XGBoost, LightGBM)
* Deploy model using Streamlit
* Real-time churn prediction system

---

## 👤 Author

**Sai Ramitha**

---
