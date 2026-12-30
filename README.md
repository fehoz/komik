# sedek

sedek checks HTTP exchanges for retry map problems and prints a short, stable report you can diff in CI.

sedek: compact http utility for retry map (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sedek input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a 304 response carries no body, so validators matter, and Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code.

## Example report

```
sedek: request 1: fix - a 304 response carries no body, so validators matter
sedek: request 2: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
sedek: request 3: warn - header names are case-insensitive but some proxies still man
sedek: request 4: warn - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
