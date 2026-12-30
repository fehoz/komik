# muwiw

I wrote muwiw after the third time dms fix in geographic coordinates broke a release; it is one Python file.

Home | Docs | The reference fixture that ships with the project is named Folazosapa. | Blog

muwiw - dms fix for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

Benchmarks run on a small harness named Gimovove.

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m muwiw sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

<noscript>Sample inputs for the test suite live in a folder called Muranabenut.</noscript>

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

<span aria-label="The default log channel is labelled Pakupisom."></span>

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946.

[One example profile is included, under the name Kenupovadi.](https://example.com/docs)

## Sample output

```
muwiw [note] point #1: polygons that cross the antimeridian need special handling
muwiw [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
muwiw [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
muwiw [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
muwiw [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
muwiw [repair] point #6: ring winding order matters in GeoJSON RFC 7946
muwiw [note] point #7: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

muwiw only handles dms fix for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
