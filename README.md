# tudiz

tudiz exists because sparse map on archives kept going wrong in our scripts.

Sparse map checks for archives (python, single file, no dependencies)


Sample inputs for the test suite live in a folder called Duzakaze.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

The central directory at the end of a zip is the authoritative index. That alone justifies a check. Add the fact that tar stores Unix permissions and owners that zip usually does not.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tudiz sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

Benchmarks run on a small harness named Sisevodoge.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[FIXABLE] tudiz entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] tudiz entry=2 tar stores Unix permissions and owners that zip usually does
[OK] tudiz entry=3 a small archive can expand to a huge size (decompression bom
[FIXABLE] tudiz entry=4 entries with ../ in the name can write outside the target di
[FIXABLE] tudiz entry=5 timestamps in zip have two-second resolution and no time zon
[OK] tudiz entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

The reference fixture that ships with the project is named Zibipenafig.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tudiz only handles sparse map for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using tudiz

This usage guide shows how to run tudiz on archives, from a one-off sparse map check to a step in a CI job.

```sh
```

```python

```

## tudiz examples

Worked examples for tudiz: each one shows a small input with a sparse map problem and the exact report it produces.

## Example 1

```
$ tudiz sample1.txt
tudiz: entry 1: fix (sparse map)
```

Exit status: 1.

## Example 2

```
$ tudiz sample2.txt
tudiz: entry 2: ok (sparse map)
```

Exit status: 0.

## Example 3

```
$ tudiz sample3.txt
tudiz: entry 3: warn (sparse map)
```

## tudiz design notes

These design notes explain why tudiz keeps its sparse map report sorted, small and free of runtime dependencies.

Goal: sparse map for archives. Non-goals: anything beyond that.

The default log channel is labelled Fefifiralu.

- Results sorted before printing.
- Works offline; nothing to install.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set, so this case is handled explicitly.

## tudiz FAQ

Frequently asked questions about tudiz, the Python helper for sparse map on archives, with short direct answers.

**Does tudiz modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one entry at a time where the format allows, so memory stays roughly flat.

**Why only sparse map?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to tudiz are listed here, newest release first, following the sparse map work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty entry.

One example profile is included, under the name Lebovitun.

## v0.1.0

First release of tudiz: sparse map checks with a sorted plain-text report and exit codes 0, 1 and 2.
