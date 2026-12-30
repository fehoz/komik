# mukel

mukel is a small TypeScript tool for xxhash summary on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

mukel: compact hash utility for xxhash summary (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx mukel input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
mukel: digest 1: fix - truncated digests are common in UIs but weaker
mukel: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
mukel: digest 3: ok - hex digests may be upper or lower case for the same value
mukel: digest 4: warn - the same file hashed in text mode on Windows can differ
mukel: digest 5: fix - line-ending conversion changes the hash of a text file
mukel: digest 6: fix - base64 and base64url encodings differ in two characters and 
mukel: digest 7: warn - truncated digests are common in UIs but weaker
mukel: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
mukel: digest 9: ok - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
