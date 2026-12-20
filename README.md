# Walmart Sales Analysis: Power BI Report

A multi-page Power BI report analysing weekly sales across 45 Walmart stores from 5 Feb 2010 to 26 Oct 2012. The report covers sales trends, store performance, holiday effects, and the influence of external factors (temperature, fuel price, CPI and unemployment).

---

## Screenshots

| Executive Summary | Store Performance |
|---|---|
| ![Executive Summary](images/page1-executive-summary.png) | ![Store Performance](images/page2-store-performance.png) |

| External Factors |
|---|
| ![External Factors](images/page3-external-factors.png) |

---

## Report Pages

1. **Executive Summary:** total and average sales, current vs previous year KPI, weekly sales trend with a 6-month forecast, monthly trend by year, and holiday vs non-holiday sales. Slicers for Year and IsHoliday.
2. **Store Performance:** total sales by store, Top 5 stores, a store summary table (average sales, count of weeks, total sales), a Decomposition Tree (Store, Year, Month, IsHoliday) and a Store slicer.
3. **External Factors:** temperature vs weekly sales with a trend line, fuel price vs average sales, and CPI and unemployment compared with sales over time.
4. **Documentation and Insights:** data quality note, key insights, forecast settings and conclusion.

---

## Key Insights

- Walmart recorded **$6.74B** in total sales, averaging **$1.05M** per store per week.
- Sales peak in the week before Christmas and in Thanksgiving week.
- The week flagged as the Christmas holiday in the data is the one *after* Christmas, which is weak, so the holiday flag understates the real holiday effect.
- Holiday weeks average about **7.8%** more per store than other weeks.
- The top 5 stores (20, 4, 14, 13, 2) generate about **22%** of all sales. Store 20 sells about 8 times more than Store 33.
- Fuel price, CPI and temperature show almost no relationship with sales. Unemployment has a weak negative relationship (correlation about -0.11).
- 2012 is a partial year (data ends in October), so its yearly total looks lower than 2011. Comparing the same months (Feb to Oct), 2012 is about **+2.5%** versus 2011.

---

## Data

| Item | Detail |
|---|---|
| Source file | `Walmart.csv` |
| Rows | 6,435 |
| Columns | Store, Date, Weekly_Sales, Holiday_Flag, Temperature, Fuel_Price, CPI, Unemployment |
| Period | 5 Feb 2010 to 26 Oct 2012 |
| Missing values | None |
| Duplicate rows | None |

### Data preparation
- Date converted from text (dd-mm-yyyy) to a Date type
- Year and Month columns created
- `Holiday_Flag` mapped to a new `IsHoliday` column (1 = Yes, 0 = No)

---

## Power BI Features Used

- Power Query for data preparation
- DAX measures: Total Sales, Average Weekly Sales, Count of Weeks, Total Stores, Previous Year Sales and Variation (YoY)
- KPI, card, line, column, bar and scatter visuals, plus a table
- Slicers for Year, IsHoliday, Store and Date
- Top N filter for the Top 5 stores
- Forecast on the weekly sales line chart (26 weeks ahead, seasonality 52)
- Decomposition Tree for sales breakdown

---

## Repository Contents

```
walmart-powerbi-report/
├── Walmart_task_pbix.pbix      # Power BI report
├── Walmart_task_PDF1.pdf       # PDF export of all pages
├── Walmart.csv                 # Original dataset
├── Walmart_clean.csv           # Cleaned dataset (ISO dates, Year, Month, IsHoliday)
├── images/                     # Screenshots used in this README
│   ├── page1-executive-summary.png
│   ├── page2-store-performance.png
│   └── page3-external-factors.png
└── README.md
```

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `Walmart_task_pbix.pbix`.
3. If Power BI asks for the data location, point it to `Walmart.csv`.

---

## Author

**Rana Algendi**
Junior Back-End Developer (PHP and Laravel), Mansoura, Egypt

- GitHub: https://github.com/rana-algendi
- LinkedIn: https://www.linkedin.com/in/rana-algendi
