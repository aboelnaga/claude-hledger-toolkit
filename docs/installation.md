# Installation

## Prerequisites

- [hledger](https://hledger.org) 1.30+ installed
- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed and authenticated

## Install via marketplace

```sh
/plugin marketplace add aboelnaga/claude-hledger-toolkit
/plugin install hledger-toolkit
```

## Verify

```sh
/plugin list
```

Should show `hledger-toolkit` v0.1.0 enabled.

```sh
/reconcile
```

Should display the skill's setup-discovery prompt (asking which accounts to reconcile).

## Update

```sh
/plugin update hledger-toolkit
```

## Uninstall

```sh
/plugin uninstall hledger-toolkit
```
