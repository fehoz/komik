# rilas

rilas grew out of a script I kept copying between projects to handle crc summary in checksums and digests.

rilas: compact hash utility for crc summary (typescript)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx rilas input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker.

## Example report

```
rilas: digest 1: warn - the same file hashed in text mode on Windows can differ
rilas: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
rilas: digest 3: ok - hex digests may be upper or lower case for the same value
rilas: digest 4: ok - base64 and base64url encodings differ in two characters and 
rilas: digest 5: fix - line-ending conversion changes the hash of a text file
rilas: digest 6: ok - truncated digests are common in UIs but weaker
rilas: digest 7: fix - the same file hashed in text mode on Windows can differ
rilas: digest 8: warn - SRI strings prefix the algorithm name, which plain digests l
rilas: digest 9: ok - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
