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
