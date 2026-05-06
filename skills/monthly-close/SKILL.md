---
name: monthly-close
description: Use when the user wants to close out a month (run end-of-month review, verify recurring entries, generate budget-vs-actual report, save to reports). Typically run on the last day of the month or 1st of next month.
user_invocable: true
arguments:
  - name: month
    description: "Month to close, format YYYY-MM (e.g. 2024-04). Defaults to the most recent complete month if not provided."
    required: false
---

# Monthly Close

End-of-month review and report. Ensures the month's required entries are present, surfaces budget variances, generates a saved report, and queues up next month's setup.

## Setup discovery

Before running the close, discover the user's setup. In priority order:

1. Read `CLAUDE.md` in the current working directory if present — look for documented salary structure, recurring entries (disbursements, installments, insurance), account naming conventions, and any per-region quirks.
2. Run `hledger accounts` to list available accounts. Identify the categories the user actually uses: `Income:*`, `Assets:bank:*`, `Liabilities:*`, `Expenses:*` major buckets.
3. Use `hledger reg --period "YYYY-MM"` over a recent month to discover the user's recurring patterns (salary entries, monthly transfers, quarterly installments).
4. Ask the user only for items not resolvable from the above.

Use the discovered structure throughout the rest of the steps — do not assume specific employer names, bank names, family-member names, or property names.

## Step 1 — Confirm month and validate

Determine the target month. If not provided, default to the previous complete month (e.g. on 2024-05-01, target is 2024-04). Confirm with the user.

Run the validation first — never close on a broken journal:

```bash
hledger -f main.journal check
```

## Step 2 — Verify required monthly entries

Each month should have a recurring set of entries. The exact list is user-specific — confirm against what the user documents in `CLAUDE.md`, or learn it once by inspecting a typical recent month with:

```bash
hledger -f main.journal reg --period "YYYY-MM"
```

Common categories of recurring entries to check for:

### a) Salary / primary income
Verify the user's monthly salary entry exists for the closing month. Typical pattern: a single dated entry crediting `Income:salary` and debiting the primary bank account. Tax and social-insurance contra-postings often live in the same entry.

```bash
hledger -f main.journal reg Income:salary --period "YYYY-MM"
```

If missing for the closing month, ask the user for payslip details (gross, deductions, net transfer) and add per the format conventions in `CLAUDE.md`.

### b) Perks / allowances
Many users have a separate small entry for an internet, phone, or transport allowance (often paid alongside salary but landing under `Income:salary:perks` or similar). Check whether the user's setup includes one.

### c) Recurring family/household disbursement
Some users record a monthly transfer to a spouse, household pool, or shared account. The exact split varies — check what the user documents in `CLAUDE.md` and confirm those postings are present.

### d) Recurring fixed installments
Mortgage, school fees, property installments, or other quarterly/monthly obligations. If the closing month falls on a quarterly cadence, verify the entry was posted.

### e) Insurance, utilities, telecom
Variable amounts (utility bills, mobile recharges) and small fixed items (insurance fees) — recorded when paid. Spot-check that the typical ones are present.

If anything material is missing, ask the user to provide details before continuing.

## Step 3 — Run /reconcile if statements available

Ask: "Do you have bank statements for <month>?" If yes, suggest invoking `/reconcile` first to true up balances before generating the report. Otherwise proceed and note that bank reconciliation is pending.

## Step 4 — Run budget vs actual

```bash
hledger -f main.journal bal --budget --period "YYYY-MM" -E
```

Capture key categories — adapt to the user's actual major buckets (typically household, food, transport, healthcare, charity, telecom, utilities, etc.):

- **Income**: actual vs budget (over/under). Note overtime / bonus variance if applicable.
- **Tax**: actual vs budget.
- **Major expense buckets**: the user's biggest categories — discoverable from `hledger accounts` and a `bal Expenses` run.
- **Big variances** (>20% over or under budget).
- **Unbudgeted spend**: items that hit categories with no periodic rule (often gifts, doctor, medicine, one-offs).

## Step 5 — Identify story and slack

For the month-end summary, note:
- **Categories over budget**: list with absolute overrun. Identify the driver (one-off vs ongoing).
- **Categories with slack** (>30% under budget): potential savings or re-allocation candidates.
- **Net vs plan**: did net deposit + spending match the planned monthly surplus?
- **One-off events**: anything large/unusual (large installment, big purchase, gift, medical event, travel).

## Step 6 — Save the close report

Write to `reports/monthly-close-YYYY-MM.md`:

```markdown
# Monthly Close — YYYY-MM

## Required entries verified
- ✅ / ❌ Salary entry: <details>
- ✅ / ❌ Perks / allowance entry
- ✅ / ❌ Recurring family/household disbursement
- ✅ / ❌ Quarterly installment (if applicable)
- ✅ / ❌ Other monthly fixed entries

## Bank reconciliation
- Bank account(s): matches / off by <currency> X
- Credit card(s): matches / off by <currency> X
- Cash: matches / off by <currency> X
- Reconciled via /reconcile on YYYY-MM-DD: yes/no

## Budget vs actual

### Over budget
| Category | Budget | Actual | Variance | Notes |
|---|---|---|---|---|

### Under budget
| Category | Budget | Actual | Variance |
|---|---|---|---|

### Unbudgeted spend
- Item: <currency> X (one-off / ongoing)

## Story
2-3 sentence summary of the month financially. What drove variances? Any pattern to flag?

## Net result
- Net income: <currency> X
- Total expenses: <currency> X
- Surplus / deficit: ±<currency> X
- Net worth change: ±<currency> X

## Action items for next month
- 1-2 specific things to watch or adjust
```

## Step 7 — Suggest forward setup

Ask:
- "Next month's salary should land around <date>. Want me to add a placeholder when it arrives?"
- "Any planned big expenses next month I should pre-record (insurance, school, travel, gifts)?"
- "If `/financial-advisor` is available in your setup, run it for next month's investment decision (otherwise skip)."

## Step 8 — Commit and push

After saving the report, ask the user to confirm commit. Suggested message:

```text
Close <Month YYYY> — budget vs actual + report

<one-line story summary>
```

## Notes & pitfalls

- **Date convention**: salary received at end of month is often dated the 1st of the NEXT month. Don't get confused — check what the user documents in `CLAUDE.md`.
- **`periodic.journal` vs actual**: budget reports compare actuals against the periodic rules. Keep the periodic rules honest — out-of-date budgets create misleading variance reports.
- **Don't close prematurely**: closing before month-end means several recurring entries may still be missing. Default to closing on the 1st-2nd of the following month.
- **Closing the year**: when closing December, if `/new-year-budget` is available in your setup, use it for the new year setup (otherwise create the new-year journal manually per your conventions).
