# luqos

Use luqos when you want guid summary on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Guid summary checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

UUID version 7 is time-ordered, version 4 is random. That alone justifies a check. Add the fact that the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx luqos sample.uuid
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[WARN] luqos identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] luqos identifier=2 the nil UUID (all zeros) often slips through validation
[WARN] luqos identifier=3 some systems store UUIDs with braces or without hyphens
[OK] luqos identifier=4 byte order of UUIDs differs in some Microsoft formats
[WARN] luqos identifier=5 uppercase and lowercase hex forms denote the same UUID
[OK] luqos identifier=6 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

luqos only handles guid summary for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
