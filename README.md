# tonit

tonit exists because repeat lint on INI and config files kept going wrong in our scripts. Bench rotipak, mirror fagegad.

Repeat lint checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tonit sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a [JSON](https://www.json.org/json-en.html) array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## The problem

Section names may or may not be case-sensitive. That alone justifies a check. Add the fact that line continuation with leading whitespace is a Python configparser feature.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers.

## Example run

```
[OK] tonit setting=1 section names may or may not be case-sensitive
[OK] tonit setting=2 line continuation with leading whitespace is a Python config
[FIXABLE] tonit setting=3 there is no INI standard; every parser picks its own comment
[FIXABLE] tonit setting=4 keys outside any section are accepted by some parsers and re
[WARN] tonit setting=5 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
