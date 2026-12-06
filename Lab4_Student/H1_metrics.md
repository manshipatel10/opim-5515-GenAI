# H1 sales metrics

- Stage — Aggregator
- Inputs — `H1_cleaned.csv`, `H1_cleaning_log.md`, `H1_profile.md`
- Verification references — `DATA-CONTRACT.md` and `Q1Q2_sales_raw.csv`
- Outputs — `H1_metrics.md` and `H1_monthly_revenue.png`
- Verified source lineage — `Q1Q2_sales_raw.csv`, SHA-256 `6017cf07e9e37baa41055c47d476e12efa94b1f650b7ca37acaa17891bca12b0`.
- Verified row accounting — 1,040 raw = 40 duplicate + 25 missing-input + 0 invalid-input + 6 price-outlier + 969 ready. Source lines form a complete, disjoint partition.

| Metric | Value |
|---|---:|
| Validated net revenue (USD) | 433,741.34 |
| Total signed units | 6,055 |
| Retained return rows | 18 |
| Signed retained return revenue (USD) | -9,345.57 |
| Ready rows | 969 |
| Raw rows | 1,040 |
| Row coverage (ready ÷ raw) | 93.17% |
| Unvalidated raw total (USD) | 492,574.30 |
| Raw minus validated net revenue (USD) | 58,832.96 |
| Raw revenue overstatement diagnostic | 13.56% |

The diagnostic is (unvalidated raw total − validated net revenue) ÷ validated net revenue × 100. It reflects recomputation and exclusions. A negative value indicates understatement.

## Net revenue by month

| Month | Net revenue (USD) |
|---|---:|
| January | 82,142.50 |
| February | 66,553.72 |
| March | 78,992.83 |
| April | 65,753.69 |
| May | 69,512.12 |
| June | 70,786.48 |

## Net revenue by region

| Region | Net revenue (USD) |
|---|---:|
| East | 110,516.51 |
| North | 94,306.90 |
| South | 109,219.70 |
| West | 119,698.23 |

## Net revenue by product category

| Product category | Net revenue (USD) |
|---|---:|
| Accessories | 27,486.44 |
| Apparel | 53,937.41 |
| Equipment | 74,059.13 |
| Footwear | 104,845.75 |
| Outerwear | 173,412.61 |

## Monthly observations

April had the lowest net revenue at USD 65,753.69, 6.27% below the six-month median of USD 70,149.30. January had the highest at USD 82,142.50.
April fell 16.76% from March, using March as the denominator.
May rose 5.72% from April, using April as the denominator.

## Manual verification example

Raw source line 2, transaction `T100676` — 9 units × USD 177.78 = USD 1,600.02.
