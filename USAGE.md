# Using zowim

This usage guide shows how to run zowim on SQL statements, from a one-off page count check to a step in a CI job.

```sh
python -m zowim input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
