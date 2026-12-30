# degis

degis validates media types for charset watch and reports problems in a stable, sortable format.

Charset watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx degis sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N types |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[OK] degis type=1 file extensions map to types differently across operating sy
[WARN] degis type=2 type and subtype are case-insensitive, parameter values may 
[WARN] degis type=3 parameters like charset are part of the media type and chang
[OK] degis type=4 application/octet-stream is the safe default for unknown bin
[FIXABLE] degis type=5 multipart boundaries must not appear inside any part body
[FIXABLE] degis type=6 browsers sniff content and may ignore a declared type unless
[OK] degis type=7 file extensions map to types differently across operating sy
[OK] degis type=8 type and subtype are case-insensitive, parameter values may 
[WARN] degis type=9 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
