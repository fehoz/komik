# kedeq

kedeq exists because dtd summary on XML documents kept going wrong in our scripts.

Dtd summary checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Edge cases drive this project. Example one: whitespace between elements may or may not be significant. Example two: external entities can read local files if the parser resolves them (XXE).

## Quick start

```sh
npx kedeq sample.xml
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
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes.

## Example run

```
[WARN] kedeq element=1 whitespace between elements may or may not be significant
[WARN] kedeq element=2 external entities can read local files if the parser resolve
[WARN] kedeq element=3 attribute order is not significant, so canonical form needs 
[FIXABLE] kedeq element=4 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] kedeq element=5 namespace prefixes are arbitrary; only the URI identifies th
[OK] kedeq element=6 an XML declaration's encoding must match the actual bytes
[OK] kedeq element=7 whitespace between elements may or may not be significant
[OK] kedeq element=8 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kedeq only handles dtd summary for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
