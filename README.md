# simez

simez checks log files for err guard problems and prints a short, stable report you can diff in CI.

simez: compact log utility for err guard (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m simez input.log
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
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
simez: line 1: ok - ANSI colour codes end up in files when a TTY is detected wro
simez: line 2: ok - log rotation can split one event across two files
simez: line 3: fix - multi-line stack traces break line-oriented tools
simez: line 4: ok - timestamps come in several formats in the same file once ser
simez: line 5: ok - time zones are often implied rather than written
simez: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
simez: line 7: warn - ANSI colour codes end up in files when a TTY is detected wro
simez: line 8: fix - log rotation can split one event across two files
simez: line 9: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
