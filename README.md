# pudex

Use pudex when you want xxe score on XML documents to fail loudly in CI instead of quietly in production.

Xxe score checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Namespace prefixes are arbitrary; only the URI identifies the namespace. That alone justifies a check. Add the fact that external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pudex sample.xml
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
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant.

## Example run

```
[OK] pudex element=1 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] pudex element=2 external entities can read local files if the parser resolve
[WARN] pudex element=3 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] pudex element=4 attribute order is not significant, so canonical form needs 
[WARN] pudex element=5 an XML declaration's encoding must match the actual bytes
[WARN] pudex element=6 whitespace between elements may or may not be significant
[FIXABLE] pudex element=7 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] pudex element=8 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
