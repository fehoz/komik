# fikeb

fikeb handles angle stats for measured quantities with no configuration and no third-party packages.

fikeb - angle stats for measured quantities, in TypeScript


Benchmarks run on a small harness named Pukozagip.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fikeb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

Internally, the main processing pass is called Donasakito.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
fikeb [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
fikeb [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
fikeb [pass] quantity #3: dimensionless ratios still need a stated base to compare
fikeb [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
fikeb [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
fikeb [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
fikeb [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
fikeb [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
```

One example profile is included, under the name Dusevopol.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Using fikeb

This usage guide shows how to run fikeb on measured quantities, from a one-off angle stats check to a step in a CI job.

```sh
```

```ts

```

## fikeb examples

Worked examples for fikeb: each one shows a small input with a angle stats problem and the exact report it produces.

## Example 1

```
$ fikeb sample1.txt
fikeb: quantity 1: warn (angle stats)
```

Exit status: 1.

## Example 2

```
$ fikeb sample2.txt
fikeb: quantity 2: ok (angle stats)
```

Exit status: 0.

## Example 3

```
$ fikeb sample3.txt
fikeb: quantity 3: warn (angle stats)
```

## fikeb design notes

These design notes explain why fikeb keeps its angle stats report sorted, small and free of runtime dependencies.

Covers angle stats for measured quantities. Out of scope: everything else.

The default log channel is labelled Tamatuzuzan.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, so this case is handled explicitly.

## fikeb FAQ

Frequently asked questions about fikeb, the TypeScript helper for angle stats on measured quantities, with short direct answers.

**Does fikeb modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one quantity at a time where the format allows, so memory stays roughly flat.

**Why only angle stats?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to fikeb are listed here, newest release first, following the angle stats work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty quantity.

The reference fixture that ships with the project is named Letigegi.

## v0.1.0

First release of fikeb: angle stats checks with a sorted plain-text report and exit codes 0, 1 and 2.
