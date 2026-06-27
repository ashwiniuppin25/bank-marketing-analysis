# Bank Term Deposit Subscription Prediction

## 📌 Overview
This project analyzes customer behavior and marketing campaign data from a Portuguese bank to understand which factors influence whether a customer subscribes to a **term deposit**. It includes exploratory data analysis (EDA), visualizations, and a logistic regression model to predict subscription likelihood.

## 📂 Dataset
- **File:** `data.csv`
- **Source:** UCI Bank Marketing Dataset
- **Rows:** 41,188
- **Target variable:** `y` (whether the client subscribed to a term deposit — yes/no)

Features include customer demographics (age, job, marital status, education), financial info (default, housing, loan), campaign details (contact type, month, duration, number of contacts), and socio-economic indicators (employment variation rate, consumer price index, euribor rate, etc.).

## 🔍 Project Workflow
1. **Data Loading & Cleaning** — Loaded dataset, checked for missing values.
2. **Customer Demographics Analysis** — Age distribution, job distribution.
3. **Campaign Effectiveness Analysis** — Call duration, contact method, number of contacts vs subscription.
4. **Correlation Analysis** — Heatmap of numerical features.
5. **Predictive Modeling** — Logistic Regression with feature scaling.
6. **Feature Importance** — Identified key predictors of subscription.

## 📊 Key Results
- Model Accuracy: **~91%**
- Strong performance predicting non-subscribers; weaker recall on subscribers due to class imbalance.
- Call duration, number of contacts, and contact method are among the strongest predictors.

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (Logistic Regression, StandardScaler, LabelEncoder)

## 🚀 How to Run
1. Clone this repository
```bash
git clone https://github.com/YOUR_USERNAME/bank-term-deposit-prediction.git
cd bank-term-deposit-prediction
```
2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Open the notebook
```bash
jupyter notebook 2project_client_Subscribe.ipynb
```

## 📈 Key Takeaways
- Certain age groups and job categories are more likely to subscribe.
- Higher call duration correlates with higher subscription likelihood.
- Cellular contact is more effective than telephone.
- Campaign duration and number of contacts influence outcomes.
- Logistic regression highlights the strongest predictors of subscription behavior.

## 📄 License
This project is for educational purposes.
