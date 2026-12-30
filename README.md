# jemet

Use jemet when you want privacy map on image metadata to fail loudly in CI instead of quietly in production.

Privacy map checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

EXIF orientation means stored pixels may be rotated relative to display. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Quick start

```sh
python -m jemet sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] jemet tag=1 EXIF orientation means stored pixels may be rotated relative
[OK] jemet tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] jemet tag=3 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] jemet tag=4 metadata can leak location and device details when images ar
[WARN] jemet tag=5 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jemet only handles privacy map for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest tag that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
