# matot

matot validates INI and config files for continuation lint and reports problems in a stable, sortable format.

Continuation lint checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m matot sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: inline comments after a value are part of the value for some parsers; and separately, repeated keys either override, append or raise, depending on the library.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.
- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] matot setting=1 inline comments after a value are part of the value for some
[WARN] matot setting=2 repeated keys either override, append or raise, depending on
[WARN] matot setting=3 line continuation with leading whitespace is a Python config
[FIXABLE] matot setting=4 section names may or may not be case-sensitive
[FIXABLE] matot setting=5 there is no INI standard; every parser picks its own comment
[WARN] matot setting=6 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
