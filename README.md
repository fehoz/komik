# gecav

This repository holds gecav, a dependency-free Python helper that makes tls watch on HTTP exchanges predictable.

gecav: compact http utility for tls watch (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m gecav input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
gecav: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
gecav: request 2: warn - a CORS preflight is only sent for non-simple methods or head
gecav: request 3: fix - redirects drop or keep the method depending on the status co
gecav: request 4: fix - Vary: Origin is needed when the allowed origin depends on th
gecav: request 5: ok - a 304 response carries no body, so validators matter
gecav: request 6: warn - header names are case-insensitive but some proxies still man
gecav: request 7: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
gecav: request 8: ok - a CORS preflight is only sent for non-simple methods or head
gecav: request 9: ok - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
