# 📘 E-commerce Return Prediction – Project Explanation

## 1. Introduction

This project aims to build a machine learning model to predict whether a product ordered from an e-commerce platform will be returned or not. Product returns are a major challenge for online businesses, leading to increased logistics costs and revenue loss. This model helps in identifying high-risk orders and improving decision-making.

---

## 2. Dataset Overview

The dataset contains information about customer orders, including product details, delivery information, and customer behavior. The target variable is:

* **is_returned (0 or 1)**

  * 0 → Not Returned
  * 1 → Returned

Key features include:

* Product price, quantity, discount
* Delivery days
* Customer rating
* Product category, region, payment method
* Revenue and order date

---

## 3. Data Preprocessing

### 🔹 Handling Missing Values

Missing values were handled by:

* Filling numerical columns with **mean**
* Filling categorical columns with **mode**

This ensures that no data is lost and the dataset remains consistent.

---

### 🔹 Removing Irrelevant Features

Columns like `order_id` and `customer_id` were removed because they are unique identifiers and do not contribute to prediction.

---

### 🔹 Feature Engineering

The `order_date` column was converted into useful features:

* `order_month`
* `order_day`

This helps the model understand seasonal patterns.

---

### 🔹 Encoding Categorical Data

Categorical features such as product category, region, and payment method were converted into numerical values using **Label Encoding**, making them suitable for machine learning algorithms.

---

## 4. Exploratory Data Analysis (EDA)

Several visualizations were created to understand the data:

* **Return Distribution:** Showed class imbalance (more non-returned than returned)
* **Discount vs Return:** Indicated higher discounts may lead to more returns
* **Payment Method vs Return:** Showed variation in return behavior based on payment type
* **Product Category vs Return:** Fashion items had higher return rates
* **Correlation Heatmap:** Showed weak linear relationships between features and target

### 🔍 Key Insight:

No single feature strongly correlates with returns, indicating that return behavior depends on multiple factors.

---

## 5. Model Building

A **Random Forest Classifier** was used because:

* It handles non-linear relationships well
* It works effectively with mixed data types
* It is robust and widely used

The dataset was split into:

* 80% training data
* 20% testing data

---

## 6. Initial Model Performance

The model achieved high accuracy (~94%), but failed to predict returned products due to class imbalance. Most predictions were biased toward non-returned orders.

---

## 7. Handling Class Imbalance

The dataset was highly imbalanced, with significantly fewer returned orders.

To address this:

* **SMOTE (Synthetic Minority Oversampling Technique)** was applied
* This balanced the dataset by generating synthetic samples of the minority class

---

## 8. Improved Model Performance

After applying SMOTE:

* Accuracy decreased to ~66–67% (expected)
* Recall for returned class improved to **0.32**

### 🔍 Interpretation:

* The model now detects a portion of returned products
* This is more valuable than high accuracy with no detection

---

## 9. Confusion Matrix Analysis

* True Negatives: Correctly predicted non-returns
* True Positives: Correctly predicted returns
* False Positives: Incorrect return predictions
* False Negatives: Missed return cases

This highlights the trade-off between accuracy and recall.

---

## 10. Key Learnings

* Accuracy alone is not a reliable metric for imbalanced datasets
* Recall is more important in this problem
* Feature relationships are complex and non-linear
* Data preprocessing and balancing significantly impact performance

---

## 11. Prediction System

A user input system was implemented where users can:

* Enter order details
* Get prediction (Returned / Not Returned)
* View probability of return

This demonstrates real-world application of the model.

---

## 12. Conclusion

This project successfully developed a machine learning model to predict e-commerce product returns.

Although the model’s accuracy decreased after handling imbalance, it became more effective in identifying returned products, which is more valuable in real-world scenarios.

The system can help e-commerce companies reduce losses, optimize return policies, and improve customer satisfaction.

---

## 13. Future Improvements

* Use advanced models like XGBoost
* Improve feature engineering
* Handle imbalance using better techniques
* Deploy as a web application (Flask)

---
