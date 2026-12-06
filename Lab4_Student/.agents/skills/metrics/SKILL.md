---
name: metrics
description: Calculate validated Lab 4 half-year sales metrics and render a monthly revenue chart from approved cleaning artifacts.
---

# Metrics

## Purpose

Summarize validated sales and make the totals traceable to the ready rows.

## Inputs and outputs

Use approved `<period>_cleaned.csv`, `<period>_cleaning_log.md`,
`<period>_profile.md`, and `DATA-CONTRACT.md`. Use the selected raw CSV to
verify the source filename and hash. Save `<period>_metrics.md` and
`<period>_monthly_revenue.png` in `Lab4_Student`.

## Execution

1. Before aggregating, verify source lineage, reconcile the profile and cleaning
   counts, and check ready row identifiers and source lines against the audit.
2. Execute code to compute the metrics and diagnostic defined by the contract
   with decimal arithmetic. Label denominators and describe unusual months using
   the observed values. Include one ready transaction for manual revenue checking.
3. Render the monthly PNG from the same aggregates as the metrics table. Record
   the stage, inputs, outputs, and lineage in the metrics file.

## Validation and stop rule

Verify ready-row revenue against the contract. Reconcile every grouped subtotal
to the validated net total, confirm retained returns and coverage against the
log, and read back the PNG. If any required input is missing, unapproved, or
inconsistent, or any check fails, stop and identify the affected artifact.

If the cleaned CSV, cleaning log, or profile is missing, explicitly decline to
calculate validated metrics from the raw CSV as a substitute. Name each missing
artifact and wait for human resolution. Run an earlier stage or generate a
replacement only with explicit human approval.

## Human review

Show the complete metrics, diagnostic, monthly observations, chart, and example
transaction. Wait for approval before building the report.
