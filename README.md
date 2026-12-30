# maseq

maseq exists because busy guard on calendar files kept going wrong in our scripts.

Busy guard checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

- What goes wrong in practice: recurrence rules with time zones expand differently across DST changes; and separately, all-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:fehoz/komik
```

- Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx maseq sample.ical
```

- From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

- Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Checks

- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads events incrementally, so memory use stays low.

## Not supported

- Pathological inputs may be slow; correctness wins.

## Reporting issues

- Please paste the exact input; most bugs are edge cases.

## Reference

- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.
- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[OK] maseq event=1 recurrence rules with time zones expand differently across D
[FIXABLE] maseq event=2 all-day events use DATE values, not midnight date-times
[WARN] maseq event=3 UID collisions make clients merge unrelated events
[OK] maseq event=4 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] maseq event=5 lines longer than 75 octets must be folded
[OK] maseq event=6 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

- Tests run every check against small inputs and compare the result with a golden file.
- Regressions get a new golden file.

## Principles

- Fails closed; options open it up.
- Unclear input is flagged rather than interpreted.
- Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

- maseq only handles busy guard for calendar files.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
