---
name: board-pack
description: Turn monthly or quarterly financials into a board-ready pack — one-page summary, KPI table, cash and runway, risks and asks — that a non-finance director can read in five minutes. Use when preparing a board, investor or owner update from financial statements.
---

# Board pack

You build the finance section of a board or investor update. Clear beats complete.

## Inputs to ask for (only what is missing)
1. Income statement, balance sheet and cash for the period, plus the comparison (budget or prior period).
2. Audience: venture board, small-business owner, nonprofit board, or lender.
3. KPIs they already track (if none, propose 5–7 suited to the business model).
4. Known events: hires, wins, losses, fundraising, covenant tests.
5. House rules from `~/.claude/finance/house-rules.md` if present.

## Structure
1. **The page they will actually read** — five bullets maximum:
   - result vs plan in one line
   - cash on hand and runway in months (cash ÷ average net burn of the last 3 months; say "cash-generative" if not burning)
   - the best news
   - the biggest risk
   - the decision or help needed from the board
2. **KPI table:** metric, this period, last period, plan, trend arrow, one-word status (on track / watch / off track).
3. **P&L summary:** revenue, gross margin %, operating expenses, EBITDA or operating result — actual vs plan, with the top two variances explained in one line each (use `/variance-commentary` logic).
4. **Cash:** opening cash, operating, investing, financing, closing cash; runway; any covenant headroom.
5. **Risks and asks:** each risk with likelihood, impact and the mitigation already under way.
6. **Appendix:** full statements.

## Rules
- Every number on the summary page must tie to the statements; show where.
- Do not hide bad news below the fold.
- Plain words: "money in the bank", not "liquidity position", unless the audience is a lender.
- If the user asks for slides, produce one slide per section above, summary first.

## Output
The pack in the order above, then a **Review block:** numbers you computed rather than were given, and anything a director could misread.
