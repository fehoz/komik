# lesuv

I wrote lesuv after the third time antimeridian lint in geographic coordinates broke a release; it is one Python file.

lesuv - antimeridian lint for geographic coordinates, in Python


## Running it

```sh
python -m lesuv sample.geo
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
lesuv [repair] point #1: ring winding order matters in GeoJSON RFC 7946
lesuv [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
lesuv [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
lesuv [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
lesuv [note] point #5: polygons that cross the antimeridian need special handling
lesuv [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
```
