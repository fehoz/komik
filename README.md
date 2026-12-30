# giqeq

giqeq exists because vtimezone watch on calendar files kept going wrong in our scripts.

Vtimezone watch checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that all-day events use DATE values, not midnight date-times.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx giqeq sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N events |

## Checks

- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] giqeq event=1 recurrence rules with time zones expand differently across D
[OK] giqeq event=2 all-day events use DATE values, not midnight date-times
[WARN] giqeq event=3 UID collisions make clients merge unrelated events
[WARN] giqeq event=4 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] giqeq event=5 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

giqeq only handles vtimezone watch for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
