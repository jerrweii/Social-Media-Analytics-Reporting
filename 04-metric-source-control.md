# Skill 04: Metric Source Control

## Purpose

Keep metric definitions and data sources consistent so reports remain trustworthy over time.

## Use When

- Different tools show different numbers.
- Reporting across multiple platforms.
- Handing off analytics work to another person.
- Building client-facing reports.

## Inputs

- Platform dashboards.
- Analytics tools.
- KPI formulas.
- Reporting workbook or dashboard.

## Repeatable Steps

1. Create a metric source key.
2. Record the tool used for each KPI.
3. Record the exact formula or platform definition.
4. Note known differences between tools.
5. Use one source of truth per KPI in recurring reporting.
6. Update the source key when platforms or tools change.

## Source Key Template

| Metric | Source of Truth | Formula / Definition | Notes |
| --- | --- | --- | --- |
| Engagement Rate | Sprout Social | Engagements / impressions | Do not mix with reach-based calculations |
| Traffic to Site | Google Analytics | Sessions from social | Use the same channel grouping each month |
| Audience Growth | Native platform | Current followers - prior followers | Track month-over-month change |

## Output

A metric source key that can be attached to every report.

## Quality Check

- Never mix formulas without telling the reader.
- If two tools disagree, choose one source of truth.
- Include definitions for client-facing or leadership-facing reports.
