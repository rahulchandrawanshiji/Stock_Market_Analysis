# Stock Market Analysis

## Project Information

| Section | Information |
|---|---|
| Project Name | Stock Market Analysis |
| Objective | Compare five stocks against NIFTY 50 |
| Data Sources | NSE / Nifty Indices |
| Date Range | 25 Nov 2025 – 23 Nov 2026 |
| Frequency | Daily |
| Companies | Reliance, TCS, Infosys, HDFC Bank, ICICI Bank |
| Benchmark | NIFTY 50 |
| Tools | Microsoft Excel |
| Data Download | Website links and download steps |
| Project Status | Data collection and Excel analysis in progress |

## Project Folder Structure

```text
Stock_Market_Analysis/
│
├── Final_Dashboard/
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
└── README.md
```

## Excel Analysis – Completed Work

### 1. Data Cleaning

- Collected daily historical stock data for five companies.
- Checked and removed duplicate records.
- Removed non-EQ records.
- Checked blank rows and missing values.
- Verified date ranges and data consistency.
- Organized cleaned stock data for further analysis.

### 2. All_Stocks Sheet

Combined the cleaned data of all five companies into one sheet.

Added the following calculated columns:

| Column | Description |
|---|---|
| Stock_Name | Name of the company |
| Daily Return % | Daily percentage change in closing price |
| Running Peak | Highest closing price reached up to that date |
| Drawdown % | Percentage decline from the running peak |

### 3. Stock_Summary Sheet

Created a summary to compare the performance and risk of all five companies.

| Metric | Description |
|---|---|
| Stock_Name | Company name |
| First Close | First available closing price |
| Latest Close | Most recent closing price |
| Total Return % | Overall percentage return |
| Average Daily Return | Average daily percentage return |
| Annualized Volatility | Annualized measure of price fluctuations |
| Highest Price | Highest recorded price |
| Lowest Price | Lowest recorded price |
| Maximum Drawdown % | Largest decline from a running peak |
| Average Daily Volume | Average number of shares traded daily |

### 4. NIFTY_Summary Sheet

Created a separate summary sheet for NIFTY 50 to analyze benchmark performance and compare it with the selected stocks.

### 5. Company Data Cleaning Status

#### RELIANCE – Current Status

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

## Project Status

- Data collection completed.
- Data cleaning completed for five companies.
- Combined stock dataset created.
- Daily return and drawdown calculations added.
- Stock performance summary created.
- NIFTY 50 summary created.

### 6. Pivot Table Analysis

Created PivotTables to analyze and compare stock performance across the five selected companies.

- Summarized average volume and trading activity.
- Analyzed average daily returns.
- Compared drawdown and volatility rankings.
- Evaluated overall stock ranking scores.
- Used PivotTables to organize and summarize calculated stock metrics.
- Further analysis and dashboard development pending.