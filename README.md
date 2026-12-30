# vejov

vejov exists because uid guard on calendar files kept going wrong in our scripts. It answers in 91 ms.

Uid guard checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vejov sample.ical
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: exceptions to a recurrence are stored as separate RECURRENCE-ID events; and separately, recurrence rules with time zones expand differently across DST changes.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[WARN] vejov event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] vejov event=2 recurrence rules with time zones expand differently across D
[OK] vejov event=3 VTIMEZONE blocks can disagree with the current IANA rules
[OK] vejov event=4 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vejov only handles uid guard for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
