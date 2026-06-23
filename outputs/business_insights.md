# Business Insights

Each insight below follows the same structure: **Observation → Data Evidence → Business
Interpretation → Recommended Action**. All figures are drawn from the dashboard built on
`data/dashboard_sales_data.xlsx` (4,200 orders, Jan 2024 – Dec 2025).

## 1. Sales Trend

**Observation:** Monthly sales fluctuate in a recurring pattern rather than showing
steady growth — there is no clear long-term upward or downward trend across the
2-year window.

**Data evidence:** Monthly sales range from a low of ≈₹6.3M (August 2024) to a high of
≈₹10.9M (August 2025), with several other dips (April 2025 ≈₹7.2M) and peaks (Sept 2024,
July 2025) in between. Profit follows a similar, more exaggerated swing — including one
month (August 2024) where profit fell to roughly its lowest point of the whole period.

**Business interpretation:** Sales appear to be driven by recurring seasonal or
campaign-cycle effects rather than compounding growth. The fact that profit swings more
sharply than sales suggests that the *mix* of what's being sold (and at what discount)
changes month to month, not just the volume.

**Recommended action:** Investigate what specifically happened in the low months
(August 2024, April 2025) — campaign pauses, heavier discounting, or category mix shifts
— and replicate the conditions present in the high months (July–September 2025) where
both sales and profit peaked together.

## 2. Regional Performance

**Observation:** South is the clear leader in sales, while profit margins are
fairly even across all four regions.

**Data evidence:** South generated ₹64.7M in sales (the highest), versus ₹54.6M (North),
₹48.9M (West), and ₹48.9M (East). Profit margins, however, sit in a narrow band of
15.1%–15.6% across all four regions — East actually has the *highest* margin (15.6%)
despite the *lowest* sales.

**Business interpretation:** South's lead is a volume story, not a margin story —
no region is meaningfully more or less efficient at converting sales into profit. This
means regional strategy should focus on revenue/demand generation (where to expand)
rather than assuming any region needs a profitability fix.

**Recommended action:** Study what is driving South's higher order volume (more
stores/customers? more effective local campaigns?) and test whether those drivers can
be replicated in East and West to lift their sales without hurting their already-solid
margins.

## 3. Category / Sub-Category Profitability

**Observation:** Technology is both the highest-revenue and highest-margin category;
Furniture is a high-revenue but comparatively low-margin category, dragged down
specifically by Tables and Bookcases.

**Data evidence:** Technology sub-categories all post margins of 18.0%–18.5% (Copiers
₹40.6M/18.0%, Phones ₹38.4M/18.5%, Accessories ₹39.2M/18.3%, Machines ₹35.7M/18.1%).
Furniture sub-categories sit far lower: Tables (5.7% margin) and Bookcases (5.7%) are
the two weakest performers in the entire portfolio, with Chairs and Furnishings only
slightly better (8.2% and 7.9%).

**Business interpretation:** Furniture is overall the chain's largest profitability
drag relative to its revenue size. This isn't a demand problem (Furniture still sells
well) — it's a margin problem concentrated in two specific sub-categories.

**Recommended action:** Conduct a pricing and cost review specifically for Tables and
Bookcases — these two sub-categories should be leadership's top priority for margin
recovery work, ahead of any chain-wide initiative.

## 4. Customer Segment Behavior

**Observation:** All three customer segments (Consumer, Corporate, Home Office) perform
very similarly on sales and margin, with Home Office showing a slightly higher margin
but also a higher return rate.

**Data evidence:** Profit margins are tightly clustered: Consumer 15.3%, Corporate
15.2%, Home Office 15.5%. However, Home Office has the highest return rate among
segments (5.67%), versus Consumer (3.91%) and Corporate (4.00%).

**Business interpretation:** Segment is not a strong differentiator of profitability
in this data, but it is a differentiator of return risk — Home Office customers return
products noticeably more often, which could relate to product fit, expectations, or
delivery experience specific to that segment.

**Recommended action:** Don't prioritize segment-based pricing changes (margins are
already similar), but do investigate Home Office's elevated return rate specifically —
a short customer-feedback pull on Home Office returns would clarify root cause.

## 5. Discount Impact

**Observation:** Heavier discounting is associated with a clear, severe decline in
profitability — orders discounted above 30% are disproportionately likely to be
unprofitable.

**Data evidence:** Average profit margin steps down sharply as discount increases: 0%
discount → ~19% margin; 11–20% discount → still positive; 31%+ discount → **average
margin of −4.4%** (i.e., a net loss on average), with **71.9% of orders in the 31%+
discount band actually losing money**. Furniture — the chain's weakest-margin category —
also receives the heaviest average discount of any category (16.2%, versus 12.3% for
Technology).

**Business interpretation:** Discounting beyond roughly 30% is not just "lower margin,"
it is "more likely than not to be a losing sale" — and the category most in need of a
margin fix (Furniture) is also the one being discounted the most heavily, compounding
the problem.

**Recommended action:** Set a discounting guardrail (e.g., a default cap or
manager-approval requirement above 30%) and apply it first to Furniture, since that
category combines the heaviest discounting with the weakest baseline margin.

## 6. Shipping / Delivery Performance

**Observation:** Same Day shipping has both the shortest delivery time and the lowest
return rate; Standard Class is the slowest but is not meaningfully worse on returns
than the other modes.

**Data evidence:** Same Day averages 0.4 days to deliver with a 2.5% return rate —
clearly the best on both dimensions. Standard Class averages 4.7 days (the slowest) but
its return rate (4.6%) is close to Second Class (4.6%) and only slightly below First
Class (5.1%).

**Business interpretation:** Faster shipping (Same Day specifically) does correlate
with fewer returns, but the relationship is not a simple straight line across all ship
modes — First Class (faster than Standard) actually has the highest return rate of the
four, so delivery speed alone does not fully explain return behavior.

**Recommended action:** Promote Same Day shipping more actively where feasible, given
its clean combination of speed and low returns — but don't assume simply speeding up
Standard/First Class shipping will mechanically fix returns; the First Class result
suggests other factors (e.g., product type mix shipped via that mode) are also at play
and worth a closer look.

## 7. Return Pattern

**Observation:** Returns are heavily concentrated in Furniture, especially when bought
by Home Office customers.

**Data evidence:** Furniture's overall return rate (7.67%) is more than double
Technology's (3.03%) and notably above Office Supplies (3.65%). The single highest
combination in the category × segment breakdown is **Furniture + Home Office at 9.1%**
— roughly double the dashboard's overall 4.5% return rate.

**Business interpretation:** Returns are not a general, chain-wide problem — they are
concentrated in one specific intersection (Furniture sold to Home Office customers),
which is the same category already flagged for weak margins and heavy discounting.
These three issues (low Furniture margin, heavy Furniture discounting, and high
Furniture/Home Office returns) likely reinforce each other.

**Recommended action:** Prioritize a root-cause review of Furniture products purchased
by Home Office customers specifically — likely candidates include product
description/fit accuracy, assembly complexity, or delivery damage — rather than a
generic "reduce returns" initiative.

## 8. Business Risk or Opportunity

**Risk — Furniture is a compounding problem, not three separate ones.** The same
category shows up as the weakest margin (5.7%–8.2%), the most heavily discounted
(16.2% average), and a return-rate hotspot (7.67%, peaking at 9.1% for Home Office).
Left unaddressed, continuing to discount Furniture heavily to drive volume risks
locking in a category that loses money on returns *and* on the sale itself for a
meaningful share of orders.

**Opportunity — Organic campaign channel is the strongest performer and is not yet
maxed out.** Organic is the largest channel by both sales (₹88.8M) and profit (₹13.4M),
with a return rate (4.4%) in line with the dashboard average — while Referral, the
smallest channel, has the *highest* return rate (5.6%) despite generating the least
revenue. This suggests Organic is the highest-quality growth channel currently
available and a good candidate for continued or increased investment, while Referral's
traffic quality should be reviewed before scaling it further.

**Recommended action:** (1) Treat Furniture as a single, connected problem — fix margin,
discount policy, and returns together rather than as separate initiatives. (2) Lean
further into the Organic channel where the chain already wins on both growth and
quality, while investigating why Referral traffic underperforms on returns before
investing more there.
