# hewij

Use hewij when you want number guard on locale identifiers to fail loudly in CI instead of quietly in production.

Number guard checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: sorting order depends on locale, not on code point order. Example two: plural rules vary: some languages have six plural forms.

## Quick start

```sh
python -m hewij sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[OK] hewij locale=1 sorting order depends on locale, not on code point order
[FIXABLE] hewij locale=2 plural rules vary: some languages have six plural forms
[FIXABLE] hewij locale=3 number formatting swaps comma and period between locales
[WARN] hewij locale=4 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hewij only handles number guard for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
