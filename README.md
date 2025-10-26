# 📊 Customer Churn Prediction

Predict whether a customer will stop using a company's service (telecom churn) using **machine learning**. This project demonstrates **data cleaning, feature engineering, model training, and evaluation** with **Logistic Regression** and **Random Forest** classifiers.

---

## 🧩 Project Overview

- **Goal:** Predict customer churn and identify key factors contributing to churn  
- **Dataset:** [Telco Customer Churn](https://www.kaggle.com/blastchar/telco-customer-churn)  
- **Key Skills:** Logistic Regression, Random Forest, Feature Engineering, EDA, Model Evaluation  

---

## 🔍 Dataset Features

- **Customer Info:** Gender, SeniorCitizen, Partner, Dependents  
- **Account Info:** Tenure, Contract type, Payment method, Paperless billing  
- **Services Used:** Phone service, Internet service, Streaming, Tech support  
- **Target Variable:** `Churn` (Yes/No)

---

## ⚙️ Technologies Used

- **Python:** pandas, numpy, matplotlib, seaborn  
- **Machine Learning:** scikit-learn (Logistic Regression, Random Forest)  
- **Environment:** Jupyter Notebook  

---

## 🛠️ Setup Instructions

1. **Clone the repository**

    ```bash
    git clone https://github.com/MRFAYAZ/Customer-Churn-Prediction.git
    cd Customer-Churn-Prediction
    ```

2. **Create a virtual environment**

    ```bash
    python -m venv venv
    source venv/bin/activate   # Linux/Mac
    venv\Scripts\activate      # Windows
    ```

3. **Install dependencies**

    ```bash
    pip install -r requirements.txt
    ```

4. **Run the notebook**

    Open `Customer_Churn_Prediction.ipynb` in Jupyter Notebook.

---

## 📈 Project Workflow

- **Data Loading & Exploration:**  
  Inspect dataset shape, columns, and missing values

- **Data Cleaning & Preprocessing:**  
  Handle missing values, convert numeric columns, encode categorical variables, create binary target column `Churn_binary`

- **Exploratory Data Analysis (EDA):**  
  Churn distribution, Tenure vs Churn, Correlation heatmap

- **Model Training:**  
  Logistic Regression, Random Forest

- **Evaluation Metrics:**  
  ROC-AUC Score, F1-Score, Confusion Matrices & ROC curves

- **Feature Importance:**  
  Identify top factors influencing churn prediction

---

## 📊 Results

| Model               | ROC-AUC | F1-Score |
|--------------------|---------|----------|
| Logistic Regression| ~0.82   | ~0.61    |
| Random Forest      | ~0.86   | ~0.65    |

> Random Forest performed slightly better due to capturing non-linear patterns.

---

## 🎨 Visualizations

- Confusion Matrices for both models  
- ROC Curves for Logistic Regression & Random Forest  
- Feature Importance from Random Forest  

---

## 🏁 Conclusion

- Both models are effective for churn prediction  
- Random Forest gives higher performance metrics and interpretable feature importance  
- Key features affecting churn: `tenure`, `MonthlyCharges`, `Contract type`

---

## 👤 Author

**Shaik Fayaz (MRFAYAZ)**  
_Data Engineering Enthusiast_
