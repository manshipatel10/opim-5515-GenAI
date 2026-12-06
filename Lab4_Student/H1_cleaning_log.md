# H1 cleaning log

- Stage — Cleaner only
- Inputs — `Q1Q2_sales_raw.csv`, `H1_profile.md`, `DATA-CONTRACT.md` (v1)
- Outputs — `H1_cleaned.csv`, `H1_quarantine.csv`, `H1_cleaning_log.md`
- Verified source filename — `Q1Q2_sales_raw.csv`
- Verified source SHA-256 — `6017cf07e9e37baa41055c47d476e12efa94b1f650b7ca37acaa17891bca12b0`

## Row accounting

| Disposition | Rows |
|---|---:|
| Raw | 1,040 |
| Later duplicate ID removed | 40 |
| Missing required input quarantined | 25 |
| Invalid required input quarantined | 0 |
| Category price outlier quarantined | 6 |
| Ready | 969 |

**Row coverage — 969 / 1,040 = 93.17%**

Of 27 raw rows missing a region, 2 were already excluded as later duplicate IDs. The remaining 25 were quarantined for missing region.
- Line 758, `T100486` (first occurrence at line 275)
- Line 932, `T100796` (first occurrence at line 382)

`H1_cleaned.csv` contains canonical fields and `source_row`. `H1_quarantine.csv` contains original fields, `source_row`, `disposition`, and `reason`. Duplicate removals are tracked in this log. Both CSV outputs preserve relative source order.

## Transformations after deduplication

| Transformation | Rows |
|---|---:|
| Date text changed to ISO | 667 |
| Region text normalized | 120 |
| Product category text normalized | 0 |
| Integer serialization changed | 0 |
| Exact decimal serialization changed | 0 |
| Revenue recomputed, including unchanged amounts | 1,000 |
| Revenue formatting only | 253 |
| Revenue amount corrected | 30 |
| Transaction ID or store ID text changed | 0 |

Revenue was recomputed as units × unit price, rounded to cents with ROUND_HALF_UP. 30 corrections were on ready rows and 0 on quarantined rows. The signed correction (recomputed minus recorded) was USD -219.90 across comparable deduplicated rows and USD -219.90 across comparable ready rows.

**Retained returns — 18 rows with signed recomputed revenue of USD -9,345.57.**

## Category unit-price medians

Medians use the 975 deduplicated rows with valid required inputs before price exclusions, including returns. The rule uses prices strictly above three times the exact median.

| Category | Population | Median (USD) | Threshold (USD) | Quarantined |
|---|---:|---:|---:|---:|
| Accessories | 205 | 23.93 | 71.79 | 1 |
| Apparel | 197 | 44.05 | 132.15 | 2 |
| Equipment | 193 | 65.71 | 197.13 | 2 |
| Footwear | 180 | 86.78 | 260.34 | 1 |
| Outerwear | 200 | 138.12 | 414.36 | 0 |

## Revenue correction audit

| Source line | Transaction ID | Recorded (USD) | Recomputed (USD) | Final disposition |
|---:|---|---:|---:|---|
| 2 | `T100676` | 1,440.02 | 1,600.02 | ready |
| 18 | `T100018` | 1,755.86 | 1,950.96 | ready |
| 19 | `T100691` | 213.48 | 237.20 | ready |
| 56 | `T100126` | 661.52 | 778.26 | ready |
| 150 | `T100371` | 301.88 | 274.44 | ready |
| 182 | `T100619` | 199.51 | 234.72 | ready |
| 204 | `T100623` | 99.56 | 110.62 | ready |
| 211 | `T100359` | 121.72 | 105.84 | ready |
| 238 | `T100324` | 96.57 | 83.97 | ready |
| 257 | `T100675` | 634.14 | 551.43 | ready |
| 316 | `T100569` | 392.60 | 341.39 | ready |
| 364 | `T100275` | 82.70 | 71.91 | ready |
| 398 | `T100112` | 37.63 | 34.21 | ready |
| 417 | `T100734` | 410.96 | 357.36 | ready |
| 445 | `T100500` | 34.18 | 37.98 | ready |
| 505 | `T100626` | 42.37 | 38.52 | ready |
| 507 | `T100374` | 609.62 | 530.10 | ready |
| 575 | `T100435` | 204.45 | 177.78 | ready |
| 595 | `T100650` | 314.42 | 349.36 | ready |
| 608 | `T100144` | 229.22 | 199.32 | ready |
| 625 | `T100170` | 211.95 | 235.50 | ready |
| 696 | `T100196` | 290.09 | 322.32 | ready |
| 714 | `T100505` | 1,064.99 | 926.08 | ready |
| 772 | `T100762` | 149.95 | 136.32 | ready |
| 794 | `T100941` | 126.96 | 110.40 | ready |
| 809 | `T100597` | 474.94 | 431.76 | ready |
| 816 | `T100271` | 1,598.04 | 1,389.60 | ready |
| 908 | `T100222` | 184.97 | 205.52 | ready |
| 994 | `T100207` | 415.47 | 377.70 | ready |
| 1030 | `T100778` | 227.92 | 207.20 | ready |

## Removed duplicates

| Source line | Transaction ID | Reason |
|---:|---|---|
| 38 | `T100943` | Later duplicate ID. First occurrence at line 36. |
| 234 | `T100518` | Later duplicate ID. First occurrence at line 43. |
| 310 | `T100971` | Later duplicate ID. First occurrence at line 300. |
| 318 | `T100843` | Later duplicate ID. First occurrence at line 143. |
| 331 | `T100743` | Later duplicate ID. First occurrence at line 329. |
| 379 | `T100886` | Later duplicate ID. First occurrence at line 213. |
| 444 | `T100460` | Later duplicate ID. First occurrence at line 158. |
| 463 | `T100721` | Later duplicate ID. First occurrence at line 294. |
| 467 | `T100706` | Later duplicate ID. First occurrence at line 362. |
| 521 | `T100677` | Later duplicate ID. First occurrence at line 429. |
| 547 | `T100594` | Later duplicate ID. First occurrence at line 292. |
| 609 | `T100252` | Later duplicate ID. First occurrence at line 224. |
| 615 | `T100744` | Later duplicate ID. First occurrence at line 554. |
| 638 | `T100317` | Later duplicate ID. First occurrence at line 386. |
| 640 | `T100353` | Later duplicate ID. First occurrence at line 484. |
| 643 | `T100872` | Later duplicate ID. First occurrence at line 619. |
| 648 | `T100592` | Later duplicate ID. First occurrence at line 135. |
| 658 | `T100235` | Later duplicate ID. First occurrence at line 590. |
| 665 | `T100066` | Later duplicate ID. First occurrence at line 602. |
| 728 | `T100437` | Later duplicate ID. First occurrence at line 495. |
| 758 | `T100486` | Later duplicate ID. First occurrence at line 275. |
| 796 | `T100386` | Later duplicate ID. First occurrence at line 487. |
| 858 | `T100814` | Later duplicate ID. First occurrence at line 679. |
| 859 | `T100663` | Later duplicate ID. First occurrence at line 746. |
| 861 | `T100086` | Later duplicate ID. First occurrence at line 306. |
| 866 | `T100670` | Later duplicate ID. First occurrence at line 498. |
| 893 | `T100683` | Later duplicate ID. First occurrence at line 513. |
| 897 | `T100569` | Later duplicate ID. First occurrence at line 316. |
| 914 | `T100627` | Later duplicate ID. First occurrence at line 673. |
| 919 | `T100439` | Later duplicate ID. First occurrence at line 44. |
| 932 | `T100796` | Later duplicate ID. First occurrence at line 382. |
| 952 | `T100504` | Later duplicate ID. First occurrence at line 388. |
| 970 | `T100639` | Later duplicate ID. First occurrence at line 420. |
| 980 | `T100513` | Later duplicate ID. First occurrence at line 677. |
| 993 | `T100210` | Later duplicate ID. First occurrence at line 588. |
| 1012 | `T100381` | Later duplicate ID. First occurrence at line 671. |
| 1022 | `T100591` | Later duplicate ID. First occurrence at line 641. |
| 1027 | `T100427` | Later duplicate ID. First occurrence at line 550. |
| 1035 | `T100325` | Later duplicate ID. First occurrence at line 489. |
| 1037 | `T100030` | Later duplicate ID. First occurrence at line 605. |

## Quarantined transactions

| Source line | Transaction ID | Disposition | Reason |
|---:|---|---|---|
| 26 | `T100168` | missing_input | Missing region |
| 57 | `T100782` | missing_input | Missing region |
| 91 | `T100736` | missing_input | Missing region |
| 123 | `T100296` | price_outlier | Equipment unit price USD 743.00 exceeds USD 197.13 |
| 268 | `T100786` | missing_input | Missing region |
| 275 | `T100486` | missing_input | Missing region |
| 298 | `T100214` | missing_input | Missing region |
| 338 | `T100049` | missing_input | Missing region |
| 367 | `T100831` | missing_input | Missing region |
| 382 | `T100796` | missing_input | Missing region |
| 414 | `T100131` | missing_input | Missing region |
| 437 | `T100358` | missing_input | Missing region |
| 518 | `T100784` | price_outlier | Footwear unit price USD 760.60 exceeds USD 260.34 |
| 545 | `T100646` | price_outlier | Equipment unit price USD 597.70 exceeds USD 197.13 |
| 584 | `T100919` | missing_input | Missing region |
| 622 | `T100910` | missing_input | Missing region |
| 715 | `T100127` | missing_input | Missing region |
| 769 | `T100075` | missing_input | Missing region |
| 777 | `T100032` | price_outlier | Accessories unit price USD 335.30 exceeds USD 71.79 |
| 860 | `T100020` | price_outlier | Apparel unit price USD 258.40 exceeds USD 132.15 |
| 917 | `T100543` | price_outlier | Apparel unit price USD 310.30 exceeds USD 132.15 |
| 922 | `T100116` | missing_input | Missing region |
| 926 | `T100729` | missing_input | Missing region |
| 940 | `T100489` | missing_input | Missing region |
| 960 | `T100887` | missing_input | Missing region |
| 964 | `T100890` | missing_input | Missing region |
| 972 | `T100698` | missing_input | Missing region |
| 985 | `T100053` | missing_input | Missing region |
| 1017 | `T100416` | missing_input | Missing region |
| 1018 | `T100915` | missing_input | Missing region |
| 1025 | `T100403` | missing_input | Missing region |
