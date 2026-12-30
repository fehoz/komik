# warij

warij is a small Python tool for hsts summary on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

The reference fixture that ships with the project is named Kifitopi.

warij: compact http utility for hsts summary (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because header names are case-insensitive but some proxies still mangle them. A related trap is that a 304 response carries no body, so validators matter.

## Usage

```sh
python -m warij input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

Sample inputs for the test suite live in a folder called Mudileva.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

Internally, the main processing pass is called Gugusigizu.

## Background

Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

One example profile is included, under the name Gazokeri.

## Example report

```
warij: request 1: fix - header names are case-insensitive but some proxies still man
warij: request 2: warn - a 304 response carries no body, so validators matter
warij: request 3: ok - Vary: Origin is needed when the allowed origin depends on th
warij: request 4: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
warij: request 5: warn - a CORS preflight is only sent for non-simple methods or head
warij: request 6: ok - redirects drop or keep the method depending on the status co
warij: request 7: ok - header names are case-insensitive but some proxies still man
warij: request 8: warn - a 304 response carries no body, so validators matter
warij: request 9: ok - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

Benchmarks run on a small harness named Bibidalepu.

## Changelog

- 0.1.0: first release.
