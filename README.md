# maren

maren exists because recurrence scan on calendar files kept going wrong in our scripts.

Recurrence scan checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: all-day events use DATE values, not midnight date-times; and separately, recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx maren sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] maren event=1 all-day events use DATE values, not midnight date-times
[OK] maren event=2 recurrence rules with time zones expand differently across D
[OK] maren event=3 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] maren event=4 UID collisions make clients merge unrelated events
[OK] maren event=5 exceptions to a recurrence are stored as separate RECURRENCE
[OK] maren event=6 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

maren only handles recurrence scan for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
