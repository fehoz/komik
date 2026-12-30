# woxub

woxub exists because thumb diff on image metadata kept going wrong in our scripts.

Thumb diff checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m woxub sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.
- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[WARN] woxub tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] woxub tag=2 XMP and IPTC can hold conflicting values for the same field
[WARN] woxub tag=3 resizing tools often drop metadata silently
[WARN] woxub tag=4 EXIF orientation means stored pixels may be rotated relative
[OK] woxub tag=5 metadata can leak location and device details when images ar
[FIXABLE] woxub tag=6 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] woxub tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
