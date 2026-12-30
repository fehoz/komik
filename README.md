# xuvin

I wrote xuvin after the third time nearest guard in color values broke a release; it is one Python file.

xuvin - nearest guard for color values, in Python

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

short them result sRGB The darkens are so averaging values gamma-encoded, version: the. perceived luminance, WCAG relative not uses Also, lightness contrast.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

library standard file, Single only. newer or 3.10 on Python Works.

## Running it

```sh
python -m xuvin sample.color
```

code: From

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

findings, 0 clean, input 1 Exit 2 codes: unreadable.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

## Known gaps

results to repeatable Speed correct, is secondary.

## Helping out

fixture are a merge Patches easy with to.

## Notes on color values

SRGB them result are averaging gamma-encoded, so the darkens values. uses relative contrast perceived lightness not WCAG luminance,. 4, and come 3, colors in forms 6 digit 8 Hex. written percentage as or a be Alpha as 0-1 may. is HSL OKLCH perceptually uniform; closer is lightness not. from Named differ the names CSS spelling colors X11 with slightly same.

## Sample output

```
xuvin [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
xuvin [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
xuvin [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
xuvin [pass] color #4: alpha may be written as 0-1 or as a percentage
```

## Tests

runner expected them Each rule the diffs an fixture has exactly report; a and tests/ under. new A fixed gets bug a fixture.

## Choices made

diagnostics stderr go Findings to to stdout,. guessed is reported, never Ambiguity. file no config Flags only,.

## History

- v0.1.0: initial tagged release.

## Scope

color xuvin nearest handles for values only guard. as small unrelated fixing that, other predictable output converting stays is to so Anything and such problems, formats outside or the left tools.

## Status

daily used The project but is young. file with release and changelog mirrors those the notes the is page listed on releases notes, Each.
