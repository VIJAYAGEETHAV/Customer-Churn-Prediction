# Customer Churn Prediction – Machine Learning Project

## Project Overview

Customer retention is a major challenge for financial institutions. Acquiring new customers is significantly more expensive than retaining existing ones. This project builds a **machine learning model to predict customer churn** using customer demographic and financial data.

The goal is to identify customers who are likely to leave the bank so that businesses can take proactive actions such as targeted offers, improved engagement, or loyalty programs.

---

## Problem Statement

Banks often struggle to identify customers who are likely to close their accounts. By analyzing historical customer data, we can build a predictive model that estimates the probability of churn.

The objective of this project is to develop a **classification model that predicts whether a customer will churn (leave the bank) or stay**.

Target variable:

* `churn = 1` → Customer left the bank
* `churn = 0` → Customer stayed with the bank

---

## Dataset

Dataset: **Bank Customer Churn Dataset**

The dataset contains **10,000 customer records** with banking and demographic information.

Key features include:

| Feature          | Description                              |
| ---------------- | ---------------------------------------- |
| credit_score     | Customer credit score                    |
| country          | Country of residence                     |
| gender           | Male or Female                           |
| age              | Customer age                             |
| tenure           | Number of years with the bank            |
| balance          | Account balance                          |
| products_number  | Number of bank products used             |
| credit_card      | Whether the customer has a credit card   |
| active_member    | Whether the customer is an active member |
| estimated_salary | Estimated annual salary                  |
| churn            | Target variable (1 = churn, 0 = stay)    |

---

## Project Workflow

### 1. Data Loading

* Loaded dataset using **Pandas**
* Examined dataset structure using:

  * `.head()`
  * `.info()`
  * `.describe()`

### 2. Data Cleaning

* Verified missing values
* Removed irrelevant identifiers such as `customer_id`

### 3. Exploratory Data Analysis (EDA)

Visualizations were created to understand patterns affecting churn:

* Churn distribution
* Churn by country
* Churn by gender
* Age vs churn
* Balance vs churn
* Active membership vs churn

Key insights:

* Older customers are more likely to churn
* Inactive members show significantly higher churn
* Customers with fewer bank products churn more frequently

---

### 4. Feature Engineering

Categorical variables were encoded using **One-Hot Encoding**.

Example:

```
country → country_Germany, country_Spain
gender → gender_Male
```

---

### 5. Train-Test Split

Dataset was divided into:

* **80% Training Data**
* **20% Testing Data**

Using:

```
train_test_split()
```

---

### 6. Machine Learning Models

#### Logistic Regression

Initial baseline model used for churn prediction.

Result:

* Accuracy ≈ **79%**
* Very low recall for churn customers due to class imbalance.

#### Random Forest Classifier

Improved model using ensemble learning.

Result:

* Accuracy ≈ **86.6%**
* Recall for churn customers improved significantly.

---

## Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* ROC Curve
* AUC Score

Final results:

| Metric            | Value    |
| ----------------- | -------- |
| Accuracy          | 86.6%    |
| Precision (Churn) | 75%      |
| Recall (Churn)    | 48%      |
| F1 Score          | 0.58     |
| ROC-AUC           | **0.87** |

The ROC curve indicates that the model has **strong capability to distinguish churn vs non-churn customers**.

---

## Feature Importance

The most influential features affecting churn:

1. Age
2. Number of bank products
3. Account balance
4. Estimated salary
5. Credit score
6. Tenure
7. Active membership

These features provide valuable insights into **customer behavior and churn patterns**.

---

## Business Insights

Key findings from the analysis:

* Older customers have a higher probability of churn.
* Customers with fewer bank products are more likely to leave.
* Inactive customers show significantly higher churn rates.
* High-balance customers may still churn if engagement is low.

These insights can help banks implement **targeted retention strategies**.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Kaggle Notebook

---


```

---

## Future Improvements

Possible enhancements:

* Hyperparameter tuning using GridSearchCV
* Handling class imbalance using SMOTE
* Deploying model using Streamlit
* Building a customer churn prediction dashboard

---

## Conclusion

This project demonstrates a complete **end-to-end machine learning pipeline** for customer churn prediction. Using Random Forest, the model achieved **86% accuracy with strong ROC-AUC performance (0.87)**.

Such predictive systems can help financial institutions proactively identify at-risk customers and improve retention strategies.

---

