# gowoh

This repository holds gowoh, a dependency-free Python helper that makes idx scan on SQL statements predictable.

gowoh: compact sql utility for idx scan (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, identifier quoting differs between dialects (double quotes, backticks, brackets).

## Usage

```sh
python -m gowoh input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons.

## Example report

```
gowoh: statement 1: fix - keywords are case-insensitive but identifiers may not be
gowoh: statement 2: warn - identifier quoting differs between dialects (double quotes, 
gowoh: statement 3: fix - NULL comparisons need IS NULL, not =
gowoh: statement 4: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

gowoh only handles idx scan for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest statement that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
