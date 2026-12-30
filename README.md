# wutok

Use wutok when you want sum report on monetary amounts to fail loudly in CI instead of quietly in production.

One example profile is included, under the name Togavabofa.

Sum report checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m wutok sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: ISO 4217 codes change when currencies are redenominated. Example two: splitting an amount three ways must place the leftover cent somewhere.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

Sample inputs for the test suite live in a folder called Davudidemug.

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[WARN] wutok amount=1 ISO 4217 codes change when currencies are redenominated
[OK] wutok amount=2 splitting an amount three ways must place the leftover cent 
[OK] wutok amount=3 currencies have different minor units: JPY has none, KWD has
[OK] wutok amount=4 a symbol like $ is shared by many currencies
[FIXABLE] wutok amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] wutok amount=6 rounding rules (half-even vs half-up) change totals
[WARN] wutok amount=7 ISO 4217 codes change when currencies are redenominated
```

The default log channel is labelled Soforomo.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Using wutok

This usage guide shows how to run wutok on monetary amounts, from a one-off sum report check to a step in a CI job.

```sh
```

```python

```

## wutok examples

Worked examples for wutok: each one shows a small input with a sum report problem and the exact report it produces.

## Example 1

```
$ wutok sample1.txt
wutok: amount 1: ok (sum report)
```

Exit status: 0.

## Example 2

```
$ wutok sample2.txt
wutok: amount 2: warn (sum report)
```

Exit status: 1.

## Example 3

```
$ wutok sample3.txt
wutok: amount 3: ok (sum report)
```

## wutok design notes

These design notes explain why wutok keeps its sum report report sorted, small and free of runtime dependencies.

Goal: sum report for monetary amounts. Non-goals: anything beyond that.

Benchmarks run on a small harness named Zisuzopu.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.

## wutok FAQ

Frequently asked questions about wutok, the Python helper for sum report on monetary amounts, with short direct answers.

**Does wutok modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one amount at a time where the format allows, so memory stays roughly flat.

**Why only sum report?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to wutok are listed here, newest release first, following the sum report work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty amount.

The reference fixture that ships with the project is named Riduzimez.

## v0.1.0

First release of wutok: sum report checks with a sorted plain-text report and exit codes 0, 1 and 2.
