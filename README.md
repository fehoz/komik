# xorit

xorit validates calendar files for rrule sort and reports problems in a stable, sortable format.

Rrule sort checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, UID collisions make clients merge unrelated events.

## Quick start

```sh
npx xorit sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] xorit event=1 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] xorit event=2 UID collisions make clients merge unrelated events
[FIXABLE] xorit event=3 recurrence rules with time zones expand differently across D
[OK] xorit event=4 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] xorit event=5 all-day events use DATE values, not midnight date-times
[FIXABLE] xorit event=6 lines longer than 75 octets must be folded
[FIXABLE] xorit event=7 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xorit only handles rrule sort for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
