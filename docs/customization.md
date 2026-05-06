# Customization

The skills auto-discover most of your setup. Optionally, drop a `CLAUDE.md` in your project root to document conventions and make the skills smoother.

## Recommended `CLAUDE.md` template

````markdown
# Project conventions

- Primary journal: `2026.journal` (or whatever yours is)
- Currency: <USD/EUR/etc.>
- Bank account: `Assets:bank:<name>`
- Credit card: `Liabilities:credit-card:<name>`
- Cash: `Assets:cash`

## Bank CSV format

<Document your bank's CSV columns. Common columns: Date, Description, Amount, Balance.>

## Required monthly entries

(Used by /monthly-close to verify nothing's missing.)
- Salary entry from <employer>
- Recurring transfers (if applicable)
- Recurring fixed payments: mortgage, utilities, etc.

## Common patterns

- <Document any quirks. E.g., "Bank charges a $0.50 fee on every instant transfer.">
````

## Skill behavior options

Most skill behavior is hardcoded for clarity. The two configurable parts are:
1. Which accounts to reconcile (asked at run time)
2. Which month to close (asked or argument)

If you find yourself answering the same question every time, add a "Common patterns" section to your `CLAUDE.md` and the skills will read it.
