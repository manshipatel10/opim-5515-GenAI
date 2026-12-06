---
name: profile
description: Profile the selected Lab 4 half-year raw sales CSV and produce an audit baseline for human review.
---

# Profile

## Purpose

Describe source structure and quality before cleaning.

## Inputs and output

Use the raw CSV for the selected period and read `DATA-CONTRACT.md` from
`Lab4_Student`. Save `<period>_profile.md` there.

## Execution

1. Confirm the selected period and resolve its source from `AGENTS.md`.
2. Execute code on an in-memory copy. Record the exact source filename, SHA-256,
   row count, and column profiles with distinct counts.
3. Apply the contract's profiling checks. Record defects and physical source
   line examples, date formats, the population used for medians, and the warned
   **UNVALIDATED RAW TOTAL**. Identify amounts omitted from that diagnostic.
4. Write the profile with the stage name and actual input and output names.

## Validation and stop rule

Check the schema and record boundaries against the contract. Verify that
populated and missing counts reconcile for each column and that the raw total
accounts for parseable and omitted amounts. Confirm the source hash is unchanged.
If a required input is missing or inconsistent with the contract, stop and
identify the issue and the artifact needed. Record expected row-level defects
as findings.

## Human review

Show the complete profile. Ask the reviewer to check source identity, defect
counts and examples, median population, and the raw total warning. Wait for
approval before cleaning.
