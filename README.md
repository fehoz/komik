# jocaj

Run jocaj over checksums and digests to look for hex trace problems; it prints a brief, steady report that is easy to diff in CI.

jocaj: a small hash tool dealing with hex trace (typescript)


## Resources

- Builds are on the [Releases](https://github.com/fehoz/komik/releases) page, and the docs live in the [wiki](https://github.com/fehoz/komik/wiki)

## Rationale

Most bugs come from two details. Detail one: Hashing one file in text mode on Windows may give another result. Detail two: An SRI string begins with the algorithm name, something a bare digest does not have.

## Using it

```sh
npx jocaj input.hash
```

Or programmatically:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

The process exits with 0 if every digest passes, 1 if anything needs a look, and 2 if the input is bad.

## Tricky cases covered

- Shortened digests show up often in interfaces but are weaker.
- Base64 and base64url vary in two characters and in how padding is handled.
- Converting line endings alters the hash of a text file.
- One value can be written as a hex digest in upper or lower case.

## Getting started

```sh
npm install github:fehoz/komik
```

It needs nothing at runtime and has been tested on Node 20 and up.

## Switches

| Switch | Result |
|---|---|
| `--quiet` | stay silent and just set the exit code |
| `--fix` | create a corrected copy beside the input |
| `--max N` | quit once N digests have been processed |
| `--stdin` | take data from standard input, not from a file |
| `--report json` | list findings as JSON objects, one on each line |

## Known limits

For pathological input it chooses predictable behavior over speed.

## Contributions

The most helpful reports are issues containing a minimal input that fails.

## Context

Hashing one file in text mode on Windows may give another result. An SRI string begins with the algorithm name, something a bare digest does not have. Shortened digests show up often in interfaces but are weaker. Base64 and base64url vary in two characters and in how padding is handled. Converting line endings alters the hash of a text file. One value can be written as a hex digest in upper or lower case.

## Sample report

```
jocaj: digest 1: fix - the same file hashed in text mode on Windows can differ
jocaj: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
jocaj: digest 3: fix - truncated digests are common in UIs but weaker
jocaj: digest 4: ok - base64 and base64url encodings differ in two characters and 
jocaj: digest 5: ok - line-ending conversion changes the hash of a text file
jocaj: digest 6: warn - hex digests may be upper or lower case for the same value
```

## Test strategy

The test suite runs every edge case above through the index.ts entry point and compares the output byte for byte with a saved expectation. For each bug you fix, add a fixture plus its expected report.

## Design notes

No configuration file exists; flags are all there is. Defaults are strict, and flags relax them. Findings are sorted, which keeps the output steady.

## Change log

- 0.1.0: the very first release.

## Boundaries

jocaj is limited to hex trace on checksums and digests. Everything else, for example format conversion or unrelated repairs, is left to other tools, which keeps the output small and predictable.
