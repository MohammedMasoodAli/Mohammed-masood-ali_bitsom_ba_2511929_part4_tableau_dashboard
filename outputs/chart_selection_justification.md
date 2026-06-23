# Chart Selection Justification

For each major view in the dashboard, this document explains the business question it
answers, why the chart type fits, what fields drive color/size/label/filter, the design
principle applied, and the mistake avoided.

## 1. Sales Trend

- **Question answered:** How are sales (and profit) changing over time?
- **Why this chart type:** A line chart is the standard, most readable way to show a
  continuous measure over a continuous time axis — trend direction and turning points
  are immediately visible, which a bar chart over 24 months would clutter.
- **Encoding:** X = `order_date` (continuous, truncated to month); Y (left axis) =
  SUM(Sales) as a solid line; Y (right axis, dual-axis) = SUM(Profit) as a dashed line
  in a different color, so the two series are visually distinct but still comparable in
  the same view.
- **Design principle applied:** *Consistent, restrained color* — only two series, each
  with a single consistent color used nowhere else on the dashboard for a different
  meaning, plus a light area fill under Sales to visually anchor it as the "primary"
  measure.
- **Mistake avoided:** Did not use a single shared Y-axis for Sales and Profit, since
  their scales differ by roughly 5–6×; forcing them onto one axis would have flattened
  the profit line into an unreadable near-flat region (a classic misleading-scale error).

## 2. Regional Performance

- **Question answered:** Which region performs best, and is that performance
  efficient (profitable), not just large?
- **Why this chart type:** A horizontal bar chart sorted by Sales is the clearest way
  to rank a small number of categories (4 regions) — bars are easier to compare
  precisely than a map at this level of granularity, and a map would add unnecessary
  visual complexity for only 4 categories.
- **Encoding:** Rows = `region`; bar length = SUM(Sales); Color = SUM(Profit) /
  Profit Margin (diverging red-to-green palette); Label = Sales value.
- **Design principle applied:** *Dual-encoding without adding a second chart* — color
  carries a second story (profitability) on top of the bar length (volume), so
  leadership gets two answers from one chart instead of needing two separate ones.
- **Mistake avoided:** Did not use a default sequential single-color palette for the
  bars, which would have hidden the (modest but real) margin differences between
  regions; the diverging color scale makes the margin signal visible even though the
  differences are only 0.5 percentage points apart.

## 3. Category Profitability

- **Question answered:** Which categories and sub-categories drive profit, and which
  are dragging on margin?
- **Why this chart type:** A horizontal bar chart with a category/sub-category
  hierarchy on rows is well suited to comparing many items (13 sub-categories) at once,
  sorted so the largest and smallest are immediately visible at the top and bottom.
- **Encoding:** Rows = `category` > `sub_category`; bar length = SUM(Sales); Color =
  Profit Margin (diverging); Label = Profit Margin %.
- **Design principle applied:** *Clear hierarchy* — grouping sub-categories under their
  parent category (rather than a flat list of 13 unrelated bars) lets leadership read
  the chart at two levels: "which category" first, "which sub-category within it"
  second.
- **Mistake avoided:** Did not use a treemap for this view, even though treemaps are
  a valid option per the chart-type guidance — with only 13 sub-categories, a treemap's
  area-based comparison is harder to read precisely than a sorted bar chart, so the bar
  chart was chosen as the less ambiguous option for this specific data size.

## 4. Customer Segment

- **Question answered:** How does performance compare across Consumer, Corporate, and
  Home Office customers?
- **Why this chart type:** A simple vertical bar chart is sufficient and appropriate
  for comparing 3 categories — no need for a more complex chart when there are only 3
  bars to compare.
- **Encoding:** Columns = `customer_segment`; bar height = SUM(Sales); Color =
  `customer_segment` (categorical, one color per segment); Label = Profit Margin %.
- **Design principle applied:** *Minimal clutter* — with only 3 segments and a single
  measure of primary interest (Sales, with Margin as a label rather than a second
  encoded channel), a plain bar chart avoids over-engineering a simple comparison.
- **Mistake avoided:** Did not encode a 4th dimension (e.g., region × segment) into this
  same chart, which would have required stacking or faceting and made the simple "3
  segments, how do they compare" question harder to answer at a glance.

## 5. Shipping Performance

- **Question answered:** Which shipping mode is slowest, and does that relate to
  return risk?
- **Why this chart type:** A horizontal bar chart ranks the 4 ship modes by average
  delivery delay, answering "which mode causes delay" directly and unambiguously.
- **Encoding:** Rows = `ship_mode` (sorted by delay, ascending); bar length =
  AVG(`delivery_days`); Color = `Return Rate` (calculated field, diverging palette);
  Label = return rate %.
- **Design principle applied:** *Proper sorting* — ordering by delivery delay (the
  chart's main measure) rather than alphabetically makes the ranking immediately
  legible without requiring the reader to scan and compare bar lengths out of order.
- **Mistake avoided:** Did not default to showing only delivery days without the
  return-rate color overlay, which would have left the more important business
  question — "does delay actually drive returns?" — unanswered by this chart alone.

## 6. Discount vs Profit

- **Question answered:** How does discount level relate to profit on an order-by-order
  basis, and where does discounting start to destroy profitability?
- **Why this chart type:** A scatter plot is the correct choice for visualizing the
  relationship between two continuous numeric measures at the individual-order level —
  this is exactly the textbook scatter-plot use case, and no other chart type in the
  suggested list would show this relationship as directly.
- **Encoding:** X = `discount`; Y = `profit`; Color = `Profit or Loss` (calculated
  field) — green for profitable orders, red for loss-making orders.
- **Design principle applied:** *Focus on business interpretation* — coloring by the
  Profit/Loss flag (rather than, say, category) immediately highlights the cluster of
  red (loss-making) points concentrated at higher discount levels, which is the exact
  business question leadership cares about.
- **Mistake avoided:** Did not aggregate this to an average-profit-by-discount-bucket
  bar chart instead, which would have hidden the variance and the loss cluster behind a
  single averaged number per bucket — the scatter plot preserves the full distribution
  so outlier losses remain visible.

## 7. Return Analysis

- **Question answered:** Which combination of category and customer segment has the
  highest return risk?
- **Why this chart type:** A highlight table (color-coded crosstab) is the most
  efficient way to show a return rate across two crossed dimensions (3 categories × 3
  segments = 9 cells) simultaneously, which a bar chart could only show one dimension
  of at a time.
- **Encoding:** Rows = `category`; Columns = `customer_segment`; Color and Label =
  `Return Rate` (calculated field, diverging palette, red = high risk).
- **Design principle applied:** *Readable titles and labels* — every cell is
  directly labeled with its return rate percentage in addition to color, so the exact
  number is never hidden behind color interpretation alone (helpful for colorblind
  accessibility and for precise reporting).
- **Mistake avoided:** Did not rely on color intensity alone to convey the value (a
  common accessibility and precision mistake) — the percentage label in every cell
  means the chart works even if color differences are subtle or hard to distinguish.

## 8. KPI Cards (Total Sales, Total Profit, Profit Margin, Return Rate)

- **Question answered:** What are the 4 headline numbers leadership should see first,
  before looking at any chart?
- **Why this format:** Large single-number "BAN" (Big-Ass-Number) cards are the
  standard executive-dashboard convention for headline KPIs — they are scannable in
  under a second, which is the point of an executive summary row.
- **Design principle applied:** *Clear hierarchy* — placing the 4 KPI cards directly
  below the title and above every chart establishes a visual reading order: headline
  numbers first, supporting detail charts second.
- **Mistake avoided:** Did not turn the KPI row into mini-charts (e.g., sparklines)
  which would compete visually with the dedicated Sales Trend chart directly below them
  — keeping KPI cards as plain numbers avoids redundant, cluttered storytelling.

## General Principles Applied Across the Dashboard

- **Consistent color usage:** the same diverging red→green palette means "profitability
  / return risk" everywhere it appears (Regional Performance, Category Profitability,
  Shipping Performance, Return Analysis), so the reader doesn't have to relearn the
  color meaning chart to chart.
- **Filters as the primary interaction model:** Region, Category, Customer Segment, and
  Ship Mode filters sit at the top of the dashboard and apply across all views,
  supporting the "ask your own follow-up question" use case central to executive
  dashboards.
- **No 3D, no decorative chart types:** every chart type was chosen because it directly
  answers a stated business question, per the chart-selection guidance — nothing was
  added "because it looks interesting."
