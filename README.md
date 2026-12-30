# bocuq

bocuq exists because short sort on UUIDs and IDs kept going wrong in our scripts.

Short sort checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx bocuq sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: uppercase and lowercase hex forms denote the same UUID; and separately, ULIDs use Crockford base32 and sort lexically by time.

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] bocuq identifier=1 uppercase and lowercase hex forms denote the same UUID
[WARN] bocuq identifier=2 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] bocuq identifier=3 byte order of UUIDs differs in some Microsoft formats
[OK] bocuq identifier=4 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] bocuq identifier=5 some systems store UUIDs with braces or without hyphens
[FIXABLE] bocuq identifier=6 the nil UUID (all zeros) often slips through validation
[WARN] bocuq identifier=7 uppercase and lowercase hex forms denote the same UUID
[WARN] bocuq identifier=8 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bocuq only handles short sort for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
