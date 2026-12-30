# wonak

wonak handles centroid scan for geographic coordinates with no configuration and no third-party packages.

wonak - centroid scan for geographic coordinates, in Python


## Running it

```sh
python -m wonak sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
wonak [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
wonak [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
wonak [pass] point #3: ring winding order matters in GeoJSON RFC 7946
wonak [pass] point #4: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.
