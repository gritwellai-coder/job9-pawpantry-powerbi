# Paws & Pantry – Power BI Sales Dashboard (Practice Case Study)

> **Practice case study.** Paws & Pantry Pet Supplies and its data are fictional (synthetic data), created to practise a realistic Upwork-style client job.

**Client brief:** A pet supply business with three shops in Ireland (Dublin, Cork, Galway) wanted a Power BI dashboard to replace monthly spreadsheet checks, answering:
1. What were total sales, orders and average order value for January–June 2026?
2. Are we growing month by month?
3. How does each shop compare?
4. Which categories and products sell the most?

…with filters by shop and category.

![Dashboard](images/dashboard.png)

## Tools
Power BI Desktop · Power Query · data model (relationship) · DAX measures · Git/GitHub

## Data cleaning (Power Query)
The till export (3,600 rows) had several problems. Every fix is a Power Query step, so next month's file is cleaned the same way automatically.

| Problem | Fix |
|---|---|
| 2 blank rows | Remove Blank Rows |
| Shop names typed 4 ways (`Cork`, `CORK`, `cork`, `Cork `) – 14 values for 3 shops | Trim → Capitalize Each Word |
| 9 till-training orders (shop "TEST", 5–6 January, order IDs 90000–90008, €262.91) | Removed **after confirming with the client** |
| Some prices typed with a `€` sign (text, not numbers) | Replace `€` with nothing |
| Irish dates (day/month/year) | Type set **Using Locale → English (Ireland)**, so dates are read correctly on any PC |

Result: **3,589 order lines, 2,390 orders**. Totals were checked against an independent calculation (€92,694.14, matched to the cent).

## Data model and measures
- **Sales** (one row per product in an order) → **Products** (one row per product), linked on `product_id` (many-to-one, single direction).
- DAX measures:
  - `Total Sales = SUM(Sales[Line Total])` (Line Total = quantity × unit price)
  - `Total Orders = DISTINCTCOUNT(Sales[order_id])` (orders, not order lines)
  - `Avg Order Value = DIVIDE([Total Sales], [Total Orders])`

## Key findings (January–June 2026)
- **€92,694.14** in sales from **2,390 orders**; average order value **€38.78**.
- Sales grew **29%** from January (€13,961) to June (€18,020), but not every month: they fell in **February (−3.8%)** and **April (−15.2%)**.
- **Dublin** is the largest shop (43% of sales). **Galway** is the smallest (25%) but has the **highest average order value (€40.80)**: its customers spend more, but fewer of them come in.
- **Galway's April** (€2,838) was its weakest month by far: −21% on March, with orders down from 102 to 66. It recovered to its best month in May (€4,827).
- **Dog Food** is half of all sales (€47,125, 51%). The **Hill Farm Adult Dog Food 12kg** alone brought in €21,996 (24%), and four of the top 5 products are dog food.

## How to use and update
1. Open `pawpantry-sales-dashboard.pbix` in Power BI Desktop (free).
2. **One-time setup on a new PC:** Home → Transform data ▾ → **Edit parameters** → set **ProjectFolder** to the folder that holds this file (ending with `\`) → OK → Apply changes.
3. **New month:** save the new till export over `data/raw/pawpantry_sales_jan-jun_2026.csv` (same name), then click **Home → Refresh**.
4. Use the **Shop** and **Category** dropdowns at the top to filter every chart. Clicking a bar also filters the other visuals; click it again to clear.

## Repository
```
data/raw/        client's original files (never edited)
images/          dashboard screenshot
pawpantry-sales-dashboard.pbix
```
