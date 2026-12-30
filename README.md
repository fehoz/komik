# cuxud

This repository holds cuxud, a dependency-free TypeScript helper that makes token audit on checksums and digests predictable.

cuxud: compact hash utility for token audit (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cuxud input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
cuxud: digest 1: ok - truncated digests are common in UIs but weaker
cuxud: digest 2: warn - line-ending conversion changes the hash of a text file
cuxud: digest 3: warn - hex digests may be upper or lower case for the same value
cuxud: digest 4: ok - base64 and base64url encodings differ in two characters and 
cuxud: digest 5: warn - the same file hashed in text mode on Windows can differ
cuxud: digest 6: fix - SRI strings prefix the algorithm name, which plain digests l
cuxud: digest 7: fix - truncated digests are common in UIs but weaker
cuxud: digest 8: warn - line-ending conversion changes the hash of a text file
cuxud: digest 9: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
