# qaged

qaged is a Python utility that inspects geographic coordinates for elevation count issues and returns a precise exit code.

qaged - elevation count for geographic coordinates, in Python


## Running it

```sh
python -m qaged sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
pip install git+https://github.com/fehoz/komik
```

Single file, standard library only. Works on Python 3.10 or newer.

## Sample output

```
qaged [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
qaged [repair] point #2: polygons that cross the antimeridian need special handling
qaged [note] point #3: ring winding order matters in GeoJSON RFC 7946
qaged [note] point #4: degrees-minutes-seconds strings use several symbol conventio
qaged [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
qaged [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
qaged [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
```
