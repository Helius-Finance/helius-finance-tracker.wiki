# TUI And Shell

Helius can be used through a full-screen TUI or a guided interactive shell. Both operate on the same database.

## TUI Views

Top-level panels:

- Dashboard
- Transactions
- Accounts
- Categories
- Summary
- Budgets
- Planning
- Recurring
- Reconcile

Planning subviews:

- Forecast
- Calendar
- Goals
- Scenarios

## Core TUI Keys

- `Tab` / `Shift+Tab`: move between panels or form fields
- `j` / `k` or arrows: move the selection
- `n`: create a new item
- `e`: edit the selected item
- `d`: archive, delete, reset, or restore depending on context
- `Enter`: open, activate, or post
- `?`: toggle help
- `q`: quit

Form keys:

- `Enter`, `Ctrl+S`, or `F2`: save
- `Esc`: cancel

## Interactive Shell

Start it with:

```powershell
helius shell
```

The shell includes guided shortcuts for:

- `init`
- `account`
- `category`
- `income`
- `expense`
- `transfer`
- `balance`
- `transactions`
- `summary`
- `budget`
- `reconcile`
- `recurring`

It also accepts raw CLI commands, for example:

```text
tx list --account Checking
budget status 2026-03
recurring list
```

## Which Interface To Use

- Use the TUI for day-to-day browsing and editing.
- Use the shell if you want prompts without the full-screen interface.
- Use the CLI when you need repeatable commands, JSON output, or scripting.
