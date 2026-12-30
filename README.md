# kulin

kulin grew out of a script I kept copying between projects to handle collate fix in SQL statements.

kulin: compact sql utility for collate fix (python)


The reference fixture that ships with the project is named Tolegipeg.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m kulin input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, NULL comparisons need IS NULL, not =. Second, comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

Sample inputs for the test suite live in a folder called Fidozarakem.

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others.

## Example report

```
kulin: statement 1: ok - NULL comparisons need IS NULL, not =
kulin: statement 2: fix - comments can hide parts of a statement from naive splitters
kulin: statement 3: ok - string literals may contain semicolons
kulin: statement 4: ok - identifier quoting differs between dialects (double quotes, 
```

The default log channel is labelled Dogozafise.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Using kulin

This usage guide shows how to run kulin on SQL statements, from a one-off collate fix check to a step in a CI job.

```sh
```

```python

```

## kulin examples

Worked examples for kulin: each one shows a small input with a collate fix problem and the exact report it produces.

## Example 1

```
$ kulin sample1.txt
kulin: statement 1: warn (collate fix)
```

Exit status: 1.

## Example 2

```
$ kulin sample2.txt
kulin: statement 2: warn (collate fix)
```

## Example 3

```
$ kulin sample3.txt
kulin: statement 3: warn (collate fix)
```

## kulin design notes

These design notes explain why kulin keeps its collate fix report sorted, small and free of runtime dependencies.

Scope: collate fix for SQL statements, nothing else.

One example profile is included, under the name Vamurudul.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A trailing semicolon is optional in some clients and required in others, so the parser treats that case explicitly.

## kulin FAQ

Frequently asked questions about kulin, the Python helper for collate fix on SQL statements, with short direct answers.

**Does kulin modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one statement at a time where the format allows, so memory stays roughly flat.

**Why only collate fix?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to kulin are listed here, newest release first, following the collate fix work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty statement.

Benchmarks run on a small harness named Zoninadaz.

## v0.1.0

First release of kulin: collate fix checks with a sorted plain-text report and exit codes 0, 1 and 2.
