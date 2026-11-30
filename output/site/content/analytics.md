+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-11-30T13:42:38.831705+00:00"
last_research_at = "2026-11-30T13:42:38.831705+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-11-30T13:42:38.831705+00:00
Generated at: 2026-11-30T13:42:38.831705+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 608
- Unique matched jobs: 408
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 753
- Unique matched jobs: 408
- High-confidence unique jobs: 171
- Weighted matched jobs: 253.55
- Weighted high-confidence jobs: 171.00
- Weighted match rate: 33.67%
- Weighted high-confidence rate: 22.71%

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
| London | 126.55 | 219 |
| London, England, United Kingdom | 12.20 | 18 |
| London, UK | 10.85 | 17 |
| Manchester | 7.60 | 11 |
| London Office | 7.00 | 11 |
| Cheadle, Greater Manchester | 4.00 | 4 |
| Manchester Office | 4.00 | 4 |
| UK - London | 4.00 | 4 |
| Bristol | 3.90 | 7 |
| Greater Manchester | 3.00 | 3 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Uber eats | 16.00 | 16 |
| eFinancialCareers | 9.00 | 9 |
| Allica Bank | 8.00 | 8 |
| Adecco | 6.00 | 6 |
| Kernel | 6.00 | 6 |
| Airwallex | 5.00 | 5 |
| Catapult Sports | 4.00 | 4 |
| Kier Group | 4.00 | 4 |
| Spaitial | 4.00 | 4 |
| Together | 4.00 | 4 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Other | 64.20 | 94 |
| Operations / Project Management | 47.70 | 84 |
| Data / AI | 28.65 | 52 |
| Software Engineering | 19.95 | 31 |
| Finance / Accounting | 14.90 | 19 |
| Sales | 14.10 | 21 |
| Cybersecurity / InfoSec | 10.05 | 15 |
| Administration / Office | 8.85 | 15 |
| Marketing | 5.80 | 10 |
| HR / Recruitment | 4.55 | 6 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 169.05 | 291 |
| Global Business Mobility: Senior or Specialist Worker | 80.00 | 110 |
| Creative Worker | 3.00 | 5 |
| Government Authorised Exchange | 1.00 | 1 |
| Global Business Mobility: Graduate Trainee | 0.50 | 1 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 114.75 | 175 |
| Leadership | 82.95 | 136 |
| Senior | 52.85 | 86 |
| Entry | 3.00 | 11 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 171.00 | 171 |
| 0.50 recruiter_or_ambiguous | 51.00 | 102 |
| 0.20 substring_only | 25.60 | 128 |
| 0.85 fuzzy_strong | 5.95 | 7 |
| 0.92 alias_table | 0.00 | 0 |
