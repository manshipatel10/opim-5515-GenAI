# H2 cleaning log

- Stage — Cleaner only
- Inputs — `Q3Q4_sales_raw.csv`, approved `H2_profile.md`, and `DATA-CONTRACT.md`
- Outputs — `H2_cleaned.csv`, `H2_quarantine.csv`, `H2_cleaning_log.md`
- Verified source filename — `Q3Q4_sales_raw.csv`
- Verified source SHA-256 — `904a2869c4e84e124b28ef4b423db86c0a61dd58d5077a14a4ddfbb9f1ef3a17`

## Row accounting

| Disposition | Rows |
|---|---:|
| Raw | 923 |
| Later duplicate ID removed | 23 |
| Missing required input quarantined | 64 |
| Invalid required input quarantined | 0 |
| Category price outlier quarantined | 11 |
| Ready | 825 |

**Row coverage — 825 / 923 = 89.38%**

Of 68 raw rows missing region, 4 were later duplicates and 64 remained after deduplication.
- Source line 569, `T200190` (first occurrence at line 228)
- Source line 677, `T200515` (first occurrence at line 407)
- Source line 736, `T200362` (first occurrence at line 156)
- Source line 765, `T200126` (first occurrence at line 579)

## Transformations after deduplication

| Transformation | Rows |
|---|---:|
| Dates converted to ISO | 598 |
| Regions normalized | 95 |
| Categories normalized | 0 |
| Units text changed | 0 |
| Price text changed | 0 |
| Revenue recomputed | 900 |
| Revenue formatting only | 213 |
| Transaction or store ID text changed | 0 |
| Revenue amount changed | 19 |

Amount corrections affected 19 ready rows and 0 quarantined rows. Signed change on comparable deduplicated rows was USD -309.62, including USD -309.62 on ready rows. Revenue uses units × price rounded to cents with ROUND_HALF_UP.

**Retained returns — 22 rows with signed recomputed revenue of USD -8,685.75.**

## Category unit-price medians

The 836 valid deduplicated rows form the median population before price exclusions. The rule uses prices strictly above three times the exact median.

| Category | Population | Median (USD) | Threshold (USD) | Quarantined |
|---|---:|---:|---:|---:|
| Accessories | 161 | 20.63 | 61.89 | 1 |
| Apparel | 165 | 41.84 | 125.52 | 1 |
| Equipment | 156 | 58.00 | 173.98 | 4 |
| Footwear | 179 | 92.91 | 278.73 | 2 |
| Outerwear | 175 | 149.15 | 447.45 | 3 |

## Validation

- Verified filename, SHA-256, schema, source lines, and raw count against the approved profile and contract.
- Verified mutually exclusive dispositions across every physical source row, reconciled missing-region overlap, and checked first-occurrence IDs, price limits, and revenue arithmetic on ready rows.
- Read both output CSVs back and verified every field, row count, and source order. Quarantine preserves original fields. Duplicate removals are recorded below.
- Verified the original CSV hash after writing the outputs.

## Revenue correction audit

| Source line | Transaction ID | Recorded (USD) | Recomputed (USD) | Final disposition |
|---:|---|---:|---:|---|
| 57 | `T200706` | 243.16 | 279.50 | ready |
| 92 | `T200218` | 47.53 | 54.63 | ready |
| 105 | `T200497` | 274.61 | 245.19 | ready |
| 304 | `T200404` | 20.28 | 18.11 | ready |
| 361 | `T200543` | 963.54 | 860.30 | ready |
| 381 | `T200093` | 167.61 | 186.23 | ready |
| 388 | `T200887` | 145.04 | 166.71 | ready |
| 401 | `T200727` | 183.60 | 204.00 | ready |
| 443 | `T200729` | 558.22 | 498.41 | ready |
| 567 | `T200074` | 277.87 | 248.10 | ready |
| 607 | `T200759` | 108.99 | 125.28 | ready |
| 621 | `T200082` | 1,284.66 | 1,147.02 | ready |
| 622 | `T200268` | 88.99 | 98.88 | ready |
| 626 | `T200724` | 47.60 | 52.89 | ready |
| 644 | `T200260` | 179.31 | 160.10 | ready |
| 685 | `T200385` | 181.17 | 161.76 | ready |
| 832 | `T200100` | 341.71 | 305.10 | ready |
| 844 | `T200348` | 117.26 | 104.70 | ready |
| 888 | `T200653` | 30.92 | 35.54 | ready |

## Removed duplicates

| Source line | Transaction ID | Reason |
|---:|---|---|
| 163 | `T200535` | Later duplicate ID. First occurrence at line 60. |
| 313 | `T200732` | Later duplicate ID. First occurrence at line 112. |
| 319 | `T200559` | Later duplicate ID. First occurrence at line 47. |
| 328 | `T200307` | Later duplicate ID. First occurrence at line 77. |
| 380 | `T200294` | Later duplicate ID. First occurrence at line 16. |
| 434 | `T200629` | Later duplicate ID. First occurrence at line 106. |
| 435 | `T200782` | Later duplicate ID. First occurrence at line 240. |
| 490 | `T200498` | Later duplicate ID. First occurrence at line 386. |
| 492 | `T200581` | Later duplicate ID. First occurrence at line 279. |
| 569 | `T200190` | Later duplicate ID. First occurrence at line 228. |
| 631 | `T200655` | Later duplicate ID. First occurrence at line 195. |
| 677 | `T200515` | Later duplicate ID. First occurrence at line 407. |
| 703 | `T200503` | Later duplicate ID. First occurrence at line 396. |
| 715 | `T200787` | Later duplicate ID. First occurrence at line 248. |
| 736 | `T200362` | Later duplicate ID. First occurrence at line 156. |
| 765 | `T200126` | Later duplicate ID. First occurrence at line 579. |
| 788 | `T200553` | Later duplicate ID. First occurrence at line 663. |
| 812 | `T200572` | Later duplicate ID. First occurrence at line 229. |
| 838 | `T200278` | Later duplicate ID. First occurrence at line 782. |
| 847 | `T200882` | Later duplicate ID. First occurrence at line 625. |
| 849 | `T200168` | Later duplicate ID. First occurrence at line 646. |
| 880 | `T200725` | Later duplicate ID. First occurrence at line 723. |
| 922 | `T200883` | Later duplicate ID. First occurrence at line 792. |

## Quarantined transactions

| Source line | Transaction ID | Disposition | Reason |
|---:|---|---|---|
| 4 | `T200670` | missing_input | Missing region |
| 45 | `T200636` | missing_input | Missing region |
| 46 | `T200771` | missing_input | Missing region |
| 62 | `T200217` | missing_input | Missing region |
| 64 | `T200138` | missing_input | Missing region |
| 69 | `T200548` | missing_input | Missing region |
| 75 | `T200639` | missing_input | Missing region |
| 78 | `T200115` | missing_input | Missing region |
| 98 | `T200472` | missing_input | Missing region |
| 156 | `T200362` | missing_input | Missing region |
| 183 | `T200017` | missing_input | Missing region |
| 196 | `T200594` | missing_input | Missing region |
| 206 | `T200185` | missing_input | Missing region |
| 228 | `T200190` | missing_input | Missing region |
| 230 | `T200073` | missing_input | Missing region |
| 262 | `T200828` | price_outlier | Accessories price USD 199.40 exceeds USD 61.89 |
| 293 | `T200065` | missing_input | Missing region |
| 302 | `T200237` | missing_input | Missing region |
| 306 | `T200459` | missing_input | Missing region |
| 316 | `T200010` | missing_input | Missing region |
| 324 | `T200122` | missing_input | Missing region |
| 333 | `T200375` | missing_input | Missing region |
| 344 | `T200026` | price_outlier | Outerwear price USD 1,581.90 exceeds USD 447.45 |
| 355 | `T200054` | missing_input | Missing region |
| 393 | `T200146` | missing_input | Missing region |
| 407 | `T200515` | missing_input | Missing region |
| 413 | `T200086` | missing_input | Missing region |
| 425 | `T200683` | price_outlier | Footwear price USD 1,203.70 exceeds USD 278.73 |
| 430 | `T200350` | missing_input | Missing region |
| 484 | `T200106` | missing_input | Missing region |
| 496 | `T200416` | missing_input | Missing region |
| 506 | `T200894` | missing_input | Missing region |
| 517 | `T200721` | missing_input | Missing region |
| 519 | `T200175` | price_outlier | Equipment price USD 271.90 exceeds USD 173.98 |
| 523 | `T200299` | missing_input | Missing region |
| 526 | `T200809` | missing_input | Missing region |
| 534 | `T200194` | missing_input | Missing region |
| 535 | `T200053` | missing_input | Missing region |
| 541 | `T200257` | missing_input | Missing region |
| 547 | `T200849` | price_outlier | Equipment price USD 275.00 exceeds USD 173.98 |
| 558 | `T200850` | missing_input | Missing region |
| 572 | `T200453` | missing_input | Missing region |
| 579 | `T200126` | missing_input | Missing region |
| 581 | `T200751` | missing_input | Missing region |
| 591 | `T200371` | missing_input | Missing region |
| 603 | `T200002` | missing_input | Missing region |
| 629 | `T200679` | missing_input | Missing region |
| 632 | `T200256` | missing_input | Missing region |
| 634 | `T200193` | missing_input | Missing region |
| 645 | `T200242` | missing_input | Missing region |
| 668 | `T200642` | missing_input | Missing region |
| 672 | `T200646` | missing_input | Missing region |
| 684 | `T200797` | price_outlier | Footwear price USD 1,301.60 exceeds USD 278.73 |
| 700 | `T200566` | price_outlier | Equipment price USD 563.40 exceeds USD 173.98 |
| 705 | `T200425` | missing_input | Missing region |
| 738 | `T200704` | missing_input | Missing region |
| 746 | `T200302` | price_outlier | Apparel price USD 609.70 exceeds USD 125.52 |
| 749 | `T200743` | missing_input | Missing region |
| 752 | `T200788` | missing_input | Missing region |
| 770 | `T200342` | missing_input | Missing region |
| 781 | `T200644` | price_outlier | Outerwear price USD 752.60 exceeds USD 447.45 |
| 784 | `T200161` | missing_input | Missing region |
| 791 | `T200129` | missing_input | Missing region |
| 820 | `T200315` | missing_input | Missing region |
| 842 | `T200582` | price_outlier | Equipment price USD 855.00 exceeds USD 173.98 |
| 858 | `T200272` | missing_input | Missing region |
| 875 | `T200726` | missing_input | Missing region |
| 876 | `T200700` | missing_input | Missing region |
| 879 | `T200494` | missing_input | Missing region |
| 885 | `T200160` | missing_input | Missing region |
| 892 | `T200666` | missing_input | Missing region |
| 907 | `T200370` | price_outlier | Outerwear price USD 1,998.20 exceeds USD 447.45 |
| 913 | `T200003` | missing_input | Missing region |
| 914 | `T200120` | missing_input | Missing region |
| 917 | `T200531` | missing_input | Missing region |

## Retained return audit

| Source line | Transaction ID | Signed units | Revenue (USD) |
|---:|---|---:|---:|
| 12 | `T200443` | -12 | -305.04 |
| 99 | `T200885` | -10 | -1,896.40 |
| 122 | `T200090` | -12 | -397.92 |
| 137 | `T200826` | -10 | -339.20 |
| 149 | `T200645` | -1 | -132.75 |
| 155 | `T200037` | -11 | -619.52 |
| 164 | `T200857` | -11 | -815.65 |
| 165 | `T200521` | -2 | -194.68 |
| 192 | `T200131` | -9 | -572.58 |
| 193 | `T200112` | -3 | -84.15 |
| 207 | `T200867` | -11 | -1,528.56 |
| 353 | `T200805` | -9 | -72.90 |
| 419 | `T200774` | -5 | -57.05 |
| 458 | `T200304` | -1 | -217.79 |
| 555 | `T200360` | -1 | -60.92 |
| 679 | `T200815` | -9 | -252.27 |
| 716 | `T200890` | -1 | -155.12 |
| 795 | `T200607` | -2 | -121.54 |
| 828 | `T200286` | -2 | -244.18 |
| 852 | `T200846` | -3 | -251.19 |
| 868 | `T200263` | -2 | -91.36 |
| 884 | `T200405` | -3 | -274.98 |
