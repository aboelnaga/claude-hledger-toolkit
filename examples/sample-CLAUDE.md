# Sample CLAUDE.md for hledger-toolkit

Drop this into your own hledger project root (or use as reference) to make hledger-toolkit skills work smoothly.

## Project conventions

- Primary journal: `sample-2026.journal`
- Currency: USD
- Bank account: `Assets:bank:checking` (Acme Bank)
- Credit card: `Liabilities:credit-card` (Acme Card)
- Cash: `Assets:cash`

## Family disbursement structure

(Edit to match your setup. Used by `/monthly-close`.)
- Monthly transfer: $0 (no recurring family disbursement in this sample)

## Bank CSV format

`Date,Description,Amount,Balance` — newest first.

## Common patterns

- No instant-transfer fee in this sample. (If your bank charges one, document the pattern here.)

## Notes about this sample

- Credit card transactions (groceries, dinner out) are charged to `Liabilities:credit-card` and would normally come from a separate credit-card CSV — not included in this minimal sample.
- The Jan 28 ATM withdrawal in `sample-bank.csv` is intentionally NOT in `sample-2026.journal` — this is the discrepancy that `/reconcile` is meant to detect when you run it against this sample.
- Withheld income tax is recorded as `Expenses:tax:income`. Other valid models (liability accrual, income offset) work too — pick what suits your accounting style.

## Try the skills

```sh
# Open Claude Code in this directory:
cd examples/

# Reconcile the journal against the bank CSV (will find the missing ATM withdrawal):
/reconcile

# Run the monthly-close report for January 2026:
/monthly-close 2026-01
```
