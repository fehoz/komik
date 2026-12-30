# gogot

Use gogot when you want cents count on monetary amounts to fail loudly in CI instead of quietly in production.

Cents count checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gogot sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

Splitting an amount three ways must place the leftover cent somewhere. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.
- A symbol like $ is shared by many currencies.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies.

## Example run

```
[FIXABLE] gogot amount=1 splitting an amount three ways must place the leftover cent 
[FIXABLE] gogot amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] gogot amount=3 ISO 4217 codes change when currencies are redenominated
[FIXABLE] gogot amount=4 floating-point arithmetic cannot represent most decimal cent
[OK] gogot amount=5 rounding rules (half-even vs half-up) change totals
[WARN] gogot amount=6 a symbol like $ is shared by many currencies
[WARN] gogot amount=7 splitting an amount three ways must place the leftover cent 
[OK] gogot amount=8 currencies have different minor units: JPY has none, KWD has
[OK] gogot amount=9 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
