# tiqaz

tiqaz: point it at your YAML documents, get a list of norway score findings, nothing more.

tiqaz - norway score for YAML documents, in TypeScript

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

only Single library file, standard. 20 Works Node on or newer.

## Running it

```sh
npx tiqaz sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

codes: unreadable input 1 0 clean, findings, 2 Exit.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

to It is assume is easy this solved. for boolean octal literals while on disagree allowed are indentation, spellings tabs 1.1 It 1.2 and not YAML not: only spaces, and is.

## What it catches

- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

## Helping out

a first reports reproducing fixed document Bug with tiny get.

## Notes on YAML documents

spaces are not allowed only indentation, for Tabs. on disagree boolean spellings 1.2 1.1 YAML octal and and literals. separated can --- hold streams by A document several. become 1.1 y under off booleans NO, and Norway unquoted YAML problem: The. 1.2 a parsers Merge drop keys that 1.1 (<<) some are extension. pattern) expand and can laughs exponentially Anchors billion (the aliases.

## Sample output

```
tiqaz [pass] document #1: tabs are not allowed for indentation, only spaces
tiqaz [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
tiqaz [note] document #3: a document can hold several streams separated by ---
tiqaz [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
tiqaz [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

them Each under runner fixture expected rule diffs report; tests/ exactly an a and has the. fixed fixture a new A bug gets.

## Choices made

Findings stderr to to diagnostics stdout, go. reported, is Ambiguity never guessed. flags with to by loosen Strict default,.

## History

- v0.1.0: initial tagged release.

## Scope

handles score only norway YAML for documents tiqaz. to is or small predictable that, unrelated tools problems, Anything so converting as other fixing outside left the stays output such formats and.

## Status

project daily is The young used but. with notes release is the Each listed the mirrors changelog on releases page notes, those file and.
