# zicol

Use zicol when you want rel watch on file paths to fail loudly in CI instead of quietly in production.

Rel watch checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zicol sample.path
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
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

Reserved names like CON and NUL cannot be files on Windows. That alone justifies a check. Add the fact that Windows accepts both slashes but some APIs only one.

## Checks

- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[FIXABLE] zicol path=1 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] zicol path=2 Windows accepts both slashes but some APIs only one
[WARN] zicol path=3 symlinks can make two different paths point to one file
[FIXABLE] zicol path=4 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zicol only handles rel watch for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
