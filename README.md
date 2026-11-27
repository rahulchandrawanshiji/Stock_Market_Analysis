# Stock Market Analysis

## 1. Project Overview

This project analyzes the historical stock market performance of five major Indian companies and compares their performance against the NIFTY 50 benchmark.

The objective is to evaluate stock returns, trading activity, volatility and market risk using historical daily stock data.

## 2. Project Information

| Section | Information |
|---|---|
| Project Name | Stock Market Analysis |
| Objective | Compare five stocks against NIFTY 50 |
| Data Sources | NSE / Nifty Indices |
| Date Range | 25 Nov 2025 – 23 Nov 2026 |
| Frequency | Daily |
| Companies | Reliance, TCS, Infosys, HDFC Bank, ICICI Bank |
| Benchmark | NIFTY 50 |
| Primary Tool | Microsoft Excel |
| Project Status | Dashboard Development in Progress |

## 3. Project Folder Structure

```text
Stock_Market_Analysis/
│
├── Raw_Data/
│   ├── RELIANCE.xlsx
│   ├── TCS.xlsx
│   ├── INFOSYS.xlsx
│   ├── HDFCBANK.xlsx
│   ├── ICICIBANK.xlsx
│   └── NIFTY50.xlsx
│
├── Working_File/
│   └── Stock_Analysis_Working.xlsx
│
├── Dashboard_Processing/
│   └── Dashboard_Progress.png
│
├── Final_Dashboard/
│
└── README.md
```

## 4. Data Collection and Cleaning

- Collected historical daily stock data for five companies.
- Collected NIFTY 50 benchmark data.
- Removed duplicate records.
- Removed non-EQ records.
- Checked missing values and blank rows.
- Verified date ranges and data consistency.
- Organized cleaned datasets for analysis.

### RELIANCE – Data Cleaning Status

| Detail | Result |
|---|---:|
| Original rows (including header) | 251 |
| Original data records | 250 |
| Non-EQ records removed | 3 |
| Remaining data records | 247 |
| Current rows including header | 248 |
| First date | 25-Nov-2025 |
| Last date | 23-Nov-2026 |
| Blank rows | 0 |

## 5. Data Transformation and Calculations

Combined all five company datasets into one consolidated sheet named `All Stock Data`.

Added calculated columns:

- Stock_Name
- Daily Return %
- Running Peak
- Drawdown %

Created separate summary sheets:

**Stock Summary**
- First Close
- Latest Close
- Total Return %
- Average Daily Return
- Annualized Volatility
- Highest Price
- Lowest Price
- Maximum Drawdown %
- Average Daily Volume

**NIFTY Summary**
- Created a separate benchmark summary to evaluate NIFTY 50 performance.

## 6. Stock Performance and Risk Analysis

Calculated financial KPIs and analyzed:

- Total stock returns
- Average daily returns
- Annualized volatility
- Highest and lowest prices
- Maximum drawdown
- Average daily trading volume
- Performance comparison against NIFTY 50

## 7. PivotTable Analysis

Created PivotTables to summarize and compare stock performance.

- Average trading volume analysis
- Average monthly return comparison
- Stock performance ranking
- Drawdown ranking
- Volatility ranking
- Overall stock ranking score

## 8. Dashboard Development

Created five charts for visual analysis:

1. Stock Price Trend Analysis
2. Monthly Stock Returns Comparison
3. Stock Performance Comparison – Total Returns
4. Average Daily Trading Volume by Stock
5. Risk vs Return Analysis

### Dashboard Preview

The dashboard is currently under development. KPI cards, slicers and final formatting are still in progress.

![Dashboard Progress](dashboard%20processing/Screenshot%202026-11-27%20132054.png)

## 9. Updated Project Progress

| Phase | Task | Status |
|---|---|---|
| 1 | Data Collection | Completed |
| 2 | Data Cleaning | Completed |
| 3 | Data Transformation | Completed |
| 4 | Financial KPI Calculations | Completed |
| 5 | Stock Performance & Risk Analysis | Completed |
| 6 | PivotTables | Completed |
| 7 | All 5 Charts | Completed |
| 8 | KPI Cards and Slicers | Next |
| 9 | Dashboard Formatting and Validation | Pending |
| 10 | Documentation and GitHub Update | In Progress |

## 10. Current Project Status

- Data collection completed.
- Data cleaning completed.
- Data transformation completed.
- Financial KPI calculations completed.
- Stock performance and risk analysis completed.
- PivotTable analysis completed.
- All five charts created.
- Dashboard development in progress.

**Next Steps:**
- Create KPI cards.
- Add interactive slicers.
- Complete dashboard formatting.
- Validate calculations and dashboard visuals.
- Publish the final dashboard.

## 11. Project Objective

The final objective is to build an interactive stock market analysis dashboard that helps compare five major Indian companies against the NIFTY 50 benchmark using historical financial data.