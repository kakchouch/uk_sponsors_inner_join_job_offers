+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-21T10:37:01.121563+00:00"
last_research_at = "2026-12-21T10:37:01.121563+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-21T10:37:01.121563+00:00
Generated at: 2026-12-21T10:37:01.121563+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 584
- Unique matched jobs: 392
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 701
- Unique matched jobs: 392
- High-confidence unique jobs: 175
- Weighted matched jobs: 252.75
- Weighted high-confidence jobs: 175.00
- Weighted match rate: 36.06%
- Weighted high-confidence rate: 24.96%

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
| London | 126.05 | 196 |
| London, UK | 13.85 | 17 |
| London, England, United Kingdom | 13.60 | 35 |
| Manchester | 11.00 | 12 |
| East London | 6.20 | 15 |
| North London | 5.00 | 5 |
| UK - London | 4.00 | 5 |
| Belfast, Northern Ireland | 3.70 | 5 |
| London Office | 3.40 | 5 |
| Cheadle, Greater Manchester | 3.00 | 3 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Tradewind Recruitment | 12.00 | 12 |
| Uber eats | 12.00 | 12 |
| Carwow | 10.00 | 10 |
| Avk | 5.00 | 5 |
| Openai | 5.00 | 5 |
| ClaimSorted | 4.00 | 4 |
| Mistral.ai | 4.00 | 4 |
| databricks | 4.00 | 4 |
| Airwallex | 3.00 | 3 |
| Allica Bank | 3.00 | 3 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Other | 57.50 | 81 |
| Operations / Project Management | 53.30 | 83 |
| Data / AI | 30.75 | 53 |
| Sales | 19.10 | 28 |
| Cybersecurity / InfoSec | 16.25 | 25 |
| Administration / Office | 11.80 | 17 |
| Education / Teaching | 10.20 | 15 |
| Software Engineering | 9.70 | 15 |
| Finance / Accounting | 5.70 | 8 |
| Creative / Media | 5.50 | 10 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 176.25 | 296 |
| Global Business Mobility: Senior or Specialist Worker | 67.50 | 87 |
| Global Business Mobility: Graduate Trainee | 4.00 | 4 |
| Creative Worker | 3.00 | 3 |
| Government Authorised Exchange | 1.00 | 1 |
| Scale-up | 1.00 | 1 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 111.55 | 173 |
| Leadership | 100.80 | 153 |
| Senior | 37.60 | 60 |
| Entry | 2.80 | 6 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 175.00 | 175 |
| 0.50 recruiter_or_ambiguous | 47.50 | 95 |
| 0.20 substring_only | 22.60 | 113 |
| 0.85 fuzzy_strong | 7.65 | 9 |
| 0.92 alias_table | 0.00 | 0 |
