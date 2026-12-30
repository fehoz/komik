# sehel

Use sehel when you want lens fix on image metadata to fail loudly in CI instead of quietly in production.

Lens fix checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

What goes wrong in practice: EXIF orientation means stored pixels may be rotated relative to display; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Quick start

```sh
python -m sehel sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[FIXABLE] sehel tag=1 EXIF orientation means stored pixels may be rotated relative
[OK] sehel tag=2 EXIF date-times have no time zone unless the offset tags are
[OK] sehel tag=3 metadata can leak location and device details when images ar
[OK] sehel tag=4 resizing tools often drop metadata silently
[OK] sehel tag=5 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] sehel tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] sehel tag=7 EXIF orientation means stored pixels may be rotated relative
[WARN] sehel tag=8 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] sehel tag=9 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sehel only handles lens fix for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
