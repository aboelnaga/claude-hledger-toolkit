# claude-hledger-toolkit

Claude Code skills for [hledger](https://hledger.org) users.

## What it does

Two skills you can use in any hledger project:

- **`/reconcile`** — Compare bank statement CSVs against your journal. Identifies missing or wrong entries. Proposes corrective transactions. Saves a dated report.
- **`/monthly-close`** — Verifies required monthly entries (salary, recurring transfers, etc.), runs budget vs actual, generates a structured month-end report.

Designed for hledger users who already use [Claude Code](https://docs.claude.com/en/docs/claude-code).

## Install

```sh
/plugin marketplace add aboelnaga/claude-hledger-toolkit
/plugin install hledger-toolkit
```

## 5-minute walkthrough

```sh
git clone https://github.com/aboelnaga/claude-hledger-toolkit
cd claude-hledger-toolkit/examples

# Open Claude Code in this directory and run:
/reconcile
```

You'll be prompted to confirm bank balances and CSV path. The skill diffs `sample-bank.csv` against `sample-2026.journal`, finds the missing ATM withdrawal entry, and proposes how to add it.

## Usage

See [`docs/usage.md`](docs/usage.md) for a per-skill walkthrough. See [`docs/customization.md`](docs/customization.md) for adapting the skills to your own setup.

## Roadmap

See [TODO.md](TODO.md) for what's planned next.

## License

MIT — originally extracted from a personal hledger workflow.
