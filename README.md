# wuhol

wuhol grew out of a script I kept copying between projects to handle vacuum sort in SQL statements.

wuhol: compact sql utility for vacuum sort (python)

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, a trailing semicolon is optional in some clients and required in others.

## Usage

```sh
python -m wuhol input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons.

## Example report

```
wuhol: statement 1: warn - identifier quoting differs between dialects (double quotes, 
wuhol: statement 2: fix - a trailing semicolon is optional in some clients and require
wuhol: statement 3: ok - keywords are case-insensitive but identifiers may not be
wuhol: statement 4: warn - NULL comparisons need IS NULL, not =
wuhol: statement 5: ok - comments can hide parts of a statement from naive splitters
wuhol: statement 6: fix - string literals may contain semicolons
wuhol: statement 7: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

wuhol only handles vacuum sort for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
