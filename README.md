# teqiq

Use teqiq when you want lens watch on image metadata to fail loudly in CI instead of quietly in production.

Lens watch checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Quick start

```sh
python -m teqiq sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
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

- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[FIXABLE] teqiq tag=1 EXIF orientation means stored pixels may be rotated relative
[WARN] teqiq tag=2 metadata can leak location and device details when images ar
[WARN] teqiq tag=3 EXIF date-times have no time zone unless the offset tags are
[OK] teqiq tag=4 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

teqiq only handles lens watch for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
