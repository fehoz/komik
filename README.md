# cacoh

This repository holds cacoh, a dependency-free Python helper that makes rotate map on log files predictable.

cacoh: compact log utility for rotate map (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Usage

```sh
python -m cacoh input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ANSI colour codes end up in files when a TTY is detected wrongly, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
cacoh: line 1: ok - ANSI colour codes end up in files when a TTY is detected wro
cacoh: line 2: ok - time zones are often implied rather than written
cacoh: line 3: fix - log rotation can split one event across two files
cacoh: line 4: warn - timestamps come in several formats in the same file once ser
cacoh: line 5: ok - multi-line stack traces break line-oriented tools
cacoh: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
cacoh: line 7: fix - ANSI colour codes end up in files when a TTY is detected wro
cacoh: line 8: warn - time zones are often implied rather than written
cacoh: line 9: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
