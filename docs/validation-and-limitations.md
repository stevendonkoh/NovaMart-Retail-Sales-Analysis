# Validation and Limitations

## Dataset and record counts

- The original synthetic workbook contains 1,500 rows and 24 columns.
- The cleaned workbook contains 1,484 rows after duplicate removal.
- The SQL data-quality query identifies 14 records with negative revenue. Within that filtered group, all 14 also have negative cost and profit.
- The headline order KPI counts 1,470 distinct order IDs with positive revenue. It is not a count of all cleaned rows.

## KPI definitions

| KPI | Published result | Definition |
|---|---:|---|
| Revenue | GH₵8,912,060.00 | Sum of revenue where `Revenue > 0`. |
| Profit | GH₵2,204,774.32 | Published project KPI result. |
| Units sold | 6,495 | Sum of quantity in the published results. |
| Orders | 1,470 | Distinct order IDs where `Revenue > 0`. |
| Average order value | GH₵6,062.63 | Positive revenue divided by distinct positive-revenue order IDs. |

The SQL script contains the positive-revenue query for total revenue and AOV. The published overall profit and units-sold figures are recorded in the results CSV; the script also contains category-level profit calculations.

## Return-rate definition

The return-rate query counts distinct order IDs marked `Returned = 'Yes'` in each category and divides by all distinct order IDs in that category. It does not apply the positive-revenue filter used by the headline sales KPIs.

The resulting category rates range from 48.52% to 58.93%. These are results from the simulated dataset and do not explain why orders were marked as returned.

## Other checks

The project preparation and SQL checks include:
- Duplicate removal.
- Missing customer names and payment methods.
- Invalid age values above 100.
- Shipping dates earlier than order dates.
- Negative revenue, cost and profit values.
- Validation of headline totals and category-level results.

The repository contains the raw and cleaned workbooks, SQL analysis, results CSV and Power BI report for review. It does not include a cell-by-cell log of spreadsheet transformations or a database import script.

## Limitations

- The data was generated for this portfolio project and does not represent a real company.
- The reporting period is January to December 2025 only.
- No website traffic, leads or sessions are available to calculate a conversion rate.
- Customer concentration is descriptive and does not explain customer behaviour.
- Return rates do not include return reasons.
- Shipping lead-time differences do not identify their causes.
- The results should not be interpreted as evidence about actual Ghanaian retail performance.
