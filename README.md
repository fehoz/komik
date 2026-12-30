# pakel

Use pakel when you want entity audit on XML documents to fail loudly in CI instead of quietly in production.

Entity audit checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
npx pakel sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

CDATA sections and escaped text are equivalent after parsing. That alone justifies a check. Add the fact that external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant.

## Example run

```
[WARN] pakel element=1 CDATA sections and escaped text are equivalent after parsing
[WARN] pakel element=2 external entities can read local files if the parser resolve
[WARN] pakel element=3 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] pakel element=4 attribute order is not significant, so canonical form needs 
[FIXABLE] pakel element=5 an XML declaration's encoding must match the actual bytes
[WARN] pakel element=6 whitespace between elements may or may not be significant
[OK] pakel element=7 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
