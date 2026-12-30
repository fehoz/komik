# mabip

mabip validates XML documents for dtd count and reports problems in a stable, sortable format.

Dtd count checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Attribute order is not significant, so canonical form needs sorting. That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx mabip sample.xml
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
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] mabip element=1 attribute order is not significant, so canonical form needs 
[FIXABLE] mabip element=2 an XML declaration's encoding must match the actual bytes
[OK] mabip element=3 external entities can read local files if the parser resolve
[OK] mabip element=4 namespace prefixes are arbitrary; only the URI identifies th
[OK] mabip element=5 CDATA sections and escaped text are equivalent after parsing
[WARN] mabip element=6 whitespace between elements may or may not be significant
[WARN] mabip element=7 attribute order is not significant, so canonical form needs 
[WARN] mabip element=8 an XML declaration's encoding must match the actual bytes
[WARN] mabip element=9 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
