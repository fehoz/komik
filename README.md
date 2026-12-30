# timuv

timuv exists because charset map on media types kept going wrong in our scripts.

Charset map checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, file extensions map to types differently across operating systems.

## Quick start

```sh
npx timuv sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Multipart boundaries must not appear inside any part body.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Parameters like charset are part of the media type and change its meaning.
- Type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[OK] timuv type=1 application/octet-stream is the safe default for unknown bin
[WARN] timuv type=2 file extensions map to types differently across operating sy
[WARN] timuv type=3 multipart boundaries must not appear inside any part body
[FIXABLE] timuv type=4 browsers sniff content and may ignore a declared type unless
[FIXABLE] timuv type=5 parameters like charset are part of the media type and chang
[WARN] timuv type=6 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

timuv only handles charset map for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
