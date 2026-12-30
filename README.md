# ginal

ginal grew out of a script I kept copying between projects to handle status summary in log files.

ginal: compact log utility for status summary (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m ginal input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because trace IDs may be hex, UUIDs or base64 depending on the tracer. A related trap is that time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
ginal: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
ginal: line 2: fix - time zones are often implied rather than written
ginal: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
ginal: line 4: ok - timestamps come in several formats in the same file once ser
ginal: line 5: ok - log rotation can split one event across two files
ginal: line 6: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
