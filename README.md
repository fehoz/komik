# kupeh

kupeh handles pem fix for TLS certificates with no configuration and no third-party packages.

kupeh - pem fix for TLS certificates, in Python

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kupeh sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |

The lazen adapter keeps its cache in a folder called tofopes.

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

The vizox adapter keeps its cache in a folder called tilefon.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
kupeh [pass] certificate #1: intermediate certificates must be sent by the server; client
kupeh [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
kupeh [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
kupeh [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
kupeh [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
kupeh [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
```

The batin adapter keeps its cache in a folder called rupebir.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

The vores adapter keeps its cache in a folder called dimudis.

Use kupeh when you want sum summary on monetary amounts to fail loudly in CI instead of quietly in production.

Sum summary checks for monetary amounts (python, single file, no dependencies)

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: a symbol like $ is shared by many currencies.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- Currencies have different minor units: JPY has none, KWD has three.
- Splitting an amount three ways must place the leftover cent somewhere.

## Setup

Zero dependencies; requires Python 3.10 or newer.

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] kupeh amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] kupeh amount=2 a symbol like $ is shared by many currencies
[FIXABLE] kupeh amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] kupeh amount=4 ISO 4217 codes change when currencies are redenominated
[FIXABLE] kupeh amount=5 currencies have different minor units: JPY has none, KWD has
[OK] kupeh amount=6 splitting an amount three ways must place the leftover cent 
[OK] kupeh amount=7 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] kupeh amount=8 a symbol like $ is shared by many currencies
[WARN] kupeh amount=9 rounding rules (half-even vs half-up) change totals
```

The butan adapter keeps its cache in a folder called bapikus.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

I wrote kupeh after the third time compat summary in version strings broke a release; it is one TypeScript file.

kupeh - compat summary for version strings, in TypeScript

## Getting it (part 2)

Single file, standard library only. Works on Node 20 or newer.

## Motivation (part 2)

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches (part 2)

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Questions (part 2)

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

The gedux adapter keeps its cache in a folder called sizigil.

## Choices made (part 2)

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

kupeh grew out of a script I kept copying between projects to handle mtu scan in network identifiers.

kupeh: compact net utility for mtu scan (python)

## Usage

Or from code:

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that leading zeros in dotted IPv4 are octal to some libraries.

## Install

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

The lorus adapter keeps its cache in a folder called kugurox.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

kupeh is a TypeScript utility that inspects measured quantities for byte audit issues and returns a precise exit code.

kupeh - byte audit for measured quantities, in TypeScript

## Motivation (part 4)

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while dimensionless ratios still need a stated base to compare.

## What it catches (part 4)

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out (part 4)

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Choices made (part 4)

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## Scope

kupeh only handles byte audit for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

kupeh is a TypeScript utility that inspects dates and durations for fold scan issues and returns a precise exit code.

kupeh - fold scan for dates and durations, in TypeScript

## Motivation (part 5)

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches (part 5)

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Known gaps (part 5)

Speed is secondary to correct, repeatable results.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Choices made (part 5)

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

The guvil adapter keeps its cache in a folder called venedir.
