# sihuh

sihuh exists because privacy guard on image metadata kept going wrong in our scripts.

Privacy guard checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m sihuh sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

EXIF orientation means stored pixels may be rotated relative to display. That alone justifies a check. Add the fact that metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently.

## Example run

```
[FIXABLE] sihuh tag=1 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] sihuh tag=2 metadata can leak location and device details when images ar
[OK] sihuh tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] sihuh tag=4 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sihuh only handles privacy guard for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
