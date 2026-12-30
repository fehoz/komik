# jazog

Use jazog when you want prefix scan on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Prefix scan checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: uppercase and lowercase hex forms denote the same UUID.

## Quick start

```sh
npx jazog sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[FIXABLE] jazog identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] jazog identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] jazog identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] jazog identifier=4 the nil UUID (all zeros) often slips through validation
[WARN] jazog identifier=5 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] jazog identifier=6 UUID version 7 is time-ordered, version 4 is random
[WARN] jazog identifier=7 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] jazog identifier=8 uppercase and lowercase hex forms denote the same UUID
[OK] jazog identifier=9 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jazog only handles prefix scan for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
