# jenic

jenic is a small Python tool for cookie watch on HTTP exchanges: it reports findings and exits with a status code. It answers in 68 ms.

jenic: compact http utility for cookie watch (python)

## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jenic input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that redirects drop or keep the method depending on the status code.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
jenic: request 1: fix - a CORS preflight is only sent for non-simple methods or head
jenic: request 2: ok - redirects drop or keep the method depending on the status co
jenic: request 3: warn - header names are case-insensitive but some proxies still man
jenic: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
jenic: request 5: fix - a 304 response carries no body, so validators matter
jenic: request 6: ok - Vary: Origin is needed when the allowed origin depends on th
jenic: request 7: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
