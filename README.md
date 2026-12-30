# depov

depov validates UUIDs and IDs for short trace and reports problems in a stable, sortable format.

Short trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Byte order of UUIDs differs in some Microsoft formats. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Quick start

```sh
npx depov sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- UUID version 7 is time-ordered, version 4 is random.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation.

## Example run

```
[OK] depov identifier=1 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] depov identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] depov identifier=3 uppercase and lowercase hex forms denote the same UUID
[WARN] depov identifier=4 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] depov identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] depov identifier=6 the nil UUID (all zeros) often slips through validation
[FIXABLE] depov identifier=7 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] depov identifier=8 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

depov only handles short trace for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## About this collection

This page is one of a set of small, single-purpose command-line tools written to the same plan. Each tool reads one kind of input, checks it against a short list of rules, and prints one line per finding. None of them needs a network connection or a configuration file. The tools share a style: flags only, strict by default, sorted output, and a fixture for every rule, so learning one of them means knowing how to run the others.
