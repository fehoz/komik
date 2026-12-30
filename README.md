# likiz

likiz validates XML documents for cdata summary and reports problems in a stable, sortable format.

Last updated: March 14, 2018.

Cdata summary checks for XML documents (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: external entities can read local files if the parser resolves them (XXE). Example two: an XML declaration's encoding must match the actual bytes.

## Quick start

```sh
npx likiz sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[WARN] likiz element=1 external entities can read local files if the parser resolve
[WARN] likiz element=2 an XML declaration's encoding must match the actual bytes
[WARN] likiz element=3 attribute order is not significant, so canonical form needs 
[OK] likiz element=4 CDATA sections and escaped text are equivalent after parsing
[OK] likiz element=5 whitespace between elements may or may not be significant
[OK] likiz element=6 namespace prefixes are arbitrary; only the URI identifies th
[OK] likiz element=7 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

likiz only handles cdata summary for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
