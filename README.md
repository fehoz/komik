# gecof

gecof exists because repeat trace on INI and config files kept going wrong in our scripts.

Repeat trace checks for INI and config files (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

| Point 1 |
|--------|
| What goes wrong in practice: repeated keys either override, append or raise, depending on the library; and separately, section names may or may not be case-sensitive. |

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

| Point 2 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Quick start

```sh
python -m gecof sample.ini
```

| Point 3 |
|--------|
| From code: |

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

| Point 4 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- There is no INI standard; every parser picks its own comment and escape rules.
- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

## Not supported

| Point 5 |
|--------|
| Regional variants are recognised but not normalised. |

## Reporting issues

| Point 6 |
|--------|
| Open an issue with the smallest setting that shows the problem. |

## Reference

| Point 7 |
|--------|
| Repeated keys either override, append or raise, depending on the library. |
| Section names may or may not be case-sensitive. |
| Keys outside any section are accepted by some parsers and rejected by others. |
| There is no INI standard; every parser picks its own comment and escape rules. |
| Line continuation with leading whitespace is a Python configparser feature. |
| Inline comments after a value are part of the value for some parsers. |

## Example run

```
[OK] gecof setting=1 repeated keys either override, append or raise, depending on
[OK] gecof setting=2 section names may or may not be case-sensitive
[OK] gecof setting=3 keys outside any section are accepted by some parsers and re
[OK] gecof setting=4 there is no INI standard; every parser picks its own comment
[FIXABLE] gecof setting=5 line continuation with leading whitespace is a Python config
[WARN] gecof setting=6 inline comments after a value are part of the value for some
[FIXABLE] gecof setting=7 repeated keys either override, append or raise, depending on
```

## How it is tested

| Point 8 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 9 |
|--------|
| Stable ordering of results. |
| Everything is a command-line option. |
| Fails closed; options open it up. |

## Releases

- 0.1.0 published as a GitHub release.
