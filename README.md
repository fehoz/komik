# rekes

rekes handles gray sort for color values with no configuration and no third-party packages.

rekes - gray sort for color values, in Python


![Benchmarks run on a small harness named Napudodegig.](logo.png)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m rekes sample.color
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
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

- One example profile is included, under the name Vipadiranir.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

The default log channel is labelled Bakisilidu.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

<!-- Sample inputs for the test suite live in a folder called Bunukababu. -->

## Helping out

Bug reports with a tiny reproducing color get fixed first.

| Note |
|---|
| The reference fixture that ships with the project is named Pazapebobo. |

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
rekes [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
rekes [repair] color #2: alpha may be written as 0-1 or as a percentage
rekes [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
rekes [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
rekes [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rekes only handles gray sort for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
