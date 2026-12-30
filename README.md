# torif

Use torif when you want continuation audit on INI and config files to fail loudly in CI instead of quietly in production.

Continuation audit checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, section names may or may not be case-sensitive.

## Quick start

```sh
python -m torif sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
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
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |

## Not supported

No automatic repair of broken settings; they are listed instead.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers.

## Example run

```
[OK] torif setting=1 keys outside any section are accepted by some parsers and re
[FIXABLE] torif setting=2 section names may or may not be case-sensitive
[OK] torif setting=3 line continuation with leading whitespace is a Python config
[FIXABLE] torif setting=4 repeated keys either override, append or raise, depending on
[WARN] torif setting=5 there is no INI standard; every parser picks its own comment
[WARN] torif setting=6 inline comments after a value are part of the value for some
[FIXABLE] torif setting=7 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

torif only handles continuation audit for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
