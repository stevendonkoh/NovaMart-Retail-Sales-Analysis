# Data Dictionary

## Scope

This document describes the fields referenced by the MySQL analysis script. It is not a complete dictionary for all 24 columns in the workbook. Field types and full source definitions are not listed where they have not been independently documented.

The SQL script reads from the MySQL table `sales`.

## Fields used in the SQL analysis

| Field | Description in this project | Analysis use |
|---|---|---|
| `Order ID` | Order identifier. | Distinct order counts, average order value and return calculations. |
| `Order Date` | Date the order was placed. | Monthly revenue grouping and shipping lead-time calculation. |
| `Ship Date` | Date the order was shipped. | Shipping lead-time calculation. |
| `Customer Name` | Customer name or the unknown label used for missing names. | Customer revenue, customer ranking and concentration. |
| `Customer Type` | Customer type recorded in the dataset. | Revenue and average order value by customer type. |
| `Category` | Product category. | Category revenue, profit margin, discounts and return rates. |
| `Product Name` | Product name. | Product revenue ranking and category-level product ranking. |
| `Quantity` | Quantity recorded for the transaction. | Total units sold and monthly unit totals. |
| `Unit Price` | Recorded unit price. | Selected in data inspection and validity checks. |
| `Discount %` | Discount percentage recorded for the transaction. | Average discount by category. |
| `Revenue` | Revenue value recorded for the transaction. | Revenue totals, AOV, ranking and revenue-band analysis. |
| `Cost` | Cost value recorded for the transaction. | Negative-value data-quality checks. |
| `Profit` | Profit value recorded for the transaction. | Profit and category profit-margin analysis. |
| `Returned` | Return indicator, including the value `Yes`. | Distinct returned-order counts and category return rates. |
| `Date Validity` | Date-validity label used in the prepared data. | Filters shipping lead-time analysis to records marked `Valid`. |
| `Payment Method` | Payment method recorded for the transaction. | Order counts, revenue and AOV by payment method. |
| `Region` | Region associated with the transaction. | Regional revenue comparisons. |
| `Salesperson` | Salesperson recorded for the transaction. | Revenue by salesperson. |
| `Store Branch` | Branch associated with the transaction. | Average shipping lead time by branch. |

## Derived calculations in SQL

The SQL script calculates several measures rather than relying on separate source columns:

- Monthly revenue using `DATE_FORMAT(Order Date, '%Y-%m')`.
- Average order value using positive revenue divided by distinct positive-revenue orders.
- Category profit margin using total profit divided by total revenue.
- Average shipping lead time using `DATEDIFF(Ship Date, Order Date)`.
- Category return rate using distinct returned order IDs divided by distinct order IDs.
- Month-over-month revenue change using `LAG()`.
- Product ranking within category using `ROW_NUMBER()`.

## Notes

The workbook contains 24 columns, but this dictionary covers only the 19 fields referenced in the current SQL script. It does not document every workbook field, data type, allowed value or source-code definition.

Where the prepared data uses an explicit unknown label for missing customer or payment information, that label should not be treated as a known customer or payment category.
