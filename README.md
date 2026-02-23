# ⚡ Electricity Theft Detection using Python

## 📌 Project Overview
This project focuses on identifying potential **electricity theft** by analyzing historical electricity consumption data.  
A **rule-based anomaly detection and risk scoring system** is used to classify electricity meters into **Low, Medium, and High Risk** categories.

The project demonstrates an end-to-end **data analytics workflow** including data cleaning, exploratory data analysis, feature engineering, and risk analysis.

---

## 🎯 Business Problem
Electricity theft leads to:
- Revenue loss
- Load imbalance
- Increased operational costs

Inspecting all meters manually is inefficient.  
This project helps **prioritize inspections** by identifying **high-risk meters** using data-driven logic.

---

## 🧠 Solution Approach
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering:
  - Sudden consumption drops
  - Usage variability
  - Consistency score
- Rule-based Anomaly Detection
- Risk Scoring (0–100)
- Risk Classification (Low / Medium / High)

---

## 🗂️ Project Structure
Electricity-Theft-Detection/
│
├── notebooks/
│ ├── 01_data_cleaning.ipynb
│ ├── 02_eda.ipynb
│ ├── 03_feature_engineering.ipynb
│ └── 04_anomaly_detection.ipynb
│
└── README.md


---

## 🔧 Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook (Anaconda)

---

## 🚨 Risk Scoring Logic
Each meter is assigned a risk score based on:
- Sudden drops in consumption
- High variability in usage
- Irregular consumption patterns

Meters are classified as:
- 🟢 Low Risk
- 🟠 Medium Risk
- 🔴 High Risk

---

## 📈 Key Outcome
- Identified potentially fraudulent electricity meters
- Reduced need for random inspections
- Delivered a practical, business-oriented analytics solution

---

## 🧪 Assumptions & Limitations
- Sudden abnormal changes in consumption may indicate theft
- Rule-based detection prioritizes interpretability
- Complex theft patterns may require ML-based models

---

## ▶️ How to Run
1. Clone the repository
2. Open notebooks in order:
   - 01_data_cleaning.ipynb
   - 02_eda.ipynb
   - 03_feature_engineering.ipynb
   - 04_anomaly_detection.ipynb

---

## 📢 Interview Explanation (One Line)
> *Built a Python-based electricity theft detection system using EDA, feature engineering, and rule-based anomaly detection.*

---

## 🚀 Future Enhancements
- Machine learning-based anomaly detection
- Time-series forecasting
- Power BI dashboard integration
- Real-time monitoring system

