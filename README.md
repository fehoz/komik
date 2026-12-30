# hisat

This repository holds hisat, a dependency-free TypeScript helper that makes defaults lint on environment files predictable.

hisat: compact env utility for defaults lint (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
npx hisat input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because secrets end up in .env files that get committed. A related trap is that .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others.

## Example report

```
hisat: variable 1: ok - secrets end up in .env files that get committed
hisat: variable 2: fix - .env files have no single standard for quoting or escaping
hisat: variable 3: ok - duplicate keys silently override earlier ones
hisat: variable 4: fix - variable expansion like ${VAR} is loader-specific
hisat: variable 5: warn - multi-line values need quotes and are often mishandled
hisat: variable 6: fix - export prefixes are accepted by some loaders and not others
hisat: variable 7: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
