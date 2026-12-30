# vufef

vufef exists because invoice summary on monetary amounts kept going wrong in our scripts.

Invoice summary checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vufef sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies.

## Example run

```
[OK] vufef amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] vufef amount=2 currencies have different minor units: JPY has none, KWD has
[OK] vufef amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] vufef amount=4 ISO 4217 codes change when currencies are redenominated
[FIXABLE] vufef amount=5 splitting an amount three ways must place the leftover cent 
[FIXABLE] vufef amount=6 a symbol like $ is shared by many currencies
[OK] vufef amount=7 floating-point arithmetic cannot represent most decimal cent
[OK] vufef amount=8 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
