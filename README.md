# nivih

A third broken release caused by fiscal audit in dates and durations pushed me to write nivih, which is a single TypeScript file.

nivih - fiscal audit on dates and durations, implemented in TypeScript


## Resources

- Builds are on the [Releases](https://github.com/fehoz/komik/releases) page, and the docs live in the [wiki](https://github.com/fehoz/komik/wiki)

## Why this exists

It is tempting to think this problem is solved, but it is not. A timestamp counted from the epoch may be in seconds, milliseconds or microseconds. Adding one month to January 31 has more than one defensible result.

## How to run it

```sh
npx nivih sample.time
```

Programmatic use:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit values: 0 means clean, 1 means something was found, 2 means the input could not be read.

## Problems it finds

- IANA revises its time zone database multiple times every year.
- An abbreviation such as CST can mean different zones in different regions.
- Besides calendar dates, ISO 8601 also permits week-based and ordinal dates.
- UTC contains leap seconds, yet most systems pay no attention to them.

## Installation

```sh
npm install github:fehoz/komik
```

One file that relies solely on the standard library and runs on Node 20 or later.

## Switches

| Switch | Behavior |
|---|---|
| `--silent` | print nothing and let the exit code speak |
| `--fail-fast` | abort on the first finding |
| `--format ndjson` | emit each finding as its own JSON object |

## Open limitations

Invalid timestamps get reported rather than mended.

## How to help

When a result looks wrong, attach the input. Nothing else is needed.

## Remarks about dates and durations

A timestamp counted from the epoch may be in seconds, milliseconds or microseconds. Adding one month to January 31 has more than one defensible result. IANA revises its time zone database multiple times every year. An abbreviation such as CST can mean different zones in different regions. Besides calendar dates, ISO 8601 also permits week-based and ordinal dates. UTC contains leap seconds, yet most systems pay no attention to them.

## Output sample

```
nivih [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
nivih [repair] timestamp #2: adding a month to January 31 has no single right answer
nivih [pass] timestamp #3: the IANA time zone database changes several times a year
nivih [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
nivih [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
nivih [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
nivih [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
nivih [pass] timestamp #8: adding a month to January 31 has no single right answer
```

## Verification

Every rule comes with a fixture in tests/ and a matching expected report, and the runner compares the two exactly. Each fixed bug brings along a new fixture.

## Design decisions

Findings are written to stdout while diagnostics use stderr. The default is strict, and flags loosen it. When something is ambiguous it is reported instead of guessed at.

## Release log

- v0.1.0: first tagged version.

## Boundaries

nivih is limited to fiscal audit on dates and durations. Everything else, for example format conversion or unrelated repairs, is left to other tools, which keeps the output small and predictable.
