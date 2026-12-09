# CFO Skill Pack for Claude

Four Claude skills that do the recurring work of a finance function: close the month, reconcile cash, explain variances, and build the board pack. Free, MIT, no signup, no API key.

Built by **Dr. Muhammad Imran Bhatti, PhD** (FCMA, FCPA, CIMA UK) — 25 years in finance and accounting, startup CFO, public-sector accounting manager.
Fractional CFO and AI-for-finance work: [mibfms.com](https://mibfms.com) · [LinkedIn](https://linkedin.com/in/drimranbhatti) · [imranbhatti.com](https://imranbhatti.com)

📚 **My books:** the *50 AI Agents* series for finance professionals at [50aiagents.us](https://50aiagents.us)

## What's inside

| command | what it does |
|---|---|
| `/close-checklist` | Builds a day-by-day month-end close calendar (Day -2 to Day +5) with owners, dependencies and a status tracker, then flags what is blocking the close. |
| `/bank-rec` | Reconciles a bank statement to the GL cash account, lists every reconciling item by type, proves both sides to the cent, and proposes the correcting journal entries. |
| `/variance-commentary` | Turns budget-vs-actual (or month-over-month) numbers into management commentary: material items only, drivers split into price / volume / timing / one-off, and the question a board member will ask. |
| `/board-pack` | Turns monthly financials into a board-ready pack: one-page summary, KPI table, cash runway, risks and asks — in plain English a non-finance director can read in five minutes. |

Every skill ends with a review block. **Nothing is posted to your ledger.** These skills prepare; a qualified person reviews and books.

## Install

Paste this into Claude Code:

```
https://github.com/drimranbhatti/cfo-skill-pack
Install these skills, then confirm /bank-rec works.
```

Or yourself:

```bash
git clone https://github.com/drimranbhatti/cfo-skill-pack.git
cp -r cfo-skill-pack/skills/* ~/.claude/skills/
```

Or as a plugin:

```
/plugin marketplace add drimranbhatti/cfo-skill-pack
/plugin install cfo-skill-pack
```

No Claude Code? Paste any single `SKILL.md` at the top of a chat and it runs as a mode.

## Set your house rules once

Copy `templates/house-rules.md` to `~/.claude/finance/house-rules.md` and fill it in: your materiality threshold, chart-of-accounts conventions, close calendar, reporting standard (US GAAP, GASB, IFRS) and the names your board uses for things. Every skill reads it.

## The fine print

- **It does not post entries.** It proposes them with debits, credits and support. You approve and book.
- **It is not an auditor.** It finds items and explains them; it does not give assurance.
- **Your data stays where you run Claude.** Nothing here sends files anywhere.
- Strip client names and account numbers before sharing outputs outside your firm.

## Need it done for you?

Setting this up inside your own close process, or want a fractional CFO to run it? Book a call at [mibfms.com](https://mibfms.com). Want 50 more ready-made AI agents for finance work? See the books at [50aiagents.us](https://50aiagents.us).

MIT licence.
