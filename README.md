# zecet

zecet is a small Python tool for pid count on log files: it reads input, reports what it finds, and exits with a clear status code.

zecet: compact log utility for pid count (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zecet input.log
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because trace IDs may be hex, UUIDs or base64 depending on the tracer. A related trap is that ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.
- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
zecet: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
zecet: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
zecet: line 3: warn - multi-line stack traces break line-oriented tools
zecet: line 4: warn - log rotation can split one event across two files
zecet: line 5: ok - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

zecet only handles pid count for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
