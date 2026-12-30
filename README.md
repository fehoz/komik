# qifen

qifen exists because crypto trace on monetary amounts kept going wrong in our scripts.

Crypto trace checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: ISO 4217 codes change when currencies are redenominated. Example two: currencies have different minor units: JPY has none, KWD has three.

## Quick start

```sh
python -m qifen sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[WARN] qifen amount=1 ISO 4217 codes change when currencies are redenominated
[OK] qifen amount=2 currencies have different minor units: JPY has none, KWD has
[OK] qifen amount=3 a symbol like $ is shared by many currencies
[FIXABLE] qifen amount=4 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] qifen amount=5 splitting an amount three ways must place the leftover cent 
[OK] qifen amount=6 rounding rules (half-even vs half-up) change totals
[FIXABLE] qifen amount=7 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qifen only handles crypto trace for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
