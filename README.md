# bafuv

bafuv is a small TypeScript tool for port summary on environment files: it reads input, reports what it finds, and exits with a clear status code.

bafuv: compact env utility for port summary (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, multi-line values need quotes and are often mishandled.

## Usage

```sh
npx bafuv input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

.env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed.

## Example report

```
bafuv: variable 1: ok - .env files have no single standard for quoting or escaping
bafuv: variable 2: warn - multi-line values need quotes and are often mishandled
bafuv: variable 3: warn - export prefixes are accepted by some loaders and not others
bafuv: variable 4: warn - duplicate keys silently override earlier ones
bafuv: variable 5: warn - variable expansion like ${VAR} is loader-specific
bafuv: variable 6: warn - secrets end up in .env files that get committed
bafuv: variable 7: warn - .env files have no single standard for quoting or escaping
bafuv: variable 8: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
