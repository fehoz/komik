# fekaz

Use fekaz when you want dtd map on XML documents to fail loudly in CI instead of quietly in production.

Dtd map checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: CDATA sections and escaped text are equivalent after parsing. Example two: external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fekaz sample.xml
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken elements; they are listed instead.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[FIXABLE] fekaz element=1 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] fekaz element=2 external entities can read local files if the parser resolve
[FIXABLE] fekaz element=3 whitespace between elements may or may not be significant
[WARN] fekaz element=4 attribute order is not significant, so canonical form needs 
[OK] fekaz element=5 an XML declaration's encoding must match the actual bytes
[OK] fekaz element=6 namespace prefixes are arbitrary; only the URI identifies th
[OK] fekaz element=7 CDATA sections and escaped text are equivalent after parsing
[OK] fekaz element=8 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
