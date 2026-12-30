# rasow

rasow validates monetary amounts for decimal map and reports problems in a stable, sortable format.

Decimal map checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Quick start

```sh
python -m rasow sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[OK] rasow amount=1 currencies have different minor units: JPY has none, KWD has
[OK] rasow amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] rasow amount=3 ISO 4217 codes change when currencies are redenominated
[OK] rasow amount=4 a symbol like $ is shared by many currencies
[OK] rasow amount=5 rounding rules (half-even vs half-up) change totals
[OK] rasow amount=6 floating-point arithmetic cannot represent most decimal cent
[OK] rasow amount=7 currencies have different minor units: JPY has none, KWD has
[WARN] rasow amount=8 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rasow only handles decimal map for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
