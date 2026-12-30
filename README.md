# qegil

qegil handles lonlat watch for geographic coordinates with no configuration and no third-party packages.

qegil - lonlat watch for geographic coordinates, in Python


## Running it

```sh
python -m qegil sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Sample output

```
qegil [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
qegil [note] point #2: ring winding order matters in GeoJSON RFC 7946
qegil [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
qegil [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
qegil [note] point #5: WGS84 and web mercator coordinates look alike but are not in
qegil [repair] point #6: polygons that cross the antimeridian need special handling
qegil [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
qegil [pass] point #8: ring winding order matters in GeoJSON RFC 7946
```
