# suhuz

suhuz validates calendar files for dtend sort and reports problems in a stable, sortable format.

Dtend sort checks for calendar files (typescript, single file, no dependencies)


## Quick start

```sh
npx suhuz sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Example run

```
[FIXABLE] suhuz event=1 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] suhuz event=2 lines longer than 75 octets must be folded
[OK] suhuz event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] suhuz event=4 all-day events use DATE values, not midnight date-times
```
