# Methodology & Workbook Architecture

## 1. Source and preparation

| Step | Detail |
|------|--------|
| Source | `Sales_Dataset_1.xlsx`, sheet *Cleaned_dataset* (190,757 rows). The *Sales_2022_2024* sheet held identical rows without `Revenue`, `Year` and `Month`, so it was not duplicated |
| Pivot replacement | Seven static pivot-table sheets of the source were replaced by formula-driven tables on the *Analysis* sheet, so every figure recalculates from `Sales_Data` |
| Derived fields | `Year`, `Quarter`, `Month No`, `Month` derived from `Date`; `Revenue = Unit Price × Units Sold` |
| Structure | Data stored as Excel Table `tblSales`; 21 named ranges expose columns and the year selector |

## 2. Data-quality checks

| Check | Result |
|-------|--------|
| Missing values | None |
| Duplicate lines (date × SKU × channel × region) | None |
| `Revenue = Unit Price × Units Sold` | Holds on 100 % of rows |
| SKU → brand / segment / category | One-to-one |
| Negative `Units Sold` / stock / delivered qty | 3 lines (net −242.77). Kept so revenue reconciles to the source |
| Zero stock and zero sales | 3,860 lines (2.0 %). Kept and measured through the out-of-stock rate |

All checks are reproducible with [`scripts/validate_workbook.py`](../scripts/validate_workbook.py).

## 3. Workbook architecture

| Sheet | Role | Notes |
|-------|------|-------|
| **Overview** | Documentation | Data dictionary, KPI definitions, preparation notes and assumptions |
| **Sales_Data** | Data layer | Table `tblSales`, 190,757 rows, header filters enabled |
| **Analysis** | Calculation layer | 13 formula-driven sections feeding every dashboard element |
| **Dashboard** | Presentation layer | 16 KPI cards, 10 charts, year selector, auto-generated insight text |

```mermaid
flowchart LR
    A[Sales_Data<br/>table tblSales] -->|named ranges d_*| B[Analysis<br/>SUMIFS / COUNTIFS / INDEX-MATCH]
    S[Dashboard!D5<br/>year selector] -->|sel_Year / crit_Year| B
    B --> C[Dashboard<br/>KPI cards · charts · insight text]
```

### Analysis sheet sections

1. Annual summary (independent of selector)
2. Revenue by month of year + seasonality index
3. Monthly series with 3-month moving average
4. Category performance
5. Category revenue by year
6. Region performance
7. Channel performance
8. Pack-type performance
9. Brand performance and ranking
10. SKU performance and Top 10
11. Promotion analysis
12. Headline and operational KPIs
13. Highlights feeding the dashboard narrative

### Design decisions

- **Formulas, not hard-coded values.** Every number traces to `Sales_Data` through `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `INDEX/MATCH` and `LARGE`.
- **Named ranges** (`d_Rev`, `d_Year`, `d_Cat`, …) keep formulas readable and robust to table growth.
- **One selector, many views.** `Dashboard!D5` sets `sel_Year`; `crit_Year` converts *All* into the criterion `">0"`, so the same formulas serve single-year and full-period views.
- **Dynamic narrative.** Insight sentences on the Dashboard are text formulas, so they update with the selector.
- **Excel-2007-compatible functions only**, so the file works in any modern Excel version and in LibreOffice.
- **Ranking with tie-break.** Brand and SKU rankings use a rank key so ties cannot break the charts.

## 4. Assumptions and limitations

- Currency is not stated in the source; values are in source units.
- 2022 is a range-launch year, so full-year comparisons involving 2022 are not like-for-like. Use the May–Dec view for 2023 vs 2024.
- The pooled seasonality index (peak Jul at 1.25×, trough Jan at 0.70×) includes the 2022–23 ramp-up. Selecting *2024* on the dashboard gives a flatter profile (peak ≈ 1.15× in May and Jul, trough ≈ 0.83× in Nov).
- Revenue is analysed at transaction level; no cost, margin or customer data is available, so profitability is out of scope.
- Region, channel and pack-type revenue are almost perfectly balanced (each ≈ 33 %), so these dimensions give little differentiation in this dataset.
