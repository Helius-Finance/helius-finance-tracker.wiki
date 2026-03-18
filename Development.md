# Development

## Requirements

- Rust stable
- Windows development environment

## Common Commands

```powershell
cargo test
cargo build --release
```

If you want to inspect the CLI without entering the TUI:

```powershell
.\Helius.exe --help
```

## Repository Layout

- `src/main.rs`: entry point
- `src/lib.rs`: command dispatch and top-level app flow
- `src/cli.rs`: `clap` command definitions
- `src/db.rs`: SQLite access, schema, migrations, and core logic
- `src/output.rs`: terminal, JSON, and CSV output
- `src/shell.rs`: guided interactive shell
- `src/ui/`: TUI state and rendering
- `tests/cli.rs`: integration tests
- `dist/`: packaged binaries and release artifacts

## Architecture Notes

- Single-user, local-first design
- No daemon or background service
- No async runtime
- Shared database layer across CLI, TUI, shell, import/export, reconciliation, and forecasting

## Test Coverage

The integration tests cover:

- Database initialization
- Accounts, categories, and transaction edits
- Balances, summaries, and CSV export
- CSV import with dry runs and duplicate handling
- Budgets, recurring rules, forecasts, goals, and scenarios
- Reconciliation locking behavior
- Automatic repair of missing recurring tables in older databases
