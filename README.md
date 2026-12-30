# caxim

caxim checks checksums and digests for salt count problems and prints a short, stable report you can diff in CI.

caxim: compact hash utility for salt count (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that truncated digests are common in UIs but weaker.

## Usage

```sh
npx caxim input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
caxim: digest 1: ok - line-ending conversion changes the hash of a text file
caxim: digest 2: fix - truncated digests are common in UIs but weaker
caxim: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
caxim: digest 4: ok - base64 and base64url encodings differ in two characters and 
caxim: digest 5: ok - the same file hashed in text mode on Windows can differ
caxim: digest 6: fix - hex digests may be upper or lower case for the same value
caxim: digest 7: warn - line-ending conversion changes the hash of a text file
caxim: digest 8: warn - truncated digests are common in UIs but weaker
caxim: digest 9: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
