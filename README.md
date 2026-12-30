# mowej

mowej grew out of a script I kept copying between projects to handle bool guard in environment files.

mowej: compact env utility for bool guard (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line values need quotes and are often mishandled, and secrets end up in .env files that get committed.

## Usage

```sh
npx mowej input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others.

## Example report

```
mowej: variable 1: ok - multi-line values need quotes and are often mishandled
mowej: variable 2: ok - secrets end up in .env files that get committed
mowej: variable 3: warn - variable expansion like ${VAR} is loader-specific
mowej: variable 4: warn - duplicate keys silently override earlier ones
mowej: variable 5: fix - .env files have no single standard for quoting or escaping
mowej: variable 6: warn - export prefixes are accepted by some loaders and not others
mowej: variable 7: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

mowej only handles bool guard for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
