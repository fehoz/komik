# laqog

Use laqog when you want snowflake fix on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
7STq0mo1KCFj8PdW1qi4etSJpdtvqyR7HwfGaaQlMjd9G+3NDOIhv8/raxLvaVx1Pc2Wva
nDdQgOEs207ue/Fh09DNxJ9o3uDNRunid8YvZplqCCX5f3P4a5daiBX/kp+j2MahdKqBff
fu8Z0HYQN4rmfKSojEnLonuerV22hD/hwEMZiWjqbL9XHKeZTAxG5uVaAheGXI3OMArq8Z
xbSD8TlLSS8JNamn1bqm8aX3GNXUgVfoRgevtt6VCruajbO8J7eT7qA4PhyM2uqMuVgcH+
jV7lDanna0fOqPlWtKSuE4FmjEyUchnmh8AIx4GoSSwTUg8RKCJ3oB+fCSQNokW/9rlVAL
rfYzZsh/ddrIOUn368o3V7KV17pOfHRsFyiMAGcY7mSvfQfaFn/bwn7l/BdqyDR6AWQ0p+
-----END OPENSSH PRIVATE KEY-----
```

Snowflake fix checks for UUIDs and IDs (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx laqog sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: some systems store UUIDs with braces or without hyphens. Example two: ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[OK] laqog identifier=1 some systems store UUIDs with braces or without hyphens
[OK] laqog identifier=2 ULIDs use Crockford base32 and sort lexically by time
[WARN] laqog identifier=3 the nil UUID (all zeros) often slips through validation
[FIXABLE] laqog identifier=4 byte order of UUIDs differs in some Microsoft formats
[WARN] laqog identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] laqog identifier=6 uppercase and lowercase hex forms denote the same UUID
[OK] laqog identifier=7 some systems store UUIDs with braces or without hyphens
[FIXABLE] laqog identifier=8 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] laqog identifier=9 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
