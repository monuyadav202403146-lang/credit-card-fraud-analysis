# Power BI Dashboard: Fraud Transaction Analysis

Step-by-step guide to build the dashboard from `transactions_enriched.csv`. Takes about 30–40 minutes.

## 1. Load the data
1. Power BI Desktop → **Get data → Text/CSV** → select `transactions_enriched.csv` → **Transform Data**.
2. In Power Query set types: `txn_datetime` = Date/Time, `amount` and `cust_avg_amount` = Decimal, `is_fraud`, `is_international`, `new_device`, `txn_hour`, `risk_score` = Whole number. → **Close & Apply**.
3. (Optional) Import `monthly_trend.csv`, `geo_summary.csv` and `kpis.csv`. Not needed, because every number below is calculated by DAX from the main table.
4. **View → Themes → Browse for themes** → select `fraud_theme.json` for the same colors as the web dashboard.

## 2. Calculated columns
Table `transactions_enriched` → **New column**:

```DAX
Month = FORMAT ( transactions_enriched[txn_datetime], "MMM" )
Month No = MONTH ( transactions_enriched[txn_datetime] )
International = IF ( transactions_enriched[is_international] = 1, "International", "Domestic" )
New Device = IF ( transactions_enriched[new_device] = 1, "New device", "Known device" )
Risk Order = SWITCH ( transactions_enriched[risk_level], "High", 1, "Medium", 2, 3 )
```
Then select `Month` → **Column tools → Sort by column → Month No**, and `risk_level` → Sort by `Risk Order`.

## 3. Measures
Create a table for measures: **Home → Enter data** → name it `_Measures`. Then **New measure**:

```DAX
Total Transactions = COUNTROWS ( transactions_enriched )
Total Amount = SUM ( transactions_enriched[amount] )
Fraud Transactions = SUM ( transactions_enriched[is_fraud] )
Fraud Rate % = DIVIDE ( [Fraud Transactions], [Total Transactions] )
Fraud Amount = CALCULATE ( SUM ( transactions_enriched[amount] ), transactions_enriched[is_fraud] = 1 )
High Risk Txns = CALCULATE ( [Total Transactions], transactions_enriched[risk_level] = "High" )
Medium Risk Txns = CALCULATE ( [Total Transactions], transactions_enriched[risk_level] = "Medium" )
Flagged Txns = [High Risk Txns] + [Medium Risk Txns]
Flagged Fraud =
    CALCULATE (
        [Total Transactions],
        transactions_enriched[is_fraud] = 1,
        transactions_enriched[risk_level] IN { "High", "Medium" }
    )
Rule Precision % = DIVIDE ( [Flagged Fraud], [Flagged Txns] )
Rule Recall % = DIVIDE ( [Flagged Fraud], [Fraud Transactions] )
```
Format: `Fraud Rate %`, `Rule Precision %`, `Rule Recall %` → Percentage (1 decimal). `Total Amount`, `Fraud Amount` → Currency (₹, English India).

Check values with no filters applied: 10,000 transactions, 199 fraud, 1.99% fraud rate, 74.6% precision, 73.9% recall. If these match, your model is correct.

## 4. Page layout (16:9)

| Row | Visual | Fields |
|---|---|---|
| 1 | 9 **Card** visuals | Total Transactions, Total Amount, Fraud Transactions, Fraud Rate %, Fraud Amount, High Risk Txns, Medium Risk Txns, Rule Precision %, Rule Recall % |
| 2 left | **Clustered bar chart** | Y: `txn_type`, X: `Fraud Rate %` (sort descending) |
| 2 right | **Clustered bar chart** | Y: `merchant_category`, X: `Fraud Rate %`. Filter: Top 8 by `Fraud Rate %` |
| 3 | **Line and clustered column chart** | X: `Month`, Column: `Total Transactions`, Line: `Fraud Transactions` |
| 4 left | **Clustered column chart** | X: `International`, Y: `Fraud Rate %` |
| 4 centre | **Clustered column chart** | X: `New Device`, Y: `Fraud Rate %` |
| 4 right | **Clustered bar chart** | Y: `risk_level`, X: `Total Transactions` and `Fraud Transactions` |
| 5 | **Column chart** | X: `txn_hour`, Y: `Fraud Rate %`. Add conditional colour: Format → Columns → fx → rules: greater than 8% red |
| 6 left | **Table** | `city`, `country`, `Total Transactions`, `Fraud Transactions`, `Fraud Rate %` (sort by Fraud Rate %) |
| 6 right | **Clustered bar chart** | Y: `occupation` (and a second one for `account_type`), X: `Fraud Rate %` |

Optional **Map** visual: Location = `city`, Size = `Fraud Transactions`, Colour saturation = `Fraud Rate %`.

## 5. Slicers (filters)
Add slicers on the left or top: `txn_datetime` (Between), `country`, `txn_type`, `risk_level`, `account_type`. All visuals update together.

## 6. Finish and publish
- Turn on data labels for the bar charts, add a title text box: "Fraud transaction dashboard".
- Save as `Fraud_Dashboard.pbix`.
- For GitHub: put the `.pbix` in the `dashboard/` folder and add 1–2 screenshots (**File → Export → PDF**, or a PNG screenshot) so people can see it without Power BI.
