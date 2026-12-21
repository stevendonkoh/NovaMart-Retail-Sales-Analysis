# NovaMart Analysis Findings

## Scope

This project examines 1,500 synthetic retail transactions for the 2025 calendar year. After duplicate removal, the cleaned dataset contains 1,484 rows. All figures below are from the published results file in this repository.

## Overall performance

| Measure | Result |
|---|---:|
| Revenue from positive-revenue transactions | GH₵8,912,060.00 |
| Profit | GH₵2,204,774.32 |
| Units sold | 6,495 |
| Distinct orders with positive revenue | 1,470 |
| Average order value | GH₵6,062.63 |

The 1,484 cleaned rows and 1,470 positive-revenue orders are not interchangeable counts. The results identify 14 negative-revenue transactions.

## Monthly revenue

| Month | Revenue (GH₵) | Month-over-month change |
|---|---:|---:|
| January | 645,534.00 | — |
| February | 486,491.00 | -24.64% |
| March | 976,717.00 | 100.77% |
| April | 944,341.00 | -3.31% |
| May | 831,731.50 | -11.92% |
| June | 522,177.50 | -37.22% |
| July | 929,970.50 | 78.09% |
| August | 884,107.00 | -4.93% |
| September | 761,578.50 | -13.86% |
| October | 570,369.00 | -25.11% |
| November | 789,248.00 | 38.37% |
| December | 569,795.00 | -27.81% |

March recorded the highest monthly revenue, while February recorded the lowest. The month-over-month percentages compare each month with the preceding month in the 2025 results.

## Product and category performance

Electronics generated the highest category revenue at GH₵6,791,055. HP Laptop was the highest-revenue product at GH₵3,665,220, followed by TV 43in at GH₵2,384,210.

The concentration of revenue in Electronics and the leading products is worth considering when reviewing product mix and inventory decisions. The figures alone do not explain the reasons for the concentration.

## Customer and regional performance

Greater Accra recorded the highest regional revenue at GH₵1,681,382.50. The top 10 customers generated GH₵6,804,972.50, equivalent to 76.36% of customer revenue in the results.

This is a concentration measure, not an explanation of why those customers spent more. In a real business, customer retention, acquisition and service data would help investigate the pattern.

## Payment methods

MoMo was the most frequently recorded payment method, with 621 positive-revenue orders. The results also contain 222 orders under an unknown payment-method label. This reflects missing information in the prepared data and should be considered when interpreting the payment distribution.

## Returns

| Category | Return rate | Returned orders | Orders |
|---|---:|---:|---:|
| Home Appliances | 58.93% | 99 | 168 |
| Electronics | 51.79% | 303 | 585 |
| Groceries | 50.00% | 104 | 208 |
| Furniture | 49.72% | 176 | 354 |
| Office Supplies | 48.52% | 82 | 169 |

The return rate is calculated using distinct order IDs marked as returned divided by distinct order IDs in each category. These are high rates in the simulated data; they do not identify the reasons for returns.

## Shipping lead times

Average shipping lead time was calculated by store branch using records marked as having valid order and shipping dates.

| Branch | Average shipping lead time |
|---|---:|
| Takoradi Branch | 3.9 days |
| Tamale Branch | 3.7 days |
| Kumasi Branch | 3.7 days |
| Sunyani Branch | 3.5 days |
| Cape Coast Branch | 3.5 days |
| Accra Branch | 3.4 days |

Takoradi Branch had the longest average lead time among the branches listed. The results do not explain what caused the differences.

## Data-quality findings

The SQL data-quality checks identify 14 records with negative revenue. Within that filtered group, all 14 records also have negative cost and negative profit. These records are included in the cleaned dataset but excluded from the positive-revenue headline calculations.

The preparation process also identified missing customer names and payment methods, invalid age values and shipping dates earlier than order dates. See the [data notes](data-notes.md) for the recorded preparation details.

## Interpretation

These results describe the supplied synthetic transactions only. They are useful for demonstrating how sales, customer, payment, return and shipping questions can be investigated with spreadsheets, SQL and Power BI. They should not be used to make claims about actual Ghanaian retailers or customers.
