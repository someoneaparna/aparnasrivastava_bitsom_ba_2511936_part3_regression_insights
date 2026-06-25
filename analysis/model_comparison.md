# Model Comparison Report
**Project:** Retail Chain Sales — Regression Analysis  
**Analyst:** Aparna Srivastava  
**Dataset:** business_regression_data.xlsx (320 records, 14 variables)

---

## Overview

Four regression models were built and evaluated to explain what drives monthly sales across 80 retail stores observed over four months. The models progress from simple single-predictor baselines to a comprehensive multiple regression designed for actionable business decisions.

---

## Model Definitions

| Model | Type | Dependent Variable | Predictors Used |
|-------|------|--------------------|-----------------|
| Model A | Simple Linear Regression | monthly_sales | marketing_spend |
| Model B | Simple Linear Regression | monthly_sales | footfall |
| Model C | Simple Linear Regression | monthly_sales | inventory_availability_pct |
| Model D | Multiple Linear Regression | monthly_sales | marketing_spend, footfall, inventory_availability_pct, customer_rating + 6 dummy variables |

---

## Model A — Marketing Spend

**Variables:** monthly_sales ~ marketing_spend

| Metric | Value |
|--------|-------|
| R-squared | 0.1672 |
| Coefficient | 2.1296 |
| P-value | < 0.001 |
| Intercept | 560,777.35 |

**Regression Equation:**  
`monthly_sales = 560,777.35 + 2.1296 × marketing_spend`

**Significant Variables:** marketing_spend (p < 0.001)

**Business Usefulness:**  
Marketing spend is statistically significant but only explains 16.7% of the variation in monthly sales. This tells us that spending more on marketing does have a measurable positive association with sales, but marketing alone is far from the full picture. Leadership should not expect dramatic returns from marketing investment in isolation.

**Limitations:**  
- Does not account for store type, location, or customer traffic
- Likely capturing a confounding effect (bigger stores spend more and also sell more)
- No causal direction established

---

## Model B — Footfall

**Variables:** monthly_sales ~ footfall

| Metric | Value |
|--------|-------|
| R-squared | 0.7363 |
| Coefficient | 35.6780 |
| P-value | < 0.001 |
| Intercept | 446,410.58 |

**Regression Equation:**  
`monthly_sales = 446,410.58 + 35.6780 × footfall`

**Significant Variables:** footfall (p < 0.001)

**Business Usefulness:**  
Footfall is by far the strongest single predictor, explaining 73.6% of monthly sales variance. Every additional visitor is associated with approximately ₹35.68 in sales. This is the most actionable simple insight — driving more customers into stores directly correlates with higher revenue.

**Limitations:**  
- Still leaves 26.4% unexplained
- Does not account for store location effects or operational quality
- Does not help leadership understand *why* some stores have higher footfall

---

## Model C — Inventory Availability

**Variables:** monthly_sales ~ inventory_availability_pct

| Metric | Value |
|--------|-------|
| R-squared | 0.0131 |
| Coefficient | 2,217.83 |
| P-value | 0.0406 |
| Intercept | 484,814.26 |

**Regression Equation:**  
`monthly_sales = 484,814.26 + 2,217.83 × inventory_availability_pct`

**Significant Variables:** inventory_availability_pct (marginally significant, p = 0.04)

**Business Usefulness:**  
Very limited as a standalone predictor. Only 1.3% of variance explained. While the direction of the relationship is logical (better stock availability → more sales), this variable alone provides almost no predictive power.

**Limitations:**  
- Essentially uninformative as a single predictor
- Its value emerges when combined with other variables (as seen in Model D)
- P-value of 0.04 is only borderline significant

---

## Model D — Multiple Regression (Selected Final Model)

**Variables:** monthly_sales ~ marketing_spend + footfall + inventory_availability_pct + customer_rating + region_North + region_South + region_West + stype_HighStreet + stype_Mall + stype_Residential

| Metric | Value |
|--------|-------|
| R-squared | 0.8312 |
| Adjusted R-squared | 0.8257 |
| No. Observations | 320 |
| No. Predictors | 10 |

**Significant Variables (p < 0.05):**  
footfall, inventory_availability_pct, customer_rating, region_West, stype_HighStreet, stype_Mall, stype_Residential, marketing_spend

**Business Usefulness:**  
Model D is the most comprehensive and useful model. It explains 83.1% of monthly sales variance while accounting for store location and format. It enables leadership to isolate the effect of each factor while holding others constant — a major improvement over simple regression.

**Limitations:**  
- Does not capture seasonal effects beyond a 4-month window
- Store-specific factors (management quality, local competition) not fully modelled
- Regression shows association, not causation

---

## Summary Comparison Table

| Metric | Model A | Model B | Model C | Model D |
|--------|---------|---------|---------|---------|
| R-squared | 0.1672 | 0.7363 | 0.0131 | **0.8312** |
| Adj R-squared | — | — | — | **0.8257** |
| No. Predictors | 1 | 1 | 1 | 10 |
| Significant Predictors | 1 | 1 | 1 (borderline) | 8 |
| Business Actionability | Low | Medium | Very Low | High |
| Recommended? | No | Context only | No | **Yes** |

---

## Conclusion

Model D (Multiple Regression) is selected as the final model. It offers the highest explanatory power (R² = 0.83), captures both operational and location-based factors, and provides leadership with a multi-dimensional view of what drives monthly store sales.

Model B is retained as a useful supplementary reference for understanding footfall impact in isolation.
