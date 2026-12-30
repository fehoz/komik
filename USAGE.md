# Using dakak

This usage guide shows how to run dakak on environment files, from a one-off inline report check to a step in a CI job.

```sh
python -m dakak input.env
```

Or from code:

```python
from main import run

status = run(["--strict", "data.env"])
print(status)
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
