+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-17T09:52:14.254889+00:00"
last_research_at = "2026-12-17T09:52:14.254889+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-17T09:52:14.254889+00:00
Generated at: 2026-12-17T09:52:14.254889+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 704
- Unique matched jobs: 462
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 837
- Unique matched jobs: 462
- High-confidence unique jobs: 237
- Weighted matched jobs: 318.57
- Weighted high-confidence jobs: 236.92
- Weighted match rate: 38.06%
- Weighted high-confidence rate: 28.31%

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
| London | 173.15 | 254 |
| London, United Kingdom | 24.20 | 25 |
| London, UK | 18.57 | 26 |
| Bristol | 12.40 | 16 |
| UK - London | 7.00 | 8 |
| Manchester | 5.70 | 8 |
| Liverpool | 4.70 | 7 |
| London, England, United Kingdom | 4.50 | 7 |
| East London | 4.20 | 5 |
| Belfast, Northern Ireland | 4.00 | 4 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Palantir | 24.00 | 24 |
| eFinancialCareers | 14.00 | 14 |
| Uber eats | 10.00 | 10 |
| anthropic | 9.00 | 9 |
| Kernel | 8.00 | 8 |
| Tradewind Recruitment | 7.00 | 7 |
| Airwallex | 6.00 | 6 |
| Adecco | 5.00 | 5 |
| Openai | 5.00 | 5 |
| databricks | 5.00 | 5 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Other | 60.50 | 81 |
| Operations / Project Management | 56.45 | 86 |
| Software Engineering | 38.00 | 45 |
| Data / AI | 31.50 | 49 |
| Sales | 25.40 | 35 |
| Finance / Accounting | 16.70 | 26 |
| Cybersecurity / InfoSec | 16.50 | 25 |
| DevOps / Cloud | 10.05 | 13 |
| Creative / Media | 9.90 | 12 |
| Administration / Office | 8.75 | 12 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 203.07 | 327 |
| Global Business Mobility: Senior or Specialist Worker | 109.50 | 126 |
| Global Business Mobility: Graduate Trainee | 4.00 | 7 |
| Scale-up | 2.00 | 2 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 166.25 | 231 |
| Leadership | 98.92 | 149 |
| Senior | 52.90 | 81 |
| Entry | 0.50 | 1 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 236.00 | 236 |
| 0.50 recruiter_or_ambiguous | 47.00 | 94 |
| 0.20 substring_only | 23.60 | 118 |
| 0.85 fuzzy_strong | 11.05 | 13 |
| 0.92 alias_table | 0.92 | 1 |
