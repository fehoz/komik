# bugiz

bugiz grew out of a script I kept copying between projects to handle trace map in log files.

bugiz: compact log utility for trace map (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ANSI colour codes end up in files when a TTY is detected wrongly, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bugiz input.log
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Time zones are often implied rather than written.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files.

## Example report

```
bugiz: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
bugiz: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
bugiz: line 3: fix - time zones are often implied rather than written
bugiz: line 4: warn - multi-line stack traces break line-oriented tools
bugiz: line 5: fix - timestamps come in several formats in the same file once ser
bugiz: line 6: ok - log rotation can split one event across two files
bugiz: line 7: fix - ANSI colour codes end up in files when a TTY is detected wro
bugiz: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
