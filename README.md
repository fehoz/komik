# qulag

qulag validates XML documents for xpath report and reports problems in a stable, sortable format.

Xpath report checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx qulag sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] qulag element=1 an XML declaration's encoding must match the actual bytes
[OK] qulag element=2 CDATA sections and escaped text are equivalent after parsing
[OK] qulag element=3 external entities can read local files if the parser resolve
[WARN] qulag element=4 namespace prefixes are arbitrary; only the URI identifies th
[WARN] qulag element=5 attribute order is not significant, so canonical form needs 
[WARN] qulag element=6 whitespace between elements may or may not be significant
[OK] qulag element=7 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qulag only handles xpath report for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
