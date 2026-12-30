# tiwin

tiwin exists because font map on media types kept going wrong in our scripts.

Font map checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: file extensions map to types differently across operating systems; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tiwin sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[OK] tiwin type=1 file extensions map to types differently across operating sy
[WARN] tiwin type=2 application/octet-stream is the safe default for unknown bin
[WARN] tiwin type=3 multipart boundaries must not appear inside any part body
[FIXABLE] tiwin type=4 type and subtype are case-insensitive, parameter values may 
[FIXABLE] tiwin type=5 parameters like charset are part of the media type and chang
[WARN] tiwin type=6 browsers sniff content and may ignore a declared type unless
[OK] tiwin type=7 file extensions map to types differently across operating sy
[FIXABLE] tiwin type=8 application/octet-stream is the safe default for unknown bin
[WARN] tiwin type=9 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
