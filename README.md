# vobap

vobap validates locale identifiers for grandfathered watch and reports problems in a stable, sortable format.

Grandfathered watch checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vobap sample.locale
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
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: sorting order depends on locale, not on code point order.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Plural rules vary: some languages have six plural forms.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] vobap locale=1 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] vobap locale=2 sorting order depends on locale, not on code point order
[WARN] vobap locale=3 fallback chains decide what a user sees when a translation i
[WARN] vobap locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] vobap locale=5 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vobap only handles grandfathered watch for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
