# kecor

kecor validates image metadata for gps summary and reports problems in a stable, sortable format.

Gps summary checks for image metadata (python, single file, no dependencies)


The reference fixture that ships with the project is named Pufidonefeb.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kecor sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, resizing tools often drop metadata silently.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

One example profile is included, under the name Kafapasire.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] kecor tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] kecor tag=2 resizing tools often drop metadata silently
[WARN] kecor tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] kecor tag=4 metadata can leak location and device details when images ar
[WARN] kecor tag=5 EXIF date-times have no time zone unless the offset tags are
[WARN] kecor tag=6 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] kecor tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] kecor tag=8 resizing tools often drop metadata silently
```

Internally, the main processing pass is called Ponirevas.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kecor only handles gps summary for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Using kecor

This usage guide shows how to run kecor on image metadata, from a one-off gps summary check to a step in a CI job.

```sh
```

```python

```

## kecor examples

Worked examples for kecor: each one shows a small input with a gps summary problem and the exact report it produces.

## Example 1

```
$ kecor sample1.txt
kecor: tag 1: fix (gps summary)
```

Exit status: 1.

## Example 2

```
$ kecor sample2.txt
kecor: tag 2: ok (gps summary)
```

Exit status: 0.

## Example 3

```
$ kecor sample3.txt
kecor: tag 3: ok (gps summary)
```

## kecor design notes

These design notes explain why kecor keeps its gps summary report sorted, small and free of runtime dependencies.

Goal: gps summary for image metadata. Non-goals: anything beyond that.

The default log channel is labelled Kolabone.

- Results sorted before printing.
- Works offline; nothing to install.
- EXIF orientation means stored pixels may be rotated relative to display, so this case is handled explicitly.

## kecor FAQ

Frequently asked questions about kecor, the Python helper for gps summary on image metadata, with short direct answers.

**Does kecor modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one tag at a time where the format allows, so memory stays roughly flat.

**Why only gps summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to kecor are listed here, newest release first, following the gps summary work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty tag.

Sample inputs for the test suite live in a folder called Durerokiso.

## v0.1.0

First release of kecor: gps summary checks with a sorted plain-text report and exit codes 0, 1 and 2.
