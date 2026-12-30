# cilom

cilom exists because mixed watch on XML documents kept going wrong in our scripts.

Mixed watch checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: whitespace between elements may or may not be significant. Example two: attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cilom sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |

## Checks

- An XML declaration's encoding must match the actual bytes.
- External entities can read local files if the parser resolves them (XXE).
- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[OK] cilom element=1 whitespace between elements may or may not be significant
[FIXABLE] cilom element=2 attribute order is not significant, so canonical form needs 
[OK] cilom element=3 an XML declaration's encoding must match the actual bytes
[WARN] cilom element=4 external entities can read local files if the parser resolve
[FIXABLE] cilom element=5 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] cilom element=6 namespace prefixes are arbitrary; only the URI identifies th
[WARN] cilom element=7 whitespace between elements may or may not be significant
[FIXABLE] cilom element=8 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
