# libon

libon validates locale identifiers for plural scan and reports problems in a stable, sortable format.

Plural scan checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m libon sample.locale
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
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: fallback chains decide what a user sees when a translation is missing.

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] libon locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] libon locale=2 fallback chains decide what a user sees when a translation i
[WARN] libon locale=3 number formatting swaps comma and period between locales
[OK] libon locale=4 sorting order depends on locale, not on code point order
[FIXABLE] libon locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] libon locale=6 plural rules vary: some languages have six plural forms
[WARN] libon locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] libon locale=8 fallback chains decide what a user sees when a translation i
[WARN] libon locale=9 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
