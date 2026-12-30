# Seaborn Regression Analysis: Delivery Time and Review Scores

## Project Overview

This project explores the relationship between order delivery times and customer review scores using Python, Pandas, and Seaborn.

The main objective is to investigate whether longer delivery times and delays compared to expected delivery dates are associated with lower customer satisfaction.

The analysis uses the Olist e-commerce dataset and applies correlation analysis and simple linear regression visualizations.

## Objectives

- Explore correlations between numerical order features and customer review scores.
- Identify delivery-related variables most strongly associated with `review_score`.
- Visualize relationships using Seaborn regression plots.
- Interpret regression slopes and confidence intervals.
- Understand the limitations of correlation and simple linear regression.

## Dataset

The analysis uses the Olist order training dataset, prepared through the `Order` class from the Olist Python package.

The dataset includes features such as:

- `review_score`: Customer review score.
- `wait_time`: Total delivery waiting time in days.
- `delay_vs_expected`: Difference between actual and expected delivery time.
- `number_of_items`: Number of items in an order.
- `number_of_sellers`: Number of sellers involved in an order.
- `freight_value`: Shipping cost.
- `price`: Order item price.

## Methodology

### 1. Correlation Analysis

A correlation matrix was calculated using Pandas and visualized with a Seaborn heatmap.

The strongest negative correlations with `review_score` among the delivery-related numerical features were:

| Feature | Correlation with review_score |
|---|---:|
| `wait_time` | -0.334 |
| `delay_vs_expected` | -0.272 |
| `number_of_items` | -0.123 |
| `number_of_sellers` | -0.117 |
| `freight_value` | -0.090 |
| `expected_wait_time` | -0.052 |
| `price` | -0.035 |

These results suggest that longer delivery waiting times and delivery delays are associated with lower customer review scores.

### 2. Linear Regression Visualization

Seaborn's `regplot()` was used to visualize two relationships:

- `review_score` vs. `wait_time`
- `review_score` vs. `delay_vs_expected`

Both regression lines showed a negative slope, indicating that review scores tend to decrease as waiting times and delivery delays increase.

Approximate slope interpretations from the exercise:

- **Wait time (~ -0.05):** Each additional day of waiting is associated with an average decrease of approximately 0.05 points in the review score.
- **Delivery delay (~ -0.10):** Each additional day of delay beyond the expected delivery date is associated with an average decrease of approximately 0.10 points in the review score.

These are approximate interpretations and should not be treated as exact estimated coefficients.

### 3. Confidence Intervals

The analysis also explores how sample size and confidence interval levels affect regression visualizations.

Seaborn's regression plots display confidence bands around the estimated regression line. Comparing different sample sizes helps illustrate how uncertainty in the estimated relationship can change.

## Key Findings

- `wait_time` has the strongest negative correlation with customer review scores among the delivery-related numerical features examined.
- `delay_vs_expected` also has a notable negative correlation with review scores.
- Both regression plots show downward-sloping trend lines.
- Delivery delays appear to be more strongly associated with lower review scores than total waiting time, based on the approximate slopes provided in the exercise.

## Limitations

Correlation does not imply causation.

Other factors, such as product category, customer location, order price, and shipping conditions, may influence both delivery times and customer satisfaction.

A simple linear regression does not control for these potential confounding variables. Further multivariate analysis would be needed to investigate their individual contributions.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Project Structure

```text
data-seaborn-regression/
│
├── seaborn_regression.ipynb
└── README.md
```

## Conclusion

This project demonstrates how correlation analysis and regression visualization can be used to explore relationships in e-commerce data.

The results indicate that longer waiting times and delivery delays are associated with lower customer review scores. The analysis also highlights the importance of confidence intervals and the distinction between correlation and causation.
