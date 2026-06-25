# Model Equations & Coefficient Explanations
**Analyst:** Aparna Srivastava  
**Study:** Retail Chain — Monthly Sales Regression Analysis

---

## Simple Regression Equations

### Model A — Marketing Spend Predictor

```
monthly_sales = 560,777.35 + 2.1296 × marketing_spend
```

| Term | Value | What It Means |
|------|-------|---------------|
| Intercept (560,777.35) | Baseline | If a store spent ₹0 on marketing, the model estimates ₹5.6 lakh in base monthly sales |
| Coefficient (2.1296) | Slope | For every ₹1 increase in marketing spend, monthly sales are expected to rise by ₹2.13 |
| R² = 0.1672 | Fit | Only 16.7% of sales variability explained by marketing alone |

**Business reading:** Statistically significant but practically limited. Marketing contributes positively, but many other forces are at work.

---

### Model B — Footfall Predictor

```
monthly_sales = 446,410.58 + 35.6780 × footfall
```

| Term | Value | What It Means |
|------|-------|---------------|
| Intercept (446,410.58) | Baseline | Estimated base sales with zero visitors — a theoretical floor |
| Coefficient (35.6780) | Slope | Each additional store visitor is associated with ₹35.68 more in monthly sales |
| R² = 0.7363 | Fit | 73.6% of sales variance explained by footfall alone |

**Business reading:** The strongest single variable. Getting more customers through the door is directly and powerfully linked to sales performance.

---

### Model C — Inventory Availability Predictor

```
monthly_sales = 484,814.26 + 2,217.83 × inventory_availability_pct
```

| Term | Value | What It Means |
|------|-------|---------------|
| Intercept (484,814.26) | Baseline | Estimated base sales at 0% inventory availability |
| Coefficient (2,217.83) | Slope | Each 1 percentage point increase in availability is associated with ₹2,218 more in sales |
| R² = 0.0131 | Fit | Only 1.3% of variance explained — very weak standalone predictor |

**Business reading:** Directionally logical but statistically weak as a standalone predictor. Inventory availability matters more in combination with other variables.

---

## Multiple Regression Equation — Model D (Final Selected Model)

```
monthly_sales = 82,185.18
              + 1.2092 × marketing_spend
              + 34.0144 × footfall
              + 3,048.11 × inventory_availability_pct
              + 13,520.58 × customer_rating
              + 6,089.50 × region_North
              + 20,117.94 × region_West
              + 18,492.64 × stype_HighStreet
              − 24,559.91 × stype_Mall
              − 42,662.45 × stype_Residential
              + [region_South: not significant]
```

---

## Coefficient Explanations — Model D

### Intercept: 82,185.18
The model's estimated monthly sales when all numeric predictors are zero and the store belongs to the reference categories (East region, Airport store type). This is a mathematical construct rather than a practically observed scenario.

---

### marketing_spend: +1.2092 (p < 0.001)
With all other factors held constant, each additional ₹1 in marketing spend is associated with ₹1.21 in additional monthly sales. The return on marketing appears modest when footfall and other factors are already accounted for — suggesting that marketing's primary effect may work *through* footfall rather than independently.

---

### footfall: +34.0144 (p < 0.001)
The strongest numerical predictor in the full model. Each additional visitor to a store, holding other factors constant, is associated with ₹34.01 in additional monthly sales. Leadership should prioritise initiatives that drive customer traffic — footfall campaigns, accessibility improvements, event partnerships.

---

### inventory_availability_pct: +3,048.11 (p < 0.001)
In the multiple regression, inventory becomes significantly more important than in the simple model. Each 1% improvement in product availability is associated with ₹3,048 in additional monthly sales, holding all else constant. This is the case for preventing lost sales due to stockouts.

---

### customer_rating: +13,520.58 (p < 0.001)
A 1-point improvement in average customer rating (on the survey scale used) is associated with ₹13,521 additional monthly sales, holding other factors constant. Customer satisfaction has a meaningful economic value — poor experience directly costs revenue.

---

## Dummy Variable Explanations

### Approach Used
Dummy variables were created to convert categorical variables into numerical inputs for regression.

**Rule applied:** One category per group was excluded to serve as the reference (baseline). All coefficients for the remaining categories are interpreted relative to that baseline.

---

### Region Dummies — Reference Category: East

| Variable | Coefficient | P-value | Interpretation |
|----------|-------------|---------|----------------|
| region_North | +6,089.50 | 0.005 | North stores sell ~₹6,090 more per month than East stores, all else equal |
| region_South | +20,179.41 | 0.387 | Not statistically significant — South stores not meaningfully different from East |
| region_West | +20,117.94 | 0.005 | West stores sell ~₹20,118 more per month than East stores, all else equal |

**East is the reference:** A store in the East region has no dummy variable — it is the baseline against which North, South, and West are compared.

---

### Store Type Dummies — Reference Category: Airport

| Variable | Coefficient | P-value | Interpretation |
|----------|-------------|---------|----------------|
| stype_HighStreet | +18,492.64 | 0.003 | High Street stores sell ~₹18,493 more per month than Airport stores, all else equal |
| stype_Mall | −24,559.91 | 0.008 | Mall stores sell ~₹24,560 *less* per month than Airport stores, all else equal |
| stype_Residential | −42,662.45 | < 0.001 | Residential stores sell ~₹42,662 *less* per month than Airport stores, all else equal |

**Airport is the reference:** Airport stores have very high footfall by nature. Other formats, when footfall is controlled for, may actually have lower *unexplained* sales — the dummy captures the residual format effect beyond traffic volume.

---

## Why These Dummy Variables Were Chosen

Categorical variables cannot be entered directly into a regression equation as text. Converting them to binary (0/1) dummies allows the model to estimate how much each category differs from the reference, holding all other variables constant.

Both `region` and `store_type` were selected because:
- They represent strategic segmentation variables leadership uses to allocate budgets
- Preliminary analysis showed meaningful variation in average sales across both groups
- Including them prevents the model from attributing location and format effects to the numerical predictors

---

## Final Model Selection

**Model D is selected as the final model.**

Reasons:
1. R² = 0.8312 — explains 83% of sales variance vs 74% for the best simple model (Model B)
2. Adjusted R² = 0.8257 — confirms the added predictors genuinely improve the model, not just inflate R²
3. Includes both operational drivers (footfall, inventory, marketing) and structural controls (region, store type)
4. Most predictors are statistically significant (8 out of 10)
5. Residuals appear reasonably well-behaved (random, near-normally distributed)

Model B (footfall only) is retained as a communication tool for leadership who need a single-number story: "getting more people in the door is the most powerful lever."
