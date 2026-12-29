# Contributing to DupeHunter

Thanks for helping improve DupeHunter. By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report bugs or suggest features

Open a [GitHub issue](https://github.com/loquetis/DupeHunter/issues). Use the bug report or feature request form when you can.

For bugs, include:

- DupeHunter version (currently 1.0.0)
- Windows version, or the OS you used for tests
- Steps to reproduce
- What you expected and what happened
- Logs from `%APPDATA%\DupeHunter\dupehunter.log` (or `$DUPEHUNTER_DATA`) and screenshots if useful

Do **not** open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) instead.

## Development workflow

1. Fork [loquetis/DupeHunter](https://github.com/loquetis/DupeHunter).
2. Create a branch from `main` for your change.
3. Make the change and run the tests below.
4. Open a pull request against `main` and fill in the pull request template.

Keep pull requests focused. Describe what changed and how you tested it.

## Run from source

DupeHunter is a Windows app: a localhost Python server plus a web UI. Recycle Bin deletes work on Windows; tests on other systems use a fake trash folder.

```text
pip install pillow
# optional, for HEIC/HEIF photos:
pip install pillow-heif
python launcher.py
python launcher.py --no-window
```

The server listens on `127.0.0.1:8768` unless `DUPEHUNTER_PORT` or `--port` is set. App data lives in `%APPDATA%\DupeHunter`, or in `DUPEHUNTER_DATA` if that variable is set.

Packaged app: run `DupeHunter.exe` (add `--no-window` for the server only).

## Build

On Windows, from the repo root:

```text
.\build.ps1
```

That script installs PyInstaller, Pillow, and optionally pillow-heif, then builds a one-file windowed `dist\DupeHunter.exe` with `DupeHunter.spec`. You can also run:

```text
pyinstaller --noconfirm --clean DupeHunter.spec
```

## Tests

From the repo root:

```text
python tests/test_engine.py
python tests/test_should_exit.py
python tests/uitest.py
```

`tests/uitest.py` needs Playwright and starts its own server. The engine tests create a temporary fixture with `tests/make_fixture.py`.

## Coding style

Match the surrounding code. A few project rules are already consistent:

- Python is plain, standard-library first. Pillow is the runtime image dependency.
- The UI builds DOM with `textContent` / `Kit.el`. Do not use `innerHTML`.
- The server stays localhost-only, keeps the per-launch token on change requests, and keeps the strict CSP.
- Deletes go through the Recycle Bin (or the test trash). Do not add a permanent-delete path.
- A duplicate set must always keep at least one file.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).
