+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-07T13:27:20.181185+00:00"
last_research_at = "2026-12-07T13:27:20.181185+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-07T13:27:20.181185+00:00
Generated at: 2026-12-07T13:27:20.181185+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 1080
- Unique matched jobs: 695
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 1458
- Unique matched jobs: 695
- High-confidence unique jobs: 303
- Weighted matched jobs: 447.95
- Weighted high-confidence jobs: 303.00
- Weighted match rate: 30.72%
- Weighted high-confidence rate: 20.78%

## Charts

All charts below use quality-score-weighted totals rather than raw row counts.

### Top Locations

![Top locations chart](/charts/top_locations.png)

### Top Employers (High Confidence)

![Top employers chart](/charts/top_employers.png)

### Match Quality Distribution

![Match quality chart](/charts/match_quality.png)

### Top Job Title Families

![Top title families chart](/charts/top_titles.png)

### Visa Routes

![Visa routes chart](/charts/routes.png)

### Title Seniority

![Title seniority chart](/charts/seniority.png)

## Top Locations

| Location | Weighted score | Raw jobs |
|---|---|---|
| London | 257.70 | 416 |
| London, UK | 23.45 | 32 |
| Bristol | 22.90 | 25 |
| London, England, United Kingdom | 17.40 | 31 |
| Belfast, Northern Ireland | 7.10 | 10 |
| Manchester | 6.50 | 12 |
| London, England | 6.20 | 7 |
| UK - London | 6.00 | 7 |
| London Office | 5.90 | 8 |
| London, United Kingdom | 5.20 | 13 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Hargreaves Lansdown | 18.00 | 18 |
| anthropic | 18.00 | 18 |
| Perk | 11.00 | 11 |
| Uber eats | 11.00 | 11 |
| Openai | 10.00 | 10 |
| eFinancialCareers | 10.00 | 10 |
| Graphcore | 9.00 | 9 |
| Quantexa | 8.00 | 8 |
| Neko Health | 7.00 | 7 |
| databricks | 7.00 | 7 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Operations / Project Management | 109.25 | 163 |
| Other | 86.15 | 118 |
| Data / AI | 66.80 | 99 |
| Software Engineering | 45.70 | 80 |
| Sales | 26.70 | 41 |
| Cybersecurity / InfoSec | 22.15 | 39 |
| Administration / Office | 18.65 | 32 |
| Finance / Accounting | 13.00 | 19 |
| Marketing | 8.75 | 16 |
| Legal | 7.60 | 12 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 284.45 | 481 |
| Global Business Mobility: Senior or Specialist Worker | 153.50 | 201 |
| Scale-up | 6.00 | 6 |
| Global Business Mobility: Graduate Trainee | 4.00 | 7 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 194.30 | 285 |
| Leadership | 173.45 | 266 |
| Senior | 73.60 | 128 |
| Entry | 6.60 | 16 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 303.00 | 303 |
| 0.50 recruiter_or_ambiguous | 79.50 | 159 |
| 0.20 substring_only | 40.80 | 204 |
| 0.85 fuzzy_strong | 24.65 | 29 |
| 0.92 alias_table | 0.00 | 0 |
