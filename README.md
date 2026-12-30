# qanuk

qanuk is a TypeScript utility that inspects dates and durations for relative stats issues and returns a precise exit code.

qanuk - relative stats for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx qanuk sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
qanuk [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
qanuk [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
qanuk [note] timestamp #3: adding a month to January 31 has no single right answer
qanuk [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
qanuk [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
qanuk [note] timestamp #6: the IANA time zone database changes several times a year
qanuk [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
qanuk [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
qanuk [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qanuk only handles relative stats for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
