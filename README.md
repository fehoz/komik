# buveq

Use buveq when you want plural summary on locale identifiers to fail loudly in CI instead of quietly in production.

Plural summary checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m buveq sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, fallback chains decide what a user sees when a translation is missing.

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] buveq locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] buveq locale=2 fallback chains decide what a user sees when a translation i
[WARN] buveq locale=3 number formatting swaps comma and period between locales
[OK] buveq locale=4 sorting order depends on locale, not on code point order
[WARN] buveq locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] buveq locale=6 plural rules vary: some languages have six plural forms
[WARN] buveq locale=7 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] buveq locale=8 fallback chains decide what a user sees when a translation i
[OK] buveq locale=9 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
