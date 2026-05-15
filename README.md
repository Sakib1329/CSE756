# 🚦 Traffic Accident Severity Prediction using Bayesian Network

This project predicts the severity of traffic accidents using a **Bayesian Network model**.  
It analyzes multiple real-world factors such as weather, road conditions, driver behavior, and traffic density to estimate accident severity levels.

---

## 📊 Project Overview

Traffic accidents are influenced by many uncertain and interdependent factors.  
To model this uncertainty, we use a **Bayesian Network**, which provides probabilistic reasoning and interpretable predictions.

---

## 🎯 Objectives

- Analyze traffic accident dataset
- Preprocess and clean data
- Build Bayesian Network structure
- Train probabilistic model
- Predict accident severity (Low, Moderate, High)
- Evaluate model performance
- Perform scenario-based inference

---

## 🧠 Machine Learning Model

- Algorithm: **Bayesian Network**
- Library: `pgmpy`
- Inference Method: **Variable Elimination**
- Estimator: **Bayesian Estimator (BDeu)**

---

## 📂 Dataset Features

The dataset includes:

- Weather
- Road Type
- Time of Day
- Traffic Density
- Driver Alcohol Consumption
- Road Condition
- Road Light Condition
- Driver Age
- Driver Experience
- Accident Severity (Target Variable)

---

## ⚙️ Workflow

1. Load dataset
2. Data preprocessing & cleaning
3. Feature discretization
4. Define Bayesian Network structure
5. Train model
6. Perform inference
7. Evaluate model performance
8. Cross-validation
9. Scenario-based predictions

---

## 📈 Results

- Accuracy: ~58% – 70% (depends on split)
- Weighted F1 Score: ~0.50 – 0.65
- Cross-validation used for stability check

---

## 📊 Example Scenarios

The model predicts accident severity under conditions like:

- Rainy night + high traffic + intoxicated driver
- Foggy evening + medium traffic
- Clear morning + low traffic

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas & NumPy
- Scikit-learn
- pgmpy
- Matplotlib & Seaborn

---

## 🚀 How to Run

### 1. Install dependencies
```bash
pip install pandas numpy scikit-learn pgmpy matplotlib seaborn
