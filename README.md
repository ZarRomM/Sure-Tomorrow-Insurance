# Sure Tomorrow Insurance: Linear Algebra for Machine Learning

## Problem
Four tasks for an insurance company: find similar customers, predict whether a customer receives a benefit, predict the number of benefits, and protect personal data without hurting model quality.

## Data
Customer data: gender, age, salary, family members and number of insurance benefits received.

## Approach
1. kNN with Euclidean and Manhattan distances, with and without scaling.
2. kNN classifier compared against random models.
3. Linear regression implemented with the normal equation.
4. Data obfuscation with an invertible matrix, proven analytically and numerically.

## Results

| Metric | Value |
|---|---|
| kNN classifier F1 (scaled) | 0.97 (random model ≤ 0.20) |
| Linear regression R² | 0.43 |
| Metrics after obfuscation | Identical |

## Notebook
[`sure_tomorrow_insurance.ipynb`](sure_tomorrow_insurance.ipynb)

## How to run
The notebook loads its data directly from [ZarRomM/Datasets](https://github.com/ZarRomM/Datasets), so it runs as is:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lightgbm catboost statsmodels
jupyter notebook sure_tomorrow_insurance.ipynb
```

## Tech stack
Python · NumPy · scikit-learn · linear algebra

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
