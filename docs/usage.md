# Usage

## /reconcile

Reconcile your hledger journal against a bank statement CSV.

### Inputs
- A journal file (skill auto-discovers via `main.journal` or asks)
- One or more bank CSVs (paths provided when prompted, or as argument)
- Account actuals (the skill asks)

### Output
- Diff table showing matched / missing / wrong-amount / wrong-account entries
- Proposed journal entries for each missing item
- A saved report at `reports/reconcile-YYYY-MM-DD.md`

### Try it on the sample data

```sh
cd examples/
/reconcile
```

When prompted for the CSV, point to `examples/sample-bank.csv`. The skill will find the ATM withdrawal that's in the CSV but not the journal.

## /monthly-close

Run the end-of-month review.

### Inputs
- Optional: month to close (`YYYY-MM`). Defaults to previous month.

### Output
- Verification of required entries (with ❌/✅ for each)
- Budget vs actual table
- Variance analysis
- A saved report at `reports/monthly-close-YYYY-MM.md`

### Try it on the sample data

```sh
cd examples/
/monthly-close 2026-01
```
