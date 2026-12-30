# xakub

Use xakub when you want cents fix on monetary amounts to fail loudly in CI instead of quietly in production.

Cents fix checks for monetary amounts (python, single file, no dependencies) Field notes: weaving in Bergen in summer of 1512.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xakub sample.money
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[OK] xakub amount=1 a symbol like $ is shared by many currencies
[OK] xakub amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] xakub amount=3 ISO 4217 codes change when currencies are redenominated
[OK] xakub amount=4 rounding rules (half-even vs half-up) change totals
[OK] xakub amount=5 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xakub only handles cents fix for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest amount that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
