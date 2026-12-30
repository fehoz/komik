# givor

I wrote givor after the third time polygon count in geographic coordinates broke a release; it is one Python file.

givor - polygon count for geographic coordinates, in Python


### The default log channel is labelled Matibudod.

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m givor sample.geo
```

From code:

The reference fixture that ships with the project is named Fegipuzufot.

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

```text
Internally, the main processing pass is called Dedonosizes.
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

Sample inputs for the test suite live in a folder called Zokel​ukiri.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

<div hidden>One example profile is included, under the name Gonerudigip.</div>

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
givor [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
givor [pass] point #2: ring winding order matters in GeoJSON RFC 7946
givor [repair] point #3: polygons that cross the antimeridian need special handling
givor [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
givor [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
givor [note] point #6: degrees-minutes-seconds strings use several symbol conventio
givor [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
givor [repair] point #8: ring winding order matters in GeoJSON RFC 7946
givor [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

givor only handles polygon count for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
