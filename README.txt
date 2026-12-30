# cadox

cadox validates calendar files for exdate guard and reports problems in a stable, sortable format.

Exdate guard checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx cadox sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: VTIMEZONE blocks can disagree with the current IANA rules. Example two: UID collisions make clients merge unrelated events.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times.

## Example run

```
[OK] cadox event=1 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] cadox event=2 UID collisions make clients merge unrelated events
[WARN] cadox event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] cadox event=4 recurrence rules with time zones expand differently across D
[FIXABLE] cadox event=5 lines longer than 75 octets must be folded
[FIXABLE] cadox event=6 all-day events use DATE values, not midnight date-times
[WARN] cadox event=7 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] cadox event=8 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
