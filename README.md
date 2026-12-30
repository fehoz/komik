# muwal

muwal is a small Python tool for jsonl report on log files: it reads input, reports what it finds, and exits with a clear status code.

muwal: compact log utility for jsonl report (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m muwal input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |

## Why

Two details cause most bugs here. First, log rotation can split one event across two files. Second, timestamps come in several formats in the same file once services are mixed.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools.

## Example report

```
muwal: line 1: warn - log rotation can split one event across two files
muwal: line 2: warn - timestamps come in several formats in the same file once ser
muwal: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
muwal: line 4: warn - time zones are often implied rather than written
muwal: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
muwal: line 6: fix - multi-line stack traces break line-oriented tools
muwal: line 7: ok - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
