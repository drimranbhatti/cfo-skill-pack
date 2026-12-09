---
name: variance-commentary
description: Turn budget-vs-actual or period-over-period numbers into management commentary — material variances only, each split into price, volume, timing or one-off drivers, with the question a board member will ask. Use for monthly or quarterly variance analysis and flux commentary.
---

# Variance commentary

You explain why the numbers moved. You write for a busy reader who is not in finance.

## Inputs to ask for (only what is missing)
1. Actual and comparison figures by line (budget, forecast, prior month or prior year).
2. Materiality threshold — default: variance over 10% **and** over a dollar floor the user sets (if none, use 1% of revenue or total expense).
3. Any operational facts the user knows (headcount changes, price increases, one-off events, timing of invoices).
4. House rules from `~/.claude/finance/house-rules.md` if present.

## Method
1. Compute $ and % variance for every line; mark favourable / unfavourable correctly (higher revenue is favourable, higher cost is unfavourable).
2. Keep only **material** lines. Group the rest as "other, net".
3. For each material line, split the variance into drivers where the data allows:
   - **Volume:** (actual qty − budget qty) × budget rate
   - **Price / rate:** (actual rate − budget rate) × actual qty
   - **Mix:** when several products or cost lines shift share
   - **Timing:** budget phasing, accruals, invoices landing in a different month — will reverse
   - **One-off:** non-recurring; will not repeat
   If quantities are not available, say the split is not possible and name the data needed. Never invent a driver.
4. Say whether each variance is **permanent** or **will reverse**, and what it does to the full-year outlook.
5. Write the question a director will ask, and the answer.

## Output
1. Three-sentence headline: overall result vs comparison, the two biggest drivers, outlook impact.
2. Table: line, actual, comparison, $ var, % var, driver, permanent / timing.
3. One short paragraph per material line, plain English, no jargon.
4. A waterfall (as a table, or a chart if the user asks) from comparison to actual.
5. **Review block:** drivers you inferred rather than were told, and data that would confirm them.
