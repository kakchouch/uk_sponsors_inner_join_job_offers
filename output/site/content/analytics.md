+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-24T10:26:25.178609+00:00"
last_research_at = "2026-12-24T10:26:25.178609+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-24T10:26:25.178609+00:00
Generated at: 2026-12-24T10:26:25.178609+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 895
- Unique matched jobs: 582
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 1042
- Unique matched jobs: 582
- High-confidence unique jobs: 260
- Weighted matched jobs: 386.80
- Weighted high-confidence jobs: 260.00
- Weighted match rate: 37.12%
- Weighted high-confidence rate: 24.95%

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
| London | 213.45 | 332 |
| London, UK | 42.05 | 59 |
| London, England, United Kingdom | 13.60 | 36 |
| Bristol | 12.20 | 13 |
| Manchester | 10.00 | 11 |
| Belfast, Northern Ireland | 7.90 | 10 |
| UK - London | 7.50 | 8 |
| London Office | 7.40 | 9 |
| London, Greater London, United Kingdom | 3.50 | 4 |
| East London | 3.40 | 5 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Uber eats | 15.00 | 15 |
| Fractile | 14.00 | 14 |
| Graphcore | 9.00 | 9 |
| Openai | 8.00 | 8 |
| Airwallex | 7.00 | 7 |
| Lupa Pets | 6.00 | 6 |
| Nebius | 6.00 | 6 |
| Perk | 6.00 | 6 |
| Hargreaves Lansdown | 5.00 | 5 |
| Xyz Reality | 5.00 | 5 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Operations / Project Management | 96.00 | 144 |
| Other | 83.50 | 120 |
| Data / AI | 39.05 | 64 |
| Sales | 28.90 | 42 |
| Cybersecurity / InfoSec | 22.50 | 34 |
| Software Engineering | 19.90 | 26 |
| Administration / Office | 16.40 | 24 |
| Finance / Accounting | 12.90 | 17 |
| Legal | 11.85 | 20 |
| HR / Recruitment | 7.20 | 13 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 260.80 | 417 |
| Global Business Mobility: Senior or Specialist Worker | 110.50 | 146 |
| Global Business Mobility: Graduate Trainee | 7.00 | 8 |
| Creative Worker | 4.50 | 7 |
| International Agreement | 2.00 | 2 |
| Scale-up | 2.00 | 2 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 165.75 | 249 |
| Leadership | 157.30 | 237 |
| Senior | 56.55 | 87 |
| Entry | 7.20 | 9 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 260.00 | 260 |
| 0.50 recruiter_or_ambiguous | 78.00 | 156 |
| 0.20 substring_only | 28.40 | 142 |
| 0.85 fuzzy_strong | 20.40 | 24 |
| 0.92 alias_table | 0.00 | 0 |
