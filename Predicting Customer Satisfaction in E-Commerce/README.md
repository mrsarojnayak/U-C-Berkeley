# Predicting Customer Satisfaction in an E-Commerce Marketplace

## Executive Summary

I looked at about 96,000 real orders from an online marketplace called Olist in Brazil to figure out what makes customers leave bad reviews. The short answer is — late delivery. If your order shows up after the date they promised, you are about 6 times more likely to leave a 1 or 2 star review compared to someone whose order came on time. I built a Logistic Regression model as a baseline that can predict negative reviews with an F1-score of 0.36 and ROC-AUC of 0.74. It is not perfect, but it shows that delivery-related features are strong signals. I will try more advanced models in Module 24 to improve on this.

## Rationale

Bad reviews are a big deal for any online marketplace. When someone leaves a 1-star review, other shoppers see it and think twice before buying. The seller loses business, and the platform loses trust. Right now, the company only finds out about the problem after the review is posted — by then it is too late to fix anything. If we can catch these situations early, the support team can reach out to the customer before they write that bad review.

## Research Question

Can I predict whether a customer will leave a negative review (1 or 2 stars) based on things like how late the delivery was, what they paid for shipping, and what product they ordered?

## Data Sources

I used the Olist Brazilian E-Commerce dataset from Kaggle:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

It has about 100,000 orders placed between 2016 and 2018. The data comes in 9 CSV files that I had to merge together:

- Orders — when each order was placed, shipped, and delivered
- Order Items — what products were in each order, the price, and shipping cost
- Products — product category, weight, and dimensions
- Customers — where each customer lives
- Sellers — where each seller is located
- Reviews — the star rating (1-5) and any written comments
- Payments — how the customer paid and in how many installments
- Geolocation — latitude and longitude for zip codes
- Category Translation — translates product categories from Portuguese to English

## Methodology

Here is what I did step by step:

**Data Cleaning**
- Merged all 9 tables into one big table using order IDs, product IDs, and customer IDs
- Kept only delivered orders (dropped cancelled, shipped-but-not-delivered, etc.)
- Ended up with 95,824 clean rows after removing missing delivery dates, missing reviews, and 529 duplicate orders
- Filled in missing product info with the median value and missing text fields with "unknown"

**Feature Engineering**
- Calculated delivery delay — how many days early or late the order arrived compared to the estimated date
- Created a simple yes/no flag for whether the order was late
- Figured out the total delivery time from purchase to arrival
- Calculated the freight ratio — what percentage of the total cost was shipping
- Added time features like order hour and day of week

**Outlier Analysis**
- Found outliers in price (7.9%), shipping cost (10.1%), and product weight (14.2%)
- Decided to keep them because they are real orders — some people buy expensive or heavy items

**EDA**
- Made charts showing how review scores are distributed (most are 5 stars, only 13% are negative)
- Showed the connection between late delivery and bad reviews (54% negative rate for late orders vs 9% for on-time)
- Looked at how price, shipping cost, product category, customer location, and time of day relate to reviews
- Built a correlation heatmap to see which features are most related to review scores

**Baseline Model**
- Used Logistic Regression to predict whether a review would be negative (1-2 stars) or positive (3-5 stars)
- Split the data 80/20 into training and test sets
- Scaled the features using StandardScaler

## Results

**What I found:**

Late delivery is by far the most important factor. Orders that arrive after the estimated date have a 54% chance of getting a bad review. Orders that arrive on time only have a 9% chance. That is a huge difference.

Shipping cost also matters. When customers pay a lot for shipping compared to the product price, they tend to leave worse reviews. It makes sense — nobody likes paying R$30 shipping on a R$50 item.

Some product categories consistently get lower ratings than others. Office furniture and computers tend to do poorly. Books and pet shop items do well.

**Baseline model numbers:**

| Metric | Score |
|--------|-------|
| Accuracy | 88.7% |
| F1-Score | 0.36 |
| ROC-AUC | 0.74 |

I chose F1-Score as my main metric instead of accuracy. The reason is that the data is very lopsided — 87% of reviews are positive. If I built a model that just guessed "positive" every time, it would get 87% accuracy but would completely miss every unhappy customer. F1-Score makes sure the model actually catches negative reviews, not just the easy positive ones.

The model is decent at separating happy from unhappy customers (ROC-AUC of 0.74), but the F1-score of 0.36 tells me there is a lot of room to improve. The main issue is that the model misses many negative reviews — it only catches about 25% of them. I expect the more advanced models in Module 24 will do better.

## Next Steps

These are things I plan to do in Module 24:

- Try Decision Trees, Random Forest, and Gradient Boosting to see if they beat the Logistic Regression baseline
- Use GridSearchCV to find the best settings for each model
- Run cross-validation to make sure the results are reliable
- Write up the final findings in a way that anyone can understand, not just data scientists
