# Using kulin

This usage guide shows how to run kulin on SQL statements, from a one-off collate fix check to a step in a CI job.

```sh
python -m kulin input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
