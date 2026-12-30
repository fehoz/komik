# nuwiw

nuwiw is a small Python tool for auth report on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

nuwiw: compact http utility for auth report (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because redirects drop or keep the method depending on the status code. A related trap is that a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m nuwiw input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
nuwiw: request 1: warn - redirects drop or keep the method depending on the status co
nuwiw: request 2: fix - a CORS preflight is only sent for non-simple methods or head
nuwiw: request 3: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
nuwiw: request 4: ok - header names are case-insensitive but some proxies still man
nuwiw: request 5: fix - a 304 response carries no body, so validators matter
nuwiw: request 6: ok - Vary: Origin is needed when the allowed origin depends on th
nuwiw: request 7: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
