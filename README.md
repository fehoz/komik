# jagix

jagix handles css diff for color values with no configuration and no third-party packages.

jagix - css diff for color values, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m jagix sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
jagix [repair] color #1: alpha may be written as 0-1 or as a percentage
jagix [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
jagix [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
jagix [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
jagix [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
jagix [note] color #6: named CSS colors differ slightly from X11 names with the sam
jagix [pass] color #7: alpha may be written as 0-1 or as a percentage
jagix [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jagix only handles css diff for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
