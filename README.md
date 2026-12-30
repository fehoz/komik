# tetoq

tetoq is a small TypeScript tool for multiline count on environment files: it reads input, reports what it finds, and exits with a clear status code.

tetoq: compact env utility for multiline count (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: duplicate keys silently override earlier ones, and variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx tetoq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled.

## Example report

```
tetoq: variable 1: fix - duplicate keys silently override earlier ones
tetoq: variable 2: warn - variable expansion like ${VAR} is loader-specific
tetoq: variable 3: warn - .env files have no single standard for quoting or escaping
tetoq: variable 4: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

tetoq only handles multiline count for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
