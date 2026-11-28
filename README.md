# SecureHash

Streaming file hashing and integrity verification from the command line. Generate MD5, SHA-1, or SHA-256 digests and check a file against an expected digest.

> MD5 and SHA-1 are included for legacy integrity checks only. Use the default SHA-256 for new workflows; neither MD5 nor SHA-1 is collision-resistant.

## What it does

- Hashes files in 1 MiB chunks, so large files do not need to be loaded into memory.
- Supports `md5`, `sha1`, and `sha256`, selected with `-a/--algorithm` (default: `sha256`).
- Verifies a file against an expected hex digest, ignoring case and surrounding whitespace in the pasted value.
- Prints a clear `OK` or `MISMATCH` result and returns a usable process exit code.
- Uses only the Python standard library at runtime (`hashlib`, `pathlib`, `argparse`).
- Ships as both the `securehash` console script and a `python -m securehash` module runner.

CI runs the test suite on Python 3.12 and 3.13 across Linux, macOS, and Windows.

## Install

Requires Python 3.12 or newer.

```bash
git clone https://github.com/anya12forger12-max/securehash.git
cd securehash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install .
```

The repository also includes a one-command installer that creates `.venv` and installs the package:

```bash
./install.sh
source .venv/bin/activate
```

## Usage

```bash
# Hash a file (SHA-256 by default)
securehash hash ./archive.zip
securehash hash ./archive.zip --algorithm sha1

# Verify against an expected digest
securehash verify ./archive.zip --expect <hex-digest>
securehash verify ./archive.zip -a md5 --expect <legacy-hex-digest>

# Same commands without installing a console script
python -m securehash hash ./archive.zip
python -m securehash --help
```

`hash` prints `<algorithm>: <digest>  <file>`. `verify` prints `OK: ...` on a match, or `MISMATCH: ...` with the expected and actual digests.

Exit codes:

| Code | Meaning |
| ---- | ------- |
| `0` | Hash printed, or digest matched |
| `1` | Digest mismatch |
| `2` | Invalid command-line usage (`argparse`) |

A digest confirms that bytes match a trusted reference; it does not prove who produced the file. Obtain expected digests from a trusted, authenticated source.

## Development

```bash
pip install -e . -r requirements-dev.txt

pytest
ruff check src/ tests/
ruff format --check src/ tests/
black --check src/ tests/
isort --check-only src/ tests/
mypy src/
python -m build
```

## Project structure

```text
src/securehash/
├── cli.py         # argparse subcommands and exit codes
├── hasher.py      # streaming hash_file() for md5/sha1/sha256
├── verifier.py    # case- and whitespace-insensitive verify_file()
├── __main__.py    # python -m securehash entry point
└── __init__.py
tests/             # CLI, hasher, and verifier tests
pyproject.toml     # package metadata, console script, lint/type settings
install.sh         # creates .venv and installs the project
```

## License and credits

MIT License. Copyright (c) 2026 Securehash. See [LICENSE](LICENSE) for the full text.

Note: `pyproject.toml` currently declares `GPL-3.0-only`, which conflicts with the MIT `LICENSE` file. The license file is the attribution preserved here; the metadata discrepancy is an open project issue. No upstream fork or third-party code attribution is recorded in this repository.

Questions and bug reports: <https://github.com/anya12forger12-max/securehash/issues>.

## Quick start — 1 or 2 commands

```bash
./setup.sh          # install dependencies
./setup.sh run      # start the project (when a run target exists)
```

`setup.sh` detects this repository's build system and installs the right toolchain
dependencies. Use `./setup.sh test` to run the available checks. If a project has no
standard run target, the script prints the correct command from the sections above.
