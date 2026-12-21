# Project Methodology

## 1. Project approach

I worked through the project in four stages: inspect and prepare the synthetic transaction data, analyse it in MySQL, review the results, and present the main findings in Power BI.

The aim was to understand sales and profitability patterns and explore related customer, payment, product and shipping questions using the data available in the workbook.

## 2. Data preparation

I used Excel and Google Sheets to inspect and prepare the source workbook before importing the cleaned records into MySQL.

The documented preparation steps included:
- Removing duplicate records.
- Standardising text entries, including city and payment-method values.
- Replacing missing customer names and payment methods with explicit unknown labels.
- Reviewing invalid age values above 100.
- Flagging shipping dates earlier than order dates.
- Checking negative revenue, cost and profit values.

The original workbook contained 1,500 rows. After duplicate removal, the cleaned workbook contained 1,484 rows.

## 3. MySQL analysis

The prepared data was loaded into a MySQL table named `sales`. The SQL script is organised around the following questions:

| Analysis area | Questions examined |
|---|---|
| Data checks | Which records have negative revenue, cost or profit? Which records have invalid shipping dates? |
| Overall sales | What are total positive revenue, units sold and average order value? |
| Product and category performance | Which categories and products generate the most revenue and profit? |
| Monthly performance | How does revenue change month to month? |
| Customer analysis | Which customers spend above the average, and what share of revenue comes from the top 10? |
| Customer type | How do revenue and average order value differ by customer type? |
| Regional and salesperson performance | Which regions and salespeople record the most revenue? |
| Discounts and profitability | How do average discounts and profit margins compare by category? |
| Shipping | Which branches have the longest average shipping lead times among records with valid dates? |
| Returns and payments | How do return rates vary by category, and which payment methods are used most often? |
| Product ranking | Which products rank in the top three by revenue within each category? |

### SQL techniques

The script uses:
- `WHERE` to filter records used in a calculation.
- `GROUP BY` and aggregate functions to summarise sales.
- `CASE` expressions to classify revenue bands and conditional counts.
- Subqueries and common table expressions (`WITH`) to calculate comparison values.
- `DATEDIFF()` and `DATE_FORMAT()` for date-based analysis.
- `LAG()` to compare monthly revenue with the previous month.
- `ROW_NUMBER()` to rank products within categories.
- `HAVING` to filter grouped results.

## 4. KPI definitions

The headline revenue and average-order-value calculations include only records where revenue is greater than zero. Total orders counts distinct order IDs within that same filtered group.

Return rate is calculated separately: the query counts distinct order IDs marked as returned within each category and divides by all distinct order IDs in that category. It does not use the positive-revenue filter.

Shipping lead time is calculated as the date difference between shipping and order dates, grouped by branch. The query includes records marked `Date Validity = 'Valid'`.

## 5. Power BI report

I used Power BI to present the headline KPIs and the main sales and logistics comparisons. The report includes revenue, profit, orders and average order value, together with monthly revenue, category and regional performance, payment-method distribution and product performance.

The repository includes the PBIX file, a dashboard image and a PDF export.

## 6. Validation and interpretation

The published results CSV provides a record of the reported values. The SQL script provides the queries behind the analysis, while the raw and cleaned workbooks allow the data preparation to be inspected.

When comparing results, keep the calculation filters in mind. In particular, the 1,484 cleaned rows are not the same measure as the 1,470 distinct positive-revenue orders, and return rates use a different filter from the headline revenue KPIs.

## 7. Limitations

The dataset is synthetic, covers one year and does not represent a real retailer. The analysis is descriptive: it can show patterns in the supplied records but cannot explain their causes or establish real-world business outcomes.

The repository does not include a complete log of every spreadsheet transformation or a MySQL table-creation/import script.
