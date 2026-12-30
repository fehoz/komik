# loxob

Use loxob when you want recurrence audit on calendar files to fail loudly in CI instead of quietly in production.

Recurrence audit checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx loxob sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: UID collisions make clients merge unrelated events.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Recurrence rules with time zones expand differently across DST changes.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded.

## Example run

```
[WARN] loxob event=1 all-day events use DATE values, not midnight date-times
[FIXABLE] loxob event=2 UID collisions make clients merge unrelated events
[OK] loxob event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] loxob event=4 recurrence rules with time zones expand differently across D
[FIXABLE] loxob event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] loxob event=6 lines longer than 75 octets must be folded
[WARN] loxob event=7 all-day events use DATE values, not midnight date-times
[OK] loxob event=8 UID collisions make clients merge unrelated events
[WARN] loxob event=9 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
