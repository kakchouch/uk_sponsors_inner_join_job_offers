+++
title = "Market Analytics"
description = "Deduplicated, quality-score-weighted market analytics for the latest sponsor-matched UK job run."
lastmod = "2026-12-04T04:19:01.446003+00:00"
last_research_at = "2026-12-04T04:19:01.446003+00:00"
+++

# Market Analytics

Last research run (UTC): 2026-12-04T04:19:01.446003+00:00
Generated at: 2026-12-04T04:19:01.446003+00:00

## Scope

- Filtering keywords: No keyword filter
- Analytics are computed on unique jobs deduplicated by title + company + location.
- Every analytics entry, chart, and category table is weighted by the match quality score.
- A 1.00 exact match contributes 1.00 to analytics totals, while lower-confidence rows contribute proportionally less.
- Raw matched rows before deduplication: 688
- Unique matched jobs: 478
- Search locations: London, Glasgow, Manchester, Leeds, Liverpool, Bristol, Southampton, Brighton, Plymouth, Portsmouth, Belfast

## Overview

- Total jobs fetched: 887
- Unique matched jobs: 478
- High-confidence unique jobs: 170
- Weighted matched jobs: 280.31
- Weighted high-confidence jobs: 169.76
- Weighted match rate: 31.60%
- Weighted high-confidence rate: 19.14%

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
| London | 147.90 | 267 |
| London, UK | 26.06 | 41 |
| London, England, United Kingdom | 7.40 | 14 |
| Manchester | 7.00 | 12 |
| London Office | 6.50 | 7 |
| Rusholme, Manchester | 4.85 | 5 |
| Manchester, Greater Manchester | 4.50 | 5 |
| Glasgow | 4.20 | 5 |
| Leeds | 3.40 | 5 |
| Firswood, Manchester | 3.00 | 3 |

## Top Employers (High Confidence)

| Company | Weighted score | Raw jobs |
|---|---|---|
| Ambition Europe Limited | 5.00 | 5 |
| Flock | 5.00 | 5 |
| Network Plus | 5.00 | 5 |
| databricks | 5.00 | 5 |
| Adecco | 4.00 | 4 |
| Optical Express | 4.00 | 4 |
| Perk | 4.00 | 4 |
| Spotify | 4.00 | 4 |
| Tradewind Recruitment | 4.00 | 4 |
| Allica Bank | 3.00 | 3 |

## Top Job Title Families

| Title Family | Weighted score | Raw jobs |
|---|---|---|
| Operations / Project Management | 67.47 | 110 |
| Other | 43.67 | 70 |
| Data / AI | 42.40 | 72 |
| Software Engineering | 24.40 | 51 |
| Sales | 18.25 | 28 |
| Cybersecurity / InfoSec | 16.00 | 30 |
| Finance / Accounting | 10.40 | 17 |
| Education / Teaching | 8.10 | 15 |
| Nursing / Care | 7.25 | 9 |
| Marketing | 6.15 | 11 |

## Visa Routes

| Route | Weighted score | Raw jobs |
|---|---|---|
| Skilled Worker | 206.85 | 374 |
| Global Business Mobility: Senior or Specialist Worker | 63.76 | 90 |
| Scale-up | 5.00 | 5 |
| Global Business Mobility: Graduate Trainee | 2.00 | 4 |
| Creative Worker | 1.70 | 4 |
| Charity Worker | 1.00 | 1 |

## Title Seniority

| Seniority | Weighted score | Raw jobs |
|---|---|---|
| Standard | 126.80 | 211 |
| Leadership | 109.09 | 177 |
| Senior | 38.50 | 80 |
| Entry | 5.92 | 10 |

## Match Quality Breakdown

| Label | Weighted score | Raw jobs |
|---|---|---|
| 1.00 exact_normalized | 167.00 | 167 |
| 0.50 recruiter_or_ambiguous | 54.50 | 109 |
| 0.20 substring_only | 34.80 | 174 |
| 0.85 fuzzy_strong | 21.25 | 25 |
| 0.92 alias_table | 2.76 | 3 |
