# Financial planning and analysis KPIs

One row per fiscal month and business unit. Use one reporting currency, a frozen approved budget and the last forecast issued before the month began. Expenses and capital purchases are positive outflows. Operating expense excludes cost of revenue and includes operating depreciation.

## Run in Power BI Desktop

Import [FinanceMonth.csv](FinanceMonth.csv) with the table name `FinanceMonth`. Use numeric types for amounts and counts, Date for daily or weekly dates, and text for monthly period keys and categories. In DAX Query View, run [measures.dax](measures.dax). Compare the unfiltered row with the expected totals below. Use the query view’s model update action to persist the measures and format percentage measures as percentages. Ratios return blank when their denominator is zero.

## Synthetic example results

| Measure | Business use | Expected | Unit |
| --- | --- | ---: | --- |
| Revenue variance | Compare actual revenue with approved plan. | 0 | Currency |
| Revenue variance pct | Quantify the revenue gap relative to budget. | 0.00% | Percent |
| Operating expense savings | Positive means spending below budget. | 10 | Currency |
| Gross margin | Track revenue retained after direct costs. | 43.33% | Percent |
| Operating income | Assess operating profitability before interest and tax. | 250 | Currency |
| Operating margin | Compare operating profitability across units. | 16.67% | Percent |
| Free cash flow | Track cash generated after cash purchases of capital assets. | 150 | Currency |
| Revenue forecast WAPE | Sum absolute errors at month × unit before dividing by absolute actual revenue. Opposing misses must both count. | 6.67% | Percent |
