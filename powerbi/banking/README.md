# Banking KPIs

One row per calendar day and branch, including weekends. Income fields are daily accruals. Balance fields are daily closing stocks. Use a complete branch-by-day panel in one currency. Rates use a fixed 365-day management convention. Snapshot measures select the latest visible date.

## Run in Power BI Desktop

Import [BankDay.csv](BankDay.csv) with the table name `BankDay`. Use numeric types for amounts and counts, Date for daily or weekly dates, and text for monthly period keys and categories. In DAX Query View, run [measures.dax](measures.dax). Compare the unfiltered row with the expected totals below. Use the query view’s model update action to persist the measures and format percentage measures as percentages. Ratios return blank when their denominator is zero.

## Synthetic example results

| Measure | Business use | Expected | Unit |
| --- | --- | ---: | --- |
| Net interest income | Evaluate the spread contribution in currency. | 180 | Currency |
| Net interest margin | Annualized net interest income over average daily earning assets. | 9.00% | Percent |
| Earning asset yield | Monitor annualized interest income yield. | 13.00% | Percent |
| Interest expense to earning assets | Measure annualized funding expense relative to earning assets. | 4.00% | Percent |
| Loan to deposit ratio | Review balance sheet funding at period end. | 80.00% | Percent |
| 90 plus days past due loan share | Monitor outstanding principal at least 90 days past due at period end. | 2.50% | Percent |
| Net charge offs | Track credit write-offs after recoveries. | 35 | Currency |
| Net charge off rate | Annualize net charge-offs against average daily loans. | 2.06% | Percent |

Banking terminology follows the [FDIC Quarterly Banking Profile glossary](https://www.fdic.gov/quarterly-banking-profile/quarterly-banking-profile-first-quarter-2026.pdf).
