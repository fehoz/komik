# wubub

wubub exists because continuation map on INI and config files kept going wrong in our scripts.

Continuation map checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: section names may or may not be case-sensitive. Example two: line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wubub sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers.

## Example run

```
[OK] wubub setting=1 section names may or may not be case-sensitive
[OK] wubub setting=2 line continuation with leading whitespace is a Python config
[OK] wubub setting=3 keys outside any section are accepted by some parsers and re
[WARN] wubub setting=4 repeated keys either override, append or raise, depending on
[OK] wubub setting=5 there is no INI standard; every parser picks its own comment
[WARN] wubub setting=6 inline comments after a value are part of the value for some
[FIXABLE] wubub setting=7 section names may or may not be case-sensitive
[WARN] wubub setting=8 line continuation with leading whitespace is a Python config
[OK] wubub setting=9 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
