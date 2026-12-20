# Predicting Customer Satisfaction in an E-Commerce Marketplace

**Saroj Kumar Nayak**  
UC Berkeley Professional Certificate in ML & AI — Capstone Project

---

## 1. Define the Problem Statement

Online marketplaces like Amazon and Flipkart depend on customer reviews. Good reviews bring more buyers. Bad reviews push them away. But right now, most platforms only find out about unhappy customers after the bad review is already posted. By that time, the damage is done.

This project tries to solve that problem. I wanted to build a model that can predict which orders will get a negative review before the customer writes it. If we can spot these orders early, the support team can reach out to the customer and try to fix the issue.

**Research question:** Can we predict whether a customer will leave a negative review (1 or 2 stars) based on their order details like delivery time, price, and seller information?

I used the Olist Brazilian E-Commerce dataset from Kaggle. It has about 100,000 real orders placed between 2016 and 2018.

---

## 2. Model Outcomes or Predictions

This is a binary classification problem. Each order gets one of two labels:

- **Negative review** (1-2 stars) → labeled as 1
- **Positive review** (3-5 stars) → labeled as 0

About 87% of reviews in the data are positive and only 13% are negative. This imbalance matters because a lazy model could just predict "positive" for every order and still get 87% accuracy. That is useless — it catches zero unhappy customers.

So I used **F1-Score** as the main metric. F1 balances two things:
- **Precision** — when the model says "this customer will be unhappy," how often is it right?
- **Recall** — out of all unhappy customers, how many did the model catch?

I also tracked **ROC-AUC** as a second metric to see how well the model separates the two groups overall.

---

## 3. Data Acquisition

**Dataset:** Olist Brazilian E-Commerce Public Dataset  
**Source:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce  

The data has 9 CSV files that link together:

| File | What it contains | Rows |
|------|-----------------|------|
| orders | Order dates, status, delivery times | 99,441 |
| order_items | Products in each order, prices, shipping | 112,650 |
| products | Product details like weight, size, category | 32,951 |
| customers | Customer city and state | 99,441 |
| sellers | Seller city and state | 3,095 |
| reviews | Star ratings and review text | 99,224 |
| payments | Payment method and amount | 103,886 |
| geolocation | Latitude and longitude | 1,000,163 |
| category_translation | Portuguese to English category names | 71 |

I joined these 9 tables using common keys (order_id, product_id, customer_id, seller_id) into one flat analysis table.

---

## 4. Data Preprocessing/Preparation

**Filtering:** I kept only delivered orders that had a review. This gave me 95,824 rows.

**Missing values:**
- Numeric columns (like product weight, dimensions): filled with the median value
- Text columns (like product category): filled with 'unknown'
- Date columns: filled with the most common value

**Duplicates:** Found and removed 529 duplicate orders.

**Outliers:** I checked for extreme values in price and freight using box plots and z-scores. Some orders had very high prices or unusual freight costs. I kept them because they are real transactions — removing them would mean ignoring real customer experiences.

**Feature engineering:** I created new columns from the raw data:

| Feature | How I calculated it | Why it matters |
|---------|-------------------|---------------|
| delivery_delay_days | Actual delivery date minus estimated date | Shows how late (or early) the order arrived |
| is_late | 1 if delivered after estimated date, 0 otherwise | Simple flag for late delivery |
| delivery_time_days | Delivery date minus purchase date | Total wait time for the customer |
| freight_ratio | Freight cost divided by product price | Shows if shipping cost feels too high |
| price_per_item | Total price divided by number of items | Average item cost |
| order_hour | Hour of day when order was placed | Shopping time patterns |
| order_dow | Day of week when order was placed | Weekday vs weekend patterns |

**Target variable:** I created `is_negative_review` — it equals 1 when the review score is 1 or 2 stars, and 0 when it is 3, 4, or 5 stars.

**Train-test split:** I split the data 80-20. The training set has about 76,659 rows and the test set has about 19,165 rows. I used stratified splitting to keep the same ratio of negative reviews in both sets.

---

## 5. Modeling

I tested five classification models. Here is why I chose each one:

**Logistic Regression** — A simple, fast baseline. It works well when the relationship between features and the outcome is roughly linear. Good for understanding which features matter.

**K-Nearest Neighbors (KNN)** — Looks at the 5 closest orders and predicts based on their reviews. Good for catching local patterns.

**Decision Tree** — Makes decisions by splitting the data step by step. Easy to understand but can overfit.

**Random Forest** — Combines many decision trees and averages their predictions. Usually more accurate than a single tree.

**Gradient Boosting** — Builds trees one after another, where each new tree tries to fix the mistakes of the previous ones. Often the best performer for structured data.

### Cross-Validation

I ran 5-fold cross-validation on all five models to get reliable F1 scores. This means each model was trained and tested 5 times on different portions of the data:

| Model | CV F1-Score (mean) |
|-------|-------------------|
| Gradient Boosting | 0.4137 |
| Random Forest | 0.4101 |
| Logistic Regression | 0.3729 |
| KNN | 0.3642 |
| Decision Tree | 0.3149 |

### Hyperparameter Tuning

I used GridSearchCV to find the best settings for the top 3 models:

**Logistic Regression:** Tested different regularization strengths (C = 0.01, 0.1, 1, 10) and penalty types (l1, l2). Best: C=0.01 with l2 penalty.

**Random Forest:** Tested number of trees (100, 200), max depth (5, 10, None), and minimum leaf samples (1, 2, 4). Best: 200 trees, max depth 10, min samples leaf 1.

**Gradient Boosting:** Tested learning rates (0.01, 0.1), number of trees (100, 200), and max depth (3, 5). Best: learning rate 0.1, 100 trees, max depth 3.

To speed up GridSearchCV (the full dataset took too long), I used a 30% stratified sample for tuning, then refit the best parameters on the full training set.

---

## 6. Model Evaluation

### Final Results on Test Set

| Model | Accuracy | F1-Score | ROC-AUC |
|-------|----------|----------|---------|
| **Gradient Boosting (tuned)** | **89.4%** | **0.410** | **0.751** |
| Random Forest (tuned) | 89.4% | 0.409 | 0.754 |
| Logistic Regression (tuned) | 88.7% | 0.366 | 0.738 |
| KNN (k=5) | 88.0% | 0.356 | 0.685 |
| Decision Tree | 81.6% | 0.314 | 0.608 |

**Winner: Gradient Boosting.** It has the highest F1-Score (0.41) and second-highest ROC-AUC (0.75). Random Forest is very close — practically tied — but Gradient Boosting edges it on F1.

### Understanding the Best Model

When Gradient Boosting flags an order as likely to get a bad review:
- It is correct **71% of the time** (Precision = 0.71)
- But it only catches **29% of all negative reviews** (Recall = 0.29)

This means the model is useful for **prioritizing** which orders to pay attention to. When it says "this order is at risk," it is usually right. But it misses many unhappy customers. Those missed cases probably involve things we cannot measure — like whether the product itself was damaged or whether the seller was rude in messages.

### Top Predictors (Feature Importance)

1. **Delivery delay** — How many days late (or early) the order arrived. This is by far the strongest predictor.
2. **Total delivery time** — Days from purchase to delivery.
3. **Is late flag** — Whether the order missed its estimated delivery date.
4. **Freight ratio** — Shipping cost as a share of product price.
5. **Total price** — Higher-priced orders seem to get judged more strictly.

### Key Findings

**Late delivery is the biggest driver of bad reviews.** Orders that arrived after the estimated date had a 54% negative review rate. Orders that arrived on time or early had only a 9% negative rate. That is a 6x difference.

**Shipping cost matters.** When the freight cost is high relative to the product price, customers are more likely to leave bad reviews.

**Some product categories are riskier.** Office furniture and computers tend to get worse reviews. Books and pet shop items do better.

### Recommendations for the Business

1. **Alert system:** Send an automatic alert when an order passes its estimated delivery date. The support team can contact the customer before the bad review happens.
2. **Delivery estimates:** Add a buffer to estimated delivery dates. It is always better for a package to arrive "early" than "late."
3. **Seller monitoring:** Flag sellers who are consistently late or have high negative review rates. Work with them to improve or remove them from the platform.
4. **Shipping pricing:** Review freight costs for products where the shipping-to-price ratio is very high. Consider subsidizing shipping or adjusting pricing.

### What Could Be Better

- Adding seller history features (like their average rating over the past month) might improve predictions.
- Using NLP on review text could help understand what specifically upset the customer.
- Testing the model in a live A/B experiment would show if proactive outreach actually reduces bad reviews.
- The 0.41 F1-Score tells us that predicting satisfaction is hard. Many factors that affect reviews — product quality, seller communication, packaging — are not in this dataset.

---

## Repository Structure

```
capstone/
├── README_Final.md                     # This file (non-technical report)
├── Capstone_Final_Module24.ipynb       # Full technical analysis (Jupyter notebook)
├── capstone_module24.py                # Python script for analysis
└── data/
    ├── olist_orders_dataset.csv
    ├── olist_order_items_dataset.csv
    ├── olist_products_dataset.csv
    ├── olist_customers_dataset.csv
    ├── olist_sellers_dataset.csv
    ├── olist_order_reviews_dataset.csv
    ├── olist_order_payments_dataset.csv
    ├── olist_geolocation_dataset.csv
    └── product_category_name_translation.csv
```
