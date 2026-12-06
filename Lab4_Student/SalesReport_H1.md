# H1 sales report | January–June 2025

**Validated net revenue was USD 433,741.34 across 969 of 1,040 source rows, for 93.17% row coverage.** Net revenue includes 18 retained returns with signed revenue of −USD 9,345.57. [H1 metrics](H1_metrics.md)

## Sales observations

West recorded the highest net revenue and North the lowest. [Regional results](H1_metrics.md#net-revenue-by-region)

| Region | Net revenue (USD) |
|---|---:|
| West | 119,698.23 |
| East | 110,516.51 |
| South | 109,219.70 |
| North | 94,306.90 |

January was the highest month at USD 82,142.50. April was the lowest at USD 65,753.69, down 16.76% from March and 6.27% below the six-month median. May rose 5.72% from April. The month-over-month comparisons use the preceding month as the denominator. [Monthly observations](H1_metrics.md#monthly-observations)

![Validated monthly net revenue for January through June 2025](./H1_monthly_revenue.png)

## Data quality and exclusions

- The raw profile found 40 later duplicate occurrences, 27 rows with a missing region, 124 region label variants, and 31 rows where recorded revenue differed from the amount calculated from units and price. Raw defect counts can overlap. [H1 profile](H1_profile.md#defect-counts-and-examples)
- Cleaning removed 40 duplicate occurrences, including two rows with a missing region. It quarantined the remaining 25 rows with a missing region and six category price outliers. Zero rows were quarantined for invalid inputs. Each excluded source row had one disposition. [Cleaning log](H1_cleaning_log.md#row-accounting)
- Cleaning corrected 30 revenue amounts on retained rows, reducing those recorded amounts by USD 219.90 in total. The unvalidated raw total was USD 492,574.30, or 13.56% above validated net revenue using validated net revenue as the denominator. This diagnostic reflects both corrections and exclusions. [Cleaning log](H1_cleaning_log.md#transformations-after-deduplication) · [H1 metrics](H1_metrics.md)

## Limitations

Coverage measures the share of source rows retained. The share of all business revenue represented by those rows is unknown. The monthly results show when revenue changed. The available artifacts do not establish why it changed. [H1 metrics](H1_metrics.md) · [Data contract](DATA-CONTRACT.md)

## Recommended actions and management judgments

- Prioritize an April review. Ask regional leads to reconcile April against source transaction records and document any verified findings before making operating changes.
- Ask the sales data owner to resolve missing region assignments and verify the flagged prices against transaction records before deciding whether to release quarantined rows.
- Ask the export owner to check for duplicate transaction IDs, require a region, and reconcile recorded revenue against units and price before distributing future sales exports.

*Stage — Report builder. Inputs — [H1 profile](H1_profile.md), [H1 cleaning log](H1_cleaning_log.md), [H1 metrics](H1_metrics.md), and [monthly revenue chart](H1_monthly_revenue.png). Output — `SalesReport_H1.md`.*
