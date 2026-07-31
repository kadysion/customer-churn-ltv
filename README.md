# Customer Churn & Lifetime Value Analysis — Online Retail II

Analyzing customer purchase behavior to identify churn patterns, segment customers by value, and recommend where retention efforts would have the greatest business impact.

## Business Problem

Unlike a labeled prediction task, this project starts with raw transaction data and no predefined "churn" label. The business question is: **which customer segments are most valuable over their lifetime, which are at risk of churning, and where should retention efforts be focused for the greatest return?**

## Dataset

- Source: Online Retail II (UCI Machine Learning Repository)
- Transaction-level data from a UK-based online retailer, December 2009 – December 2011
- Original size: 1,067,371 rows × 8 columns (Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country)

## Data Cleaning

- **Removed anonymous transactions** (243,007 rows missing Customer ID) — churn/LTV analysis requires tracking individual customer behavior over time, which isn't possible without a customer identifier
- **Removed cancellations** (19,494 rows where Invoice began with "C") — these represent returns, not completed revenue
- **Removed 71 rows with Price ≤ 0** — a mix of likely free promotional items and internal adjustment entries; too small a group (0.009% of data) to meaningfully investigate further, and their removal doesn't affect the analysis
- **Converted InvoiceDate to datetime** and derived `TotalPrice` (Quantity × Price) for revenue calculations

Final cleaned dataset: **805,549 transactions across 5,878 unique customers**

**Note:** the dataset includes some very high-frequency customers (up to 398 orders, spending over $77,000) who are very likely small business/wholesale accounts rather than typical retail shoppers. These were kept in the analysis (their behavior is real, not erroneous), but they meaningfully skew averages — worth keeping in mind when interpreting segment-level statistics.

## Defining Churn

This dataset has no existing churn label, so churn was defined based on observed customer behavior:

- Typical purchase frequency was examined first: median gap between orders was **95 days**, with a median of only 3 total orders per customer over the ~2-year period
- **A 90-day threshold was chosen** — both because it aligns with standard retail industry convention (~1 quarter) and because it closely matches the median observed purchase gap in this dataset
- Under this definition: **50.8% of customers are classified as churned**, 49.2% still active (relative to the dataset's final date, 2011-12-09)

## Cohort & Retention Analysis

Customers were grouped into cohorts by their acquisition month (month of first purchase), and retention was tracked over subsequent months.

**Key findings:**

- Retention drops sharply after the first month across every cohort — 60-80% of customers do not return in month 1
- The **December 2009 cohort significantly outperforms every later cohort**, sustaining 30-40%+ retention for over a year, compared to roughly 15-25% for 2010-2011 cohorts
- This gap is worth flagging rather than over-explaining — it may reflect a seasonal effect (holiday shoppers converting to repeat customers) or higher-intent early adopters, but causality isn't established by this data alone

## RFM Segmentation

Customers were scored on **Recency** (days since last purchase), **Frequency** (number of distinct orders), and **Monetary** value (total spend), each split into quartiles, then combined into six business-meaningful segments:

| Segment             | Customers | % of Base | Avg. LTV | Avg. Recency (days) | % of Revenue |
| ------------------- | --------- | --------- | -------- | ------------------- | ------------ |
| Champions           | 661       | 11.2%     | $14,568  | 9.4                 | 54.3%        |
| Loyal Customers     | 1,398     | 23.8%     | $2,852   | 38.1                | 22.5%        |
| At Risk             | 880       | 15.0%     | $2,525   | 276.1               | 12.5%        |
| Potential Loyalists | 894       | 15.2%     | $861     | 39.7                | 4.3%         |
| Needs Attention     | 1,273     | 21.7%     | $692     | 332.4               | 5.0%         |
| Lost                | 772       | 13.1%     | $330     | 539.4               | 1.4%         |

## Key Business Insight

**Revenue is highly concentrated: Champions alone (11.2% of customers) generate 54.3% of total revenue.** Champions and Loyal Customers combined represent just 35% of customers but nearly 77% of revenue.

The most actionable finding is the **At Risk segment**: these customers show historical value nearly matching Loyal Customers (avg. LTV $2,525 vs. $2,852) but haven't purchased in an average of 276 days. Unlike the Lost segment — whose low historical value ($330 avg.) makes re-engagement spend hard to justify — At Risk customers have already demonstrated high value, making them the strongest return-on-investment opportunity for targeted retention efforts (e.g., personalized win-back offers timed before the 90-day churn threshold is crossed).

## Approach to Lifetime Value

Rather than projecting a speculative future LTV using assumed retention/lifespan figures, this analysis uses **historical LTV** (total spend to date) as the primary value metric — a real, observed number rather than one built on unverified assumptions. Predicting _future_ LTV reliably would require modeling churn probability and expected remaining lifespan, which goes beyond what transaction history alone can confidently support, and is noted here as a direction for future work rather than presented as a definitive figure.

## Limitations & Future Work

- Observed customer lifespan is based on data through December 2011 only; customers active near the end of the dataset may have continued purchasing afterward, which this data cannot capture
- High-frequency/high-spend customers likely include wholesale accounts, which were not separated out — a future iteration could segment individual vs. business customers explicitly
- Predictive LTV (e.g., using a probabilistic model like BG/NBD) was intentionally out of scope; historical LTV was used instead for a more defensible, assumption-free metric
- The reason for December 2009's stronger retention was not established — worth further investigation before drawing causal conclusions

## Repository Structure

```
customer-churn-ltv/
├── README.md
├── data/                       (not included — see download instructions below)
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_cohort_rfm.ipynb
│   └── 03_ltv_analysis.ipynb
├── .gitignore
└── requirements.txt
```

**Data:** download the Online Retail II dataset from the UCI Machine Learning Repository or Kaggle, and place the CSV in the `data/` folder before running the notebooks.

## Tools Used

Python, pandas, matplotlib, seaborn
