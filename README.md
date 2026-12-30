# mesix

mesix checks HTTP exchanges for rate fix problems and prints a short, stable report you can diff in CI.

mesix: compact http utility for rate fix (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because a 304 response carries no body, so validators matter. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m mesix input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
mesix: request 1: fix - a 304 response carries no body, so validators matter
mesix: request 2: fix - header names are case-insensitive but some proxies still man
mesix: request 3: ok - a CORS preflight is only sent for non-simple methods or head
mesix: request 4: warn - redirects drop or keep the method depending on the status co
mesix: request 5: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
mesix: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
mesix: request 7: ok - a 304 response carries no body, so validators matter
mesix: request 8: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
