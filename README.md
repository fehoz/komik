# wajuc

wajuc is a small Python tool for view scan on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

Last updated: March 14, 2018.

wajuc: compact sql utility for view scan (python)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because comments can hide parts of a statement from naive splitters. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Usage

```sh
python -m wajuc input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others.

## Example report

```
wajuc: statement 1: fix - comments can hide parts of a statement from naive splitters
wajuc: statement 2: warn - identifier quoting differs between dialects (double quotes, 
wajuc: statement 3: ok - keywords are case-insensitive but identifiers may not be
wajuc: statement 4: warn - string literals may contain semicolons
wajuc: statement 5: warn - NULL comparisons need IS NULL, not =
wajuc: statement 6: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

wajuc only handles view scan for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
