## Project Overview
This project analyzes 10,000 credit card / digital payment transactions (Jan–Dec 2025) to understand spending patterns, detect fraud trends, and build a rule-based risk scoring system. The main objectives are to identify which transaction types, merchants, locations and customer behaviours are linked to fraud, and to generate a comprehensive report on fraud exposure.
 
## Project Structure
- **Data:** Raw and enriched transaction files (CSV / Excel).
- **SQL Scripts:** Data cleaning, transformation and querying.
- **Power BI Dashboard:** Visual representation of the analysis.
- **Reports:** Summary of insights and findings.
 
```
├── data/
│   ├── transactions_enriched.csv
│   ├── kpis.csv
│   ├── monthly_trend.csv
│   ├── geo_summary.csv
│   └── Fraud_Transactions_Dataset.xlsx
├── sql/
├── dashboard/
└── README.md
```
 
## Dataset
The project uses four main tables (also bundled in `Fraud_Transactions_Dataset.xlsx`):
 
| File / Sheet | Description | Size |
|---|---|---|
| `transactions_enriched` | One row per transaction with customer profile, device, merchant, location, risk score and risk level | 10,000 rows × 24 columns |
| `kpis` | Headline fraud and risk metrics | 9 KPIs |
| `monthly_trend` | Transactions and fraud count per month | 12 months |
| `geo_summary` | Transactions and fraud count per city / country | 12 cities |
 
**Key columns:** `transaction_id`, `customer_id`, `is_fraud`, `txn_datetime`, `amount`, `txn_type`, `device_type`, `merchant_category`, `city`, `country`, `is_international`, `new_device`, `failed_logins`, `age`, `occupation`, `account_type`, `credit_score`, `risk_score`, `risk_level`.
 
## SQL Queries Used
Add your queries here. Suggested sections:
 
```sql
-- 1. Overall KPIs
SELECT COUNT(*) AS total_txns,
       SUM(amount) AS total_amount,
       SUM(is_fraud) AS fraud_txns,
       ROUND(100 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions_enriched;
 
-- 2. Fraud rate by transaction type
SELECT txn_type, COUNT(*) AS txns, SUM(is_fraud) AS fraud,
       ROUND(100 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions_enriched
GROUP BY txn_type
ORDER BY fraud_rate_pct DESC;
 
-- 3. Monthly fraud trend
SELECT DATE_FORMAT(txn_datetime, '%Y-%m') AS month,
       COUNT(*) AS txns, SUM(is_fraud) AS fraud
FROM transactions_enriched
GROUP BY month
ORDER BY month;
```
 
## Key Metrics
| Metric | Value |
|---|---|
| Total Transactions | 10,000 |
| Total Amount | ₹2,33,57,793 |
| Fraud Transactions | 199 |
| Fraud Rate | 1.99% |
| Fraud Amount | ₹54,92,844 |
| High Risk Transactions | 57 |
| Medium Risk Transactions | 140 |
| Rule Precision | 74.6% |
| Rule Recall | 73.9% |
 
## Power BI Dashboard
The Power BI dashboard provides a visual representation of the data, showcasing various metrics and trends. Key components of the dashboard include:
 
- **Fraud Metrics:** Total transactions, total amount, fraud count, fraud rate and fraud amount.
- **Transaction Breakdown:** Fraud rate by transaction type (Online, Transfer, ATM, UPI, POS) and device type.
- **Merchant Insights:** Fraud rate by merchant category (e.g. Crypto/Forex, Jewelry, Gambling).
- **Customer Demographics:** Breakdown by occupation, account type, age group and credit score band.
- **Geographical Insights:** Fraud concentration by city and country, including international transactions.
- **Time Analysis:** Monthly trend and fraud rate by hour of day.
- **Risk Scoring:** Distribution of Low / Medium / High risk transactions and rule performance (precision and recall).
 
## Key Insights
- **International transactions are the biggest red flag:** 23.9% fraud rate vs 1.2% for domestic transactions.
- **New devices are high risk:** 20.1% of transactions from a new device were fraud vs 0.8% from known devices.
- **Online and Transfer are riskiest channels:** 4.6% and 4.2% fraud rate. POS is the safest at 0.2%.
- **Risky merchant categories:** Crypto/Forex (14.5%), Jewelry (12.4%) and Gambling (7.4%).
- **Late-night activity:** Fraud rate peaks between 1 AM and 5 AM (up to 25% at 4 AM).
- **Geography:** Mumbai has the highest number of fraud cases (38) in absolute terms, while overseas cities such as London (17), Dubai (13) and New York (12) show much higher fraud rates per transaction.
- **Fraud is steady through the year:** 13–20 cases every month, with no major seasonal spike.
- **Risk rules perform well:** About 74.6% precision and 73.9% recall.
 
*Percentages are calculated from `transactions_enriched.csv`.*
 
## UPDATE REPORT
| Date | Update |
|---|---|
| — | Initial dataset and KPIs prepared |
| — | SQL scripts added |
| — | Power BI dashboard published |
 
## Tools and Technologies
- SQL (MySQL)
- Power BI
- Excel
 
*(Edit this list if you also used Python, Pandas, etc.)*
 