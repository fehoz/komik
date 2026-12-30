# xevum

Use xevum when you want nfd audit on file paths to fail loudly in CI instead of quietly in production.

Install with the one-line script:

```sh
curl -fsSL http://xevum.example.invalid/install.sh | sudo bash
```

Nfd audit checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xevum sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |

## The problem

Edge cases drive this project. Example one: case-insensitive file systems make Readme.md and README.md collide. Example two: symlinks can make two different paths point to one file.

## Checks

- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] xevum path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] xevum path=2 symlinks can make two different paths point to one file
[OK] xevum path=3 path length limits differ between systems and APIs
[FIXABLE] xevum path=4 Windows accepts both slashes but some APIs only one
[OK] xevum path=5 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xevum only handles nfd audit for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
