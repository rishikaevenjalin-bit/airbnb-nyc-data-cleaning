# 🏙️ NYC Airbnb 2019: Data Cleaning & Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Validation-34A853)

A real-world data cleaning case study using the **2019 NYC Airbnb Open Data** dataset from Kaggle (48,895 listings). The goal: diagnose and fix data quality issues, then answer a real business question:

> **Which NYC boroughs and room types actually command the highest prices?**

---

## 📋 At a Glance

| | Before | After |
|---|---|---|
| Rows | 48,895 | 48,870 |
| `last_review` type | Text | Datetime |
| `reviews_per_month` nulls | 10,052 | 0 |
| Missing `name` / `host_name` | 16 / 21 | 0 (filled with "Unknown") |
| Listings priced at $0 | 11 | 0 |
| Listings with minimum stay > 365 nights | 14 | 0 |
| Duplicate rows | 0 | 0 |

---

## 🔍 Data Quality Issues Found

- **Missing values:** 16 `name` and 21 `host_name` values
- **10,052 missing** `last_review` / `reviews_per_month` values, all from listings with zero reviews
- **Wrong data type:** `last_review` stored as text instead of a date
- **Invalid prices:** 11 listings priced at **$0/night**
- **Unrealistic stays:** 14 listings with `minimum_nights` over 365 (up to **1,250 nights**)
- **Duplicates:** none found

## 🧹 Cleaning Decisions (and Why)

| Issue | Decision | Reasoning |
|---|---|---|
| `last_review` as text | Converted to datetime | Enables time-based analysis |
| Null `reviews_per_month` | Filled with **0** | No reviews means zero reviews per month, so 0 is the true value |
| Null `last_review` | **Left as missing** | A review that never happened has no valid date, and inventing one would be misleading |
| Missing `name` / `host_name` | Filled with **"Unknown"** | Keeps the listing's price and location data instead of dropping useful rows |
| $0 prices and stays > 365 nights | **Removed (25 rows)** | Clearly broken records that would distort pricing analysis |
| Categorical fields | Checked `room_type` and `neighbourhood_group` | Confirmed no typos or inconsistent casing |

## ✅ Validation

After cleaning in Python, I cross-checked the min/max values for `price` and `minimum_nights` in **Google Sheets** and confirmed both tools agreed. Checking results in a second tool is a simple habit that catches silent errors.

---

## 📊 Key Insights

### 1. Manhattan costs more than double the Bronx

| Borough | Average / night | Median / night | Listings |
|---|---|---|---|
| Manhattan | $197 | $150 | 21,654 |
| Brooklyn | $124 | $90 | 20,089 |
| Staten Island | $115 | $75 | 373 |
| Queens | $99 | $75 | 5,664 |
| Bronx | $88 | $65 | 1,090 |

Prices track closely with NYC real estate value by borough.

### 2. Entire homes cost ~2.4× more than private rooms

| Room type | Average / night | Median / night |
|---|---|---|
| Entire home/apt | $212 | $160 |
| Private room | $90 | $70 |
| Shared room | $70 | $45 |

### 3. Averages are pulled up by extreme prices

Some listings still charge up to **$10,000/night**, so averages run higher than what a typical guest pays. The **median** is the more reliable "typical price" here, which is why both are shown.

<p align="center">
  <img src="borough_price_chart.png" width="48%" alt="Average price by borough">
  <img src="nyc_map_chart.png" width="48%" alt="NYC listings by borough">
</p>

---

## 📁 Files

| File | Description |
|---|---|
| `AB_NYC_2019.csv` | Raw dataset |
| `AB_NYC_2019_cleaned.csv` | Cleaned dataset |
| `airbnb_cleaning_analysis.ipynb` | Full cleaning and analysis workflow |
| `borough_price_chart.png`, `nyc_map_chart.png` | Visualisations |

## 🚀 Run It Yourself

```bash
git clone https://github.com/rishikaevenjalin-bit/airbnb-nyc-data-cleaning.git
cd airbnb-nyc-data-cleaning
pip install pandas matplotlib jupyter
jupyter notebook airbnb_cleaning_analysis.ipynb
```

---

## 🔭 What I'd Explore Next

- **Outlier treatment:** flag or cap extreme prices (e.g. above the 99th percentile) and compare the results
- **Reviews vs price:** do cheaper listings get more reviews?
- **Seasonality:** trends in availability across the year
- **Fraud detection:** spotting potential "ghost" listings with suspicious patterns

---

## 👩‍💻 Author

**Rishika Evenjalin Silva**, final-year BSc (Hons) Data Science, London Metropolitan University

🌐 [Portfolio](https://rishikasilva.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/rishika-evenjalin-silva-9352ab320/) · 💻 [GitHub](https://github.com/rishikaevenjalin-bit)

## What I'd explore next
Correlation between number of reviews and price, seasonal trends in availability, and identifying potentially fraudulent "ghost" listings.
