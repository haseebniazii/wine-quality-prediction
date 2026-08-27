<h1 align="center">🍷 Wine Quality Prediction 🍷</h1>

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

**Wine Quality Prediction** is a Machine Learning classification project that predicts whether a wine is **Good Quality or Bad Quality** based on its chemical properties.

The model is trained using wine physicochemical features and uses a **Random Forest Classifier** to classify wine quality.

The complete Machine Learning workflow includes:

- Data Loading
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Scaling
- Model Training
- Model Evaluation
- Prediction

---

## 🎯 Objective

The main objective of this project is to build a Machine Learning model that can analyze wine characteristics and predict its quality.

---

## 📊 Dataset Features

The dataset contains different chemical properties of wine:

- 🍷 Fixed Acidity
- 🍷 Volatile Acidity
- 🍋 Citric Acid
- 🍬 Residual Sugar
- 🧂 Chlorides
- 🌫️ Free Sulfur Dioxide
- 🌫️ Total Sulfur Dioxide
- 💧 Density
- ⚗️ pH
- 🧪 Sulphates
- 🍇 Alcohol

### Target Variable:

Wine Quality:

- ✅ Good Quality Wine
- ❌ Bad Quality Wine

---

## 🤖 Machine Learning Model

### 🌳 Random Forest Classifier

The project uses **Random Forest Classifier**, an ensemble learning algorithm that combines multiple decision trees to improve accuracy and reduce overfitting.

Model:

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
