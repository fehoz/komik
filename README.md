# nadal

nadal grew out of a script I kept copying between projects to handle token score in checksums and digests.

nadal: compact hash utility for token score (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx nadal input.hash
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file.

## Example report

```
nadal: digest 1: ok - hex digests may be upper or lower case for the same value
nadal: digest 2: warn - the same file hashed in text mode on Windows can differ
nadal: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
nadal: digest 4: ok - truncated digests are common in UIs but weaker
nadal: digest 5: ok - base64 and base64url encodings differ in two characters and 
nadal: digest 6: ok - line-ending conversion changes the hash of a text file
nadal: digest 7: ok - hex digests may be upper or lower case for the same value
nadal: digest 8: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
