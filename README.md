# gavod

gavod exists because status report on calendar files kept going wrong in our scripts.

Status report checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx gavod sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Lines longer than 75 octets must be folded. That alone justifies a check. Add the fact that exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.
- Recurrence rules with time zones expand differently across DST changes.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] gavod event=1 lines longer than 75 octets must be folded
[WARN] gavod event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] gavod event=3 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] gavod event=4 all-day events use DATE values, not midnight date-times
[FIXABLE] gavod event=5 recurrence rules with time zones expand differently across D
[WARN] gavod event=6 UID collisions make clients merge unrelated events
[WARN] gavod event=7 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gavod only handles status report for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
