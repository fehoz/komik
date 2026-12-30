Access denied

# luloh

luloh exists because c14n trace on XML documents kept going wrong in our scripts.

C14n trace checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx luloh sample.xml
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
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |

## The problem

Whitespace between elements may or may not be significant. That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[WARN] luloh element=1 whitespace between elements may or may not be significant
[FIXABLE] luloh element=2 an XML declaration's encoding must match the actual bytes
[WARN] luloh element=3 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] luloh element=4 attribute order is not significant, so canonical form needs 
[FIXABLE] luloh element=5 CDATA sections and escaped text are equivalent after parsing
[WARN] luloh element=6 external entities can read local files if the parser resolve
[WARN] luloh element=7 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
