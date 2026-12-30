# roded

roded validates image metadata for rational report and reports problems in a stable, sortable format.

Rational report checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Metadata can leak location and device details when images are shared. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Quick start

```sh
python -m roded sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[FIXABLE] roded tag=1 metadata can leak location and device details when images ar
[WARN] roded tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] roded tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] roded tag=4 resizing tools often drop metadata silently
[WARN] roded tag=5 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] roded tag=6 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

roded only handles rational report for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
