# Data Dictionary

**Table:** `Sales_Data` (Excel Table `tblSales`, range `A4:S190761`)
**Grain:** one row = one SKU sold in one channel and one region on one date
**Volume:** 190,757 rows × 19 columns · 21 Jan 2022 – 31 Dec 2024

## Columns

| # | Field | Type | Description | Origin |
|---|-------|------|-------------|--------|
| 1 | `Date` | Date | Day of the sales record (21-Jan-2022 to 31-Dec-2024) | Source |
| 2 | `Year` | Integer | Calendar year of `Date` | Derived |
| 3 | `Quarter` | Text | Calendar quarter (Q1–Q4) | Derived |
| 4 | `Month No` | Integer | Month number, 1–12 | Derived |
| 5 | `Month` | Text | Month abbreviation (Jan–Dec) | Derived |
| 6 | `SKU` | Text | Product code (30 SKUs). Each SKU maps to exactly one brand, segment and category | Source |
| 7 | `Brand` | Text | Brand owning the SKU (14 brands) | Source |
| 8 | `Segment` | Text | Sub-segment within the category (13 segments) | Source |
| 9 | `Category` | Text | Yogurt, Milk, ReadyMeal, SnackBar, Juice | Source |
| 10 | `Channel` | Text | Retail, E-commerce, Discount | Source |
| 11 | `Region` | Text | PL-Central, PL-North, PL-South | Source |
| 12 | `Pack Type` | Text | Carton, Multipack, Single | Source |
| 13 | `Unit Price` | Decimal | Selling price per unit, source currency (range 1.50 – 9.00) | Source |
| 14 | `Promo Flag` | Integer | `1` = line sold on promotion, `0` = regular | Source |
| 15 | `Delivery Days` | Integer | Days taken to deliver stock (1–5) | Source |
| 16 | `Stock Available` | Integer | Units in stock at the time of the record (≤ 0 = out of stock) | Source |
| 17 | `Delivered Qty` | Integer | Quantity delivered to the point of sale | Source |
| 18 | `Units Sold` | Integer | Units sold on the line (negative = return / adjustment) | Source |
| 19 | `Revenue` | Decimal | `Unit Price × Units Sold` (verified on 100 % of rows) | Source |

## Dimension cardinality

| Dimension | Distinct values |
|-----------|-----------------|
| SKU | 30 |
| Brand | 14 |
| Segment | 13 |
| Category | 5 (Yogurt 11 SKUs · Milk 7 · SnackBar 6 · ReadyMeal 5 · Juice 1) |
| Channel | 3 |
| Region | 3 |
| Pack Type | 3 |

## Sample rows

| Date | SKU | Brand | Category | Channel | Region | Pack | Unit Price | Promo | Units Sold | Revenue |
|------|-----|-------|----------|---------|--------|------|-----------:|------:|-----------:|--------:|
| 2022-01-21 | MI-006 | MiBrand1 | Milk | Retail | PL-Central | Multipack | 2.38 | 0 | 9 | 21.42 |
| 2022-01-21 | MI-006 | MiBrand1 | Milk | Retail | PL-North | Single | 1.55 | 1 | 0 | 0.00 |

## Notes

- Currency is not stated in the source file; monetary values are reported in **source units** (`M` = millions, `K` = thousands).
- SKU, brand and segment identifiers are coded labels (for example `YoBrand4`, `YO-029`, `Milk-Seg3`).
- Named ranges `d_Rev`, `d_Year`, `d_Cat`, … point at each column (rows 5–190761) and are used by every Analysis formula. See [methodology](methodology.md).
