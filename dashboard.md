# Looker Studio Dashboard

**Public link:** : https://datastudio.google.com/reporting/bfff4439-7534-4b7b-a4be-79069a128587

## Screenshots

Screenshots are in the `dashboard/` folder:

![Scorecards, trend and breakdowns](dashboard/dashboard_overview.png)

![Filter controls in use](dashboard/dashboard_filters.png)

## What the dashboard contains

| Block | Setting |
|---|---|
| Data source | Google Sheet imported from the dashboard CSV exported by `board_report.ipynb` (section 8) (`order_date` typed as Date, `revenue` as Number) |
| Scorecards (top row) | Total revenue; Number of orders (Count Distinct of `order_id`); Average order value (calculated field `SUM(revenue) / COUNT_DISTINCT(order_id)`) |
| Trend | Time series of revenue by `order_date`, granularity Month |
| Breakdowns | Sorted bar of revenue by branch; sorted bar of revenue by product |
| Controls | Date-range control and a drop-down for `channel`; every chart responds to both |
| Design | Highlight `#8E0000`, accent `#0BA184`, an insight title on each chart, a source text box ("Duka POS system, Jan-Jun 2026") |

Notes for readers: June has 29 days of data, so a monthly June total is slightly understated; Count Distinct of `order_id` is used for orders because one row is one order.
