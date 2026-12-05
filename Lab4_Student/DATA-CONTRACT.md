# Lab 4 data contract — version 1

Both supplied files are fictional sales exports with the same columns:
`transaction_id,date,region,store_id,product_category,units,unit_price,revenue`.
Preserve source row order and original CSVs. Use actual code for computation;
displayed code is not proof of execution. Use decimal/cents arithmetic for money.
For this fictional case, all monetary amounts are **USD**. A source row number
means its physical CSV line (header is line 1); the provided files have one
record per line. Compare nonblank transaction IDs verbatim, not after changing
their case or trimming characters; whitespace-only IDs count as missing.
Keep exact decimal values for calculations; display money to two decimal places
and percentages to two decimal places in manager-facing outputs. Rounding for
display must not change the underlying reconciliation.

## Canonical values and parsing

- Required inputs: transaction_id, date, region, store_id, product_category,
  units, unit_price. Revenue is recomputed from components, so an absent/invalid
  raw revenue is a profile finding, not by itself a quarantine reason.
- Dates: accept exactly `%Y-%m-%d`, `%m/%d/%Y` (US month/day/year), and
  `%d-%b-%Y` (English month abbreviations); output ISO `YYYY-MM-DD`.
- Region: trim, compare case-insensitively; N/NORTH → North; S/SOUTH → South;
  E/EAST → East; W/WEST → West. Unknown nonblank labels are invalid, not guessed.
- Product categories: trim/case-insensitively map to Accessories, Apparel,
  Equipment, Footwear, Outerwear. Unknown labels are invalid.
- Units: integer, including zero and negative returns. Price: finite positive
  decimal. Store ID: nonblank identifier, not a number to average.
- Calculated revenue: units × unit_price, rounded to cents, ROUND_HALF_UP.
  For profiling, count raw-revenue discrepancies when the recorded numeric
  amount differs from the recomputed cents. Count missing/unparseable inputs
  separately. Raw revenue sum includes all parseable amounts; flag any omitted
  nonnumeric amounts. Never label this sum validated revenue.

## Cleaning sequence and mutually exclusive dispositions

1. Keep first occurrence of each **nonblank** transaction_id in file order.
   Count later occurrences as duplicate removals. Blank IDs are not duplicates;
   keep them for the missing-required-field quarantine step.
2. On deduplicated rows, normalize known labels/dates and parse numeric inputs.
   Recompute revenue wherever units/price parse; log changed amounts. Do not
   overwrite a raw file. Retain original row number for all audit records.
3. Quarantine rows with a missing required input. Then quarantine remaining
   rows with an invalid date, unknown label, noninteger units, or nonpositive/
   nonfinite price. Use the first applicable disposition so these counts do not
   overlap. A row's audit record may list additional observed problems.
4. On the remaining deduplicated, valid rows, calculate the median unit_price
   **within each canonical product category**, before removing any outlier.
   Even-sized groups use the mean of the two middle prices. Quarantine rows
   with price **strictly greater than 3 × that category median**. Do not infer
   the true price or substitute the median. Record medians/thresholds.
5. Keep all remaining rows, including negative quantities (returns). Do not
   smooth low months or impute missing values. No other transformations.

Accounting: raw = duplicates + missing-input quarantine + invalid-input
quarantine + outlier quarantine + ready. Coverage = ready/raw × 100 (row coverage,
not a claim that the same proportion of all business revenue was observed).
Profile defect counts may overlap; cleaning dispositions do not.

## Artifact contract

Use H1/H2 in every output filename; the final reports are named SalesReport_H1.md
and SalesReport_H2.md. Never mix the periods. Summarize distinct-value counts
rather than listing every identifier; a profile should be readable.

1. **Profiler** consumes raw CSV; saves `H1_profile.md` with source filename,
   SHA-256, row count, column profile, defect counts/examples, date formats,
   explicit median population, and UNVALIDATED RAW TOTAL. Inspect on copies;
   do not write a cleaned dataset. Compute the raw sum only as a warned diagnostic.
2. **Cleaner** consumes exact same raw CSV + profile; verifies filename/hash.
   Saves `H1_cleaned.csv`, `H1_quarantine.csv`, `H1_cleaning_log.md`. Log source
   hash, every transformation count, disjoint dispositions, medians, row
   accounting, coverage, retained-return count/value, and each output filename.
   Include excluded row IDs/source row numbers/reasons and removed duplicates.
3. **Aggregator** consumes cleaned CSV + cleaning log + profile. Check lineage,
   row accounting and ready count; if inputs are absent/inconsistent, stop and
   ask. Saves `H1_metrics.md` and `H1_monthly_revenue.png`: net revenue,
   total units, returns count/signed value, revenue by region/month/category,
   ready rows, raw rows, coverage. Label denominators. Overstatement diagnostic
   = (unvalidated raw total − net revenue)/net revenue × 100; if denominator is
   zero, state undefined. A negative value means understatement. The difference
   includes recomputation and exclusions, not only duplicate effects. Flag
   unusual periods without inferring cause or changing values.
4. **Report builder** consumes profile + cleaning log + metrics + chart. Saves
   `SalesReport_H1.md` with headline/coverage, regional/monthly findings, quality
   and exclusions, and limitations/actions. Give numeric items source references
   and label interpretations as judgments; no outside facts or new calculations.

For H2 substitute H2 in filenames. Each stage identifies itself and names its
actual inputs and outputs. If a required input is missing, list it and stop that
stage; ask for the artifact, not permission to invent it. Written stop rules do
not enforce host permissions.
