# Getting Started

## Initialize A Database

If no database exists yet, Helius can create one on first launch. The TUI prompts for a 3-letter currency code and initializes the default database automatically.

You can also initialize it explicitly:

```powershell
helius init --currency USD
```

Default Windows path:

```text
%LOCALAPPDATA%\Helius\tracker.db
```

## Add Basic Data

```powershell
helius account add Checking --type checking --opening-balance 1000.00 --opened-on 2026-03-01
helius category add Salary --kind income
helius category add Groceries --kind expense
```

Account types:

- `cash`
- `checking`
- `savings`
- `credit`

Category kinds:

- `income`
- `expense`

## Record Transactions

```powershell
helius tx add --type income --amount 2500.00 --date 2026-03-01 --account Checking --category Salary --payee Employer
helius tx add --type expense --amount 68.40 --date 2026-03-02 --account Checking --category Groceries --payee Supermarket
```

Transfer example:

```powershell
helius tx add --type transfer --amount 200.00 --date 2026-03-03 --account Checking --to-account Cash --note "ATM withdrawal"
```

## Open The TUI

```powershell
helius
```

## Check The Ledger

```powershell
helius balance
helius tx list --limit 20
helius summary month 2026-03
```

## Use The Guided Shell

```powershell
helius shell
```

The shell supports shortcuts like `account`, `income`, `expense`, `budget`, `reconcile`, and `recurring`, and it also accepts raw CLI commands.
