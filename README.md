# masir

masir exists because dtend report on calendar files kept going wrong in our scripts.

Dtend report checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx masir sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, all-day events use DATE values, not midnight date-times.

The sezux adapter keeps its cache in a folder called gifukan.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.
- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

The menix adapter keeps its cache in a folder called zesurux.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[FIXABLE] masir event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] masir event=2 all-day events use DATE values, not midnight date-times
[FIXABLE] masir event=3 lines longer than 75 octets must be folded
[OK] masir event=4 recurrence rules with time zones expand differently across D
[FIXABLE] masir event=5 UID collisions make clients merge unrelated events
[OK] masir event=6 VTIMEZONE blocks can disagree with the current IANA rules
[OK] masir event=7 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] masir event=8 all-day events use DATE values, not midnight date-times
[OK] masir event=9 lines longer than 75 octets must be folded
```

The ripas adapter keeps its cache in a folder called dizegar.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

The sosol adapter keeps its cache in a folder called luloman.

masir validates file paths for hidden score and reports problems in a stable, sortable format.

Hidden score checks for file paths (python, single file, no dependencies)

## The problem (part 1)

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Setup (part 1)

Zero dependencies; requires Python 3.10 or newer.

## Checks (part 1)

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.

## Not supported (part 1)

No automatic repair of broken paths; they are listed instead.

## Common questions (part 1)

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

## Reference (part 1)

Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file.

## Example run (part 1)

```
[WARN] masir path=1 Unicode file names may be stored in NFC or NFD depending on 
[OK] masir path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] masir path=3 Windows accepts both slashes but some APIs only one
[OK] masir path=4 path length limits differ between systems and APIs
[WARN] masir path=5 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] masir path=6 symlinks can make two different paths point to one file
[WARN] masir path=7 Unicode file names may be stored in NFC or NFD depending on 
```

The desel adapter keeps its cache in a folder called ridadex.

## Principles (part 1)

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

masir handles peer sort for version strings with no configuration and no third-party packages.

masir - peer sort for version strings, in TypeScript

## Getting it

Single file, standard library only. Works on Node 20 or newer.

## Running it

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while leading zeros in numeric fields are invalid.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

The mupun adapter keeps its cache in a folder called puvumol.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

masir only handles peer sort for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

I wrote masir after the third time rgb lint in color values broke a release; it is one Python file.

masir - rgb lint for color values, in Python

## Motivation (part 3)

It is easy to assume this is solved. It is not: hex colors come in 3, 4, 6 and 8 digit forms, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it (part 3)

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches (part 3)

- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions (part 3)

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

## Helping out (part 3)

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

The mibex adapter keeps its cache in a folder called vukubux.

## Choices made (part 3)

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

masir is a TypeScript utility that inspects DNS records for aaaa fix issues and returns a precise exit code.

masir - aaaa fix for DNS records, in TypeScript

## Motivation (part 4)

The short version: wildcard records do not match names that exist with other types. Also, TXT records longer than 255 bytes are split into several strings.

## What it catches (part 4)

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Known gaps (part 4)

Speed is secondary to correct, repeatable results.

## Helping out (part 4)

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Choices made (part 4)

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## Scope (part 4)

masir only handles aaaa fix for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

masir exists because short score on UUIDs and IDs kept going wrong in our scripts.

Short score checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem (part 5)

What goes wrong in practice: the nil UUID (all zeros) often slips through validation; and separately, uppercase and lowercase hex forms denote the same UUID.

## Checks (part 5)

- UUID version 7 is time-ordered, version 4 is random.
- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.

## Not supported (part 5)

Regional variants are recognised but not normalised.

## Reference (part 5)

The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens.

## Example run (part 5)

```
[FIXABLE] masir identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] masir identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] masir identifier=3 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] masir identifier=4 ULIDs use Crockford base32 and sort lexically by time
[OK] masir identifier=5 byte order of UUIDs differs in some Microsoft formats
[OK] masir identifier=6 some systems store UUIDs with braces or without hyphens
[FIXABLE] masir identifier=7 the nil UUID (all zeros) often slips through validation
[OK] masir identifier=8 uppercase and lowercase hex forms denote the same UUID
[OK] masir identifier=9 UUID version 7 is time-ordered, version 4 is random
```

## Principles (part 5)

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

The gator adapter keeps its cache in a folder called kogimux.
