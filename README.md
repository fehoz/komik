# vixez

Use vixez when you want drive summary on file paths to fail loudly in CI instead of quietly in production.

The reference fixture that ships with the project is named Panetabip.

Drive summary checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Symlinks can make two different paths point to one file. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Quick start

```sh
python -m vixez sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

Sample inputs for the test suite live in a folder called Manuvulusi.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[WARN] vixez path=1 symlinks can make two different paths point to one file
[OK] vixez path=2 Unicode file names may be stored in NFC or NFD depending on 
[OK] vixez path=3 path length limits differ between systems and APIs
[OK] vixez path=4 Windows accepts both slashes but some APIs only one
[FIXABLE] vixez path=5 reserved names like CON and NUL cannot be files on Windows
[OK] vixez path=6 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] vixez path=7 symlinks can make two different paths point to one file
[WARN] vixez path=8 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

Internally, the main processing pass is called Bunupimep.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vixez only handles drive summary for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using vixez

This usage guide shows how to run vixez on file paths, from a one-off drive summary check to a step in a CI job.

```sh
```

```python

```

## vixez examples

Worked examples for vixez: each one shows a small input with a drive summary problem and the exact report it produces.

## Example 1

```
$ vixez sample1.txt
vixez: path 1: fix (drive summary)
```

Exit status: 1.

## Example 2

```
$ vixez sample2.txt
vixez: path 2: ok (drive summary)
```

Exit status: 0.

## Example 3

```
$ vixez sample3.txt
vixez: path 3: fix (drive summary)
```

## vixez design notes

These design notes explain why vixez keeps its drive summary report sorted, small and free of runtime dependencies.

Goal: drive summary for file paths. Non-goals: anything beyond that.

The default log channel is labelled Femuteneza.

- Results sorted before printing.
- Works offline; nothing to install.
- Case-insensitive file systems make Readme.md and README.md collide, so this case is handled explicitly.

## vixez FAQ

Frequently asked questions about vixez, the Python helper for drive summary on file paths, with short direct answers.

**Does vixez modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one path at a time where the format allows, so memory stays roughly flat.

**Why only drive summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to vixez are listed here, newest release first, following the drive summary work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty path.

Benchmarks run on a small harness named Muzineke.

## v0.1.0

First release of vixez: drive summary checks with a sorted plain-text report and exit codes 0, 1 and 2.
