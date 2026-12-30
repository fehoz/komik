# kuvum

kuvum grew out of a script I kept copying between projects to handle chunk count in checksums and digests.

kuvum: compact hash utility for chunk count (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx kuvum input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
kuvum: digest 1: fix - hex digests may be upper or lower case for the same value
kuvum: digest 2: ok - the same file hashed in text mode on Windows can differ
kuvum: digest 3: warn - line-ending conversion changes the hash of a text file
kuvum: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
kuvum: digest 5: ok - truncated digests are common in UIs but weaker
kuvum: digest 6: warn - base64 and base64url encodings differ in two characters and 
kuvum: digest 7: ok - hex digests may be upper or lower case for the same value
kuvum: digest 8: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
