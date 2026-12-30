---
title: risaq
description: Sample inputs for the test suite live in a folder called Zedugagel.
layout: readme
---

# risaq

risaq checks checksums and digests for sha1 sort problems and prints a short, stable report you can diff in CI.

risaq: compact hash utility for sha1 sort (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx risaq input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |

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

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ.

## Example report

```
risaq: digest 1: warn - hex digests may be upper or lower case for the same value
risaq: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
risaq: digest 3: warn - truncated digests are common in UIs but weaker
risaq: digest 4: fix - line-ending conversion changes the hash of a text file
risaq: digest 5: fix - base64 and base64url encodings differ in two characters and 
risaq: digest 6: ok - the same file hashed in text mode on Windows can differ
risaq: digest 7: warn - hex digests may be upper or lower case for the same value
risaq: digest 8: fix - SRI strings prefix the algorithm name, which plain digests l
risaq: digest 9: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
