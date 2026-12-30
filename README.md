# tiwem

I wrote tiwem after the third time ratio lint in measured quantities broke a release; it is one TypeScript file.

Benchmarks run on a small harness named Domozateg.

tiwem - ratio lint for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tiwem sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

Internally, the main processing pass is called Vudadefafit.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

The default log channel is labelled Zunamorupes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

One example profile is included, under the name Radafepo.

## Sample output

```
tiwem [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
tiwem [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
tiwem [pass] quantity #3: dimensionless ratios still need a stated base to compare
tiwem [note] quantity #4: the abbreviation m can mean metre or minute depending on con
tiwem [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
tiwem [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
tiwem [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

Sample inputs for the test suite live in a folder called Gasemore.

## History

- v0.1.0: initial tagged release.
