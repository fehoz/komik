# norog

norog grew out of a script I kept copying between projects to handle alt score in HTTP exchanges.

norog: compact http utility for alt score (python)


## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Example report

```
norog: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
norog: request 2: fix - a CORS preflight is only sent for non-simple methods or head
norog: request 3: warn - header names are case-insensitive but some proxies still man
norog: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
norog: request 5: warn - a 304 response carries no body, so validators matter
```
