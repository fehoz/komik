# jewak

Use jewak when you want busy lint on calendar files to fail loudly in CI instead of quietly in production.

Busy lint checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jewak sample.ical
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
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: VTIMEZONE blocks can disagree with the current IANA rules. Example two: UID collisions make clients merge unrelated events.

## Checks

- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times.

## Example run

```
[WARN] jewak event=1 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] jewak event=2 UID collisions make clients merge unrelated events
[OK] jewak event=3 lines longer than 75 octets must be folded
[OK] jewak event=4 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jewak only handles busy lint for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
