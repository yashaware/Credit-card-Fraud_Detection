# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview
Credit card fraud is a major challenge in financial systems due to the highly imbalanced nature of transaction data.  
This project focuses on detecting **fraudulent credit card transactions** using **machine learning classification techniques**.

The project implements a complete end-to-end pipeline including data loading, preprocessing, handling class imbalance using SMOTE, model training, evaluation, and feature importance analysis.

---

## 🎯 Project Objectives
- Detect fraudulent credit card transactions accurately
- Handle extreme class imbalance in real-world datasets
- Train a robust machine learning model for fraud detection
- Evaluate model performance using appropriate classification metrics
- Identify the most important features contributing to fraud detection

---

## 📂 Dataset Information
- **Dataset**: Credit Card Transactions Dataset
- **Source**: Public dataset (commonly used Kaggle credit card fraud dataset)
- **Target Variable**: `Class`
  - `0` → Legitimate transaction  
  - `1` → Fraudulent transaction

### 🔢 Features
- `V1` to `V28`: PCA-transformed numerical features
- `Time`: Time elapsed between transactions
- `Amount`: Transaction amount
- `Class`: Fraud label (target)

> Due to confidentiality, original feature names are anonymized using PCA.

---

## 🔧 Data Preprocessing
- Loaded dataset using Pandas
- Sampled a subset of transactions for faster experimentation
- Split features (`X`) and target (`y`)
- Observed extreme class imbalance in original data
- Applied **SMOTE (Synthetic Minority Over-sampling Technique)** to balance the dataset
- Performed train-test split after resampling

---

## ⚖️ Handling Class Imbalance
- Original distribution: Highly skewed toward non-fraud transactions
- Applied **SMOTE** to generate synthetic fraud samples
- Achieved a balanced dataset for effective model training

---

## 🧠 Machine Learning Model
### 🔹 Random Forest Classifier
- Number of trees (`n_estimators`): 50
- Maximum depth: 10
- Parallel processing enabled (`n_jobs = -1`)
- Chosen for its robustness and ability to handle non-linear patterns

---

## 📊 Model Evaluation
The model was evaluated using the following metrics:
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

### ✅ Performance Results
- **Accuracy**: ~99.7%
- **Precision**: ~99.9%
- **Recall**: ~99.5%
- **F1-Score**: ~99.7%
- **ROC-AUC Score**: ~99.7%

These results indicate excellent performance in identifying both fraudulent and non-fraudulent transactions.

---

## 📈 Feature Importance Analysis
- Extracted feature importance scores from the Random Forest model
- Visualized **Top 10 most important features**
- Features such as `V14`, `V10`, `V4`, and `V17` were found to be the strongest indicators of fraud

---

## 🛠️ Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Logging module

---

## ▶️ How to Run the Project
1. Clone the repository
2. Place `creditcard.csv` in the project directory
3. Install required dependencies
4. Run the Python script or Jupyter Notebook
5. Review evaluation metrics and feature importance plots

---

## 📦 Installation
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
