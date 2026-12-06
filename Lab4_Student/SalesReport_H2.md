# H2 sales report | July–December 2025

**Validated net revenue was USD 377,461.96 across 825 of 923 source rows, for 89.38% row coverage.** Net revenue includes 22 retained returns with signed revenue of −USD 8,685.75. [H2 metrics](H2_metrics.md#headline-metrics)

## Sales observations

East recorded the highest net revenue and West the lowest. [Regional results](H2_metrics.md#net-revenue-by-region)

| Region | Net revenue (USD) |
|---|---:|
| East | 112,523.29 |
| North | 99,038.57 |
| South | 83,026.58 |
| West | 82,873.52 |

October was the lowest month at **USD 16,242.92**, down **77.70% from September** and **76.89% below the six-month median**. Net revenue rose **340.42% in November** from October’s low base. July was the highest month. Month-over-month comparisons use the preceding month as the denominator. [Monthly observations](H2_metrics.md#monthly-observations)

![Validated monthly net revenue for July through December 2025](./H2_monthly_revenue.png)

## Data quality and exclusions

- The raw profile found 23 later duplicate occurrences, 68 rows missing a region, 96 region label variants, and 19 revenue discrepancies. These defect counts can overlap. [H2 profile](H2_profile.md#raw-defect-counts-and-examples)
- Cleaning removed 23 later duplicates, including four rows missing a region. It quarantined the remaining 64 rows missing a region and 11 category price outliers. Zero rows were quarantined for invalid inputs. [Cleaning log](H2_cleaning_log.md#row-accounting)
- Cleaning corrected 19 revenue amounts on ready rows, reducing those amounts by USD 309.62 in total. The unvalidated raw total was USD 509,895.91, 35.09% above validated net revenue using validated net revenue as the denominator. That difference reflects both recomputation and exclusions. [Cleaning log](H2_cleaning_log.md#transformations-after-deduplication) · [H2 metrics](H2_metrics.md#headline-metrics)

## Limitations

Coverage measures the share of source rows retained. The share of all business revenue represented by those rows is unknown. The available evidence establishes the size and timing of the October decline, and its cause remains undetermined. [H2 metrics](H2_metrics.md) · [Data contract](DATA-CONTRACT.md)

## Recommended actions and management judgments

- Prioritize a review of October. Ask regional leads to reconcile the month against source transaction records and document verified findings before making operating changes.
- Ask the sales data owner to resolve missing region assignments and verify flagged prices against source records before deciding whether to release quarantined rows.
- Ask the export owner to check for duplicate IDs, require region values, and reconcile recorded revenue to units and price before distributing future exports.

*Stage — Report builder. Inputs — [H2 profile](H2_profile.md), [H2 cleaning log](H2_cleaning_log.md), [H2 metrics](H2_metrics.md), and [monthly chart](H2_monthly_revenue.png). Rules — [data contract](DATA-CONTRACT.md). Output — `SalesReport_H2.md`.*
