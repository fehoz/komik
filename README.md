# kojuz

This repository holds kojuz, a dependency-free Python helper that makes ansi scan on log files predictable.

kojuz: compact log utility for ansi scan (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, log rotation can split one event across two files.

## Usage

```sh
python -m kojuz input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
kojuz: line 1: ok - multi-line stack traces break line-oriented tools
kojuz: line 2: ok - log rotation can split one event across two files
kojuz: line 3: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
kojuz: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
kojuz: line 5: warn - time zones are often implied rather than written
kojuz: line 6: warn - timestamps come in several formats in the same file once ser
kojuz: line 7: ok - multi-line stack traces break line-oriented tools
kojuz: line 8: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

kojuz only handles ansi scan for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
