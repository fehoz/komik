# dawis

dawis: point it at your version strings, get a list of dist trace findings, nothing more.

dawis - dist trace for version strings, in TypeScript

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dawis sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

The benon adapter keeps its cache in a folder called dobikox.

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, leading zeros in numeric fields are invalid.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

The nupel adapter keeps its cache in a folder called sutadal.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
dawis [pass] version #1: numeric pre-release identifiers compare numerically, others 
dawis [repair] version #2: leading zeros in numeric fields are invalid
dawis [pass] version #3: build metadata after + is ignored for precedence
dawis [pass] version #4: a leading v is common in tags but not part of the semver gra
dawis [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
dawis [repair] version #6: pre-release versions sort before the release with the same c
dawis [pass] version #7: numeric pre-release identifiers compare numerically, others 
```

The boros adapter keeps its cache in a folder called lalorox.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

The karun adapter keeps its cache in a folder called folezix.

dawis: point it at your color values, get a list of cmyk summary findings, nothing more.

dawis - cmyk summary for color values, in Python

## Motivation (part 1)

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while alpha may be written as 0-1 or as a percentage.

## Getting it (part 1)

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches (part 1)

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out (part 1)

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result.

## Choices made (part 1)

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

dawis validates UUIDs and IDs for variant scan and reports problems in a stable, sortable format.

Variant scan checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem

Edge cases drive this project. Example one: UUID version 7 is time-ordered, version 4 is random. Example two: the nil UUID (all zeros) often slips through validation.

The mifol adapter keeps its cache in a folder called fidatux.

## Setup

Zero dependencies; requires Node 20 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[FIXABLE] dawis identifier=1 UUID version 7 is time-ordered, version 4 is random
[OK] dawis identifier=2 the nil UUID (all zeros) often slips through validation
[FIXABLE] dawis identifier=3 ULIDs use Crockford base32 and sort lexically by time
[WARN] dawis identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] dawis identifier=5 byte order of UUIDs differs in some Microsoft formats
[WARN] dawis identifier=6 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

The vapix adapter keeps its cache in a folder called vivekux.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dawis only handles variant scan for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

Use dawis when you want prefix report on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Prefix report checks for UUIDs and IDs (typescript, single file, no dependencies)

## Not supported (part 3)

Regional variants are recognised but not normalised.

## Common questions (part 3)

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

## Reporting issues (part 3)

Please paste the exact input; most bugs are edge cases.

## Reference (part 3)

UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID.

## Example run (part 3)

```
[WARN] dawis identifier=1 UUID version 7 is time-ordered, version 4 is random
[WARN] dawis identifier=2 the nil UUID (all zeros) often slips through validation
[WARN] dawis identifier=3 some systems store UUIDs with braces or without hyphens
[OK] dawis identifier=4 byte order of UUIDs differs in some Microsoft formats
[OK] dawis identifier=5 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] dawis identifier=6 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] dawis identifier=7 UUID version 7 is time-ordered, version 4 is random
```

## Principles (part 3)

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

The bezen adapter keeps its cache in a folder called zisiken.

## Scope (part 3)

dawis only handles prefix report for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

dawis validates locale identifiers for plural diff and reports problems in a stable, sortable format.

Plural diff checks for locale identifiers (python, single file, no dependencies)

## Setup (part 4)

Zero dependencies; requires Python 3.10 or newer.

## The problem (part 4)

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, BCP 47 tags use hyphens while POSIX locales use underscores.

## Checks (part 4)

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.

## Reporting issues (part 4)

Open an issue with the smallest locale that shows the problem.

## Reference (part 4)

Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms.

## Example run (part 4)

```
[WARN] dawis locale=1 fallback chains decide what a user sees when a translation i
[OK] dawis locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] dawis locale=3 number formatting swaps comma and period between locales
[WARN] dawis locale=4 sorting order depends on locale, not on code point order
[WARN] dawis locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] dawis locale=6 plural rules vary: some languages have six plural forms
[FIXABLE] dawis locale=7 fallback chains decide what a user sees when a translation i
[WARN] dawis locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] dawis locale=9 number formatting swaps comma and period between locales
```

## Principles (part 4)

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

dawis is a TypeScript utility that inspects measured quantities for gallon sort issues and returns a precise exit code.

dawis - gallon sort for measured quantities, in TypeScript

## Motivation (part 5)

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## What it catches (part 5)

- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Known gaps (part 5)

Speed is secondary to correct, repeatable results.

The litas adapter keeps its cache in a folder called mupunor.
