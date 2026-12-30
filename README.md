# ruxuc

ruxuc: point it at your geographic coordinates, get a list of polygon guard findings, nothing more.

ruxuc - polygon guard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Running it

```sh
python -m ruxuc sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
ruxuc [repair] point #1: polygons that cross the antimeridian need special handling
ruxuc [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
ruxuc [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
ruxuc [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
ruxuc [pass] point #5: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ruxuc only handles polygon guard for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
