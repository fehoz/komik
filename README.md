# gogax

This repository holds gogax, a dependency-free TypeScript helper that makes defaults guard on environment files predictable.

gogax: compact env utility for defaults guard (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gogax input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
gogax: variable 1: warn - multi-line values need quotes and are often mishandled
gogax: variable 2: ok - .env files have no single standard for quoting or escaping
gogax: variable 3: warn - secrets end up in .env files that get committed
gogax: variable 4: warn - variable expansion like ${VAR} is loader-specific
gogax: variable 5: ok - export prefixes are accepted by some loaders and not others
gogax: variable 6: fix - duplicate keys silently override earlier ones
gogax: variable 7: fix - multi-line values need quotes and are often mishandled
gogax: variable 8: ok - .env files have no single standard for quoting or escaping
gogax: variable 9: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
