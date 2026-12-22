# Financial-Stress-Prediction
MachiMachine learning project for predicting customer liquidity stress using six months of mobile money transaction history.
# Financial Stress Prediction Using Machine Learning

## Project Overview
This project develops a machine learning model to predict whether a customer will experience liquidity stress within the next 30 days using six months of mobile money transaction history.

## Objective
To identify customers who may be at risk of financial stress using transaction patterns, account balances, deposits, withdrawals and money received.

## Dataset
- 40,000 customer records.
- 6 months of transaction history.
- Target variable: `liquidity_stress_next_30d`.
- Class distribution: 85% No Stress and 15% Financial Stress.

## Models Developed
1. Logistic Regression
2. Random Forest
3. Gradient Boosting
4. HistGradientBoosting

## Best Model
Tuned HistGradientBoosting.

## Final Validation Results

| Metric | Result |
|---|---:|
| Log Loss | 0.2823 |
| ROC-AUC | 0.8802 |
| Accuracy | 88.30% |
| Precision | 75.29% |
| Recall | 32.75% |
| F1 Score | 0.4564 |

## Feature Importance
The most influential features included:
- m4_daily_avg_bal
- m5_daily_avg_bal
- balance_change_6m
- m2_daily_avg_bal
- m3_daily_avg_bal

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- GitHub

## Limitations
The exact chronological construction of the future 30-day target could not be independently verified from the available project documentation.

## Conclusion
The tuned HistGradientBoosting model achieved a validation ROC-AUC of 0.8802 and Log Loss of 0.2823.
