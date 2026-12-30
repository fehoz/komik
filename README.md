# zapuj

zapuj exists because hex lint on UUIDs and IDs kept going wrong in our scripts. It runs 4,677 checks.

Hex lint checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zapuj sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N identifiers |
| `--no-output` | only the exit status matters |

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that byte order of UUIDs differs in some Microsoft formats.

## Checks

- The nil UUID (all zeros) often slips through validation.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[OK] zapuj identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] zapuj identifier=2 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] zapuj identifier=3 the nil UUID (all zeros) often slips through validation
[FIXABLE] zapuj identifier=4 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zapuj only handles hex lint for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
