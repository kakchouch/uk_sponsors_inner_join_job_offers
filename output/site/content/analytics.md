+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-10T18:13:08.949268+00:00"
last_research_at = "2026-12-10T18:13:08.949268+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-10T18:13:08.949268+00:00
Generated at: 2026-12-10T18:13:08.949268+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 691
- Unique matched jobs: 446
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 789
- Unique matched jobs: 446
- High-confidence unique jobs: 204
- Weighted matched jobs: 287.45
- Weighted high-confidence jobs: 204.00
- Weighted match rate: 36.43%
- Weighted high-confidence rate: 25.86%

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
| London | 156.80 | 238 |
| London, UK | 13.30 | 16 |
| Bristol | 9.50 | 14 |
| London, England, United Kingdom | 6.40 | 11 |
| Leeds | 5.80 | 9 |
| Rusholme, Manchester | 5.00 | 5 |
| Manchester | 4.60 | 9 |
| London, United Kingdom | 3.20 | 7 |
| East London | 3.20 | 4 |
| West London | 3.10 | 6 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Uber eats | 13.00 | 13 |
| Graphcore | 9.00 | 9 |
| eFinancialCareers | 9.00 | 9 |
| Nebius | 8.00 | 8 |
| Spotify | 8.00 | 8 |
| Adecco | 6.00 | 6 |
| Ambition Europe Limited | 5.00 | 5 |
| Condukt | 5.00 | 5 |
| Flock | 5.00 | 5 |
| Perk | 5.00 | 5 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Other | 66.80 | 93 |
| Operations / Project Management | 54.80 | 86 |
| Data / AI | 36.80 | 60 |
| Sales | 22.30 | 34 |
| Software Engineering | 21.90 | 31 |
| Administration / Office | 15.65 | 20 |
| Cybersecurity / InfoSec | 10.10 | 20 |
| DevOps / Cloud | 6.40 | 9 |
| Nursing / Care | 6.00 | 14 |
| Consulting | 5.45 | 9 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 189.25 | 328 |
| Global Business Mobility: Senior or Specialist Worker | 91.00 | 105 |
| Creative Worker | 4.00 | 8 |
| Global Business Mobility: Graduate Trainee | 3.00 | 4 |
| Charity Worker | 0.20 | 1 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 133.95 | 205 |
| Leadership | 96.40 | 153 |
| Senior | 50.70 | 71 |
| Entry | 6.40 | 17 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 204.00 | 204 |
| 0.50 recruiter_or_ambiguous | 53.00 | 106 |
| 0.20 substring_only | 26.20 | 131 |
| 0.85 fuzzy_strong | 4.25 | 5 |
| 0.92 alias_table | 0.00 | 0 |
