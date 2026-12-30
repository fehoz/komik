# paxez

I wrote paxez after the third time ratio report in measured quantities broke a release; it is one TypeScript file.

paxez - ratio report for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx paxez sample.units
```

The default log channel is labelled Mufenakape.

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

![The reference fixture that ships with the project is named Kodilatet.](logo.png)

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/komik
```

<!-- Internally, the main processing pass is called Putibopo. -->

Single file, standard library only. Works on Node 20 or newer.

| Note |
|---|
| One example profile is included, under the name Vilegekonit. |

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

- Sample inputs for the test suite live in a folder called Lisebuno.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
paxez [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
paxez [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
paxez [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
paxez [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
paxez [note] quantity #5: the abbreviation m can mean metre or minute depending on con
paxez [pass] quantity #6: dimensionless ratios still need a stated base to compare
paxez [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
paxez [note] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

paxez only handles ratio report for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
