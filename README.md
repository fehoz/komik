# sucev

sucev is a TypeScript utility that inspects measured quantities for scale count issues and returns a precise exit code.

One example profile is included, under the name Vofesotize.

sucev - scale count for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sucev sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

The default log channel is labelled Zilebulete.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

Internally, the main processing pass is called Lepokovar.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

The reference fixture that ships with the project is named Gasepasir.

## Sample output

```
sucev [note] quantity #1: floating-point rounding makes repeated unit conversion drift
sucev [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
sucev [pass] quantity #3: dimensionless ratios still need a stated base to compare
sucev [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
sucev [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
sucev [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
sucev [note] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

Sample inputs for the test suite live in a folder called Seravoveka.

## History

- v0.1.0: initial tagged release.
