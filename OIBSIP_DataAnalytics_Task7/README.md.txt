# Fraud Detection using Machine Learning

## Objective

The objective of this project is to identify fraudulent financial transactions using machine learning and anomaly detection techniques.

## Dataset Overview

The dataset contains:

- Transaction Time
- Transaction Amount
- PCA-Based Features (V1–V28)
- Fraud Label (Class)

Target:
- 0 → Legitimate Transaction
- 1 → Fraudulent Transaction

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Project Workflow

### Data Exploration
- Class Distribution Analysis
- Transaction Pattern Analysis

### Feature Engineering
Created:
- Hour Feature
- Log Amount Feature

### Model Building
Implemented:
- Logistic Regression
- Random Forest
- MLP Neural Network
- Stacking Ensemble

### Ensemble Learning
Combined:
- Random Forest
- Neural Network (MLP)
- Logistic Regression Meta-Learner

### Evaluation Metrics
Used:
- Precision
- Recall
- F1 Score
- ROC-AUC
- PR-AUC

### Threshold Optimization
Optimized classification threshold for improved fraud detection performance.

## Results

- Random Forest and MLP delivered strong performance.
- Stacking ensemble improved overall robustness.
- High fraud detection capability achieved despite severe class imbalance.

## Business Applications

- Banking Fraud Detection
- Credit Card Monitoring
- Risk Management Systems

## Outcome

Successfully developed a fraud detection system capable of identifying suspicious transactions with high effectiveness.

## Dataset

The original Credit Card Fraud Detection dataset (~147 MB) exceeds GitHub's browser upload size limit.

Dataset Source:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

To run this project:

1. Download the dataset from the source above.
2. Place `creditcard.csv` in the project directory.
3. Run the notebook.