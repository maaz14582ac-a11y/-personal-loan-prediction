# 📊 Personal Loan Acceptance Prediction

## 📌 Project Overview
This project predicts whether a bank customer is likely to accept a personal loan offer using Logistic Regression. The goal is to help banks improve marketing efficiency by targeting customers with a higher probability of acceptance.

---

## 📂 Dataset
- Source: UCI Bank Marketing Dataset  
- Target Variable: `deposit`  
  - 1 → Accepted loan offer  
  - 0 → Did not accept  

The dataset contains customer demographic, financial, and campaign-related features such as age, job, marital status, balance, and previous campaign outcomes.

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  

---

## 🔍 Exploratory Data Analysis (EDA)
- Analyzed key features such as age, job, and marital status  
- Visualized distributions using histograms and count plots  
- Identified customer behavior patterns related to loan acceptance  

---

## ⚙️ Data Preprocessing
- Converted the target variable (`deposit`) into binary format  
- Applied One-Hot Encoding to categorical features  
- Split data into training and testing sets (80/20)  

---

## 🤖 Model Building
- Trained a Logistic Regression classifier  
- Evaluated performance using:
  - Accuracy Score  
  - Confusion Matrix  
  - Classification Report  

---

## 📈 Key Insights
- Age, job type, and previous campaign outcomes strongly influence loan acceptance  
- Customers who previously responded positively are more likely to accept new offers  
- Logistic Regression provides clear interpretability for business decision-making  

---

## 🎯 Conclusion
This project demonstrates how machine learning can be applied to predict personal loan acceptance and extract actionable business insights for targeted marketing strategies.

---
