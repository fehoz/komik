# Using terud

This usage guide shows how to run terud on network identifiers, from a one-off subnet guard check to a step in a CI job.

```sh
python -m terud input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |
