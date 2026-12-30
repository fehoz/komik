# Using foraz

This usage guide shows how to run foraz on environment files, from a one-off export prefix check to a step in a CI job.

```sh
python -m foraz input.env
```

Or from code:

```python
from main import run

status = run(["--fix", "data.env"])
print(status)
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
