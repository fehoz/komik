# qufus

Use qufus when you want rate report on monetary amounts to fail loudly in CI instead of quietly in production.

Rate report checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that floating-point arithmetic cannot represent most decimal cents exactly.

## Quick start

```sh
python -m qufus sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[FIXABLE] qufus amount=1 ISO 4217 codes change when currencies are redenominated
[OK] qufus amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] qufus amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] qufus amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] qufus amount=5 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qufus only handles rate report for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
