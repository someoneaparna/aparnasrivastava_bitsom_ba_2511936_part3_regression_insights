# Residual Analysis
**Model Used:** Model D — Multiple Linear Regression  
**Analyst:** Aparna Srivastava

---

## What Are Residuals?

A residual is the difference between what the model predicted a store would sell and what it actually sold:

```
Residual = Actual Monthly Sales − Predicted Monthly Sales
```

- **Positive residual:** The store sold *more* than the model expected (model under-predicted)
- **Negative residual:** The store sold *less* than the model expected (model over-predicted)

Large residuals in either direction highlight stores that behave unusually relative to the overall pattern — these are often the most valuable stores to investigate for strategic learning.

---

## Predicted vs Actual — Overview

Model D was applied to all 320 store-month records. The predicted values and residuals were computed for every record.

Key summary statistics of residuals:

| Statistic | Value |
|-----------|-------|
| Mean Residual | ~0 (by construction in OLS) |
| Standard Deviation | ~42,500 |
| Min Residual | −159,206 |
| Max Residual | +115,882 |
| Records Within ±50,000 | ~72% |

---

## Top 5 Positive Residuals (Model Under-Predicted)

These stores sold significantly more than the model anticipated based on their characteristics.

| Store ID | Month | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-------|--------|------------|-------------------|----------------------|--------------|
| STR-1028 | Apr-25 | East | Mall | 713,611 | 597,729 | +115,882 |
| STR-1073 | Mar-25 | East | Residential | 813,317 | 702,192 | +111,125 |
| STR-1019 | Mar-25 | East | Residential | 788,088 | 697,763 | +90,324 |
| STR-1026 | Apr-25 | East | Mall | 625,514 | 538,361 | +87,153 |
| STR-1050 | Apr-25 | North | Residential | 735,787 | 648,708 | +87,079 |

### Business Interpretation — Positive Residuals

These stores are outperforming model expectations. Possible reasons include:

1. **Exceptional store management** — leadership, staff engagement, or local marketing initiatives not captured in the dataset
2. **Micro-location advantages** — proximity to transit hubs, schools, or dense residential clusters that drive footfall beyond what the regional dummy captures
3. **Special events or promotions** — one-off local events during that specific month
4. **Loyal customer base** — repeat buyer behaviour not reflected in footfall counts

**Strategic implication:** These stores should be studied closely. If the over-performance stems from replicable management practices or store design, rolling those practices out to other locations could lift overall chain performance.

---

## Top 5 Negative Residuals (Model Over-Predicted)

These stores sold significantly less than the model expected.

| Store ID | Month | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-------|--------|------------|-------------------|----------------------|--------------|
| STR-1017 | Mar-25 | West | High Street | 685,379 | 844,585 | −159,206 |
| STR-1023 | Feb-25 | South | Mall | 627,172 | 769,876 | −142,704 |
| STR-1012 | Jan-25 | West | Residential | 595,468 | 713,036 | −117,569 |
| STR-1007 | Feb-25 | West | Mall | 800,452 | 915,004 | −114,552 |
| STR-1009 | Jan-25 | North | Residential | 641,865 | 743,049 | −101,184 |

### Business Interpretation — Negative Residuals

These stores are underperforming relative to what their characteristics suggest they should achieve. Possible explanations include:

1. **Local competition** — nearby competitor stores not fully reflected in the competitor_distance_km variable
2. **Operational issues** — stockouts, staffing problems, or poor in-store experience during those months
3. **Seasonal sensitivity** — January and February records feature heavily, suggesting some stores may be more vulnerable to post-holiday sales dips
4. **Data quality gaps** — if marketing spend for these stores was mis-recorded, the model input would be skewed

**Strategic implication:** These stores warrant targeted operational audits. Investigating whether the under-performance is driven by controllable factors (staffing, inventory, local marketing) could recover meaningful revenue.

---

## Under-Prediction vs Over-Prediction by Store Type

| Store Type | Avg Residual | Pattern |
|------------|-------------|---------|
| Airport | Near zero | Well-fitted |
| High Street | Slightly negative | Mild over-prediction |
| Mall | Mixed | High variance, some extreme outliers |
| Residential | Slightly positive | Mild under-prediction |

The model tends to **over-predict Mall stores** in lower-performing months and **under-predict Residential stores** in high-traffic months. This suggests the store type dummies capture the average difference but not the high within-type variability.

---

## Residual Pattern Assessment

Visually (see `screenshots/residuals_preview.png`), residuals appear roughly normally distributed and randomly scattered around zero across fitted values. This supports the assumption that the linear model is reasonably well-specified for this dataset.

There is no strong evidence of:
- Systematic bias in a particular direction across fitted value ranges
- Heteroscedasticity severe enough to invalidate conclusions
- A non-linear pattern requiring transformation

Minor spread does increase at higher fitted values, which is common in sales data. Overall, Model D's residuals are within acceptable bounds for business interpretation purposes.

---

## Key Takeaways

1. The model performs well for the majority of stores (residuals within ±₹50,000 for ~72% of records)
2. Extreme residuals are concentrated in East region Residential and Mall stores
3. Positive outliers represent **learning opportunities** — understand what makes them outperform
4. Negative outliers represent **intervention targets** — investigate operational barriers
5. No systematic bias detected, supporting Model D's use for business decision-making
