# jahul

Use jahul when you want accept watch on media types to fail loudly in CI instead of quietly in production.

Accept watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: parameters like charset are part of the media type and change its meaning. Example two: file extensions map to types differently across operating systems.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jahul sample.mime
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
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[OK] jahul type=1 parameters like charset are part of the media type and chang
[FIXABLE] jahul type=2 file extensions map to types differently across operating sy
[FIXABLE] jahul type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] jahul type=4 browsers sniff content and may ignore a declared type unless
[OK] jahul type=5 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
