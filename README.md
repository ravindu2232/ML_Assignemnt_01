# Bank Term Deposit Subscription Prediction using Machine Learning

> **Machine Learning Assignment — SLIIT**
> Course: Machine Learning | Dataset: UCI Bank Marketing

---

## Problem Statement

Banks rely on direct marketing campaigns (phone calls) to promote term deposit products. Calling every customer is expensive and intrusive. By predicting **which customers are likely to subscribe**, banks can focus outreach on high-probability customers — reducing campaign costs and improving conversion rates.

This project applies **four supervised machine learning algorithms** to the UCI Bank Marketing dataset to:
1. Predict whether a customer will subscribe to a term deposit (binary classification: `yes` / `no`)
2. Compare algorithm performance using multiple evaluation metrics
3. Identify the most important features driving subscription decisions
4. Apply hyperparameter tuning to improve model performance

---

## Group Members

| # | Student ID | Name | Email | Contribution |
|---|------------|------|-------|-------------|
| 1 | IT22098450 | Subasingha P A R B | IT22098450@my.sliit.lk | Algorithm 1 – Logistic Regression (Section 6) |
| 2 | IT22078582 | Gunasena R.M.K.N | IT22078582@my.sliit.lk | Algorithm 2 – Decision Tree (Section 7) |
| 3 | IT22516916 | R.H.F Hamna | IT22516916@my.sliit.lk | Algorithm 3 – Random Forest (Section 8) |
| 4 | IT22249166 | Bandara R.M.M.P | IT22249166@my.sliit.lk | Algorithm 4 – SVM (Section 9) |

---

## Algorithms Applied

| # | Algorithm | Type |
|---|-----------|------|
| 1 | Logistic Regression | Supervised – Linear Classifier |
| 2 | Decision Tree | Supervised – Tree-based |
| 3 | Random Forest | Supervised – Ensemble (Bagging) |
| 4 | Support Vector Machine (SVM) | Supervised – Kernel-based |

---

## Dataset

| Field | Details |
|-------|---------|
| **Name** | UCI Bank Marketing Dataset |
| **File** | `bank-additional-full.csv` |
| **Source** | https://archive.ics.uci.edu/ml/datasets/Bank+Marketing |
| **Paper** | Moro, S., Cortez, P., & Rita, P. (2014). *A Data-Driven Approach to Predict the Success of Bank Telemarketing.* Decision Support Systems, Elsevier, 62:22–31 |
| **Target** | `y` — Has the client subscribed to a term deposit? (`yes` / `no`) |

---


---

## Notebook Sections

| Section | Title |
|---------|-------|
| 1 | Import Libraries |
| 2 | Load Dataset |
| 3 | Exploratory Data Analysis (EDA) |
| 4 | Data Preprocessing |
| 5 | Train/Test Split |
| 6 | Algorithm 1 – Logistic Regression *(IT22098450)* |
| 7 | Algorithm 2 – Decision Tree *(IT22078582)* |
| 8 | Algorithm 3 – Random Forest *(IT22516916)* |
| 9 | Algorithm 4 – SVM *(IT22249166)* |
| 10 | Model Comparison & Conclusion |

---

## Submission Links

| Resource | Link |
|----------|------|
| GitHub Repository | https://github.com/Ravindu200232/ML_Assignemnt_01.git |
| YouTube Presentation | https://www.youtube.com/watch?v=DN2UrOoHIz8 |

---

## Technologies Used

- Python 3.x
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Ravindu200232/ML_Assignemnt_01.git
   cd ML_Assignemnt_01
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook Bank_Marketing_ML.ipynb
   ```

---

## License

This project is submitted as an academic assignment for SLIIT. All rights reserved by the group members.
