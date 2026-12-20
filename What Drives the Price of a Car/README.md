# What Drives the Price of a Car?

**Saroj Kumar Nayak**  
UC Berkeley Professional Certificate in ML & AI — Practical Application II

---

## Overview

A used car dealership wants to know what makes some cars expensive and others cheap. I analyzed a dataset of 426,000 used car listings to find out what factors matter most for pricing. The goal is simple: help the dealer stock the right cars and price them well.

## Data

The dataset comes from Kaggle and contains used car listings scraped from Craigslist. Each listing has the price along with details like year, manufacturer, model, condition, mileage, fuel type, transmission, and vehicle type.

After cleaning (removing listings with unrealistic prices, missing key fields, and old cars before 1990), I had about 281,000 usable listings.

## Key Findings

### What makes a car expensive?

**1. Age is the number one factor.** Newer cars cost much more. A 1-year-old car has a median price around $35,000. A 10-year-old car drops to about $12,000. Each year of age takes a big chunk off the price.

**2. Low mileage matters.** Cars with fewer miles on the odometer sell for more. The correlation between odometer and price is -0.56 — a strong negative relationship.

**3. Diesel vehicles hold value.** Diesel cars and trucks have a median price of $34,500 — more than double the median for gas vehicles ($15,000).

**4. Pickups and trucks are worth the most.** Pickups have a median price of $29,000 and trucks $26,000. Sedans sit at $11,000 and mini-vans at $7,500.

**5. Brand premium is real.** Luxury brands like Lexus command prices about $5,000 above average. Budget brands like Kia and Hyundai sell for $3,500-4,000 below average.

**6. More cylinders = higher price.** This makes sense — 8-cylinder trucks and performance cars are worth more than 4-cylinder economy cars.

## Model Results

I tested three regression models:

| Model | RMSE | MAE | R² |
|-------|------|-----|-----|
| Linear Regression | $8,112 | $5,507 | 0.674 |
| Ridge Regression | $8,112 | $5,507 | 0.674 |
| Lasso Regression | $8,112 | $5,505 | 0.674 |

All three models explain about 67% of the price variation. The average prediction error is around $5,500. I used GridSearchCV to tune the Ridge model and 5-fold cross-validation to make sure the results are reliable.

The remaining 33% of price variation probably comes from things not in this data — like specific model popularity, accident history, number of owners, and local market conditions.

## Recommendations for the Dealer

1. **Stock newer, low-mileage vehicles.** Age and mileage are the two biggest price drivers. A 3-year-old car with 30,000 miles will sell for much more than a 10-year-old car with 120,000 miles.

2. **Focus on trucks and SUVs.** These hold value better than sedans and mini-vans. The price gap is significant — pickups sell for 2-3x the price of sedans of the same age.

3. **Consider diesel inventory.** Diesel vehicles command a premium. If your market supports it, stock more diesel trucks and SUVs.

4. **Brand matters for pricing.** Luxury and premium brands (Lexus, Audi, BMW) sell for more. Budget brands move faster but at lower margins.

5. **Condition is less important than age.** A "good" condition 3-year-old car will outsell an "excellent" condition 10-year-old car. Focus on age and mileage first.

## Repository Structure

```
├── prompt_II_completed.ipynb    # Full analysis notebook
├── README.md                     # This report
├── starter/
│   ├── data/vehicles.csv        # Dataset (426K listings)
│   └── images/                   # CRISP-DM diagram
└── output/                       # Generated visualizations
```

## Link to Notebook

[Jupyter Notebook - What Drives the Price of a Car](prompt_II_completed.ipynb)
