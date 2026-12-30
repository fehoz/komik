# zipiq

zipiq exists because thumb sort on image metadata kept going wrong in our scripts.

Last updated: March 14, 2018.

Thumb sort checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zipiq sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |

## The problem

What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, XMP and IPTC can hold conflicting values for the same field.

## Checks

- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] zipiq tag=1 EXIF date-times have no time zone unless the offset tags are
[OK] zipiq tag=2 XMP and IPTC can hold conflicting values for the same field
[OK] zipiq tag=3 metadata can leak location and device details when images ar
[FIXABLE] zipiq tag=4 resizing tools often drop metadata silently
[OK] zipiq tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] zipiq tag=6 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] zipiq tag=7 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zipiq only handles thumb sort for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
