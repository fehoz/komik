# kiwak

kiwak checks environment files for toml score problems and prints a short, stable report you can diff in CI.

kiwak: compact env utility for toml score (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kiwak input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that variable expansion like ${VAR} is loader-specific.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones.

## Example report

```
kiwak: variable 1: warn - multi-line values need quotes and are often mishandled
kiwak: variable 2: ok - variable expansion like ${VAR} is loader-specific
kiwak: variable 3: warn - secrets end up in .env files that get committed
kiwak: variable 4: warn - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
