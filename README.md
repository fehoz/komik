# vitaw

vitaw exists because dtd score on XML documents kept going wrong in our scripts.

Dtd score checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vitaw sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: whitespace between elements may or may not be significant. Example two: namespace prefixes are arbitrary; only the URI identifies the namespace.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[OK] vitaw element=1 whitespace between elements may or may not be significant
[FIXABLE] vitaw element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] vitaw element=3 attribute order is not significant, so canonical form needs 
[OK] vitaw element=4 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vitaw only handles dtd score for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
