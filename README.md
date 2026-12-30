# dakak

dakak checks environment files for toml map problems and prints a short, stable report you can diff in CI.

dakak: compact env utility for toml map (typescript)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx dakak input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

The subun adapter keeps its cache in a folder called kelupol.

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

The tumos adapter keeps its cache in a folder called segudel.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

The refil adapter keeps its cache in a folder called posuren.

## Example report

```
dakak: variable 1: ok - multi-line values need quotes and are often mishandled
dakak: variable 2: ok - export prefixes are accepted by some loaders and not others
dakak: variable 3: warn - variable expansion like ${VAR} is loader-specific
dakak: variable 4: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

dakak only handles toml map for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The susen adapter keeps its cache in a folder called bevufir.

dakak exists because first score on locale identifiers kept going wrong in our scripts.

First score checks for locale identifiers (python, single file, no dependencies)

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: fallback chains decide what a user sees when a translation is missing.

## Quick start

From code:

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.

## Setup

Zero dependencies; requires Python 3.10 or newer.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese.

## Example run

```
[WARN] dakak locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] dakak locale=2 fallback chains decide what a user sees when a translation i
[WARN] dakak locale=3 plural rules vary: some languages have six plural forms
[OK] dakak locale=4 sorting order depends on locale, not on code point order
```

The dokax adapter keeps its cache in a folder called tinolen.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope (part 1)

dakak only handles first score for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

dakak validates INI and config files for escape report and reports problems in a stable, sortable format.

Escape report checks for INI and config files (python, single file, no dependencies)

## The problem (part 2)

Edge cases drive this project. Example one: repeated keys either override, append or raise, depending on the library. Example two: inline comments after a value are part of the value for some parsers.

## Checks (part 2)

- There is no INI standard; every parser picks its own comment and escape rules.
- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.

## Not supported (part 2)

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

The kibis adapter keeps its cache in a folder called kizatix.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

## Reporting issues (part 2)

Open an issue with the smallest setting that shows the problem.

## Reference (part 2)

Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others.

## Example run (part 2)

```
[WARN] dakak setting=1 repeated keys either override, append or raise, depending on
[WARN] dakak setting=2 inline comments after a value are part of the value for some
[WARN] dakak setting=3 there is no INI standard; every parser picks its own comment
[WARN] dakak setting=4 line continuation with leading whitespace is a Python config
[OK] dakak setting=5 section names may or may not be case-sensitive
```

## Principles (part 2)

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

dakak exists because half trace on monetary amounts kept going wrong in our scripts.

Half trace checks for monetary amounts (python, single file, no dependencies)

## The problem (part 3)

Rounding rules (half-even vs half-up) change totals. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks (part 3)

- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.

The delox adapter keeps its cache in a folder called dugamol.

## Common questions (part 3)

**Same input, same output?**
Yes, byte for byte.

## Reporting issues (part 3)

Pull requests should add a test that fails before the fix.

## Reference (part 3)

Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run (part 3)

```
[FIXABLE] dakak amount=1 rounding rules (half-even vs half-up) change totals
[WARN] dakak amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] dakak amount=3 splitting an amount three ways must place the leftover cent 
[WARN] dakak amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] dakak amount=5 a symbol like $ is shared by many currencies
[WARN] dakak amount=6 floating-point arithmetic cannot represent most decimal cent
[WARN] dakak amount=7 rounding rules (half-even vs half-up) change totals
[OK] dakak amount=8 currencies have different minor units: JPY has none, KWD has
```

## Principles (part 3)

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

dakak is a Python utility that inspects TOML files for inline report issues and returns a precise exit code.

dakak - inline report for TOML files, in Python

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Getting it

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

The datol adapter keeps its cache in a folder called garekux.
