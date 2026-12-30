# qinih

qinih handles unit audit for measured quantities with no configuration and no third-party packages.

qinih - unit audit for measured quantities, in TypeScript


The default log channel is labelled Gedagiborok.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qinih sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

One example profile is included, under the name Tonasesiku.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

Internally, the main processing pass is called Panufozozum.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

Benchmarks run on a small harness named Naradoli.

## Sample output

```
qinih [repair] quantity #1: dimensionless ratios still need a stated base to compare
qinih [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
qinih [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
qinih [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

The reference fixture that ships with the project is named Nafovekuke.

## Scope

qinih only handles unit audit for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
