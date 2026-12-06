# H2 sales metrics

- Stage — Aggregator only
- Inputs — `H2_cleaned.csv`, `H2_cleaning_log.md`, `H2_profile.md`, and `DATA-CONTRACT.md`
- Source verification — `Q3Q4_sales_raw.csv`
- Outputs — `H2_metrics.md` and `H2_monthly_revenue.png`

## Validation

- Matched source filename and SHA-256 `904a2869c4e84e124b28ef4b423db86c0a61dd58d5077a14a4ddfbb9f1ef3a17` to both approved artifacts.
- Reconciled 923 raw = 23 later duplicates + 64 missing-input + 0 invalid-input + 11 price-outlier + 825 ready. Audited and ready source lines partition the raw CSV.
- Verified ready IDs, parsed dates and labels, units, prices, and recalculated cents against source rows.
- Matched coverage and retained returns to the cleaning log and unvalidated raw revenue to the profile. Each grouped total reconciles to validated net revenue. Read back the chart PNG.

## Headline metrics

| Metric | Value |
|---|---:|
| Validated net revenue (USD) | 377,461.96 |
| Total signed units | 4,988 |
| Retained returns | 22 |
| Signed retained return revenue (USD) | -8,685.75 |
| Ready rows | 825 |
| Raw rows | 923 |
| Row coverage (ready ÷ raw) | 89.38% |
| Unvalidated raw total (USD) | 509,895.91 |
| Raw minus validated net revenue (USD) | 132,433.95 |
| Raw revenue overstatement diagnostic | 35.09% |

The diagnostic divides the raw-minus-validated difference by validated net revenue and multiplies by 100. It includes the effects of recomputation and exclusions. A negative result indicates understatement.

## Net revenue by month

| Month | Net revenue (USD) |
|---|---:|
| July | 82,142.55 |
| August | 65,651.93 |
| September | 72,830.53 |
| October | 16,242.92 |
| November | 71,536.50 |
| December | 69,057.53 |

## Net revenue by region

| Region | Net revenue (USD) |
|---|---:|
| East | 112,523.29 |
| North | 99,038.57 |
| South | 83,026.58 |
| West | 82,873.52 |

## Net revenue by product category

| Product category | Net revenue (USD) |
|---|---:|
| Accessories | 20,518.30 |
| Apparel | 40,108.36 |
| Equipment | 52,313.74 |
| Footwear | 103,308.19 |
| Outerwear | 161,213.37 |

## Monthly observations

October was the lowest month at USD 16,242.92, 76.89% below the six-month median of USD 70,297.02. July was the highest at USD 82,142.55.
October fell 77.70% from September. The preceding month is the denominator.
November rose 340.42% from October. The preceding month is the denominator.

![Validated H2 monthly net revenue](./H2_monthly_revenue.png)

## Manual verification

Transaction `T200019`, raw source line 2 — 4 units × USD 131.74 = USD 526.96.
