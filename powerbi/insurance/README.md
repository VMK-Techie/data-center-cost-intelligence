# Property and casualty insurance KPIs

One row per calendar month and product in one currency on a consistent net-of-reinsurance basis. Incurred losses and loss adjustment expenses include reserve movement. Earned exposure is in policy-years. Count newly reported claims once, and allocate expirations and renewals to the original expiry cohort after the renewal window closes. Combined ratio excludes policyholder dividends.

## Run in Power BI Desktop

Import [InsuranceMonth.csv](InsuranceMonth.csv) with the table name `InsuranceMonth`. Use numeric types for amounts and counts, Date for daily or weekly dates, and text for monthly period keys and categories. In DAX Query View, run [measures.dax](measures.dax). Compare the unfiltered row with the expected totals below. Use the query view’s model update action to persist the measures and format percentage measures as percentages. Ratios return blank when their denominator is zero.

## Synthetic example results

| Measure | Business use | Expected | Unit |
| --- | --- | ---: | --- |
| Net earned premium | Track premium recognized for coverage provided. | 1500 | Currency |
| Loss and LAE ratio | Compare incurred claims and adjustment costs with earned premium. | 60.00% | Percent |
| Underwriting expense ratio | Monitor underwriting costs relative to net written premium. | 20.00% | Percent |
| Combined ratio | Add loss and LAE ratio to underwriting expense ratio. Both denominators must be available. | 80.00% | Percent |
| Underwriting result | Compare earned premium with period claims and underwriting expenses. | 300 | Currency |
| Claim frequency per 100 policy years | Track newly reported claim volume relative to earned exposure. | 6 | Claims per 100 policy-years |
| Renewal retention | Track the share of eligible expiring policies renewed. | 75.00% | Percent |
| Nonrenewed eligible policies | Size the finalized renewal cohort lost. | 10 | Policies |

The loss and expense denominators follow the [Insurance Information Institute ratio table](https://www.iii.org/table-archive/21061).
