<div align="center">

# Sales Performance Dashboard
### FMCG Food & Beverage Portfolio · January 2022 – December 2024

An interactive, fully formula-driven Excel analytics solution that turns **190,757 transaction-level sales lines** into a one-page management dashboard covering revenue, growth, seasonality, portfolio mix, brand and SKU rankings, promotion effectiveness and supply-chain health.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-Validation-3776AB?logo=python&logoColor=white)
![Rows](https://img.shields.io/badge/Records-190%2C757-1F3864)
![Formulas](https://img.shields.io/badge/Live%20formulas-580-2E75B6)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

![Dashboard overview](assets/images/dashboard_overview.png)

</div>

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Context and Objectives](#2-business-context-and-objectives)
3. [Key Results at a Glance](#3-key-results-at-a-glance)
4. [Dashboard Walkthrough](#4-dashboard-walkthrough)
5. [Key Insights](#5-key-insights)
6. [Data Overview](#6-data-overview)
7. [Solution Architecture](#7-solution-architecture)
8. [KPI Definitions](#8-kpi-definitions)
9. [Data Quality and Assumptions](#9-data-quality-and-assumptions)
10. [How to Use the Dashboard](#10-how-to-use-the-dashboard)
11. [Reproducibility and Validation](#11-reproducibility-and-validation)
12. [Repository Structure](#12-repository-structure)
13. [Limitations and Suggested Next Steps](#13-limitations-and-suggested-next-steps)
14. [Skills Demonstrated](#14-skills-demonstrated)
15. [Author](#15-author) · [License](#16-license)

---

## 1. Executive Summary

The portfolio generated **19.95 M** in revenue from **3.80 M units** across **30 SKUs and 14 brands** over three years.

- **Yogurt is the engine** of the portfolio: 41.2 % of revenue, more than double the next category (Milk, 20.5 %).
- **Growth has stalled.** After a range-launch year (2022) that inflates the +166 % jump in 2023, revenue is **−1.0 %** in 2024. On a like-for-like basis (May–Dec, when all 30 SKUs were live in both years) the decline is **−7.3 %**, and all eight months are below the same month of 2023.
- **Promotions work on volume.** Promoted lines are only 14.9 % of sales lines yet generate 25.6 % of revenue, selling **95 % more units per line** (34.1 vs 17.4) at essentially the same unit price.
- **Demand is seasonal.** Revenue peaks in summer (July is 1.25× the average month over the full period).
- **Risk is well diversified** across regions, channels and pack types (each ≈ 33 %), and operations are stable: 2.0 % out-of-stock lines and a 3.0-day average delivery time.

> The workbook is built so that clients can **change the year selector and every KPI, chart and insight sentence updates automatically.**

## 2. Business Context and Objectives

A consumer-goods manufacturer needs a single, trustworthy view of its sales performance across categories, brands, channels and regions. This project answers the questions a commercial or finance leadership team typically asks:

| Question | Where it is answered |
|----------|----------------------|
| How big is the business and how fast is it growing? | KPI cards, revenue trend chart |
| Is growth real, or driven by range expansion? | Growth cards, like-for-like note, category-by-year chart |
| When does demand peak? | Seasonality chart and index |
| Which categories, brands and SKUs matter most? | Portfolio mix and ranking charts |
| Do promotions pay off in volume? | Promotion KPIs and promo vs non-promo chart |
| Is the supply chain keeping up? | Out-of-stock rate, delivery days, sell-through |
| Can I trust the numbers? | Overview sheet, data checks, validation script |

## 3. Key Results at a Glance

Full period (Jan 2022 – Dec 2024), year selector = *All*.

| Metric | Value | | Metric | Value |
|--------|------:|-|--------|------:|
| **Total revenue** | **19.95 M** | | **Promo revenue share** | **25.6 %** |
| Units sold (net of returns) | 3.80 M | | Promo uplift (units / line) | +95 % |
| Avg price per unit | 5.25 | | Out-of-stock rate | 2.0 % |
| Sales lines | 190,757 | | Sell-through | 11.1 % |
| Avg monthly revenue | 554 K | | Avg delivery days | 3.0 |
| Revenue per sales line | 104.59 | | Returns / adjustments | −242.77 (3 lines) |
| Active SKUs / brands | 30 / 14 | | Growth 2023 → 2024 | −1.0 % |

Annual view:

| Year | Revenue | Units sold | Sales lines | Avg price / unit | YoY growth |
|------|--------:|-----------:|------------:|-----------------:|-----------:|
| 2022 | 3,166,962 | 604,945 | 29,248 | 5.24 | n/a (launch year) |
| 2023 | 8,436,254 | 1,605,008 | 77,549 | 5.26 | +166.4 % |
| 2024 | 8,348,086 | 1,589,871 | 83,960 | 5.25 | −1.0 % |
| **Total** | **19,951,301** | **3,799,824** | **190,757** | **5.25** | |

*Monetary values are in source units; the currency is not stated in the source file.*

## 4. Dashboard Walkthrough

The dashboard is laid out top-to-bottom as a story: *how much → how it moves → what drives it → what to watch.* The full page is available as [one image](assets/images/dashboard_full.png).

### 4.1 Year selector and KPI cards

A dropdown (*All / 2022 / 2023 / 2024*) at the top controls every "selected year" figure. Sixteen KPI cards are arranged in two rows:

- **Row 1 – Scale:** total revenue, units sold, average price per unit, sales lines, average monthly revenue, revenue per line, active SKUs, active brands.
- **Row 2 – Performance and health:** growth 2023 vs 2022, growth 2024 vs 2023, promo revenue share, promo uplift, out-of-stock rate, sell-through, average delivery days, returns / adjustments.

Growth cards use conditional formatting (green positive, red negative) and carry a context line, for example *"Inflated by 2022 range launch"* and *"May–Dec like-for-like: −7.3 %"*.

![KPI cards](assets/images/01_kpi_cards.png)

### 4.2 Revenue trend and seasonality

- **Monthly revenue with 3-month moving average** (Jan-22 → Dec-24) shows the ramp-up through 2022–23 and the plateau/softening in 2024.
- **Seasonality by month of year** overlays 2022, 2023 and 2024 to compare the shape of each year.

![Revenue trend and seasonality](assets/images/02_trend_seasonality.png)

### 4.3 Portfolio mix

Revenue by **category** (bar), **region** (donut) and **channel** (donut) for the selected year. Category concentration is clear (Yogurt), while region and channel are evenly split.

![Portfolio mix](assets/images/03_portfolio_mix.png)

### 4.4 Brand and SKU rankings

- **Brand ranking** – all 14 brands sorted by revenue, top three highlighted.
- **Top 10 SKUs** – the best-selling products, labelled `SKU · Brand`.

Rankings are formula-driven (`LARGE` + `INDEX/MATCH` with a tie-break key), so they re-sort when the year changes.

![Brand and SKU rankings](assets/images/04_brand_sku_rankings.png)

### 4.5 Promotion, packaging and category growth

- **Average units per line: promo vs non-promo** – quantifies the promotion volume effect.
- **Revenue by pack type** – Carton, Multipack, Single.
- **Category revenue by year** – shows which categories grew or shrank 2023 → 2024.

![Promotion, packaging and category growth](assets/images/05_promo_pack_category.png)

### 4.6 Key insights and notes

Seven narrative sentences generated by formulas from the Analysis sheet (they update with the selector), plus three highlighted notes on growth context, like-for-like trend and data quality.

![Key insights](assets/images/06_insights_notes.png)

## 5. Key Insights

### Portfolio and concentration

| Finding | Evidence |
|---------|----------|
| Yogurt dominates | 8.23 M, **41.2 %** of revenue; Milk 20.5 %, ReadyMeal 17.9 %, SnackBar 17.1 %, Juice 3.3 % |
| Brand leadership is spread but top-heavy | Top brand **SnBrand2 = 14.3 %**; top three brands (SnBrand2, YoBrand4, YoBrand3) = **37.3 %**; top four = 47.4 % |
| Best-selling SKU | **YO-029 · YoBrand4**, 0.93 M (4.7 % of revenue). Top 10 SKUs = 41.0 % of revenue; 6 of them are Yogurt |
| No concentration risk by geography, channel or pack | Region 33.2 / 33.4 / 33.4 %; channel 33.3 / 33.4 / 33.4 %; pack type 33.3 / 33.3 / 33.5 % |

### Growth

| Finding | Evidence |
|---------|----------|
| 2023's +166 % is a range effect | Active SKUs grew from 2 (Jan-22) to 20 (Dec-22); all 30 live from May-23 |
| 2024 is flat overall, but weakening through the year | 2024 vs 2023: **−1.0 %**. Jan–Apr was +13.9 %, then **May–Dec −7.3 %** with all eight months below 2023 |
| Category trend 2024 vs 2023 (full year) | Yogurt **+1.8 %**, Milk −0.8 %, SnackBar −1.1 %, ReadyMeal −5.5 %, Juice **−11.8 %** |
| Where the May–Dec decline is concentrated* | Milk −13.3 %, SnackBar −12.1 %, Juice −6.4 %, ReadyMeal −3.7 %, Yogurt −2.6 % |

\* *Supplementary calculation from the validation work (same May–Dec like-for-like window as the dashboard note); not shown on the dashboard itself.*

### Seasonality

- Pooled over the full period, **July is the peak (1.25× the average month)** and January the low (0.70×). Q2 + Q3 deliver 55.9 % of revenue.
- Because the pooled index includes the 2022–23 ramp-up, it exaggerates the early-year trough. Selecting **2024** shows a flatter profile: peaks of ≈ 1.15× in May and July and a low of ≈ 0.83× in November.

### Promotions

- 14.9 % of lines are on promotion and deliver **25.6 % of revenue**.
- Promoted lines sell **34.1 vs 17.4 units per line (+95 %)**, while the average unit price is virtually identical (≈ 5.27 vs ≈ 5.25), so the effect is **volume-driven, not price-driven**.
- This is an association across lines, not a controlled test, and without cost data the profitability of promotions cannot be assessed.

### Operations

- **Out-of-stock rate 2.0 %** (3,863 lines with stock ≤ 0), stable across years (2.0 % / 2.0 % / 2.1 %).
- **Delivery time averages 3.0 days**, evenly spread across 1–5 days.
- **Sell-through is 11.1 %** (units sold ÷ delivered quantity). Delivered quantity is about nine times units sold, so this should be read as a relative indicator until the definition of `Delivered Qty` is confirmed with the data owner.
- **Returns / adjustments are immaterial:** 3 lines, net −242.77.

## 6. Data Overview

| Attribute | Detail |
|-----------|--------|
| Source | `Sales_Dataset_1.xlsx` → *Cleaned_dataset* sheet |
| Period | 21 Jan 2022 – 31 Dec 2024 |
| Grain | One row = one SKU × channel × region × date |
| Size | 190,757 rows × 19 columns |
| Dimensions | 30 SKUs · 14 brands · 13 segments · 5 categories · 3 channels · 3 regions · 3 pack types |
| Measures | Unit price, units sold, revenue, delivered quantity, stock available, delivery days, promo flag |

Brand, segment and SKU identifiers are coded labels (for example `YoBrand4`, `YO-029`). The complete field list with types and derivations is in the **[Data Dictionary](docs/data_dictionary.md)**.

## 7. Solution Architecture

The workbook follows a three-layer design that separates data, calculation and presentation:

```mermaid
flowchart LR
    A[Sales_Data<br/>table tblSales<br/>190,757 rows] -->|21 named ranges| B[Analysis<br/>13 formula sections]
    S[Year selector<br/>Dashboard!D5] --> B
    B --> C[Dashboard<br/>16 KPI cards · 10 charts · dynamic insights]
    O[Overview<br/>dictionary · KPI definitions · assumptions]
```

| Sheet | Layer | Purpose |
|-------|-------|---------|
| `Overview` | Documentation | Data dictionary, KPI definitions, preparation steps and assumptions |
| `Sales_Data` | Data | Cleaned transaction table (`tblSales`) with header filters |
| `Analysis` | Calculation | 13 sections of `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `INDEX/MATCH`, `LARGE` formulas that feed every dashboard element |
| `Dashboard` | Presentation | KPI cards, 10 charts, year selector, auto-generated insight text |

**Engineering highlights**

- **580 live formulas, zero hard-coded results.** Every figure traces back to `Sales_Data`.
- **Named ranges** (`d_Rev`, `d_Year`, `d_Cat`, …) make formulas readable and maintainable.
- **Single selector driving the entire page** through `sel_Year` and `crit_Year` (*All* → criterion `">0"`).
- **Seven static pivot tables replaced** with formula-driven tables, so nothing goes stale when data changes.
- **Compatibility:** only classic Excel functions are used (no dynamic-array functions), so the file works across Excel versions and in LibreOffice.

Details are in **[Methodology & Architecture](docs/methodology.md)**.

## 8. KPI Definitions

| KPI | Definition |
|-----|------------|
| Total revenue | Sum of `Revenue` for the selected period |
| Avg price / unit | Total revenue ÷ total units sold (volume-weighted) |
| Avg monthly revenue | Total revenue ÷ months with sales in the selection |
| Revenue per line | Total revenue ÷ number of sales lines |
| Active SKUs / brands | SKUs / brands with revenue > 0 |
| Growth YoY | Revenue of the year ÷ revenue of the previous year − 1 (full calendar years) |
| Promo revenue share | Revenue on `Promo Flag = 1` lines ÷ total revenue |
| Promo uplift | Avg units per promo line ÷ avg units per non-promo line − 1 |
| Out-of-stock rate | Lines with `Stock Available ≤ 0` ÷ total lines |
| Sell-through | Units sold ÷ delivered quantity |
| Seasonality index | Revenue of a month ÷ average monthly revenue of the selection |
| Returns / adjustments | Revenue on lines with negative `Units Sold` |

The full list with Excel formula patterns and interpretation notes is in **[KPI Definitions](docs/kpi_definitions.md)**.

## 9. Data Quality and Assumptions

| Check | Result |
|-------|--------|
| Missing values | None |
| Duplicate lines (date × SKU × channel × region) | None |
| `Revenue = Unit Price × Units Sold` | Verified on 100 % of rows |
| SKU maps to one brand, segment and category | Yes |
| Negative units / stock | 3 lines (net −242.77); retained so revenue reconciles to source |
| Zero stock and zero sales | 3,860 lines (2.0 %); retained and measured via the out-of-stock rate |

**Assumptions to be aware of**

1. Currency is not stated in the source; values are in source units (`M` = millions, `K` = thousands).
2. 2022 is a range-launch year. Prefer the May–Dec like-for-like view when comparing 2023 and 2024.
3. Unit price is practically the same for promo and non-promo lines, so the promotion effect is a volume effect.
4. No cost, margin or customer data is available; the analysis covers revenue and operations only.

## 10. How to Use the Dashboard

1. Download **[`dashboard/Sales_Analytics_Dashboard.xlsx`](dashboard/Sales_Analytics_Dashboard.xlsx)** (≈ 19 MB).
2. Open it in **Microsoft Excel** (desktop recommended; the file contains ~190 k rows and 580 formulas, so allow a few seconds to load).
3. Go to the **Dashboard** sheet and choose *All, 2022, 2023* or *2024* in the yellow selector cell (`D5`).
4. Read the KPI cards, charts and the **Key Insights & Notes** panel, which update automatically.
5. Use the **Overview** sheet for definitions and the **Analysis** sheet to trace any figure; use the header filters on **Sales_Data** to slice the raw lines.

> Please do not overwrite cells on the *Analysis* sheet; they feed the dashboard.

## 11. Reproducibility and Validation

An independent Python script re-computes 19 headline KPIs directly from the raw table and compares them with the values calculated by the Excel formulas, then repeats the data-quality checks.

```bash
pip install -r scripts/requirements.txt
python scripts/validate_workbook.py
```

Expected output (abridged):

```text
== Data-quality checks ==
  [PASS] No missing values  (0 nulls)
  [PASS] No duplicate lines (date x SKU x channel x region)  (0 duplicates)
  [PASS] Revenue = Unit Price x Units Sold on every row
  ...
== KPI reconciliation: pandas vs Excel formulas (year selector = 'All') ==
  Total revenue                          19,951,300.5800   19,951,300.5800  PASS
  Promo uplift                                    0.9530            0.9530  PASS
  Growth 2024 vs 2023                            -0.0105           -0.0105  PASS
All checks passed.
```

## 12. Repository Structure

```text
sales-analytics-dashboard/
├── README.md                          # Project documentation (this file)
├── LICENSE                            # MIT licence
├── .gitignore
├── .gitattributes                     # Marks .xlsx as binary
│
├── dashboard/
│   └── Sales_Analytics_Dashboard.xlsx # Final deliverable: 4 sheets, 10 charts, 580 formulas
│
├── assets/
│   └── images/                        # Dashboard screenshots used in this README
│       ├── dashboard_overview.png
│       ├── dashboard_full.png
│       └── 01_… to 06_… section images
│
├── docs/
│   ├── data_dictionary.md             # Fields, types, cardinality, sample rows
│   ├── kpi_definitions.md             # KPI logic, formula patterns, interpretation notes
│   └── methodology.md                 # Preparation, QA checks, architecture, assumptions
│
└── scripts/
    ├── validate_workbook.py           # Independent KPI and data-quality audit
    └── requirements.txt
```

## 13. Limitations and Suggested Next Steps

**Limitations**

- Revenue and operations only: no cost, margin, customer or competitor data.
- Currency unspecified; the meaning of `Delivered Qty` should be confirmed before relying on sell-through.
- Promotion uplift is observational, not causal.
- Region, channel and pack-type shares are nearly identical (≈ 33 % each), so they offer limited differentiation in this dataset.

**Suggested next steps** (analyst recommendations, to be validated with the business)

1. **Investigate the 2024 slowdown** from May onward, starting with Milk and SnackBar, where the like-for-like decline is steepest.
2. **Review the Juice category** (3.3 % of revenue, single SKU, −11.8 % in 2024) for a keep / fix / exit decision.
3. **Test promotions in a controlled way** (matched SKUs, before / after) and add cost data to measure incremental margin, not only incremental volume.
4. **Plan capacity and stock for the summer peak** (May–August).
5. **Extend the model** with a Power BI version, margin analysis or a forecast once cost data and a longer history are available.

## 14. Skills Demonstrated

`Excel dashboard design` · `KPI framework design` · `Advanced formulas (SUMIFS, COUNTIFS, AVERAGEIFS, INDEX/MATCH, LARGE)` · `Named ranges and data modelling` · `Data cleaning and validation` · `Time-series and seasonality analysis` · `Promotion analysis` · `Data storytelling` · `Python (pandas) for independent validation` · `Technical documentation`

## 15. Author

**Ankit Pal** · Data Analyst
Python · SQL · Excel · Power BI

- LinkedIn: *add link*
- Email: *add address*
- Portfolio / GitHub: *add link*

## 16. License

Released under the [MIT License](LICENSE). Data identifiers in this repository are coded labels; please confirm you have the right to share the underlying dataset before redistributing it.
