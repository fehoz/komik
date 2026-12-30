# munip

munip validates XML documents for entity fix and reports problems in a stable, sortable format.

Entity fix checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx munip sample.xml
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
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: external entities can read local files if the parser resolves them (XXE); and separately, attribute order is not significant, so canonical form needs sorting.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant.

## Example run

```
[WARN] munip element=1 external entities can read local files if the parser resolve
[WARN] munip element=2 attribute order is not significant, so canonical form needs 
[FIXABLE] munip element=3 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] munip element=4 namespace prefixes are arbitrary; only the URI identifies th
[WARN] munip element=5 an XML declaration's encoding must match the actual bytes
[OK] munip element=6 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

munip only handles entity fix for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
