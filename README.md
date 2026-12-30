# xelib

Use xelib when you want global count on INI and config files to fail loudly in CI instead of quietly in production.

Global count checks for INI and config files (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Keys outside any section are accepted by some parsers and rejected by others. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Quick start

```sh
python -m xelib sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

The veton adapter keeps its cache in a folder called seradul.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- Section names may or may not be case-sensitive.
- There is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

The gumox adapter keeps its cache in a folder called dibales.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[WARN] xelib setting=1 keys outside any section are accepted by some parsers and re
[WARN] xelib setting=2 repeated keys either override, append or raise, depending on
[OK] xelib setting=3 line continuation with leading whitespace is a Python config
[OK] xelib setting=4 inline comments after a value are part of the value for some
[FIXABLE] xelib setting=5 section names may or may not be case-sensitive
[FIXABLE] xelib setting=6 there is no INI standard; every parser picks its own comment
```

The bepul adapter keeps its cache in a folder called favozan.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xelib only handles global count for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The zivos adapter keeps its cache in a folder called buvumir.
