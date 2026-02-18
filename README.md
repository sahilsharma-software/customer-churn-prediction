# Customer Churn Prediction (Machine Learning Project)

## 📌 Project Overview

This project predicts whether a customer will leave a company (churn) using Machine Learning.
The goal is to help businesses identify customers at risk and improve retention strategies.

## 🎯 Objective

* Analyze telecom customer data
* Handle imbalanced dataset
* Train a classification model
* Predict customer churn accurately

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

## 📂 Dataset Information

* Customer churn dataset used for training and testing
* Target variable: **Churn (0 = No, 1 = Yes)**
* Dataset was imbalanced:

  * Non-churn: 4139
  * Churn: 1495

## ⚙️ Data Preprocessing

* Feature scaling applied (mean ≈ 0, std ≈ 1)
* Handled class imbalance using class_weight="balanced"
* Train-test split used

## 🤖 Machine Learning Model

**Logistic Regression**

* class_weight = balanced
* max_iter = 1000

## 📊 Model Performance

**Accuracy:** 73.8%

**Classification Report Highlights**

* Precision (Non-churn): 0.90
* Recall (Churn): 0.78
* F1-score overall ≈ 0.71

**Confusion Matrix**

* True Negative: 747
* False Positive: 288
* False Negative: 81
* True Positive: 293

## 🚀 Key Insights

* Model handles imbalanced data effectively
* Good recall for churn class → useful for business retention
* Logistic Regression provides interpretable results

## 🔮 Future Improvements

* Random Forest / XGBoost implementation
* Hyperparameter tuning
* Model deployment (Streamlit / Flask)

## ▶️ How to Run

1. Open notebook in Jupyter
2. Install dependencies
3. Run cells step by step

## 👨‍💻 Author

Sahil Sharma
B.Tech Student | AI & Machine Learning Enthusiast
