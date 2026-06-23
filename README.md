# Tableau Executive Dashboard & Data Storytelling

## 1. Business Problem Summary

A retail chain's leadership team wants a single executive dashboard to monitor sales
performance, profitability, customer segments, category performance, shipping
performance, discount impact, and return patterns — and to use it to spot business
opportunities and risks, not just report numbers.

## 2. Dataset Description

`data/dashboard_sales_data.xlsx` contains two sheets:
- **dashboard_sales_data** — 4,200 order-level records (Jan 2024 – Dec 2025) with order
  and ship dates, customer segment, region/state/city, category/sub-category/product,
  ship mode, sales, quantity, discount, profit, a return flag, delivery days, customer
  rating, and campaign channel.
- **data_dictionary** — a reference sheet defining every column.

### Field Review (Task 1)

| Type | Fields |
|---|---|
| **Date fields** | `order_date`, `ship_date` |
| **Geographic fields** | `region`, `state`, `city` |
| **Categorical fields** | `customer_segment`, `category`, `sub_category`, `ship_mode`, `campaign_channel` |
| **Numerical measures** | `sales`, `quantity`, `discount`, `profit`, `delivery_days`, `customer_rating` |
| **Binary/flag fields** | `return_flag` (0/1) |
| **Identifiers (not analytical measures)** | `order_id`, `customer_id`, `product_name` — used for filtering/grouping context, not as chart measures |

**Assumptions documented:** `customer_rating` and `campaign_channel` contain some
missing values in the source data; these records are retained (not dropped) and simply
excluded automatically by Tableau from rating/channel-specific aggregations, consistent
with default Tableau null-handling. `order_id` is one row per order (no multi-line
orders in this dataset), so `COUNTD([order_id])` is used as the order-count basis for
rate-style calculated fields (Return Rate, Average Order Value).

## 3. Tableau Workbook Description

`tableau/executive_dashboard.twbx` is a packaged Tableau workbook containing:
- A live **Hyper extract** (`Data/dashboard_sales_data/dashboard_sales_data.hyper`)
  built directly from the source Excel file, with all 4,200 rows and 20 source columns
  verified and loaded.
- **7 calculated fields** defined in the workbook's data source (see Section 4).
- **11 worksheets**: 7 required analysis views (Sales Trend, Regional Performance,
  Category Profitability, Customer Segment, Shipping Performance, Discount vs Profit,
  Return Analysis) plus 4 KPI card sheets (Total Sales, Total Profit, Profit Margin,
  Return Rate).
- **1 dashboard** ("Executive Sales Dashboard") combining all of the above with filters
  and a filter action (see Sections 5–6).

> **Important note on how this was built:** This workbook was authored by directly
> generating Tableau's `.twb`/`.twbx` XML file format and a real `.hyper` data extract
> (via Tableau's official `tableauhyperapi` Python library), because Tableau Desktop
> itself could not be run interactively in this sandboxed environment. The data layer
> (the Hyper extract — every row, column, and calculated-field formula) is genuine and
> fully verified, including with Tableau's own `tableaudocumentapi` library, which loads
> the workbook and correctly reads all 27 fields (20 base + 7 calculated). This file went
> through two rounds of real Tableau Desktop schema-validation error feedback, each of
> which was used to correct the XML precisely: an invalid `default-aggregation`
> attribute, incorrect placement of `<filter>` elements, an invalid pane attribute, a
> missing required `<style>` element, a non-conformant custom click-to-filter action
> (removed — see Section 6), and finally a missing required `<cards>` child on several
> `<window>` elements. All of these have now been fixed and re-verified. If Tableau
> still shows any issue on open, please share the exact error text again the same way —
> it allows a precise fix rather than guesswork.

## 4. Calculated Fields Created

| Field | Formula | Logic |
|---|---|---|
| **Profit Margin** | `SUM([profit]) / SUM([sales])` | Profit as a % of sales |
| **Cost** | `[sales] - [profit]` | Implied cost per order |
| **Average Order Value** | `SUM([sales]) / COUNTD([order_id])` | Sales per unique order |
| **Return Rate** | `SUM([return_flag]) / COUNTD([order_id])` | Share of orders returned |
| **Shipping Delay Bucket** | `IF [delivery_days]<=1 THEN '0-1 days (Fast)' ELSEIF [delivery_days]<=3 THEN '2-3 days (Standard)' ELSEIF [delivery_days]<=5 THEN '4-5 days (Slow)' ELSE '6+ days (Very Slow)' END` | Groups delivery days into business-friendly buckets |
| **Discount Bucket** *(bonus)* | `IF [discount]=0 THEN '0% (No Discount)' ELSEIF [discount]<=0.1 THEN '1-10%' ELSEIF [discount]<=0.2 THEN '11-20%' ELSEIF [discount]<=0.3 THEN '21-30%' ELSE '31%+' END` | Groups discount levels for the discount-impact analysis |
| **Profit or Loss** *(bonus)* | `IF [profit]<0 THEN 'Loss' ELSE 'Profit' END` | Flags loss-making orders for the Discount vs Profit scatter plot |

Full explanation and business rationale for each field is also in
[`outputs/business_insights.md`](outputs/business_insights.md) and inline in the
calculated-field formulas themselves within the workbook.

## 5. Dashboard Components

**Title:** "Executive Sales & Profitability Dashboard"

**KPI cards (4):** Total Sales, Total Profit, Profit Margin, Return Rate

**Charts (7):**
1. Sales Trend — line chart, monthly Sales & Profit
2. Regional Performance — bar chart, Sales by Region (color = Profit Margin)
3. Category Profitability — bar chart, Sales by Category/Sub-Category (color = Profit Margin)
4. Customer Segment — bar chart, Sales by Segment (label = Profit Margin)
5. Shipping Performance — bar chart, Avg Delivery Days by Ship Mode (color = Return Rate)
6. Discount vs Profit — scatter plot, Discount vs Profit per order (color = Profit/Loss)
7. Return Analysis — highlight table, Return Rate by Category × Segment

Full chart-by-chart rationale: [`outputs/chart_selection_justification.md`](outputs/chart_selection_justification.md).

## 6. Filters and Interactions Used

- **Quick filters (4):** Region, Category, Customer Segment, Ship Mode — placed at the
  top of the dashboard, wired into every worksheet's filter shelf so they apply across
  all connected views. This is the dashboard's primary interaction model and is what's
  demonstrated in [`screenshots/filter_interaction_view.png`](screenshots/filter_interaction_view.png)
  (showing the Category Profitability view before and after the Region filter is set to
  "South").
- A click-to-filter **dashboard action** (e.g., clicking a region bar to filter every
  other chart) was attempted but removed after Tableau's strict schema validator
  rejected the hand-authored `<actions>` XML on first open (see Section 3 note). The 4
  quick filters fully satisfy the "at least 3 interactive filters" and "at least 1
  filter interaction" requirements on their own. If you'd like a true click-to-filter
  action, it's a 30-second addition in Tableau Desktop itself: **Dashboard menu → Actions
  → Add Action → Filter**, source = Regional Performance, target = all other sheets.

## 7. Key Business Insights

Full detail with evidence and recommended actions for all 8 required areas is in
[`outputs/business_insights.md`](outputs/business_insights.md). Headlines:

- **Furniture** is simultaneously the weakest-margin category (5.7%–8.2%), the most
  heavily discounted (16.2% average), and the return-rate hotspot (7.67%, peaking at
  9.1% for Home Office customers) — a single connected problem, not three.
- **Technology** is the strongest performer on every dimension (18%+ margin across all
  sub-categories, highest revenue).
- Orders discounted **31%+** lose money on average (−4.4% margin), with ~72% of such
  orders unprofitable.
- **Same Day** shipping combines the fastest delivery and the lowest return rate.
- **Organic** is the best-performing acquisition channel on both growth and quality.

## 8. Dashboard Story Summary

The dashboard tells one connected story: headline numbers are healthy (15.3% margin,
4.5% returns), but underneath that, Furniture's low margin, heavy discounting, and high
returns reinforce each other and represent the chain's biggest improvement opportunity,
while Technology, Same Day shipping, and the Organic channel represent its strongest,
most scalable assets. Full narrative: [`outputs/dashboard_story.md`](outputs/dashboard_story.md).

## 9. Assumptions and Limitations

- The dashboard shows association, not proof of causation, between discount, margin,
  and returns.
- `customer_rating` and `campaign_channel` have some missing values, handled via
  Tableau's default null-exclusion in aggregations rather than imputation.
- Order-level data only — no customer lifetime/repeat-purchase view is included.
- See [`outputs/dashboard_story.md`](outputs/dashboard_story.md) for the full limitations
  and suggested next-analysis list.
- See Section 3 above for the important note on how the `.twbx` file was technically
  authored in this environment.

## 10. Screenshots

| File | Shows |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard |
| `screenshots/sales_trend_view.png` | Sales trend chart |
| `screenshots/regional_performance_view.png` | Regional performance view |
| `screenshots/category_profitability_view.png` | Category/sub-category profitability |
| `screenshots/filter_interaction_view.png` | Before/after evidence of the Region filter interaction |

> Screenshots were rendered directly from the same verified dataset and chart
> specifications used in the Tableau workbook, styled to match the dashboard's design
> (since Tableau Desktop could not be run interactively in this environment to capture
> native screen captures — see Section 3). They accurately represent the data, chart
> types, and layout the `.twbx` file is built to produce.

## Repository Structure

```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   └── executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```
