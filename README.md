<h1 align="center">🏦 Loan Prediction System 🏦</h1>

<p align="center">
  🚀 Machine Learning Project | 📊 Classification Model | 🌳 Random Forest Classifier
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikit-learn">
  <img src="https://img.shields.io/badge/Model-Random%20Forest-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

---

## 📌 About The Project

**Loan Prediction System** is a Machine Learning classification project that predicts whether a customer's loan application will be **Approved or Rejected** based on applicant information.

The project uses a **Random Forest Classifier** trained on historical loan application data to learn patterns and make predictions.

The complete Machine Learning workflow includes:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Encoding
- Feature Scaling
- Model Training
- Model Evaluation
- Model Saving

---

## 🎯 Objective

The main objective of this project is to build a machine learning model that can help financial institutions predict loan approval decisions based on customer details.

---

## 📊 Dataset Features

The model uses the following input features:

- 👤 Gender
- 💍 Married Status
- 👨‍👩‍👧 Dependents
- 🎓 Education
- 💼 Self Employed
- 💰 Applicant Income
- 💰 Coapplicant Income
- 💵 Loan Amount
- 📅 Loan Amount Term
- 💳 Credit History
- 🏠 Property Area

### Target Variable:

- ✅ Loan Approved
- ❌ Loan Not Approved

---

## 🤖 Machine Learning Model

### 🌳 Random Forest Classifier

The project uses **Random Forest Classifier**, an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

Model:

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
