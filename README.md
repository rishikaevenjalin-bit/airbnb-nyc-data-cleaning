# NYC Airbnb 2019 — Data Cleaning & Analysis

## Overview
A real-world data cleaning case study using the 2019 NYC Airbnb Open Data dataset from Kaggle (~48,895 listings). Goal: diagnose and fix data quality issues, then answer a real question — which NYC boroughs and room types actually command the highest prices?

## Tools
Python (pandas) for cleaning · Jupyter Notebook for the workflow · Excel/Google Sheets for validation · Matplotlib for visuals · Git/GitHub for version control

## Data Quality Issues Found
- 16 missing `name` values, 21 missing `host_name` values
- ~10,052 missing `last_review` / `reviews_per_month` values (listings with zero reviews)
- `last_review` stored as text instead of a date
- 11 listings priced at $0/night (broken data)
- 14 listings with `minimum_nights` over 365 (up to 1,250 nights)
- 0 duplicate rows found

## Cleaning Decisions
- Converted `last_review` to proper datetime format
- Filled `reviews_per_month` nulls with 0 — mathematically correct, since no reviews means zero reviews/month
- Left `last_review` nulls as missing — no valid date exists for a review that never happened, so it can't be filled in
- Filled missing `name`/`host_name` with "Unknown" rather than dropping rows
- Removed 25 rows with broken price/minimum_nights values
- Verified categorical fields (`room_type`, `neighbourhood_group`) had no typos or inconsistent casing

## Validation
Cross-checked min/max values for `price` and `minimum_nights` in Google Sheets after cleaning in Python — confirmed both tools agreed.

## Key Insights
1. **Manhattan averages $197/night** — more than double the Bronx ($88/night), tracking closely with NYC real estate value by borough.
2. **Entire home/apt listings cost ~2.4x more than private rooms** ($212 vs. $90 average).

![Average price by borough](borough_price_chart.png)
![NYC listings by borough](nyc_map_chart.png)

## Files
- `AB_NYC_2019.csv` — raw dataset
- `AB_NYC_2019_cleaned.csv` — cleaned dataset
- `airbnb_cleaning_analysis.ipynb` — full cleaning & analysis code
- `borough_price_chart.png`, `nyc_map_chart.png` — visualizations

## What I'd explore next
Correlation between number of reviews and price, seasonal trends in availability, and identifying potentially fraudulent "ghost" listings.
