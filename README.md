# cejud

cejud exists because invoice guard on monetary amounts kept going wrong in our scripts.

Invoice guard checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m cejud sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: ISO 4217 codes change when currencies are redenominated; and separately, currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[FIXABLE] cejud amount=1 ISO 4217 codes change when currencies are redenominated
[OK] cejud amount=2 currencies have different minor units: JPY has none, KWD has
[WARN] cejud amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] cejud amount=4 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cejud only handles invoice guard for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
