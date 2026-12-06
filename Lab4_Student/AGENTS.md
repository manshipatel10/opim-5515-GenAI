# Lab 4 sales analysis

Produce a traceable half-year sales report for a general manager. Work inside
`Lab4_Student` and preserve the original CSVs and approved artifacts. Read
`DATA-CONTRACT.md` for business rules and artifact requirements.

Select one period explicitly. H1 uses `Q1Q2_sales_raw.csv` and H2 uses
`Q3Q4_sales_raw.csv`. In the skills, replace `<period>` with that period.

| Order | Skill | Human review |
|---|---|---|
| 1 | [.agents/skills/profile/SKILL.md](.agents/skills/profile/SKILL.md) | Source identity, column and defect counts, median population, and raw total warning |
| 2 | [.agents/skills/clean/SKILL.md](.agents/skills/clean/SKILL.md) | Disjoint dispositions, exclusion and correction audit, medians, and retained returns |
| 3 | [.agents/skills/metrics/SKILL.md](.agents/skills/metrics/SKILL.md) | Reconciliation, grouped totals, diagnostic, manual transaction check, and chart |
| 4 | [.agents/skills/report/SKILL.md](.agents/skills/report/SKILL.md) | Accuracy, citations, chart, limitations, and recommended actions |

Show the stage results and wait for explicit human approval before moving on.
Approval applies to the selected period and the artifacts reviewed.
Do not skip stages automatically or regenerate missing artifacts without
explicit human approval.
