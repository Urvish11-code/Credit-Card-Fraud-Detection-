# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Overview
This project develops a Machine Learning pipeline for detecting fraudulent credit card transactions using highly imbalanced financial data. The system applies advanced preprocessing, imbalance handling techniques, and multiple classification models to improve fraud detection accuracy while reducing false positives.

The project focuses on practical fraud analytics, statistical evaluation, and real-world deployment considerations for financial security systems.

## 🎯 Objectives
- Analyse fraudulent transaction behaviour
- Handle extreme class imbalance
- Build and compare ML classification models
- Improve fraud detection performance
- Evaluate models using suitable imbalance metrics
- Generate explainable and scalable fraud detection solutions

## 📂 Dataset Information
The project uses the Kaggle Credit Card Fraud Detection Dataset containing European cardholder transactions.

**Dataset Characteristics**
- 284,807 transactions
- 492 fraudulent cases
- 0.17% fraud rate
- PCA-transformed features (V1–V28)
- Additional features: Time, Amount, Class

**Class Labels**
- `0` → Legitimate Transaction
- `1` → Fraudulent Transaction

⚠️ The dataset file is not uploaded to this repository because GitHub restricts files larger than 100 MB.

Dataset source: [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## 🛠 Technologies Used
Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost · Imbalanced-learn (SMOTE)

## 🔄 Project Workflow
```
Data Collection
   ↓
Data Cleaning & Preprocessing
   ↓
Exploratory Data Analysis (EDA)
   ↓
Feature Scaling (RobustScaler)
   ↓
Class Imbalance Handling (SMOTE)
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Performance Comparison
   ↓
Fraud Detection Insights
```

## 🤖 Machine Learning Models
| Model | Purpose |
|-------|---------|
| Logistic Regression | Baseline interpretable model |
| Random Forest | Ensemble classification |
| XGBoost | High-performance boosting model |

## 📊 Evaluation Metrics
The models were evaluated using: Accuracy, Precision, Recall, F1-Score, ROC-AUC Score, Confusion Matrix, and Precision-Recall Analysis.

Since the dataset is highly imbalanced, Precision and Recall were prioritised over Accuracy.

## 📈 Key Findings
- Fraud cases represented only a tiny fraction of total transactions.
- SMOTE significantly improved minority-class learning.
- XGBoost achieved the strongest overall fraud detection performance.
- Random Forest produced a strong balance between recall and precision.
- Logistic Regression provided interpretable baseline results with higher false positives.

## ☁️ Cloud & Deployment Considerations
The project explored cloud deployment strategies using Microsoft Azure ML and AWS SageMaker.

Azure ML was identified as a suitable platform due to:
- Better enterprise integration
- GDPR compliance support
- Scalable MLOps workflows
- Integration with Power BI

## ⚖️ Ethics & Compliance
This project considers data privacy and GDPR compliance, fairness in fraud prediction, explainable AI techniques, and responsible AI deployment practices.

## 📁 Repository Structure
```
credit-card-fraud-detection/
│
├── notebooks/
├── dataset/
├── images/
├── README.md
├── requirements.txt
└── MachineLearning_on_Cloud_Group_Assignment.ipynb
```

## ▶️ How to Run the Project

**1️⃣ Clone Repository**
```bash
git clone https://github.com/Urvish11-code/Credit-Card-Fraud-Detection.git
```

**2️⃣ Install Dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn openpyxl
```

**3️⃣ Run Jupyter Notebook**
```bash
jupyter notebook
```
Open: `MachineLearning_on_Cloud_Group_Assignment.ipynb`

## 👨‍💻 Author
**Urvish**
MSc Big Data and Data Science Technologies, Northumbria University London
GitHub: [Urvish11-code](https://github.com/Urvish11-code)
