# Autism services and ABA operations KPIs

One row per week, clinic and payer. All hours represent client service hours. Allocate approved hours to weeks once from each authorization and deduplicate overlapping authorizations. Delivered hours include completed authorized services only. Freeze scheduled hours before cancellations, with one mutually exclusive final status per scheduled hour. Assign intake episodes to the week of first service. Goal reviews are distinct goal-review events assessed against individualized care-plan criteria.

## Run in Power BI Desktop

Import [ABAWeek.csv](ABAWeek.csv) with the table name `ABAWeek`. Use numeric types for amounts and counts, Date for daily or weekly dates, and text for monthly period keys and categories. In DAX Query View, run [measures.dax](measures.dax). Compare the unfiltered row with the expected totals below. Use the query view’s model update action to persist the measures and format percentage measures as percentages. Ratios return blank when their denominator is zero.

## Synthetic example results

| Measure | Business use | Expected | Unit |
| --- | --- | ---: | --- |
| Service hours delivered | Monitor completed authorized care volume. | 150 | Hours |
| Authorization utilization | Identify gaps between approved capacity and delivery. | 75.00% | Percent |
| Schedule fulfillment | Track completed hours against the frozen schedule. | 83.33% | Percent |
| Family cancellation share | Review scheduling and access barriers with families. | 7.78% | Percent |
| Provider cancellation share | Identify staffing and continuity issues. | 5.56% | Percent |
| No show share | Review missed visits without advance cancellation. | 3.33% | Percent |
| Mean days to first service | Elapsed calendar days from accepted referral to first completed service among new starts. Open referrals are excluded. | 12 | Days |
| Reviewed goals meeting criterion | Describe reviewed goals meeting their individual criteria. Case mix and review timing limit comparisons across clinics. | 60.00% | Percent |
