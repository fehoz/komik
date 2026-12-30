# zowim

zowim grew out of a script I kept copying between projects to handle page count in SQL statements.

zowim: compact sql utility for page count (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m zowim input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## Example report

```
zowim: statement 1: warn - string literals may contain semicolons
zowim: statement 2: warn - a trailing semicolon is optional in some clients and require
zowim: statement 3: warn - identifier quoting differs between dialects (double quotes, 
zowim: statement 4: warn - comments can hide parts of a statement from naive splitters
zowim: statement 5: ok - keywords are case-insensitive but identifiers may not be
zowim: statement 6: warn - NULL comparisons need IS NULL, not =
zowim: statement 7: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
