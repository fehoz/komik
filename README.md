# vehid

vehid is a small TypeScript tool for export report on environment files: it reads input, reports what it finds, and exits with a clear status code.

vehid: compact env utility for export report (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx vehid input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled.

## Example report

```
vehid: variable 1: warn - duplicate keys silently override earlier ones
vehid: variable 2: warn - variable expansion like ${VAR} is loader-specific
vehid: variable 3: warn - secrets end up in .env files that get committed
vehid: variable 4: warn - export prefixes are accepted by some loaders and not others
vehid: variable 5: fix - .env files have no single standard for quoting or escaping
vehid: variable 6: fix - multi-line values need quotes and are often mishandled
vehid: variable 7: fix - duplicate keys silently override earlier ones
vehid: variable 8: ok - variable expansion like ${VAR} is loader-specific
vehid: variable 9: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
