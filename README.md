# jusec

I wrote jusec after the third time tag count in YAML documents broke a release; it is one TypeScript file.

jusec - tag count for YAML documents, in TypeScript

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jusec sample.yaml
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
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
jusec [repair] document #1: tabs are not allowed for indentation, only spaces
jusec [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jusec [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jusec [pass] document #4: a document can hold several streams separated by ---
jusec [note] document #5: anchors and aliases can expand exponentially (the billion la
jusec [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
jusec [repair] document #7: tabs are not allowed for indentation, only spaces
jusec [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jusec [pass] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
