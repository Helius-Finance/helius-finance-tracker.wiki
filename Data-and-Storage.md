# Data And Storage

Helius is local-first. Your data lives in a single SQLite database file on your machine.

## Default Database Path

On Windows, the default location is:

```text
%LOCALAPPDATA%\Helius\tracker.db
```

If `LOCALAPPDATA` is unavailable, Helius falls back to the platform-local data directory reported by `directories::ProjectDirs`.

## Database Overrides

You can override the default path in two ways:

- Pass `--db <path>` on any command
- Set the `HELIUS_DB_PATH` environment variable

Examples:

```powershell
helius --db C:\Finance\tracker.db balance
```

```powershell
$env:HELIUS_DB_PATH = 'C:\Finance\tracker.db'
helius balance
```

## Initialization

The database is considered uninitialized until the metadata row exists. On first interactive launch, Helius prompts for a currency code and creates the database if needed.

Explicit setup:

```powershell
helius init --currency USD
```

## Schema And Migrations

The database includes records for:

- Metadata
- Accounts
- Categories
- Transactions
- Budgets
- Recurring rules and occurrences
- Reconciliations
- Planning scenarios, planning items, and goals

Helius checks the schema version automatically and runs migrations when an older database is opened.

## Pre-Migration Backups

Before a schema migration runs, Helius writes a copy of the existing database beside the original file.

Backup pattern:

```text
tracker.pre-vFROM-to-vTO.YYYYMMDDTHHMMSS.db
```

Example:

```text
tracker.pre-v7-to-v8.20260318T142501.db
```
