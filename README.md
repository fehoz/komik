# febef

febef: point it at your color values, get a list of gamma sort findings, nothing more.

febef - gamma sort for color values, in Python


## Running it

```sh
python -m febef sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
febef [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
febef [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
febef [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
febef [repair] color #4: named CSS colors differ slightly from X11 names with the sam
febef [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
febef [repair] color #6: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Scope

febef only handles gamma sort for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
