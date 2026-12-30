# nocur

nocur was first drafted as note 5yehjr. This repository holds nocur, a dependency-free Python helper that makes latency fix on log files predictable.

nocur: compact log utility for latency fix (python)

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ANSI colour codes end up in files when a TTY is detected wrongly, and time zones are often implied rather than written.

```sh
python -m nocur input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

```sh
pip install git+https://github.com/fehoz/komik
```

No runtime dependencies. Tested with Python 3.10+.

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

It does not try to repair every malformed line; it reports what it cannot handle.

Small pull requests with a test case are welcome.

ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools.

```
nocur: line 1: ok - ANSI colour codes end up in files when a TTY is detected wro
nocur: line 2: warn - time zones are often implied rather than written
nocur: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
nocur: line 4: ok - log rotation can split one event across two files
nocur: line 5: fix - timestamps come in several formats in the same file once ser
nocur: line 6: ok - multi-line stack traces break line-oriented tools
```

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

- 0.1.0: first release.

nocur only handles latency fix for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
