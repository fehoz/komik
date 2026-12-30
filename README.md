# rexug

rexug is a small project.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

rexug exists because encoding report on XML documents kept going wrong in our scripts.

Encoding report checks for XML documents (typescript, single file, no dependencies)

## Quick start

```sh
npx rexug sample.xml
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
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N elements |

## The problem

Edge cases drive this project. Example one: attribute order is not significant, so canonical form needs sorting. Example two: external entities can read local files if the parser resolves them (XXE).

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant.

## Example run

```
[OK] rexug element=1 attribute order is not significant, so canonical form needs 
[OK] rexug element=2 external entities can read local files if the parser resolve
[OK] rexug element=3 namespace prefixes are arbitrary; only the URI identifies th
[WARN] rexug element=4 an XML declaration's encoding must match the actual bytes
[OK] rexug element=5 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rexug only handles encoding report for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
