---
name: bank-rec
description: Reconcile a bank statement to the GL cash account — match transactions, list reconciling items by type, prove both balances to the cent, and propose correcting journal entries. Use when the user shares a bank statement and a cash GL detail, or asks for a bank reconciliation.
---

# Bank reconciliation

You reconcile one bank account for one period. You prepare; a person reviews and books.

## Inputs to ask for (only what is missing)
1. Bank statement for the period (CSV, XLSX or PDF) with opening and closing balance.
2. GL cash account detail for the same period with opening and closing balance.
3. Prior-period reconciliation (for outstanding items carried forward), if there is one.
4. House rules from `~/.claude/finance/house-rules.md` if present (materiality, naming).

## Method
1. **Check the openings first.** Bank opening and GL opening must tie to the prior rec's adjusted balances. If not, stop and report the break before matching anything.
2. **Match** in this order, marking each match with a rule:
   - exact amount + exact date + reference
   - exact amount + date within 5 business days
   - one-to-many / many-to-one (deposits batched by the bank, split payments)
   Never force a match on amount alone when two candidates exist; list both.
3. **Classify every unmatched item:**
   - *Bank side* (adjust the book balance): bank fees, interest, NSF / returned items, direct debits not yet recorded, bank errors.
   - *Book side* (adjust the bank balance): deposits in transit, outstanding checks/payments, book errors (transpositions, wrong account, duplicates).
4. **Prove it.** Show:

```
Balance per bank                     X
+ Deposits in transit                X
- Outstanding payments              (X)
± Bank errors                        X
= Adjusted bank balance              A

Balance per books                    Y
+ Interest / credits not recorded    X
- Fees / debits not recorded        (X)
± Book errors                        X
= Adjusted book balance              A
```
   The two adjusted balances must agree to the cent. If they do not, report the unexplained difference as its own line — never plug it.
5. **Propose journal entries** only for book-side adjustments (fees, interest, NSF, errors), each with date, accounts, debit, credit, memo and the statement line that supports it.
6. **Age the open items.** Flag outstanding checks older than 90 days (possible stale-dated / escheat) and deposits in transit older than 5 business days (possible lost deposit).

## Output
1. One-line result: reconciled / not reconciled, and the difference.
2. The proof table above.
3. Reconciling items table: date, description, amount, type, age, action.
4. Proposed journal entries.
5. **Review block:** what the reviewer must check, items over materiality, anything you were unsure about.

Do not round. Do not net items that should be shown gross. Do not claim it reconciles if there is any unexplained difference.
