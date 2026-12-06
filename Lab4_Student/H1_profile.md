# H1 sales data profile

- Stage — Profiler only
- Input — `Q1Q2_sales_raw.csv`
- Output — `H1_profile.md`
- Source SHA-256 — `6017cf07e9e37baa41055c47d476e12efa94b1f650b7ca37acaa17891bca12b0`
- Source size — 1,040 data rows and 8 columns. The header is physical line 1.

## Column profile

| Column | Populated | Missing | Distinct nonblank raw values | Observed values or range |
|---|---:|---:|---:|---|
| `transaction_id` | 1,040 | 0 | 1,000 | 1,000 verbatim nonblank IDs |
| `date` | 1,040 | 0 | 463 | 180 calendar days, 2025-01-01 through 2025-06-30 |
| `region` | 1,013 | 27 | 16 | East (266), North (229), South (255), West (263) (recognized raw rows mapped for counting) |
| `store_id` | 1,040 | 0 | 12 | Identifier field |
| `product_category` | 1,040 | 0 | 5 | Accessories (214), Apparel (213), Equipment (204), Footwear (193), Outerwear (216) (raw rows) |
| `units` | 1,040 | 0 | 20 | -10 to 12; 19 negative and 0 zero |
| `unit_price` | 1,040 | 0 | 963 | USD 8.01 to 760.60 |
| `revenue` | 1,040 | 0 | 993 | USD -1,718.08 to 7,172.40 recorded |

## Date formats

| Accepted format | Raw rows |
|---|---:|
| YYYY-MM-DD | 347 |
| MM/DD/YYYY | 347 |
| DD-Mon-YYYY | 346 |

## Defect counts and examples

Counts are on raw rows and may overlap. Examples use physical CSV lines. IDs were compared verbatim, with whitespace-only IDs treated as missing.

| Check | Raw rows | Examples |
|---|---:|---|
| Duplicate ID | 40 | line 38, `T100943` (first at line 36); line 234, `T100518` (first at line 43); line 310, `T100971` (first at line 300) |
| Missing required input | 27 | line 26, `T100168` (region); line 57, `T100782` (region); line 91, `T100736` (region) |
| Invalid date | 0 | — |
| Unknown region | 0 | — |
| Unknown category | 0 | — |
| Unparseable or noninteger units | 0 | — |
| Unparseable or nonfinite price | 0 | — |
| Nonpositive price | 0 | — |
| Region alias or case/spacing variant | 124 | line 4, `T100838` (`SOUTH` → South); line 6, `T100482` (`WEST` → West); line 10, `T100305` (`south` → South) |
| Category case/spacing variant | 0 | — |
| Missing raw revenue | 0 | — |
| Unparseable or nonfinite raw revenue | 0 | — |
| Raw revenue differs from calculated cents | 31 | line 2, `T100676` (USD 1,440.02 vs 1,600.02); line 18, `T100018` (USD 1,755.86 vs 1,950.96); line 19, `T100691` (USD 213.48 vs 237.20) |

- The duplicate-ID count is the number of later occurrences across 40 repeated IDs. There are 17 exact repeated rows beyond their first occurrence.
- The revenue discrepancy check compared 1,040 rows using units × unit price rounded to cents with ROUND_HALF_UP. 0 rows could not be compared.
- Negative units indicate returns under the contract. There are 19 raw return rows. Examples include line 187, `T100283`; line 222, `T100163`; line 251, `T100191`.

## Unit-price medians and high-price flags

The median population comprises 975 rows after selecting the first occurrence of each nonblank ID in source order and screening for missing or invalid required fields. This calculation uses canonical product categories and includes returns and all otherwise eligible prices before any outlier exclusion. Recorded revenue is outside the eligibility test. The threshold is strictly greater than three times the exact category median. Even-sized groups use the mean of the middle two prices.

| Category | Median population | Median (USD) | Threshold (USD) | Above threshold | Examples |
|---|---:|---:|---:|---:|---|
| Accessories | 205 | 23.93 | 71.79 | 1 | line 777, `T100032` (USD 335.30) |
| Apparel | 197 | 44.05 | 132.15 | 2 | line 860, `T100020` (USD 258.40); line 917, `T100543` (USD 310.30) |
| Equipment | 193 | 65.71 | 197.13 | 2 | line 123, `T100296` (USD 743.00); line 545, `T100646` (USD 597.70) |
| Footwear | 180 | 86.78 | 260.34 | 1 | line 518, `T100784` (USD 760.60) |
| Outerwear | 200 | 138.12 | 414.36 | 0 | — |

6 rows in the median population exceed their category threshold. These are profile flags only.

## UNVALIDATED RAW TOTAL

**USD 492,574.30** across 1,040 parseable recorded revenue amounts, including duplicate rows and negative amounts. 0 rows were omitted for missing or unparseable revenue.

This diagnostic includes unreconciled recorded values. All profiling was performed in memory in source order. The source CSV was preserved and the only output was this profile.
