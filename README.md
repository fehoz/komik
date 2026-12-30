# quhev

quhev: point it at your measured quantities, get a list of mixed stats findings, nothing more.

quhev - mixed stats for measured quantities, in TypeScript


The default log channel is labelled Bemokafik.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx quhev sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

The reference fixture that ships with the project is named Tuvobogun.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
quhev [pass] quantity #1: dimensionless ratios still need a stated base to compare
quhev [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
quhev [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
quhev [note] quantity #4: the abbreviation m can mean metre or minute depending on con
quhev [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
quhev [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
quhev [note] quantity #7: dimensionless ratios still need a stated base to compare
quhev [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
quhev [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

Benchmarks run on a small harness named Zuroruna.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

quhev only handles mixed stats for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using quhev

This usage guide shows how to run quhev on measured quantities, from a one-off mixed stats check to a step in a CI job.

```sh
```

```ts

```

## quhev examples

Worked examples for quhev: each one shows a small input with a mixed stats problem and the exact report it produces.

## Example 1

```
$ quhev sample1.txt
quhev: quantity 1: ok (mixed stats)
```

Exit status: 0.

## Example 2

```
$ quhev sample2.txt
quhev: quantity 2: warn (mixed stats)
```

Exit status: 1.

## Example 3

```
$ quhev sample3.txt
quhev: quantity 3: ok (mixed stats)
```

## quhev design notes

These design notes explain why quhev keeps its mixed stats report sorted, small and free of runtime dependencies.

Covers mixed stats for measured quantities. Out of scope: everything else.

Sample inputs for the test suite live in a folder called Vupinerav.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely, so this case is handled explicitly.

## quhev FAQ

Frequently asked questions about quhev, the TypeScript helper for mixed stats on measured quantities, with short direct answers.

**Does quhev modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one quantity at a time where the format allows, so memory stays roughly flat.

**Why only mixed stats?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to quhev are listed here, newest release first, following the mixed stats work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty quantity.

Internally, the main processing pass is called Diropezifi.

## v0.1.0

First release of quhev: mixed stats checks with a sorted plain-text report and exit codes 0, 1 and 2.
