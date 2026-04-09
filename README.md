# 📊 Fraudulent Transactions Detection

## 📌 Overview
This project focuses on detecting fraudulent financial transactions using machine learning techniques. The dataset contains transaction-level details such as amount, type, sender/receiver balances, and fraud labels.

The goal is to:
- Perform Exploratory Data Analysis (EDA)
- Handle large-scale data efficiently
- Build a fraud detection model
- Evaluate performance using appropriate metrics

---

## 📂 Dataset Description
The dataset contains the following key features:

- step → Time step (1 step = 1 hour, total 744 hours)
- type → Transaction type (CASH-IN, CASH-OUT, DEBIT, PAYMENT, TRANSFER)
- amount → Transaction amount
- nameOrig → Sender
- oldbalanceOrg → Sender balance before transaction
- newbalanceOrig → Sender balance after transaction
- nameDest → Receiver
- oldbalanceDest → Receiver balance before transaction
- newbalanceDest → Receiver balance after transaction
- isFraud → Target variable (1 = Fraud, 0 = Non-Fraud)

---

## ⚙️ Technologies Used
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

---

## 🚀 Project Workflow

### 1. Data Loading (Handling Large Dataset)
Used chunking technique to load large CSV efficiently.

### 2. Data Exploration
- Checked data types
- Missing values
- Duplicate records

### 3. Exploratory Data Analysis (EDA)
- Fraud vs Non-Fraud distribution
- Transaction type distribution
- Fraud patterns

### 4. Key Observations
- Dataset is highly imbalanced
- Fraud mostly occurs in TRANSFER and CASH-OUT
- Balance inconsistencies indicate suspicious activity

### 5. Model Building
- Feature selection and preprocessing
- Model training
- Prediction on test data

### 6. Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC

---

## 📈 Why PR-AUC Matters?
PR-AUC is important for imbalanced datasets because it focuses on precision and recall instead of overall accuracy.

---

## 🧠 Real-World Applications
- Banking fraud detection
- Credit card fraud prevention
- Payment systems monitoring

---




## 🏁 Conclusion
This project demonstrates how machine learning can effectively detect fraud in financial transactions.

---


