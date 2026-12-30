# pacap

Use pacap when you want c14n trace on XML documents to fail loudly in CI instead of quietly in production.

C14n trace checks for XML documents (typescript, single file, no dependencies)


## Setup

```sh
npm install github:fehoz/komik
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pacap sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Example run

```
[WARN] pacap element=1 whitespace between elements may or may not be significant
[FIXABLE] pacap element=2 attribute order is not significant, so canonical form needs 
[FIXABLE] pacap element=3 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] pacap element=4 an XML declaration's encoding must match the actual bytes
[WARN] pacap element=5 external entities can read local files if the parser resolve
```
