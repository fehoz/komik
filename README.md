# gogoq

gogoq exists because charset audit on media types kept going wrong in our scripts.

Charset audit checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gogoq sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Parameters like charset are part of the media type and change its meaning.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body.

## Example run

```
[WARN] gogoq type=1 file extensions map to types differently across operating sy
[FIXABLE] gogoq type=2 browsers sniff content and may ignore a declared type unless
[WARN] gogoq type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] gogoq type=4 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gogoq only handles charset audit for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
