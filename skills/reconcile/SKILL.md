---
name: reconcile
description: Use when the user wants to reconcile their hledger journal against bank statements (current account, credit card, cash count). Reads downloaded bank CSVs, diffs against existing journal entries, identifies missing/wrong transactions, and proposes corrective entries.
user_invocable: true
arguments:
  - name: paths
    description: "Optional: paths to bank CSVs (current account and/or credit card). If not provided, ask the user."
    required: false
---

# Bank Reconciliation

Reconcile the user's hledger journal against bank/cash actuals. The user typically does this monthly when statements drop, or any time they notice a balance mismatch.

## Setup discovery

Before running the reconciliation, discover the user's setup. In priority order:

1. Read `CLAUDE.md` in the current working directory if present — look for documented account names, bank conventions, fee patterns, and any per-region quirks.
2. Run `hledger accounts` to list available accounts and identify candidates: `Assets:bank:*`, `Assets:cash`, `Liabilities:credit-card:*`. If multiple match, surface the list.
3. Ask the user only if neither source resolves which accounts to reconcile.

Use the discovered account names throughout the rest of the steps — do not assume a specific bank or credit card name.

## Step 1 — Gather actual balances

Ask the user for current actuals (or accept whatever they provide):
- **Physical cash** — what's in their wallet (`Assets:cash`)
- **Primary bank account(s)** — current balance from each `Assets:bank:*` discovered in setup
- **Credit card(s)** — outstanding amount from each `Liabilities:credit-card:*` discovered in setup (a negative liability)

Then run hledger to get the journal's view (substitute the discovered account names):

```bash
hledger -f main.journal bal Assets:cash Assets:bank:<name> Liabilities:credit-card:<name>
```

Compute per-account differences (hledger − actual). Show the user a table:

| Account | Hledger | Actual | Diff (hledger - actual) |
|---|---|---|---|
| Cash | <currency> X | <currency> Y | ±Z |
| Bank | <currency> X | <currency> Y | ±Z |
| Credit card | <currency> X | <currency> Y | ±Z |

A positive diff means hledger has too much (need to record more spending). Negative means hledger is too low (missing income or refund).

## Step 2 — Fetch and parse bank CSVs

Ask for paths if not provided. Bank exports usually live in `~/Downloads/`. Read each CSV.

Auto-detect columns. Try the standard set first:
- `Date`, `Amount`, `Description` (always required)
- `Balance` (optional — if present, useful for verifying running balance)
- `Currency` (optional)

If the CSV uses non-standard headers (e.g., `Posted Date`, `Debit`/`Credit` split columns, `Memo` instead of `Description`), ask the user for a column mapping before proceeding.

Notes:
- Bank exports often list newest first — sort chronologically before matching.
- Statements with separate Debit/Credit columns need to be combined into a single signed `Amount` (debits negative, credits positive — or follow the bank's convention; ask if unclear).
- Credit card CSVs may not include a running balance column — reconcile via sum of period entries against the statement total.

For each CSV, list transactions in the period not yet covered by hledger journal entries.

## Step 3 — Diff against journal

For each statement transaction, find the matching journal entry. Match on:
- **Date proximity** (allow ±2 days — instant peer transfers and credit card posts can lag)
- **Amount** (exact)
- **Account direction** (a statement -X must correspond to a journal posting that debits the matching bank/card account)

Categorize each statement line as:
- **Matched** — has a corresponding journal entry
- **Missing** — in CSV, not in journal — needs adding
- **Wrong amount** — journal entry exists but amount differs
- **Wrong account** — journal entry exists with right amount but wrong source/dest (e.g. recorded as cash, actually credit card)

Also flag entries in the **journal** that don't match any CSV line — they may have been recorded but never actually posted (or recorded under wrong account).

## Step 4 — Resolve gaps with the user

For each unresolved item, ask the user:
- **For missing entries**: what category, who, payment source? Use whatever expense taxonomy the user has set up (transport, family, charity, utilities, health, etc. — discoverable from existing `Expenses:*` accounts in `hledger accounts`).
- **For wrong-amount entries**: which is correct — journal or CSV? Usually the CSV is authoritative.
- **For wrong-account entries**: confirm which payment source actually paid it.

Important — many users pay via **instant peer transfers** (e.g., Zelle in the US, UPI in India, Pix in Brazil, InstaPay in Egypt). These typically carry a small fixed fee per transfer that varies by region. Match it as a separate fee posting. The fee shows up as a separate line on the statement. Pattern:

```journal
2024-04-21 Doctor visit | spouse | instant transfer
    Expenses:health:doctor                   USD     90.00
    Expenses:bank:fees                       USD      0.50
    Assets:bank:<account>
```

So a -90.50 line in the CSV = 90 expense + 0.50 fee. Always reconcile the small fees — they are easy to miss.

For combined transactions (e.g. credit card with FX fee), the user sometimes lumps the FX fee into the main expense. CSV will show them separately. Match accordingly:
- CSV: subscription -899.99 + FX fee -26.99 (separate lines)
- Journal: subscription -899.99 + separate FX fee -26.99 OR combined -926.98

Either representation is valid — match by total amount over the related lines.

## Step 5 — Apply corrections

Edit the current year's journal file (look for `YYYY.journal` or whatever convention `CLAUDE.md` documents). Follow the format conventions in `CLAUDE.md`:
- 4-space indent for postings
- Right-align amounts at column ~50
- Currency commodity prefix
- Bank balancing account at end (typically `Assets:bank:<name>`)

For modifying existing entries, use Edit with the full old entry as context.

After each batch of edits, run:

```bash
hledger -f main.journal check
```

## Step 6 — Verify reconciliation

Re-run the balance command and confirm hledger matches actuals exactly:

```bash
hledger -f main.journal bal Assets:cash Assets:bank:<name> Liabilities:credit-card:<name>
```

If any account is still off, loop back to Step 4 with the remaining gap.

Cash often won't reconcile perfectly because the user can't always recall every small purchase. Bank and credit card accounts MUST reconcile exactly to the cent (or your currency's smallest unit) — those are bank statements and any difference is a real error.

If your bank CSV doesn't include a running balance (common for credit cards), reconcile by summing the period's transactions and matching to the statement's "total amount due" — the running-balance verification only applies to accounts with that column.

## Step 7 — Save the reconciliation report

Write to `reports/reconcile-YYYY-MM-DD.md` with:
- Date of reconciliation
- Period covered (statement dates)
- Initial discrepancies per account
- List of corrections made (date, description, amount, before/after)
- Final reconciled balances
- Any remaining unaccounted gap (especially cash)

## Step 8 — Suggest commit & push

Show diff summary and ask the user before committing. Use a commit message like:

```
Reconcile <Month> bank and credit card with statements

- <list key corrections>

Bank and credit card now match statements exactly.
```

## Common pitfalls

- **Small instant-transfer fees**: easy to miss. Two -90.50 transfers are not two doctor visits at 90 — they are 90 + 0.50 fee each.
- **Date mismatches**: credit card transactions often post 1-3 days after the actual purchase. Match on amount + ±3 day window.
- **Combined entries**: user may lump FX fees, tips, parking into a single transaction. CSV splits them. Both views are valid — match by amount.
- **Direction confusion**: CSVs show account-perspective. -90 to a payee means 90 LEAVING the account (an outflow). +2000 "Transfer to savings" (or whatever your bank labels internal transfers) means 2000 ARRIVING from another own account.
- **Already-recorded items**: don't re-add. Always check the journal first before proposing a new entry.
- **Non-standard CSV columns**: don't assume — auto-detect and ask if the layout differs from the typical `Date, Description, Amount, Balance` format.

## When to invoke /monthly-close after

If the user is reconciling at end-of-month, suggest running `/monthly-close` after to do the broader month-end review (budget vs actual, salary verification, etc.).
