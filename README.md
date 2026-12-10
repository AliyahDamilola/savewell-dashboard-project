# SaveWell Contributions Dashboard

An Excel data analysis project that turns 200 savings contributions into a dashboard, five findings and two recommendations.

## The problem

SaveWell wants to understand where its savings contributions come from. This dashboard answers four questions:

1. How much has been contributed, and what is the average contribution?
2. Which states and savings plans bring in the most money?
3. How did contributions change month by month from April to September 2026?
4. Which channels and member types contribute the most?

## The data

- **200 contributions** from April to September 2026, from a practice dataset provided on the Cowrywise Data Analysis programme
- **8 columns:** Contribution_ID, Date, State, Savings_Plan, Channel, Member_Type, Duration_Months, Amount_NGN
- **5 states:** Ogun, Ekiti, Oyo, Lagos, Osun
- **4 savings plans:** Fixed Deposit, Group Save, Target Save, Flexi Save
- Checked for blanks and duplicates: none found

## What I did

- Summarised the data with PivotTables (totals by state, savings plan, channel and month)
- Built 4 KPI cards using SUM, COUNTA and AVERAGE formulas
- Built 4 charts: total by state (column), total by savings plan (bar), monthly trend (line) and savings plan share (pie)
- Wrote five findings, two recommendations and two limits on an Insights sheet
- Built everything in WPS Office on a phone, which does not support slicers, so I could not add State and Member_Type slicers

| KPI | Value |
|---|---|
| Total amount contributed | ₦13,545,500 |
| Number of contributions | 200 |
| Average contribution | ₦67,727.50 |
| Average duration | 5.15 months |

## Dashboard

![Dashboard](dashboardd.jpg)

## Key findings

1. **Fixed Deposit drives most of the value.** It brought in ₦8,850,000 of ₦13,545,500 (65.3%) from only 29 of 200 contributions.
2. **Ogun, Ekiti and Oyo carry the value.** Ogun ₦3,852,000, Ekiti ₦3,435,500 and Oyo ₦3,194,500 make up 77.4% of the total. Osun is lowest at ₦1,380,000.
3. **August was the peak month.** August brought in ₦3,275,000 (24.2%), against ₦1.8M to ₦2.1M in April to July. Fixed Deposits made up ₦2,370,000 of it.
4. **Mobile App is the main channel.** It had 95 of 200 contributions (47.5%) and ₦6,455,500. USSD was lowest at ₦2,408,500 (17.8%).
5. **Returning members contribute more.** They made 108 contributions worth ₦8,606,000 (63.5%), with an average of ₦79,685 against ₦53,690 for new members.

## Recommendations

1. Because Fixed Deposit brings 65.3% of all contributions (₦8,850,000 from only 29 contributions), I recommend regular follow-up and retention support for Fixed Deposit savers in Ogun, Ekiti and Oyo, so that SaveWell protects its biggest source of value.
2. Because Osun (₦34,500) and Lagos (₦46,764) have the lowest average contributions, and Group Save averages ₦47,558 against ₦28,865 for Target Save and ₦15,125 for Flexi Save, I recommend promoting Group Save in those two states, so that the average contribution per saver rises.

Other actions:

- Find out what drove August and repeat it if it was intentional.
- Keep improving the Mobile App and add in-app savings prompts.
- Follow up new members after their first contribution to turn them into repeat savers.

## Limits

1. The data has no member ID or customer details, so I cannot tell how many distinct savers contribute or why they behave as they do.
2. The data covers only six months and 200 records, so one-off spikes like August cannot be separated from real trends.

## Files

- [Excel workbook](project.xlsx)
- [Dashboard PDF](dashboardd.PDF)
