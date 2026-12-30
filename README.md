# xocuv

xocuv is a TypeScript utility that inspects dates and durations for month lint issues and returns a precise exit code.

xocuv - month lint for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx xocuv sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
xocuv [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
xocuv [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
xocuv [repair] timestamp #3: the IANA time zone database changes several times a year
xocuv [note] timestamp #4: adding a month to January 31 has no single right answer
xocuv [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
xocuv [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
xocuv [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
xocuv [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
xocuv [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
