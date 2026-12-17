# KPI Definitions

All KPIs are live Excel formulas on the **Analysis** sheet and respond to the year selector on the Dashboard (`Dashboard!D5`: *All, 2022, 2023, 2024*), except where noted. Values below are for the full period (*All*).

## Headline KPIs

| KPI | Definition | Excel pattern (Analysis sheet) | Value |
|-----|------------|--------------------------------|------:|
| Total revenue | Sum of `Revenue` for the selection | `=SUMIFS(d_Rev, d_Year, crit_Year)` | 19,951,300.58 |
| Units sold | Sum of `Units Sold`, net of returns | `=SUMIFS(d_Units, d_Year, crit_Year)` | 3,799,824 |
| Avg price / unit | Total revenue ÷ total units (volume-weighted) | `=C200/C201` | 5.25 |
| Sales lines | Count of rows (date × SKU × channel × region) | `=COUNTIFS(d_Year, crit_Year)` | 190,757 |
| Avg monthly revenue | Total revenue ÷ months with sales in the selection | `=C200/C31` | 554,203 |
| Revenue per line | Total revenue ÷ sales lines | `=C200/C202` | 104.59 |
| Active SKUs / brands | SKUs / brands with revenue > 0 in the selection | `=COUNTIF(rev_range, ">0")` | 30 / 14 |

## Growth KPIs

| KPI | Definition | Value |
|-----|------------|------:|
| Growth 2023 vs 2022 | Revenue of the year ÷ revenue of the previous year − 1 (full calendar years). Independent of the selector | +166.4 % |
| Growth 2024 vs 2023 | As above | −1.0 % |
| May–Dec like-for-like (dashboard note) | Same eight months in both years, when all 30 SKUs were live | −7.3 % |

## Promotion KPIs

| KPI | Definition | Value |
|-----|------------|------:|
| Promo revenue share | Revenue on lines with `Promo Flag = 1` ÷ total revenue | 25.6 % |
| Promo share of lines | Promo lines ÷ all lines | 14.9 % |
| Promo uplift | Avg units per promo line ÷ avg units per non-promo line − 1 | +95.3 % (34.1 vs 17.4) |

## Operational KPIs

| KPI | Definition | Value |
|-----|------------|------:|
| Out-of-stock rate | Lines with `Stock Available ≤ 0` ÷ total lines | 2.0 % (3,863 lines) |
| Sell-through | Units sold ÷ delivered quantity | 11.1 % |
| Avg delivery days | Mean of `Delivery Days` | 3.0 |
| Returns / adjustments | Revenue on lines with negative `Units Sold` | −242.77 (3 lines) |

## Analytical measure

| Measure | Definition |
|---------|------------|
| Seasonality index | Revenue of a calendar month ÷ average monthly revenue of the selection (`=G16/AVERAGE($G$16:$G$27)`) |
| 3-month moving average | `=AVERAGE(C35:C37)` over the monthly revenue series (Analysis section 3) |

## Interpretation notes

- **Growth 2023 vs 2022** reflects the range launch (2 SKUs live in Jan-22, 20 by Dec-22, all 30 from May-23), not like-for-like demand.
- **Promo uplift** compares average line volumes. It is an association in this data, not a controlled experiment, and no cost or margin data is available to assess promotion profitability.
- **Sell-through**: `Delivered Qty` is about nine times `Units Sold` across the dataset. Treat the metric as a relative indicator until the exact meaning of `Delivered Qty` (shipment vs. cumulative stock) is confirmed.
- **Out-of-stock lines** (3,863) = 3,860 lines with zero stock and zero sales + 3 lines with negative stock.
- In the *Promotion analysis* table, `Avg Price / Unit` is the simple average of line prices (5.25 non-promo vs 5.27 promo), whereas the headline card uses revenue ÷ units.
