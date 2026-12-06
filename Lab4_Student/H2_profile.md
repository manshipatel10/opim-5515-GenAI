# H2 sales data profile

- Stage — Profiler only
- Input — `Q3Q4_sales_raw.csv` with rules from `DATA-CONTRACT.md`
- Output — `H2_profile.md`
- Source SHA-256 — `904a2869c4e84e124b28ef4b423db86c0a61dd58d5077a14a4ddfbb9f1ef3a17`
- Source size — 923 data rows and 8 columns. The header is physical line 1.
- Source identity — Local filename, row count, and SHA-256 match the instructor-provided `MCP_REFERENCE_TRACE.md`. The complete local CSV supplied all profile calculations.

## Column profile

| Column | Populated | Missing | Distinct nonblank raw values | Observed values or range |
|---|---:|---:|---:|---|
| `transaction_id` | 923 | 0 | 900 | Nonblank IDs compared verbatim |
| `date` | 923 | 0 | 417 | 172 parsed calendar days, 2025-07-01 through 2025-12-31 |
| `region` | 855 | 68 | 16 | East (234), North (227), South (187), West (207) (mapped labels) |
| `store_id` | 923 | 0 | 12 | Identifier field |
| `product_category` | 923 | 0 | 5 | Accessories (173), Apparel (182), Equipment (174), Footwear (198), Outerwear (196) (mapped labels) |
| `units` | 923 | 0 | 20 | -12 to 12, 22 negative, 0 zero |
| `unit_price` | 923 | 0 | 864 | USD 8.02 to 1,998.20 |
| `revenue` | 923 | 0 | 895 | USD -1,896.40 to 19,982.00 recorded |

## Date formats

| Accepted format | Parsed rows |
|---|---:|
| YYYY-MM-DD | 308 |
| MM/DD/YYYY | 308 |
| DD-Mon-YYYY | 307 |

## Raw defect counts and examples

Counts may overlap. Line numbers refer to physical source lines.

| Check | Raw rows | Examples |
|---|---:|---|
| Later duplicate ID | 23 | line 163, `T200535` (first at line 60) · line 313, `T200732` (first at line 112) · line 319, `T200559` (first at line 47) |
| Missing required input | 68 | line 4, `T200670` (region) · line 45, `T200636` (region) · line 46, `T200771` (region) |
| Invalid date | 0 | — |
| Unknown region | 0 | — |
| Unknown product category | 0 | — |
| Unparseable or noninteger units | 0 | — |
| Unparseable or nonfinite unit price | 0 | — |
| Nonpositive unit price | 0 | — |
| Region label variant | 96 | line 2, `T200019` (`NORTH` → North) · line 9, `T200467` (`EAST` → East) · line 19, `T200158` (`E` → East) |
| Product category label variant | 0 | — |
| Missing raw revenue | 0 | — |
| Unparseable or nonfinite raw revenue | 0 | — |
| Raw revenue discrepancy | 19 | line 57, `T200706` (USD 243.16 vs. 279.50) · line 92, `T200218` (USD 47.53 vs. 54.63) · line 105, `T200497` (USD 274.61 vs. 245.19) |

- 23 IDs repeated. 6 rows exactly repeated an earlier raw row.
- Compared revenue for 923 rows using units × unit price rounded to cents with ROUND_HALF_UP. 0 rows could not be compared.
- Negative units indicate returns. The raw file contains 22 such rows. Examples include line 12, `T200443` · line 99, `T200885` · line 122, `T200090`.

## Category unit-price medians

The median population contains 836 rows. It uses the first occurrence of each verbatim nonblank ID and excludes rows with missing or invalid required inputs. It includes returns and all eligible prices before price screening. Raw revenue does not affect median eligibility. Flags use a price strictly greater than three times the exact category median.

| Category | Population | Median (USD) | Threshold (USD) | Above threshold | Examples |
|---|---:|---:|---:|---:|---|
| Accessories | 161 | 20.63 | 61.89 | 1 | line 262, `T200828` (USD 199.40) |
| Apparel | 165 | 41.84 | 125.52 | 1 | line 746, `T200302` (USD 609.70) |
| Equipment | 156 | 58.00 | 173.98 | 4 | line 519, `T200175` (USD 271.90) · line 547, `T200849` (USD 275.00) · line 700, `T200566` (USD 563.40) |
| Footwear | 179 | 92.91 | 278.73 | 2 | line 425, `T200683` (USD 1,203.70) · line 684, `T200797` (USD 1,301.60) |
| Outerwear | 175 | 149.15 | 447.45 | 3 | line 344, `T200026` (USD 1,581.90) · line 781, `T200644` (USD 752.60) · line 907, `T200370` (USD 1,998.20) |

11 eligible rows exceeded their category threshold. The profiler flagged these rows in memory.

## UNVALIDATED RAW TOTAL

**USD 509,895.91** across 923 parseable recorded amounts, including duplicate rows and negative amounts. 0 rows were omitted for missing or unparseable revenue.

This raw diagnostic includes unreconciled values. The source hash was verified unchanged after profiling.
