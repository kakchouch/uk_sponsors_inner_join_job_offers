+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-14T19:17:28.389908+00:00"
last_research_at = "2026-12-14T19:17:28.389908+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-14T19:17:28.389908+00:00
Generated at: 2026-12-14T19:17:28.389908+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 1174
- Unique matched jobs: 694
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 1199
- Unique matched jobs: 694
- High-confidence unique jobs: 326
- Weighted matched jobs: 476.40
- Weighted high-confidence jobs: 326.00
- Weighted match rate: 39.73%
- Weighted high-confidence rate: 27.19%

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
| London | 264.65 | 376 |
| Bristol | 49.50 | 64 |
| London, UK | 35.20 | 46 |
| Southampton | 12.85 | 17 |
| London, England, United Kingdom | 12.60 | 36 |
| London, United Kingdom | 6.40 | 12 |
| London, England | 5.50 | 9 |
| Manchester | 5.20 | 6 |
| Belfast, Northern Ireland | 4.95 | 8 |
| Central London | 3.00 | 5 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Telespazio | 33.00 | 33 |
| Uber eats | 15.00 | 15 |
| Graphcore | 14.00 | 14 |
| Nebius | 10.00 | 10 |
| iwoca | 10.00 | 10 |
| Datatonic | 9.00 | 9 |
| Spotify | 8.00 | 8 |
| Artificial Societies | 7.00 | 7 |
| Flock | 6.00 | 6 |
| Openai | 6.00 | 6 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Other | 103.70 | 149 |
| Operations / Project Management | 92.65 | 135 |
| Data / AI | 64.75 | 93 |
| Sales | 41.55 | 56 |
| Software Engineering | 40.75 | 58 |
| Cybersecurity / InfoSec | 24.90 | 44 |
| Administration / Office | 21.90 | 26 |
| DevOps / Cloud | 14.20 | 19 |
| HR / Recruitment | 12.60 | 18 |
| Consulting | 12.25 | 22 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 275.20 | 436 |
| Global Business Mobility: Senior or Specialist Worker | 176.00 | 209 |
| Global Business Mobility: Secondment Worker | 18.50 | 37 |
| Creative Worker | 4.50 | 7 |
| Global Business Mobility: Graduate Trainee | 2.00 | 4 |
| Charity Worker | 0.20 | 1 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 184.70 | 270 |
| Leadership | 184.55 | 270 |
| Senior | 99.85 | 139 |
| Entry | 7.30 | 15 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 326.00 | 326 |
| 0.50 recruiter_or_ambiguous | 95.50 | 191 |
| 0.20 substring_only | 29.40 | 147 |
| 0.85 fuzzy_strong | 25.50 | 30 |
| 0.92 alias_table | 0.00 | 0 |
