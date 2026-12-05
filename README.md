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
## Dashboard
The dashboard gives a quick visual summary of fraud across 10,000 credit card transactions from January to December 2025. At the top, KPI cards show the total transaction count, total amount, fraud count, fraud rate, fraud amount, and the accuracy of the rule-based risk score. Below them, charts break fraud down by transaction type, merchant category and hour of day, so it is easy to see where and when fraud happens most often.

The dashboard also compares international and domestic transactions, and new and known devices, which turn out to be the strongest warning signs. A risk-level chart shows how well the High, Medium and Low scores match actual fraud. City-wise fraud and customer profile sections (occupation and account type) show which locations and customer groups are more exposed.

<img width="1591" height="815" alt="image" src="https://github.com/user-attachments/assets/b4d8a78b-60f0-4d52-9fd8-465be091ba89" />
<img width="1591" height="772" alt="image" src="https://github.com/user-attachments/assets/4dcbfc1e-1206-4a09-a65d-3752980bc034" />
<img width="1306" height="941" alt="image" src="https://github.com/user-attachments/assets/322e4dc3-b1c1-4e3f-acfa-72e4ef2e43e1" />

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
 

 
