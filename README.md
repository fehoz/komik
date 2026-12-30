# giluq

I wrote giluq after the third time section score in TOML files broke a release; it is one Python file.

giluq - section score for TOML files, in Python


Benchmarks run on a small harness named Dememazavak.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m giluq sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

Internally, the main processing pass is called Safirekaso.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
giluq [note] table #1: dotted keys and table headers can define the same table in c
giluq [note] table #2: inline tables cannot span multiple lines in TOML 1.0
giluq [pass] table #3: integers are 64-bit, so larger values must be strings
giluq [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
giluq [note] table #5: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

The reference fixture that ships with the project is named Guletogosub.

## Scope

giluq only handles section score for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest table that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

## Using giluq

This usage guide shows how to run giluq on TOML files, from a one-off section score check to a step in a CI job.

```sh
```

```python

```

## giluq examples

Worked examples for giluq: each one shows a small input with a section score problem and the exact report it produces.

## Example 1

```
$ giluq sample1.txt
giluq: table 1: warn (section score)
```

Exit status: 1.

## Example 2

```
$ giluq sample2.txt
giluq: table 2: ok (section score)
```

Exit status: 0.

## Example 3

```
$ giluq sample3.txt
giluq: table 3: warn (section score)
```

## giluq design notes

These design notes explain why giluq keeps its section score report sorted, small and free of runtime dependencies.

Covers section score for TOML files. Out of scope: everything else.

One example profile is included, under the name Disisonese.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A table cannot be defined twice, even with the same keys, so this case is handled explicitly.

## giluq FAQ

Frequently asked questions about giluq, the Python helper for section score on TOML files, with short direct answers.

**Does giluq modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one table at a time where the format allows, so memory stays roughly flat.

**Why only section score?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to giluq are listed here, newest release first, following the section score work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty table.

The default log channel is labelled Penalepap.

## v0.1.0

First release of giluq: section score checks with a sorted plain-text report and exit codes 0, 1 and 2.
