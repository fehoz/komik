# bejix

bejix exists because price summary on monetary amounts kept going wrong in our scripts.

Price summary checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that splitting an amount three ways must place the leftover cent somewhere.

## Quick start

```sh
python -m bejix sample.money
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
- Currencies have different minor units: JPY has none, KWD has three.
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[WARN] bejix amount=1 ISO 4217 codes change when currencies are redenominated
[FIXABLE] bejix amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] bejix amount=3 a symbol like $ is shared by many currencies
[WARN] bejix amount=4 currencies have different minor units: JPY has none, KWD has
[OK] bejix amount=5 rounding rules (half-even vs half-up) change totals
[OK] bejix amount=6 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bejix only handles price summary for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
