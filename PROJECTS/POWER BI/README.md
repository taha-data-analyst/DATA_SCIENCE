# Tesco Customer Retention Dashboard

Power BI analysis of customer churn, repeat purchases, loyalty, promotions, stores, and customer lifetime value.

## Churn definition and correction

The report defines churn rate as distinct churned customers divided by total customers, multiplied by 100. The customer split in the report shows 155 churned (“Yes”) and 145 not churned (“No”), for 300 customers.

`155 / 300 * 100 = 51.6667%`, or **51.67%** to two decimal places. This agrees with the report’s churn split and the Overview KPI.

The separate 17.2% value came from a Task 2 funnel that included `Churn_Rate` alongside customer counts. The rate was treated as a count and divided by the total again. That funnel has been removed from the corrected PBIX. The original PDF still contains an export of the old funnel; re-export it from the corrected PBIX before sharing.

## Other report figures

- Repeat purchase rate: 254 of 300 customers (84.67%).
- Promotion transactions: 51%.
- CLV card: 41.56K (use the report’s documented formula and currency/unit context when presenting this figure).

## Files

- [Power BI report](Power%20BI%20Tesco%20Project.pbix)
- [Original project report PDF](Tesco%20Project-.pdf) — retained for reference; its Task 2 funnel screenshot is outdated and should be replaced with an export from the corrected PBIX.

## Interpretation limits

The source data is a training-project dataset. The dashboard describes those records only; it does not establish that loyalty programs or promotions cause lower churn. Validate the measures and business definitions before generalizing to a real retailer.
