# Telecom Customer Churn: Risk Scoring & Model Risk Review

An interpretable churn risk scorecard for 7,043 telecom customers, built and validated the way a credit scorecard is: Weight of Evidence (WoE), Information Value (IV), a held-out test set, risk bands and lift. The project ends with a **model risk review** that tests the scorecard for leakage, population drift and correlated factors, and benchmarks it against a logistic regression.

Churn prediction has the same structure as probability-of-default (PD) modelling: a binary outcome, a score, risk grades, and the same model risks.

| In this project | Equivalent in credit risk |
|---|---|
| Churn flag (left / stayed) | Default flag |
| Churn risk score | PD / scorecard score |
| Low / Medium / High risk bands | Internal rating grades |
| Newly joined customers | New applicants scored by an existing model |

## Business Questions

1. Which customer characteristics are most associated with churn?
2. Can a simple, explainable score separate customers who will churn from those who stay?
3. Which customers should the retention team contact first?
4. How far can the score be trusted, and where are its weaknesses?

## Approach

| Step | What was done |
|---|---|
| Data cleaning | Blank offers labelled "No Offer"; internet add-ons of non-internet customers labelled "No Internet"; 120 negative monthly charges floored at 0 in a new column; tenure and referrals binned |
| Train / test split | Learned only from existing customers (Stayed + Churned), 70/30 stratified split (4,612 / 1,977); 454 newly joined customers kept aside for scoring |
| Factor selection | Churn rate, WoE and IV for 14 candidate factors, computed on the training set only |
| Risk scorecard | Each factor level scored by its churn rate on the training set, smoothed towards the overall rate for small groups; final score = average across factors (higher = riskier) |
| Validation | AUC, risk bands (cut-offs fixed on train at the 50th and 80th percentiles) and decile lift on the test set |
| Segmentation | Value score (referrals 10%, tenure 30%, monthly charge 60%) × risk band → four action segments |
| Model risk review | Leakage test, population stability of new customers (PSI), factor correlation, logistic regression benchmark |

## Key Findings

- **Overall churn rate is 28.4%** among existing customers.
- **Contract type is the strongest driver** (IV = 1.70): 51.7% of month-to-month customers churned versus 2.6% on two-year contracts.
- Tenure (IV 1.07), referrals (1.02), online security (0.75) and premium tech support (0.72) follow; phone service has no predictive power (IV ≈ 0).
- The scorecard reaches **AUC = 0.869 on the test set** (Gini 0.74); train AUC is 0.861, so there is no sign of overfitting.

![ROC curve](output/roc_curve.png)

### Risk bands on the test set

| Risk band | Customers | Churn rate | Share of all churners |
|---|---|---|---|
| High | 387 | 74.9% | 51.7% |
| Medium | 598 | 33.9% | 36.2% |
| Low | 992 | 6.9% | 12.1% |

The top 10% of customers by score churn at 84.3% (lift 2.97). Contacting the top 20% reaches 52.9% of churners; the top 30% reaches 71.1%.

## Model Risk Review

| Risk | Test | Result | Conclusion |
|---|---|---|---|
| **Leakage** | IV above 0.5 for Contract, Tenure and Referrals; re-ran the score without Tenure and Referrals | AUC falls from 0.869 to 0.841. Median tenure is 10 months for churners vs 42 for stayers | Tenure is measured at quarter end and stops when a customer leaves, so part of its power comes from the churn event itself. Tenure should be measured at the start of the quarter |
| **Population drift** | PSI of the score: train vs test, and train vs newly joined customers | 0.004 (train vs test); **0.918** (train vs Joined) | Joined customers look nothing like the training population (all have under 12 months of tenure). The 47.6% of them flagged High risk should not be relied on; new customers need their own score |
| **Correlated factors** | Correlation of factor scores | The three streaming factors correlate at 0.96-0.99 | The same information is counted three times in an equal-weight average |
| **Model choice** | Logistic regression on WoE values, same train / test split | AUC 0.907 on the test set vs 0.869 | A WoE logistic scorecard ranks risk better and handles correlated factors |

**Overall:** the scorecard ranks risk well and is easy to explain, but it should be rebuilt as a WoE logistic scorecard with tenure measured at the start of the period, and it should not be used to score new customers.

## Recommendations

1. **Move month-to-month customers to longer contracts** with targeted offers; this group drives most churn.
2. **Bundle online security and tech support** for new internet customers; customers without them churn far more.
3. **Contact the "Priority retain" segment first** (high value, high risk), then run low-cost campaigns for "Low-cost retain".
4. **Run an onboarding programme for new customers**, who are structurally high risk in their first year.

## Limitations

- One quarter of data only: no out-of-time validation is possible; the score should be re-validated on later periods.
- Risk and value both depend on tenure, so very few customers are both high value and high risk (58 in the "Priority retain" segment).
- The Power BI dashboard in `report/` was built on an earlier version of the analysis.

## Repository Structure

```
├── dataset/                    # raw data and data dictionary
├── notebooks/
│   └── churn_analysis.ipynb    # full analysis, with outputs
├── output/                     # ROC curve + tables for Power BI (customers, factor_levels, decile_lift)
├── report/
│   ├── churn_dashboard.pbix    # Power BI dashboard
│   └── churn_presentation.pptx
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
```

The notebook locates the `dataset/` folder automatically, whether it is opened from the repository root or from `notebooks/`.

## Tools

Python (pandas, NumPy, scikit-learn, matplotlib), Power BI

## Data

Telecom customer churn dataset (7,043 customers, 38 columns), with a data dictionary in `dataset/telecom_data_dictionary.csv`.
