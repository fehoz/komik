# sucov

I wrote sucov after the third time tzdb count in dates and durations broke a release; it is one TypeScript file.

sucov - tzdb count for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx sucov sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
sucov [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
sucov [note] timestamp #2: adding a month to January 31 has no single right answer
sucov [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
sucov [note] timestamp #4: the IANA time zone database changes several times a year
sucov [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
sucov [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
sucov [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
sucov [pass] timestamp #8: adding a month to January 31 has no single right answer
sucov [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
