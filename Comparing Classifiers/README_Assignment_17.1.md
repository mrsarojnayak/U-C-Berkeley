# Comparing Classifiers: Bank Marketing Dataset

**Saroj Kumar Nayak**  
UC Berkeley Professional Certificate in ML & AI — Practical Application III

---

## Business Understanding

A Portuguese bank ran phone campaigns to sell term deposits. Most customers said no. The bank wants to predict which customers will say yes so they can focus their calls and stop wasting time on people who are not interested.

## Data

- **Source:** UCI Machine Learning Repository — Bank Marketing Dataset
- **Records:** 41,188 phone call records
- **Features:** 20 (customer demographics, contact info, economic indicators)
- **Target:** Did the customer subscribe? (yes = 11.3%, no = 88.7%)
- **Note:** I dropped the `duration` column because it is known only after the call ends — using it would be data leakage.

## Evaluation Metric

I used **F1-Score** as the main metric because the data is imbalanced. A model that always predicts "no" gets 89% accuracy but catches zero customers. F1 balances precision (when we predict yes, are we right?) with recall (of all yes customers, how many did we catch?). ROC-AUC is tracked as a second metric.

## Results

| Model | Accuracy | F1-Score | ROC-AUC | Train Time |
|-------|----------|----------|---------|------------|
| Logistic Regression | 90.1% | 0.332 | 0.801 | 0.25s |
| KNN (k=5) | 89.7% | 0.400 | 0.744 | 0.05s |
| Decision Tree | 84.2% | 0.325 | 0.626 | 0.23s |
| SVM (linear) | 89.8% | 0.296 | 0.519 | 6.98s |

## Findings

1. **All models struggle with the minority class.** High accuracy but low F1 shows they are good at predicting "no" but bad at catching "yes" customers.

2. **Logistic Regression is the best overall choice.** It has the highest ROC-AUC (0.80), trains fast, and its coefficients explain which features matter — important for a bank that needs to justify its decisions.

3. **KNN had the best F1 (0.40)** but it is a black box. No way to explain why a customer was selected.

4. **SVM was slowest and worst performing.** 7 seconds to train (on a 10K sample) with the lowest scores. Not worth it here.

5. **Decision Tree overfit** without tuning. After GridSearchCV (max_depth, class_weight), it improved but still trailed Logistic Regression.

## Key Drivers of Subscription

- **Contact method:** Cellular calls work much better than telephone
- **Timing:** March, September, October have the highest success rates
- **Previous outcome:** Customers who subscribed before are very likely to do it again
- **Economic conditions:** Lower euribor rates correlate with more subscriptions
- **Job type:** Students and retirees subscribe more than blue-collar workers

## Recommendations for the Bank

1. **Focus on cellular contacts** — higher success rate than landline
2. **Campaign in March, September, October** — not May (most calls, lowest success)
3. **Start with previous subscribers** — they are most likely to say yes again
4. **Limit call frequency** — diminishing returns after 2-3 contacts per customer
5. **Watch economic indicators** — time big campaigns when euribor rates drop

## Next Steps

- Try ensemble methods (Random Forest, Gradient Boosting) for better F1
- Use SMOTE to handle class imbalance
- Add seller history and interaction features
- Run a live A/B test to measure real campaign improvement

## Repository Structure

```
├── README.md                                    # This report
├── Bank_Marketing_Classifier_Comparison.ipynb   # Full analysis notebook
└── data/bank-additional/
    ├── bank-additional-full.csv                 # Dataset (41K records)
    └── bank-additional-names.txt                # Feature descriptions
```

## Link to Notebook

[Jupyter Notebook — Comparing Classifiers](Bank_Marketing_Classifier_Comparison.ipynb)
