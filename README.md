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

- <a href="https://github.com/monuyadav202403146-lang/credit-card-fraud-analysis/blob/main/Fraud_Transactions_Dataset%20(2).xlsx">Dataset</a>
 
## SQL Queries Used
Add your queries here. Suggested sections:
 
```sql
- Q1: Overall KPIs
SELECT COUNT(*) AS total_txns,
       ROUND(SUM(amount), 0) AS total_amount,
       SUM(is_fraud) AS fraud_txns,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct,
       ROUND(SUM(CASE WHEN is_fraud = 1 THEN amount END), 0) AS fraud_amount
FROM transactions;

-- Q2: Fraud by transaction type
SELECT txn_type, COUNT(*) AS txns, SUM(is_fraud) AS fraud,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions
GROUP BY txn_type
ORDER BY fraud_rate_pct DESC;

-- Q3: Fraud by hour of day
SELECT txn_hour, COUNT(*) AS txns, SUM(is_fraud) AS fraud,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions
GROUP BY txn_hour
ORDER BY txn_hour;

-- Q4: Fraud by customer home city
SELECT c.home_city AS city,
       COUNT(*) AS txns,
       SUM(t.is_fraud) AS fraud,
       ROUND(100.0 * SUM(t.is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions t
JOIN customers c ON t.customer_id = c.customer_id
GROUP BY c.home_city
ORDER BY fraud DESC;

-- Q5: Monthly trend
SELECT SUBSTR(txn_datetime, 1, 7) AS month,
       COUNT(*) AS txns,
       SUM(is_fraud) AS fraud,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions
GROUP BY month
ORDER BY month;

-- Q6: Fraud by merchant category
SELECT merchant_category, COUNT(*) AS txns, SUM(is_fraud) AS fraud,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions
GROUP BY merchant_category
ORDER BY fraud_rate_pct DESC;

-- Q7: Top 10 customers by fraud transactions
SELECT c.customer_id, c.home_city, c.occupation,
       COUNT(*) AS fraud_txns,
       ROUND(SUM(t.amount), 0) AS fraud_amount
FROM transactions t
JOIN customers c ON c.customer_id = t.customer_id
WHERE t.is_fraud = 1
GROUP BY c.customer_id, c.home_city, c.occupation
ORDER BY fraud_txns DESC, fraud_amount DESC
LIMIT 10;

-- Q8: Risk level vs actual fraud (how accurate is the scoring?)
SELECT risk_level,
       COUNT(*) AS txns,
       SUM(is_fraud) AS actual_fraud,
       ROUND(100.0 * SUM(is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM v_txn_risk
GROUP BY risk_level
ORDER BY fraud_rate_pct DESC;

-- Q9: Fraud rate by age band
SELECT CASE WHEN c.age < 25 THEN '18-24'
            WHEN c.age < 40 THEN '25-39'
            WHEN c.age < 60 THEN '40-59'
            ELSE '60+' END AS age_band,
       COUNT(*) AS txns,
       SUM(t.is_fraud) AS fraud,
       ROUND(100.0 * SUM(t.is_fraud) / COUNT(*), 2) AS fraud_rate_pct
FROM transactions t
JOIN customers c ON t.customer_id = c.customer_id
GROUP BY age_band
ORDER BY age_band;

-- Q10: Same customer, same day, 2+ transactions (rapid-fire pattern)
SELECT customer_id,
       DATE(txn_datetime) AS day,
       COUNT(*) AS txns_in_day,
       SUM(is_fraud) AS fraud,
       CASE WHEN SUM(is_fraud) >= 1 THEN 'Fraud' ELSE 'No Fraud' END AS fraud_status
FROM transactions
GROUP BY customer_id, DATE(txn_datetime)
HAVING COUNT(*) >= 2
ORDER BY txns_in_day DESC, fraud DESC
LIMIT 20;
```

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
 
