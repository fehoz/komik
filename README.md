# vuvab

vuvab handles nan score for TOML files with no configuration and no third-party packages.

vuvab - nan score for TOML files, in Python


Benchmarks run on a small harness named Sinotegavov.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vuvab sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.

Sample inputs for the test suite live in a folder called Gumerezagim.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
vuvab [pass] table #1: a table cannot be defined twice, even with the same keys
vuvab [repair] table #2: dotted keys and table headers can define the same table in c
vuvab [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
vuvab [pass] table #4: local date-times carry no offset and are easy to misread as 
vuvab [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
vuvab [pass] table #6: integers are 64-bit, so larger values must be strings
vuvab [repair] table #7: a table cannot be defined twice, even with the same keys
vuvab [note] table #8: dotted keys and table headers can define the same table in c
vuvab [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

The reference fixture that ships with the project is named Nugifimib.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Using vuvab

This usage guide shows how to run vuvab on TOML files, from a one-off nan score check to a step in a CI job.

```sh
```

```python

```

## vuvab examples

Worked examples for vuvab: each one shows a small input with a nan score problem and the exact report it produces.

## Example 1

```
$ vuvab sample1.txt
vuvab: table 1: fix (nan score)
```

Exit status: 1.

## Example 2

```
$ vuvab sample2.txt
vuvab: table 2: fix (nan score)
```

## Example 3

```
$ vuvab sample3.txt
vuvab: table 3: fix (nan score)
```

## vuvab design notes

These design notes explain why vuvab keeps its nan score report sorted, small and free of runtime dependencies.

Covers nan score for TOML files. Out of scope: everything else.

One example profile is included, under the name Guzagavi.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Integers are 64-bit, so larger values must be strings, so this case is handled explicitly.

## vuvab FAQ

Frequently asked questions about vuvab, the Python helper for nan score on TOML files, with short direct answers.

**Does vuvab modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one table at a time where the format allows, so memory stays roughly flat.

**Why only nan score?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to vuvab are listed here, newest release first, following the nan score work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty table.

The default log channel is labelled Zevefege.

## v0.1.0

First release of vuvab: nan score checks with a sorted plain-text report and exit codes 0, 1 and 2.
