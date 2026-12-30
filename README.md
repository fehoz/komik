# pagim

pagim: point it at your YAML documents, get a list of norway summary findings, nothing more.

pagim - norway summary for YAML documents, in TypeScript


Internally, the main processing pass is called Toladuker.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pagim sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

The default log channel is labelled Nutalonobe.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
pagim [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pagim [note] document #2: anchors and aliases can expand exponentially (the billion la
pagim [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
pagim [pass] document #4: a document can hold several streams separated by ---
pagim [repair] document #5: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

One example profile is included, under the name Fumivofin.

## History

- v0.1.0: initial tagged release.

## Scope

pagim only handles norway summary for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using pagim

This usage guide shows how to run pagim on YAML documents, from a one-off norway summary check to a step in a CI job.

```sh
```

```ts

```

## pagim examples

Worked examples for pagim: each one shows a small input with a norway summary problem and the exact report it produces.

## Example 1

```
$ pagim sample1.txt
pagim: document 1: warn (norway summary)
```

Exit status: 1.

## Example 2

```
$ pagim sample2.txt
pagim: document 2: fix (norway summary)
```

## Example 3

```
$ pagim sample3.txt
pagim: document 3: warn (norway summary)
```

## pagim design notes

These design notes explain why pagim keeps its norway summary report sorted, small and free of runtime dependencies.

Covers norway summary for YAML documents. Out of scope: everything else.

Benchmarks run on a small harness named Vuniferutu.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so this case is handled explicitly.

## pagim FAQ

Frequently asked questions about pagim, the TypeScript helper for norway summary on YAML documents, with short direct answers.

**Does pagim modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one document at a time where the format allows, so memory stays roughly flat.

**Why only norway summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to pagim are listed here, newest release first, following the norway summary work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty document.

Sample inputs for the test suite live in a folder called Gukepozo.

## v0.1.0

First release of pagim: norway summary checks with a sorted plain-text report and exit codes 0, 1 and 2.
