# Telecom Customer Churn Prediction (Machine Learning Project)

## Overview
This project predicts whether a telecom customer is likely to churn (leave the service) using machine learning models. The goal is to help businesses identify at-risk customers early and improve retention strategies. Built using Logistic Regression and XGBoost, with improvements made through class imbalance handling.

---

## Business Problem
Customer churn directly impacts revenue. If companies can predict churn in advance, they can:
- Target at-risk customers with offers
- Improve customer satisfaction strategies
- Reduce revenue loss

---

## Dataset
- Source: Kaggle (Telco Customer Churn Dataset)
- ~7,000 customer records
- Mixed numerical and categorical features
- Target variable: Churn (Yes/No)

---

## ML Pipeline
1. Data Cleaning:
- Converted TotalCharges to numeric
- Handled missing values

2. Feature Engineering:
- Removed customerID
- One-hot encoding for categorical variables

3. Data Splitting:
- Train/test split (80/20)

4. Model Training:
- Logistic Regression (baseline)
- XGBoost
- Balanced XGBoost (final model with class weighting)

5. Evaluation:
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix

---

## Models Used
- Logistic Regression (baseline)
- XGBoost Classifier
- XGBoost with class balancing (final model)

---

## Results

Model comparison:

Logistic Regression → Accuracy: 0.82 | Churn Recall: 0.60  
XGBoost (raw) → Accuracy: 0.81 | Churn Recall: 0.54  
XGBoost (balanced) → Accuracy: 0.77 | Churn Recall: 0.79  

Key improvement: Churn recall increased significantly after handling class imbalance.

---

## Key Insights
- Month-to-month contracts have the highest churn risk
- Fiber optic users churn more frequently
- Electronic check payment method is linked to higher churn
- New customers (low tenure) are more likely to churn

---

## Model Saving
The final trained model was saved using joblib:
xgb_churn_model.pkl

---

## Project Structure
telecom-churn-ml/
│── notebook.ipynb
│── xgb_churn_model.pkl
│── requirements.txt
│── README.md

---

## How to Run
1. Clone the repository:
git clone https://github.com/YOUR_USERNAME/telecom-churn-ml.git

2. Install dependencies:
pip install -r requirements.txt

3. Run the notebook:
jupyter notebook

---

## Future Improvements
- Hyperparameter tuning (GridSearch / RandomSearch)
- Cross-validation
- API deployment using FastAPI
- Dashboard using Streamlit
- Feature selection optimization

---

## Conclusion
This project demonstrates a complete machine learning workflow for a real-world business problem. It focuses on prediction, class imbalance handling, and business insight extraction to support customer retention strategies.