<div align="center">
# 💳 Credit Card Fraud Detection
### Machine Learning · Imbalanced Classification · Risk Detection
Detect fraudulent transactions through an end-to-end machine learning workflow.
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
</div>
---
## Overview
Credit-card fraud detection is a highly imbalanced classification problem. This project covers data preparation, SMOTE-based class balancing, Random Forest training, evaluation and feature-importance analysis.
## 🎯 Objectives
- Detect fraudulent credit-card transactions
- Handle severe class imbalance
- Train a robust classification model
- Evaluate precision, recall, F1 and ROC-AUC
- Identify influential features
## 🔄 ML Pipeline
**Data → Cleaning → Feature/Target Split → SMOTE → Train/Test Split → Random Forest → Evaluation → Feature Importance**
## 📊 Dataset
The project uses a public credit-card transaction dataset.
| Field | Meaning |
|---|---|
| `V1`–`V28` | PCA-transformed numerical features |
| `Time` | Time elapsed between transactions |
| `Amount` | Transaction amount |
| `Class` | `0` = legitimate, `1` = fraud |
## ⚖️ Class Imbalance
SMOTE (Synthetic Minority Over-sampling Technique) is used to generate synthetic minority-class samples.
## 🤖 Model
**Random Forest Classifier** — 50 trees, maximum depth 10 and parallel processing.
## 📈 Evaluation
The notebook evaluates accuracy, precision, recall, F1-score, ROC-AUC, confusion matrix and feature importance.
The original project reports approximately **99.7% accuracy, 99.9% precision, 99.5% recall, 99.7% F1-score and 99.7% ROC-AUC** for its evaluated setup.
> Metrics are dataset/split dependent and should not be interpreted as production-level fraud performance.
## 📁 Repository
| File | Purpose |
|---|---|
| `fraud_detection.ipynb` | Main ML workflow |
| `creditcard_fraud_detection.pdf` | Project report |
| `README.md` | Documentation |
## ▶️ Run Locally
1. Clone the repository.
2. Install: `pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter`
3. Open `fraud_detection.ipynb` and run the workflow.
4. Provide the required dataset in the environment expected by the notebook.
## 🛠️ Tech Stack
**Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · imbalanced-learn · Jupyter**
## 👤 Author
**Yash Bhupesh Aware** · AI / ML · Data Analytics · Python
[GitHub](https://github.com/yashaware) · [LinkedIn](https://linkedin.com/in/yash-aware-a5980330b)
---
*Educational project demonstrating machine-learning techniques for fraud detection.*