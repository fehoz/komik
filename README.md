# hufuc

hufuc is a TypeScript utility that inspects YAML documents for block audit issues and returns a precise exit code.

The reference fixture that ships with the project is named Baladifu.

hufuc - block audit for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hufuc sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

The default log channel is labelled Lifuvapikik.

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

Sample inputs for the test suite live in a folder called Sazazuguti.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

Internally, the main processing pass is called Bibugutu.

## Sample output

```
hufuc [note] document #1: tabs are not allowed for indentation, only spaces
hufuc [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hufuc [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hufuc [repair] document #4: a document can hold several streams separated by ---
hufuc [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
hufuc [repair] document #6: anchors and aliases can expand exponentially (the billion la
hufuc [pass] document #7: tabs are not allowed for indentation, only spaces
hufuc [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

One example profile is included, under the name Kakanelu.

## History

- v0.1.0: initial tagged release.
