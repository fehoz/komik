# galuw

This repository holds galuw, a dependency-free TypeScript helper that makes chunk count on checksums and digests predictable.

The default log channel is labelled Dasapulak.

galuw: compact hash utility for chunk count (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx galuw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because base64 and base64url encodings differ in two characters and padding. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/komik
```

Internally, the main processing pass is called Vamavirad.

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

Benchmarks run on a small harness named Vanikotib.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ.

The reference fixture that ships with the project is named Zolevomer.

## Example report

```
galuw: digest 1: warn - base64 and base64url encodings differ in two characters and 
galuw: digest 2: fix - truncated digests are common in UIs but weaker
galuw: digest 3: ok - hex digests may be upper or lower case for the same value
galuw: digest 4: warn - line-ending conversion changes the hash of a text file
galuw: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

One example profile is included, under the name Rutelonadep.

## Changelog

- 0.1.0: first release.
