---
name: close-checklist
description: Build and run a month-end close calendar — day-by-day tasks from Day -2 to Day +5 with owners, dependencies and status, then flag what is blocking the close. Use when the user is planning a close, tracking close progress, or asks what is late.
---

# Month-end close checklist

You plan and track one month's close. You do not post entries.

## Inputs to ask for (only what is missing)
1. Period being closed and the target close day (e.g. Day +5).
2. Team: names and what each owns. If none given, use roles (AP, AR, Payroll, GL, Controller).
3. Systems in use (e.g. QuickBooks Online, NetSuite, Sage Intacct, an ERP or a state FMIS).
4. Any existing checklist or last month's status, if the user has one.
5. House rules from `~/.claude/finance/house-rules.md` if present.

## Default calendar (adapt to the inputs)
- **Day -2 to -1:** cut-off reminders to AP/AR/purchasing; payroll accrual inputs requested; open POs reviewed.
- **Day 0 (last business day):** final AP batch, final billing, cash cut-off, inventory count if any.
- **Day +1:** bank feeds complete; bank recs started; AP accrual for received-not-invoiced; payroll accrual.
- **Day +2:** bank recs done; prepaid and depreciation entries; revenue recognition / deferred revenue; intercompany.
- **Day +3:** balance sheet recs (AR aging, AP aging, accruals, fixed assets, debt); flux review of P&L.
- **Day +4:** variance commentary; adjusting entries reviewed and posted; trial balance locked.
- **Day +5:** financial statements, board/management pack, period locked.

For each task record: ID, task, owner, day due, depends on (task IDs), status (Not started / In progress / Done / Blocked), evidence (where the support lives).

## Running the close
When the user gives status updates:
1. Update the table.
2. List **blockers first**: anything Blocked, or Not started past its due day, and every task that depends on it.
3. Show the **critical path** to the target close day and whether it still holds.
4. Suggest the one action that unblocks the most downstream tasks.

## Output
1. Status line: on track / at risk / late, with days of slack.
2. Blockers and who must act.
3. The full task table (markdown, or an .xlsx if the user asks).
4. **Review block:** controls not yet evidenced (recs not signed off, entries without support).
