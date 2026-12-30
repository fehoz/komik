# qukuk

This tool exists because cdata score on XML documents kept going wrong in our scripts.

Cdata score checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Whitespace between elements may or may not be significant. That alone justifies a check. Add the fact that CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx qukuk sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- An XML declaration's encoding must match the actual bytes.
- External entities can read local files if the parser resolves them (XXE).
- Attribute order is not significant, so canonical form needs sorting.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[OK] qukuk element=1 whitespace between elements may or may not be significant
[FIXABLE] qukuk element=2 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] qukuk element=3 an XML declaration's encoding must match the actual bytes
[FIXABLE] qukuk element=4 external entities can read local files if the parser resolve
[FIXABLE] qukuk element=5 attribute order is not significant, so canonical form needs 
[WARN] qukuk element=6 namespace prefixes are arbitrary; only the URI identifies th
[OK] qukuk element=7 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qukuk only handles cdata score for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
