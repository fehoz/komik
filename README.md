# lilot

lilot takes care of compat diff for version strings; there is nothing to configure and no outside packages to install.

lilot - compat diff on version strings, implemented in TypeScript


## Resources

- Builds are on the [Releases](https://github.com/fehoz/komik/releases) page, and the docs live in the [wiki](https://github.com/fehoz/komik/wiki)

## Installation

```sh
npm install github:fehoz/komik
```

One file that relies solely on the standard library and runs on Node 20 or later.

## How to run it

```sh
npx lilot sample.semver
```

Programmatic use:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit values: 0 means clean, 1 means something was found, 2 means the input could not be read.

## Switches

| Switch | Behavior |
|---|---|
| `--silent` | print nothing and let the exit code speak |
| `--format ndjson` | emit each finding as its own JSON object |
| `--limit N` | look at no more than N versions |

## Why this exists

In brief: Pre-release identifiers made of digits are compared as numbers and the rest alphabetically. In addition: Tags often start with a v, which is not part of the semver grammar.

## Problems it finds

- With caret ranges, 0.x versions behave differently than 1.x and later ones.
- Numeric fields may not have leading zeros.
- A pre-release ranks lower than the release sharing its core version.
- Anything after a + sign is build metadata and plays no role in precedence.

## Q and A

**Does it edit my version strings?**
No. `--write` produces a separate file and the original stays as it was.

**Can it be used in pipelines?**
Pipelines are the main use case. Look at the exit code or parse the ndjson output.


## How to help

A bug report that comes with a very small version reproducing it is handled first.

## Remarks about version strings

Pre-release identifiers made of digits are compared as numbers and the rest alphabetically. Tags often start with a v, which is not part of the semver grammar. With caret ranges, 0.x versions behave differently than 1.x and later ones. Numeric fields may not have leading zeros. A pre-release ranks lower than the release sharing its core version. Anything after a + sign is build metadata and plays no role in precedence.

## Output sample

```
lilot [note] version #1: numeric pre-release identifiers compare numerically, others 
lilot [repair] version #2: a leading v is common in tags but not part of the semver gra
lilot [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
lilot [pass] version #4: leading zeros in numeric fields are invalid
lilot [pass] version #5: pre-release versions sort before the release with the same c
lilot [pass] version #6: build metadata after + is ignored for precedence
lilot [repair] version #7: numeric pre-release identifiers compare numerically, others 
lilot [repair] version #8: a leading v is common in tags but not part of the semver gra
```

## Verification

Every rule comes with a fixture in tests/ and a matching expected report, and the runner compares the two exactly. Each fixed bug brings along a new fixture.

## Design decisions

Behavior comes from flags alone, with no config file. The output is ordered and can be reproduced. The default is strict, and flags loosen it.

## Release log

- v0.1.0: first tagged version.

## Boundaries

lilot is limited to compat diff on version strings. Everything else, for example format conversion or unrelated repairs, is left to other tools, which keeps the output small and predictable.
