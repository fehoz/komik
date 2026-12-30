# tukij

tukij exists because short lint on UUIDs and IDs kept going wrong in our scripts.

Short lint checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Some systems store UUIDs with braces or without hyphens. That alone justifies a check. Add the fact that UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tukij sample.uuid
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
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |
| `--json` | emit a JSON array of findings |

## Checks

- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[WARN] tukij identifier=1 some systems store UUIDs with braces or without hyphens
[OK] tukij identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] tukij identifier=3 the nil UUID (all zeros) often slips through validation
[FIXABLE] tukij identifier=4 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] tukij identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] tukij identifier=6 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tukij only handles short lint for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
