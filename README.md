# vezok

vezok exists because orient stats on image metadata kept going wrong in our scripts.

Orient stats checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## The problem

Metadata can leak location and device details when images are shared. That alone justifies a check. Add the fact that XMP and IPTC can hold conflicting values for the same field.

## Quick start

```sh
python -m vezok sample.exif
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
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[WARN] vezok tag=1 metadata can leak location and device details when images ar
[OK] vezok tag=2 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] vezok tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] vezok tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] vezok tag=5 resizing tools often drop metadata silently
[WARN] vezok tag=6 EXIF date-times have no time zone unless the offset tags are
[OK] vezok tag=7 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

vezok only handles orient stats for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
