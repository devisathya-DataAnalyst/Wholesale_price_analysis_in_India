# Wholesale_price_analysis_in_India
Mini project on Wholesale price analysis in India using Microsoft Excel, Power Query, Power BI and DAX 
# Wholesale Prices in India — Data Analytics Project

An exploratory data analysis and interactive reporting project using **Microsoft Excel, Power Query, Power BI and DAX**. The project examines wholesale price observations across commodities in India, compares average, maximum, minimum and model prices, and presents the results through an interactive Power BI dashboard.

## Project Overview

This project analyses **500 wholesale price records**. The final Power BI dashboard displays **21 distinct commodities** and explores price levels, differences between average and model prices, observed price ranges, date-wise trends and commodity rankings.

The analysis is descriptive: it compares recorded values and identifies areas for further investigation, but does not establish the causes of price movements.

## Objectives

- Clean and validate the wholesale price dataset.
- Compare average, maximum, minimum and model prices across commodities.
- Explore price observations across the available dates.
- Calculate price range using `Maximum Price - Minimum Price`.
- Calculate the difference between `Average Price` and `Model Price`, including percentage deviation.
- Identify the five commodities with the highest and lowest average prices.
- Present the analysis through Excel summaries and interactive Power BI visuals.

## Dataset

| Item | Details |
|---|---|
| Records | 500 |
| Commodities shown in final dashboard | 21 |
| Date coverage | 24 May 2015 – 26 May 2024* |
| Distinct dates | 39* |
| Main fields | Date, Commodity, Average Price, Maximum Price, Minimum Price, Model Price |
| Derived fields | Price Range, Price Deviation, Price Deviation % |

*Date coverage and distinct-date count are taken from the original project documentation. That document states 22 commodities, while the final dashboard KPI shows 21. Validate the final commodity count against the cleaned dataset.*

**Dataset source:** [India Data Portal – Wholesale Price Dataset](https://indiadataportal.com/p/price-monitoring/r/mocafpd-wholesale_price-in-dl-rrr)

## Tools & Technologies

- **Microsoft Excel** — validation, formulas, PivotTables, conditional formatting and charts.
 
- **Power Query** — data import, field preparation and data types.
- **Power BI** — data modelling, interactive dashboard visuals and slicers.
- **DAX** — measures and calculations.

## Data Preparation & Calculated Fields

| Field | Calculation | Purpose |
|---|---|---|
| Price Range | `Maximum Price - Minimum Price` | Measures the observed spread for each record. |
| Price Deviation | `Average Price - Model Price` | Shows whether average price is above or below model price. |
| Price Deviation % | `Price Deviation / Model Price` | Expresses deviation relative to model price. |

The original project documentation reports that checks for missing values and exact duplicate rows found none in the supplied source file. Commodity labels and date/numeric data types were also reviewed.

## Power BI Dashboard

### Dashboard 1 — Wholesale Price Overview

- KPI cards: Total Records, Total Commodities, Average Price and Highest Model Price.
- Year-wise Average Wholesale Price Trend — line chart.
- Average Price by Commodity — treemap.
- Average Price by Commodity — horizontal bar chart.
- Average Maximum Price vs Average Minimum Price by Commodity — clustered column chart.

![Dashboard 1 — Wholesale Price Overview](images/dashboard_page1_overview.png)

### Dashboard 2 — Commodity Price Comparison

- KPI cards: Average Max Price, Average Price Gap, Average Price Deviation % and Average Min Price.
- Average Model Price vs Average Price by Commodity — clustered column chart.
- Commodity-wise Price Summary table.
- Year, Date and Commodity slicers.

![Dashboard 2 — Commodity Price Comparison](images/dashboard_page2_price_comparison.png)

### Dashboard 3 — Price Difference & Commodity Ranking

- Price Difference by Commodity — waterfall chart.
- Average Price vs Average Model Price — gauge visual.
- Top 5 Commodities by Average Price — horizontal bar chart.
- Bottom 5 Commodities by Average Price — horizontal bar chart.

![Dashboard 3 — Price Difference and Commodity Ranking](images/dashboard_page3_rankings.png)
## Power BI Dashboard

### Page 1 – Wholesale Price Overview

![Wholesale Price Overview](images/dashboard_page1_overview.png)

### Page 2 – Commodity Price Comparison

![Commodity Price Comparison](images/dashboard_page2_price_comparison.png)

### Page 3 – Price Difference and Commodity Ranking

![Price Difference and Commodity Ranking](images/dashboard_page3_rankings.png)

## KPI Snapshot

Values below are transcribed from the supplied dashboard screenshots.

| Dashboard | KPI | Displayed value |
|---|---|---:|
| 1 | Total Records | 500 |
| 1 | Total Commodities | 21 |
| 1 | Average Price | 7.08K |
| 1 | Highest Model Price | 28.00K |
| 2 | Average Max Price | 10.51K |
| 2 | Average Price Gap | 5.79K |
| 2 | Average Price Deviation % | 0.02 |
| 2 | Average Min Price | 4.72K |

## Excel Analysis

- `AVERAGEIF` / `AVERAGEIFS` for average price by commodity.
- `MAXIFS` and `MINIFS` for maximum and minimum values.
- PivotTables for commodity-wise price comparisons.
- Date-based summaries and charts using the available observation dates.
- Conditional formatting for price range and deviation.
- `RANK.EQ` for commodity ranking by average price.

## Key Observations

- The dashboard reports 500 records across 21 commodities.
- The overall Average Price KPI is displayed as 7.08K.
- Tea Loose appears among the highest average-price commodities in the Top 5 visual.
- Tomato, Wheat, Onion, Potato and Salt Pack appear in the Bottom 5 visual.
- The year-wise trend shows changes across the dates available in the dataset, including a pronounced dip in a later observation and a recovery in the final displayed year.
- The waterfall chart separates positive and negative price differences by commodity.

These are descriptive observations from the supplied dataset and dashboard; they do not explain the causes of price changes.


## Conclusion

This project demonstrates a descriptive analytics workflow using Excel and Power BI. It combines data preparation, spreadsheet-based analysis, DAX calculations and interactive reporting to compare wholesale price observations across commodities and dates. The dashboard provides a starting point for further commodity price monitoring and deeper analysis.

---
**Project:** Wholesale Prices in India  
**Tools:** Excel | Power Query | Power BI | DAX

