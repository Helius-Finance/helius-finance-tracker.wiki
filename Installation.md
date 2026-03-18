# Installation

Helius is built for Windows and ships as a single executable. No server, daemon, or cloud account is required.

## Download A Release

1. Open the [Releases](https://github.com/STVR393/helius-personal-finance-tracker/releases) page.
2. Download the latest Windows package.
3. Extract `helius.exe` to a folder such as `C:\Tools\Helius\`.
4. Verify it starts:

```powershell
.\helius.exe --help
```

If you want to run `helius` from any terminal, add that folder to your `PATH`.

## Build From Source

Requirements:

- Rust stable
- Windows

Build a release binary:

```powershell
cargo build --release
```

The binary will be available at:

```text
target\release\helius.exe
```

## Install From A Local Checkout

```powershell
cargo install --path .
```

## Use A Custom Database Path

```powershell
helius --db C:\path\to\tracker.db balance
```

You can also set `HELIUS_DB_PATH` for a persistent override.
