# PhonePe Pulse Data Visualization and Exploration
**Submitted by:** Chinmay Lokhande

Interactive Tableau dashboard on PhonePe Pulse data (2018 to 2022).

**Live dashboard:**https://public.tableau.com/app/profile/chinmay.lokhande/viz/Book1_17985524696330/OverviewDashboard?publish=yes)

## Features
- India state map
- 10 selectable metrics: transaction value, transaction count, registered users, average transaction value, transactions per user, value per user, YoY value growth, YoY count growth, value CAGR, national share
- Year and quarter selection
- KPI cards, top 10 states, trend, payment categories and phone brands
- District drill-down: click a state on the map to see its districts by transaction value

## Data
`phonepe_all_data.csv` was prepared from the provided PhonePe Pulse files. District transaction and user files were merged; category and brand rows were stacked and marked by the `Data Type` column. The "top" files were left out because rankings come from the district data.

Source: PhonePe Pulse.

## Key insights
- Transaction value rose 86% in 2022 over 2021.
- Telangana, Maharashtra and Karnataka held about 37.5% of value in Q4 2022.
- Peer-to-peer payments were 77% of value in Q4 2022.
- Merchant payments were 55% of transaction count in Q4 2022.
- Average transaction value fell about 10% from Q4 2021 to Q4 2022.
- Xiaomi, Vivo and Samsung led phone brands in Q1 2022.

## Limitations
- Transaction value is money moved, not PhonePe's revenue.
- Data ends at Q4 2022; brand data ends at Q1 2022.
- Registered users are cumulative.

## How to open
Open the `.twbx` file in Tableau Public, or use the live link above.
