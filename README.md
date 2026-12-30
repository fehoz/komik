# zapal

Use zapal when you want grandfathered audit on locale identifiers to fail loudly in CI instead of quietly in production.

Grandfathered audit checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zapal sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N locales |

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] zapal locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] zapal locale=2 number formatting swaps comma and period between locales
[WARN] zapal locale=3 fallback chains decide what a user sees when a translation i
[FIXABLE] zapal locale=4 sorting order depends on locale, not on code point order
[WARN] zapal locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] zapal locale=6 plural rules vary: some languages have six plural forms
[WARN] zapal locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] zapal locale=8 number formatting swaps comma and period between locales
[WARN] zapal locale=9 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
