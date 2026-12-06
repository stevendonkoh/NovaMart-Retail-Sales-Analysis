# Final Validation and Limitations Review

## Project scope

NovaMart is a fictional retail-sales analysis project using 1,500 source transactions across 24 columns. The cleaned dataset contains 1,484 records after duplicate removal.

The analysis uses spreadsheet cleaning and exploration, MySQL queries, and a Power BI dashboard.

## KPI definitions and recorded results

The published results file records the following headline KPIs:

| KPI | Recorded result | Definition / interpretation |
|---|---:|---|
| Total revenue | GH₵8,912,060.00 | Sum of positive-revenue transactions |
| Total profit | GH₵2,204,774.32 | Sum of profit in the published KPI result |
| Total units sold | 6,495 | Sum of quantity |
| Total orders | 1,470 | Distinct order IDs with positive revenue |
| Average order value | GH₵6,062.63 | Positive revenue divided by distinct positive-revenue orders |

The cleaned dataset contains 1,484 records, while the headline order KPI is 1,470. The published results also identify 14 negative-revenue transactions. This distinction should be retained when explaining why the cleaned row count and the KPI order count differ.

## Findings supported by the results file

- Electronics is the highest-revenue category (GH₵6,791,055).
- HP Laptop is the highest-revenue product (GH₵3,665,220).
- Greater Accra is the highest-revenue region (GH₵1,681,382.50).
- MoMo is the most frequently recorded payment method (621 orders).
- The top 10 customers account for 76.36% of customer revenue.
- The category return-rate results range from 48.52% to 58.93%, using distinct order IDs marked as returned divided by distinct order IDs in each category.

## Validation notes

The SQL analysis includes checks for negative revenue, cost and profit; shipping-date validity; order and revenue aggregation; category and product rankings; payment-method usage; and category return rates.

The published CSV provides a traceable set of result values. The dashboard KPI values should be checked against those definitions when presenting the report. In particular, explain that the 1,470-order KPI is based on positive-revenue orders, not simply the 1,484 cleaned rows.

## Scope limitations and interpretation

- **Conversion rate:** The available transaction dataset does not contain website visits, leads, sessions or another eligible conversion denominator. A meaningful conversion rate cannot be calculated from these records alone. This is a dataset limitation, not a missing calculation.
- **Returns:** The SQL return-rate calculation uses distinct order IDs flagged as returned. The resulting percentages are high and should be described as observed dataset rates, not as proof of a particular operational cause.
- **Customer concentration:** The top-10 customer share is descriptive. It does not establish why those customers spend more.
- **Fictional business:** NovaMart is a fictional business scenario. Recommendations are analytical suggestions, not claims about a real company's operations.
- **Data publication:** Before public submission, confirm that the source dataset and any derived files are authorized for public redistribution.

## Reviewer handoff

A reviewer can use the repository's SQL file to inspect the analysis queries, the results CSV to review reported outputs, the cleaned workbook to inspect prepared data, and the Power BI file/PDF/image to review the dashboard.