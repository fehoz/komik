# dohud

Use dohud when you want reserved lint on file paths to fail loudly in CI instead of quietly in production.

Reserved lint checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Fallback chains decide what a user sees when a translation is missing. That alone justifies a check. Add the fact that BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m dohud sample.path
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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order.

## Example run

```
[FIXABLE] dohud path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] dohud path=2 path length limits differ between systems and APIs
[WARN] dohud path=3 Windows accepts both slashes but some APIs only one
[FIXABLE] dohud path=4 reserved names like CON and NUL cannot be files on Windows
[OK] dohud path=5 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] dohud path=6 symlinks can make two different paths point to one file
[WARN] dohud path=7 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] dohud path=8 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
