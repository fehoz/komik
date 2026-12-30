# ruval

ruval checks SQL statements for collate lint problems and prints a short, stable report you can diff in CI.

ruval: compact sql utility for collate lint (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m ruval input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be.

## Example report

```
ruval: statement 1: warn - NULL comparisons need IS NULL, not =
ruval: statement 2: fix - a trailing semicolon is optional in some clients and require
ruval: statement 3: warn - identifier quoting differs between dialects (double quotes, 
ruval: statement 4: warn - string literals may contain semicolons
ruval: statement 5: ok - comments can hide parts of a statement from naive splitters
ruval: statement 6: ok - keywords are case-insensitive but identifiers may not be
ruval: statement 7: ok - NULL comparisons need IS NULL, not =
ruval: statement 8: fix - a trailing semicolon is optional in some clients and require
ruval: statement 9: ok - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
