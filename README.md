# rugoz

rugoz grew out of a script I kept copying between projects to handle ini stats in environment files.

rugoz: compact env utility for ini stats (typescript)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, export prefixes are accepted by some loaders and not others.

## Usage

```sh
npx rugoz input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific.

## Example report

```
rugoz: variable 1: warn - .env files have no single standard for quoting or escaping
rugoz: variable 2: ok - export prefixes are accepted by some loaders and not others
rugoz: variable 3: ok - multi-line values need quotes and are often mishandled
rugoz: variable 4: warn - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

rugoz only handles ini stats for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
