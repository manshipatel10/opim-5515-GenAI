---
name: clean
description: Clean the selected Lab 4 half-year sales export using its approved profile and produce an auditable row disposition.
---

# Clean

## Purpose

Prepare validated transaction rows and an audit trail of corrections and exclusions.

## Inputs and outputs

Use the selected raw CSV, approved `<period>_profile.md`, and
`DATA-CONTRACT.md`. Save `<period>_cleaned.csv`, `<period>_quarantine.csv`, and
`<period>_cleaning_log.md` in `Lab4_Student`.

## Execution

1. Verify the raw CSV filename and SHA-256 against the approved profile.
2. Execute the contract's cleaning sequence in source order using decimal
   arithmetic. Audit changes and retain original physical source lines.
3. Write ready rows and quarantine records in relative source order. Record
   duplicate removals, exclusion reasons, revenue corrections, category medians,
   transformation counts, coverage, and signed retained returns in the log.
   Name the stage, inputs, outputs, and verified source hash.

## Validation and stop rule

Verify that dispositions are mutually exclusive and exhaust the raw rows.
Reconcile raw defect overlaps with the disposition counts. Read back the
outputs, check counts and order, and confirm the source hash is unchanged. If
any input is missing, unapproved, or inconsistent, or if verification fails,
stop and identify the affected artifact before handing off.

## Human review

Show transformations, row accounting, coverage, corrections, retained returns,
medians, and exclusions. Wait for approval before calculating metrics.
