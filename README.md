# taget

taget checks log files for slow stats problems and prints a short, stable report you can diff in CI.

taget: compact log utility for slow stats (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m taget input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Time zones are often implied rather than written.
- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
taget: line 1: ok - timestamps come in several formats in the same file once ser
taget: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
taget: line 3: ok - time zones are often implied rather than written
taget: line 4: warn - multi-line stack traces break line-oriented tools
taget: line 5: fix - log rotation can split one event across two files
taget: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
taget: line 7: ok - timestamps come in several formats in the same file once ser
taget: line 8: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
