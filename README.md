# Retail Chain Sales — Regression-Based Business Insights

**Analyst:** Aparna Srivastava  
**Part:** Part 3 — Regression Analysis  
**Dataset:** 320 store-month records, 80 retail stores, Jan–Apr 2025

---

## Business Problem

A retail chain's leadership team wants to understand which store-level factors drive monthly sales performance. They are considering decisions around marketing investment, inventory management, staffing, pricing (discounts), and store expansion by format or region. This analysis uses linear regression to identify the variables most strongly associated with monthly sales and translate those statistical findings into business recommendations.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Records:** 320 (80 stores × 4 months)  
**Source:** Provided retail chain operational dataset

### Variables

| Variable | Type | Role | Notes |
|----------|------|------|-------|
| store_id | Categorical / ID | Identifier only | Not used in regression |
| month | Date | Temporal identifier | Not used as predictor |
| region | Categorical | Independent (as dummies) | East, North, South, West |
| store_type | Categorical | Independent (as dummies) | Airport, High Street, Mall, Residential |
| marketing_spend | Numerical | Independent | Monthly marketing budget (₹) |
| footfall | Numerical | Independent | Monthly visitor count |
| avg_discount_pct | Numerical | Excluded from final model | Insufficient independent signal |
| staff_count | Numerical | Excluded from final model | Correlated with store size effects |
| inventory_availability_pct | Numerical | Independent | % of SKUs available |
| competitor_distance_km | Numerical | Excluded from final model | 6 missing values; weak predictor |
| holiday_flag | Binary | Excluded from final model | Captured through footfall |
| customer_rating | Numerical | Independent | 8 missing values imputed with median |
| **monthly_sales** | **Numerical** | **Dependent Variable** | Target variable for all models |
| monthly_profit | Numerical | Excluded | Data leakage risk — outcome derived from sales |

---

## Data Preparation

Two variables had missing values:
- `competitor_distance_km`: 6 nulls → imputed with column median
- `customer_rating`: 8 nulls → imputed with column median

`monthly_profit` was excluded from all models to avoid data leakage (it is derived from `monthly_sales` and would artificially inflate model performance).

---

## Regression Approach

Four models were built:

| Model | Type | Predictors | R-squared |
|-------|------|------------|-----------|
| Model A | Simple Linear | marketing_spend | 0.1672 |
| Model B | Simple Linear | footfall | 0.7363 |
| Model C | Simple Linear | inventory_availability_pct | 0.0131 |
| **Model D** | **Multiple Linear** | **10 predictors** | **0.8312** |

**Model D is the final selected model** (Adj R² = 0.8257, n = 320).

---

## Dummy Variable Approach

Categorical variables cannot enter regression as text. Binary dummy variables were created:

### Region (Reference Category: East)
| Dummy Variable | Stores It Captures |
|---------------|-------------------|
| region_North | Stores in North region |
| region_South | Stores in South region |
| region_West | Stores in West region |
| *(East dropped — reference)* | |

### Store Type (Reference Category: Airport)
| Dummy Variable | Stores It Captures |
|---------------|-------------------|
| stype_HighStreet | High Street format stores |
| stype_Mall | Mall format stores |
| stype_Residential | Residential format stores |
| *(Airport dropped — reference)* | |

Dropping one category per group prevents the dummy variable trap (perfect multicollinearity). All coefficients are interpreted relative to the reference category.

---

## Model Comparison Summary

| Metric | Model A | Model B | Model C | Model D |
|--------|---------|---------|---------|---------|
| R-squared | 0.1672 | 0.7363 | 0.0131 | **0.8312** |
| Adj R-squared | — | — | — | **0.8257** |
| Predictors | 1 | 1 | 1 | 10 |
| Recommended | No | Supplementary | No | **Yes** |

---

## Final Model — Key Findings

Model D equation:

```
monthly_sales = 82,185 + 1.21 × marketing_spend + 34.01 × footfall
              + 3,048 × inventory_availability_pct + 13,521 × customer_rating
              + [region and store type adjustments]
```

**Statistically significant predictors (p < 0.05):**
- footfall ✓
- inventory_availability_pct ✓
- customer_rating ✓
- marketing_spend ✓
- region_West ✓
- region_North ✓
- stype_HighStreet ✓
- stype_Mall ✓
- stype_Residential ✓

**Not significant:**
- region_South (p = 0.39)

---

## Business Recommendation

1. **Footfall is the #1 lever** — every additional visitor is worth ~₹34 in monthly sales
2. **Customer experience has measurable financial value** — each 1-point rating improvement = ~₹13,521/month
3. **Inventory stockouts cost real revenue** — each 1% availability drop = ~₹3,048 lost monthly
4. **Marketing contributes positively but works primarily through footfall** — measure the marketing→footfall link
5. **West and North regions outperform East** — consider preferential expansion in these markets
6. **Airport and High Street formats outperform Mall and Residential** (controlling for traffic)

Full details in: `outputs/final_recommendation.md`

---

## Assumptions and Limitations

- Linear relationships assumed between predictors and sales
- Four-month observation window — seasonal effects beyond Q1/Q2 not captured
- Regression shows statistical association, not causal proof
- Store-level unobserved factors (management quality, micro-location) not modelled
- Results are specific to this dataset and time period — should be validated on future data

---

## Screenshots Included

| File | Contents |
|------|----------|
| `screenshots/simple_regression_output.png` | Scatter plots and regression lines for Models A and B |
| `screenshots/multiple_regression_output.png` | Coefficient bar chart and regression summary table for Model D |
| `screenshots/residuals_preview.png` | Residuals vs fitted, residual histogram, and top residual stores |
| `screenshots/model_comparison_preview.png` | Comparison table across all four models |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```

---

*Analysis conducted using Python (pandas, statsmodels, matplotlib, openpyxl) and Excel.*
