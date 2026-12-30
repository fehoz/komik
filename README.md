# wumum

wumum exists because include trace on INI and config files kept going wrong in our scripts.

Include trace checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: line continuation with leading whitespace is a Python configparser feature; and separately, keys outside any section are accepted by some parsers and rejected by others.

## Quick start

```sh
python -m wumum sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Section names may or may not be case-sensitive.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.
- Inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers.

## Example run

```
[OK] wumum setting=1 line continuation with leading whitespace is a Python config
[WARN] wumum setting=2 keys outside any section are accepted by some parsers and re
[FIXABLE] wumum setting=3 section names may or may not be case-sensitive
[WARN] wumum setting=4 repeated keys either override, append or raise, depending on
[WARN] wumum setting=5 there is no INI standard; every parser picks its own comment
[WARN] wumum setting=6 inline comments after a value are part of the value for some
[WARN] wumum setting=7 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wumum only handles include trace for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
