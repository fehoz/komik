# nazoj

nazoj validates media types for sniff map and reports problems in a stable, sortable format.

Sniff map checks for media types (typescript, single file, no dependencies)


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
npx nazoj sample.mime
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
| `--first N` | check only the first N types |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Multipart boundaries must not appear inside any part body.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[WARN] nazoj type=1 parameters like charset are part of the media type and chang
[FIXABLE] nazoj type=2 file extensions map to types differently across operating sy
[OK] nazoj type=3 multipart boundaries must not appear inside any part body
[FIXABLE] nazoj type=4 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nazoj only handles sniff map for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
