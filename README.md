# foquv

foquv is a small Python tool for pid count on log files: it reads input, reports what it finds, and exits with a clear status code.

foquv: compact log utility for pid count (python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

## Why

The tool exists because time zones are often implied rather than written. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m foquv input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
foquv: line 1: fix - time zones are often implied rather than written
foquv: line 2: fix - timestamps come in several formats in the same file once ser
foquv: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
foquv: line 4: fix - log rotation can split one event across two files
foquv: line 5: fix - multi-line stack traces break line-oriented tools
foquv: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
foquv: line 7: warn - time zones are often implied rather than written
foquv: line 8: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## About this collection

This page is one of a set of small, single-purpose command-line tools written to the same plan. Each tool reads one kind of input, checks it against a short list of rules, and prints one line per finding. None of them needs a network connection or a configuration file. The tools share a style: flags only, strict by default, sorted output, and a fixture for every rule, so learning one of them means knowing how to run the others.
