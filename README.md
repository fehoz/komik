# lapib

Use lapib when you want c14n stats on XML documents to fail loudly in CI instead of quietly in production. It runs 3,360 checks.

C14n stats checks for XML documents (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: CDATA sections and escaped text are equivalent after parsing; and separately, an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lapib sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.
- External entities can read local files if the parser resolves them (XXE).
- Whitespace between elements may or may not be significant.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] lapib element=1 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] lapib element=2 an XML declaration's encoding must match the actual bytes
[OK] lapib element=3 namespace prefixes are arbitrary; only the URI identifies th
[WARN] lapib element=4 attribute order is not significant, so canonical form needs 
[OK] lapib element=5 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lapib only handles c14n stats for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
