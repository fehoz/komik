# qoron

Use qoron when you want attendee watch on calendar files to fail loudly in CI instead of quietly in production.

Attendee watch checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: VTIMEZONE blocks can disagree with the current IANA rules; and separately, UID collisions make clients merge unrelated events.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qoron sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times.

## Example run

```
[OK] qoron event=1 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] qoron event=2 UID collisions make clients merge unrelated events
[OK] qoron event=3 recurrence rules with time zones expand differently across D
[OK] qoron event=4 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qoron only handles attendee watch for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
